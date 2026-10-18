# Testing and Evaluation

This page defines how to validate SoulMap AI changes while preserving behavioral correctness, knowledge ownership, and safety invariants.

## Core Principle

**A change is not complete merely because the code runs. It must preserve the repository's contracts and demonstrate the intended behavior.**

Testing and evaluation should verify both implementation correctness and the behavior defined by canonical knowledge.

## Validation Layers

### 1. Unit Tests

Unit tests validate individual functions and components in isolation.

Use them to verify:

- Input normalization and parsing.
- Detection and routing logic.
- Expected outputs and error handling.
- Boundary conditions and regression cases.

Keep tests focused on observable behavior rather than implementation details that may change without affecting the contract.

### 2. Integration Tests

Integration tests validate interactions between components.

Depending on the change, verify:

- Markdown source loading and normalization.
- Source registration and resolution.
- Framework detection and routing.
- Shared safety enforcement.
- Response construction and downstream processing.

A component passing its unit tests does not establish that the complete runtime flow works correctly.

### 3. Safety and Regression Tests

Safety-related changes require particular care.

- Preserve existing crisis-detection behavior and safety invariants.
- Test relevant positive, negative, and boundary cases.
- Confirm that ordinary reflective conversations remain distinguishable from crisis scenarios.
- Do not weaken safety rules to make tests pass.
- Do not modify protected safety components merely to achieve consistency or symmetry.

A passing test suite is necessary evidence, but it does not justify an otherwise unsupported safety change.

### 4. Knowledge and Ownership Audits

When changing Markdown knowledge or runtime integration, verify that:

- Canonical Markdown remains the source of behavioral doctrine.
- Python does not duplicate behavioral knowledge unnecessarily.
- Source registration and loading follow the existing architecture.
- No runtime path bypasses the intended source-resolution mechanism.
- Removed or renamed sources do not leave broken references.
- Documentation accurately describes the implemented behavior.

Classify findings before making changes. Do not delete files, historical references, fixtures, or invariant comments solely because an automated audit reports them as unused or stale.

### 5. Packaging and Artifact Validation

When a change affects distribution or build behavior, validate the relevant artifacts.

Check that:

- Required files are included in the intended package.
- Internal-only files remain excluded where required.
- Generated artifacts match the current source and build configuration.
- Artifact manifests and integrity checks remain consistent.

Do not assume that a successful test run proves that the shipped artifact is correct.

## Recommended Workflow

1. Inspect the current repository state and relevant engineering documentation.
2. Identify the expected behavior and the files responsible for it.
3. Determine which tests and audits cover the affected contracts.
4. Make the smallest change that satisfies the requirement.
5. Run focused tests for the changed behavior.
6. Run broader tests and repository audits relevant to the change.
7. Review the complete diff for unintended changes.
8. Report the checks that passed, failed, or were not run.

## Common Validation Commands

Use commands supported by the current checkout and its documented tooling.

```bash
uv run soulmap format
uv run soulmap lint
uv run soulmap test -n auto -q
```

These commands are examples of common project checks. Consult the current repository configuration for additional targeted tests, safety evaluations, audit commands, and packaging checks.

Do not claim that a check passed unless it was actually executed and its result was verified.

## Interpreting Failures

When a check fails:

1. Identify the failing assertion, command, or contract.
2. Determine whether the failure is caused by the change, an existing defect, or the environment.
3. Preserve the original failure evidence.
4. Fix the underlying cause when it falls within scope.
5. Rerun the relevant check and verify the result.

Do not suppress a failure, weaken an assertion, or change unrelated behavior merely to obtain a green CI result.

## Definition of Done

A change is ready for review when:

- The intended behavior is clearly defined.
- Relevant tests and audits have been run.
- Safety invariants remain intact.
- Knowledge ownership remains consistent with the architecture.
- The diff contains no unexplained or unrelated changes.
- Validation results are reported accurately.
- Any unresolved failures or limitations are documented.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`