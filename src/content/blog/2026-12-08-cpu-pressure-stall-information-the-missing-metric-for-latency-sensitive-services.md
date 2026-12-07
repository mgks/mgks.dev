---
title: "CPU Pressure Stall Information: The Missing Metric for Latency-Sensitive Services"
description: "Linux PSI metrics in Kubernetes reveal CPU contention that utilization metrics hide. Essential for debugging latency in inference and real-time workloads."
date: 2026-12-08 00:00:20 +0530
tags: rollup, open-source, kubernetes, performance-tuning, observability
image: "https://images.unsplash.com/photo-1680783954745-3249be59e527?q=80&w=1064"
featured: false
---

I spend a lot of time chasing performance ghosts in latency-sensitive AI inference services. CPU utilization is always my first stop, but it lies. Two tasks running cleanly on two CPUs looks identical to six tasks thrashing over the same CPUs to kubectl top. Both show 100% utilization. Both are wrong in different ways.

Then I discovered Linux Pressure Stall Information (PSI), and it changed how I diagnose these problems.

## Why CPU Utilization Isn't Enough

Here's the fundamental problem: CPU utilization measures whether your CPUs are busy, not whether your workload is waiting. A node fully utilized can be either efficiently packed or completely contended. Without PSI, I had no way to tell the difference.

I ran an experiment in a kind cluster restricted to two CPUs. In one scenario, I ran one pod with two busy loops, each getting its own CPU. In another, I ran three pods with six busy loops competing for those same two CPUs. Both showed 2001m of CPU usage. But the first had 0.33% CPU pressure, while the second hit 99.63%.

Same utilization. Wildly different contention.

PSI measures how much time at least one task was ready to run but couldn't get CPU time. The metric reports this as "some", broken down into 10, 60, and 300-second rolling windows. I focus on avg10 because it reacts quickly when workloads shift. When that number spikes from under 1% to nearly 100%, something fundamental changed even if kubectl top didn't budge.

## The Pod-Level Discovery

What really caught my attention was pod-level PSI. When I looked at individual pod metrics in the three-pod scenario, each pod reported between 69% and 99.73% CPU pressure, even though kubectl top showed each using only 616-708m. The CPU wasn't truly available to them. They were being strangled.

This is crucial for debugging. When latency creeps up in production, I'd normally suspect processing overhead or downstream dependencies. But if pod-level CPU pressure spikes at the same moment, contention is the culprit. Application metrics alone would never tell me this.

## CPU Limits as a Hidden Contention Source

I also tested what happens when you combine CPU limits with node capacity. One pod with two busy loops, 500m CPU limit, on a node with 1.5 CPUs idle. kubectl top showed 12% utilization (Kubernetes counts all four machine CPUs as capacity). But the node's CPU pressure averaged 75.23%.

The pod wasn't competing with other workloads. It was competing with its own limit. CFS throttling had kicked in 1905 times. This is a different problem than you'd solve by adding node capacity. The bottleneck is the quota, not the hardware.

This distinction matters enormously for inference services. I could spin up more nodes and still not fix latency if the real issue is misconfigured limits.

## Putting It Into Practice

I wouldn't set a universal PSI threshold. What's acceptable for a batch job is disastrous for a latency-sensitive API. Instead, I'd establish a baseline for each workload and watch for deviations. If CPU pressure rises while latency climbs, I know contention is contributing. If it stays flat, I look elsewhere.

Kubernetes exposed PSI through the kubelet Summary API starting in v1.36, and Prometheus users can scrape it from the /metrics/cadvisor endpoint. Pod-level PSI is under .pods[].cpu.psi. It's finally accessible without custom kernel inspection.

The bigger implication here is that observability has a blind spot. We've optimized for utilization metrics because they were easy to export. But utilization is an incomplete signal. For services where latency matters, PSI should be as standard as CPU usage itself. We're missing real problems in production because we're only measuring half the story.

The next time I see latency increase without obvious resource exhaustion, PSI will be my first question, not my last resort. That changes what gets investigated, what gets fixed, and ultimately what services actually perform.

Source: https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/