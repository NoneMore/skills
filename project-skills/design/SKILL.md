---
name: design
description: Resolve material software, system, domain, or interface design choices into a coherent direction. Use when the user explicitly wants design or architecture decisions, tradeoff resolution, domain modeling, interface design, or architectural improvement.
disable-model-invocation: true
---

# Design

Resolve material design choices into a coherent direction before implementation, not an implementation plan or task-level acceptance contract.

## Approach

Identify consequential choices and constraints. Investigate decision-changing facts proportionately, compare meaningful alternatives against their tradeoffs, and pressure-test the direction with relevant evidence, scenarios, or prototypes.

Keep detail focused on resolving or communicating design choices, not specification completeness. Adapt techniques and depth to the problem.

## Specialized guidance

Consult references whose concerns could materially affect the design; apply only relevant guidance.

- [module-design.md](references/module-design.md) for module depth, interfaces, seams, shallow modules, and module or interface alternatives.
- [system-semantics.md](references/system-semantics.md) for failure behavior, cross-boundary state, operational interfaces, and trust or authority boundaries.
- [compatibility-and-migration.md](references/compatibility-and-migration.md) when existing callers, data, or deployments constrain the design.

## Outcome

Present the design in conversation by default. Make material choices concrete through relevant responsibilities, concepts, interfaces, interactions, and invariants; use diagrams or examples where helpful. Explain non-obvious choices and their material evidence or assumptions.

Stop when the requested direction is coherent without silently delegating material choices to implementation. Distinguish settled decisions from remaining uncertainty; if choices remain blocked, present the partial design, what blocks it, and what would make those choices decidable when knowable.
