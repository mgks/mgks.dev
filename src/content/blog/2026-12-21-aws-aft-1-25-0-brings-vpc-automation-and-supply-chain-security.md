---
title: "AWS AFT 1.25.0 Brings VPC Automation and Supply Chain Security"
description: "Account Factory for Terraform now auto-provisions VPCs and enforces Terraform lock files. What this means for infrastructure teams managing scale."
date: 2026-12-21 00:00:20 +0530
tags: rollup, cloud, aws, infrastructure-as-code, cloud-security
image: "https://images.unsplash.com/photo-1518770660439-4636190af475?q=80&w=2070"
featured: false
---

I've been watching AWS Control Tower's Account Factory for Terraform (AFT) evolve, and the 1.25.0 release deserves attention from anyone managing multi-account AWS environments at scale. This isn't just incremental polish, it's addressing real friction points that infrastructure teams face daily.

## Network Setup, Automated

The first major addition is automatic VPC provisioning during account creation. Previously, you'd provision an account through AFT, then separately configure networking. Now you can define VPC parameters once - regions, CIDR ranges, availability zones, subnet counts - and every new account arrives network-ready.

I appreciate this because it eliminates a manual step that's easy to mess up. Someone forgets to provision a VPC, or they provision it with the wrong CIDR range, and suddenly you've got hours of troubleshooting. With AFT handling this, your golden path becomes more truly golden. The account factory approach means consistency across all provisioned accounts, which matters when you're operating at the scale where consistency breaks down without automation.

## Controls Without Baselines

The second organizational vending improvement is more nuanced but arguably more powerful: AFT can now vend accounts into controls-only organizational units. This means you can apply AWS Control Tower's compliance controls without forcing a baseline framework on the account.

Why does this matter? Not every workload needs the same baseline. You might have strict controls for financial systems but lighter frameworks for development or sandbox environments. This flexibility lets teams move faster within guardrails rather than forcing everyone into one-size-fits-all baselines. It's about giving your organization room to breathe while maintaining security posture.

## Supply Chain Security Gets Serious

The security improvements in 1.25.0 caught my eye more than the convenience features. Two new opt-in options address Terraform supply chain risks that most teams aren't even thinking about yet:

First, AFT can verify the Terraform CLI against SHA256 or SHA512 checksums. This prevents compromised or tampered Terraform binaries from executing your infrastructure code. It's the kind of defense-in-depth thinking that matters more each year as supply chain attacks become more sophisticated.

Second, you can enforce Terraform dependency lock files. Lock files ensure provider versions stay consistent between your local development environment and AFT's execution environment. This prevents the classic gotcha where "it worked on my machine" but fails in production because a provider updated between runs.

These controls being opt-in and off by default is pragmatic. Many teams don't need them yet, and they add operational overhead. But organizations managing sensitive workloads should absolutely enable both. This aligns with what I've been covering around [cloud-security best practices](https://mgks.dev/tags/cloud-security/) - defense is built in layers.

## Why This Timing Matters

AFT's expansion to the AWS European Sovereign Cloud alongside these features signals something important: AWS is pushing account automation toward regulatory compliance use cases. Organizations operating in Europe with data sovereignty requirements now have better tooling for managing compliant infrastructure at scale.

The focus on supply chain security also reflects industry maturation. We've moved past "how do we automate infrastructure" to "how do we automate infrastructure securely." That's progress, though it means more decisions for ops teams to make.

## What This Means Practically

If you're running AFT already, the VPC automation probably excites you most. That's real time savings. If you're not using AFT yet but managing multiple AWS accounts, this release makes a stronger case for adopting it. The security features are table stakes for regulated environments.

The bigger implication: AWS is making it increasingly expensive to operate AWS accounts manually. Each release of Control Tower and AFT makes the automation path smoother and more valuable. Eventually, manual account management becomes the riskier choice, not just the slower one.

I'm particularly interested in seeing how teams adopt the lock file enforcement. That's a leading indicator of whether organizations are actually serious about [infrastructure-as-code](https://mgks.dev/tags/infrastructure-as-code/) discipline or just checking a box.

Source: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/