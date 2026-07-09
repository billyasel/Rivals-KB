---
type: company
name: GBrain
slug: gbrain
website: https://github.com/garrytan/gbrain
categories: [company-brain, ai-agents]
status: partial
ingested: 2026-07-07
source_pages: 1
---

# GBrain

> "Search gives you raw pages. GBrain gives you the answer." — Garry Tan's open-source "brain layer" for AI agents: synthesis, knowledge graph, and gap analysis over your people, companies, and meetings.

## Gist
GBrain is not a company but an open-source project by Garry Tan (President & CEO of Y Combinator): a personal/company knowledge base that AI agents read and write. It ingests meetings, emails, tweets, and calls into a self-wiring knowledge graph of people and companies (typed edges like `works_at`, `invested_in`, `founded`), then answers questions with synthesized, cited prose — including what it *doesn't* know. Tan runs it himself at scale: 146k pages, 24.5k people, 5.3k companies, 66 autonomous cron jobs. It's the open-source id of this whole landscape: relationship intelligence rebuilt as agent memory. ([source](../../raw/gbrain/Gbrain.md))

## Product & Features
- **Synthesis layer** — answers ("who works at Acme?", meeting prep for Alice) with citations and explicit gap analysis, not retrieval chunks. ([source](../../raw/gbrain/Gbrain.md))
- **Self-wiring knowledge graph** — every page write extracts entity references and typed edges with zero LLM calls; benchmarked (P@5 49.1%, R@5 97.9% on "BrainBench," +31.4 points over vector-only RAG).
- **Dream cycle** — a 24/7 daemon ingests, enriches every person/company encountered, fixes citations, and consolidates memory overnight: "I wake up smarter than when I went to bed."
- **Company-brain mode** — per-person scoped slices with access control ("never another person's notes"); explicitly aimed at YC's "company brain" Request for Startups.
- **Agent-native distribution** — installed *by* your agent (INSTALL_FOR_AGENTS.md, llms.txt, CLAUDE.md); MCP integration with Claude Code/Codex; runs on OpenClaw/Hermes agent platforms; your hardware, your DB, your keys.

## About & Story
Personal project of Garry Tan, positioned as the production brain behind his own agents, generously open-sourced with a "as my personal agent gets smarter, so does yours" flourish. Signals where YC thinks the space goes (the company-brain RFS). ([source](../../raw/gbrain/Gbrain.md))

## Tone & Voice
Confident hacker-founder README voice — benchmarks, bravado, and imperatives:
- "Your coding agent stops being amnesiac about everything that isn't code."
- "The point of building a 100K-page brain is to use it as a strategic moat."

## Vision & Positioning
- **Category:** the [[Company Brain]] — institutional memory as agent infrastructure; meeting prep, relationship recall, and enrichment without a SaaS vendor.
- **Enemy:** keyword search / "grep in a box" personal-knowledge tools, and amnesiac agents.
- **Landscape significance:** it commoditizes, in open source, the core loop many companies here sell (capture → graph → enrich → brief). A free reference implementation the SaaS players compete against.

## Connections
- **Rivals / overlaps:** [[Connect The Dots]], [[Affinity]] — the who-knows-whom graph, done as OSS; [[Granola]] — meeting ingestion overlap; [[Attio]] — agent-consumable customer graph; [[Personal CRM]] products broadly.
- **Concepts:** [[Company Brain]], [[Network as API]], [[Relationship Intelligence]], [[AI Agents for GTM]] (adjacent).
- **Mentions:** Y Combinator (company-brain RFS), OpenClaw, Hermes, Claude Code, Codex, Render, Railway.

## Sources
- [Gbrain.md](../../raw/gbrain/Gbrain.md) — the GitHub README (entire crawl).
