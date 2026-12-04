---
name: specify
description: Turn sufficiently settled intent into a precise, task-scoped implementation and verification contract. Use when the user explicitly wants a specification, requirements contract, or task-specific acceptance criteria.
disable-model-invocation: true
---

# Specify

Turn sufficiently settled intent into a task-scoped contract for implementation and verification before execution. Do not manage execution or verify completed work.

## Approach

Establish the intended outcome and constraints from the request, settled decisions, and relevant project evidence. Distinguish current behavior from target requirements. Derive necessary consequences of settled requirements without inventing product or design choices.

Use representative scenarios and edge cases to expose ambiguities or contradictions that could affect the contract. Surface material conflicts and unresolved choices; resolve them only when the decision is delegated, and record the resolution. Include detail only if omitting it could change implementation or verification.

When revising a specification before execution, update affected behavior, scope, constraints, and acceptance conditions together.

## Outcome

Specify the outcome, observable behavior, scope, material non-goals, settled decisions, constraints, and acceptance conditions. Prefer observable acceptance criteria to implementation instructions unless the implementation choice is itself a requirement. Use a form suited to the contract rather than a fixed template.

The contract is sufficient when implementation and verification need not invent material choices. If not, capture settled requirements and identify the decisions blocking a reliable contract.

Follow applicable project conventions for form, placement, and change handling. Consult project instructions to determine which conventions apply when needed. Use a project-prescribed destination when authorized; otherwise return the specification in conversation unless the user requests and authorizes another destination.
