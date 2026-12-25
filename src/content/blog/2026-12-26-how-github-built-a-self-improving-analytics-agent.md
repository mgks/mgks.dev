---
title: "How GitHub Built a Self-Improving Analytics Agent"
description: "Exploring Qubot, GitHub's AI agent that learns from real usage patterns to improve accuracy on complex data questions without manual intervention."
date: 2026-12-26 00:00:20 +0530
tags: rollup, open-source, ai-agents, machine-learning, devops
image: "https://images.unsplash.com/photo-1739805591936-39f03383c9a9?q=80&w=2073"
featured: false
---

GitHub recently shared something fascinating about how they're building intelligence into their internal tooling. They created Qubot, an AI-powered analytics agent that answers questions about their data warehouse. But here's what caught my attention: they didn't just deploy it and call it done. Instead, they built two automated learning loops that let Qubot improve itself between requests.

I think this represents a meaningful inflection point in how we think about AI agents in production. We're moving past the era of static AI tools toward systems that actively learn from their failures and successes.

## The Problem with Context Windows

Qubot started as a Copilot-powered agent that could retrieve data and answer questions. The initial version worked, but it had limitations. The real insight they were after lived in two places: the actual queries that GitHub engineers wrote daily, and the session logs from Qubot's own mistakes and retries.

Searching through months of history for every single question would be prohibitively expensive and slow. That's where the learning loops come in. They run asynchronously, independent of user requests, allowing Qubot to process far more historical data than it could while responding to someone waiting for an answer.

This distinction matters because it tells us something about scalable AI design. The best learning probably shouldn't happen in the hot path where latency matters. It should happen in the background, continuously accumulating evidence until patterns become clear.

## Two Learning Loops, Two Different Philosophies

The nightly automation builds a searchable library from queries GitHub engineers have already written. This is about capturing human expertise. When an engineer writes a query that solves a real problem, that's tacit knowledge worth preserving. Rather than storing raw SQL or KQL, they generate descriptions of what business problem each query solves. This makes queries findable by intent rather than syntax.

The system only stores these descriptions once per query fingerprint, preventing token waste on describing identical patterns repeatedly. When Qubot encounters a similar question later, it can reference these examples and adapt them. The results speak for themselves: accuracy on hard questions improved by roughly 20 percentage points with no meaningful increase in response time.

The weekly automation takes a different approach. It analyzes Qubot's session logs to find recurring failure patterns. Same errors, repeated user corrections, missing instructions, catalog gaps. When it finds patterns, it opens pull requests to fix them. One example: Qubot kept using stale table paths that the data catalog mentioned. The automation caught this, realized the documentation was out of date, and proposed fixes. Another time, it noticed KQL guidance assumed consistent column types across databases, which wasn't always true. Rather than let Qubot stumble repeatedly, the automation fixed the underlying instruction.

## Why This Matters for the Industry

The implications here stretch beyond GitHub's internal tooling. I see three important principles at work:

First, context matters more than scale. Both learning loops follow a strict principle: only include information that's truly useful. If an artifact wastes tokens or misdirects the agent, it gets discarded. This is ruthlessly pragmatic compared to how many AI systems work. We've trained ourselves to believe more data is always better. GitHub is proving that curated, high-signal context beats raw volume every time.

Second, automation can close the feedback loop without human intervention. Teams are busy. Reading through weeks of session logs manually is unrealistic. But an automated agent can spot patterns humans would miss, propose concrete fixes, and let humans review them asynchronously. This is [how to build effective automation into your development workflow](https://mgks.dev/tags/automation/), and it's scalable.

Third, self-improving systems need multiple feedback sources. Learning from successful queries and learning from failures are different signals. The nightly loop captures what works. The weekly loop captures what doesn't. Together, they create a balanced learning environment.

## The Broader Pattern

What GitHub is describing feels like a blueprint for how AI agents will work in production systems over the next few years. Not as one-shot tools, but as evolving systems that learn from their own operations. This connects directly to [how organizations are approaching AI in development workflows](https://mgks.dev/tags/ai-agents/). The question shifts from "does this AI tool work?" to "does this AI tool learn from its mistakes and improve over time?"

They're measuring success through an offline evaluation framework, testing hard questions alongside easy ones. That matters. Any agent can answer straightforward questions. The value emerges in handling edge cases and complex scenarios.

Qubot now has two ways to improve between requests. Every night it gains new examples. Every week it gets proposed fixes based on its own failures. Neither loop requires a human to manually intervene, yet both create meaningful improvement.

The question isn't whether your AI agents work today. It's whether they'll work better tomorrow.

Source: https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/