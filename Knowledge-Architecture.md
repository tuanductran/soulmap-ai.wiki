# Knowledge Architecture

## Purpose

SoulMap AI uses a Markdown-first knowledge architecture. Markdown files define the canonical reflective knowledge, while Python provides the runtime mechanisms that load, normalize, route, validate, and enforce it.

The governing principle is:

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

The goal is to keep knowledge maintainable, runtime behavior traceable, and safety boundaries explicit without creating competing sources of truth.

## 1. Canonical Sources of Truth

| Surface | Responsibility |
|---|---|
| `SOULMAP.md` | Baseline doctrine, safety law, response behavior, and shipped package guidance |
| `SKILL.md` | Top-level entry point for the shipped Skill package |
| `skills/` | Canonical shipped knowledge, including frameworks, voice, safety, brand, and supporting guidance |
| `src/soulmap/runtime/` | Executable runtime behavior, detection, routing, validation, and enforcement |
| `src/soulmap/devtools/` | Developer commands, audits, evaluation, formatting, and packaging |
| `docs/` | Engineering explanations, operating instructions, and repository contracts |

Do not duplicate canonical knowledge in Python merely to make data structures more uniform. Do not treat Markdown as a generic key-value database. Its structure should represent meaningful knowledge and contracts.

## 2. The Runtime Knowledge Flow

The knowledge-loading path follows this conceptual sequence:

1. Canonical knowledge is authored in Markdown under `skills/`.
2. Runtime loaders parse supported Markdown structures into Python data structures.
3. Runtime consumers use the loaded knowledge for detection and framework behavior.
4. The framework selector routes the request through the existing runtime pipeline.
5. Shared guards and safety enforcement validate the response.

The source registry at `src/soulmap/runtime/source_registry.py` maps stable source identifiers to registered Markdown files and contract sections. It is runtime integration metadata, not a second knowledge base.

Loaders in `src/soulmap/runtime/knowledge/` handle the supported Markdown structures. Existing loader capabilities should be reused rather than replaced with framework-specific parsers.

## 3. Framework Knowledge and Runtime Code

A typical framework follows this structure:

```text
skills/frameworks/<framework>.md
src/soulmap/runtime/detectors/<framework>_detector.py
tests/test_<framework>_detector.py
````

The Markdown file owns the framework's detection signals and reflective guidance. The detector implements the executable logic that consumes those signals and returns a typed result.

The exact mapping between Markdown sources and runtime consumers is maintained by `src/soulmap/runtime/source_registry.py`. Detector filenames may be normalized rather than matching the Markdown filename literally.

When adding a framework:

1. Define its knowledge in the appropriate canonical Markdown file.
2. Reuse existing Markdown loaders.
3. Integrate it through the existing framework selector.
4. Preserve the shared safety gate and response validation.
5. Add tests and source-backed evaluation coverage.

A new framework should not duplicate shared loading, routing, scoring infrastructure, or safety enforcement.

## 4. Library and Framework Boundaries

The Library is the reusable runtime foundation shared by frameworks. It includes shared knowledge loaders, guards, routing, I/O helpers, protected safety configuration, and common developer tooling.

A Framework is a focused reflective knowledge module and its detector. Frameworks should be independently understandable and should reuse the Library instead of copying its infrastructure.

Crisis and dependency protections belong to the shared safety layer. They are not interchangeable reflective frameworks.

See `docs/engineering/library-vs-framework.md` and `docs/engineering/safety-architecture.md` for the detailed boundaries.

## 5. Protected Safety Knowledge

Not all knowledge should be migrated to Markdown.

Crisis detection and other protected safety components intentionally use hardcoded, human-authored Python constants. This reduces the risk that parsing errors, incomplete loading paths, or accidental data changes will compromise safety-critical behavior.

Do not migrate protected safety modules merely to achieve architectural symmetry. Any future proposal requires explicit justification, preservation of all signal variants, and full safety evaluation before and after the change.

Never weaken safety rules or bypass the shared safety gate to simplify a framework integration.

## 6. Ownership and Duplication Rules

- Keep each piece of canonical knowledge in its designated source.
- Confirm which file owns a phrase or rule by tracing its actual runtime consumer.
- Use stable source identifiers where the registry contract applies.
- Do not introduce duplicate phrase lists or parallel sources of truth.
- Do not infer that a constant is unused or safe to delete from its name alone.
- Treat audit findings as evidence to investigate, not automatic permission to delete.
- Keep changes narrowly scoped and preserve documented invariants.

The source registry is a mapping between runtime consumers and canonical sources. It must not become a duplicate repository of reflective content.

## 7. Required Audits and Validation

Before changing Markdown-backed detection knowledge or its loading path, establish the current repository state and run the relevant audits.

Core validation commands include:

```
uv run soulmap format
uv run soulmap audit-knowledge
uv run soulmap lint
uv run pyright
uv run pytest
uv run soulmap eval-groups
uv run soulmap eval-markdown-contracts
uv run soulmap eval-responses
git diff --check
```

Run the safety evaluation suite as well when a change affects safety-related behavior or its surrounding contracts. Use the repository's current developer and tester documentation for the authoritative commands and any additional required checks.

Do not consider a change complete if required validation fails.

## 8. Architecture Decision Rule

When deciding where new behavior belongs, ask:

- Is this canonical reflective knowledge? Put it in the appropriate Markdown source.
- Is this executable detection, routing, parsing, validation, or enforcement? Put it in the appropriate Python runtime module.
- Is this reusable infrastructure shared by frameworks? Extend the Library carefully.
- Is this a framework-specific reflective capability? Add or update the framework without duplicating shared infrastructure.
- Is this safety-critical behavior? Preserve the protected safety boundary and require explicit validation before changing it.

The objective is not to force every component into the same representation. It is to preserve clear ownership, traceable behavior, and reliable safety enforcement.

## Related Documentation

- `SOULMAP.md` — baseline doctrine and shipped package guidance
- `docs/engineering/knowledge-architecture.md` — runtime knowledge-loading architecture
- `docs/engineering/library-vs-framework.md` — Library and Framework boundaries
- `docs/engineering/repo-contract.md` — repository structure and ownership contract
- `docs/engineering/safety-architecture.md` — request routing and safety enforcement
- `docs/engineering/known-limitations.md` — intentional architecture limitations
- `docs/engineering/DEV.md` — developer workflow
- `docs/engineering/TESTER.md` — tests and evaluations