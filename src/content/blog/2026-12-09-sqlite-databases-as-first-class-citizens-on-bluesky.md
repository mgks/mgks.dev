---
title: "SQLite Databases as First-Class Citizens on Bluesky"
description: "dbshare.town shows how AT Protocol's PDS architecture enables decentralized file sharing without traditional hosting liability. A glimpse at the future of distributed apps."
date: 2026-12-09 18:00:20 +0530
tags: rollup, engineering, bluesky, at-protocol, decentralized-web
image: "https://images.unsplash.com/photo-1675897634504-bf03f1a2a66a?q=80&w=2070"
featured: false
---

Simon Willison just showed me something that genuinely excites me about the future of internet infrastructure: dbshare.town, a tool for sharing SQLite databases directly from your Bluesky Personal Data Server (PDS).

On the surface, it's a neat demo. You upload a database file, get a shareable link, and others can query it instantly in their browser using Datasette Lite. But the architecture underneath is what actually matters here.

## Outsourcing Liability, Not Just Hosting

Traditional file-sharing platforms face a painful reality: they're legally responsible for everything stored on their servers. If you run a service that hosts user files, you're suddenly dealing with DMCA takedowns, content moderation at scale, and the looming threat of liability for what others upload. It's why most file-sharing services either hire full legal teams or simply don't exist.

dbshare.town sidesteps this entirely. The actual SQLite database files don't live on dbshare.town's servers. They live on your PDS, which is typically hosted by Bluesky or another provider you choose. The dbshare.town service is just a tool and aggregator, like a search engine for databases rather than a host.

This distinction matters enormously. It means someone can build a genuinely useful file-sharing application without needing venture funding or legal counsel before launch. The complexity of content moderation moves to where it belongs: between you and your PDS provider, who already has terms of service and infrastructure for handling disputes.

## The Technical Elegance

What makes this work is AT Protocol's commitment to experimentation beyond social media. Most people think of AT Protocol as Twitter-replacement infrastructure, but the underlying Personal Data Server (PDS) can store anything, and Bluesky's CORS configuration allows client-side web apps to fetch files directly from your PDS.

When you upload through dbshare.town, your browser talks directly to your PDS using the `com.atproto.repo.uploadBlob` method. No proxy, no middleman. The app never touches your data in flight. This is the kind of architecture I've been hoping to see emerge from the decentralized web space.

The new Spaces mechanism, which entered public beta in December, adds another layer. It lets you mark specific database collections as private, then grant access to other AT Protocol users or groups. You maintain full control, your PDS provider enforces the permissions, and the sharing application remains a dumb interface.

## Why This Matters for Developers

I keep thinking about the implications here. Right now, if you want to build a service that lets people share files, you're locked into a few patterns: you become a hosting provider yourself (expensive, risky), you use someone else's infrastructure like S3 (vendor lock-in), or you don't build it at all.

dbshare.town suggests a third path. Build tools that enhance and aggregate user data that lives elsewhere, controlled by users themselves. The economic incentives suddenly change. You're not paying for storage, you're not hiring moderators, you're not afraid of lawsuits. You're just making something useful.

This approach could spawn a whole category of applications I haven't seen yet. What if you could build YouTube-style communities where videos are hosted on users' PDSs? What if you built collaborative document tools where the actual documents live on each contributor's server?

## The Practical Reality Check

There's still friction. You need to understand AT Protocol to use this meaningfully. The URLs are ugly. Most people won't self-host a PDS, so they're still trusting Bluesky to some degree. The ecosystem is small.

But none of that is fundamental. It's plumbing. The real innovation is the permission model and the liability shift.

I'm watching this space closely because I think we're seeing the early shape of what application architecture looks like when you decouple data storage from application logic. It's not new conceptually, but AT Protocol's design actually makes it feasible and economical in ways past attempts haven't.

The question now is whether this pattern can scale beyond databases and niche use cases into something that changes how we build applications fundamentally.

Source: https://simonwillison.net/2026/Dec/9/dbshare-town/