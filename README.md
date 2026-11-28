This is just to register a skill for my workflows. After trying several different hyped skill sets, such as:

- [GSD](https://github.com/gsd-build/get-shit-done)
- [oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)
- [AI Superpowers](https://github.com/obra/superpowers)
- [Matt Pocock's skills](https://github.com/mattpocock/skills), especially [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
- [EGM](https://github.com/google/elephant-goldfish-model)
- Some other SDD workflows

and comparing them with going straight to a stronger agent, I realized these workflows gave me similar or worse results. They burned more tokens, drained my mental energy, and made implementation cycles painfully slow. I spent too much time managing the workflow itself.

The only skill I currently use with good results is [delegate-research](skills/delegate-research/SKILL.md). It tells the main agent to delegate read-only investigations of unfamiliar code, libraries, documentation, and architecture when a summary is enough. Independent investigations can run in parallel, and the main agent uses their findings to continue the task.

The research below helps explain why I settled on this workflow. My read-only rule is a practical choice informed by this research. Investigating a library or tracing a subsystem can produce a useful summary without requiring agents to coordinate edits. When a decision needs exact code, constraints, or earlier tool results, the main agent should inspect that evidence directly.

## Single-agent vs multi-agent performance

[Capable language models can outgrow the benefits of collaboration](https://www.nature.com/articles/s42256-026-01268-y) — Nature Machine Intelligence, July 2026.

- 260 configurations across six benchmarks and five agent architectures.
- Controlled computational budgets.
- Stronger single agents progressively outgrow the benefits of collaboration.
- Single-agent baseline performance is the strongest predictor of whether collaboration helps or hurts.

[AsynCodeBench: Benchmarking Collaboration of Asynchronous Multi-Agent Systems in Software Engineering](https://arxiv.org/abs/2609.32662) — September 2026.

- Evaluates collaboration and dependency resolution across real software repositories.
- Stronger coding capabilities do not necessarily translate into stronger coordination capabilities.
- Cross-agent dependencies introduce additional failure modes.

[When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction](https://arxiv.org/abs/2611.33893) — November 25, 2026.

- Parallel subagents improved test pass rates by only 1–5 percentage points on randomly selected tasks, at up to 3.8× the cost.
- Delegation was more beneficial for difficult tasks, context saturation, insufficient self-checking and modular implementations.
- Stronger single agents reduced the benefits of delegation.

[When Sub-Agents Work in Parallel: The Promises and Pitfalls of Dynamic Concurrency in Long-Horizon Coding Tasks](https://arxiv.org/abs/2610.10263) — Li et al., October 2026.

- 354 tasks and 2,124 executions across Codex, Claude Code and Kimi Code.
- Compares dynamic subagent delegation against execution without delegation.
- Identifies 13 concurrency-specific failure modes.

## When delegation makes sense

[Scaling Inference-Time Compute with Teams of Coding Agents](https://arxiv.org/abs/2610.17471) — Cohere, October 2026. ([Research blog with charts](https://cohere.com/blog/lessons-from-scaling-teams-of-frontier-coding-agents))

- Compares planning-only and full delegation on ProgramBench using asynchronous agent teams.
- Delegating exploration and planning achieved equivalent performance to delegating all stages at approximately half the cost.

| Delegation on ProgramBench | Test pass rate | Cost |
| --- | --- | --- |
| Planning-only | 63.6% | $249 |
| Full delegation | 63.2% | $510 |

I made a similar choice by delegating investigation and keeping implementation with the main agent. In this experiment, extending delegation to every stage roughly doubled the cost without improving the result.

[When to Use Subagents](https://arxiv.org/abs/2609.19759) — Yuan et al., September 2026, revised November 2026.

- Delegation benefits tasks that can be decomposed into independent components.
- Tightly coupled tasks are better handled by a single agent.
- Increasing agent count or recursion depth does not reliably improve results.

For my workflow, independence is a useful reason to delegate. Adding more agents or more layers of delegation needs to earn its cost.

[PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878) — June 2026.

- Evaluates 27 models across 110 orchestration scenarios.
- Identifies difficulties in assigning roles and transferring relevant context.
- Demonstrates that coding capability and orchestration capability are distinct.

## Delegation across stronger and weaker models

I also care about which model holds the overall context and makes the decisions. I read these results as a reason to choose the models' roles carefully.

[Can AI Models Direct Each Other? Organizational Structure as a Probe into Training Limitations](https://arxiv.org/abs/2603.26458) — March 2026.

SWE-bench Lite results across 200 software engineering tasks:

| Configuration | Success rate |
| --- | --- |
| Strong manager + weak worker | 62% |
| Strong single agent | 60% |
| Weak single agent | 44% |
| Weak manager + weak worker | 42% |

The stronger manager's main contribution came from structured exploration and planning, rather than implementation review. I take this as a reason to keep a capable agent responsible for understanding the problem and directing the work.

## How I apply this in my workflow

This is how I translate the evidence into my own working preferences. The table includes situations where I would consider delegation; the skill I currently keep is limited to read-only investigation.

| Activity                            | Preferred approach                           |
| ----------------------------------- | -------------------------------------------- |
| Codebase exploration                | Parallel delegation                          |
| External research                   | Parallel delegation                          |
| Independent context gathering       | Parallel delegation                          |
| Architectural investigation         | Delegate exploration                         |
| Context synthesis                   | Main agent                                   |
| Planning and decision-making        | Main agent                                   |
| Tightly coupled implementation      | Single strong agent                          |
| Independent, modular implementation | Selective delegation                         |
| Verification and review             | Selective delegation                         |
| Architectural documentation         | Delegate investigation; centralize synthesis |

The three papers most relevant to my decision are [Capable language models can outgrow the benefits of collaboration](https://www.nature.com/articles/s42256-026-01268-y), [Scaling Inference-Time Compute with Teams of Coding Agents](https://arxiv.org/abs/2610.17471), and [When to Use Subagents](https://arxiv.org/abs/2609.19759).
