# Contribution Guide

This page explains how to propose, implement, validate, and review changes to SoulMap AI.

## Core Principle

**Every change must have a clear purpose, respect existing ownership boundaries, and provide evidence that relevant contracts remain intact.**

Prefer focused, reviewable changes over broad refactoring or cosmetic restructuring.

## 1. Before Making Changes

Before editing the repository:

1. Inspect the current branch, working-tree state, and latest relevant commit.
2. Read `AGENTS.md` and any applicable repository-specific instructions.
3. Review the relevant engineering documentation, tests, and source files.
4. Identify the intended behavior and the files responsible for it.
5. Check for existing changes that must be preserved.
6. Determine the required validation checks.

Treat the current repository state as the source of truth. Do not rely on outdated assumptions about branches, files, or pull requests.

## 2. Respect Knowledge Ownership

SoulMap AI follows this principle:

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

When making changes:

- Update canonical Markdown when the change concerns behavioral doctrine.
- Change Python when runtime processing or enforcement requires it.
- Avoid duplicating behavioral knowledge across Markdown and Python.
- Reuse shared Library infrastructure when appropriate.
- Keep framework-specific logic focused on its intended domain.
- Preserve the repository's source-registration and loading conventions.

Do not move knowledge or code merely to make the directory structure look uniform.

## 3. Preserve Safety Invariants

Safety is a protected architectural responsibility.

- Do not weaken crisis detection or safety enforcement to achieve symmetry.
- Do not modify protected safety components without an explicit, evidence-based requirement.
- Preserve existing safety tests and behavioral invariants.
- Do not bypass shared safety mechanisms.
- Include relevant regression testing when a change could affect safety behavior.

A documentation or formatting task does not authorize unrelated safety changes.

## 4. Keep Changes Focused

Each change should address a defined requirement.

Before expanding the scope, ask:

- Is this change necessary to satisfy the requirement?
- Does it belong to the same responsibility?
- Could it introduce unrelated regressions?
- Is there evidence that the existing implementation is incorrect?
- Can the same outcome be achieved with a smaller diff?

Avoid mass refactoring, unnecessary file moves, and speculative cleanup.

Automated audit findings should be investigated before acting on them. An apparently unused file or outdated reference may be intentional, historical, required by packaging, or protected by a repository contract.

## 5. Branch and Pull Request Workflow

Follow the repository's current branch protection and contribution rules.

A typical workflow is:

1. Start from the intended base branch.
2. Create or use a dedicated working branch.
3. Implement the smallest justified change.
4. Run relevant tests and audits.
5. Inspect the complete diff.
6. Commit the validated changes.
7. Push the branch and open or update a Pull Request.
8. Address review feedback with evidence.
9. Confirm required checks and repository policies before merging.

Do not assume that direct pushes, force pushes, or bypassing required checks are permitted. Follow the actual repository configuration.

## 6. Testing and Validation

Run the checks relevant to the changed files and behavior.

Common project commands include:

```bash
uv run soulmap format
uv run soulmap lint
uv run soulmap test -n auto -q
```

Consult the current repository instructions for additional audits, safety evaluations, packaging checks, and required CI jobs.

Before reporting completion:

- Distinguish checks that passed from checks that failed.
- Identify checks that were not run.
- Preserve relevant failure evidence.
- Investigate regressions rather than weakening assertions.
- Do not claim that an unexecuted check passed.

## 7. Review the Diff

Before requesting review, inspect the entire change.

Verify that:

- Only intended files have changed.
- Canonical knowledge ownership remains clear.
- Protected safety components have not been changed unintentionally.
- Imports, source registrations, references, and packaging rules remain valid.
- Tests cover the affected behavior.
- Documentation reflects the actual implementation.
- No generated artifacts or unrelated cleanup have been included without justification.

A successful test run does not replace diff review.

## 8. Commit Messages

Use a concise commit message that describes the change.

Examples:

```text
docs(wiki): add contribution guide
fix(runtime): correct source resolution
test(safety): preserve crisis detection behavior
refactor(runtime): simplify validated routing logic
```

Use the repository's actual commit conventions when they differ from these examples.

Avoid commit messages that overstate the scope or imply validation that has not occurred.

## 9. Pull Request Description

A useful Pull Request description should explain:

- **Purpose:** What problem or requirement does the change address?
- **Scope:** Which responsibilities and files are affected?
- **Implementation:** What changed and why?
- **Validation:** Which commands and checks were executed, and what were their results?
- **Risks:** What remains uncertain or requires additional review?

Link relevant issues or design decisions when available. Do not invent issue references or claim that a review has approved a change without evidence.

## 10. Handling Review Feedback

For each review comment:

1. Determine whether it identifies a real defect, a contract violation, or a preference.
2. Inspect the relevant source and tests.
3. Make the smallest justified correction.
4. Run the affected validation checks.
5. Explain unresolved disagreements with concrete evidence.
6. Recheck the full diff after the correction.

Do not make unrelated changes simply to silence a review tool. Automated review findings require technical evaluation.

## 11. Definition of Done

A contribution is ready for review when:

- The requirement and intended behavior are clear.
- The change respects knowledge ownership and repository contracts.
- Relevant tests and audits have been executed.
- Safety invariants remain intact.
- The full diff has been reviewed.
- Validation results are reported accurately.
- Remaining limitations and failures are documented.

Merging must follow the repository's current branch protection and required-check policies.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`