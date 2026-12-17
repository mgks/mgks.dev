---
title: "Privacy by Design: Why Developers Must Care About Civil Liberties"
description: "Michael Kranz from the ACLU explains how engineers can build systems that protect privacy and civil rights without sacrificing observability or oversight."
date: 2026-12-17 06:00:20 +0530
tags: rollup, software-engineering, privacy, civil-liberties, system-design
image: "https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?q=80&w=2070"
featured: false
---

I recently listened to a conversation between Ryan and Michael Kranz, director of engineering at the ACLU, and it shifted how I think about my work as a developer. We spend so much time optimizing for performance, scalability, and observability that we often don't pause to ask: at what cost?

The tension Michael highlighted is deceptively simple but profound. System observability is essential. We need logs, metrics, traces, and dashboards to understand what's happening in production. But somewhere between "I need to know my systems are healthy" and "I can track every user action in granular detail," we've crossed into surveillance territory. And many of us don't even realize it.

## Observability Isn't Surveillance, But It Can Become It

Here's what troubles me: the infrastructure that enables good engineering can easily become the infrastructure for harmful monitoring. The same logging pipeline that helps you debug production issues can be repurposed to track individual behavior patterns. The same telemetry that optimizes your API can expose sensitive user movements. We've built powerful observability tools without always asking who gets access to them and what they can infer from them.

This isn't a theoretical problem. It's happening now. Companies collect location data, browsing history, purchase patterns, and health information with the justification that it "optimizes their service." Some of this data is sold. Some is breached. All of it represents a steady erosion of privacy that we, as an industry, have enabled.

Michael's point resonated with me: protecting civil liberties in technology requires friction and human oversight. We need to deliberately slow down, add friction to systems that could harm privacy, and ensure that humans are making decisions about what gets tracked and stored.

## The Role of Engineers in Defending Rights

I think we sometimes underestimate our influence. Product managers decide what to build. Executives decide strategy. But engineers decide how to build it. We decide what data to collect, how long to retain it, who can access it, and how to delete it. Those are choices that directly impact people's freedoms.

I've started thinking about privacy as a design constraint, similar to latency or throughput. When I architect a system, I ask: What's the minimum data we need to collect? What's the minimum time we need to retain it? Who actually needs access? Can we aggregate or anonymize this? Can we add verification steps before sensitive data is queried? These questions feel like friction, but that friction is a feature, not a bug.

There's also a practical angle here. Privacy breaches are expensive. Regulatory fines are expensive. Lawsuits are expensive. User trust, once lost, is nearly impossible to rebuild. If you think about privacy as a risk management problem alongside security, it starts to make business sense alongside the moral imperative.

## What This Means for Our Industry

The ACLU's work on civic technology shows that it's possible to build powerful tools while respecting individual rights. It requires asking harder questions earlier in the process. It means involving security and privacy experts alongside product and engineering teams. It means sometimes saying "no, we shouldn't build this feature the way it's being requested."

I've been exploring how we can better understand the intersection of data, privacy, and power structures in technology. The relationship between [privacy by design](https://mgks.dev/tags/privacy/) and organizational culture is crucial. Teams that prioritize privacy from day one build differently than teams that bolt it on later.

It also means we need better frameworks for thinking about data minimization and human oversight in [system architecture](https://mgks.dev/tags/system-design/). What does it look like to build observability that doesn't cross into surveillance? What safeguards can we implement? How do we audit our own systems to ensure they're being used as intended?

The conversation with Michael made me realize this isn't some future problem we'll solve when we have more time. It's happening now, in systems we're building today. Every engineering decision around data collection, retention, and access is a choice about whether we're building tools that empower people or tools that surveille them.

I don't think the answer is to never collect data or to avoid building observability. That's not realistic or useful. The answer is to build with intention, with constraints, and with the understanding that the systems we create have real consequences for real people's freedoms and rights.

Source: https://stackoverflow.blog/2026/12/15/data-is-a-civil-liberties-issue/