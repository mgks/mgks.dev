---
title: "Git at Scale: How Cloudflare Built 40 Million Repos for Agents"
description: "Cloudflare's Artifacts hit 40M repos in 90 days by abandoning monorepos for on-demand repository creation, powered by Durable Objects and TypeScript."
date: 2026-12-11 12:00:20 +0530
tags: rollup, cloud, git, infrastructure, ai-agents
image: "https://images.unsplash.com/photo-1655720828018-edd2daec9349?q=80&w=2064"
featured: false
---

I've been watching the infrastructure world shift beneath our feet, and Cloudflare's Artifacts announcement crystallizes something fundamental: we're not scaling Git anymore. We're scaling repositories themselves.

For decades, the industry's answer to Git scaling was predictable: make one monorepo bigger. Add more workers. Distribute the load. But Cloudflare took a completely different path, and after watching their numbers, I think they've spotted the future first.

## The Monorepo Myth

Major cloud providers are racing to rearchitect Git for agentic development. The conventional wisdom says: take one massive monorepo and make it handle thousands of agents, developers, and CI runners pushing and pulling simultaneously. It's a valid scaling problem, but it assumes the wrong unit of scale.

Cloudflare's insight is deceptively simple. Instead of one giant codebase, they let platforms spin up repositories on demand: a new repo for every project, every agent session, every task. The difference in what you optimize for is profound. With tens of millions of repositories instead of one, you stop caring about monorepo coordination and start caring about instant repo creation, isolation between repos, zero idle overhead, and programmatic access that doesn't require spinning up a container.

In 90 days, Artifacts grew to 40 million repositories, with 500,000 created daily. That's not incremental improvement. That's a different architecture winning.

## Why Durable Objects Were the Right Bet

Building this required rethinking infrastructure fundamentally. Cloudflare bet everything on Durable Objects: lightweight, single-threaded servers with embedded SQLite, addressable globally, and free when inactive.

This solves the hardest part of hosting Git at scale elegantly. Each repository gets its own isolated compute and database. A heavy push to one repo never starves another. Because Durable Objects handle writes sequentially on a single thread, conflicting branch updates don't require distributed locks. One succeeds, the other is cleanly rejected. Reads and writes stay perfectly synchronized.

I've spent years watching companies build separate lock services, consensus layers, and coordination systems for distributed Git. Cloudflare's approach makes all of that unnecessary. The architecture itself prevents the problem.

## The TypeScript Rewrite That Matters

What fascinates me most is their journey from Zig to TypeScript. When they launched Artifacts, writing gitty in Zig made sense. Manual memory management, small binary size, predictable performance within a 128 MB limit. It worked. But then they asked a question that most teams never ask: could we unify this?

They rewrote gitty as gitty-js in TypeScript, optimizing around true end-to-end streaming rather than language choice. Pushes arrive as Web Streams, decompressed chunk by chunk. Objects are indexed and verified on the fly without holding the entire push in memory. Clones stream the other direction, only producing data as fast as the client consumes it. V8's garbage collector reclaims temporary buffers automatically. AsyncLocalStorage tracks each push's staging state across async boundaries without manual threading.

They shipped both engines side by side, rolled out the new version across tens of millions of repositories without a data migration, and now all of Artifacts runs in one language. That's not just elegant engineering. That's a statement about where this industry is heading.

Most infrastructure teams still believe you have to choose between performance and developer velocity, between low-level control and team productivity. Cloudflare proved you can have both if you design the entire system around streaming and async-first patterns. That's something to pay attention to in [edge computing](https://mgks.dev/tags/edge-computing/).

## The Operational Implications

The numbers reveal what's actually happening on Artifacts. Direct API reads (readFile, readTree, readCommit) have grown over 200x since September, now serving 30 million operations daily. These operations are more common than git pull. Agents aren't just using Git for version control anymore. They're using it as a data layer.

Repo-scoped tokens, minted in the hundreds of millions monthly, hint at another shift. Traditional authentication assumes trust. One SSH key unlocks everything. For autonomous agents, that's a catastrophic risk model. Every sandbox needs its own ephemeral token locked to one repository. That's not a feature. That's a security primitive for agentic development.

Shallow forks also caught my attention. Copy just one commit's tree without history. Perfect for platforms starting users from templates or agents spinning up isolated branches. Git's model assumes history matters. Artifacts assumes iteration speed matters more.

## What This Means

I think we're watching the infrastructure layer adapt to a world where agents, not humans, are the primary Git users. The scale isn't coming from bigger teams or more developers. It's coming from applications that think in repositories instead of codebases.

The next question isn't whether your Git hosting can handle a monorepo with 10 million files. It's whether you can create 500,000 repositories in a day and keep them isolated, responsive, and secure. If you can't, you're building for yesterday's constraints.

Source: https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/