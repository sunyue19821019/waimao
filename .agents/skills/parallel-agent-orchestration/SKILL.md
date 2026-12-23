---
name: parallel-agent-orchestration
description: Use when a task can be safely split across independent research, coding, document, or analysis workstreams handled by multiple agents.
---

# Parallel Agent Orchestration

1. Decompose the goal into independent deliverables with explicit inputs, outputs, owners, and acceptance criteria.
2. Check whether the host actually provides subagent/parallel-agent tools. If not, do not pretend to dispatch agents; run sequentially or prepare handoff prompts.
3. Avoid parallel work on shared mutable files, shared browser sessions, the same customer record, or external side effects.
4. Give each worker only the context and permissions needed. Require source citations and structured output.
5. Assign one coordinator to reconcile conflicts, deduplicate findings, and run cross-workstream checks.
6. Merge results only after checking assumptions, source quality, schema compatibility, and contradictions.
7. The coordinator owns final verification and reports which tasks were truly parallelized.
