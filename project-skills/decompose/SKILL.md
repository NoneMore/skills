---
name: decompose
description: Break engineering work into actionable units with truthful dependencies and verifiable completion boundaries. Use when the user explicitly wants work items, implementation slices, or dependency-aware breakdowns.
disable-model-invocation: true
---

# Decompose

Break the requested engineering work into actionable units before execution; do not coordinate execution or track progress.

## Approach

Ground the breakdown in the requested outcome and relevant project evidence. Choose a useful granularity.

Prefer small, independently verifiable end-to-end slices crossing the necessary layers, leaving the system valid and exposing integration assumptions early. Represent genuine prerequisite refactors, integration work, and ordered or cross-cutting changes when independent slicing is unsafe or impractical.

Express only real dependencies. Distinguish prerequisites for starting work from those needed for integration or completion when it affects execution.

Respect settled product and design decisions. Do not invent material scope, behavior, design choices, or acceptance requirements. Identify work blocked by unresolved decisions; decompose only what does not predetermine them.

## Outcome

Present work items or ordered steps covering the requested work as far as it can be reliably decomposed. Give each actionable unit a clear deliverable and verifiable completion signal grounded in established outcomes and constraints. Keep independent work independent, and distinguish blocked work from ready work. Choose a form appropriate to the request, not a mandatory schema.

Publish to a tracker only when requested and authorized, following existing project conventions.
