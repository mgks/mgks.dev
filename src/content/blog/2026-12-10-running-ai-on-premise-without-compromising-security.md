---
title: "Running AI on-premise without compromising security"
description: "How Dharma-AI built a local AI perimeter on a single desktop machine to keep sensitive data inside the company firewall while maintaining usability."
date: 2026-12-10 06:00:20 +0530
tags: rollup, artificial-intelligence, ai-security, edge-computing, enterprise-ai
image: "https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?q=80&w=2070"
featured: false
---

I watched a team solve a problem that keeps security leaders up at night: employees using public AI tools despite explicit company policy. The numbers are staggering. A Gartner survey found 69% of organizations have evidence employees use prohibited GenAI tools, and by 2030 over 40% of enterprises will face compliance incidents because of it.

Banning the tools doesn't work. What matters is what actually leaves your company. Dharma-AI spent a weekend at Lenovo's hackathon proving you can build a smarter perimeter, one that understands not just *what* data is sensitive, but *why*, and routes requests accordingly. Everything ran on a single ThinkStation PGX.

## The broken assumption about data filtering

Most companies think they can solve this with a simple data scrubber: strip personal identifiers, then it's safe to send to the cloud. I found this thinking everywhere in security conversations, and it breaks immediately when you test it.

Take a PIX receipt (Brazil's instant payment system). It contains names, CPF numbers, account details. Strip those and the document still makes sense. But a tender bid? Its numbers ARE the sensitive part. Remove them and you've destroyed the task. A filter cannot know the difference without understanding context.

The Dharma team classified every request into three confidentiality levels, page by page, based on what makes the content sensitive and whether the task needs those elements. That distinction matters more than any regex for PII detection.

## Three specialized models, one local gateway

The architecture is elegant because it's constrained. Everything runs on the PGX inside the company perimeter. External APIs only ever see placeholders.

Three specialized models handle the routing:

**DharmaOCR V2** extracts structured data from documents. The team rebuilt its tokenizer specifically for Portuguese financial documents, cutting the vocabulary to 83,831 tokens. This shrinks model size dramatically. Served in NVFP4 (a 4-bit format the Blackwell GPU runs in hardware), the model fits efficiently alongside everything else.

**The anonymizer**, a fine-tuned Qwen 3.5-2B, extracts sensitive values and their labels following Brazil's LGPD data protection law. It trained on the PGX in 68 minutes and achieved 96.2% entity-level recall. But here's the uncomfortable truth: on documents with 10-20 entities, missing one leaks the entire document. The team measured 15% document-level leakage on their hardest test set.

**The decision model**, a d1-600M classifier, decides which requests need local handling, cloud anonymization, or immediate cloud routing based on complexity. It scored 98.5% accuracy on synthetic data but dropped to 68% on real traffic. One night of continuous learning brought it back to 87.6%.

A FastAPI gateway speaks the Anthropic Messages format. The employee's client points at it unchanged. The routing rule is a few lines of code.

## Continuous learning without stopping the service

The most interesting part is how the team handled the synthetic-to-real distribution gap. Instead of treating it as a deployment problem, they made it a feature.

Two continuous learning loops run when demand is low. Nemotron (a larger model) reviews logged requests as a teacher. Shadows, LoRA adapters copying production models, train one gradient step per call. The system is preemptible; when a real user arrives, the judge stops mid-thought, and vLLM frees the GPU slot. The shadow only becomes the champion if it beats the current model on a held-out audited set, with statistical significance testing.

This is https://mgks.dev/tags/edge-computing/ at a different scale. Most on-premise AI discussions focus on latency or throughput. The real insight here is that an isolated system can still improve over time, learning from its own requests without sending data anywhere.

## Where it still falls short

The team was honest about limitations. Credentials were the hardest case for the anonymizer and remain unsolved. The decision model needed weeks of synthetic data generation and human review to perform better; the hackathon used a frontier model's quick output instead.

More fundamentally, this solves the technical security perimeter, not the human one. An employee wanting to bypass the system still can. And the approach requires specialized models for each domain. Healthcare documents need different logic than financial ones. That's not a bug, though. It's a feature. The https://mgks.dev/tags/ai-security/ conversation needs to move beyond one-size-fits-all solutions.

What struck me most was the honesty in the numbers. The team showed where recall dropped, where false negatives went, where synthetic data diverged from reality. They didn't hide the gap. They automated away the gap instead.

The question for the industry isn't whether this works. It clearly does on hardware that fits a desk. The question is whether companies will build the custom models this approach demands, or keep searching for a universal filter that doesn't exist.

Source: https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx