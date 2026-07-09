---
type: company
name: Town
slug: town
website: https://www.town.com
categories: [ai-chief-of-staff, ai-agents]
status: ingested
ingested: 2026-07-07
source_pages: 15
---

# Town

> "Learns how you work, then gets to work." — everyone gets a "Townie": a named AI assistant with its own email address that drafts, briefs, and runs routines the way you would.

## Gist
Town is a San Francisco applied-AI company giving every user a personified assistant (bud@town.com, norm@town.com…) that builds a profile from email/calendar on day one, then works across web, email, Slack, and iOS voice with one shared memory: morning briefings, auto-inbox triage, meeting briefings, person research, custom routines, and — notably — **assistant-to-assistant (A2A) collaboration**. Founded by Jean-Denis Greze and Tony Vincent; Series A announced June 2026 with Fortune coverage. Free → $15 → $49 → $99/mo credit tiers. Anthropic is the primary model provider. ([source](../../raw/town/town_home.md), [source](../../raw/town/town_press.md), [source](../../raw/town/town_pricing.md))

## Product & Features
- **Townies** — named assistants with dedicated email addresses; "they do the work just the way you would"; zero-prompt onboarding ("learned from the work that Jess had already done"). [[Product as Persona]] ([source](../../raw/town/town_home.md))
- **Tasks & routines** — Tasks hub for assistant work and follow-ups; stock routines: Auto-inbox, Morning Briefing, Daily Work Summary, Newsletter Digest, Meeting prep; custom routines by tier. ([source](../../raw/town/town_docs.md))
- **Person research & meeting briefings** — metered lookups per tier (10/50/150 per month) — light [[Data Enrichment]] + [[Meeting Intelligence]] inside the assistant. ([source](../../raw/town/town_pricing.md))
- **A2A collaboration** — assistant-to-assistant collaboration GA'd May 2026 (Pro+): Townies working with each other, the multi-agent analogue of [[Sauna]]'s multiplayer. ([source](../../raw/town/town_updates.md), [source](../../raw/town/town_pricing.md))
- **Safety architecture** — graded autonomy (ask-first / safe-actions / full-auto), per-tool approvals, explicit "lethal trifecta" security doc — the most safety-articulate assistant in the corpus. ([source](../../raw/town/town_docs_safety-modes-approvals.md))
- **Trust & stack transparency** — no training on customer data (contractual with providers: Anthropic primary, OpenAI conditional), public subprocessor list (Convex, Vercel, Sentry). ([source](../../raw/town/town_ai-model-providers.md), [source](../../raw/town/town_subprocessors.md))
- **Pricing** — Free (30 chats/mo) / Starter $15 / Pro $49 / Power $99, credits + pay-as-you-go. ([source](../../raw/town/town_pricing.md))

## About & Story
Founders **Jean-Denis Greze** and **Tony Vincent**; press page thesis: "everyone who manages a complex life and a demanding job deserves a real assistant… one that learns how they work, not one that requires them to learn how it works." Greze writes serious technical essays ("Context Engineering as Search") and a company manifesto ("Software for Everyone") about the long tail of glue work: building software by describing outcomes. Series A June 3, 2026; Fortune: "Town's AI assistants learn your life." ([source](../../raw/town/town_press.md), [source](../../raw/town/town_articles_software-for-everyone.md), [source](../../raw/town/town_articles_context-engineering-as-search.md))

## Tone & Voice
Warm, small-town whimsy over serious engineering: Townies with folksy names (Bud, Norm, Plum, Doug), kinetic typography copy, "unusually helpful." The docs and security pages switch to precise, safety-literate engineering prose — a deliberate two-register brand.

## Vision & Positioning
- **Category:** [[AI Chief of Staff]] with a personified, multi-assistant twist; the "Software for Everyone" essay stretches toward [[Personal Software]] (outcome-described tools without engineering).
- **Enemy:** glue work — "the long tail of busywork that never benefits from real software" — and assistants that require prompt engineering.
- **Differentiators vs. cluster:** named persona per user (vs. one brand persona like [[Poke]]), A2A collaboration, and best-in-class safety/approvals story.

## Connections
- **Rivals / overlaps:** [[Poke]], [[Pally]], [[Tomo]] — consumer assistant cluster (Town is the most work-professional of them); [[Sauna]] — coworker + multiplayer parallel; [[NOX]] (Caspian), [[Slashy]] — inbox-assistant overlap; [[Chief AI]] — same job, institutional market.
- **Concepts:** [[AI Chief of Staff]], [[Product as Persona]], [[Meeting Intelligence]], [[Data Enrichment]] (person lookups), [[Personal Software]] (vision), [[AI Email & Messaging]] (habitat).
- **Mentions:** Anthropic (primary provider), OpenAI, Google/Gmail/Drive, Microsoft, Slack, Notion, Linear, HubSpot, Dropbox, Asana, GitHub, Convex, Vercel, Sentry, Fortune.

## Sources
- [town_home.md](../../raw/town/town_home.md) — Townies pitch.
- [town_press.md](../../raw/town/town_press.md) — founders, Series A, Fortune.
- [town_pricing.md](../../raw/town/town_pricing.md) — tiers, A2A, research lookups.
- [town_docs.md](../../raw/town/town_docs.md), [town_learn.md](../../raw/town/town_learn.md) — onboarding, routines, shared memory.
- [town_docs_safety-modes-approvals.md](../../raw/town/town_docs_safety-modes-approvals.md) — autonomy controls.
- [town_ai-model-providers.md](../../raw/town/town_ai-model-providers.md), [town_subprocessors.md](../../raw/town/town_subprocessors.md), [town_features_security.md](../../raw/town/town_features_security.md) — provider/data posture.
- [town_articles_software-for-everyone.md](../../raw/town/town_articles_software-for-everyone.md), [town_articles_context-engineering-as-search.md](../../raw/town/town_articles_context-engineering-as-search.md) — essays.
- [town_updates.md](../../raw/town/town_updates.md) — changelog (A2A GA, dictation).
- [town_sign-in.md](../../raw/town/town_sign-in.md), [town_sign-up.md](../../raw/town/town_sign-up.md) — auth shells.
