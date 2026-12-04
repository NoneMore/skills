---
name: decompose
description: Break engineering work into actionable units with truthful dependencies and verifiable completion boundaries. Use when the user explicitly wants work items, implementation slices, or dependency-aware breakdowns.
disable-model-invocation: true
---

# Decompose

Break the requested engineering work into actionable units before execution. Do not coordinate execution, track progress, or verify completed work.

## Approach

Ground the breakdown in the requested outcome and relevant project evidence.

Prefer small end-to-end slices that can be verified independently, cross the necessary layers, leave the system valid, and expose integration assumptions early. Include necessary prerequisite refactors and integration work. Preserve actual sequencing for migrations or other cross-cutting changes that cannot safely or practically be split into independent slices.

Add a dependency only if one unit needs another to start, integrate, or complete. Distinguish start dependencies from integration or completion dependencies when the distinction changes which work can proceed in parallel or in what order.

Respect settled product and design decisions. Do not invent material scope, behavior, design choices, or acceptance requirements. Identify work blocked by unresolved decisions; decompose only work that can be defined without deciding those questions.

## Outcome

Present work items or ordered steps covering as much of the requested work as can be reliably decomposed. Give each actionable unit a clear deliverable and a verifiable completion signal grounded in established outcomes and constraints. Distinguish blocked work from ready work. Use a form suited to the request rather than a mandatory task schema.

Publish to a tracker only when requested and authorized, following existing project conventions.
