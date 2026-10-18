# Runtime Flow

This page explains the conceptual flow through which SoulMap AI loads canonical knowledge and applies it during runtime processing.

## Core Principle

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

Canonical Markdown is the source of behavioral knowledge. Runtime components process that knowledge and apply it through the appropriate detection, routing, validation, and rendering mechanisms.

## High-Level Flow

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
Detection and Routing
        |
        v
Safety Enforcement
        |
        v
Response Rendering
```

This diagram represents the architectural relationship between the major responsibilities. It is not a guarantee that every feature executes every stage in exactly this order.

## 1. Canonical Knowledge

Canonical Markdown defines the behavioral concepts, domain knowledge, and guidance that the runtime applies.

Responsibilities:

- Express behavioral doctrine in its intended source.
- Keep knowledge understandable and maintainable.
- Avoid unnecessary duplication between Markdown and Python.
- Preserve distinctions between evidence-based psychology, spiritual traditions, New Age interpretations, folklore, and hypotheses where relevant.

Do not move behavioral knowledge into Python merely to standardize formatting or remove Markdown syntax.

## 2. Parsing and Loading

The parser and loader make canonical knowledge available to runtime components.

Responsibilities may include:

- Resolving registered knowledge sources.
- Parsing supported source structures.
- Loading and normalizing source content.
- Handling missing or invalid sources according to established contracts.

Use the existing source registry and loader infrastructure. Do not introduce direct-path shortcuts that bypass established source-resolution mechanisms without a demonstrated requirement.

## 3. Normalized Semantic Data

Loaded knowledge is converted into representations that runtime components can consume.

Normalization should provide a predictable interface between source documents and Python logic.

Keep the distinction clear:

- Behavioral meaning belongs to canonical knowledge.
- Normalized structures make that meaning usable by runtime code.
- Technical identifiers and execution-specific values may remain in Python when appropriate.

Normalization must not silently change the intended meaning of the source.

## 4. Python Runtime

The runtime executes the processing required to apply canonical knowledge.

Depending on the feature, runtime responsibilities may include:

- Evaluating normalized knowledge.
- Running detectors and interpreting relevant signals.
- Selecting or routing to the appropriate behavior.
- Validating inputs and outputs.
- Enforcing shared constraints and safety requirements.
- Preparing results for response rendering.

Python implementation should not become a second, conflicting source of behavioral doctrine.

## 5. Detection and Routing

Detection identifies relevant signals or conditions. Routing determines which supported behavior or processing path should be used.

When changing detection or routing:

- Follow the existing registry and integration conventions.
- Reuse shared infrastructure when appropriate.
- Keep framework-specific logic focused on its intended domain.
- Test both expected matches and non-matches.
- Avoid introducing duplicate knowledge or bypassing shared enforcement.

Detection results are signals for processing, not automatic proof of a person's identity, diagnosis, intent, or future.

## 6. Safety Enforcement

Safety is an architectural boundary, not an optional feature of individual frameworks.

- Preserve existing crisis-detection and safety invariants.
- Use established shared safety mechanisms.
- Do not weaken protections to achieve structural symmetry.
- Do not modify protected safety components without an explicit, evidence-based requirement.
- Validate relevant safety and regression tests after changes.

A framework must not introduce a path that bypasses required shared safety enforcement.

## 7. Response Rendering

Rendering turns the runtime's selected and validated results into a user-facing response.

SoulMap's response principles include:

- Reflect the user's intent and emotional context before choosing depth.
- Prefer one coherent main frame over an accumulation of unrelated interpretations.
- Offer meaning and options rather than unsupported certainty or commands.
- Avoid diagnosing the user or predicting their future.
- Use no more than one open question in a response.
- Distinguish psychological explanations from spiritual or cultural interpretations.

These principles should remain consistent with the canonical SoulMap doctrine and the current safety requirements.

## Failure Handling

Runtime failures should be handled according to the relevant component contracts.

Investigate:

- Missing or invalid knowledge sources.
- Parsing and normalization failures.
- Unexpected detector or routing results.
- Broken source registrations.
- Validation failures.
- Safety or regression test failures.

Do not hide failures or silently substitute unrelated knowledge merely to produce a response.

## Testing the Flow

When changing a runtime stage, identify the relevant tests and verify the affected contract.

A useful validation sequence is:

1. Test the changed component in isolation.
2. Test its integration with source loading and routing where applicable.
3. Test relevant negative and boundary cases.
4. Run safety and regression checks when behavior or enforcement could be affected.
5. Review the diff for unrelated changes and broken references.

Use only commands supported by the current checkout and repository configuration.

Common project checks include:

```bash
uv run soulmap format
uv run soulmap lint
uv run soulmap test -n auto -q
```

These commands are examples, not evidence that the checks have been executed.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`