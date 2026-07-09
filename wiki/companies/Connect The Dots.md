---
type: company
name: Connect The Dots
slug: ctd
website: https://ctd.ai
categories: [relationship-intelligence, warm-intros, ai-networking]
status: ingested
ingested: 2026-07-07
source_pages: 15
---

# Connect The Dots

> "Get a warm intro to anyone." — CTD turns your team's collective relationships into the shortest warm path to any person or company.

## Gist
Connect The Dots (CTD) is a [[Relationship Intelligence]] platform built by Salesforce veterans: it ingests email history (headers only by default), LinkedIn connections, and CRM data to build a deduplicated, *scored* relationship graph — personal, team-wide ("Supergraph"), or company-wide with zero-touch rollout. Its sharpest differentiators are distribution surfaces: the whole graph is queryable via API and MCP, so you can ask Claude "who do we know at Northwind?" and act on the answer. Free for individuals, priced up through teams to enterprise; verticalized pitches for VC and PE. ([source](../../raw/ctd/ctd_home.md))

## Product & Features
- **Relationship graph from signals** — Gmail/Outlook (metadata-only default: "headers, not your inbox"), LinkedIn connections & messages; calendar/WhatsApp/SMS "coming soon." Relationships scored by frequency and recency of real interaction. [[Automated Activity Capture]] ([source](../../raw/ctd/ctd_integrations-google-html.md), [source](../../raw/ctd/ctd_integrations-outlook-html.md))
- **Warm path search** — "search any company and instantly see who you already know there," with every path scored and ranked. [[Warm Introductions]] ([source](../../raw/ctd/ctd_individual-html.md))
- **Team Supergraph** — up to 25 members merge networks; external members (advisors, investors, board) join free, multiplying reach; company plan = unlimited externals + zero-touch email-server-level rollout ("no opt-in"). ([source](../../raw/ctd/ctd_team-html.md), [source](../../raw/ctd/ctd_business-html.md))
- **Ghost emails** — draft the intro email *for* the colleague who owns the relationship; "they just hit Send." ([source](../../raw/ctd/ctd_team-html.md))
- **Job-change tracking** — alerts when contacts/champions move, "turn old relationships into fresh opportunities." ([source](../../raw/ctd/ctd_home.md))
- **API & MCP** — REST API (two headers, no OAuth); MCP server for Claude, Cursor, any MCP client; example prompts: "Show me all the CROs in New York we can actually get to," "paths our investors have into our most important deals." Custom Claude skills and Slack bots promoted. [[Network as API]] ([source](../../raw/ctd/ctd_integrations-api-html.md), [source](../../raw/ctd/ctd_integrations-mcp-html.md))
- **CRM enrichment** — daily two-way sync with Salesforce/HubSpot: relationship score, warm-path count, and clean contact data pushed onto accounts. ([source](../../raw/ctd/ctd_integrations-salesforce-html.md), [source](../../raw/ctd/ctd_integrations-hubspot-html.md))
- **Dottie AI** — an AI assistant included on all plans (named but not detailed). ([source](../../raw/ctd/ctd_pricing-html.md))
- **Pricing** — Free / Professional $20/mo / Team $40/user/mo / Business custom; SOC 2 Type II, SSO/SCIM, E2E encryption claims; Portfolio Program discount for VC portfolios. ([source](../../raw/ctd/ctd_pricing-html.md))

## About & Story
Founded by **Drew Sechrist** (CEO) — Salesforce veteran who "helped grow the company from $0 to over $1B in revenue" as its #1 global sales manager/AE — with **Ian Swinson** (design/marketing, Salesforce alum) and **Luka Trikic** (COO/engineering). The origin story *is* the pitch: warm intros are how Salesforce was built, CTD automates that playbook. Values page: "Do no harm. Do not enable harm." Reviews cite Bessemer's Jeff Epstein ("Warm introductions are like gold. Connect The Dots is how you mine the gold") and David Rudnitsky. ([source](../../raw/ctd/ctd_about-html.md), [source](../../raw/ctd/ctd_reviews-html.md))

## Tone & Voice
Sales-leader war-story register: concrete, stat-forward ("92% of senior executives ignore cold outreach"), vivid hidden-path anecdotes ("An analyst's college roommate is chief of staff to a target's CEO"). Recurring anti-LinkedIn refrain:
- "LinkedIn shows connections. CTD shows relationships."
- "Cold emails get deleted. Warm introductions get meetings."
- "The relationships exist. The firm just can't see them."

## Vision & Positioning
- **Category claim:** "the relationship layer" (for VC), "the portfolio network layer" (for PE) — network intelligence as a *layer* above CRM.
- **Enemy:** cold outreach (explicitly, everywhere) and LinkedIn's meaningless connections; CRMs that can't answer "who actually knows this person?"
- **Vision:** individuals carry their network for life (free tier); companies treat the collective network as a searchable, accountable asset; AI agents query it via MCP.

## Connections
- **Rivals / overlaps:** [[Affinity]] — closest incumbent rival: same warm-path + auto-capture thesis, but Affinity is a full CRM while CTD layers on any CRM (and CTD's free individual tier attacks from below); [[The Swarm]] — network-graph rival (to confirm); [[Village]] — path-finding (to confirm); [[Boardy]] — brokerage vs. CTD's visibility+tooling; [[Clay]] — both enrich CRMs, from different data (relationships vs. external data).
- **Concepts:** [[Relationship Intelligence]], [[Warm Introductions]], [[Automated Activity Capture]], [[Network as API]], [[Data Enrichment]].
- **Mentions:** Salesforce (origin + integration), HubSpot, LinkedIn (enemy), Claude/Anthropic (deep MCP embrace), Cursor, Gmail/Google Workspace, Outlook/Microsoft 365, Bessemer Venture Partners.

## Sources
- [ctd_home.md](../../raw/ctd/ctd_home.md) — pitch, signals, graph, MCP demo.
- [ctd_about-html.md](../../raw/ctd/ctd_about-html.md) — founders, Salesforce story, values.
- [ctd_individual-html.md](../../raw/ctd/ctd_individual-html.md) — personal network product.
- [ctd_team-html.md](../../raw/ctd/ctd_team-html.md) — Supergraph, ghost emails, external members.
- [ctd_business-html.md](../../raw/ctd/ctd_business-html.md) — zero-touch rollout, enterprise.
- [ctd_venture-capital-html.md](../../raw/ctd/ctd_venture-capital-html.md), [ctd_private-equity-html.md](../../raw/ctd/ctd_private-equity-html.md) — vertical pitches, anti-cold-outreach stats.
- [ctd_integrations-api-html.md](../../raw/ctd/ctd_integrations-api-html.md), [ctd_integrations-mcp-html.md](../../raw/ctd/ctd_integrations-mcp-html.md) — API/MCP surfaces.
- [ctd_integrations-google-html.md](../../raw/ctd/ctd_integrations-google-html.md), [ctd_integrations-outlook-html.md](../../raw/ctd/ctd_integrations-outlook-html.md) — metadata-only ingestion.
- [ctd_integrations-salesforce-html.md](../../raw/ctd/ctd_integrations-salesforce-html.md), [ctd_integrations-hubspot-html.md](../../raw/ctd/ctd_integrations-hubspot-html.md) — CRM enrichment.
- [ctd_pricing-html.md](../../raw/ctd/ctd_pricing-html.md) — tiers, Dottie AI.
- [ctd_reviews-html.md](../../raw/ctd/ctd_reviews-html.md) — testimonials.
