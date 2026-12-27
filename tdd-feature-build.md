---
name: tdd-feature-build
description: Test-driven feature delivery with minimal scope and clean interfaces.
---

# TDD Feature Build

## Steps
1. **Clarify contract:** Inputs, outputs, error cases, and explicit non-goals.
2. **Write failing test(s):** Cover happy path, boundary values, and invalid inputs.
3. **Confirm failure:** Run the test suite and verify it fails for the right reason.
4. **Implement minimally:** Write the simplest code that makes tests pass.
5. **Refactor cleanly:** Remove duplication only after tests are green.
6. **Re-run verification:** Confirm all tests and linters pass.

## Guardrails
- Keep functions small and single-purpose.
- Avoid speculative abstractions for requirements that do not exist yet.
