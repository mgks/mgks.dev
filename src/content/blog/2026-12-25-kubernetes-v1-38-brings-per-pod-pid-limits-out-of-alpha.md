---
title: "Kubernetes v1.38 Brings Per-Pod PID Limits Out of Alpha"
description: "Kubernetes v1.38 introduces per-pod process ID limits, giving developers fine-grained control over resource isolation and security in multi-tenant clusters."
date: 2026-12-25 18:00:20 +0530
tags: rollup, open-source, kubernetes, container-security, resource-management
image: "https://images.unsplash.com/photo-1747920523600-bd6a3d064f4d?q=80&w=2070"
featured: false
---

When I first started working with Kubernetes at scale, one problem kept surfacing in every cluster review: how do you fairly distribute finite resources when your workloads have wildly different needs? Kubernetes v1.38 tackles a specific pain point I've watched operators struggle with for years - process ID (PID) limiting. And this time, they're giving that power directly to developers.

Since Kubernetes 1.14, cluster operators could set a node-level PID budget through kubelet's `podPidsLimit` configuration. The idea was sound: protect nodes from fork bombs and runaway processes by capping how many PIDs any single Pod could consume. But here's the rub - that limit applied equally to every Pod on the node. Run an untrusted AI agent sandbox next to your critical Fluent Bit log collector, and you face an impossible choice: raise the node limit and expose your infrastructure, or lower it and starve your essential services.

## The Gap That Needed Filling

I've seen this problem manifest in real production clusters. A platform team runs a mix of workloads: some high-trust internal services with generous requirements, some user-submitted code in sandboxed environments that shouldn't be trusted with unlimited resources. The node-level cap worked as a crude safety ceiling, but it lacked the nuance modern distributed systems demand.

Kubernetes v1.38 changes this by introducing the `PerPodPIDLimit` alpha feature. Now you can set `spec.resources.limits.pids` directly on a Pod. Important detail: this is a limit-only resource - there's no `requests.pids`. The kubelet then enforces the lower of two values: the Pod's requested limit and the node's `podPidsLimit`. A Pod can only restrict its budget further, never exceed the node administrator's ceiling.

The practical implications matter. If your node has `podPidsLimit: 4096` and an untrusted workload requests `limits.pids: 512`, that Pod gets exactly 512 PIDs. Period. The kernel enforces it. Any attempt to spawn more processes fails with `fork: retry: Resource temporarily unavailable`. Meanwhile, your infrastructure Pod runs with the full node budget if you don't set a limit on it.

## Real-World Scenarios This Unlocks

I think about three scenarios where this becomes genuinely valuable. First, containing untrusted workloads. An AI agent sandbox executing user-submitted code now gets a strict PID budget - say 256. If the agent is compromised and spawns a fork bomb, the damage stays within that Pod's cgroup. It can't exhaust PIDs system-wide or affect neighboring Pods. This is genuine security isolation, not just hope.

Second, protecting infrastructure Pods without compromising security elsewhere. Your Fluent Bit log collector runs alongside that sandbox with no `limits.pids` set. It gets the full node budget. Before this feature, there was no clean way to give infrastructure components breathing room while constraining untrusted workloads. You had to choose.

Third, multi-tenant clusters. Platform teams can now assign per-tenant PID budgets. High-trust teams get generous limits; low-trust teams get tight limits. The node ceiling still protects the system overall, but you've introduced meaningful resource isolation layers. This is the kind of fine-grained control that makes cluster-as-a-platform actually viable at scale.

## Implementation Details Worth Knowing

The valid range for `limits.pids` is 128 to 16384. The minimum of 128 is based on measured PID usage of multi-container Pods with exec probes and PreStop hooks - Kubernetes did the homework here. The maximum of 16384 reflects what they observe in managed environments. If your workload legitimately needs more than 16384 PIDs, per-pod limits won't help; you'd need to adjust the node-level `podPidsLimit` instead.

The feature integrates with Kubernetes' Node Declared Features framework. When enabled, the kubelet declares `PerPodPIDLimit` in `node.status.declaredFeatures`, and the scheduler places Pods with `limits.pids` only on supporting nodes. This prevents scheduling failures.

I'd recommend exploring this alongside other [container-security](https://mgks.dev/tags/container-security/) practices and your broader [resource-management](https://mgks.dev/tags/resource-management/) strategy. It's one piece of a comprehensive isolation story.

As this moves from Alpha toward Beta, I expect we'll see more sophisticated workload placement policies and tighter security policies built on top. The question isn't just 'can we limit PIDs' - it's 'how do we use this to build truly resilient multi-tenant systems?'

Source: https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/