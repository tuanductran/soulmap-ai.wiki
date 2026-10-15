# Development Guide

This guide explains how to set up a local SoulMap AI development environment, run the canonical development commands, validate changes, and build distribution artifacts.

SoulMap is a content-first project. Markdown owns the behavioral knowledge, while Python provides runtime routing, validation, safety enforcement, and maintainer tooling.

For repository structure and ownership boundaries, see the [Repository Contract](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/repo-contract.md).

## Prerequisites

- Git
- Python 3.11
- [uv](https://docs.astral.sh/uv/)

Use the repository's locked dependency set rather than manually installing individual development dependencies.

## Environment Setup

### macOS and Linux

```bash
uv python install 3.11
bash scripts/bootstrap_venv.sh
```

The bootstrap script syncs the environment from `uv.lock` and installs the repository's Git hooks.

Alternatively, sync directly from the lock file:

```bash
uv sync --locked --python 3.11
```

### Windows

Run in PowerShell:

```powershell
uv python install 3.11
uv run soulmap bootstrap
```

Activating the virtual environment is optional when using `uv run`. If you want to activate it in your current shell on macOS or Linux:

```bash
source scripts/activate_venv.sh
```

## Daily Development Workflow

Use the canonical CLI commands for formatting, validation, testing, and packaging.

Format Markdown and Python files:

```bash
uv run soulmap format
```

Run the full lint and quality gate:

```bash
uv run soulmap lint
```

Run the test suite:

```bash
uv run soulmap test -n auto -q
```

Run focused Markdown checks:

```bash
uv run soulmap markdown-contract --root .
uv run soulmap check-links --root .
uv run soulmap check-case --root .
```

Check API documentation against the Python source:

```bash
uv run soulmap check-api-docs --root .
```

## Knowledge and Response Validation

Run these checks when changing Markdown knowledge, framework routing, or response behavior:

```bash
uv run soulmap audit-knowledge
uv run soulmap audit-knowledge-ownership
uv run soulmap eval-groups
uv run soulmap eval-responses
uv run soulmap eval-markdown-contracts
uv run python tests/eval_regression/test_safety_evals.py
```

These commands serve different purposes:

- **Knowledge audits** check consistency between the knowledge base and its runtime consumers.
- **Grouped evaluations** help detect framework taxonomy and routing drift.
- **Response evaluations** check response contracts and supported wording constraints.
- **Markdown contract evaluations** detect drift across doctrine, runtime examples, and shipped knowledge.
- **Safety evaluations** exercise safety-critical routing and regression scenarios.

No single command replaces the others. Choose checks according to the files and behavior affected, then run the broader suite when the change could affect shared behavior.

## Before Pushing

At minimum, run the local CI core:

```bash
uv run soulmap lint --skip-tests
uv run soulmap test -n auto -q
```

For Markdown-heavy changes, also run the focused Markdown checks. For changes to safety or framework orchestration, run the relevant safety and evaluation commands before pushing.

The repository's PR formatting workflow is check-only. It reports formatting failures but does not automatically push formatting commits to your branch.

## Build and Inspect Distribution Artifacts

Build both distribution archives:

```bash
uv run soulmap build
```

Inspect the generated archives and refresh the verified extracted trees:

```bash
uv run soulmap dev
```

The build produces:

- `dist/soulmap-ai.zip`, the standard knowledge archive without `.claude-plugin/`.
- `dist/soulmap-ai.skill`, the skill-oriented archive that preserves `.claude-plugin/`.

The `dev` command checks archive integrity and expected package contents before refreshing `.soulmap/zip/` and `.soulmap/skill/`. It is a build-and-extract command, not a development server or file watcher.

For a release manifest containing artifact metadata and SHA-256 digests, run:

```bash
uv run soulmap library-manifest
```

To verify extracted artifact boundaries:

```bash
uv run python scripts/verify_extracted_artifacts.py
```

The Python wheel and source distribution are for development and repository tooling. They are not replacements for the knowledge archives when installing SoulMap into AI tools.

See the [Upload Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/operations/UPLOAD.md) for platform-specific distribution guidance.

## Adding Knowledge Files

When adding a knowledge file:

1. Choose the appropriate existing category under `skills/`.
2. Use a kebab-case filename.
3. Add the required YAML front matter.
4. Set `name` to the exact filename stem.
5. Run the canonical formatter and Markdown checks.
6. Run knowledge audits or evaluations when the change affects runtime consumers or response behavior.

Expected front matter:

```yaml
---
name: "file-stem"
description: "One short sentence describing the full file."
---
```

Before changing detector phrases or their backing knowledge, inspect the consuming runtime code and run the knowledge audit. Do not infer ownership from a filename or constant name alone.

## Architectural and Safety Constraints

- Keep behavioral knowledge in the canonical Markdown sources.
- Do not move crisis phrase lists into Markdown. Crisis detection uses protected static Python language packs.
- Preserve the documented framework priority order.
- Ensure every selector branch continues to reach the safety gate.
- Do not weaken safety behavior to make code more symmetrical or uniform.
- Update authoritative documentation rather than creating competing copies of existing rules.

For detailed implementation evidence, consult the [Safety Enforcement Matrix](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/safety-enforcement-matrix.md).

## Further Reading

- [README](https://github.com/tuanductran/soulmap-ai/blob/main/README.md)
- [Developer Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/DEV.md)
- [Tester Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/TESTER.md)
- [Repository Contract](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/repo-contract.md)
- [Safety Architecture](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/safety-architecture.md)
- [Upload Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/operations/UPLOAD.md)