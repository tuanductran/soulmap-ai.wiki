# Architecture

## Overview

SoulMap AI is a knowledge-driven system built around a clear separation between
behavioral knowledge, runtime enforcement, developer tooling, and distribution.

Its central architectural principle is:

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

The Markdown knowledge base defines SoulMap's intended behavior. Python implements
the mechanisms that load knowledge, detect signals, select response frameworks,
enforce safety boundaries, validate contracts, and build distribution artifacts.

The architecture is designed to keep behavioral knowledge explicit and reviewable
while making critical runtime behavior testable.

## Architectural Layers

SoulMap's repository has four major architectural surfaces.

### 1. Canonical Doctrine

[`SOULMAP.md`](https://github.com/tuanductran/soulmap-ai/blob/main/SOULMAP.md)
defines the baseline doctrine, response behavior, framework priority, safety
requirements, and shipped-package guidance.

It establishes the behavioral contract that the knowledge base and runtime
must respect.

### 2. Shipped Knowledge

[`skills/`](https://github.com/tuanductran/soulmap-ai/tree/main/skills)
contains the Markdown knowledge used by SoulMap.

The knowledge is organized by purpose, including:

- `frameworks/` for reflective response frameworks.
- `safety/` for safety boundaries and related guidance.
- `voice/` for tone, pacing, and response rhythm.
- `meta/` for orchestration, response structure, and supporting guidance.
- `brand/` for positioning and brand boundaries.
- `spiritual/` for spiritual and symbolic material within established boundaries.
- `soulmate/` for relevant relationship and soulmate-related knowledge.
- `writing/` for writing-related guidance.

The exact content and relationships are defined by the files currently present
in the repository.

Markdown is a structured knowledge base, not a script library.

### 3. Python Runtime

[`src/soulmap/runtime/`](https://github.com/tuanductran/soulmap-ai/tree/main/src/soulmap/runtime)
contains executable runtime logic.

Its responsibilities include:

- Loading and normalizing relevant knowledge.
- Detecting signals in user messages and conversation context.
- Selecting one primary response framework.
- Routing requests according to the established priority hierarchy.
- Applying safety gates and response contract validation.

The runtime implements and enforces the behavioral contract. It must not become
a competing source of behavioral knowledge.

### 4. Developer Tooling

[`src/soulmap/devtools/`](https://github.com/tuanductran/soulmap-ai/tree/main/src/soulmap/devtools)
contains the canonical developer and maintenance tooling.

It provides the CLI and supporting workflows for tasks such as formatting,
linting, testing, evaluation, packaging, and repository validation.

Developer tooling is distinct from the shipped knowledge package. The Python
distribution provides tooling and validation capabilities; it is not a
standalone AI Skill installation package.

## Request Processing and Safety

At a high level, a request moves through the runtime as follows:

1. The runtime receives the message and available conversation context.
2. Detectors inspect the relevant signals.
3. The framework selector evaluates signals according to the established
   priority hierarchy.
4. The selector chooses one primary framework or an appropriate safety mode.
5. The safety gate rechecks critical conditions before the selection is returned.
6. The runtime returns a structured selection for the response process.

The selector does not generate the final response text.

Safety is layered rather than concentrated in a single check. Detection,
routing, and response validation have separate responsibilities so that
different classes of failure can be tested independently.

Crisis handling has the highest priority. A higher-priority safety condition
must not be bypassed by a lower-priority reflective framework.

This is a conceptual overview. The detailed request flow and implementation
responsibilities are documented in
[Safety Architecture](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/safety-architecture.md).

## Knowledge Ownership

The architecture preserves a clear distinction between knowledge and execution.

When changing what SoulMap says, how it interprets a signal, or which guidance
applies, contributors should first identify the canonical knowledge source.

When changing how the system loads, routes, validates, or enforces that
knowledge, the relevant runtime implementation may need to change.

These are related but different responsibilities.

Crisis detection is an explicit exception to the general Markdown knowledge
loading approach. Its language-specific signal lists are maintained in static
Python modules to preserve the required safety behavior.

Changes to protected safety logic require the corresponding safety and crisis
evaluation coverage. They must not be treated as ordinary knowledge migrations.

For the repository's ownership rules and validation requirements, see
[Repository Contract](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/repo-contract.md)
and
[Knowledge Architecture](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/knowledge-architecture.md).

## Distribution Architecture

SoulMap supports two generated knowledge distribution artifacts.

| Artifact | Purpose |
|---|---|
| `dist/soulmap-ai.zip` | Standard knowledge archive for extraction and document-style AI tooling |
| `dist/soulmap-ai.skill` | Skill package that preserves the additional `.claude-plugin/` metadata |

Both artifacts include the shipped knowledge, root `SKILL.md`, `SOULMAP.md`,
and `LICENSE`.

The standard ZIP excludes `.claude-plugin/`. The Skill artifact preserves it.
Internal-only authoring material and local developer workflow files are not
part of these distribution artifacts.

The Python wheel and source distribution serve local developer and testing
workflows. They do not replace the knowledge distribution artifacts.

The repository's packaging tooling verifies generated artifacts against the
expected package structure.

For operational details, see
[Upload and Packaging Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/operations/UPLOAD.md).

## Testing and Validation

The architecture is supported by tests, evaluations, and repository contracts.

These checks cover areas such as:

- Runtime selection and routing behavior.
- Safety-critical scenarios and response contracts.
- Knowledge and Markdown contract consistency.
- Package structure and generated artifact integrity.
- Repository documentation and structural consistency.

The evaluation suite focuses on deterministic routing, framework grouping,
response structure contracts, and Markdown contract synchronization. It does
not claim to measure the overall quality or emotional appropriateness of
arbitrary language-model responses.

See the
[Testing and Evaluation Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/TESTER.md)
for the supported workflows and their scope.

## Architectural Source of Truth

This page provides an introductory map of the architecture. It is not a
replacement for the detailed engineering documents.

Consult the following sources for authoritative details:

- [SOULMAP.md](https://github.com/tuanductran/soulmap-ai/blob/main/SOULMAP.md) — Baseline doctrine and safety requirements.
- [Repository Contract](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/repo-contract.md) — Repository surfaces, ownership, packaging, and validation.
- [Safety Architecture](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/safety-architecture.md) — Request processing and safety-layer responsibilities.
- [Knowledge Architecture](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/knowledge-architecture.md) — Knowledge loading and ownership boundaries.
- [Known Limitations](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/known-limitations.md) — Intentional limitations and architectural non-goals.
- [Developer Guide](https://github.com/tuanductran/soulmap-ai/blob/main/docs/engineering/DEV.md) — Development workflow and commands.

## Guiding Principle

SoulMap's architecture exists to keep knowledge explicit, execution accountable,
safety enforceable, and distribution verifiable.

**The runtime serves the knowledge. The implementation must remain aligned with
the doctrine.**