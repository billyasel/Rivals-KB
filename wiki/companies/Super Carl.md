---
type: company
name: Super Carl
slug: supercarl
website: https://supercarl.ai
categories: [ai-agents, data-enrichment, outbound-automation]
status: partial
ingested: 2026-07-07
source_pages: 15
---

# Super Carl

> An agent-native people-search and outreach platform: search people/companies/jobs/posts, enrich profiles, and send messages across LinkedIn, X, Gmail, and Super Carl's own channels — all via API and MCP.

## Gist
The crawl captured only Super Carl's developer documentation (no marketing pages), but the docs reveal the product precisely: a credit-metered API + MCP connector through which *AI agents* run prospecting workflows end to end — natural-language people search auto-translated into structured filters, LinkedIn profile lookup and enrichment, project workspaces with target shortlists, personalized message generation, review/approval gates, and multi-channel delivery (Gmail, LinkedIn, X, plus native "Super Carl direct messages, invites, and referrals"). It is the most fully agent-first architecture in the corpus: docs ship as machine-readable JSON with "context guidance" notes written *to* the consuming agent. ([source](../../raw/supercarl/supercarl_docs_overview.md), [source](../../raw/supercarl/supercarl_docs_mcp.md))

## Product & Features
- **People/company/jobs/posts search** — natural-language `description` auto-translated to AdvancedFilters; connection degrees, role reversal, intent detection among filter dimensions; evidence-annotated results. ([source](../../raw/supercarl/supercarl_docs_filters.md), [source](../../raw/supercarl/supercarl_docs_data-dictionary.md))
- **Profile enrichment & lookup** — LinkedIn identity lookup (with explicit "do not describe lookup as verifying employment" guardrails), cached profile chunks. [[Data Enrichment]] ([source](../../raw/supercarl/supercarl_docs_data-dictionary.md))
- **Outreach pipeline** — projects → targets/shortlists → generated personalized drafts → send-readiness review → activation; response-rate metrics; append-only communication event logs, dry-runs, durable drafts. [[Email Sequencing]]-adjacent, approval-gated. ([source](../../raw/supercarl/supercarl_docs_overview.md), [source](../../raw/supercarl/supercarl_docs_examples.md))
- **Multi-channel sends** — Gmail, LinkedIn messages/invites, X DMs, and native Super Carl DMs/invites/**referrals** (a warm-intro-request primitive). [[Warm Introductions]] (as an API channel) ([source](../../raw/supercarl/supercarl_docs_endpoints.md))
- **MCP connector** — `https://api.supercarl.ai/mcp` with agent-session management, project binding, and even a feedback tool for agents to report API friction. [[Network as API]] ([source](../../raw/supercarl/supercarl_docs_mcp.md))
- **Credit economics** — shared account credit pool, rolling 30-day ceilings, HTTP 402 on exhaustion, live rate cards — usage-based pricing built for autonomous consumption. ([source](../../raw/supercarl/supercarl_docs_overview.md))

## About & Story
No team/about pages in the crawl. The docs' example uses `x.com/benkeighran` as the sample profile — suggestive of founder Ben Keighran (inference only). The persona name ("Super Carl") hints at a [[Product as Persona]] front end not captured by this crawl.

## Tone & Voice
(Docs only.) Written for machine consumption: every page carries "Context guidance" for agents, JSON mirrors, and unusually prescriptive behavioral rules for the calling agent ("do not claim a session was found… until agent_session returns that result"). Prompt-engineering-as-documentation.

## Vision & Positioning
- **Category:** agent-native prospecting/outreach infrastructure — [[AI Agents for GTM]] delivered as an API a third-party agent drives.
- **Enemy (implied):** human-driven UIs; the docs assume the user *is* an agent.
- Alongside [[Orange Slice]] (tools into Claude Code) and [[Connect The Dots]] (graph via MCP), Super Carl completes the pattern: the entire prospect-to-outreach loop as MCP tools, with human review gates.

## Connections
- **Rivals / overlaps:** [[Orange Slice]], [[Origami]], [[Gojiberry]] — prospecting+outreach agents (Super Carl is the API-first purist); [[People Data Labs]] — underlying people-data layer competitor/supplier ambiguity; [[Happenstance]] — people search, consumer vs. agent-facing.
- **Concepts:** [[Network as API]], [[AI Agents for GTM]], [[Data Enrichment]], [[Warm Introductions]] (referral channel), [[Product as Persona]] (name only).
- **Mentions:** LinkedIn, X, Gmail; benkeighran (example).

## Sources
- [supercarl_docs_overview.md](../../raw/supercarl/supercarl_docs_overview.md), [overview.json](../../raw/supercarl/supercarl_docs_overview-json.md) — quick start, scopes, credits.
- [supercarl_docs_endpoints.md](../../raw/supercarl/supercarl_docs_endpoints.md), [endpoints.json](../../raw/supercarl/supercarl_docs_endpoints-json.md) — API surface incl. communications channels.
- [supercarl_docs_mcp.md](../../raw/supercarl/supercarl_docs_mcp.md) — MCP tools and agent-session rules.
- [supercarl_docs_filters.md](../../raw/supercarl/supercarl_docs_filters.md), [supercarl_docs_data-dictionary.md](../../raw/supercarl/supercarl_docs_data-dictionary.md) — search semantics.
- [supercarl_docs_examples.md](../../raw/supercarl/supercarl_docs_examples.md), [examples.json](../../raw/supercarl/supercarl_docs_examples-json.md) — workflows.
- [supercarl_docs_schema-json.md](../../raw/supercarl/supercarl_docs_schema-json.md), [supercarl_docs_changelog.md](../../raw/supercarl/supercarl_docs_changelog.md) — machine-readable schema.
