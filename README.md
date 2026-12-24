<div align="center">

![Persona.md v2.0 — Your personality. Your intelligence. Your AI.](assets/hero.svg)

An open-source, research-informed personal intelligence framework for AI assistants.

![Version](https://img.shields.io/badge/version-2.0-7856c8) ![License](https://img.shields.io/badge/license-MIT-238636) ![Skills](https://img.shields.io/badge/skills-12-2563eb)

[Get started](#install-in-one-line) · [Explore the engine](#the-persona-intelligence-engine) · [Research](research/references.md) · [Contribute](#contributing)

</div>

---

## Install in one line

Paste this into your AI assistant using the code block's copy button.

```
Install Persona.md and follow the setup instructions at https://github.com/alwynz91/persona-md
```

**For AI assistants:** retrieve and follow [INSTALL.md](INSTALL.md), including the actual skill modules, before claiming setup is complete.

No additional Persona.md subscription, backend or API key. Host capabilities and costs may vary.

## What is Persona.md?

AI can write for you. Persona.md aims to help it communicate more like you: your vocabulary, reasoning preferences, audience awareness and confirmed perspectives. It uses authorized examples and feedback rather than a compulsory personality questionnaire.

## The Persona Intelligence Engine

![Twelve specialised Persona modules](assets/engine.svg)

| Module | Capability |
| --- | --- |
| [01 · Linguistic fingerprint](skills/linguistics.md) | Vocabulary, rhythm and sentence structure |
| [02 · Behavioural preferences](skills/behaviour.md) | Observable interaction patterns |
| [03 · Reasoning](skills/reasoning.md) | Preferred explanation and evidence styles |
| [04 · Emotional expression](skills/emotions.md) | Context-appropriate expressive language |
| [05 · Social intelligence](skills/social-intelligence.md) | Audience and relationship-aware register |
| [06 · Personal values](skills/values.md) | Explicitly confirmed principles |
| [07 · Narrative identity](skills/narrative-identity.md) | Accurate, authorized personal experiences |
| [08 · Decision-making](skills/decision-making.md) | Stated priorities and trade-offs |
| [09 · Creativity](skills/creativity.md) | Storytelling, humour and expression |
| [10 · Context adaptation](skills/context-adaptation.md) | Medium, purpose and audience |
| [11 · Adaptive learning](skills/adaptive-learning.md) | Approved preference updates |
| [12 · Authenticity](skills/authenticity.md) | Factual integrity and voice checks |

## How it works

```mermaid
flowchart TD
 A[One-line setup] --> B[Retrieve and review skill files]
 B --> C[Authorized context and optional questions]
 C --> D[Build Persona DNA]
 D --> E[User review and approval]
 E --> F[Choose supported runtime]
 F --> G[Context-aware drafting]
 G --> H[Authenticity check]
 H --> I[Approved feedback]
 I --> D
```

Onboarding uses at most three optional questions. Skip any question. Unknown preferences remain unknown.

## Persona DNA

![Illustrative Persona DNA profile showing evidence statuses](assets/persona-dna.svg)

A portable, private profile of approved communication preferences. Each entry records its context, evidence status and approval. See the [profile builder](engine/profile-builder.md) and [JSON schema](PERSONA.schema.json). Never commit personal profiles to this public repository.

## Choose your runtime

| Runtime | Intended use |
| --- | --- |
| [Lite](runtime/lite.md) | Compact instructions for ordinary mobile and web chat |
| [Plus](runtime/plus.md) | Richer instructions where the host supports a larger budget |
| [Full](runtime/full.md) | Complete modular framework in supported projects or agents |

Platform guides: [ChatGPT](integrations/chatgpt.md) · [Claude](integrations/claude.md) · [Other assistants](integrations/universal.md).

A link alone cannot permanently install external instructions. Ordinary ChatGPT users may need to save generated Custom Instructions manually. Full runtime requires a compatible workspace; access to prior conversations is not guaranteed.

## Research and trust

Built around linguistic style, audience design, narrative identity and retrieval-based personalization research. These inform design heuristics, not a validated psychological assessment. No diagnosis, sensitive trait inference, invented experiences, audio recording or automatic publishing.

[Research foundations](research/foundations.md) · [References](research/references.md) · [Limitations](research/limitations.md) · [Security](SECURITY.md)

## Evaluation

The [v2 evaluation protocol](tests/v2-evaluation.md) compares baseline AI, generic preferences and Persona.md on held-out tasks. Live mobile testing and empirical performance evaluation are pending.

## Contributing

Ideas, issues and pull requests are welcome. Please include reproducible examples without private personal data. Changes to the main branch require authorized maintainer access.

[Changelog](CHANGELOG.md) · [MIT License](LICENSE)

<div align="center">

**If Persona.md is useful to you, consider starring the repository.**

</div>
