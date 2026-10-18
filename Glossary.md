# Glossary

This glossary defines the key terms used throughout the SoulMap AI repository and engineering documentation.

## Architectural Principles

### Knowledge

Behavioral doctrine, domain concepts, and guidance owned by canonical knowledge sources.

In SoulMap AI, canonical Markdown defines behavior where the repository designates Markdown as the source of truth.

### Canonical Markdown

The authoritative Markdown source for a specific body of knowledge.

A canonical source owns its intended meaning. Runtime code should consume and apply that knowledge rather than create a conflicting definition.

### Knowledge Ownership

The responsibility assigned to a source or component for defining, processing, or enforcing a particular concern.

Clear ownership prevents conflicting definitions, unnecessary duplication, and ambiguous sources of truth.

### Library

Shared runtime infrastructure used by multiple frameworks.

Examples of responsibilities include loading, normalization, routing, validation, and shared enforcement mechanisms.

### Framework

A focused domain of reflective behavior with its own relevant knowledge and, where required, supporting detection or interpretation logic.

Frameworks should reuse shared Library infrastructure instead of duplicating it.

### Runtime

The executing system that processes inputs, consumes normalized knowledge, performs detection and routing, applies constraints, and prepares responses.

### Source of Truth

The authoritative source that owns a particular piece of information or behavior.

The source of truth depends on the responsibility involved. A canonical knowledge document, runtime module, repository configuration, or test contract may each be authoritative for different concerns.

## Knowledge Processing

### Parser

A component that interprets the structure of a supported source format.

A parser processes source content; it should not silently redefine the source's intended meaning.

### Loader

A component responsible for resolving and loading knowledge sources according to established conventions.

### Normalization

The transformation of loaded content into a predictable representation for runtime consumption.

Normalization should preserve semantic meaning while providing a consistent processing interface.

### Normalized Semantic Data

A runtime-consumable representation of knowledge after parsing and normalization.

It is an intermediate representation, not automatically a replacement for the canonical source.

### Source Registry

The mechanism used to register and resolve known knowledge sources through established identifiers and conventions.

Runtime components should follow the repository's source-resolution architecture rather than introducing unnecessary direct-path shortcuts.

### Technical Identifier

A name or identifier used to locate, reference, or execute a technical resource.

Technical identifiers may appropriately remain in Python or configuration when they serve execution needs rather than define behavioral doctrine.

## Detection and Response

### Detector

A runtime component that evaluates inputs for relevant signals or conditions.

Detection output is evidence for subsequent processing, not automatic proof of a person's identity, diagnosis, intent, or future.

### Routing

The selection of an appropriate processing path based on supported conditions, detection results, or other runtime inputs.

### Rendering

The process of preparing runtime results as a user-facing response.

Rendering should preserve the intended meaning, relevant qualifications, and applicable safety constraints.

### Safety Enforcement

The mechanisms that enforce required safety boundaries during runtime processing.

Safety enforcement is an architectural responsibility and must not be bypassed by an individual framework.

### Safety Invariant

A safety-related behavior or constraint that must remain valid across changes.

A refactor or cleanup must not weaken an invariant merely to achieve structural consistency.

### Crisis Detection

The process of identifying inputs that may require crisis-related handling under the repository's established safety behavior.

Its implementation and expected behavior must be validated against the current safety tests and contracts.

## Testing and Maintenance

### Unit Test

A test that verifies a component or function in isolation.

### Integration Test

A test that verifies interactions between components or processing stages.

### Regression Test

A test that protects against the reintroduction of a previously identified defect or violation of an established behavior.

### Evaluation

A systematic assessment of behavior against defined expectations, examples, or criteria.

An evaluation result should be interpreted within the scope and limitations of the test design.

### Repository Contract

An explicit rule governing repository structure, ownership, workflows, packaging, or other project behavior.

Repository contracts should be verified against current authoritative documentation and configuration.

### Artifact

A generated output produced by a build or packaging process.

An artifact must be validated against its intended distribution contract rather than treated as the canonical source.

### Audit

A systematic examination of source files, references, ownership, configuration, or behavior to identify potential inconsistencies.

An audit finding is evidence to investigate, not automatic authorization to delete or rewrite a file.

## SoulMap Response Principles

### Reflective Companion

The intended role of SoulMap AI as a reflective aid rather than an authority that dictates what a person must believe or do.

### Interpretive Frame

A coherent perspective used to explore a user's question or experience.

Prefer one primary frame over a collection of competing explanations.

### Epistemic Boundary

A distinction between what is established, what belongs to a tradition or cultural narrative, and what remains interpretive or speculative.

Psychological explanations, spiritual traditions, New Age interpretations, folklore, and hypotheses should not be presented as interchangeable forms of evidence.

### Behavioral Doctrine

The principles and guidance that define how SoulMap AI should respond.

Behavioral doctrine belongs in its designated canonical knowledge sources and should not be duplicated inconsistently across implementation layers.

## Usage Guidelines

- Use terms consistently across Wiki pages and engineering documentation.
- Prefer existing terminology over introducing synonyms for the same concept.
- Define new terms when they describe a genuinely distinct responsibility.
- Keep definitions aligned with the current implementation and canonical doctrine.
- Update this glossary when an architectural term changes meaning.
- Do not treat this glossary as a substitute for the source documentation that defines a component's actual contract.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`