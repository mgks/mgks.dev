---
title: "Security Left: How to Trust AI-Generated Code in Production"
description: "AI agents write code faster, but they introduce new security risks. Here's how GitHub's layered security approach helps developers catch vulnerabilities before shipping."
date: 2026-12-07 12:00:20 +0530
tags: rollup, open-source, ai-security, devsecops, code-generation
image: "https://images.unsplash.com/photo-1581090464777-f3220bbe1b8b?q=80&w=2070"
featured: false
---

I've been watching AI agents accelerate software development across teams, and there's a tension nobody talks about enough: speed and safety are pulling in opposite directions. When your coding agent finishes a task in minutes, the instinct is to ship it. But that green test suite and plausible-looking code don't tell you if what you're sending to production is actually secure.

GitHub's data from January to October 2026 shows 200 million vulnerabilities detected - a 100% year-over-year increase. That's not just noise. It reflects a real problem: AI-generated code at scale introduces new attack surfaces faster than traditional development ever did. SQL injection, exposed secrets, nonexistent dependencies - these aren't hypothetical risks anymore.

## The Agent Doesn't Know What It Doesn't Know

Consider a practical example. Your AI agent updates a PHP search endpoint and builds the database query by inserting user input directly into the SQL string. Tests pass. The search works. But that code is vulnerable to SQL injection - an attacker could craft input that changes the query itself and access your data.

Reading every line of agent-generated code to catch this is impractical. You need security analysis that runs where you work, not as a separate audit weeks later.

I think about this problem in layers. The first layer starts locally, before you even open a pull request. GitHub's `/security-review` command in the Copilot app or VS Code runs on your active changes and returns prioritized findings with remediation suggestions. It's focused - not a full repository audit - and it's conversational. You can ask Copilot to explain why it flagged something or test a fix in your working copy before committing anything.

For that PHP endpoint, the local review would flag the SQL injection risk and suggest parameterized queries as a fix. You apply it, verify ordinary searches still work, and confirm that crafted input can no longer manipulate the query. That's a checkpoint before code review even happens.

## Pull Requests Aren't the Last Line of Defense

The pull request is the next checkpoint, but it has its own weakness: reviewers can suggest and commit changes themselves, introducing new risks. This is where CodeQL and AI-powered scanning work together. CodeQL covers certain languages deeply. AI scanning extends coverage to languages outside CodeQL's scope and catches additional vulnerability patterns. On pull requests, both run before merge.

But here's what most teams miss: pull request checks only examine code that's new or changing. Older code can sit unchecked for months or years. That other part of your application that builds database queries the same vulnerable way? Nobody's changed it, so no pull request will ever review it.

This is where I think the industry has been getting security wrong. We focus on what's new and forget what's old. GitHub's Standard AI Scan on the repository's default branch breaks that pattern. If you have write access, you can run it once and let it search the project intelligently, selecting files and functions to examine within a time budget. It works across languages CodeQL supports and those it doesn't.

When findings appear, they go into the same backlog as CodeQL alerts. Duplicates get suppressed. You can assign them, link issues, and work through them alongside your regular development. No separate tool, no context switching.

## When Normal Security Isn't Enough

For most work, these checks provide enough coverage. But some situations demand more: a critical release, a security audit, a high-stakes deployment. Deep Scan, powered by Microsoft's Codename MDASH and currently in private preview, is designed for those moments. Like Standard AI Scan, you trigger it with a click. Unlike standard scanning, it's intended to be thorough without practical time limits.

All three - CodeQL, Standard AI Scan, and Deep Scan - share the same backlog and come with fix suggestions. This matters because it means security findings become actionable work rather than abstract alerts. Agentic autofix helps you turn findings into fixes within your existing workflow.

I think about this as "shifting security left" in the age of AI. It's not about adding more tools. It's about weaving security checks into the moments where developers actually write and ship code: locally before review, on pull requests before merge, across the codebase regularly, and exhaustively when stakes are high.

No single green check certifies your codebase as secure. But together, these layered approaches give you more chances to find issues and a clearer path from finding to fix. That's the model that works when AI is writing more code than ever before.

Source: https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/