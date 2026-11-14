---
title: "Meta-Reflective Evolution Effectively Improves Production AI Systems"
collection: publications
permalink: /publication/2026-10-08-cocoevolve
excerpt: 'We introduce CoCoEvolve (Cortex Code Evolve), an evolutionary optimizer built around meta-reflection: an agentic mutator retrieves evidence from the entire evolutionary history and probes the live system before proposing mutations. CoCoEvolve tops the DABStep leaderboard (92.8% held-out hard accuracy vs. 78.4% for Meta-Harness and 30.4% for GEPA). It also beats GEPA by 11 points on HotpotQA prompt optimization and stays competitive with specialized optimizers on mathematical and systems benchmarks. Work done during an internship at Snowflake.'
date: 2026-10-08
venue: 'arXiv preprint arXiv:2610.12794 (under review at ICLR 2027)'
paperurl: 'https://arxiv.org/abs/2610.12794'
citation: 'Seung Won Wilson Yoo, <b>Chang Zeng</b>, Aditi Somayajula, Sahithi Ankireddy, Rohan Kosalge, Avishree Khare, John Mitchell, Aditya G. Parameswaran, Rajhans Samdani, Anupam Datta. (2026). &quot;Meta-Reflective Evolution Effectively Improves Production AI Systems.&quot; <i>arXiv preprint arXiv:2610.12794</i>.'
---

Large Language Model (LLM)-guided evolutionary optimization has successfully improved prompts, programs, and even entire AI systems. Most optimization methods select a candidate from the search frontier, then mutate it in one LLM pass based only on its failures. This focus on the frontier can stall on production AI systems, where isolated failures reveal little about complex, hidden interactions. We introduce CoCoEvolve (Cortex Code Evolve), an evolutionary optimizer built around what we call meta-reflection, wherein an agentic mutator (Cortex Code) selectively retrieves evidence from the entire evolutionary history and probes the live system before verifying and proposing mutations. We apply CoCoEvolve to optimize three classes of production AI systems: data agents, LLM-powered data pipelines, and data engineering workflows. On DABStep, CoCoEvolve tops the public leaderboard, reaching 92.8% held-out hard accuracy compared to 78.4% for Meta-Harness and 30.4% for GEPA under matched conditions. Across six LLM data pipeline workloads, it outperforms every evaluated baseline. On data-eng-bench, CoCoEvolve lifts test-set solve rate from 59.1% to 77.4%, past the best baseline of 73.6%. It also has 11 percentage points higher accuracy than GEPA on HotpotQA while remaining competitive with specialized optimizers on established mathematical and systems benchmarks. Matched ablations confirm that each component of CoCoEvolve contributes to these gains, demonstrating the value of meta-reflection for optimizing production AI systems.

**My contributions:** the DABStep data-agent experiments and the mathematical, systems, and prompt-optimization benchmarks.

[Paper on arXiv](https://arxiv.org/abs/2610.12794)
