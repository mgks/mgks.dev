---
title: "The Antigravity Custom Agent Tax: Silent Breaking Changes and Developer Trust"
description: "Antigravity quietly implemented a 4x quota multiplier for custom agents in v1.5.17 with no changelog or warning. Here's why this matters for your API budget and what it says about product transparency"
date: 2026-11-29 18:00:22 +0530
tags: rollup, engineering, api-pricing, ai-agents, product-decisions
image: "https://images.unsplash.com/photo-1485827404703-89b55fcc595e?q=80&w=2070"
featured: false
---

In late 1.5.17, Antigravity implemented a silent, undocumented change: custom agents now consume exactly 4 times the Gemini quota compared to default agents. The same minimal no-tools custom agent that worked fine in 1.5.16 now drains a 5-hour quota in 45 minutes instead of 4-5 hours. No release notes. No changelog entry. No warning before the first request. No line item in the usage dashboard.

I watched this unfold across forums and issue threads, and the pattern was striking: developers reporting quota burn rates 4x higher, Antigravity closing the issue as "intentional," and then... silence.

## Why This Matters Beyond the Dollars

The quota multiplier itself might be defensible. What isn't defensible is the execution. This wasn't a gradual rollout with warnings. It wasn't announced in release notes. It wasn't even explained in the closed issue. Users simply woke up to their quotas vanishing at quadruple speed.

This is a trust problem dressed up as a technical decision.

Antigravity's own documentation recommended custom agents as a cost optimization strategy. The blog post suggested that moving agent logic into `.agents/` reduced context overhead and saved money. Then they silently taxed that exact pattern and called it "intentional."

Developers aren't angry about the multiplier existing. They're angry about discovering it the hard way, mid-project, with their quota half-drained and no explanation in sight.

## The Unanswered Questions

The most telling part of this whole situation is what *wasn't* answered. When users asked "why does a custom agent with zero tools and no subagents cost 4x," the response was essentially: use the default agent instead, put your logic in AGENTS.md, problem solved.

That's not an answer. That's a redirect.

If the concern is infrastructure costs, say so. If it's about preventing abuse (turning a subscription into an API proxy), name the abuse pattern and target it. If it's about steering users toward preferred architectures, do that openly.

Instead, Antigravity implemented a hidden tax and marked the issue closed. Users are left guessing whether this is a performance cost, a licensing decision, or a soft deprecation of custom agents entirely.

I spent time last week reviewing [api-pricing](https://mgks.dev/tags/api-pricing/) strategies for different AI platforms, and what strikes me is how transparent the good actors are. They show you the meter before the meter runs. They break down charges. They announce changes. When AWS launches a new pricing tier, there are blog posts weeks in advance. When OpenAI adjusts rates, it's in the changelog.

## What This Pattern Signals

Silent breaking changes erode the foundation of developer trust. They signal that the platform optimizes for opacity over transparency. They make cost planning impossible. They turn API documentation into a liability: if following the recommended patterns gets you silently taxed, what's the point of recommendations?

Several developers mentioned that Anthropic (a competing platform) made a similar move recently, and the comparison is sharp: at least Anthropic documented it. Antigravity's approach feels less like a policy decision and more like a gotcha.

If you're using custom agents in Antigravity today, you need to audit your usage. Check your quota burn rates. If you're on v1.5.17 or later and using `--agent`, you're probably paying 4x the documented rate. The `/usage` endpoint won't tell you this: it doesn't itemize the multiplier.

The fix exists: disable custom agents by default, migrate users to built-in subagents, announce the change *before* shipping it. That's the bar for not breaking user trust. It's not a high bar.

What's remarkable isn't that Antigravity found a reason to adjust pricing. What's remarkable is that they found a reason to adjust pricing and then hid it in the code, only surfacing it when users complained. That's the choice that will cost them more than any quota multiplier ever could: the choice to treat transparency as optional.