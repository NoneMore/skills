---
name: specify
description: Turn sufficiently settled intent into a precise, task-scoped implementation and verification contract. Use when the user explicitly wants a specification, requirements contract, or task-specific acceptance criteria.
disable-model-invocation: true
---

# Specify

## Purpose

Before execution begins, turn sufficiently settled intent into a precise contract for the work at hand, so implementation and verification do not need to invent material choices. This skill does not manage execution or verify the completed work.

## Accepts

Conversation decisions, an issue or request, an existing design, project context, or any combination that is concrete enough to specify without inventing material product or design choices.

## Owns

- the specific problem or outcome being addressed;
- intended observable behavior and scope at the level the task needs;
- material settled decisions and constraints that the work must honor;
- non-goals or boundaries whose omission would create material scope ambiguity;
- acceptance conditions that distinguish a satisfying result from a non-satisfying one;
- explicit material unresolved questions when the source material is not yet decision-complete.

Honor established product and design decisions. Surface material conflicts or unresolved choices; resolve them only when delegated, and record the resolution before treating the contract as settled.

## Approach

Establish the intended outcome and constraints from the request and existing decisions, using relevant project evidence to ground the specification. Distinguish current behavior from target requirements. Translate the settled intent and constraints into concrete behavior, boundaries, and acceptance conditions at the granularity needed for the task. Derive necessary consequences of settled requirements without introducing discretionary product or design choices.

Use representative scenarios and edge cases to expose ambiguity, contradictions, or missing decisions; do not fill gaps with plausible but ungrounded defaults.

Include detail only when its absence could materially change implementation or verification.

When revising a specification before execution, update materially affected behavior, scope, constraints, and acceptance conditions together.

## Result

Present a task-scoped specification with the material outcome, expected behavior, scope, constraints, and acceptance conditions. Clearly distinguish settled requirements from unresolved decisions. Prefer observable acceptance criteria over implementation instructions unless the implementation choice is itself a requirement.

Use the structure that best communicates the contract rather than a mandatory template.

## Project conventions and default

Follow applicable project conventions for specification form, placement, and change handling. Inspect relevant project instructions when needed.

Use a project-prescribed destination when authorized; otherwise return the specification in conversation unless the user requests and authorizes another destination.

## Done when

The contract is precise enough to implement and verify without silently inventing material choices.

If not, capture the settled scope and identify what still blocks a reliable contract.
