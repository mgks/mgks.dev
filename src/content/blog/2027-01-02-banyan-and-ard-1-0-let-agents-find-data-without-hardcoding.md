---
title: "Banyan and ARD 1.0 Let Agents Find Data Without Hardcoding"
description: "Agentic Resource Discovery 1.0 and Open Knowledge Format stabilize how AI agents discover and query data sources. Banyan now indexes 125k+ public variables from SEC to World Bank."
date: 2027-01-02 00:00:20 +0530
tags: rollup, artificial-intelligence, agents, data-discovery, open-data
image: "https://images.unsplash.com/photo-1534998158219-e4b687b062c4?q=80&w=1674"
featured: false
---

I've watched agents struggle with a surprisingly old problem: finding data. Even frontier models with internet access waste turns hunting through unfamiliar schemas, checking wrong tables, and rediscovering API conventions they've seen before. ARD 1.0 and the Open Knowledge Format solve this by treating data discovery the same way we treat tool discovery.

The breakthrough is conceptual. Instead of giving agents scraped web pages or pre-chunked passages, Banyan returns *descriptions* of data sources. The agent gets a concise variable card with source-level access templates and caveats, then goes straight to the publisher for live numbers. That's retrieval-augmented generation for data itself, not just documents.

## Discovery Without Hardcoding

Six months ago, Hugging Face shipped ARD alongside hf discover, giving agents a runtime way to find MCP servers and Agent Skills instead of hardcoding every capability into a config file. ARD 1.0 stabilizes that protocol. The key insight: if you envelope discovery results by media type, the same layer that surfaces an MCP server can surface a dataset. OKF describes what a variable measures, its units, caveats, and how to query it, written in plain Markdown that language models read naturally.

Banyan is ARD 1.0 in practice. It catalogs over 125,000 public variables from publishers like the SEC, World Bank, Eurostat, and US Census. When an agent asks whether Apple spent more on R&D in 2023 than Spain's entire GDP, it doesn't need pre-configured connectors or custom prompts. The agent uses Banyan's search_datasets tool, finds Apple's 10-K filing and Spain's World Bank indicators, fetches live numbers, and answers correctly. Nothing about those data sources had to be hardcoded.

## The Performance Wins Are Real

I find the benchmark results striking. Across 18 multi-step public data questions, giving agents live discovery cut average wall time by 65 percent, context and output tokens by 56 percent, and inference cost by 50 percent while matching or improving accuracy on every model tested. That's not marginal improvement. That's the difference between an agent that wastes ten turns hunting for the right schema and one that gets there in three.

Smaller open-weight models see even bigger gains. The knowledge of which publisher holds which indicator under what table code no longer needs to live inside model weights. Add a new data source, and agents adapt immediately without retraining. For teams deploying models at scale, that's a liberation.

There's also a delightful detail in the Banyan design: at current size, if you sync the huggingface/banyan-okf bucket to disk and let a coding agent access the directory, it works well enough. Because OKF records are plain, self-contained Markdown files, even simple file search gets agents to the right API fast. It's both sophisticated and crude in exactly the right way.

## Federating Public and Private Data

What matters most is what comes next. The same protocol that works for open data works across public and private catalogs. Your private data stays in your warehouse, open data stays with its publishers, and agents navigate both through one interface. That's federation done right.

It means data teams can stop building agent wrappers for every new source. It means smaller models can answer questions they couldn't before without retraining. And it means data discovery becomes a solved problem instead of [something I need to configure manually every time I add a data source](https://mgks.dev/tags/data-discovery/).

Banyan covers 125,000 variables, but that's barely the surface of the world's open data. The project is explicitly asking for help growing the collection and building new registries. For data teams and platform builders, that's an invitation worth taking seriously.

## What This Means for Development

The implications for [agent-based workflows](https://mgks.dev/tags/agents/) are significant. You can now build agents that reason about data without knowing in advance where that data lives. You can compose tools, skills, and datasets dynamically at runtime. You can deploy models that improve as the catalog grows without redeploying code.

For the industry, it's a shift from teaching agents about data through training or prompt engineering to giving them a real discovery layer. That's the kind of infrastructure shift that compounds over time, enabling use cases that seemed impossible before.

The question now is whether this becomes a standard the way MCP did, or whether each platform builds its own. My guess is federation wins, but it'll take teams building on top of ARD 1.0 to prove it.

Source: https://huggingface.co/blog/agentic-resource-discovery