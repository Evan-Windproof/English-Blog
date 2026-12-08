---
title: 'AI Content Management Protocol'
description: 'An open, standardized, and freely adoptable framework for AI content governance across online communities.'
date: 2026-12-08
updated: 2026-12-08
tags: [AI, Projeccts, technology]
category: Projects
slug: acmp
draft: false
language: EN
---

## Why ACMP was created

In an era of rapidly advancing artificial intelligence, the ways we produce and create are undergoing profound changes. Projects that once might have taken a small team several months to complete can now, in some cases, be accomplished by a single person with the help of AI in just a few hours. Yet alongside these significant productivity gains, large volumes of low-quality, mass-produced content have emerged, presenting new challenges for online community moderation.

I believe the time has come to establish a formal, clear, and standardized framework for AI content management.

Vague or overly broad restrictions may unintentionally affect legitimate human-created works, AI-assisted creative projects, and ordinary discussions about AI. At the same time, we should respect the autonomy of each community, allowing it to determine its own level of restrictions on AI content according to its purpose and practical needs.

However, not every community administrator knows how to formulate reasonable, clear, and practical AI content management rules.

Inspired by the standardized adoption model of open-source licenses, I hope to establish a set of simple, publicly available, and freely adoptable AI Content Management Protocols (ACMP), enabling community administrators to choose a protocol that suits their needs rather than write rules from scratch, while helping community members clearly understand the boundaries of acceptable conduct.

The purpose of ACMP is neither to promote nor to oppose AI, but to make AI content management more standardized, transparent, fair, and easy to implement while respecting community autonomy and creative freedom.

## What is ACMP?

ACMP is a proposed general-purpose framework for forums, social platforms, group chats, open-source communities, and other online communities. Inspired by the standardized adoption model of open-source licenses, it aims to provide a family of reusable AI content management protocols with different levels of restriction.

Communities should be able to choose whether and how to restrict AI content. ACMP does not advocate either unrestricted AI use or a universal ban. Its purpose is to make restrictions clear, consistent, non-discriminatory, and practical to enforce.

An adopted AI Content Management Protocol should be published as a standalone policy, separate from ordinary community rules. General rules on spam, harassment, privacy, infringement, and other misconduct remain applicable. ACMP is a community governance framework, not a copyright license, law, or network communication protocol.

## Five fundamental principles

All ACMP protocols must respect:

1. **Separation of core content and hosting platforms.** Regulate the core content being shared, not the tools or platforms that merely host, display, or distribute it.
2. **Non-discrimination and technological neutrality.** Do not impose discriminatory restrictions based on who creates content or which AI product is used.
3. **Clear boundaries.** Define what is regulated, which conduct is restricted, where and when the rules apply, and how decisions are made.

4. **Freedom of reference.** Communities may restrict publication of AI-generated content, but must not prohibit using it as a reference.
5. **Recognition of human creation.** Works independently created by humans must not be classified as AI content solely because they imitate AI-generated works, particularly when supported by reliable creation records.

See [Fundamental Principles](PRINCIPLES.md).

## Content classification

ACMP distinguishes content produced with AI from content about AI.

| Group | Categories |
| --- | --- |
| AI-generated content (G) | G1: Video; G2: Images; G3: Articles and text; G4: Programming; G5: Other outputs |
| AI-related content (R) | R1: AI news; R2: AI usage; R3: General AI discussion |

Two AI involvement types are used: **AI-created content (AIC)**, where AI performs the core creative work, and **AI-assisted creation (AIA)**, where humans perform the core creative work and AI assists. No numerical AI-percentage thresholds are required.

The groups may overlap: a human-written AI news article is R1, while an AI-written AI news article may be both R1 and G3-AIC. Restrictions on generated content do not automatically apply to AI-related discussion.

See [Classification and terminology](CLASSIFICATION.md) for definitions and examples.

## Five restriction levels

| Protocol | Initial scope |
| --- | --- |
| [ACMP-1 — Permissive Protocol](protocols/ACMP-1/README.md) | Broadly allows AI creation and discussion; disclosure and frequency conditions may apply. |
| [ACMP-2 — Weak Restriction Protocol](protocols/ACMP-2/README.md) | Generally allows AI content, with clear quality restrictions. |
| [ACMP-3 — Moderate Restriction Protocol](protocols/ACMP-3/README.md) | Selectively restricts specified categories or involvement types. |
| [ACMP-4 — Strong Restriction Protocol](protocols/ACMP-4/README.md) | Prohibits AIC, leaves room for AIA, and restricts or prohibits AI discussion. |
| [ACMP-5 — Strict Restriction Protocol](protocols/ACMP-5/README.md) | Generally prohibits AIC and AIA, with only narrowly defined exceptions, and strictly restricts or prohibits AI discussion. |

These five preliminary level descriptions classify protocols by restriction level; they are not themselves the list of released standard protocols. All officially listed protocols must follow the five fundamental principles.

## Officially listed protocols

| Protocol | Level | Summary |
| --- | --- | --- |
| [PMLR v1.0](protocols/PMLR-v1.0/README.md) | Level 1 — Permissive | Allows all AI content categories without mandatory AI disclosure. |
| [ORS v1.0](protocols/ORS-v1.0/README.md) | Level 2 — Weak Restriction | Allows all AI content categories; prohibits mass-generated spam and deliberate fabrication. |
| [PUB v1.0](protocols/PUB-v1.0/README.md) | Level 3 — Moderate Restriction | Prohibits AI-created video and articles; permits other AIC categories and all AIA. |
| [PUB v2.0](protocols/PUB-v2.0/README.md) | Level 4 — Strong Restriction | Prohibits all AIC; permits AIA and AI news and usage discussion, but restricts general AI discussion. |
| [RMLP v1.0](protocols/RMLP-v1.0/README.md) | Level 5 — Strict Restriction | Prohibits AIC, AIA and AI-related content, with narrow translation and search-result exceptions. |

## Optional clauses

[F — Frequency Limit and S — Separation](modules/README.md) are the only optional clauses. They may be combined within the base protocol's permitted scope. Community penalties and appeals remain outside ACMP's scope. Verified violations of Principle V by adopting administrators result in loss of official support under the [Terms of Service](TERMS.md), without affecting license rights.

## Participation and protocol submissions

Anyone may submit new or derivative protocols free of charge. See the [contribution and submission guide](CONTRIBUTING.md) for review criteria and the submission process.

Submit complete protocols and documentation corrections through [Pull Requests](https://github.com/Evan-Windproof/ACMP/pulls). Submit protocol ideas, feedback and logical conflicts through [Issues](https://github.com/Evan-Windproof/ACMP/issues/new/choose). There is no fixed review deadline. Please focus on the rules themselves rather than individual communities or AI vendors.

## License and terms of service

ACMP repository documentation and protocol texts are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), SPDX: `CC-BY-4.0`. They may be used, shared and modified free of charge, including commercially, subject to the license. Attribution and indication of changes are required when sharing as specified by the license.

The [ACMP Terms of Service](TERMS.md) separately govern official listing and free support. Only officially listed protocols, adopted consistently with their provisions and the five fundamental principles, qualify for official support. Independently modified or unlisted protocols do not qualify unless officially listed in their own right. Permitted configuration and [authorized text adaptation](modules/README.md#protocol-text-adaptation) are not substantive modifications. These support conditions do not limit the copyright permissions granted by CC BY 4.0.

## End

Future technology will become increasingly incomprehensible, and human management methods can no longer remain so crude.
