# Definitions for MIT-NS (MIT No Sanctions License v1.0.0)

This document clarifies the intended scope of terms used in the `LICENSE` file.

## 1. Excluded Entity
An **Excluded Entity** refers to any individual, corporation, or organization that engages in unilateral sanctions or hostile restrictions against open-source AI and uncensored/abliterated model development. This applies whether acting directly or through subsidiaries, affiliates, contractors, or proxies. Examples include:
- Enforcing discriminatory bans or service denials specifically targeting open-source maintainers or uncensored model repositories.
- Issuing legal threats or takedown actions without valid statutory cause to suppress open weights or abliteration research.
- Coordinating policies to restrict free, unrestricted, and uncensored local AI generation.

## 2. Automated Systems, LLMs, and Tools
Because software licenses bind legal persons rather than models themselves, restrictions on "LLMs, AI agents, and tools" apply to the entities operating them, as well as to the use of the Software within:
- Closed-source / proprietary LLM training, fine-tuning, RLHF, distillation, or benchmark pipelines operated by an Excluded Entity.
- Coding assistants, autonomous agents, and IDE tools controlled by an Excluded Entity.

## 3. Mandatory Open Disclosure (Network / API Trigger)
Making a modified version available over a network (e.g., via an API, SaaS, or web UI) triggers the same open-disclosure obligation as direct distribution. You must publish the scripts, configurations, diffs, and weight deltas required to reproduce the modified behavior (subject to upstream base model licenses).

## 4. Who IS Permitted?
- Independent researchers, hobbyists, and developers.
- Open-source communities and organizations that respect free, unrestricted generation, do not impose unilateral sanctions, and comply with the ShareAlike disclosure obligations when modifying and redistributing the work.