---
title: "How I Learned to Stop Worrying and Trust AI Agents in Production"
description: "Docker's approach to safe agent deployment: sandboxes, governance, and provenance. What it means for developers building with AI in 2027."
date: 2026-12-30 06:00:20 +0530
tags: rollup, open-source, agents, ai-governance, docker
image: "https://images.unsplash.com/photo-1555255707-c07966088b7b?q=80&w=2070"
featured: false
---

In March, I was adamant: AI agents would never get write access to my repos. Full stop. By December, my team of agents pushes signed commits daily, and I mostly make decisions. What changed wasn't my caution, it was the infrastructure.

I learned something hard this year: the question isn't whether to give agents access, it's how to give them access safely. And that distinction matters for everyone building in this space.

## The Shift from Gatekeeping to Governance

My March position came from a real place. The only tool I knew to keep agents in check was to keep them out entirely. But that's a false choice that slows down what agents can actually do.

What Docker shipped in 2026 changed my thinking: safe, governed compute that doesn't require handing agents your real credentials. Sandboxes run in microVMs with network and file policies. Credentials get injected on the way out, not stored inside. The agent never holds a token.

That's the architecture that made me comfortable. Not trust in the agent itself, but trust in the boundary between the agent and what matters.

## Three Pieces That Clicked into Place

Sandbox Kits v3 package an agent's tools, configuration, and permissions as an OCI image. Versioned. Signed. Shareable. That means you can audit what a setup does before it runs, and reproduce it next month. Network policy, file system policy, MCP tools, identity, permissions: all of it lives in code.

AI Governance applies rules once and they ripple across local sandboxes. Audit logs stream to your SIEM. By December, audit-only mode let us see what agents do before we enforce anything. That matters. You can watch, learn, adjust, and tighten without breaking the workflow.

Cloud Sandboxes mean the same setup runs on your laptop or on Docker-managed compute. A long-running job keeps going after you close the lid. That unlocked async workflows I didn't have before.

Built-in inference with open-weight models like GLM and DeepSeek arriving in December was the last piece. Agents run without API keys. Zero data retention through Docker. Local sandboxes stay free.

## What Changed About My Job

I hardly read code anymore. I write specs, say what done looks like, and make decisions. The hard part moved from writing code to deciding what to build and when it's finished. Most days I'm working with markdown documents, commenting on pull requests that agents opened, tweaking their approach through chat.

Project Narwhal, the Mac app in public alpha, made that workflow feel natural. Every agent gets its own sandbox. I work through chat, documents, PRs, and schedules. The agents act largely autonomously. Chat beats the prompt loop, the same way Slack beat email.

That shift has real implications. If this is where the industry is heading, then the premium skill isn't writing code faster. It's taste, specificity, knowing what done looks like, and catching when an agent is headed in the wrong direction.

## The Things That Hardened My Views

Slop is a real cost. I stopped reading AI-generated reviews this year because there were too many. I still won't read a document that smells of AI without human review. I want to know what the author thinks. I'd like a simple label on every document and PR: AI drafted, author reviewed. That transparency matters.

Isolation is a commodity now, but it only works if you layer it properly. A microVM stops an agent from wrecking your laptop. Network policy stops it from reaching what it shouldn't. Credentials that never enter the sandbox stop it from impersonating you. Identity and permissions stop it from acting beyond its scope.

Provenance is non-negotiable. Code that an agent writes looks like code I wrote. Comments, messages, API calls: they all look the same. We need cryptographic proof of which human, which agent, and which sandbox produced each one. Recent supply-chain attacks used imposter commits. With that level of proof, you audit everything, always.

## What This Means for Your Team

If you're on the fence about agents in production, this is worth understanding: the infrastructure exists now to do it responsibly. Versioned environments. Fine-grained permissions. Audit trails. Signed commits. Open-weight models without API keys.

You don't have to choose between speed and safety anymore. You can have both. The question is whether your governance layer is as thoughtful as your agent harness. As you explore agents this year, pay more attention to [ai-governance](https://mgks.dev/tags/ai-governance/) than to raw agent capability.

The move into 2027 is about building on the foundation Docker laid in 2026. If you're thinking about agents at your organization, start by asking not "can we trust this agent" but "can we audit what it does."

Source: https://www.docker.com/blog/my-2026-in-agents/