---
type: decision
status: accepted
source:
created:
last_checked:
valid_until:
superseded_by:
tags: [knowledgebase]
---

# 0001 Knowledgebase structure

## Decision

The vault is split by memory type, and each folder has its own write rules, as set out in [[Project_Name/AGENTS|AGENTS]]. Sources and logs never change. Facts need a source. Changes supersede old notes and never overwrite them. Ideas are kept apart from facts.

## Context

The user wants persistent memory for their agents without compounding errors. Research on agent memory found four main causes: summaries written from summaries, facts overwritten in place, guesses stored as facts, and duplicate notes.

## Rationale and sources

- Karpathy's LLM Wiki pattern: unchanging raw sources, an index read first, an append-only log, periodic lint. https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- CoALA memory types: logs as episodic memory, facts as semantic, logic as procedural. https://agentic-ai.readthedocs.io/en/latest/AgentMemory/functional-tiers/
- Graphiti marks changed facts invalid instead of deleting them. https://blog.getzep.com/beyond-static-knowledge-graphs/
- Mem0's automatic conflict deletion lost facts users still needed. https://dev.to/mukesh_13/mem0-auto-resolves-memory-conflicts-for-you-until-it-silently-deletes-one-you-still-need-4f4m
- ADRs never change once accepted, and a new record supersedes the old. https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html
- TierMem links each summary to an unchanged raw record. https://arxiv.org/html/2602.17913
- Anthropic's long-running agents keep a progress file and git history between sessions. https://anthropic.com/engineering/effective-harnesses-for-long-running-agents

## Consequences

Agents do more bookkeeping at the end of each session. In exchange, every fact can be traced to its source, and a wrong note can be found and retracted without losing history.
