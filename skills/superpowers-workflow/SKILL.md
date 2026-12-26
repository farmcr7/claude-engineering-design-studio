---
name: superpowers-workflow
description: Applies disciplined discovery, planning, debugging, implementation, and verification workflows to software tasks.
---
# Superpowers Workflow

Do not jump straight from a vague request to code. Inspect the repository and restate the intended outcome, constraints, and acceptance criteria. Break substantial work into a plan of independently verifiable steps.

Use evidence-led debugging: reproduce the failure, isolate the cause, form a testable hypothesis, make the smallest useful change, and rerun the relevant check. Prefer tests that demonstrate the bug before fixing it. Avoid speculative edits and unrelated refactors.

Implement coherent slices, inspect the final diff, run relevant checks, and document outcomes. If a check cannot be run, say why. Never invent test results or silently change approved scope.
