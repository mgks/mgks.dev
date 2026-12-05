---
title: "Linux PSI Reveals the Hidden Cost of CPU Contention in Kubernetes"
description: "CPU utilization alone won't tell you if your workloads are waiting for CPU time. How Linux Pressure Stall Information changes how I debug latency issues."
date: 2026-12-05 06:00:20 +0530
tags: rollup, open-source, kubernetes, observability, performance-tuning
image: "https://images.unsplash.com/photo-1676825446819-284aad06dfdd?q=80&w=2070"
featured: false
---

I've spent countless hours chasing latency spikes in AI inference services, and I've learned that CPU utilization is a lying metric. A node reporting 100% utilization tells me nothing about whether tasks are actually waiting for CPU time. Two different scenarios can look identical to kubectl top while behaving completely differently under the hood.

That's why I became obsessed with Linux Pressure Stall Information, or PSI. It measures something utilization never can: how much time tasks spend ready to run but actually waiting for CPU. For latency-sensitive workloads, this distinction matters enormously.

## The Gap Between Utilization and Reality

I tested this myself on a Kubernetes node restricted to two CPUs. In my first run, I had one pod with two busy loops, each running on its own CPU. CPU utilization: 2001m (fully busy). CPU pressure: 0.33%. The loops rarely waited.

In my second run, I added two more pods with two loops each, so six loops now competed for the same two CPUs. CPU utilization stayed at 2001m. But CPU pressure jumped to 99.63%. Almost all the time, some loop was waiting for a turn.

Kubectl top showed identical CPU usage in both runs. PSI showed completely different stories. This is the blind spot I want you to understand: utilization doesn't measure contention.

PSI became stable in Kubernetes 1.36, exposed through the kubelet's Summary API and Prometheus metrics. The metric I focus on is `some.avg10`, which reports what percentage of the time at least one task was ready to run but waiting for CPU, averaged over the last 10 seconds. I use avg10 because it reacts quickly when workloads change, unlike the 60 or 300-second averages.

## What Pod-Level Pressure Actually Reveals

I noticed something unexpected when looking at individual pod metrics. In my single-pod run, the pod showed 1991m of CPU usage. But when I split that workload across three pods competing for the same resources, each pod dropped to 616-708m. The CPU consumption was lower not because the loops needed less CPU, but because they were sharing and getting throttled. Only pod-level PSI showed me this was happening.

This has real implications. If you're using pod-level metrics for autoscaling or performance analysis, CPU usage alone is incomplete. A pod showing low CPU usage might actually be waiting constantly while another pod monopolizes the CPUs. Your monitoring dashboard won't flag this as a problem, but your latency metrics will spike.

## The Throttling Trap

I tested one more scenario that surprised me. I took that same two-loop pod and added a CPU limit of 500m, then ran it on a node with three-quarters of capacity idle. Kubernetes was using only 12% of available CPU, but the pod experienced 75% CPU pressure.

Why? The pod's limit was throttling it even though spare capacity existed. The two loops hit their quota, got throttled by the cgroup scheduler, and had to wait. The container's throttling counter showed 1905 CFS periods since startup. This is a critical insight: not all CPU pressure comes from contention with other workloads. Sometimes it's self-inflicted through resource limits.

## Practical Debugging Strategy

For latency-sensitive services like mine, this changes how I investigate performance issues. I no longer look at utilization and call it done. I establish a baseline PSI reading for each workload during normal operation, then watch how it moves when latency increases.

I don't use universal PSI thresholds. What's normal for a batch job is a crisis for an API serving requests. Instead, I correlate pressure with latency in my application logs and traces. If latency spiked alongside CPU pressure, I'm looking at contention or throttling. If pressure stayed normal, I'm looking elsewhere, probably at external dependencies.

The value here is subtle but powerful. CPU utilization will max out at 100% and tell you nothing more. PSI continues to degrade gracefully, showing you exactly how bad the waiting situation is becoming. This is especially useful in multi-tenant Kubernetes clusters where you're trying to pack workloads efficiently without destroying latency.

I tested all of this on kind with Kubernetes 1.36.1, but the same logic applies to any Kubernetes cluster on a Linux host with cgroup v2 and PSI enabled. The kubelet exposes pod-level metrics through the Summary API and Prometheus endpoint.

The next time you see high CPU utilization but can't explain the latency spike, check pod-level PSI before adding more nodes.

Source: https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/