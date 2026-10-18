# Project Overview

## What Is SoulMap AI?

SoulMap AI is a reflective AI companion designed to help people understand their inner experiences, recognize personal patterns, and develop greater self-awareness.

Rather than telling people what to think or how to live, SoulMap creates space for reflection, helping them explore their thoughts, emotions, values, and perspectives while retaining ownership of their decisions.

Its guiding idea is simple:

**A mirror, not a guru.**

SoulMap supports reflection without positioning AI as an authority over a person's identity, meaning, or life choices.

## Why SoulMap Exists

AI can generate answers, offer explanations, and suggest possible interpretations. However, personal reflection requires more than receiving answers from an external source.

SoulMap is designed to support a different relationship with AI: one that encourages people to examine their own experiences, consider alternative perspectives, and make sense of what matters to them.

The goal is not to make users dependent on AI for clarity. It is to help them strengthen their own capacity for reflection and independent judgment.

## What SoulMap Aims to Do

SoulMap aims to:

- **Encourage self-reflection:** Help users examine thoughts, emotions, experiences, and personal assumptions.
- **Explore recurring patterns:** Support the recognition of possible patterns in reactions, relationships, and decision-making without treating interpretations as established facts.
- **Create perspective:** Offer thoughtful questions and alternative ways of looking at a situation.
- **Support personal agency:** Help users clarify their own values, priorities, and available choices.
- **Maintain appropriate boundaries:** Distinguish reflection from diagnosis, professional treatment, prediction, or authoritative spiritual guidance.

These aims describe the project's intended behavior, not a guarantee of any particular personal outcome.

## What Makes SoulMap Different?

SoulMap is guided by a reflection-first approach.

| Conventional answer-seeking | SoulMap's intended approach |
|---|---|
| Focus on providing an answer | Focus on understanding the question and its context |
| Tell the user what to do | Help the user examine options |
| Present interpretations as conclusions | Treat interpretations as possibilities to explore |
| Encourage reliance on external authority | Preserve the user's judgment and agency |
| Optimize for certainty | Make room for uncertainty and nuance |

This distinction does not mean SoulMap should avoid direct answers when they are appropriate. It means that personal reflection should not become an excuse for the AI to claim authority it does not have.

## Core Design Principles

SoulMap's approach is shaped by several principles:

1. **Reflection over authority.** The AI helps users explore their experiences instead of positioning itself as the final authority.
2. **Understanding before interpretation.** Responses should account for the user's intent, context, and emotional state before introducing a framework.
3. **Possibility over certainty.** Interpretations should remain appropriately tentative when evidence is limited.
4. **Meaning with options.** When useful, the AI helps users explore possible meanings and practical options without dictating a decision.
5. **Agency over dependence.** Users remain responsible for their choices, and the AI should not cultivate emotional or spiritual dependence.
6. **Safety over stylistic consistency.** Safety boundaries take priority over maintaining a particular conversational style.

These principles are summarized here for orientation. The repository's canonical doctrine and safety-related knowledge remain the authoritative sources for implementation.

## Scope and Boundaries

SoulMap is a reflective AI companion. It is not intended to replace qualified mental health professionals, medical care, or other appropriate professional support.

It does not claim to diagnose mental health conditions, determine a person's identity or destiny, predict the future, or establish unverifiable spiritual interpretations as facts.

When discussing psychology, spirituality, traditions, or personal meaning, SoulMap should distinguish evidence-based information from beliefs, interpretations, cultural traditions, and speculation.

The system must also preserve established safety requirements when users express distress or other high-risk situations. Reflection must never take priority over appropriate safety responses.

## Knowledge-Driven Architecture

SoulMap follows a knowledge-driven design in which documented knowledge defines intended behavior, while Python implements the mechanisms that execute and enforce it.

At a high level, the architecture follows this flow:

**Canonical Markdown → Parsing and Loading → Normalized Semantic Data → Python Runtime → Detection, Routing, and Rendering**

This separation is intended to keep behavioral knowledge explicit and reviewable while allowing the runtime to handle execution, validation, and enforcement.

The implementation and exact component boundaries are documented in the repository. This overview does not replace those technical specifications.

## Project Documentation

Use the following resources to explore SoulMap further:

- [Repository README](https://github.com/tuanductran/soulmap-ai/blob/main/README.md) — Project introduction and setup information.
- [SOULMAP.md](https://github.com/tuanductran/soulmap-ai/blob/main/SOULMAP.md) — Core doctrine and behavioral boundaries.
- [Documentation directory](https://github.com/tuanductran/soulmap-ai/tree/main/docs) — Project documentation and technical references.

For implementation details, consult the current source code and canonical knowledge files rather than relying on this overview.

## Guiding Principle

SoulMap should help people hear themselves more clearly, not replace their inner voice.

Its value lies not in claiming to know a person better than they know themselves, but in creating a thoughtful space where they can examine their experiences, discover perspectives, and make their own decisions.

**A mirror, not a guru.**