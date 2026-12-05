---
name: bootstrap-project
description: Establish or adapt code-first project conventions for organizing and maintaining useful project knowledge. Use when the user explicitly wants to establish or revise project knowledge governance.
disable-model-invocation: true
---

# Bootstrap Project

Establish or adapt project conventions that make useful knowledge easy to discover, understand, and maintain as the system evolves.

## Principles

- **Code first.** Code is the primary evidence of implemented behavior. Tests provide executable expectations and verification evidence. Actual runtime behavior may also depend on configuration and operating conditions. Distinguish implemented behavior from intended behavior.
- **Knowledge locality.** Express knowledge as close as practical to where it is needed. Prefer clear code and tests when they can communicate the knowledge adequately.
- **Knowledge economy.** Record knowledge when it materially improves understanding, development, or verification and is not readily recoverable from existing sources. Avoid redundant descriptions and unnecessary documentation structures.
- **Continuous validity.** Revise or remove knowledge when it becomes inaccurate or no longer useful. Record relevant facts, constraints, invariants, and non-obvious rationale in their applicable context, without treating past decisions as constraints on future design.
- **Human first.** Make shared project conventions discoverable and understandable to human contributors. Agent instructions should point to shared conventions where useful rather than duplicate them.

## Knowledge placement

- **Code and tests:** express implementation, intended behavior, and verifiable invariants.
- **Comments:** capture non-obvious local semantics, constraints, and rationale close to the relevant code.
- **Architecture documentation:** explain the current system's high-level structure, responsibilities, boundaries, interactions, and relevant constraints or rationale where doing so reduces the cost of understanding it.
- **Development documentation:** provide practical guidance for setting up, building, running, and verifying the project, pointing to existing scripts and configuration where appropriate.

Choose documentation locations and granularity according to the project's needs and existing organization. Create no artifact merely to complete a prescribed structure.

Working materials serve the work for which they are created. Preserve useful knowledge from them in appropriate locations without requiring the materials themselves to become maintained project knowledge. Keep the current development baseline understandable and usable without reconstructing past work.

## Approach

Inspect existing project conventions, contributor entry points, and relevant code and documentation.

Establish or adapt the smallest set of conventions that addresses the project's actual needs. Prefer existing human-facing documentation; introduce a dedicated document only when useful. Keep shared conventions discoverable from existing contributor entry points.

Preserve established project policies and retention obligations unless their revision is within the authorized scope. Advice is read-only; apply changes when requested and authorized.

## Outcome

Deliver project-specific conventions for organizing and maintaining useful knowledge, with clear entry points for contributors and agents where needed.

When applying changes, verify their placement, references, and consistency with existing project conventions. Report the changes and any material unresolved issues.
