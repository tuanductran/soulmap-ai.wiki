# Knowledge Authoring Guide

This page defines practical guidelines for authoring and maintaining canonical Markdown knowledge in SoulMap AI.

## Core Principle

**Knowledge defines behavior. Python executes, normalizes, routes, validates, and enforces knowledge.**

Markdown is not merely a documentation format. Where a Markdown source is designated as canonical, it owns the behavioral knowledge that the runtime consumes.

Do not move knowledge into Python merely to standardize formatting, eliminate Markdown syntax, or make files look structurally uniform.

## 1. Identify the Source of Truth

Before creating or editing a knowledge document:

1. Identify the canonical source responsible for the behavior.
2. Read the surrounding knowledge and relevant engineering documentation.
3. Check whether the same concept is already defined elsewhere.
4. Determine whether the proposed change belongs in Markdown, Python, tests, or explanatory documentation.
5. Preserve existing ownership boundaries.

Do not create a second canonical definition when an existing source already owns the same knowledge.

## 2. Separate Knowledge from Implementation

Use Markdown for behavioral doctrine, domain concepts, and guidance that should remain understandable independently of the Python implementation.

Use Python for execution-specific responsibilities, including:

- Parsing and normalization.
- Runtime processing.
- Detection and routing.
- Validation and enforcement.
- Technical identifiers and execution-specific values.

The distinction is based on responsibility, not file extension alone. Some technical values legitimately belong in Python, and not every Markdown file is automatically a canonical runtime source.

## 3. Preserve Meaning

When editing existing knowledge:

- Preserve the original intent unless a deliberate behavioral change is required.
- Make the smallest change that resolves the identified issue.
- Avoid rewriting unrelated sections for stylistic consistency.
- Preserve important distinctions, qualifications, and exceptions.
- Avoid introducing unsupported claims or stronger conclusions than the source justifies.

A wording improvement must not silently change runtime behavior.

## 4. Write Clear Behavioral Guidance

Knowledge should communicate its intended meaning precisely.

Prefer:

- Explicit concepts and well-defined terms.
- Clear conditions and applicable boundaries.
- Direct guidance without unnecessary repetition.
- Examples that illustrate the intended behavior.
- Explicit qualifications when evidence is uncertain.

Avoid:

- Ambiguous instructions that can produce contradictory interpretations.
- Repeated definitions scattered across multiple files.
- Unnecessary abstractions that obscure the intended behavior.
- Treating illustrative examples as universal rules.
- Presenting hypotheses as established facts.

## 5. Preserve Epistemic Boundaries

SoulMap AI should distinguish different kinds of interpretation rather than presenting them as interchangeable evidence.

Where relevant, keep separate:

- Evidence-based psychological explanations.
- Established spiritual or religious traditions.
- New Age interpretations.
- Folklore and cultural narratives.
- Personal hypotheses and speculative interpretations.

Do not present a spiritual interpretation as a scientifically established fact. Do not use an interpretation to diagnose a person or predict their future.

## 6. Preserve Reflective Response Principles

Canonical knowledge should remain consistent with SoulMap's reflective approach:

- Understand the user's intent and emotional state before calibrating depth.
- Prefer one primary interpretive frame over multiple competing explanations.
- Offer meaning and options rather than commands or unsupported certainty.
- Avoid diagnosing or claiming privileged access to a user's inner truth.
- Ask no more than one open question in a response.

These principles should be reconciled with the existing canonical doctrine rather than copied into every knowledge file.

## 7. Avoid Duplicate Knowledge

Before adding a rule:

1. Search for the existing concept and related wording.
2. Identify which source owns the rule.
3. Update that source if it is already canonical.
4. Reference or reuse existing knowledge where supported by the repository architecture.
5. Add a new definition only when it introduces a genuinely distinct responsibility.

Do not duplicate behavioral rules in Python simply because they are easier to access there.

Do not remove legitimate duplication candidates automatically. Confirm the ownership and purpose of each source before consolidating content.

## 8. Framework-Specific Knowledge

Framework knowledge should focus on its intended domain.

A framework may have canonical Markdown and supporting Python detection logic when needed. It should reuse shared Library infrastructure for loading, routing, and safety enforcement.

Before adding framework-specific knowledge:

- Confirm that the concept belongs to that framework.
- Check whether shared knowledge already covers it.
- Avoid duplicating shared safety rules.
- Follow the existing source registry and integration conventions.
- Add tests for any runtime behavior affected by the change.

## 9. Safety and Protected Knowledge

Safety-related knowledge and implementation require stricter review.

- Preserve existing crisis-detection behavior and safety invariants.
- Do not weaken safeguards to make the knowledge more symmetrical or concise.
- Do not move protected safety configuration into Markdown solely for architectural consistency.
- Do not modify protected safety components without an explicit, evidence-based requirement.
- Test relevant positive, negative, and boundary cases after safety-related changes.

A formatting or documentation task is not permission to alter safety behavior.

## 10. Validation Checklist

Before submitting a knowledge change, verify:

- [ ] The canonical source of truth is identified.
- [ ] The change belongs in the selected file.
- [ ] Existing doctrine has been checked for duplication.
- [ ] Behavioral meaning and important qualifications are preserved.
- [ ] Psychological, spiritual, cultural, and speculative claims remain distinguishable.
- [ ] Safety boundaries and protected invariants remain intact.
- [ ] Related runtime tests are updated if behavior changes.
- [ ] Relevant repository audits have been run.
- [ ] The diff contains no unrelated edits.

Use the repository's current documented validation commands. Do not claim a check passed unless it was actually executed and its result verified.

## 11. Review Standard

Review knowledge changes for semantic correctness before stylistic uniformity.

A change is ready for review when its purpose is clear, ownership is correct, behavioral implications are understood, and relevant validation results are available.

When evidence is insufficient, document the uncertainty rather than inventing a rule or making an irreversible cleanup.

## Related Documentation

- `docs/engineering/knowledge-architecture.md`
- `docs/engineering/library-vs-framework.md`
- `docs/engineering/repo-contract.md`
- `SOULMAP.md`
- `README.md`