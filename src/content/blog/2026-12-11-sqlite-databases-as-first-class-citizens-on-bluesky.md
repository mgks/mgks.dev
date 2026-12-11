---
title: "SQLite Databases as First-Class Citizens on Bluesky"
description: "dbshare.town shows how AT Protocol's PDS architecture enables decentralized file sharing without hosting liability. A glimpse at the future of distributed apps."
date: 2026-12-11 06:00:21 +0530
tags: rollup, engineering, bluesky, at-protocol, decentralization
image: "https://images.unsplash.com/photo-1451187580459-43490279c0fa?q=80&w=2072"
featured: false
---

Simon Willison just shipped something that made me pause: a way to share SQLite databases directly from your Bluesky Personal Data Server, with zero involvement from a central hosting platform. It's called dbshare.town, and it represents a subtle but significant shift in how we might build file-sharing applications.

The magic here isn't the SQLite part. It's that the actual database files live on your PDS, not on dbshare.town's servers. The application is merely a discovery and UI layer. When you click "Open in Datasette Lite," you're fetching the file directly from Bluesky's infrastructure, through a stable URL anchored to your identity and content hash.

## Hosting Without the Liability

This is the part that actually matters for developers. Running a file-hosting service has teeth. DMCA takedowns, copyright disputes, abuse reporting, storage costs, bandwidth bills, legal review. Mastodon instance operators deal with this constantly, and it's exhausting.

With dbshare.town's approach, the liability pyramid flips. Your PDS provider (likely Bluesky) handles the content moderation and legal complexity. dbshare.town handles aggregation and tooling. You handle your own files and their permissions. No single actor bears the full weight.

This matters because it means more people can build file-sharing applications without needing a legal budget or a venture capital runway. The barrier to entry just dropped significantly.

## The Authentication and Authorization Story

What I found particularly elegant is how the permissions model works. When you sign into dbshare.town with your AT Protocol handle, it redirects you to Bluesky for authentication, then requests specific scopes. I can see exactly what it's asking for: the ability to write to `town.dbshare.*` collections on my PDS, to upload SQLite files and images, and to access the new Spaces feature for private databases.

Notice what it's NOT asking for: access to my posts, my follows, my messages. The granularity here is intentional and enforceable. If a malicious app requests broader scopes, users can see it and reject it. This is [significantly more transparent than OAuth flows on traditional social platforms](https://mgks.dev/tags/auth/).

The Spaces mechanism, which hit public beta in December, adds another layer. It's essentially a private namespace within your PDS that you can selectively grant access to. Perfect for sharing databases with specific collaborators without making them public.

## Why This Architecture Scales

Here's what gets me excited: the actual file upload happens directly from your browser to your PDS, not through dbshare.town's servers. The application uses `com.atproto.repo.uploadBlob` with CORS-enabled endpoints. No bandwidth costs for the aggregator. No storage costs. No bottleneck.

Scale this idea outward. Someone could build a photo gallery app. A document storage service. A code snippet repository. A music sharing platform. Each one would be a thin UI layer on top of AT Protocol's infrastructure, with the actual files distributed across users' own servers.

This is what protocol-first architecture enables. We've been thinking about decentralization mostly in blockchain terms, but [the AT Protocol's approach to distributed systems](https://mgks.dev/tags/decentralization/) suggests a quieter, more pragmatic path: let users own their data, apps aggregate and organize, infrastructure providers handle the heavy lifting.

## The Open Questions

I do wonder about discoverability and trust. If I find a database on dbshare.town, how do I know it's legitimate? How do I know it's not compromised or outdated? Traditional hosting platforms at least have a single point of accountability. Here, that responsibility is distributed.

There's also the network effect problem. For this to feel natural, most AT Protocol PDS providers need to expose CORS-friendly blob endpoints. Right now it works, but standardization would help.

The bigger picture is that we're watching the infrastructure for "post-platform" applications emerge in real time. Not blockchain-based, not requiring users to run their own servers, but genuinely distributed in a way that lets builders stay lean and users stay in control.

What happens when every piece of digital media we create is hosted on our own server by default, with applications merely providing the interface to access it?

Source: https://simonwillison.net/2026/Dec/9/dbshare-town/