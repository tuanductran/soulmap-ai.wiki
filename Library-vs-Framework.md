# Library vs Framework

This page defines the boundary between shared runtime infrastructure and focused behavioral knowledge in SoulMap AI.

## Core Principle

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

A Library provides reusable infrastructure. A Framework defines a focused area of reflective behavior using canonical Markdown knowledge and the Python components required to interpret it.

## Library

The Library contains shared capabilities used across SoulMap AI.

Typical responsibilities include:

- Loading and normalizing knowledge sources.
- Routing and selecting framework behavior.
- Shared runtime utilities and validation.
- Common safety enforcement and protected safety configuration.
- Infrastructure that multiple frameworks can reuse without duplicating implementation.

Library code should remain framework-independent where practical.

Do not move protected safety components merely to make the repository structure look more uniform.

## Framework

A Framework represents a focused domain of reflective behavior.

A framework may include:

- Canonical Markdown knowledge defining its concepts and behavioral guidance.
- Python detection or interpretation logic when required.
- Tests validating the framework's behavior.
- Integration with existing shared routing and safety mechanisms.

Framework knowledge should remain Markdown-first. Python should implement the processing required to apply that knowledge, rather than becoming a competing source of behavioral doctrine.

## Typical Structure

A framework may use a structure such as:

```text
skills/frameworks/<framework>.md
src/soulmap/runtime/detectors/<framework>_detector.py
tests/test_<framework>_detector.py
```

This is an illustrative structure, not a requirement to create every file for every framework. Follow the current repository conventions and the framework's actual needs.

## Responsibility Boundaries

| Concern | Primary owner |
| --- | --- |
| Behavioral doctrine and domain knowledge | Canonical Markdown |
| Shared runtime infrastructure | Library |
| Framework-specific detection or interpretation | Framework Python components |
| Source resolution and registration | Existing source registry and loader infrastructure |
| Shared safety enforcement | Protected safety components |
| Behavioral verification | Tests and evaluation tooling |

Avoid duplicating knowledge across Markdown and Python. Runtime constants and technical identifiers may remain in Python when they represent execution details rather than behavioral doctrine.

## Safety Boundaries

Frameworks must use the existing shared safety mechanisms.

- Do not weaken crisis detection or safety enforcement to achieve architectural symmetry.
- Do not move or rewrite protected safety components without an explicit, evidence-based requirement.
- Do not introduce framework-specific bypasses around shared safety gates.
- Preserve existing safety invariants and validate relevant tests after changes.

## Adding or Changing a Framework

1. Inspect the current repository conventions and related engineering documentation.
2. Identify the canonical Markdown source for the framework's knowledge.
3. Reuse existing Library capabilities wherever possible.
4. Add Python logic only when runtime interpretation or detection requires it.
5. Register sources through the existing source-registration mechanism where applicable.
6. Add or update tests for the intended behavior.
7. Run the relevant formatting, linting, test, and repository audit commands.
8. Review the diff to confirm that knowledge has not been duplicated and safety boundaries remain intact.

Do not introduce a new abstraction or duplicate shared infrastructure without a demonstrated need.

## Validation

Use the repository's documented commands and current project configuration. Common checks include:

```bash
uv run soulmap format
uv run soulmap lint
uv run soulmap test -n auto -q
```

Run only the checks supported by the current checkout and investigate failures rather than assuming the changes are valid.

## Related Documentation

- `docs/engineering/library-vs-framework.md`
- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`
