---
title: "Running Claude Code Safely: Why Sandboxes Matter More Than Permissions"
description: "Docker Sandboxes let you run Claude Code unattended with full isolation. Here's why the boundary between your machine and the agent is the real security model."
date: 2026-12-22 06:00:20 +0530
tags: rollup, open-source, ai-agents, sandbox, security
image: "https://images.unsplash.com/photo-1620712943543-bcc4688e7485?q=80&w=2065"
featured: false
---

I've watched developers struggle with the same problem: Claude Code is incredibly productive, but those permission prompts keep you tethered to your desk. A refactor with dozens of steps means dozens of approvals. So you use the --dangerously-skip-permissions flag to let Claude work while you grab coffee. Then you hold your breath.

Most of the time, nothing goes wrong. Claude handles the task flawlessly. But I think we've been framing the risk backwards. The flag itself isn't the problem. The problem is what happens when you use it without a proper boundary.

## Permissions Were Never the Security Model

Anthropics's own documentation recommends running Claude Code with --dangerously-skip-permissions inside a container, VM, or sandbox. That's not a contradiction. It's clarification. Those permission prompts you're skipping? They were never meant to be your security layer. They're a UX constraint. They keep you involved, but they don't actually prevent damage.

Consider what Claude Code can do in a session: read and edit files, run shell commands, install packages, call tools. It can run rm -rf. It can print your .env file into a debug log. It can read your ~/.ssh keys or ~/.aws credentials. If any of that runs on your machine unattended, permission prompts don't save you. A mistake or a prompt injection attack happens in the microseconds before you notice something wrong.

The boundary is what matters. If Claude Code can only reach what's inside the sandbox, a bad command breaks a disposable environment. A credential that was never in the sandbox can't leak from it.

## Why Containers Alone Aren't Enough

Docker containers are good for many things, but they share your machine's kernel. If something breaks out of the container, it lands on your host. For a session you're actively watching, that's probably fine. For one running overnight with --dangerously-skip-permissions enabled, it's not.

That's why I find microVMs interesting. Each one has its own kernel. The hardware literally separates the session from your machine. Docker Sandboxes runs Claude Code in its own microVM with its own kernel. Everything stays inside: shell commands, file edits, MCP servers, hooks. Your ~/.ssh keys, your credentials, your other repos never make it into the microVM. Claude Code only sees the project folder you explicitly share.

It's the difference between *hoping* nothing escapes and *knowing* it can't.

## The Practical Setup

Here's what I find elegant about this approach: it doesn't require Docker Desktop. The setup is four commands. You install the sbx CLI, give Claude Code a key, start the sandbox, and hand it a task. The microVM boots from a pre-built kit with Claude Code already installed, so it doesn't waste its first turns installing dependencies. You get straight to work.

There's one more detail I appreciate. If you store your Anthropic API key with sbx secret set, the sandbox adds the key to Claude Code's requests from outside the microVM. Claude Code uses your key without ever holding it. If a prompt injection tries to exfiltrate credentials, it's reaching for something that isn't there.

For developers working with [container orchestration and AI infrastructure](/tags/ai-agents/), this matters. The same boundary that protects individual Claude Code sessions can wrap other agents too. Copilot, Cursor, Codex, OpenCode - they all run in the same microVM model. If you use multiple agents, they all sit behind the same wall.

## Scaling the Boundary

Some tasks take longer than a laptop can stay open. You can run the same kit in Docker's cloud infrastructure, billed by the second. It's the same microVM, the same CLI, the same guarantees. A task that takes eight hours runs safely in the cloud while your machine stays offline.

I think this represents a shift in how we think about agent safety. It's not about better prompts or cleverer approval dialogs. It's about infrastructure. The right boundary, enforced at the kernel level, turns "dangerously skip permissions" from a loaded gun into a reasonable trade-off.

For anyone building with [AI agents and development workflows](/tags/developer-tools/), this is worth understanding. The question isn't whether to let agents run unattended. It's where you draw the line between what they can touch and what they can't. When that line is enforced by hardware, you can let them run.

The move toward agent infrastructure that's genuinely isolated, by default, suggests the industry is maturing past the permission-prompt era. That's both safer and far more useful.

Source: https://www.docker.com/blog/how-to-sandbox-claude-code/