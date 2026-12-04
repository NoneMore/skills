---
name: decompose
description: Break engineering work into actionable units with truthful dependencies and verifiable completion boundaries. Use when the user explicitly wants work items, implementation slices, or dependency-aware breakdowns.
disable-model-invocation: true
---

# Decompose

## Purpose

Before execution begins, break down engineering work into actionable units whose boundaries and dependencies make execution easier. This skill does not coordinate execution, track progress, or verify completed work.

## Accepts

A user-supplied request, issue, specification, design, existing plan, or other engineering work.

## Owns

- coverage of the work being broken down;
- coherent, actionable units with meaningful deliverables;
- real dependencies and opportunities for independent execution;
- necessary integration and sequencing work;
- completion signals grounded in established outcomes and constraints.

## Approach

Ground the breakdown in the requested outcome and relevant project evidence. Choose a useful work granularity.

Prefer small, independently verifiable end-to-end slices that cross the necessary layers, leave the system valid, and expose integration assumptions early.

Account for genuine prerequisite refactors, integration work, and ordered or cross-cutting changes when independent slicing would be unsafe or impractical, as in migrations or mechanical changes.

Express only real dependencies, in terms of what the work actually requires. Distinguish prerequisites for starting work from those needed only for integration or completion when it affects execution.

Respect settled product and design decisions; do not invent material scope, behavior, design choices, or acceptance requirements. Where unresolved decisions block reliable decomposition, identify the affected work and decompose only what does not predetermine them.

## Result

Present work items or ordered steps in a form appropriate to the request, without imposing a mandatory task schema.

Publish to a tracker only when requested and authorized, following the project's existing conventions.

## Done when

The requested work is accounted for as far as it can be reliably decomposed, actionable units have clear deliverables and completion signals, dependencies represent real constraints, and blocked work is not presented as ready.
