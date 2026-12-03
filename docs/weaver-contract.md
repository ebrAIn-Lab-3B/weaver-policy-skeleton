# Boundary with Weaver

Weaver connects repository requirements (`REQ-###`), tasks (`TASK-###`) and execution evidence. Each organization determines its own intent model, acceptance and verification methods. See [Weaver's minimal policy model](https://github.com/ebrAIn-Lab-3B/Weaver/blob/main/docs/decisions/DEC-025-minimal-model-of-a-development-policy.md).

A requirement lists acceptance criteria under `## Acceptance criteria`; Weaver numbers the list `AC-001`, `AC-002`, and so on. A task's `criteria` refers to those numbers. If external criteria are authoritative, link them in that list and keep the order stable: reordering changes the numbers and requires checking task coverage. `story_ids` accepts `US-###`; for other intent IDs leave it empty and link the intent in the body.

Weaver can read a guideline's process file as a starting copy for a project without one. It does not read and enforce every policy document, and a guideline never overrides an existing project process. The project owns the copy and must review future policy changes explicitly. See [operating guidelines](https://github.com/ebrAIn-Lab-3B/Weaver/blob/main/docs/onboarding/operating-guidelines.md).
