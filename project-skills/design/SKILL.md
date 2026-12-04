---
name: design
description: Resolve material software, system, domain, or interface design choices into a coherent direction. Use when the user explicitly wants design or architecture decisions, tradeoff resolution, domain modeling, interface design, or architectural improvement.
disable-model-invocation: true
---

# Design

Resolve material design choices into a coherent direction before implementation. Do not implement, coordinate, or review the work.

## Approach

Identify the choices and constraints that could change the design. Investigate facts that could change a decision, with effort proportionate to their consequences. Compare viable alternatives against the constraints and tradeoffs. Use evidence, scenarios, or prototypes to test the direction where useful.

Elaborate the design only as far as needed to resolve or communicate its choices. Do not substitute an implementation plan or task-level acceptance contract for the design.

## Specialized guidance

Consult each reference when its concerns could change the design. Apply only the guidance that addresses the problem.

- [module-design.md](references/module-design.md) for module depth, interfaces, seams, restructuring shallow modules, and comparing module or interface alternatives.
- [system-semantics.md](references/system-semantics.md) for failure behavior, cross-boundary state, operational interfaces, and trust or authority boundaries.
- [compatibility-and-migration.md](references/compatibility-and-migration.md) when existing callers, data, or deployments constrain the design.

## Outcome

Present the design in conversation by default. Describe the responsibilities, concepts, interfaces, interactions, and invariants needed to make the chosen direction concrete. Use diagrams or examples where they clarify it. Explain non-obvious choices and the evidence or assumptions that matter to them.

Stop when the requested direction is coherent and implementation need not invent material design choices. Distinguish settled decisions from remaining uncertainty. If unresolved choices prevent a coherent direction, present the partial design, identify the blockers, and explain what would resolve them if known.
