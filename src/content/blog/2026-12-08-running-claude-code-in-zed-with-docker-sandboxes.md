---
title: "Running Claude Code in Zed with Docker Sandboxes"
description: "How Docker Sandboxes isolate AI agents in microVMs, letting them run Docker commands safely without touching your host machine or credentials."
date: 2026-12-08 12:00:20 +0530
tags: rollup, open-source, docker, ai-agents, developer-tools
image: "https://images.unsplash.com/photo-1581090464777-f3220bbe1b8b?q=80&w=2070"
featured: false
---

I've been using Zed daily to write and review code, and the Agent panel has become indispensable. Handing tasks to Claude Code without leaving the editor is a game-changer. But there's always been a friction point: I let agents run Docker commands all the time, and I never liked them doing it against my host Docker, right next to my files and credentials.

Manually isolating these sessions has been a nightmare. Running the agent in a plain container means mounting the Docker socket, which hands it my host Docker anyway. Setting up a separate VM for every project is slow and easy to get wrong. I've lived with this compromise for too long.

Now, Docker Sandboxes changes everything.

## Isolation Without Complexity

Each agent session gets its own microVM with a dedicated Docker daemon. The agent can build and run applications, but only inside the sandbox, with only the folder I mount and only the network hosts I allow. What matters most: I don't have to learn anything new.

Zed connects to agents through the Agent Client Protocol (ACP), and any command that speaks ACP becomes an agent in Zed. I created a sandbox using Docker's Claude ACP kit and added a custom agent with one command. Zed's agent panel works exactly as before, but now Claude Code runs inside a microVM instead of my machine.

This shift in trust boundaries is profound. I can let the agent work without approving every command, knowing whatever it does stays inside the sandbox and never touches my system.

## Setting It Up

I'm a Docker Captain, so I set this up on macOS with sbx v0.51.0 and the current Zed release. You need three things: the sbx CLI, Zed, and a Claude account. Docker Desktop isn't required because sbx runs sandboxes on its own.

Docker publishes a kit, `docker/sbx-kit-claude-acp`, that adds Claude Code's ACP adapter to the built-in claude sandbox. Create a project folder and spin up a sandbox in seconds. The sbx CLI mounts your folder at the same absolute path inside the sandbox, so the agent edits your real files and you watch the changes in Zed in real-time. Docker, packages, and anything else the agent installs stays inside the microVM.

The kit ships with a deny-all network policy that allows eight hosts, mostly Anthropic's API endpoints. During my setup, it blocked two things I needed: signing in with my Claude account and pulling base images from Docker Hub. I allowed those hosts with `sbx policy allow network`, and everything worked.

Open Zed's settings and add a custom agent server pointing to your sandbox. Use the full path to `sbx`, which `which sbx` prints, because Zed doesn't always inherit your shell's PATH. Pass `-i` and leave out `-t`. ACP runs over plain stdin and stdout, and a TTY corrupts the stream.

## Where This Matters

I gave the agent a simple task: build a Docker image called hello-sbx2, run it on port 3001, and curl it. The agent read both files and ran the entire thing in one terminal call. The thread started in Bypass permissions mode, so the agent ran commands without asking me each time. On my laptop, that would make me nervous. Inside a sandbox, it's exactly what I want.

I ran `docker ps` on both my host and inside the sandbox. My host had nothing running. The image, container, and build cache all lived inside the sandbox. Running `sbx rm zed-demo` removes them along with the entire microVM.

This is where the security model clicks for developers who work with untrusted code. You can let agents run integration tests, build images, start databases, or run arbitrary scripts without watching every command. The blast radius is gone.

## The Bigger Picture

Docker Sandboxes represents a maturation in how we think about tool security. Rather than trying to sandbox individual commands or trust agents with your entire system, Docker gives each session its own isolated environment with its own container daemon. Files sync bidirectionally, so changes are visible immediately. Network access is explicit and auditable. Secrets can be injected without touching your machine.

The implications are significant for anyone running [AI agents in development workflows](https://mgks.dev/tags/ai-agents/). We've been choosing between convenience and safety. Sandboxes let us have both. This is especially important as agent capabilities expand and we ask them to do more complex things.

For teams, this opens new possibilities. You can run agents on shared resources without worrying about one agent compromising another's data or credentials. You can audit what each agent accessed. You can spin up temporary environments for experimentation and tear them down completely.

The setup I've described works with other ACP agents too. Docker also publishes `sbx-kit-codex-acp` for Codex. As the ecosystem grows, this isolation model will become table stakes for any [developer tool](https://mgks.dev/tags/developer-tools/) that runs untrusted code on your behalf.

The question isn't whether agents will become more capable and more integrated into our workflows. It's whether we'll demand the right security guarantees as they do.

Source: https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/