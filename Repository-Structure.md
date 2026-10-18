# Repository Structure

This page explains the responsibilities of the main directories and files in SoulMap AI.

## Core Principle

**Repository structure reflects ownership and responsibility, not merely file type.**

Canonical knowledge, runtime implementation, development tooling, tests, documentation, and distribution artifacts serve different purposes. Changes should preserve these boundaries rather than reorganize files solely for visual consistency.

## Main Areas

### Canonical Knowledge

`skills/`

Contains Markdown-based knowledge used by SoulMap AI.

- Defines behavioral guidance and domain knowledge.
- Provides canonical sources consumed by the runtime where applicable.
- Must remain consistent with the repository's knowledge-ownership rules.

Do not duplicate behavioral doctrine in Python when the Markdown source should own it.

### Python Package

`src/soulmap/`

Contains the Python package and implementation.

#### Runtime

`src/soulmap/runtime/`

Contains runtime functionality such as source loading, normalization, detection, routing, and response processing.

Runtime code should apply and enforce the knowledge defined by the appropriate canonical sources.

#### Development Tooling

`src/soulmap/devtools/`

Contains development-oriented tooling that supports repository workflows. Keep development utilities separate from runtime responsibilities where the existing architecture requires that separation.

### Tests

`tests/`

Contains automated tests for implementation behavior, integration contracts, regressions, and safety-related requirements.

Tests should verify observable behavior and repository invariants. Do not weaken assertions merely to make a change pass.

### Documentation

`docs/`

Contains engineering documentation and explanations of architecture, ownership, repository contracts, and development practices.

Documentation should describe the current implementation accurately. When architecture changes, update the relevant documentation as part of the same scoped change.

### Templates

`templates/`

Contains internal templates and supporting materials according to the repository contract.

Do not assume that files in this directory are shipped in a distribution artifact. Verify the current build and packaging rules before changing inclusion behavior.

### Claude Integration Metadata

`.claude/`

Contains local Claude-related workflow configuration according to the repository's conventions. Treat this directory as local workflow configuration, not as a replacement for canonical project knowledge.

`.claude-plugin/`

Contains Claude plugin metadata. Its inclusion depends on the artifact being built; verify the repository contract before modifying packaging rules.

### Generated Workspace

`.soulmap/`

Contains generated or workspace-specific data where defined by the project.

Do not treat generated workspace contents as canonical source files. Follow the repository's ignore and generation rules.

### Distribution Artifacts

`dist/`

Contains generated distribution outputs when the build process creates them.

Artifacts are outputs, not the source of truth. Rebuild and verify them using the documented project workflow instead of editing generated files directly.

## Knowledge and Runtime Flow

The intended architectural relationship is:

```text
Canonical Markdown
        |
        v
Parser and Loader
        |
        v
Normalized Semantic Data
        |
        v
Python Runtime
        |
        v
Detection, Routing, and Rendering
```

The exact execution path depends on the relevant feature and current implementation. Consult the source registry, runtime modules, tests, and engineering documentation before changing a specific flow.

## Repository Boundaries

Keep the following distinctions clear:

| Area | Responsibility |
| --- | --- |
| `skills/` | Canonical Markdown knowledge |
| `src/soulmap/runtime/` | Runtime processing and enforcement |
| `src/soulmap/devtools/` | Development tooling |
| `tests/` | Automated verification |
| `docs/` | Engineering and project documentation |
| `templates/` | Internal templates and supporting materials |
| `.claude/` | Local workflow configuration |
| `.claude-plugin/` | Plugin metadata |
| `.soulmap/` | Generated or workspace-specific data |
| `dist/` | Generated distribution artifacts |

This table describes the intended responsibility boundaries. The current repository contract and build configuration remain authoritative for the exact files and packaging behavior.

## Change Guidelines

Before moving, renaming, adding, or deleting files:

1. Inspect the current repository tree and relevant ownership documentation.
2. Search for imports, source registrations, configuration references, workflow references, and packaging rules.
3. Determine whether the file is canonical knowledge, runtime code, development tooling, a test fixture, documentation, or a generated artifact.
4. Preserve protected safety components and existing behavioral invariants.
5. Make the smallest justified change.
6. Run relevant tests and repository audits.
7. Review the complete diff for broken references and unrelated changes.

An automated unused-file finding is evidence to investigate, not sufficient justification for deletion. Historical references, fixtures, invariant comments, and files used by build or release workflows may be intentional.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`