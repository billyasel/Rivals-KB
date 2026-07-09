---
type: company
name: Orange Slice
slug: orangeslice
website: https://www.orangeslice.ai
categories: [ai-agents, data-enrichment, gtm-platform]
status: ingested
ingested: 2026-07-07
source_pages: 15
---

# Orange Slice

> "Automate any sales task with AI" — prospecting, enrichment, and revenue workflows through chat, including one command that turns Claude Code into a sales agent.

## Gist
Orange Slice is a chat-first GTM data agent — functionally a self-serve, indie-priced [[Clay]]: describe your ICP in plain English, get researched/enriched/scored lead lists in a spreadsheet UI; qualify inbound with signal-based scoring; manage Salesforce/HubSpot pipelines through conversation. Its most distinctive move is distribution through coding agents: `npx orangeslice@latest` loads its full prospecting/enrichment/outreach toolkit into Claude Code as MCP tools. Credit-based pricing from free to $400/mo. ([source](../../raw/orangeslice/orangeslice_home.md), [source](../../raw/orangeslice/orangeslice_agents.md))

## Product & Features
- **Lead Generation Agent** — natural-language ICP ("Series A fintech in NYC, 50–200 employees, uses Salesforce") → enriched lead list with decision-maker contacts; [[Intent Signals]] layering (funding, job postings, tech adoption, social). ([source](../../raw/orangeslice/orangeslice_product_lead-generation-agent.md))
- **Data Enrichment Agent** — CSV/Sheet in, firmographics/technographics/verified emails+phones out; multi-source live pulls. [[Data Enrichment]] ([source](../../raw/orangeslice/orangeslice_product_data-enrichment-agent.md))
- **Lead Qualification Agent** — scores fit+intent+engagement across demo requests, pricing revisits, badge scans, webinar attendance, CRM/product activity; routes to AE/nurture. ([source](../../raw/orangeslice/orangeslice_product_lead-qualification-agent.md))
- **CRM Agent** — converse with Salesforce/HubSpot: pipeline reads, at-risk flags, follow-up drafts to Gmail, task logging — "your CRM, without the clicking." ([source](../../raw/orangeslice/orangeslice_product_crm-agent.md))
- **Workflows** — "run revenue like an engineered system": checkpoints, retries, observability; bring-your-own model and vendor keys. [[Workflow Automation]], [[GTM Engineering]] ([source](../../raw/orangeslice/orangeslice_product_workflows.md))
- **Claude Code integration** — one npx command loads prospecting/enrichment/scraping/social-listening/outreach tools into a Claude session; blog ships a full "cold email writing" skill file for Claude Code. [[Network as API]] ([source](../../raw/orangeslice/orangeslice_agents.md), [source](../../raw/orangeslice/orangeslice_blog_cold-email-writing-skill-for-claude-code.md))
- **Pricing** — Free (10 messages, 2k credits) / $20 / $100 / $400 per month by credits; partner program pays 20% for 12 months. ([source](../../raw/orangeslice/orangeslice_pricing.md))

## About & Story
Little formal company story; demo-booking links point to founder-operator **Vihaar Nandigala**. Case study: Pirros replaced a full-time role with one qualification workflow, using Orange Slice as "an ETL pipeline between their CRM and external data." Product blog is reflective and craft-oriented ("the biggest insight… people used the agent as a fast GTM decision engine, not a static workflow builder"). ([source](../../raw/orangeslice/orangeslice_case-studies_pirros.md), [source](../../raw/orangeslice/orangeslice_blog.md))

## Tone & Voice
Developer-adjacent pragmatism: terminal demos, "Three steps. Zero setup.", no enterprise theater. Sells speed and self-serve where Clay sells craft and community:
- "From prompt to pipeline in minutes."
- "Turn Claude Code into the ultimate sales agent."

## Vision & Positioning
- **Category:** agentic GTM data platform — [[AI Agents for GTM]] with a spreadsheet backbone.
- **Enemy:** legacy one-data-point-at-a-time providers, brittle zaps/scripts, boolean-filter prospecting UIs, and CRM clicking.
- **Distribution bet:** meet users inside their coding agent (Claude Code/MCP) — the strongest version of the pattern in this corpus.

## Connections
- **Rivals / overlaps:** [[Clay]] — the same table+enrichment+workflow shape, self-serve vs. Clay's enterprise/agency gravity (Clay even appears as a demo row in Orange Slice's own table); [[Gojiberry]] — signal-driven prospecting agents; [[Attio]]/[[Lightfield]] — CRM-agent overlap from opposite direction.
- **Concepts:** [[AI Agents for GTM]], [[Data Enrichment]], [[Intent Signals]], [[Workflow Automation]], [[GTM Engineering]], [[Network as API]].
- **Mentions:** Claude Code/Claude, Salesforce, HubSpot, Gmail, Google Sheets, Stripe & Supabase (MCPs), LinkedIn, BoxGroup (demo), Pirros (customer).

## Sources
- [orangeslice_home.md](../../raw/orangeslice/orangeslice_home.md) — pitch, table UI, partner program.
- [orangeslice_agents.md](../../raw/orangeslice/orangeslice_agents.md) — Claude Code integration.
- Product pages: [lead-generation-agent](../../raw/orangeslice/orangeslice_product_lead-generation-agent.md), [data-enrichment-agent](../../raw/orangeslice/orangeslice_product_data-enrichment-agent.md), [lead-qualification-agent](../../raw/orangeslice/orangeslice_product_lead-qualification-agent.md), [crm-agent](../../raw/orangeslice/orangeslice_product_crm-agent.md), [workflows](../../raw/orangeslice/orangeslice_product_workflows.md).
- [orangeslice_pricing.md](../../raw/orangeslice/orangeslice_pricing.md) — credit tiers.
- [orangeslice_case-studies_pirros.md](../../raw/orangeslice/orangeslice_case-studies_pirros.md) — customer story.
- [orangeslice_blog.md](../../raw/orangeslice/orangeslice_blog.md), [orangeslice_blog_cold-email-writing-skill-for-claude-code.md](../../raw/orangeslice/orangeslice_blog_cold-email-writing-skill-for-claude-code.md) — tutorials, skill file; two blog URLs 404'd ([1](../../raw/orangeslice/orangeslice_blog_how-to-achieve-gtm-alpha.md), [2](../../raw/orangeslice/orangeslice_blog_how-to-actually-run-these-5-gtm-workflows.md)).
