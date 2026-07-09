---
type: company
name: Beeper
slug: beeper
website: https://www.beeper.com
categories: [ai-email, unified-messaging]
status: ingested
ingested: 2026-07-07
source_pages: 13
---

# Beeper

> "All your chats in one app" — a universal chat client unifying 10+ messaging networks, built on Matrix.

## Gist
Beeper (part of Automattic since 2024) is a universal chat app: WhatsApp, Instagram, Telegram, Signal, Messenger, X, Google Messages/Chat/Voice, LinkedIn, Discord, and Slack in a single cross-platform inbox. Its differentiators are privacy engineering (on-device connections, open-source bridges, Matrix protocol) and "chat superpowers" (reminders, scheduling, multi-account). It's consumer infrastructure, not a networking or CRM product — but it sits on the same asset everyone else here mines: all your conversations. ([source](../../raw/beeper/beeper_home.md), [source](../../raw/beeper/beeper_faq.md))

## Product & Features
- **Unified inbox across 10+ networks** — one app, all devices (iOS, Android, macOS, Windows, Linux, ChromeOS), seamless sync. ([source](../../raw/beeper/beeper_home.md))
- **On-device connections** — messages go device→network directly for "maximum privacy"; zero-access encrypted backups. ([source](../../raw/beeper/beeper_home.md))
- **Built on Matrix** — open-source protocol; Beeper open-sources all its bridges and funds the Matrix Foundation; explicitly anti-walled-garden (links the xkcd standards comics). ([source](../../raw/beeper/beeper_faq.md))
- **Chat superpowers** — reminders, send-later, AI voice-note transcription, incognito mode, multi-account per network. ([source](../../raw/beeper/beeper_plus-plus.md))
- **Pricing** — free up to 5 accounts; Beeper Plus from $9.99/mo; "Plus Plus" unlimited tier at $49.99/mo. ([source](../../raw/beeper/beeper_faq.md), [source](../../raw/beeper/beeper_plus-plus.md))
- **Desktop API** — a page exists for programmatic access to your chats ([sitemap](../../raw/beeper/beeper_page-sitemap-xml.md)) — the hook by which agent products could sit on top of Beeper.
- Very active shipping cadence: public changelogs per platform (recent: LINE support, sticker packs, raise-to-listen). ([source](../../raw/beeper/beeper_changelog_android.md))

## About & Story
Part of Automattic (Tumblr, WordPress.com, Pocket Casts, Day One). CEO Kishan Bagaria invites bug reports via "DM our CEO on X (seriously!)". Notably deferential to the platforms it bridges: "We respect the platforms we integrate with and their business models… we're here to amplify that." ([source](../../raw/beeper/beeper_faq.md), [source](../../raw/beeper/beeper_home.md))

## Tone & Voice
Hacker-friendly consumer voice: emoji-studded changelogs, xkcd citations, open-source pride, trust talk ("Our primary objective is to earn and keep your trust"). Reads like a beloved indie utility rather than a venture pitch:
- "We hate the idea of private, siloed chat networks."
- "Messaging made easy."

## Vision & Positioning
- **Category:** universal/unified messaging within [[AI Email & Messaging]] — though AI is a minor feature (voice transcription), not the identity.
- **Enemy:** chat-network silos and lock-in; *not* the attention economy (contrast [[Avec]]) and *not* manual CRM work (contrast the GTM cluster).
- **Relevance to this landscape:** the unified-chat layer is upstream of relationship tools — whoever owns all conversations owns the raw material of [[Relationship Intelligence]]. The Desktop API makes that explicit.

## Connections
- **Rivals / overlaps:** [[Avec]] — both tame personal comms with a better client; [[Poke]] — AI over personal messages (to confirm); Texts-style competitors not named on site; [[NOX]] names Beeper directly in its comparison pages.
- **Concepts:** [[AI Email & Messaging]].
- **Mentions:** Automattic, Matrix Foundation, Apple/Google/Meta (disclaimed), WhatsApp, Instagram, Telegram, Signal, Messenger, X, LinkedIn, Discord, Slack, LINE.

## Sources
- [beeper_home.md](../../raw/beeper/beeper_home.md) — networks, privacy, positioning.
- [beeper_faq.md](../../raw/beeper/beeper_faq.md) — Automattic ownership, Matrix, pricing, trust stance.
- [beeper_plus-plus.md](../../raw/beeper/beeper_plus-plus.md) — top pricing tier and features.
- [beeper_changelog_android.md](../../raw/beeper/beeper_changelog_android.md) — shipping cadence, LINE support.
- [beeper_download.md](../../raw/beeper/beeper_download.md) (+ windows/linux variants) — platform coverage.
- Sitemaps ([pages](../../raw/beeper/beeper_page-sitemap-xml.md), [changelog](../../raw/beeper/beeper_changelog-sitemap-xml.md), [image](../../raw/beeper/beeper_image-sitemap-1-xml.md), [news](../../raw/beeper/beeper_news-sitemap-xml.md), [client changelog](../../raw/beeper/beeper_changelog-client-sitemap-xml.md)) — desktop-api page, site structure.
