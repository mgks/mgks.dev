---
title: "kubectl user preferences graduate to stable in Kubernetes 1.38"
description: "Kubernetes 1.38 stabilizes kuberc, letting developers customize kubectl behavior safely without breaking existing scripts or workflows."
date: 2026-12-23 00:00:20 +0530
tags: rollup, open-source, kubernetes, devops, cli-tools
image: "https://images.unsplash.com/photo-1534998158219-e4b687b062c4?q=80&w=1674"
featured: false
---

I've always appreciated Kubernetes' commitment to backwards compatibility. It's rare in the open-source world to see a project maintain such strict guarantees about API stability across versions. But there's a flip side to this coin: sometimes the maintainers have to hold back improvements that would genuinely protect users from shooting themselves in the foot.

Enter kuberc, kubectl's new user preferences system that just graduated to stable in Kubernetes 1.38. This is a small feature that solves a surprisingly real problem in my daily workflow.

## Customization Without Breaking Everything

The core tension here is elegant: how do you make kubectl safer for newcomers without breaking the shell scripts that experienced users have written over years? The answer kubectl's SIG CLI team landed on is letting each user opt into safer behavior independently.

Think about it. When you run `kubectl delete`, there's no confirmation prompt by default. This makes sense for scripts, but it's terrifying for humans at 3 AM. With kuberc, you can set `--interactive=true` as a default for delete operations. Your CI/CD pipelines keep working because they can still pass `--non-interactive` explicitly. Everyone wins.

I've been using the beta versions of kuberc for a few months now, and what strikes me is how thoughtfully it's designed. The file lives at `~/.kube/kuberc` and kubectl can even generate it for you with sensible defaults. Running `kubectl kuberc view` will offer to create the file if it doesn't exist, with Kubernetes' recommended safer settings already included.

## Three Pillars of Customization

The feature breaks down into three main categories: aliases, defaults, and credential plugin policies. Each solves a different pain point in the kubectl experience.

Aliases are the most intuitive. You can define shortcuts for commands you run constantly. I've already set up `kubectl gj` as shorthand for `kubectl get -o=json`. It's a tiny quality-of-life improvement that compounds when you're running dozens of commands daily. This is similar to how developers [customize their shell environments](/tags/cli-tools/) to match their mental models.

The defaults section lets you configure command-specific behavior globally. Beyond the safety-focused examples like `--interactive=true` for delete, you can customize other commands too. I find this particularly useful for `kubectl apply`, where server-side apply has become my preference.

## Security Through User Control

What impressed me most is the credential plugin policy system. This graduated alongside the main feature and addresses a real security gap. Credential plugins can execute arbitrary binaries to authenticate with your cluster. Without restrictions, that's a potential attack vector.

Kubernetes gives you three options: DenyAll (most restrictive), AllowAll (original behavior), or a whitelist approach. I'd strongly recommend DenyAll unless you have a specific reason otherwise. It follows the principle of least privilege that [security-conscious infrastructure teams](/tags/devops/) have been advocating for years.

## The Bigger Picture

What I find remarkable about kuberc graduating to stable is what it signals about Kubernetes' maturity as a platform. We're past the phase of raw capability building. The project is now focused on the human factors: how developers actually interact with these systems, what mistakes they make, and how we can guide them toward safer defaults without removing their agency.

This approach mirrors a broader industry shift. Tools like `rustc` with its opinionated warnings, or cloud CLIs with safety guards built in, show that good defaults and user preferences aren't optional niceties. They're critical features.

The kubectl team could have simply added a global flag to make delete interactive everywhere and broken countless scripts. Instead, they created a mechanism that lets each user decide what trade-offs make sense for their context. That's mature software design.

If you're running kubectl regularly, I'd recommend generating a kuberc file and exploring what options resonate with your workflow. The official documentation is comprehensive, and you can always use `kubectl -v=5` to debug what's happening if something feels off.

The Kubernetes project is explicitly asking for feedback too. The SIG CLI team meets every other Wednesday, and they're active on their Slack channel. If you have ideas for what else kuberc should support, they want to hear it.

This might seem like a small feature in the grand scheme of Kubernetes' massive ecosystem, but I think it represents something important: the recognition that making infrastructure tools truly accessible means respecting how different users want to work.

Source: https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/