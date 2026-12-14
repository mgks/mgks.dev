---
title: "When Agent Communication Beats Independent Votes"
description: "Testing whether multi-agent LLM systems solve problems faster or better when they share evidence. Practical laptop experiments measuring the real cost of coordination."
date: 2026-12-14 12:00:20 +0530
tags: rollup, artificial-intelligence, multi-agent-systems, llm-optimization, agent-swarms
image: "https://images.unsplash.com/photo-1675897634504-bf03f1a2a66a?q=80&w=2070"
featured: false
---

Part 2 of my agent swarms series tackles a question that's been nagging me since we got four tiny models to sort numbers together: does communication actually help, or are we just burning tokens on coordination overhead?

In Part 1, we showed that agents could learn to collaborate when information was split across them. But that felt contrived. No single agent could see everything, so we had no baseline to measure against. This time, I want to know when it's worth the token cost to make agents talk at all.

## The Real Question: Tokens Spent vs. Answers Improved

I'm running the same questions three ways, each with the same generation budget. First, one agent gets the full token cap. Second, four independent agents vote. Third, four agents share evidence on a message board before voting. The question is simple: at equal token cost, does sharing lead to better answers? Or does it just redistribute compute without improving outcomes?

The sketch I keep coming back to shows what we're after. Higher accuracy is obvious. But moving left on the chart, using less wall-clock time to reach the same quality, matters just as much. Teams beat solo attempts when the gains from sharing outweigh the cost of coordination.

I'm using the evaluation ladder from He et al.'s work on recursive collective intelligence. Level 1 is easy: beat a single solo attempt. Level 2 is tougher: beat the independent vote with the same token budget. Level 3 is the bar I actually care about: beat pass@n, where you get credit if any of the independent attempts produced a correct answer. If a team clears level 3, it's doing something the independent runs couldn't, even with perfect hindsight.

## What We Learned from HiddenBench

I ran the first experiment on HiddenBench, a benchmark where agents get clues pointing toward plausible wrong answers. Each agent starts with different private evidence. With a simple message board where agents could share facts, the team scored 36.9% accuracy. That beat the independent vote, which was weaker than I expected. But when we enforced a rule that agents could only post facts, not opinions, accuracy jumped to 95.9%.

This detail matters more than it sounds. When agents post raw evidence without commentary, they can't accidentally steer teammates toward shared delusions. The team spent roughly equivalent to 6.2 solo attempts on the facts-only protocol, versus 8.6 on the ordinary blackboard. Both beat a solo agent given all facts at equal budget. The difference: filtering what gets shared.

Across He et al.'s six benchmarks where every agent saw the same information, debate and coordinators scored at or below the token-matched vote. Communication doesn't help when everyone starts equal. It helps when information is split and needs combining.

## Parallelism and Latency Matter

One of my favorite findings: General Reasoning's Avalon-M1 reached 96.7% on AIME 2026 questions in about 10 minutes using an 8-agent setup. A solo agent with the same token budget took 32 minutes. Same accuracy, 3x faster. But we can't yet separate how much speedup came from parallel work versus communication benefits. I need to compare independent agents running in parallel against coordinated teams.

This pushes me toward a second evaluation frame I hadn't fully appreciated before: same deadline, different quality. If I give three setups 10 minutes to solve as many HiddenBench questions correctly as possible, which reaches the highest accuracy? Code benchmarks work even better for this. I can grade submissions by test pass rate and watch how long each setup takes to reach 70%, 80%, 90% thresholds.

## Running the Experiment Locally

I set up a quick-start for developers to run this on a laptop. Install uv and llama.cpp, download a 2.5GB quantized Qwen 3.4B model, then run the swarm on 60 test questions split between 64-token and 128-token caps. The script compares serial solo, independent vote, and Team@4 with a message board. After the first run, you can inspect which clues agents posted and whether reading the board changed the final answer.

What surprised me most: on a single development question, the independent vote sometimes picked wrong even though one agent got it right. Pass@4 (would any of the four agents have been correct?) was true, but the majority pushed the wrong answer. With the board, agents could share the evidence behind their pick. It didn't always change minds, but it changed often enough to matter.

## The Implication for Builders

If you're building multi-agent systems, this means [agent communication](/tags/distributed-inference/) only wins when two things are true: information is split, and sharing it costs less than the accuracy gain. It also means you need to design what gets communicated carefully. Raw facts beat opinionated summaries. Split tasks where agents can't see each other's work beat homogeneous problems where everyone reasons from the same input.

The latency story opens another door. I can get better answers at the same token budget, but the real win for production systems might be faster time to reasonable quality under real deadlines, not necessarily token-matched theoretical budgets.

This moves the question from "can agents collaborate?" to "when does collaboration save us time and accuracy in real deployment scenarios?" That's a more interesting problem.

Source: https://huggingface.co/blog/training-swarms-part-2