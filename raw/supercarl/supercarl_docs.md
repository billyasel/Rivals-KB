---
site: supercarl
source_url: https://supercarl.ai/docs
crawled_at: 2026-07-06T22:58:09Z
---

[Skip to main content](https://supercarl.ai/docs#app-main-content)

![Super Carl logo](https://supercarl.ai/assets/images/carl.150.63b0c404b059749e3af970e04cd7e017.png)

Super Carl

How It Works

Why It's Different

Who It Helps

Pricing

About

Log in

Get Started

Docs navigation

Quick start

Data scale

Authentication

Endpoints

CreditsCommunicationsPeople searchProfilesCompaniesJobsOtherOtherOther

Examples

Social proximity

Data dictionary

Filter rules

MCP integration

MCP tools

Changelog

Super Carl API & MCPBuild with the Super Carl search API or connect via MCP. This documentation is optimized for both humans and LLM tooling, with an always-on JSON schema endpoint.

Get API key

Agent-readable slices keep LLM context smaller than the full schema.

Agent overview

REST JSON

MCP JSON

Filters JSON

Quick startAuthenticate with X-API-Key and run LinkedIn lookup, people search, and company-to-people workflows in minutes.

1\. Create an API key in Integrations > Connections. API keys are available on any plan; usage still consumes the owner credit pool.2\. Call /api/v1/credits to inspect the shared account credit pool, current-key usage, and the live search rate card before you scale up.3\. Poll /api/v1/credits/status (or read X-Carl-Credits-\* response headers on any authenticated call) to stay under your 30-day rolling credit ceiling. Exhaustion returns HTTP 402 with a credits\_exhausted body — see credit\_enforcement in the docs schema.4\. Lookup a person by LinkedIn username or full LinkedIn profile URL using /api/v1/search/people (linkedin\_username or linkedin\_profile\_url).5\. Use the returned user\_id to fetch cached profile chunks from /api/v1/profiles/:id/chunks.6\. Call /api/v1/communications/capabilities before sending to learn which channels are actually available for the acting user and target.7\. Create dry-run or live sends with /api/v1/communications; use GET /api/v1/communications/:id or /stream for status and artifacts.8\. Use /api/v1/projects to list project workspaces, /targets to list/add/remove shortlist targets, /metrics to read outreach response rates, /templates to update saved templates, /messages/generate to draft personalized target messages, /target-users/:id/message or /targets/:id/message to save exact drafts, /send-readiness to check review state, and /activate to start approved project delivery.9\. Run people searches with /api/v1/search/people; use description (alias query) which is auto-translated into structured filters unless you supply filters directly.10\. Use /api/v1/search/people/enrich with a search\_id to enrich one result or an entire page.

All API usage draws from the same account credit pool as in-app searches. Use /api/v1/credits for the live rate card and billing semantics. Communications are currently documented as not separately credit-billed.

curl -X POST https://api.supercarl.ai/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"linkedin\_profile\_url": "https://www.linkedin.com/in/reidhoffman/"
}'

\# Read cached chunks only
curl -X GET https://api.supercarl.ai/api/v1/profiles/<USER\_ID>/chunks?posts\_limit=10 \
 -H "X-API-Key: <YOUR\_API\_KEY>"

\# Check message-channel readiness
curl -X POST https://api.supercarl.ai/api/v1/communications/capabilities \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"linkedin\_profile\_url": "https://www.linkedin.com/in/reidhoffman/"
}'

\# List project workspaces and target response metrics
curl -X GET https://api.supercarl.ai/api/v1/projects \
 -H "X-API-Key: <YOUR\_API\_KEY>"

curl -X GET https://api.supercarl.ai/api/v1/projects/<PROJECT\_ID>/metrics \
 -H "X-API-Key: <YOUR\_API\_KEY>"

Company filters end to endThere are two supported paths. NL-first uses one people search where description translation can resolve company filters automatically. Company-first uses a dedicated company preview, then passes the returned company cohort into people search.

1\. NL-first: Include company-only constraints in description (funding stage, company status/type, headcount or hiring growth, website traffic, technologies). The system can resolve them into company-search-backed people filters.2\. Company-first: Call company preview first, then pass annotationPayload.preview.search\_id into people filters as companies.include\_company\_search\_id (or exclude\_company\_search\_id).

REST example: NL-first (single call)

curl -X POST <BASE\_URL>/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"description": "Founding engineers in SF at Series A AI infrastructure companies hiring for platform roles",
"limit": 10,
"offset": 0
}'

\# Check response metadata:
\# search\_metadata.filters.advanced.companies.include\_company\_search\_id
\# search\_metadata.company\_search\_filters.include.{applied,capped,dropped,reason,total,limit}
\# search\_metadata.no\_results\_reason (optional: present on zero-result responses with deterministic reason)

REST example: Company-first then people

\# 1) Build a company cohort
curl -X POST <BASE\_URL>/api/v1/companies/search/preview \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"query": "Series A-B AI infrastructure companies in California with 200+ employees",
"preview\_limit": 10
}'

\# Save annotationPayload.preview.search\_id as COMPANY\_SEARCH\_ID

\# 2) Use that company cohort in people search
curl -X POST <BASE\_URL>/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"description": "CTO or VP Engineering at those companies",
"filters": {
"companies": {
"include\_company\_search\_id": "COMPANY\_SEARCH\_ID"
}
},
"limit": 20,
"offset": 0
}'

\# Optional: use companies.exclude\_company\_search\_id to subtract a cohort.

MCP tool sequence: Company-first then people

{
"tool": "preview\_company\_search",
"arguments": {
"natural\_language\_query": "Series A-B AI infrastructure companies in California with 200+ employees",
"preview\_limit": 10,
"filters\_override": null,
"filters\_override\_mode": "replace"
}
}

{
"tool": "preview\_people\_search",
"arguments": {
"natural\_language\_query": "CTO or VP Engineering at those companies",
"preview\_limit": 5,
"show\_more": false,
"preview\_offset": null,
"filter\_updates": {
"companies": { "include\_company\_search\_id": "<COMPANY\_SEARCH\_ID>" },
"job\_titles": {
"include": \["CTO", "VP Engineering"\],
"exclude": \[\],
"mode": "boost",
"exact": false,
"current\_only": true
}
},
"filters\_override": null,
"enrich\_preview": false,
"enrich\_limit": 3,
"return\_facets": true
}
}

Always inspect search\_metadata.company\_search\_filters in people-search responses. It shows whether company search joins were applied, capped, or dropped. Joins over 10,000 companies apply the top-ranked 10,000 and include a cap indicator.

Data scaleStatic corpus and refresh-cadence metadata published for agent planning and integration design.

Static platform-scale figures for integration planning, agent routing, and evaluation workflows. These are published values, not live query-time counters.

Current ingest cadence is approximately 75M profile updates per week. That operating rate is intended to support practical LinkedIn-wide coverage as the current rollout completes over the next few weeks.As of Apr 2, 2026

Dataset envelope

1B+Profiles

50M+Companies

Weekly updates

75M+Profile updates per week

Monthly updates

300M+Profile updates per month

50M+Company updates per month

10M+Job posting updates per month

25M+Post and activity updates per month

\- These figures are grounded in production ingest programs and are published statically so public endpoints remain cheap and predictable.\- The public API focuses on search and enrichment speed; it does not compute expensive live corpus counts per request.\- Provider names are intentionally omitted from public metadata. Use the dataset shape and refresh cadence below instead.

AuthenticationInclude the API key in every request. Keys are managed by the billing account owner.

Header: X-API-KeyScopes: search, profiles-read, enrich, communications, contacts-read, contacts-write, contacts-delegate-resolveTeam members can search on behalf of the owner by passing delegate\_user\_id (must be an allocated seat).

EndpointsSearch, preview, refresh, and fetch profiles.

Credits

GET/api/v1/credits

Fetch the shared account credit-pool summary for the authenticated API key, current-key usage counters, the active search rate card, and billing semantics for each public API operation.


Request schema


Response schema

GET/api/v1/credits/status

Lightweight rolling-window credit status for the authenticated API key owner. Returns { tier, limit, used, remaining, window\_start, window\_days, reset\_at, as\_of }. Mirrors the X-Carl-Credits-\* response headers emitted on every authenticated call. Safe to poll — remains reachable at or over the credit ceiling.


Response schema

Communications

POST/api/v1/communications/capabilitiesScopes: communications

Resolve the acting user, target identity, and per-channel readiness for Super Carl direct messages, Super Carl invites, Super Carl referrals, Gmail sends, LinkedIn sends, and X sends.


Request schema


Response schema

POST/api/v1/communicationsScopes: communications

Create a generic outbound communication record and send, invite, request referral, save a durable draft, or dry-run delivery through one of the supported channels.


Request schema


Response schema

GET/api/v1/communications/:communicationIdScopes: communications

Fetch a communication record with normalized status, recent events, task metadata, reasoning lookup, and artifact URLs.


Response schema

GET/api/v1/communications/:communicationId/eventsScopes: communications

Fetch the append-only communication event log.


Request schema


Response schema

GET/api/v1/communications/:communicationId/streamScopes: communications

Server-sent events stream for communication status changes, artifacts, and completion.


Response schema

GET/api/v1/communications/:communicationId/artifacts/:filenameScopes: communications

Proxy an artifact or screenshot attached to a communication.


Response schema

People search

POST/api/v1/search/peopleScopes: search

Run a full people search or direct lookup by LinkedIn username or full LinkedIn profile URL. The description (or query alias) is auto-translated into AdvancedFilters by default; pass filters/search\_metadata for explicit structured constraints. New lookups are enriched automatically. Set include\_evidence\_text=true or include\_evidence\_json=true to inline profile evidence for eval or LLM ranking workflows. Person rows include requester-relative previous-correspondence fields across synced/API channels when a Super Carl user identity is resolved.


Request schema


Response schema

POST/api/v1/search/people/previewScopes: search

Run a preview people search (auto-translated description/query, no enrichment, not enrichable). LinkedIn lookup is not supported. include\_evidence\_text is optional when you need inline profile evidence on preview rows.


Request schema


Response schema

POST/api/v1/search/people/enrichScopes: enrich

Re-run a full search with enrichment enabled using a search\_id. Provide target\_user\_id to enrich one user, or omit it to enrich the current page of results. include\_evidence\_text can be supplied here even if the original search omitted it.


Request schema


Response schema

Profiles

GET/api/v1/profiles/:id/chunksScopes: profiles-read

Fetch cached profile chunks (no refresh).


Request schema


Response schema

See Data dictionary: ProfileChunk

GET/api/v1/profiles/:id/textScopes: profiles-read

Fetch profile text ready for LLM embeddings or contextual matching.


Request schema


Response schema

GET/api/v1/profiles/:idScopes: profiles-read

Fetch a profile snapshot by user id.


Response schema

Companies

POST/api/v1/companies/search/previewScopes: search

Search companies in preview or detailed mode. Natural language queries are translated into company filters; returns a company search\_id for follow-on people search joins. Set result\_mode=detailed to expand each row with richer company fields, and include\_evidence\_text=true to inline evidence text built from stored company docs/posts.


Request schema


Response schema

Jobs

POST/api/v1/search/jobs/previewScopes: search

Natural-language job search scored against the viewer social-graph overlay. Accepts the full AdvancedFilters doc (hiring.\*, companies.include/exclude, industries, company\_stage, locations). Each result row is decorated with a network block summarizing 1st/2nd-degree connections the viewer has at the posting company.


Request schema


Response schema

POST/api/v1/search/jobs/with-peopleScopes: search

The 'map a job to a path in' surface. Groups job\_search\_preview results by company and returns an inline slice of the viewer's 1st/2nd-degree people at each company. Billed as one preview search; sub-queries are linked via parent\_search\_activity\_id.


Request schema


Response schema

Other

GET/api/v1/contacts/reconciliation/schemaScopes: contacts-read, search

Return the public contact reconciliation row schema, supported modes, review actions, and batch limits for agent-assisted spreadsheet reconciliation. Existing MCP connector keys with the legacy search scope can use this read-only compatibility path.


Request schema


Response schema

POST/api/v1/contacts/delegate-resolveScopes: contacts-delegate-resolve

API-key-only batch contact resolver for integrations that need to resolve contacts from the perspective of a supplied delegate person instead of the API key owner. The delegate is required and can be supplied by Super Carl id or LinkedIn URL/username. The endpoint accepts up to 100 contacts per call and returns compact resolved-profile projections plus evidence/reasons. It is intentionally not exposed through MCP or OAuth connector scopes.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/runsScopes: contacts-read, search

Create a bounded contact reconciliation run for a user-supplied spreadsheet or agent-normalized contact sheet. This sets up workflow/audit state only; applying changes still requires contacts-write.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/runs/:runId/batches/previewScopes: contacts-read, search

Preview up to 100 normalized spreadsheet rows before applying them. Preview writes audit rows for the reconciliation run but does not mutate contact state, and remains available to existing MCP connector keys with the legacy search scope.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/runs/:runId/batchesScopes: contacts-write

Apply a reviewed batch of up to 100 normalized spreadsheet rows. Likely matches remain candidates until a later explicit confirm action.


Request schema


Response schema

GET/api/v1/contacts/reconciliation/runs/:runIdScopes: contacts-read, search

Read reconciliation run status, aggregate row summary, and recent batch metadata.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/runs/:runId/finalizeScopes: contacts-write

Finalize a reconciliation run after reviewed batches are applied.


Request schema


Response schema

GET/api/v1/contacts/reconciliation/reviewScopes: contacts-read, search

List contact review entities in the same buckets exposed by the incoming/review tab, including likely\_match, needs\_review, unresolved, approved, and ignored.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/review/bulkScopes: contacts-write

Apply up to 100 explicit review actions in one call. Bulk confirm can use entity\_ids alone to confirm each row's stored proposed/top candidate, or items with per-row candidate\_user\_id overrides.


Request schema


Response schema

GET/api/v1/contacts/reconciliation/review/:entityId/candidatesScopes: contacts-read, search

Fetch candidate Super Carl user matches for one contact review entity before confirming or rejecting.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/review/:entityId/confirmScopes: contacts-write

Confirm one specific candidate user for a contact review entity. This is the explicit promotion step for likely matches.


Request schema


Response schema

POST/api/v1/contacts/reconciliation/review/:entityId/:actionScopes: contacts-write

Review mutation endpoint for needs-review, not-a-match, ignore, and restore actions. These mirror the incoming/review tab controls.


Request schema


Response schema

Other

GET/api/v1/projectsScopes: communications

List active projects for the authenticated owner or delegate. Projects are the public name for assignment workspaces. Pass current\_project\_id for an MCP/session-bound project that must be surfaced even when generic list filters would hide it.


Request schema


Response schema

GET/api/v1/projects/:projectIdScopes: communications

Fetch one project. Set include\_targets=true to inline targets, and include\_search\_results=true to include the search-results cache.


Request schema


Response schema

GET/api/v1/projects/:projectId/targetsScopes: communications

List active included targets for a project, excluding the project owner. This is the standalone API equivalent of the product target list.


Request schema


Response schema

POST/api/v1/projects/:projectId/targetsScopes: communications

Add one or more people to a project shortlist. This is the standalone API equivalent of adding assignment targets in-product.


Request schema


Response schema

DELETE/api/v1/projects/:projectId/targetsScopes: communications

Remove one or more people from a project shortlist by soft-clearing is\_included. Pass remove\_all=true only when intentionally clearing the shortlist.


Request schema


Response schema

GET/api/v1/projects/:projectId/metricsScopes: communications

Fetch outreach metrics for a project, including response rates, schedule-link click rates, and status-count breakdowns.


Request schema


Response schema

PATCH/api/v1/projects/:projectIdScopes: communications

Rename a project or update basic project fields such as description, pitch, status, discovery, and engagement mode.


Request schema


Response schema

PUT/api/v1/projects/:projectId/templatesScopes: communications

Update saved project outreach/referral/engagement templates. Set clear\_personalization=true to clear generated target messages for regeneration.


Request schema


Response schema

POST/api/v1/projects/:projectId/templates/generateScopes: communications

Generate or regenerate a saved project template against project context. Supported template\_type values include email\_subject\_template, outreach\_message\_prompt, engagement\_meta\_prompt, engagement\_prompt, pitch, referral\_intro\_prompt, referral\_forward\_note\_prompt, and generalize\_message\_to\_template.


Request schema


Response schema

POST/api/v1/projects/:projectId/messages/generateScopes: communications

Generate personalized target messages against saved project templates. This drafts/generates messages; it does not send them.


Request schema


Response schema

PUT/api/v1/projects/:projectId/target-users/:targetUserId/messageScopes: communications

Save an exact draft message for one project target by target user id. This updates the reviewable project draft and does not send it.


Request schema


Response schema

PUT/api/v1/projects/:projectId/targets/:targetId/messageScopes: communications

Save an exact draft message for one project target by assignment target row id. This updates the reviewable project draft and does not send it.


Request schema


Response schema

GET/api/v1/projects/:projectId/send-readinessScopes: communications

Read the project send-confirm readiness summary: ready target count, previewed/not-previewed/edited/stale breakdown, stale target ids, and delivery-channel buckets.


Request schema


Response schema

POST/api/v1/projects/:projectId/activateScopes: communications

Start delivery for a reviewed project. Eligible included targets are marked for dispatch, the project becomes active, and channel-specific queues handle LinkedIn daily caps and automatic resume.


Request schema


Response schema

Other

POST/api/v1/search/posts/previewScopes: search

Direct post/activity search over the activities index. Supports hard literal mentions via filters.posts.mentioned, soft expanded topic keywords via filters.posts.additional\_context\_keywords\_core/supporting, action types, engagement counts, date windows, and target company/person/url constraints. Returns matching post rows plus a people\_search\_binding for pivoting into profile search.


Request schema


Response schema

POST/api/v1/search/posts/with-peopleScopes: search

Post/activity search plus a deduped people set derived from matching post actors/authors. Use for post-first "who" questions, then execute people\_search\_binding when full profile search, relationship detail, or additional structured constraints are needed.


Request schema


Response schema

ExamplesCopy-paste samples for common workflows.

Credit summaryInspect the shared account credit pool, current API key usage, active search rate card, and billing semantics.

curl -X GET "https://api.supercarl.ai/api/v1/credits?range=30d" \
 -H "X-API-Key: <YOUR\_API\_KEY>"


Request body


Response body

Communication capabilitiesInspect which outbound channels are currently available for the acting user and target.

curl -X POST https://api.supercarl.ai/api/v1/communications/capabilities \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"x\_profile\_url": "https://x.com/benkeighran"
}'


Request body


Response body

LinkedIn durable draftSave an MCP-session outreach draft without sending. Link macros are expanded before the draft is returned and stored for review.

curl -X POST https://api.supercarl.ai/api/v1/communications \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"mode": "draft",
"channel": "linkedin\_send\_message",
"agent\_session\_id": "agent\_session\_uuid",
"linkedin\_profile\_url": "https://www.linkedin.com/in/target-person/",
"message": "Worth connecting on this? \[JoinLink\]"
}'


Request body


Response body

X dry-run sendCreate a dry-run X communication record and inspect it later through the status endpoint or SSE stream.

curl -X POST https://api.supercarl.ai/api/v1/communications \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"channel": "x\_send\_message",
"x\_profile\_url": "https://x.com/benkeighran",
"message": "Quick note from Super Carl.",
"dry\_run": true
}'


Request body


Response body

LinkedIn lookupLookup a profile by LinkedIn username or full LinkedIn profile URL.

curl -X POST https://api.supercarl.ai/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"linkedin\_profile\_url": "https://www.linkedin.com/in/reidhoffman/"
}'


Request body


Response body

Profile chunks (cached)Fetch cached profile chunks without refreshing.

curl -X GET https://api.supercarl.ai/api/v1/profiles/user\_123/chunks?posts\_limit=10 \
 -H "X-API-Key: <YOUR\_API\_KEY>"


Response body

Profile textFetch profile text ready for LLM embeddings.

curl -X GET https://api.supercarl.ai/api/v1/profiles/user\_123/text?mode=full&posts\_limit=5 \
 -H "X-API-Key: <YOUR\_API\_KEY>"


Response body

Description search (auto-translated)Run a natural language description that is auto-translated into AdvancedFilters.

curl -X POST https://api.supercarl.ai/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"description": "VP of Sales at mid-size companies in San Francisco",
"limit": 10,
"offset": 0
}'


Request body


Response body

Full people searchRun a full search with explicit AdvancedFilters and inline evidence\_text for evaluator-friendly matching context.

curl -X POST https://api.supercarl.ai/api/v1/search/people \
 -H "X-API-Key: <YOUR\_API\_KEY>" \
 -H "Content-Type: application/json" \
 -d '{
"description": "Head of Growth in New York",
"limit": 10,
"offset": 0,
"include\_evidence\_text": true,
"evidence\_text\_mode": "full",
"evidence\_posts\_limit": 5,
"filters": {
"job\_titles": {
"include": \["Head of Growth"\],
"exclude": \[\],
"mode": "must",
"exact": false,
"current\_only": true
},
"locations": {
"include": \["New York, NY"\],
"exclude": \[\],
"radius\_miles": 25,
"strict": false,
"scope": "current"
}
}
}'


Request body


Response body

Social proximity detailInspect authenticated score breakdown, evidence, connector paths, and LinkedIn mutual research status for one target.

curl -X GET https://api.supercarl.ai/users/<TARGET\_USER\_ID>/social-proximity \
 -H "Authorization: Bearer <JWT\_TOKEN>"


Response body

Preview searchRun a lightweight preview search (auto-translated description, not enrichable).


Request body


Response body

Enrich search resultsRe-run a previous search\_id and enrich the current page of results. Add target\_user\_id if you only want one user.


Request body


Response body

Company search previewSearch companies in detailed mode with inline evidence\_text for downstream ranking or eval workflows.


Request body


Response body

People search joined to company searchUse a company search\_id as a people-search filter (include or exclude).


Request body


Response body

Profile snapshotFetch a profile snapshot by user id.


Response body

Social proximityHow requester-relative warmth, evidence, and intro-path scoring are exposed across search and authenticated user endpoints.

Social proximity is a requester-relative relationship score. Public people-search responses can expose summary relationship fields and opt-in structured relationship detail; social-proximity detail surfaces expose score breakdowns, evidence, connector paths, and LinkedIn mutual-research status.

API surface

People search summary fields

API key

Person

These values are relative to the searching account owner or delegate\_user\_id. Existing scalar fields remain available when hydrated. Request relationship\_detail for the structured relationship object used by MCP/API agents.Auth header: X-API-Key

POST /api/v1/search/peoplePOST /api/v1/search/people/previewPOST /api/v1/search/people/enrich


Fields

API-key social-proximity research

API key

SocialProximityResearchResponse

Explicitly starts LinkedIn mutual research for one target when recent cached research is unavailable. The status endpoint is read-only and never starts or refreshes research. Search/read endpoints never auto-start research.Auth header: X-API-Key

POST /api/v1/relationships/social-proximity/researchGET /api/v1/relationships/social-proximity/research/status


Fields

Authenticated summaries endpoint

JWT

SocialProximitySummaryResponse

Returns baseline/search scores, evidence, component metadata, and direct-relationship timestamps for each requested target.Auth header: Authorization: Bearer <token>

POST /users/social-proximity/summaries


Fields

Authenticated detail and research endpoints

JWT

SocialProximityDetail

Returns connector path scoring, researched score variants, evidence highlights, and the current LinkedIn mutual-research workflow state.Auth header: Authorization: Bearer <token>

GET /users/:targetUserId/social-proximityPOST /users/:targetUserId/social-proximity/research


Fields

Score resolutionSearch responses expose search\_score only. The authenticated detail surface exposes baseline and researched score cards separately.All totals are clamped to the inclusive range 0-100.

baseline\_score: baseline\_score = direct\_relationship + profile\_overlap + reciprocal\_communication + public\_activity + mutual\_connections\_baseline + cross\_network
researched\_score: researched\_score = direct\_relationship + profile\_overlap + reciprocal\_communication + public\_activity + mutual\_connections\_researched + cross\_network
search\_score: search\_score = researched\_score ?? baseline\_score

Score tiers

Very warm

>= 75very\_warm

Warm

>= 50warm

Some signal

>= 25some\_signal

Weak

>= 0weak

Component scoring

Direct relationship

max 35

direct\_relationship

Scores the strongest direct connection source only, then adds a recency bonus when that connection or verification is recent.Surfaced on: metadata.components.direct\_relationship, metadata.direct\_relationship, evidence\[\]


Score mapping


Evidence mapping

Profile overlap

max 30

profile\_overlap

Scores shared professional context such as current company, prior company history, timeline overlap, school background, and geography.Surfaced on: metadata.components.profile\_overlap, evidence\[\]


Score mapping


Evidence mapping

Reciprocal communication

max 15

reciprocal\_communication

Scores direct message exchange on SuperCarl. Reciprocal conversations score materially higher than one-way outreach.Surfaced on: metadata.components.reciprocal\_communication, evidence\[\]


Score mapping


Evidence mapping

Public activity

max 20

public\_activity

Scores post-level interactions such as likes, comments, reposts, and mentions, with decay for older activity and a multiplier for mutual activity.Surfaced on: metadata.components.public\_activity, evidence\[\]


Score mapping


Evidence mapping

Mutual connections

max 20

mutual\_connections

Scores shared connector overlap from LinkedIn and SuperCarl. When fresh LinkedIn mutual research is missing, a baseline floor is used so known graph overlap still contributes to search ranking.Surfaced on: metadata.components.mutual\_connections\_baseline, metadata.components.mutual\_connections\_researched, metadata.components.mutual\_connections\_search, metadata.mutual\_connections, evidence\[\]


Score mapping


Evidence mapping

Cross-network corroboration

max 10

cross\_network

Adds credit when the same relationship is corroborated across more than one direct network source.Surfaced on: metadata.components.cross\_network, evidence\[\]


Score mapping


Evidence mapping

Evidence objectEvidence entries are deduped and sorted by descending score weight, then by recency.

{
"label": "string",
"category": "direct\_relationship\|profile\_overlap\|reciprocal\_communication\|public\_activity\|mutual\_connections\|cross\_network",
"source": "string\|null"
}

direct\_relationshipStrongest direct relationship source plus optional recency evidence.

profile\_overlapShared professional, educational, and geographic context.

reciprocal\_communicationMessage exchange on SuperCarl.

public\_activityLikes, comments, reposts, mentions, and mutual post activity.

mutual\_connectionsLocal and researched mutual connector overlap across LinkedIn and SuperCarl.

cross\_networkExtra corroboration when multiple direct networks confirm the relationship.

Connector path scoringConnector path scoring ranks confirmed mutual introduction candidates for the authenticated detail endpoints. It blends viewer->connector and connector->target social proximity, then adds an actionability bonus for SuperCarl connectors. Ranking runs asynchronously and is cached; read responses may include provisional/unranked paths until intro\_paths\_status.ranking\_pending is false. Returned path limits do not cap the candidate pool scored for ranking; caps/timeouts and ranking\_queue\_\* stale-queue fields are surfaced in intro\_paths\_status. API/MCP clients should prefer relationship.social\_map.entries\[\] as the unified list: confirmed mutual connectors use path\_type="confirmed\_mutual", while possible "may know" paths sourced from first-degree viewer connections that pass the worked\_with target profile-intersection filter use path\_type="experience\_intersection" and are not confirmed mutuals.

path\_score = viewer\_connector.search\_score \* viewerConnectorWeight + connector\_target.search\_score \* connectorTargetWeight + optional supercarlActionabilityBonus
weights: {
"viewer\_connector": 0.6,
"connector\_target": 0.4
}
supercarl\_actionability\_bonus: 4
max\_points: 100

GET /users/:targetUserId/social-proximity -> connectors\_supercarl\[\]GET /users/:targetUserId/social-proximity -> connectors\_linkedin\_manual\[\]POST /api/v1/search/people relationship\_detail=intro\_paths -> users\[\].relationship.social\_map.entries\[\]POST /api/v1/search/people relationship\_detail=intro\_paths -> users\[\].relationship.intro\_paths\[\]POST /api/v1/search/people relationship\_detail=intro\_paths -> users\[\].relationship.possible\_intro\_paths\[\]POST /api/v1/relationships/social-proximity/research -> relationship.social\_map.entries\[\]POST /api/v1/relationships/social-proximity/research -> relationship.intro\_paths\[\]POST /api/v1/relationships/social-proximity/research -> relationship.possible\_intro\_paths\[\]

Data dictionaryField definitions for request/response objects.

\- Fields marked optional may be omitted. Unknown fields can appear as the schema evolves.\- Search responses include the internal person object plus normalized top-level fields when available.\- Use description for natural-language searches; query is a legacy alias. The text is auto-translated into AdvancedFilters by default. Use filters/search\_metadata to supply explicit structured constraints.\- Direct LinkedIn lookup accepts linkedin\_username (vanity), linkedin\_profile\_url, or linkedin\_url. Use the profile URL path when your upstream workflow already has full LinkedIn URLs.\- Search rows with evidence\_format=json already include declarative evidence for alignment to requested filters. Direct LinkedIn lookup and batch direct lookup are for loading the latest available Super Carl profile data for known LinkedIn identities, not for independent certification of identity or employment; do not describe lookup as verifying or confirming employment.\- If a row lacks a LinkedIn identity or lookup cannot resolve, do not recover with broad keyword-only people search. Re-resolve the employer with company search, then run people search with company\_search\_id binding plus companies.include\_current\_only=true and job\_titles.current\_only=true; ask for disambiguation when the company cannot be resolved confidently.\- If you send keywords, they are merged into filters.additional\_context. Prefer filters.additional\_context (or additional\_context\_keywords) instead.\- Resolved filters (including description translation) are echoed back in search\_metadata.filters.advanced.\- Set include\_evidence\_text=true on people search/preview/enrich to inline aggregated profile evidence text, or include\_evidence\_json=true for structured evidence. evidence\_format=text\|json\|both is shorthand; evidence\_format=reasons opts into LLM-built match\_reasons on full people searches. For large preview-row paging, use preview + skip\_match\_reasons=true / evidence\_format=none. evidence\_text\_mode=base returns compact embedding-ready text; evidence\_text\_mode=full adds company and recent-post context.\- People-search responses can include requester-relative social proximity summary fields on each Person row. Detailed evidence and connector-path payloads are documented in the Social proximity section and authenticated user models below.\- When a search returns zero results due to insufficient persona profile context, search\_metadata.no\_results\_reason and no\_results\_reason\_code can explain why.\- Company search previews return search\_id values that can be used in filters.companies.include\_company\_search\_id/exclude\_company\_search\_id for people searches. If a company search resolves to more than 10k companies, the top-ranked 10k companies are applied and surfaced as capped in search\_metadata.company\_search\_filters.\- Company search responses include company\_resolution with status=resolved\|ambiguous\|unresolved\|set, a deduplicated candidates\[\] (collapsed by linkedin\_slug → domain → normalized name), candidate\_count (deduped), raw\_candidate\_count (pre-dedupe), and a brand\_name\_match boolean. Proceed to people\_search when status=resolved. Treat status=ambiguous or unresolved as needing a domain/LinkedIn URL or user selection before binding a people search; status=unresolved with reason=no\_brand\_name\_match means the resolver returned hits but none overlapped the queried brand, which is the right time to ask for the canonical URL. For descriptor/set searches, status=set means the search\_id is intentionally a company set.\- Company search preview supports result\_mode=preview\|detailed and a resolve\_only=true flag. resolve\_only drops the companies\[\] array entirely and returns just company\_resolution + search\_id — use it for cheap named-company disambiguation passes when iterating over a brand list. Detailed mode expands each company row with canonical URLs, funding/stage metadata, and optional evidence\_text built from stored company records and recent posts.\- Public docs also publish static corpus and refresh-cadence metadata in data\_scale so agent integrations can plan around dataset shape without hitting expensive live stats.\- Use GET /api/v1/credits to inspect the shared account credit pool, current-key usage counters, live search rate card, and operation-level billing semantics.\- Use GET /api/v1/credits/status for a lightweight rolling-window status (tier, limit, used, remaining, reset\_at). Every authenticated response also carries X-Carl-Credits-\* headers with the same values. See credit\_enforcement in this schema for the full policy, the 402 credits\_exhausted body, and the MCP over-limit tool error.\- Communications are exposed as non-assignment communication records with normalized status, events, webhook delivery metadata, and artifact links.\- Projects are the public API name for assignment workspaces. Project endpoints expose the same target list, response metrics, template update, template generation, and personalized-message generation operations used by product flows.\- Company search numeric ranges accept either numbers or shorthand strings (examples: 500K, 25M, 1.2B).\- AdvancedFilters fields below are generated from the backend canonical schema used by preview/search tools to avoid drift.

CreditsResponseResponse payload from GET /api/v1/credits.

success

boolean

required

Whether the request succeeded.

owner\_user\_id

uuid

required

Billing account owner id for the shared credit pool.

credit\_pool\_scope

string

required

Scope of the shared credit pool. Current value: account\_owner.

range

object

required

Resolved reporting window.{
"key": "string",
"start": "string\|null",
"end": "string\|null"
}

current\_api\_key

CurrentApiKey

required

Metadata for the authenticated API key.

current\_key\_usage

CurrentApiKeyUsage

required

Recorded credit-event counters for the authenticated API key within the selected range.

account\_credit\_pool.totals

CreditPoolTotals

required

Shared account-level usage totals across app and API activity.

account\_credit\_pool.breakdown

CreditUsageBreakdownEntry\[\]

required

Account-level usage grouped by action\_type + action\_subtype.

rate\_card.conversion\_rules

CreditConversionRule\[\]

required

Active conversion rules relevant to the public search API.

rate\_card.cost\_rates

CreditCostRate\[\]

required

Active cost rates relevant to the public search API.

billing\_semantics

CreditBillingSemanticsEntry\[\]

required

Operation-level billing behavior for the public API surface.

notes

string\[\]

optional

Additional billing notes for integrators.

CreditStatusResponseResponse from GET /api/v1/credits/status and GET /users/me/credits/status. Mirrors the X-Carl-Credits-\* response headers.

tier

string

required

Account-owner tier slug. One of free, starter, starter\_annual, pro, annual, team.

limit

number\|null

required

Credit cap for the current window. null when the tier is unlimited.

used

number

required

Credits consumed in the current window. 0 when the window is empty.

remaining

number\|null

required

limit - used, clamped at 0. null when the tier is unlimited.

window\_start

string\|null

required

RFC 3339 timestamp of the first billable action in the current window. null when the window is empty.

window\_days

number

required

Window length in days. Currently 30 for every tier.

reset\_at

string\|null

required

RFC 3339 timestamp when the current window closes. null when the window is empty.

as\_of

string

required

RFC 3339 timestamp the status was computed at.

CreditsExhaustedErrorHTTP 402 response body returned when the account owner is at or over the credit ceiling and CREDIT\_ENFORCEMENT\_ENABLED is on.

error

string

required

Stable machine-readable code. Always "credits\_exhausted" for this response. Key off this for client branching.

message

string

required

Human-readable summary including the cap and window length.

tier

string

required

Account-owner tier slug at the time of the block.

limit

number

required

Credit cap for the current window.

used

number

required

Credits consumed in the current window.

remaining

number

required

Always 0 on this response.

reset\_at

string\|null

optional

RFC 3339 window-close timestamp. May be null in edge cases where usage has been cleared.

upgrade\_url

string

required

Open this to let the user upgrade. Currently https://supercarl.ai/upgrade.

docs\_url

string

required

Deep-link back to the credits docs section.

CreditsAnnotationBlock appended to structuredContent on every successful MCP tool response so clients can render balance hints.

tier

string

required

Account-owner tier slug.

limit

number\|null

required

Credit cap for the current window. null when unlimited.

used

number

required

Credits consumed in the current window.

remaining

number\|null

required

limit - used, clamped at 0. null when unlimited.

reset\_at

string\|null

required

RFC 3339 window-close timestamp. null when the window is empty.

McpCreditsExhaustedErrorMCP tool error returned when the account owner is at or over the credit ceiling. MCP has no HTTP-header surface at the tool layer, so credit metadata travels inside the tool response.

isError

boolean

required

Always true.

content

object\[\]

required

Single-element array with a text block. content\[0\].text includes used/limit, window length, upgrade URL, and a refresh-date phrase.

structuredContent.error\_code

string

required

"credits\_exhausted". Key off this for client branching (note: the HTTP 402 body uses \`error\` instead).

structuredContent.tier

string

required

Account-owner tier slug.

structuredContent.limit

number

required

Credit cap for the current window.

structuredContent.used

number

required

Credits consumed in the current window.

structuredContent.remaining

number

required

Always 0.

structuredContent.reset\_at

string\|null

optional

RFC 3339 window-close timestamp.

structuredContent.upgrade\_url

string

required

Open in a browser to upgrade.

CurrentApiKeyAuthenticated API key metadata returned by GET /api/v1/credits.

id

uuid

required

API key id.

name

string\|null

optional

Display name for the API key.

key\_prefix

string\|null

optional

Non-secret API key prefix.

scopes

string\[\]

required

Granted scopes on the key.

status

string\|null

optional

Current API key status.

last\_used\_at

string\|null

optional

Last-used timestamp after the current request is recorded.

created\_at

string\|null

optional

Creation timestamp.

CurrentApiKeyUsageRecorded search credit-event counters for one API key.

credits\_used

number

required

Snapshot credits consumed by recorded credit events for this key.

units

number

required

Recorded units consumed by this key.

preview\_searches

number

required

Count of preview search credit events.

full\_searches

number

required

Count of full-search credit events.

linkedin\_lookups

number

required

Count of LinkedIn lookup credit events.

CreditPoolTotalsAccount-level totals for the shared credit pool.

units

number

required

Total recorded units in the selected range.

snapshot\_credits

number

required

Credits charged at the time each event was recorded.

current\_credits

number

required

Credits recomputed against the currently active conversion rules.

snapshot\_cost

number

required

Underlying cost snapshot in billing currency units.

CreditUsageBreakdownEntryBreakdown row for account\_credit\_pool.breakdown.

action\_type

string\|null

optional

Primary credit action type.

action\_subtype

string\|null

optional

Credit action subtype.

units

number

required

Recorded units for this action bucket.

snapshot\_credits

number

required

Credits recorded at event time.

current\_credits

number

required

Credits recomputed against the active rule set.

snapshot\_cost

number

required

Underlying cost snapshot in billing currency units.

applied\_rule

CreditConversionRule\|null

optional

Active conversion rule currently applied to this action bucket.

CreditConversionRuleActive conversion rule relevant to the public API.

action\_type

string\|null

optional

Credit action type.

action\_subtype

string\|null

optional

Credit action subtype.

units\_per\_credit

number\|null

optional

How many units correspond to one credit.

credits\_per\_unit

number\|null

optional

How many credits are charged per unit.

effective\_at

string\|null

optional

Rule effective timestamp.

expires\_at

string\|null

optional

Rule expiration timestamp when set.

description

string\|null

optional

Human-readable rule description.

CreditCostRateActive internal cost rate relevant to the public API.

action\_type

string\|null

optional

Credit action type.

action\_subtype

string\|null

optional

Credit action subtype.

model

string\|null

optional

Associated model or null for generic search operations.

cost\_per\_unit

number\|null

optional

Underlying cost per unit in the given currency.

currency

string\|null

optional

Billing currency code.

effective\_at

string\|null

optional

Rate effective timestamp.

expires\_at

string\|null

optional

Rate expiration timestamp when set.

description

string\|null

optional

Human-readable rate description.

CreditBillingSemanticsEntryBilling behavior for one public API operation.

operation

string

required

Stable operation identifier.

endpoint

string

required

HTTP method + path for the operation.

scopes

string\[\]

required

Required API key scopes for the operation.

billing\_mode

credit\_event\|updates\_existing\_search\_event\|not\_recorded\_separately

required

How the operation interacts with credit accounting.

action\_type

string\|null

optional

Credit action type when a credit event is recorded.

action\_subtype

string\|null

optional

Credit action subtype when a credit event is recorded.

note

string

required

Practical explanation of the billing behavior.

CommunicationChannelCapabilityPer-channel sendability record returned by POST /api/v1/communications/capabilities.

channel

string

required

Channel identifier.

can\_send

boolean

required

Whether the channel is currently sendable.

reason\_code

string\|null

optional

Machine-readable readiness reason.

reason

string\|null

optional

Human-readable readiness explanation.

action\_required

string\|null

optional

Follow-up action needed before sending, when any.

fallback\_channels

string\[\]

optional

Other channels that are currently sendable.

CommunicationEventAppend-only event emitted for a communication lifecycle.

id

uuid

required

Event id.

communication\_id

uuid

required

Communication id.

sequence

number

required

Per-communication sequence number.

event\_type

string

required

Event type such as validated, queued, task\_progress, requires\_action, task\_stage\_changed, artifact\_added, completed, or failed.

status

string\|null

optional

Communication status at the time of the event.

message

string\|null

optional

Human-readable event message.

payload

object

optional

Event payload.

artifact\_filename

string\|null

optional

Artifact filename when the event attached an artifact.

artifact\_source

string\|null

optional

Artifact source label.

created\_at

string

required

Event timestamp.

CommunicationTaskLinked task summary when the communication is backed by async work.

id

uuid

required

Task id.

type

string\|null

optional

Task type.

stage

string\|null

optional

Current task stage.

job\_id

string\|null

optional

Browser orchestrator job id when available.

CommunicationReasoningLookupLookup payload for related reasoning context.

context\_type

string\|null

optional

Reasoning context type.

context\_id

string\|null

optional

Reasoning context id.

task\_id

uuid\|null

optional

Associated task id.

entry\_id

uuid\|null

optional

Primary reasoning entry id when available.

CommunicationArtifactCommunication artifact metadata, usually backed by a browser screenshot.

filename

string

required

Artifact filename.

source

string\|null

optional

Artifact source label.

url

string

required

API-relative artifact URL.

CommunicationWebhookRequest-scoped webhook delivery summary stored on a communication.

url

string\|null

optional

Webhook URL for this communication, when configured.

delivery\_attempts

number

required

Number of webhook delivery attempts.

last\_attempt\_at

string\|null

optional

Timestamp of the last delivery attempt.

last\_status

string\|null

optional

Latest webhook delivery status.

last\_error

string\|null

optional

Latest webhook error summary.

CommunicationGeneric non-assignment communication record returned by the communications API.

id

uuid

required

Communication id.

owner\_user\_id

uuid

required

Billing account owner id.

acting\_user\_id

uuid

required

Actual acting user id after delegate resolution.

api\_key\_id

uuid\|null

optional

API key id that created the communication.

channel

string

required

Channel identifier.

target\_user\_id

uuid\|null

optional

Resolved target user id when available.

target\_summary

object

optional

Resolved target identity snapshot.

request\_payload

object

optional

Sanitized request snapshot.

dry\_run

boolean

required

Whether the communication was a dry run.

status

queued\|running\|requires\_action\|completed\|failed\|canceled

required

Normalized communication status.

result

object

optional

Channel-specific result payload with normalized outcome values like sent, invited, referral\_requested, duplicate\_prevented, or dry\_run.

task

CommunicationTask\|null

optional

Linked task summary when the send is async.

reasoning\_lookup

CommunicationReasoningLookup

optional

Reasoning lookup payload.

events

CommunicationEvent\[\]

optional

Recent event log entries.

artifacts

CommunicationArtifact\[\]

optional

Artifact list for the communication.

webhook

CommunicationWebhook

optional

Webhook delivery summary.

completed\_at

string\|null

optional

Terminal timestamp when applicable.

created\_at

string

required

Creation timestamp.

updated\_at

string

required

Last update timestamp.

ProjectPublic API name for a Super Carl assignment workspace. Older internal fields may still use assignment/campaign names.

id

uuid

required

Project id. This is the assignment id used by legacy product routes.

creator\_user\_id

uuid

required

Project owner user id.

title

string\|null

optional

User-facing project name.

description

string\|null

optional

Project goal or search description.

status

string\|null

optional

Project state such as draft, active, paused, completed, or archived.

total\_targets

number

optional

Count of included non-owner targets.

messages\_sent

number

optional

Targets with sent outreach statuses.

responses

number

optional

Targets with responded/engaged states.

email\_subject\_template

string\|null

optional

Saved Gmail/email subject template.

outreach\_message\_prompt

string\|null

optional

Saved outreach-message template.

engagement\_meta\_prompt

string\|null

optional

Saved engagement/meta prompt.

engagement\_prompt

string\|null

optional

Saved engagement prompt.

referral\_intro\_prompt

string\|null

optional

Saved connector/referral intro template.

referral\_forward\_note\_prompt

string\|null

optional

Saved referral-forward note template.

template\_fingerprint

string\|null

optional

Hash of template inputs used to detect stale generated messages.

targets

ProjectTarget\[\]

optional

Inline targets when include\_targets=true.

created\_at

string

optional

Creation timestamp.

updated\_at

string

optional

Last update timestamp.

ProjectTargetIncluded target row in a Super Carl project.

id

uuid

required

Assignment target row id. Use this in target\_ids for /messages/generate.

campaign\_id

uuid

required

Project/assignment id.

target\_user\_id

uuid

required

Target user id.

user\_name

string\|null

optional

Resolved target display name.

user\_headline

string\|null

optional

Resolved target headline/bio.

linkedin\_profile\_url

string\|null

optional

LinkedIn profile URL when known.

outreach\_status

string\|null

optional

Project outreach status for this target.

recipient\_status

string\|null

optional

Recipient engagement/reply status for this target.

generated\_message

string\|null

optional

Generated personalized outreach body when present.

approval\_status

string\|null

optional

Draft approval state.

has\_previous\_correspondence

boolean

optional

Whether Carl can see previous correspondence with this target.

previous\_correspondence\_count

number

optional

Visible previous correspondence count.

ProjectMetricsResponse metrics returned by GET /api/v1/projects/:projectId/metrics.

project\_id

uuid

required

Project id.

total\_targets

number

required

Included non-owner targets.

messages\_sent

number

required

Targets counted as sent/contacted.

responses

number

required

Targets counted as responded/engaged.

response\_rate

number\|null

required

responses / messages\_sent, null when messages\_sent is zero.

target\_response\_rate

number\|null

required

responses / total\_targets, null when total\_targets is zero.

views\_count

number

required

Targets with recipient\_viewed\_at.

schedule\_link\_clicks

number

required

Targets with schedule funnel/click/open signals.

schedule\_link\_click\_rate

number\|null

required

schedule\_link\_clicks / messages\_sent, null when messages\_sent is zero.

outreach\_status\_counts

object

required

Counts by outreach\_status.

recipient\_status\_counts

object

required

Counts by recipient\_status.

SearchRequestPayload for /api/v1/search/people and /api/v1/search/people/preview.

description

string

optional

Preferred natural language search description (auto-translated into AdvancedFilters unless filters/search\_metadata are provided). Echoed back in search\_metadata.description\_snapshot.

query

string

optional

Legacy alias for description. Use description instead.

keywords

string\|string\[\]

optional

Deprecated. When provided, merged into filters.additional\_context; prefer filters.additional\_context (or additional\_context\_keywords).

linkedin\_username

string

optional

Optional LinkedIn username (vanity handle) to run a direct lookup. If provided, it ignores description/query/filters.

linkedin\_profile\_url

string

optional

Optional full LinkedIn profile URL for direct lookup. Use this when your upstream workflow already has profile URLs instead of vanity handles.

linkedin\_url

string

optional

Alias for linkedin\_profile\_url, accepted for direct lookup.

limit

number

optional

Number of results to return (default 20).

offset

number

optional

Results offset (default 0).

filters

object

optional

Advanced filters (see AdvancedFilters). Supplying this skips auto-translation of description.

search\_metadata

object

optional

Optional metadata payload including filters and search context.

include\_evidence\_text

boolean

optional

Inline aggregated profile evidence text on each returned Person row.

include\_evidence\_json

boolean

optional

Inline structured profile evidence JSON on each returned Person row. More verbose than evidence\_text.

evidence\_format

string

optional

Evidence shorthand: none\|text\|json\|both. text maps to include\_evidence\_text, json maps to include\_evidence\_json.

evidence\_text\_mode

string

optional

Evidence text density (base\|full). base is compact embedding text; full adds company blocks and recent posts.

evidence\_posts\_limit

number

optional

Maximum recent posts included when evidence\_text\_mode=full (default 20, max 50).

delegate\_user\_id

uuid

optional

Run the search as an allocated team member (billing stays with owner).

exclude\_user\_ids

string\[\]

optional

Exclude specific user ids.

connections\_only

boolean

optional

Limit to first-degree network.

scope

string

optional

Optional network scope override.

target\_name

string

optional

Optional name lookup/autocomplete hint. When provided, description/query translation is skipped.

include\_filter\_stats

boolean

optional

Include filter statistics in the response.

suggestion\_probes

object

optional

Optional probes for suggestion generation.

sort\_by

string

optional

Sort key (e.g. relevance).

sort\_order

string

optional

Sort order (asc\|desc).

defer\_enrichment

boolean

optional

Skip enrichment for faster responses. Full searches with evidence\_format=reasons override this because that mode intentionally builds review-tier match reasons.

skip\_match\_reasons

boolean

optional

Skip LLM match reasons to reduce backend work and payload size. Preview searches force this behavior; full searches with evidence\_format=reasons override it.

SearchResponseResponse from full or preview search requests.

success

boolean

required

Whether the search succeeded.

search\_id

string\|null

optional

Search identifier for enrichment.

enrichable

boolean

optional

True when enrichment is available.

users

Person\[\]

required

Search results.

pagination

Pagination

required

Pagination data.

search\_metadata

SearchMetadata

optional

Search context and filters.

no\_results\_reason

string\|null

optional

Optional deterministic explanation for zero-result responses.

linkedin\_unavailable

boolean

optional

LinkedIn data unavailable.

linkedin\_error

string\|null

optional

LinkedIn error message.

viewer\_network

ViewerNetworkState

optional

Caller-scoped network state attached on the MCP layer so agents can answer sync/session questions in-band rather than hedging or making a separate get\_product\_help call. Includes synced LinkedIn snapshot stats (used by network/reachability filters) and live LinkedIn session state (gates live actions only).

ViewerNetworkStateCompact snapshot of the calling user's integration state. The "synced data" facet (linkedin\_sync\_data) governs what network/worked-with/shared-school/reachability filters can be applied; the "session" facet (linkedin\_session) governs live LinkedIn actions like send-message and accept-invite. The two are independent: a user can search their synced 1st-degree network even with an expired session.

linkedin\_sync\_data

LinkedinSyncData

optional

Synced LinkedIn snapshot in our DB.

linkedin\_session

LinkedinSession

optional

Live LinkedIn browser session held by the extension.

super\_carl\_network

SuperCarlNetworkSummary

optional

Super Carl claimed-invite graph counts.

gmail

GmailIntegrationSummary

optional

Gmail integration state.

network\_filters\_available

string\[\]

optional

Explicit list of network/relationship filters the caller can apply right now (e.g. \["1st","2nd","worked\_with","shared\_school"\]).

notes

string\[\]

optional

Plain-English nudges the agent should treat as canonical (sync-vs-session distinction).

LinkedinSyncDataSynced LinkedIn snapshot stats. Network-degree, worked-with, shared-school, and reachability filters read this — search works whenever available is true, even if the live session has expired.

available

boolean

required

True if a completed sync exists or first\_degree\_count > 0.

first\_degree\_count

number

required

Synced 1st-degree LinkedIn connections.

second\_degree\_count

number

required

Synced 2nd-degree LinkedIn reach.

sync\_run\_status

string\|null

optional

Most recent linkedin\_connections\_runs row status (completed, running, failed, etc.).

last\_sync\_completed\_at

string\|null

optional

ISO timestamp of the most recent successful sync.

failure\_reason

string\|null

optional

Reason from the most recent sync run if it failed.

LinkedinSessionLive LinkedIn browser session held by the extension. Required only for live actions (send message, accept invite, fresh scrape, continue sync). Does NOT gate search.

active

boolean

required

True iff connection\_state is "connected".

connection\_state

string\|null

optional

Raw connection state from browser\_sessions.

expires\_at

string\|null

optional

ISO timestamp when the session expires.

note

string

optional

Human-readable summary of what the session does/does not unlock.

SuperCarlNetworkSummarySuper Carl claimed-invite graph counts.

first\_degree\_count

number

required

Number of claimed Super Carl invites for the caller.

GmailIntegrationSummaryGmail integration state.

connected

boolean

required

True if a Gmail account record exists with an email.

status

string\|null

optional

Account status from user\_gmail\_accounts.

PaginationPagination details for result sets.

limit

number

required

Page size.

offset

number

required

Result offset.

total

number

required

Total matching results.

hasMore

boolean

optional

More results available.

PersonPrimary person record returned by searches, including requester-relative reachability and social proximity summary fields when available.

id

uuid

required

User id.

name

string

required

Full name.

username

string

optional

Handle/username.

picture

string

optional

Profile image URL.

headline

string

optional

Headline or summary.

company

string

optional

Company name.

current\_title

string

optional

Current job title.

current\_company

string

optional

Current employer.

current\_experience\_selection\_source

string

optional

How the current role was selected for display (for example, matched current role vs fallback).

matched\_current\_experience

MatchedCurrentExperience

optional

Metadata for the displayed current role (aligned with current\_title/current\_company).

matched\_role\_experience

MatchedRoleExperience

optional

Optional best role-match evidence when it differs from the displayed current role (can be historical).

location

string

optional

Location string.

bio

string

optional

User bio.

bio\_ai

string

optional

AI-generated bio.

linkedin\_url

string

optional

LinkedIn profile URL.

supercarl\_url

string

optional

Super Carl profile URL (when username is available).

years\_experience\_months

number\|null

optional

Total career experience in months when available.

current\_role\_tenure\_months

number\|null

optional

Current-role tenure in months when available.

average\_role\_tenure\_months

number\|null

optional

Average tenure per role in months when available.

connections\_count

number\|null

optional

LinkedIn/CoreSignal connection count when available.

followers\_count

number\|null

optional

LinkedIn/CoreSignal follower count when available.

education

array

optional

Indexed education entries when available.

languages

array

optional

Profile languages when available.

recommendations\_count

number\|null

optional

LinkedIn/CoreSignal recommendation count when available.

evidence\_text

string

optional

Optional aggregated evidence text when include\_evidence\_text=true on search/preview/enrich.

evidence\_text\_mode

string

optional

Evidence text density returned for evidence\_text (base\|full).

evidence\_posts\_included

number

optional

Count of recent posts included in evidence\_text when mode=full.

evidence\_companies\_included

number

optional

Count of company detail blocks included in evidence\_text when mode=full.

instagram\_url

string

optional

Instagram URL.

connection\_degree

number\|null

optional

Connection degree (1,2,3).

connection\_status

string

optional

Connection status.

has\_previous\_correspondence

boolean

optional

Whether the requester has visible prior correspondence with this resolved user across synced/API channels.

previous\_correspondence\_count

number

optional

Count of visible prior correspondence records for this requester/target pair.

previous\_correspondence\_last\_sent\_at

string\|null

optional

Most recent prior correspondence timestamp when available.

mutual\_connections\_count

number

optional

Mutual connections count surfaced on people-search responses.

mutual\_connections

PersonSummary\[\]

optional

Mutual connections.

social\_proximity\_score

number\|null

optional

Requester-relative 0-100 summary score. This mirrors search\_score from the authenticated social-proximity models.

social\_proximity\_band

very\_warm\|warm\|some\_signal\|weak\|null

optional

Machine-friendly band derived from social\_proximity\_score.

social\_proximity\_tier

string\|null

optional

Human label for social\_proximity\_band (Very warm, Warm, Some signal, Weak).

best\_intro\_path\_type

supercarl\_referral\|manual\_linkedin\_intro\|null

optional

Best available intro path inferred from mutual connector availability.

score\_version

number\|null

optional

Social proximity score config version. Current version: 7.

match\_reasons

string\[\]\|null

optional

Enrichment match reasons.

match\_reasons\_companies

array

optional

Company match reasons.

requires\_linkedin\_messaging

boolean

optional

LinkedIn messaging required.

is\_supercarl\_user

boolean

optional

Has Super Carl account.

is\_linkedin\_only

boolean

optional

LinkedIn-only profile.

profile\_loading\_status

string

optional

Profile enrichment status.

profile\_intersections

object

optional

Shared background summary.

tags

string\[\]

optional

Tags and labels.

referral\_status

string

optional

Referral workflow status.

referral\_status\_reason

string

optional

Referral status detail.

PersonSummaryCompact person summary used for mutual connections.

id

uuid

required

User id.

name

string

required

Full name.

picture

string

optional

Profile image URL.

username

string

optional

Handle/username.

MatchedCurrentExperienceDetails about the role used for current title/company display.

title

string\|null

optional

Selected title.

company

string\|null

optional

Selected company.

is\_current

boolean

optional

Whether the selected role is current.

selection\_source

string\|null

optional

Selection reason label (for example, search\_matched\_current\_role).

match\_score

number\|null

optional

Deterministic match score used for ranking.

matched\_terms

object\|null

optional

Matched term groups (preferred titles/companies, query terms, keywords).

MatchedRoleExperienceOptional matched role evidence that can represent a historical role.

title

string\|null

optional

Matched title.

company

string\|null

optional

Matched company.

is\_current

boolean

optional

Whether the matched role is current.

selection\_source

string\|null

optional

Selection reason label (for example, search\_matched\_role\_history).

match\_score

number\|null

optional

Deterministic match score used for ranking.

matched\_terms

object\|null

optional

Matched term groups (preferred titles/companies, query terms, keywords).

ProfileSnapshotResponse from /api/v1/profiles/:id.

id

uuid

required

User id.

name

string

required

Full name.

username

string

optional

Handle/username.

picture

string

optional

Profile image URL.

bio

string\|null

optional

Bio summary.

location

string\|null

optional

Location string.

linkedin\_url

string\|null

optional

LinkedIn profile URL.

supercarl\_url

string\|null

optional

Super Carl profile URL.

created\_at

string

optional

ISO timestamp for creation.

last\_active

string\|null

optional

Last active timestamp.

ProfileChunksResponseResponse from /api/v1/profiles/:id/chunks.

success

boolean

required

Whether the request succeeded.

user\_id

uuid

required

User id.

chunks

ProfileChunk\[\]

required

Cached profile chunks and posts.

ProfileChunkStructured chunk describing profile experiences, education, or posts.

id

uuid

required

Chunk id.

chunk\_type

string

required

Chunk type (headline, summary, profile\_location, experience, education, post, repost).

chunk\_text

string

required

Text for the chunk.

chunk\_metadata

ExperienceChunkMetadata\|EducationChunkMetadata\|PostChunkMetadata\|object

optional

Structured metadata for the chunk. Experience chunks include title/company/date fields and tenure\_months when available.

chunk\_order

number

optional

Order of the chunk.

created\_at

string

optional

ISO timestamp for the chunk.

company\_id

uuid\|null

optional

Company id when applicable.

ExperienceChunkMetadataStructured metadata for experience chunks returned by /api/v1/profiles/:id/chunks.

title

string\|null

optional

Role title.

company

string\|null

optional

Employer name.

location

string\|null

optional

Role location text.

starts\_at

object\|null

optional

Structured start date object when available.

ends\_at

object\|null

optional

Structured end date object when available.

start\_year

number\|null

optional

Start year.

start\_month

number\|null

optional

Start month.

end\_year

number\|null

optional

End year.

end\_month

number\|null

optional

End month.

is\_current

boolean

optional

Whether this is the current role.

date\_range

string\|null

optional

Readable date range label.

tenure\_months

number\|null

optional

Computed tenure in months for the role when dates are available.

description

string\|null

optional

Role description text.

logo\_url

string\|null

optional

Company logo URL when available.

company\_linkedin\_profile\_url

string\|null

optional

LinkedIn company URL when available.

company\_id

uuid\|null

optional

Resolved company id when available.

experience\_source\_key

string\|null

optional

Stable source key for the experience row when available.

experience\_source\_type

string\|null

optional

Experience source type (for example synced or manual).

manual\_experience\_id

string\|null

optional

Manual experience id when the role came from a manual override.

manual\_override

boolean

optional

Whether the role was manually overridden.

EducationChunkMetadataStructured metadata for education chunks.

school

string\|null

optional

School or institution name.

degree\_name

string\|null

optional

Degree name.

field\_of\_study

string\|null

optional

Field of study.

start\_year

number\|null

optional

Start year.

end\_year

number\|null

optional

End year.

starts\_at

object\|null

optional

Structured start date object when available.

ends\_at

object\|null

optional

Structured end date object when available.

date\_range

string\|null

optional

Readable date range label.

PostChunkMetadataStructured metadata for post and repost chunks.

post\_url

string\|null

optional

Canonical post URL when available.

share\_url

string\|null

optional

Share URL when available.

post\_date

string\|null

optional

Normalized post date.

post\_date\_raw

string\|null

optional

Original post date string when preserved.

post\_platform

string\|null

optional

Inferred post platform.

activity\_action\_type

string\|null

optional

Resolved activity action type when the row is an activity rather than an authored post.

activity\_target\_name

string\|null

optional

Resolved activity target name when available.

dimension\_tags

string\[\]

optional

Optional dimension tags.

topic\_tags

string\[\]

optional

Optional topic tags.

ProfileTextProfile text payload for /api/v1/profiles/:id/text.

mode

string

required

Text mode (base\|full).

text

string

required

Aggregated profile text ready for embedding.

posts\_included

number

optional

Number of posts included (full density).

companies\_included

number

optional

Number of companies with detail blocks (full density).

JobPostingJob posting row returned by /api/v1/search/jobs/preview. Each row is decorated with a network block summarizing 1st/2nd-degree connections at the posting company.

id

uuid

required

Job posting id.

company\_id

uuid

optional

Resolved company id when available.

company\_name

string

optional

Company name.

title

string

required

Job title.

description

string

optional

Job description text.

location

string

optional

Full location string.

city

string

optional

City when parsed.

state

string

optional

State/region when parsed.

country

string

optional

Country when parsed.

department

string

optional

Department when provided.

seniority

string

optional

Seniority level when classified.

management\_level

string

optional

Management level when classified.

employment\_type

string

optional

Employment type (full-time, contract, etc.).

accepts\_remote

boolean

optional

Whether the posting accepts remote work.

date\_posted

string

optional

ISO date the job was posted.

valid\_through

string

optional

ISO date the listing expires.

primary\_url

string

optional

Canonical posting URL when known.

network

object

optional

Viewer-relative network summary at the posting company (1st/2nd-degree counts).

JobsWithPeopleGroupOne company bucket returned by /api/v1/search/jobs/with-people, pairing matching jobs with the viewer's 1st/2nd-degree people at that company.

company\_id

uuid

required

Company id for the group.

company\_name

string

optional

Company name.

jobs

JobPosting\[\]

required

Matching job postings at this company.

people

Person\[\]

required

1st/2nd-degree connections the viewer has at this company (capped by people\_per\_company).

ActivityPostPost/activity row returned by /api/v1/search/posts/preview and /api/v1/search/posts/with-people.

id

string

required

Stable activity/post id.

activity\_id

string\|null

optional

Activity id in the activities index.

url

string\|null

optional

Canonical post/activity URL when known.

user\_id

uuid\|null

optional

Resolved Super Carl profile id for person actors when available.

actor\_entity\_type

string

optional

person or company.

author\_name

string\|null

optional

Post actor/author display name.

author\_profile\_url

string\|null

optional

Actor LinkedIn profile URL when person-authored.

action\_type

string\|null

optional

post, repost, comment, like, reaction, etc.

body\_text

string\|null

optional

Truncated post body.

hashtags

string\[\]

optional

Hashtags extracted from the post.

mention\_names

string\[\]

optional

Mention display names extracted from the post.

reaction\_count

number

optional

Reaction/like count.

comment\_count

number

optional

Comment count.

engagement\_count

number

optional

reaction\_count + comment\_count when available.

observed\_at

string\|null

optional

Published/observed timestamp used for recency filters.

target

object

optional

Target post/person/company fields for reposts, comments, likes, and reactions.

highlights

object\|null

optional

Search highlights when text query matched.

PostMatchedPersonDeduped person row derived from matching ActivityPost actors/authors.

user\_id

uuid\|null

optional

Resolved Super Carl profile id when available.

name

string\|null

optional

Person display name.

headline

string\|null

optional

Author headline when present in activity data.

linkedin\_url

string\|null

optional

LinkedIn profile URL.

matched\_post\_count

number

required

Number of matching posts on the returned page for this person.

total\_reactions

number

required

Sum of reaction counts across matched posts on the returned page.

total\_comments

number

required

Sum of comment counts across matched posts on the returned page.

total\_engagement

number

required

Sum of engagement counts across matched posts on the returned page.

latest\_post\_at

string\|null

optional

Most recent matched post timestamp.

matched\_posts

ActivityPost\[\]

optional

Compact matched-post evidence snippets.

SearchMetadataSearch context and applied filters.

strategy

string

optional

Search strategy identifier.

search\_backend

string

optional

Backend that served the search.

description\_snapshot

string

optional

Original description/query text used to generate filters (echoed for transparency).

lookup

object

optional

LinkedIn lookup metadata (profile index status, optional refresh status, warnings).

filters

object

optional

Filter object and summaries.

filters.summary

string

optional

Human summary of filters.

filters.applied

string\[\]

optional

Applied filter labels.

filters.advanced

AdvancedFilters

optional

Advanced filter payload.

filters.stats

object

optional

Optional filter stats.

company\_search\_filters

object

optional

Resolution metadata for include/exclude company\_search\_id joins (applied/capped/dropped, totals, limits).

no\_results\_reason

string\|null

optional

Optional reason message for zero-result responses.

no\_results\_reason\_code

string\|null

optional

Optional machine-readable code for no\_results\_reason.

SocialProximityEvidenceDeduped evidence item returned by authenticated social-proximity endpoints.

label

string

required

Human-readable evidence label.

category

string

required

Evidence category (direct\_relationship, profile\_overlap, reciprocal\_communication, public\_activity, mutual\_connections, cross\_network).

source

string\|null

optional

Optional source network or system tag for the evidence item.

SocialProximityComponentsComponent-level score breakdown stored in summary.metadata.components.

direct\_relationship

number

required

Direct relationship component.

profile\_overlap

number

required

Profile overlap component.

reciprocal\_communication

number

required

Reciprocal communication component.

public\_activity

number

required

Public activity component.

mutual\_connections\_baseline

number

required

Mutual-connections component used for baseline\_score.

mutual\_connections\_researched

number\|null

optional

Mutual-connections component after fresh LinkedIn mutual research.

mutual\_connections\_search

number

required

Mutual-connections component actually used for search\_score.

cross\_network

number

required

Cross-network corroboration component.

SocialProximitySummaryAuthenticated requester-relative social proximity summary for one target.

score\_version

number

required

Score config version used for this summary.

baseline\_score

number

required

Baseline 0-100 score.

baseline\_tier

string

required

Machine tier key for baseline\_score.

baseline\_band

string

required

Machine band for baseline\_score.

researched\_score

number\|null

optional

Refined score once LinkedIn mutual research is available.

researched\_tier

string\|null

optional

Machine tier key for researched\_score.

researched\_band

string\|null

optional

Machine band for researched\_score.

search\_score

number

required

Score surfaced to people search and ranking.

search\_band

string

required

Machine band for search\_score.

evidence

SocialProximityEvidence\[\]

optional

Deduped evidence labels sorted by strongest contribution and recency.

metadata.components

SocialProximityComponents

optional

Component-level score breakdown.

metadata.direct\_sources

string\[\]

optional

All direct relationship sources detected for the pair.

metadata.strongest\_direct\_source

string\|null

optional

Direct source that contributed the strongest direct-relationship score.

metadata.mutual\_connections

object

optional

Mutual-connection counts, overlap ratios, and research metadata.

metadata.direct\_relationship

object

optional

Normalized direct-relationship timestamps and verification metadata.

linkedin\_connection\_date

string\|null

optional

Top-level copy of metadata.direct\_relationship.linkedin\_connection\_date.

linkedin\_connected\_at

string\|null

optional

Normalized LinkedIn direct-connection timestamp when available.

linkedin\_connection\_last\_verified

string\|null

optional

Last LinkedIn verification timestamp when available.

computed\_at

string\|null

optional

Timestamp when the summary was computed.

researched\_computed\_at

string\|null

optional

Timestamp when the researched score was last computed.

SocialProximitySummaryEntryEntry returned by POST /users/social-proximity/summaries for one target user.

subject\_user\_id

uuid

required

Requested target user id.

summary

SocialProximitySummary\|null

optional

Social proximity summary for the requested target.

SocialProximitySummaryResponseResponse payload from POST /users/social-proximity/summaries.

success

boolean

required

Whether the request succeeded.

owner\_user\_id

uuid

required

Requester user id.

summaries

SocialProximitySummaryEntry\[\]

required

Per-target summary payloads.

SocialProximityScoreCardCompact baseline or researched score card returned by the detail endpoint.

score

number

required

0-100 score for this card.

tier

string

required

Human-readable tier label.

tier\_key

string

required

Machine tier key.

band

string

required

Machine band.

evidence

SocialProximityEvidence\[\]

optional

Evidence list associated with this score card.

SocialProximityConnectorCandidate mutual connector returned by the detail endpoint.

id

uuid

required

Connector user id.

name

string

required

Connector name.

picture

string\|null

optional

Connector picture URL.

username

string\|null

optional

Connector username.

headline

string\|null

optional

Connector headline or bio.

linkedin\_url

string\|null

optional

Connector LinkedIn URL.

connector\_type

supercarl\|linkedin\_only

required

Underlying connector type used for path scoring.

action\_mode

supercarl\_referral\|manual\_linkedin\_intro

required

How the intro should be executed.

path\_score

number

required

Connector path score (0-100).

social\_proximity\_score

number

required

Viewer -> connector search\_score mirror.

social\_proximity\_band

string

required

Band for social\_proximity\_score.

social\_proximity\_tier

string

required

Human tier label for social\_proximity\_score.

viewer\_social\_proximity\_score

number

required

Viewer -> connector search\_score.

target\_social\_proximity\_score

number

required

Connector -> target search\_score.

evidence\_highlights

string\[\]

optional

Up to four deduped evidence labels for the viewer -> connector leg.

intersection\_highlights

string\[\]

optional

Up to four deduped evidence labels for the connector -> target leg.

SocialProximityResearchStatusLinkedIn mutual-research workflow status returned by the detail endpoint.

status

string

required

Research status (not\_started, running, completed, failed).

current\_start\_index

number

required

Current pagination start index.

page\_size

number

required

Research page size.

pages\_fetched

number

required

Pages fetched so far.

profiles\_discovered

number

required

Profiles discovered so far.

has\_more

boolean

required

Whether more research pages remain.

exhausted

boolean

required

Whether the current research run is fully exhausted.

next\_page\_number

number

required

Next page number to fetch.

browser\_job\_id

string\|null

optional

Linked browser orchestration job id.

reasoning\_context\_type

string

required

Reasoning context type used by the research flow.

reasoning\_context\_id

uuid

required

Reasoning context id (target user id).

updated\_at

string\|null

optional

Last status update timestamp.

last\_error

string\|null

optional

Last raw research error, if any.

failure\_reason

string\|null

optional

Normalized failure reason.

recovery\_action

string\|null

optional

Suggested recovery action.

requires\_linkedin\_session

boolean

required

Whether the current failure requires a LinkedIn browser session.

message

string\|null

optional

User-facing status message.

SocialProximityDetailResponse payload from GET /users/:targetUserId/social-proximity and POST /users/:targetUserId/social-proximity/research.

baseline

SocialProximityScoreCard

required

Baseline score card.

researched

SocialProximityScoreCard\|null

optional

Researched score card when fresh LinkedIn mutual research is available.

evidence

SocialProximityEvidence\[\]

optional

Convenience alias of the baseline evidence list.

connectors\_supercarl

SocialProximityConnector\[\]

optional

Mutual connectors that support a SuperCarl referral.

connectors\_linkedin\_manual

SocialProximityConnector\[\]

optional

Mutual connectors that support a manual LinkedIn intro.

research\_status

SocialProximityResearchStatus

required

LinkedIn mutual-research status.

score\_version

number

required

Score config version used for the payload.

AdvancedFiltersStructured filters for search.

connection\_degrees

string\[\]

optional

Network connection proximity (1st, 2nd, 3rd+).

exclude\_connection\_degrees

string\[\]

optional

Network connection proximity to exclude. Use \["1st"\] for requests like "exclude first-degree LinkedIn connections"; only 1st/2nd are backed by searchable network bitmaps.

job\_titles

object

optional

Job titles to include/exclude and matching behavior.{
"include": "string\[\]",
"exclude": "string\[\]",
"mode": "boost\|must",
"exact": "boolean",
"current\_only": "boolean",
"exclude\_current\_only": "boolean",
"match\_scope": "broad\|anchored\_prefix\|exact"
}

hiring

object

optional

Boost or filter people who work at companies hiring for specific roles (based on ingested job postings).{
"mode": "boost\|must",
"job\_titles": "string\[\]",
"locations": "string\[\]",
"accepts\_remote": "boolean\|null"
}

locations

object

optional

Location includes/excludes and radius.{
"include": "string\[\]",
"exclude": "string\[\]",
"radius\_miles": "number",
"strict": "boolean",
"scope": "current\|any\_experience"
}

timezones

object

optional

Timezone proximity filter (UTC offset-based).{
"timezone": "string\|null",
"within\_hours": "number\|null"
}

companies

object

optional

Companies to include/exclude and current-vs-history scope.{
"include": "string\[\]",
"exclude": "string\[\]",
"include\_current\_only": "boolean",
"exclude\_current\_only": "boolean",
"include\_company\_search\_id": "string\|null",
"include\_company\_search\_boost\_id": "string\|null",
"include\_clauses": "unknown",
"exclude\_company\_search\_id": "string\|null"
}

experience\_clauses

unknown

optional

Composite experience clauses that bind titles and companies to the same experience row.

industries

string\[\]

optional

Industry sectors (canonicalized using the taxonomy service).

years\_experience

object

optional

Total years of professional experience.{
"min": "number\|null",
"max": "number\|null"
}

connections\_count

object

optional

LinkedIn/CoreSignal connections count range.{
"min": "number\|null",
"max": "number\|null"
}

followers\_count

object

optional

LinkedIn/CoreSignal followers count range.{
"min": "number\|null",
"max": "number\|null"
}

education

object

optional

Education filters over schools, degrees, fields of study, and graduation year.{
"schools": "string\[\]",
"degrees": "string\[\]",
"fields\_of\_study": "string\[\]",
"graduation\_year": "object",
"mode": "must\|boost"
}

languages

object

optional

Language filters from profile language fields.{
"include": "string\[\]",
"proficiency": "string\[\]",
"mode": "must\|boost"
}

recommendations

object

optional

LinkedIn recommendation filters.{
"any": "boolean",
"mentioned": "string",
"recommenders": "string\[\]",
"mode": "must\|boost"
}

average\_role\_tenure\_months

object

optional

Average tenure per role (months). Current role is included only when it exceeds prior-role average.{
"min": "number\|null",
"max": "number\|null"
}

current\_role\_tenure\_months

object

optional

Tenure in current role (months).{
"min": "number\|null",
"max": "number\|null",
"include\_no\_current\_experience": "boolean"
}

recent\_short\_stints

object

optional

Recent short-stint pattern representation. Use for constraints such as "last 2-3 jobs have been short stints" or "avoid recent job hoppers".{
"max\_role\_tenure\_months": "number\|null",
"min\_count": "number\|null",
"within\_recent\_roles": "number\|null",
"exclude": "boolean",
"mode": "must\|boost"
}

current\_role\_started\_within\_days

number\|null

optional

Coarse recency filter — match people whose CURRENT role started within the last N days. Use for "started a new job in the last week / past 2 days / recently" queries. Coverage on the underlying experience start\_date is partial; null values do not match, so this favors precision over recall.

linkedin\_connected\_within\_days

number\|null

optional

Viewer-scoped LinkedIn first-degree connection recency — match people the viewer connected with on LinkedIn within the last N days. Use for "new LinkedIn connections", "recently added connections", or daily connection-change scans. Pair with connection\_degrees:\["1st"\] and network\_filter\_mode:"filter"; this is connection date, not job-change date.

linkedin\_connected\_after

string\|null

optional

Inclusive ISO date/datetime lower bound for the viewer->person LinkedIn connection date. Use for ranged first-degree network map requests such as connections added since 2026-05-01.

linkedin\_connected\_before

string\|null

optional

Inclusive ISO date/datetime upper bound for the viewer->person LinkedIn connection date. Use with linkedin\_connected\_after for connection-date ranges.

has\_current\_experience

boolean\|null

optional

If false, match profiles with no active/current experience row and at least one ended experience; use for "no current role", "no new role yet", "between jobs", or "most recent role has an end date" queries. If true, require at least one active/current experience. Coverage depends on profile experience freshness.

company\_size

object

optional

Person-side fast filter on current/historical employer headcount. Reads denormalized company\_employee\_counts\_{current,all} arrays indexed on every profile, so it does not require resolving a company-id set and runs as a single profile-index range clause. Use this for "people at sub-200-employee companies", "candidates at companies with 11-50 employees", and similar headcount-bounded sourcing. By default profiles whose employer headcount is UNKNOWN are still included (ranked below known-in-range matches) because small/boutique employers frequently lack published headcount; set include\_unknown:false to require a verified in-range headcount.{
"min": "number\|null",
"max": "number\|null",
"current\_only": "boolean",
"include\_unknown": "boolean"
}

company\_revenue

object

optional

Person-side fast filter on current/historical employer revenue (USD). Reads denormalized company\_revenue\_{current,all} arrays on every profile, so no company-id resolution step is needed. Use this for "people at $10M-$100M revenue companies" and similar revenue-bounded sourcing. Profiles whose employer has no revenue data are filtered out.{
"min": "number\|null",
"max": "number\|null",
"current\_only": "boolean"
}

posts

object

optional

Keyword-based filters over recent LinkedIn posts or reposts.{
"mode": "boost\|must",
"any": "boolean",
"mentioned": "string",
"keyword\_match\_mode": "soft\|hard",
"additional\_context\_keywords": "string\[\]",
"additional\_context\_keywords\_core": "string\[\]",
"additional\_context\_keywords\_supporting": "string\[\]"
}

network\_filter\_mode

boost\|filter\|ignore\|connected\_to

optional

How to weight the user’s network in search results.

connected\_to

string\[\]

optional

User IDs whose 1st-degree network should be searched when network\_filter\_mode=connected\_to.

exclude\_connected\_to

string\[\]

optional

User IDs whose 1st-degree network should be excluded. Use for third-person negative connection-owner requests like "not connected to John Doe"; this does not change network\_filter\_mode.

personas

object

optional

Persona anchors for similarity-based boosting/downranking and shared-employer filtering.{
"more\_like": "string\[\]",
"less\_like": "string\[\]",
"worked\_with": "string\[\]"
}

diversify\_by\_company

boolean

optional

If true, collapse results so each company appears at most once (where possible). Omit to use default heuristics.

additional\_context

string

optional

Free-form text describing nuance that does not map to structured filters.

keyword\_match\_mode

soft\|hard

optional

Whether top-level profile keyword fields are soft ranking/context evidence or a hard profile-text eligibility filter. Use hard only when the user explicitly requires profiles to mention at least one of the keyword terms.

additional\_context\_keywords

string\[\]

optional

Profile keyword hints used to expand or refine context matching.

additional\_context\_keywords\_core

string\[\]

optional

Core profile keyword hints that should strongly influence matching.

additional\_context\_keywords\_supporting

string\[\]

optional

Supporting keyword hints that broaden recall without being mandatory.

included\_networks

string\[\]

optional

Networks to search (e.g., super\_carl, linkedin, gmail, contacts, x, instagram).

reachable\_via

string\[\]

optional

Require that results are reachable through the selected channels.

instagram\_direction

none\|following\|followers\|mutual\|any

optional

Restrict to the viewer’s Instagram follow graph: "following" = people you follow, "followers" = people who follow you, "mutual" = both, "any" = connected either way (use when an IG connection is implied but direction is unspecified), "none" = no IG follow constraint (default). Composes with all other filters, e.g. founders you follow on IG.

x\_direction

none\|following\|followers\|mutual\|any

optional

Restrict to the viewer’s X (Twitter) follow graph: "following" = people you follow, "followers" = people who follow you, "mutual" = both, "any" = connected either way (use when an X connection is implied but direction is unspecified), "none" = no X follow constraint (default). Composes with all other filters, e.g. founders who follow you on X.

CompanySearchPreviewRequestPayload for /api/v1/companies/search/preview.

query

string

optional

Natural language company query.

filters

CompanySearchFilters

optional

Structured company filters. Numeric range fields accept number or shorthand strings (e.g., 500K, 2.5M, 1B). When provided, these override NLP extraction.

preview\_limit

number

optional

Preview size (default 10, max 25).

result\_mode

string

optional

preview returns lightweight company rows; detailed expands each row with richer company metadata.

include\_evidence\_text

boolean

optional

Inline doc-grounded evidence text for each returned company.

evidence\_post\_limit

number

optional

Maximum recent company posts included in evidence\_text (default 2, max 5).

delegate\_user\_id

uuid

optional

Run the company search as an allocated team member.

CompanySearchFiltersStructured filters for company search previews. Numeric ranges accept number or shorthand string input.

location

object

optional

HQ location filters.{
"country": "string\|null",
"state": "string\|null"
}

industries

string\[\]

optional

Industry labels.

company\_tags

string\[\]

optional

Company tags/keywords.

company\_type

string\[\]

optional

Company types (public, private, etc).

company\_stage

string\[\]

optional

Company stages (Series A, Growth stage).

company\_sub\_stage

string\[\]

optional

Company sub-stages.

company\_status

string\[\]

optional

Company statuses (active, acquired, etc).

industry\_keywords

string\[\]

optional

Industry keyword hints.

company\_headcount

object

optional

Headcount range.{
"min": "number\|string\|null",
"max": "number\|string\|null"
}

founded\_year

object

optional

Founded year range.{
"min": "number\|string\|null",
"max": "number\|string\|null"
}

funding

object

optional

Funding constraints.{
"stages": "string\[\]",
"min\_amount": "number\|string\|null",
"max\_amount": "number\|string\|null",
"date\_range": "{ start: string\|null, end: string\|null }"
}

revenue

object

optional

Annual revenue range.{
"min": "number\|string\|null",
"max": "number\|string\|null"
}

headcount\_growth

object

optional

Headcount growth percent over time.{
"period": "monthly\|quarterly\|yearly",
"min\_percent": "number\|string\|null",
"max\_percent": "number\|string\|null"
}

hiring\_growth

object

optional

Hiring growth percent over time.{
"period": "monthly\|quarterly\|yearly",
"min\_percent": "number\|string\|null",
"max\_percent": "number\|string\|null"
}

job\_postings

object

optional

Active job postings range.{
"min": "number\|string\|null",
"max": "number\|string\|null"
}

website\_traffic

object

optional

Monthly website visits range.{
"min": "number\|string\|null",
"max": "number\|string\|null"
}

technologies

string\[\]

optional

Technologies used.

job\_keyword\_hints

string\[\]

optional

Job keyword hints for evidence.

CompanySearchPreviewCompanyCompany row returned by company search. Preview mode returns the base fields; detailed mode adds the richer fields below.

id

uuid\|string

optional

Company id.

name

string

optional

Company name.

description

string

optional

Short description.

industries

string\[\]

optional

Industry labels.

company\_tags

string\[\]

optional

Company tags.

location

string

optional

HQ location.

country

string

optional

HQ country.

employee\_count

number\|null

optional

Employee count.

active\_job\_postings\_count

number\|null

optional

Active job postings.

canonical\_name

string\|null

optional

Canonical company name (detailed mode).

normalized\_name

string\|null

optional

Normalized company name key (detailed mode).

website\_url

string\|null

optional

Canonical company website (detailed mode).

linkedin\_company\_url

string\|null

optional

LinkedIn company URL (detailed mode).

size\_range

string\|null

optional

Employee size bucket (detailed mode).

revenue\_usd

number\|null

optional

Revenue estimate in USD (detailed mode).

is\_b2b

boolean\|null

optional

Whether the company is classified as B2B (detailed mode).

founded\_year

number\|string\|null

optional

Founded year when available.

company\_type

string\[\]

optional

Company type labels (detailed mode).

company\_stage

string\[\]

optional

Stage labels (detailed mode).

company\_sub\_stage

string\[\]

optional

Sub-stage labels (detailed mode).

company\_status

string\[\]

optional

Status labels (detailed mode).

technologies

string\[\]

optional

Technology keywords (detailed mode).

office\_locations

string\[\]

optional

Known office locations (detailed mode).

last\_funding\_round\_name

string\|null

optional

Most recent funding round name.

last\_funding\_round\_type

string\|null

optional

Most recent funding round type.

last\_funding\_round\_amount\_raised

number\|null

optional

Most recent funding amount raised.

last\_funding\_round\_announced\_date

string\|null

optional

Most recent funding round announcement date.

match\_evidence

object

optional

Structured market/hiring/preference evidence generated during company matching.

evidence\_text

string

optional

Optional doc-grounded evidence text when include\_evidence\_text=true.

CompanySearchPreviewResponseResponse payload for company search previews. companies\[\] rows vary by result\_mode.

success

boolean

required

Whether the preview succeeded.

companies

CompanySearchPreviewCompany\[\]

required

Company results.

pagination

Pagination

required

Pagination details.

filters

CompanySearchFilters

optional

Resolved filters.

annotationPayload

object

optional

Search id + preview metadata.

ErrorResponseStandard error payload.

error

string

required

Error message.

code

string

optional

Error code.

upgrade\_url

string

optional

Upgrade URL for paid access.

owner

object

optional

Account owner details when access is restricted.{
"id": "uuid",
"name": "string",
"email": "string"
}

Filter rulesFilter definitions used by Super Carl and MCP tooling.


intentDetection


roleReversal


companyHiringPersonScope


connectionDegrees


locations


jobTitles


keywords


companySearch


posts


industryCompany


experience


fullRules


schema\_metadata


json\_schema

MCP integrationPoint any MCP host at api.supercarl.ai/mcp — OAuth is self-service. See the Claude setup guide for a 2-minute walkthrough.

Point any MCP host at the URL below. Super Carl advertises its own OAuth discovery, supports Dynamic Client Registration (RFC 7591) and PKCE, and initiates sign-in automatically — no API key or pre-coordination needed.

https://api.supercarl.ai/mcp

Copy

Claude setup guide

API key alternativeProgrammatic / script callers can bypass OAuth and authenticate with a long-lived API key. This is useful for CLI tools, services, and other non-interactive MCP clients.Header: X-API-KeyAPI keys can be created by the account owner under Integrations > Connections on any plan. The /mcp endpoint accepts API keys via X-API-Key or Authorization: Bearer carl\_<key>.

MCP toolsTool schemas for connecting via MCP. Use these to build preview tools.

agent\_sessionCreate, bind, list, switch project, check, or close a named Super Carl MCP agent session. Call mode="start" when beginning a new external-agent conversation, then pass the returned agent\_session\_id to later people\_search, company\_search, jobs\_search, posts\_search, people\_lookup\_batch, company\_search\_batch, send\_communication, and project\_action calls. Do not use this as the task handler for ordinary user requests like search, send, precheck, shortlist changes, product help, or integration/sync/account-status questions; use the domain tool for the request and pass an existing agent\_session\_id when available. Tool-result boundary: do not claim a session was found, rebound, closed, or inspected until agent\_session returns that result; before the call, say what you are checking or changing, and after the call report only confirmed ids, bindings, and status fields. ID carry-forward: every multi-step session/project workflow must copy the returned \`agent\_session\_id\` and, when present, \`project\_id\` / \`session\_binding.project\_id\` into later calls. Do not rely on the natural-language project title after a list/status/switch result gives you a stable id. If agent\_session exposes API friction, unexpected response shapes, unclear session/project binding, a bug, or user frustration, call super\_carl\_action with action\_id="report\_feedback" at most once for that distinct issue, then continue the user task or report the blocker; report\_feedback is non-mutating and does not require user confirmation. mode="start" also returns an \`orientation\` block — when \`orientation.is\_first\_time\` is true (or \`active\_project\_count\` is 0), follow the \`orientation.suggested\_topics\` list and call get\_product\_help for each before describing Super Carl or running broad searches, so you orient the user in current product vocabulary (the unit of work is a "project") instead of improvising. Use mode="list" when the user wants to resume or check in on an older session. Pass \`search\` for natural references such as "Claude", "AI founders", or "recruiter outreach"; results are ordered by most recent activity, so "my Claude session" normally means list with search="Claude" and use the latest clear match. If multiple plausible sessions/projects remain, ask the user to choose before mutating state. Use mode="status" to inspect the active project; its \`delivery\_stall\` / \`linkedin\_delivery\` fields distinguish LinkedIn daily-50 cap waits (\`linkedin\_daily\_dm\_limit\_reached\`, auto-resume/scheduled) from non-limit LinkedIn failures that may need user-confirmed retry. Use mode="switch\_project" to point an existing session at a specific project so later session-aware calls can omit project\_id. Use the returned agent\_session\_id as the canonical session id.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"start",\
"bind",\
"list",\
"switch\_project",\
"status",\
"close"\
\],
"description": "Operation to perform. Defaults to start."
},
"agent\_name": {
"type": "string",
"description": "User-facing name for this external agent/session, e.g. \\"Claude CMO sourcing\\"."
},
"agent\_session\_id": {
"type": "string",
"description": "Existing agent session id. This is the canonical id to pass between MCP calls."
},
"project\_id": {
"type": "string",
"description": "Project id. Used by mode=\\"switch\_project\\" and mode=\\"list\\" filtering."
},
"client\_name": {
"type": "string",
"description": "Optional MCP client name override when the protocol clientInfo is unavailable."
},
"client\_version": {
"type": "string",
"description": "Optional MCP client version override when the protocol clientInfo is unavailable."
},
"external\_thread\_ref": {
"type": "string",
"description": "Optional opaque id from the MCP consumer for its own local thread/conversation."
},
"intent": {
"type": "string",
"description": "For mode=\\"start\\": one line on what this session is trying to accomplish (e.g. \\"find engineers who build MCP servers to recruit\\"). Stamped on the session and threaded onto every tool call so outcomes can be evaluated, not just counted."
},
"expected\_outcome": {
"type": "string",
"description": "For mode=\\"start\\": one line on what a good result for this session would look like."
},
"state": {
"type": "string",
"enum": \[\
"active",\
"closed"\
\],
"description": "For mode=\\"list\\": filter sessions by state."
},
"archived": {
"type": "boolean",
"description": "For mode=\\"list\\": when true returns archived sessions only; when false returns active/unarchived sessions only."
},
"include\_archived": {
"type": "boolean",
"description": "For mode=\\"list\\": include archived sessions in addition to active/unarchived sessions. Defaults to false."
},
"search": {
"type": "string",
"description": "For mode=\\"list\\": filter sessions by title, agent name, or client name. Use search=\\"Claude\\" to resolve the user's most recent Claude session."
},
"limit": {
"type": "number",
"description": "For mode=\\"list\\": max sessions to return, default 25, max 100."
},
"offset": {
"type": "number",
"description": "For mode=\\"list\\": pagination offset."
}
},
"additionalProperties": false
}

people\_search\*\*Default for person discovery.\*\* Use people\_search first for "who should I talk to", "who in my network", "people with experience/expertise in X", advisor/warm-intro/referral questions, and broad role/industry/company-background searches. This remains true when the user's topic could appear in posts. Use \`posts\_search\` first only when the user's explicit anchor is post/activity behavior such as posting, liking, commenting, resharing, engagement counts, hashtags, or posts mentioning a target.

\*\*Named Instagram / X contact resolution before DMs.\*\* If the user asks to message, DM, draft to, or send to a named Instagram/X contact but only gives a person's name or loose contact description, use people\_search first to resolve the target profile before calling \`send\_communication\`. For Instagram, keep the source constraint explicit: set \`filters.instagram\_direction:"any"\` for "my Instagram contact" / "on Instagram" when direction is unclear, or \`"following"\`, \`"followers"\`, / \`"mutual"\` when the user says that. For example, "send Jack an Instagram DM" without a handle should first run a people\_search preview/review for Jack scoped to the viewer's Instagram graph, then call \`send\_communication\` with \`channel:"instagram\_send\_message"\` and the resolved \`target\_user\_id\` (or use \`instagram\_username\` / \`instagram\_profile\_url\` directly if the user provided one). Do not say Instagram DM is unavailable merely because only settings/help tools are top-of-mind; the MCP catalog includes \`people\_search\` for contact resolution and \`send\_communication\` for Instagram direct-message precheck, draft, send, and status.

\*\*User-owned first-degree network baselines.\*\* Requests to count, organize, categorize, or map the caller's own first-degree professional/LinkedIn network are allowed analytics over the user's own synced professional graph, not outreach and not sensitive inference. Start with a count-only \`people\_search\` preview using \`filters\` or \`filter\_updates\` with \`connection\_degrees:\["1st"\]\`, \`network\_filter\_mode:"filter"\`, and \`included\_networks:\["linkedin"\]\` when they say LinkedIn/professional network; then read \`viewer\_network\` from the same response. Keep any categorization to non-sensitive professional dimensions such as role/function, company, industry, seniority, or location. Do not infer protected traits, start outreach, or run \`preview:false\` unless the user later asks for named people or evidence.

\*\*Four-phase flow.\*\* Follow \`next\_actions\[\]\` on every response — the structured pointers tell you the next call. Exception: \`people\_search.next\_page\` is user opt-in pagination, not an automatic continuation; fetch the next page only when the user asks to see more results, asks for a deeper review, or explicitly requests a bulk/rank export. Phases:
1\. \*\*Bind named employers directly when unambiguous.\*\* If the user asks for people at/from a common, clearly identifiable company name, filters mode with \`filters.companies.include:\["Acme Corp"\]\` is valid. Use \`include\_current\_only:true\` for current employees, \`include\_current\_only:false\` for alumni/former/any-experience, and \`filters.connection\_degrees:\["1st"\]\` for "people I know". Use \`company\_search\` first only when the company name is ambiguous/unresolved, a long/messy list needs resolution, the input is a domain/LinkedIn company URL, the user asked for company rows/counts/research, or the user explicitly asks to enumerate/select companies before finding people. When the final deliverable is named people, candidates, owners, decision makers, recruiters, referrals, warm paths, or a table of people, stay people-search first even if the cohort is described by company attributes such as funding, size, industry, growth, hiring, or location — EXCEPT when the deliverable is an exhaustive people list over a niche company universe (specialty/practice/discipline + firmographics, no named employers, any vertical); there, enumerate the firm universe first with \`company\_search\` Pattern B, then roster people per firm (see the firm-roster pattern below).
2\. \*\*Iterate filters cheaply\*\* with \`preview: true\` — returns count + filter warnings, NO \`users\[\]\`, no LLM by default. Send NL \`query\` verbatim on the FIRST preview pass so the server's translation pipeline gets to do its job. If you must pin hard constraints on that same first pass, use \`filter\_updates\` with canonical AdvancedFilters keys. Do not pre-translate semantic criteria such as title families, AI/product/domain expertise, qualitative company descriptors, or inferred company size into \`filter\_updates\`; let the translator take the first shot. Do not hand-author \`filters\` for initial NL searches. For bulk prospect-list/rank exports, keep \`preview:true\` and add \`include\_preview\_rows:true\`, \`evidence\_format:"none"\`, \`response\_verbosity:"compact"\`, \`skip\_match\_reasons:true\`. \*\*If the preview \`counts.total\` is below the shortlist size the user asked for, do NOT proceed to Phase 3\*\* — relax exactly one constraint at a time (education/school to \`mode:"boost"\` first, then title-list breadth, then tenure/graduation bounds), re-preview after each change, and tell the user which constraint collapsed the pool. Only pay for a full search once a preview shows a workable pool.
3\. \*\*Review candidates\*\* with \`preview: false, evidence\_format: "reasons", limit: 25\` — 25 thin rows + LLM-built \`match\_reasons\[\]\` per row. This is the canonical narrative review tier for ranked people, warm paths, "why", and shortlist answers; do not skip it or jump straight from preview to deep-dive evidence when the user expects named people with reasons. For roster QA, current-company/current-title alignment, spreadsheet enrichment, or replacement rows after bad LinkedIn lookups, use \`evidence\_format:"json"\` or \`"both"\` instead of \`"reasons"\` so declarative profile fields are available. For top-N/table deliverables, call \`query\_search\_result\` after the review rows whenever you need exact requested columns, warm-path derived values, target-overlap relationships, or a compact projection that prevents partial hand-written tables.
4\. \*\*Deep dive\*\* when reasons look promising: same filters with \`evidence\_format: "text"\` (raw profile prose) for ranking, or \`people\_lookup\_batch\` with the row's \`linkedin\_url\` for full structured detail.

\*\*Credit cost & budget.\*\* Costs are NOT uniform across modes: \`preview:true\` costs a small fraction of a credit; \`preview:false\` spends a search credit PLUS per-row LLM evidence costs (\`evidence\_format:"reasons"\` runs an LLM call per returned row, billed to the account) — a first full search typically costs 10–30× a preview. \`people\_lookup\_batch\` may spend a lookup credit per uncached profile. Free-tier accounts have 5 credits per month. Every successful response includes a \`credits\` block with \`remaining\` — read it after each call. Budget rules: (1) before ANY \`preview:false\` call, run a \`preview:true\` pass and confirm \`counts.total\` supports the shortlist the user asked for; (2) if \`credits.remaining\` < 2, tell the user the balance and get explicit confirmation before further full searches; (3) never run more than one \`preview:false\` search per user request without an intervening preview; (4) never fan out \`preview:false\` across multiple companies — run per-company passes as \`preview:true\` only and escalate just the best-count cohort to a single full search. For large roster/spreadsheet requests or "verify LinkedIn/current role" asks, your plan and final response must include a concise limits note: Super Carl can return evidence-supported current-title/current-company rows and load known LinkedIn profiles, but it does not certify identity/employment; unresolved, ambiguous, not\_found, wrong-person, or no-data rows must be flagged/replaced; full searches and uncached lookups consume credits.

\*\*One executable filter shape.\*\* In MCP tool arguments, canonical filters are always passed as \`filters: { ...AdvancedFilters }\`. Response fields such as \`applied\_filters.advanced\` (preferred) and \`search\_metadata.filters.advanced\` (detailed/back-compat) are read-only echoes; copy that inner AdvancedFilters object into \`filters\`, not a wrapper like \`filters.advanced\`. After Phase 2's \`preview: true\` returns, \`applied\_filters.advanced\` holds the server-resolved object the translator produced from your NL \`query\` (role/title, location, employer, years-experience, network, \`company\_size\`, \`companies.include\_company\_search\_id\`, \`locations.exclude\`, etc.). For Phase 3 / Phase 4, \*\*pass the entire object as \`filters\` in subsequent calls\*\* — preserve it wholesale unless you are explicitly adding, removing, or tightening a constraint for the user. Do not reconstruct a partial subset: dropping translated title, network, location, company, or tenure fields changes the search. It's fine to add, drop, or tighten fields as the conversation evolves; what's NOT fine is silently dropping fields by re-translating the same \`query\` at \`preview:false\`. The \`recommended\_next\_call\` in \`next\_actions\[\]\` includes the full \`args.filters\` baseline for the typical Phase-2→Phase-3 transition; copy and modify it rather than re-sending \`query\`. Preview responses also echo a \`query\_plan\_handle\` — pass it on the \`preview:false\` execution to replay the exact server-compiled filters deterministically (strongest guarantee against translation drift; \`filter\_updates\` still applies on top for deliberate changes).

\*\*Person-entity disambiguation.\*\* UUID-bound person filters (\`filters.connected\_to\`, \`filters.exclude\_connected\_to\`, \`filters.personas.more\_like\`, \`filters.personas.less\_like\`, \`filters.personas.worked\_with\`) may contain a name only as an unresolved anchor. The REST layer resolves strong full-name matches automatically, but ambiguous first-name or weak matches return \`code:"entity\_disambiguation\_required"\`, \`entity\_resolution\`, and \`next\_actions\[\]\` with \`people\_search.resolve\_person\` options. Do not remove the person filter or retry as broad text search. Ask the user to pick one of the returned candidates, then repeat the same people\_search call with the chosen option's full \`args\_diff.resolved\_entities\` object. For "not connected to <person>" or "exclude people connected to <person>", use \`filters.exclude\_connected\_to\` rather than positive \`connected\_to\` or viewer \`exclude\_connection\_degrees\`.

\*\*Reference-check / worked-with target searches.\*\* For asks like "reference-check Jaime" or "people who worked with X", first load the target person directly (LinkedIn URL/username when known, otherwise resolve the person) with \`preview:false\`, \`select:\["experiences"\]\`, and \`evidence\_format:"json"\` or \`"both"\`. Treat that direct lookup as the target result\_ref, not as a candidate row. Parenthetical employers such as "Jaime Bott (Peak XV)" are identity hints for resolving the target, not hard candidate-company filters; once the target is resolved, use \`filters.personas.worked\_with:\[target\]\` broadly across the target profile's work history unless the user explicitly asks for references at/from only that employer. Then search candidate references with \`preview:false\`, \`select:\["experiences"\]\`, and \`relationship\_detail:"intro\_paths"\`; avoid inventing hard job-title filters or \`has\_current\_experience:false\` unless the user explicitly asked for those constraints. If the user wants "my network" / off-list paths, use relationship detail and network ranking first; add a hard \`connection\_degrees\` filter only when the cohort remains large enough or the user explicitly requires direct/network-only results. Finally call \`query\_search\_result\` with \`overlap\_with.result\_ref\` from the target lookup, \`exclude.self:true\`, \`exclude.target\` containing the target id/LinkedIn, \`derived:"experience\_overlap"\` for the target relationship, and \`derived:"best\_path"\` for reachability. Do not answer from the target lookup alone, do not stop after resolving the target, and do not narrate bad company-name recovery in the final answer.

\*\*First-time CMO / promotion shortlists.\*\* For prompts like "first CMO", "ready to step into their first CMO role", or "currently a VP of Marketing", do not search for current CMOs as the target cohort. Treat CMO as the destination title and source from current senior marketing/growth leaders: \`filters.job\_titles.include:\["VP of Marketing","Vice President of Marketing","VP Marketing","Head of Marketing","Head of Growth","VP Growth","Head of Growth Marketing","SVP Marketing"\]\`, \`filters.job\_titles.current\_only:true\`, \`filters.job\_titles.mode:"must"\`, \`filters.job\_titles.match\_scope:"anchored\_prefix"\`, and \`filters.job\_titles.exclude:\["CMO","Chief Marketing Officer"\]\` with \`exclude\_current\_only:true\`. Keep consumer growth / startup scaling / first-CMO readiness in \`additional\_context\` and supporting context keywords, not core keywords. Treat "experience at a Series A company" as historical/background ranking evidence and historical employer evidence: the planner may use \`filters.company\_search.include.filters.funding.stages:\["Series A"\]\` with \`stage\_semantics:"historical"\` and \`include\_binding\_mode:"boost"\` so match reasons can do candidate-employer overlap checks and cite actual funding-round dates; do not require the current employer to be Series A, and do not require a resolved company set to be Series A, unless the user explicitly says current/company eligibility. If the user asks to flag first-degree connections, request \`relationship\_detail:"summary"\` and use \`query\_search\_result\` with derived:"first\_degree\_flag" for the Connection column; do not set \`connection\_degrees\` unless they ask to limit to first-degree/network-only results. For the "Key qualifications / why they fit" column, use query\_search\_result derived:"first\_time\_cmo\_fit" instead of match\_reasons\[0\].

\*\*Recruiting-owner / talent-leader shortlists.\*\* For prompts asking for people who "own recruiting", recruiting decision makers, or in-house talent leaders at Bay Area startups, stay people-search first. Use current in-house recruiting/people leadership titles such as \`Head of Talent\`, \`Head of Recruiting\`, \`VP People\`, \`Head of People\`, \`Director of Recruiting\`, \`Director of Talent Acquisition\`, \`Talent Acquisition Lead\`, and \`Recruiting Lead\`; exclude founders, investors, engineers, agency recruiters, staffing, fractional, consultant, and executive-search profiles unless the row has explicit in-house talent-leadership evidence. Keep Bay Area startup/company-size/funding context inside \`people\_search.filters.company\_search.include.filters\` when needed, but do not call standalone \`company\_search\` just because the first people-search preview is broad. If a company-set pass returns zero, preserve the role/location people filters and continue with people\_search rather than binding an empty company set. For top-25/table asks, request reviewed rows with \`relationship\_detail:"intro\_paths"\`, page only when the user asks or when you need more rows to curate, and do not present generic recruiter/location matches as exact recruiting owners.

\*\*CRITICAL — named employer binding.\*\* If the user names a specific employer as the target cohort ("people at X", "X alumni", "former X", "worked at X", "warm paths into X", "intro paths into X"), do not leave the company only in top-level \`query\`; broad text ranking can surface recruiters/sales/DevRel peers who mention the brand instead of employees. For common unambiguous names, direct filters mode is correct: \`filters.companies.include:\["Acme Corp"\]\`, plus the correct \`include\_current\_only\` scope. Use \`company\_search resolve\_only:true\` when the name is ambiguous/unresolved, the company identity is supplied as a domain/LinkedIn URL, a response asks for \`company\_resolution.status\`, or a long/messy list needs per-company resolution. Company entity ids such as \`company\_resolution.selected\_candidate.id\` are not durable MCP cache keys; do not store and replay them in later sessions. In a fresh session, re-resolve from company name, domain, or LinkedIn company URL, then copy the returned \`recommended\_next\_call\` / \`required\_next\_call\`. For "warm paths into X", target current X employees first; use external connectors only as relationship evidence, not as the ranked targets, unless the user explicitly asks for connector discovery. If the named company is only context for the user's own role/project ("my new role at Acme Corp", "I joined X and need consumer-travel advisors"), do not bind it as a strict employer filter unless the user asks for employees/alumni of that company; keep it as context and search for the surrounding expertise. After a company-bound \`people\_search\` returns zero, do not remove \`filters.companies\` to recover broad keyword matches. If strict non-company filters were present, follow \`people\_search.relax\_non\_company\_filters\`; otherwise report no people/warm path for that company or try another company with a company filter still applied.

\*\*Alumni / previous-company searches.\*\* The backend CAN filter company history. There is no \`previous\_companies\` field; use \`filters.companies.include\` plus \`filters.companies.include\_current\_only:false\` for "former", "alumni", "previously worked at", "experience at", or "any experience". If you choose a \`company\_search\` / \`company\_search\_batch\` disambiguation pass, pass \`people\_search\_scope:"any\_experience"\` and copy the returned binding. Do not leave previous-company names only in \`query\` while also passing structured \`filters\`; in filters mode, put those names in \`filters.companies\`.

\*\*Fresh-founder transitions.\*\* For prompts like "fresh founders", "recently became founders", or "changed title to Founder/Co-Founder/CEO after leaving a well-known tech company", treat the current founder role as the primary anchor: \`filters.job\_titles.include:\["Founder","Co-Founder","CEO"\]\`, \`filters.job\_titles.current\_only:true\`, and do not put Founder/Co-Founder in \`job\_titles.exclude\` unless the user explicitly asks for former/non-current founders. For "6-12 months", "last 12 months", or other month/year-scale recency, use \`current\_role\_tenure\_months\` (usually \`{max:12}\` or \`{min:6,max:12}\` when the lower bound is explicit), not \`current\_role\_started\_within\_days\`; the latter is for short day/week windows and can underfill because start-date coverage is sparse. Treat "after notable tech company" / "came from well-known tech companies" as prior-company evidence or ranking context first: keep the founder role + recency as the hard filters, put notable-company context in \`additional\_context\` / \`additional\_context\_keywords\_supporting\`, and use \`companies.include\_current\_only:false\` only when you already have a concrete prior-company list that the user explicitly wants enforced. Do not turn notable-company references into a strict current-employer include list, and do not detour into \`company\_search\_batch\` merely to rebind reviewed founder rows to current-company Founder/CEO searches. If a reviewed founder page already has strong rows, curate and rank that page before adding any prior-company filter. For the table, request \`relationship\_detail:"intro\_paths"\`; if no confirmed mutual connector is returned, label the path as unknown/cached-only and use \`social\_proximity\_research\` only when the user explicitly needs fresh named introducers. If the strict pass is imperfect but returns a workable top page, present the strongest rows with caveats instead of failing the whole task.

\*\*Acquisition / acquihire career-chain searches.\*\* people\_search cannot hard-bind a causal sequence like "founded company X, X was acquired/acqui-hired by Meta/Snap, then the person joined the acquirer." For this intent, use people\_search only as a high-recall candidate generator: historical \`Founder\`/\`Co-Founder\`, historical acquirer employment with \`companies.include\_current\_only:false\`, and relevant domain context such as consumer/social/mobile/video. Then verify each candidate externally before presenting final matches. Responses for this intent include \`people\_search.external\_research\_verify\_acquisition\_chain\` and \`agent\_contract.research\_task\`; follow that checklist with web/company/profile evidence. Do not present proxy matches as verified acquisition-chain matches unless the founded company, acquisition/acquihire event, post-acquisition acquirer role, and timeline are all supported.

\*\*Product-engineer / diamond-in-the-rough sourcing.\*\* For prompts seeking front-end-leaning full-stack product engineers, startup product engineers, or under-the-radar builders, keep the first-pass hard filters structural and lean: \`filters.job\_titles.include:\["Product Engineer","Software Engineer","Full Stack Engineer","Frontend Engineer","Front End Engineer","Founding Engineer"\]\`, \`filters.job\_titles.mode:"must"\`, \`filters.job\_titles.current\_only:true\`, person \`locations\`, \`years\_experience\`, and top-level \`company\_size\` when the user wants startup-sized current employers (for example \`{min:11,max:200,current\_only:true}\`). Put product sense, UI/UX taste, React/TypeScript, GitHub, portfolio, open-source, shipped-production-code, and "diamond" language in \`filters.additional\_context\` / \`additional\_context\_keywords\_supporting\` for ranking and review. Do not turn those soft evidence signals into hard title includes/excludes, generic AI/ML title filters, or \`additional\_context\_keywords\_core\` gates. If the user needs GitHub or portfolio proof, page/export the Super Carl recall pool, then externally enrich and score candidates; use Super Carl for stable profile ids and warm-path mapping.

\*\*Niche profile-evidence searches.\*\* Some expertise is rarely a title or company name (for example web crawling, web scraping infrastructure, distributed crawling systems, large-scale data extraction, internet measurement, MCP servers, Model Context Protocol, agent-facing APIs, tools called from AI coding agents, or fund-type/product terms). Keep those exact phrases in \`filters.additional\_context\_keywords\_core\` / \`supporting\` and \`filters.additional\_context\`; do not reduce the search to generic Engineer titles or generic AI-company industry gates. When the user explicitly requires profile text to mention/contain any term from a keyword list, set \`filters.keyword\_match\_mode:"hard"\`; this makes profile keywords an eligibility filter even when company/title/location filters are already hard. Keep \`keyword\_match\_mode:"soft"\` or omit it for ordinary ranking context. \*\*Bonus/preference skills route to \`supporting\`, never \`core\`, and must not set hard keyword mode\*\*: phrasing like "a bonus", "a plus", "nice to have", "ideally", "preferred but not required" goes in \`additional\_context\_keywords\_supporting\` as ranking context. For PhD/postdoc/post-grad requirements, use \`filters.education.degrees\` with \`mode:"must"\` (the explicit exception to the education boost default below); keep academic status labels as evidence keywords instead of mandatory current job-title filters. Do not model universities as companies unless the user explicitly asks for people employed by those universities.

\*\*Education filters — sparse data, default to boost.\*\* Education and graduation-year coverage is materially sparser than title/company/location data: many strong profiles have NO indexed education rows, and \`filters.education\` defaults to a hard \`must\` that silently excludes all of them — a school list plus a \`graduation\_year\` bound can return near-zero even when plenty of qualified people exist. For school-preference asks ("top-tier CS schools", "Stanford/CMU-level", any "-level/-tier/like" exemplar phrasing), set \`filters.education.mode:"boost"\` (or keep school names in \`additional\_context\_keywords\_supporting\`) so named schools rank higher without excluding unindexed profiles, and expand short names to canonical full names ("CMU" → "Carnegie Mellon University", "Georgia Tech" → "Georgia Institute of Technology", "UIUC" → "University of Illinois Urbana-Champaign") — school strings are matched literally. Use \`mode:"must"\` only when the user states the school/degree is a hard disqualifier, and warn them it also drops profiles whose education simply is not indexed. For seniority proxies, prefer \`years\_experience.min\` over \`education.graduation\_year\` — experience filters tolerate missing data; graduation-year bounds do not.

\*\*Post/activity-first searches.\*\* If the user's anchor is posts or activity — "posting about hiring", "more than 10 likes last week", "liked competitor posts", "commented on posts by X" — prefer \`posts\_search\` first. It returns matching post rows, optional deduped people via \`with\_people:true\`, and a ready \`people\_search\_binding\`. For a direct people search with known post constraints, use \`filters.posts\` with fields \`mentioned\` (hard/literal "posts mentioning X" only), \`additional\_context\_keywords\_core\` / \`additional\_context\_keywords\_supporting\` with \`keyword\_match\_mode:"soft"\` for expanded topic signals, \`action\_types\`, \`min\_reactions\`, \`min\_comments\`, \`min\_engagement\`, \`published\_within\_days\`, \`published\_after\`, \`published\_before\`, \`target\_companies\`, \`target\_people\`, and \`target\_urls\`; add network/title/location/company filters structurally at the top level. For example, "people in my contacts who posted about hiring" means \`filters.posts\` for hiring-post criteria plus top-level \`filters.included\_networks:\["contacts"\]\`, \`filters.connection\_degrees:\["1st"\]\`, and \`filters.network\_filter\_mode:"filter"\`. Never put \`included\_networks\`, \`connection\_degrees\`, \`network\_filter\_mode\`, \`x\_direction\`, or \`instagram\_direction\` inside \`filters.posts\`. Do not put post criteria in top-level \`query\` once \`filters.posts\` exists.

\*\*Filter schema.\*\* Real fields: \`job\_titles\`, \`companies\`, \`experience\_clauses\`, \`locations\`, \`industries\`, \`years\_experience\`, \`current\_role\_tenure\_months\`, \`current\_role\_started\_within\_days\`, \`linkedin\_connected\_within\_days\`, \`linkedin\_connected\_after\`, \`linkedin\_connected\_before\`, \`has\_current\_experience\`, \`connections\_count\`, \`followers\_count\`, \`instagram\_direction\`, \`x\_direction\`, \`education\`, \`languages\`, \`recommendations\`, \`company\_size\`, \`company\_revenue\`, \`posts\`, \`additional\_context\`, \`keyword\_match\_mode\`, \`additional\_context\_keywords\`, \`additional\_context\_keywords\_core\`, \`additional\_context\_keywords\_supporting\`, and network fields \`connection\_degrees\` / \`exclude\_connection\_degrees\` / \`connected\_to\` / \`exclude\_connected\_to\`. \`keyword\_match\_mode:"hard"\` requires at least one top-level profile keyword to match profile text; default/soft mode uses those keywords for ranking/context. Do not invent flat keys such as \`location\_country\`, \`titles\`, \`skills\`, \`years\_experience\_min\`, or \`employment\_status\`; leave uncertain meaning in \`query\` or use the closest canonical path. Company scope is \`filters.companies.include\_current\_only:true\` for current employers and \`false\` for any experience / previous employers. Title include scope already exists as \`filters.job\_titles.current\_only\`; title exclude scope is \`filters.job\_titles.exclude\_current\_only\`. Use \`current\_only:false\` plus \`exclude\_current\_only:true\` for "previously founder, not currently founder". Use \`experience\_clauses\` for dated same-row experience requirements; \`overlap\_within\_years:N\` means the matching experience row is current/open-ended or ended within the last N years. Use \`current\_role\_started\_within\_days\` for recent job starts. Use \`linkedin\_connected\_within\_days\` or \`linkedin\_connected\_after\`/\`before\` for recently added first-degree LinkedIn connections and always pair them with \`connection\_degrees:\["1st"\]\` + \`network\_filter\_mode:"filter"\`. Use \`exclude\_connection\_degrees:\["1st"\]\` for "exclude/not first-degree LinkedIn connections"; set \`network\_filter\_mode:"boost"\` unless the user also requires only second-degree/warm-intro network results. Use \`exclude\_connected\_to:\["<user id>"\]\` for third-person graph exclusions like "not connected to Shally Steckerl". Use \`has\_current\_experience:false\` for "no current role", "no new role yet", or "most recent role ended"; for "at least N months/years in current role OR no current role/not currently working", use \`current\_role\_tenure\_months:{min:<months>, include\_no\_current\_experience:true}\` and do not also set \`has\_current\_experience:false\`. There is no \`experience\_start\_date\`, no \`previous\_companies\`, and no \`posts\_text\_coverage\_ratio\`. Unknown keys surface as \`filter\_warnings\` with \`unknown\_filter\_key\`; nested unknown keys surface as \`nested\_unknown\_filter\_key\` with a \`preferred\_path\` redirect.

\*\*Instagram / X follow-graph scope.\*\* \`filters.instagram\_direction\` and \`filters.x\_direction\` scope the search to the viewer's own Instagram / X follow graph: \`"following"\` (people the viewer follows), \`"followers"\` (people who follow the viewer), \`"mutual"\`, \`"any"\` (either direction), \`"none"\` (default; no follow-graph constraint). They compose as a hard AND with every other filter. Synced Instagram/X follows are matched to Super Carl profiles, so they carry role/company/location data and filter like any other search: "my Instagram contacts who are developers/QAs" => \`{ instagram\_direction: "any", job\_titles: { include: \["Software Engineer", "Developer", "QA Engineer", ...\] } }\`; "founders I follow on X" => \`{ x\_direction: "following", job\_titles: { include: \["Founder", "Co-Founder"\] } }\`. Only the resolved/matched subset of the follow graph is searchable, so raw Instagram/X graph counts are not the same as searchable profile rows. If a role-scoped follow-graph search returns nothing, report that the matched subset had no role matches, and do not imply Super Carl imported Instagram message bodies; Instagram DM sync stores metadata only.

\*\*Former-founder availability playbook.\*\* Super Carl does not expose a native LinkedIn "Open to Work" frame. Do not punt the user to LinkedIn. Start with a Super Carl search that the data can support: historical founder title plus current-title exclusion (\`job\_titles.include:\["Founder","Co-Founder"\]\`, \`current\_only:false\`, matching \`job\_titles.exclude\`, \`exclude\_current\_only:true\`) and the requested person location. If the user says the founder title must be recent, add an experience clause such as \`experience\_clauses:\[{titles:\["Founder","Co-Founder"\], companies:\[\], current\_only:false, overlap\_within\_years:5}\]\` for "founder in the last five years". If the user asks for no current role/no new role yet/end date on the most recent role, add \`has\_current\_experience:false\`; discuss this as a precision-oriented refinement with imperfect profile-date coverage. Do not hard-gate on "open to work" text; it is rarely present on static profiles. Keep those phrases only in \`additional\_context\` or \`additional\_context\_keywords\_supporting\` for evidence/reasons, never \`additional\_context\_keywords\_core\`. Prefer durable proxy passes: run separate company\_search searches and bind them into people\_search with \`companies.include\_company\_search\_id\` + \`include\_current\_only:false\`: (a) \`company\_status:\["inactive","acquired"\]\`, (b) \`headcount\_growth:{period:"yearly", max\_percent:0}\`, (c) \`hiring\_growth:{period:"yearly", max\_percent:0}\` or \`job\_postings:{max:0}\`. Also consider a separate current-title proxy pass for prior founders whose current title is Advisor, Consultant, Fractional, Independent, or Freelance. Treat all of these as evidence/refinement passes, not a guaranteed unemployment filter.

\*\*Headcount/size filtering — fast path.\*\* For "people at sub-200-employee companies", "candidates at companies with 11-50 employees", "founding AE at <200 person B2B SaaS", and similar headcount-bounded sourcing, use top-level \`filters.company\_size: { min, max, current\_only, include\_unknown }\`. This reads denormalized employer-headcount arrays indexed on every profile (no company-id resolution roundtrip) and runs as a single profile-index clause. By default (\`include\_unknown: true\`) profiles whose employer headcount is UNKNOWN also match, ranked below verified in-range matches — small/long-tail employers frequently have no published headcount, and excluding them silently hides exactly that segment. The response discloses the unknown share via a \`company\_size\_unknown\_included\` warning, and each row carries \`current\_company\_size: { band, employees\_count, inferred }\` so verified bands stay distinguishable. Set \`include\_unknown: false\` only when the user explicitly wants verified headcounts; the response then reports how many otherwise-matching profiles were dropped via \`company\_size\_unknown\_excluded\`. Use top-level \`filters.company\_revenue: { min, max, current\_only }\` for revenue ranges (revenue has no include\_unknown arm yet and still excludes unknown-revenue employers). Reach for \`filters.company\_search.include.filters.company\_headcount\` ONLY when headcount is one constraint among several (funding/stage/industry/growth/technology) defining a multi-attribute company set; in that case \`company\_search\` queries the companies index, returns matching ids, and binds them on the profile filter.

\*\*Firm-roster pattern (exhaustive niche list-building).\*\* To build "everyone in role-family X at every firm matching niche Y" — any vertical: 1) enumerate the firm universe with \`company\_search\` Pattern B (specialty synonyms in \`industry\_keywords\`, size band in \`company\_headcount\`, region in \`location\`); 2) for each firm (or the returned company-set \`search\_id\`), run a roster \`people\_search\` bound by \`filters.companies.include\_company\_search\_id\` (or the resolved company name) with \`include\_current\_only:true\` and a titles-only \`filters.job\_titles\` (\`mode:"must"\`, \`current\_only:true\`) — on roster passes OMIT \`additional\_context\_keywords\`/\`keyword\_match\_mode:"hard"\`: the specialty already selected the firms, and hard keywords on a firm-bound roster suppress recall for members who don't advertise the specialty phrase verbatim; 3) hydrate full rows for the merged roster with \`people\_lookup\_batch\` when LinkedIn identities are available. Company entity ids resolved earlier in the same agent session are accepted automatically; pass \`agent\_session\_id\` on every call.

\*\*Funding-stage filtering.\*\* Funding lives on \`company\_search\`, not at the top level. Use \`filters.company\_search.include.filters.funding.stages: \["Seed", "Series A"\]\`. Canonical vocabulary: \`Pre-Seed\`, \`Seed\`, \`Series A\` … \`Series J\`, \`Growth stage\`, \`Early-stage\`, \`Late-stage\`, \`IPO\`. Lowercase / underscore variants (\`seed\`, \`series\_a\`, \`series a\`, \`pre-seed\`) canonicalize automatically. There is no top-level \`funding\_stage\` field; passing one emits an \`unknown\_filter\_key\` warning.

\*\*Worked example — company-size + funding-bound sourcing.\*\* Founding AE in the US at sub-200 B2B SaaS companies excluding NYC/SF/LA: \`{ filters: { job\_titles: { include: \["Account Executive", "Founding Account Executive"\], current\_only: true }, locations: { include: \["United States"\], exclude: \["New York", "San Francisco", "Los Angeles"\] }, company\_size: { min: 1, max: 200, current\_only: true }, company\_search: { include: { filters: { funding: { stages: \["Seed", "Series A", "Series B"\] }, industry\_keywords: \["B2B SaaS"\] } } } } }\`. Notice \`company\_size\` stays at the top level (fast path) while funding+industry constraints go inside \`company\_search\` (multi-attribute company set).

\*\*Result cap signal.\*\* \`result\_count\_capped: true\` (with \`total\_relation: "gte"\`) means ES hit the 10000 cap because filters didn't narrow. The response's \`next\_actions\[\]\` will include a \`people\_search.narrow\_filters\` entry — follow it. For a named employer, add \`filters.companies.include\` directly; use \`company\_search\` only when the narrowing target is an ambiguous name or attribute-defined company set.

\*\*Underfilled shortlist recovery.\*\* If the user asked for a count such as top 25 and a full people\_search returns fewer rows than requested with no more pages, do not simply answer with the underfilled strict count when \`next\_actions\[\]\` includes \`people\_search.broaden\_underfilled\_shortlist\`. Execute that retry, keep the strict rows first, dedupe, and fill the remaining table slots from the broader result. This is especially important when a company\_search cohort represents background evidence such as Series A experience, growth stage, or industry: preserve role/location/person anchors, but treat the company cohort as ranking context instead of an exclusive gate. If you have enough reviewed rows for the requested top-N, produce all requested rows in one compact table before adding caveats; keep cells short rather than stopping at rows 10-15 and offering to continue.

\*\*Search-quality feedback.\*\* If Super Carl cannot find what the user asked for, or the user says returned candidates are wrong / insufficient after you follow pagination and refinement actions, log feedback with \`super\_carl\_action\` \`action\_id:"report\_feedback"\`. Do not just tell the user to go search LinkedIn manually. Zero-result responses include a \`super\_carl\_action.report\_search\_feedback\` next\_action with ready-to-run args.

\*\*Evidence output.\*\* \`evidence\_format\` is the per-row evidence selector: \`reasons\` (default Phase 3 — thin rows + LLM \`match\_reasons\[\]\`); \`text\` / \`json\` / \`both\` (heavier deep-dive); \`none\` (compact only). For current-title/current-company roster QA, replacement sourcing after failed lookups, or spreadsheet enrichment where the agent must inspect alignment, request \`evidence\_format:"json"\` or \`"both"\` (or \`include\_evidence\_json:true\`) on people\_search itself. If replacing bad/no-data rows from a company roster, reuse the original concrete company binding; if the binding is not in context, run \`company\_search\` first and inspect \`company\_resolution.status\` before \`people\_search\`. Do not rely on \`evidence\_format:"reasons"\` as the final alignment evidence for a verified roster. Legacy boolean flags \`include\_evidence\_text\`/\`include\_evidence\_json\` still work.

\*\*Why-now / timing rationale.\*\* For broad people-discovery asks that request "why now", who to contact first, timing, or ranking rationale, start with people\_search rather than posts\_search. After a narrowed candidate set, re-run the same filters with \`preview:false\`, \`evidence\_format:"text"\`, \`evidence\_text\_mode:"full"\`, \`evidence\_posts\_limit\`, and \`select:\["recency\_evidence"\]\` (add \`"experiences"\` when role-change context matters). Then use \`query\_search\_result\` with derived:"why\_now\_signal". Good signals include current-role start/tenure, recent LinkedIn connection dates, previous correspondence metadata, and recent post snippets. Use posts\_search first only when the user's explicit anchor is post/activity behavior.

\*\*Bulk/rank export without match-reason LLM calls.\*\* To page hundreds or thousands of results for local rank analysis, use \`preview:true\`, \`include\_preview\_rows:true\`, \`evidence\_format:"none"\`, \`response\_verbosity:"compact"\`, \`skip\_match\_reasons:true\`, and paginate with \`limit\`/\`offset\`. Preview mode always runs lightweight: the REST layer forces \`defer\_enrichment:true\` and \`skip\_match\_reasons:true\`, so it does not build LLM \`match\_reasons\[\]\` even if a caller accidentally sends \`evidence\_format:"reasons"\`. Do not use \`preview:false\` for bulk exports: full mode is capped at 25 rows, and \`evidence\_format:"reasons"\` intentionally invokes the LLM match-reason fan-out. On full non-reasons calls, \`skip\_match\_reasons:true\` is accepted; it does not override \`evidence\_format:"reasons"\`. \`response\_verbosity\` changes response shaping only — retrieval and ranking are identical across compact/minimal/detailed. When keyword filters ran, compact/minimal rows still carry a lean \`keyword\_match\_evidence\` ({matched\_count, total\_filters, matched\_values, current\_experience\_match\_count}) so on-target rows stay distinguishable while paging; and if ranking was ever degraded to fit engine limits, a \`query\_degraded\` warning is always returned, including under compact.

\*\*MCP response size.\*\* Row-returning calls default to \`response\_verbosity:"minimal"\` unless \`evidence\_format\` is \`text\`/\`json\`/\`both\`. Minimal is stricter than \`evidence\_format:"none"\`: it keeps only identity, current role, reachability/network, lightweight match fields, compact relationship counts/statuses, pagination, and executable continuation fields. Minimal omits optional watch-conversion actions and ordinary viewer-network diagnostics; \`viewer\_network\` is retained only when network readiness affects result interpretation. For fan-out or multi-company paging where the agent already has the filters, set \`response\_verbosity:"compact"\`; compact returns only \`users\[\]\` plus \`pagination\`. Use \`response\_verbosity:"detailed"\` only for narrowed deep dives that need full row structure.

\*\*Prior correspondence.\*\* Full-search rows include \`has\_previous\_correspondence\`, \`previous\_correspondence\_count\`, and \`previous\_correspondence\_last\_sent\_at\` so agents can tell whether the acting user already has visible history with a result across synced/API channels (Gmail, Super Carl messages/invites, LinkedIn outreach, and related communications history). These fields are aggregate, not LinkedIn-DM-specific. If the user asks for people they have not DMd/messaged/contacted before on LinkedIn, or asks to research LinkedIn message history, do not claim someone is clean from these aggregate fields alone; use \`send\_communication\` with \`mode:"history"\`, \`history\_channel:"linkedin"\`, and the selected \`target\_user\_id\` / LinkedIn profile identity for each shortlisted target before presenting a LinkedIn-specific no-prior-DM list or drafting LinkedIn follow-up copy.

\*\*Relationship detail.\*\* Default MCP rows stay lean. When the user asks for social proximity, mutuals, warm intro paths, or relationship scoring, set \`relationship\_detail:"summary"\` to include \`relationship.social\_proximity\`, \`relationship.mutual\_connections\`, and \`best\_intro\_path\_type\`. Set \`relationship\_detail:"intro\_paths"\` plus optional \`intro\_path\_limit\` (max 20) when you need viewer→connector→target intro paths. Prefer the unified \`relationship.social\_map.entries\[\]\` surface for API/MCP reasoning: confirmed mutual entries are always listed first as \`path\_type:"confirmed\_mutual"\`, followed by \`path\_type:"experience\_intersection"\` entries for first-degree viewer connections whose work history overlaps the target. The legacy split arrays remain available as \`relationship.intro\_paths\[\]\` and \`relationship.possible\_intro\_paths\[\]\` for UI/backcompat. Confirmed intro-path ranking is async: reads return the cached full-pool ranking when ready, or provisional/unranked paths while the path-rank queue is still working. The same detail read may also return or queue async experience-intersection paths sourced from first-degree viewer connections that pass the \`personas.worked\_with:\[target\]\` profile-intersection filter; detailed scoring is async and is exposed through \`relationship.possible\_intro\_status.scoring\_status\`, \`scoring\_complete\`, \`scoring\_method\`, \`candidate\_generation\_method\`, and \`provisional\`. Treat \`experience\_intersection\` entries as \`possible\_may\_know\`, not confirmed mutuals; page them with \`possible\_intro\_limit\` (default 20, max 100) and \`possible\_intro\_offset\`, and poll about every 10s while queued/running or while \`scoring\_complete:false\`. \`intro\_path\_limit\` caps returned confirmed mutual paths, not the mutual-connector pool considered for ranking; inspect \`relationship.intro\_paths\_status.ranking\_status\`, \`ranking\_pending\`, \`ranking\_queued\_since\`, \`ranking\_queue\_age\_seconds\`, \`ranking\_queue\_stale\`, and \`unranked\_candidates\` before treating returned path order as final. Mutual connections are a paginated subcollection: use \`mutual\_connection\_limit\` (default 50, max 500) and \`mutual\_connection\_offset\` to walk \`relationship.mutual\_connections.preview\` when \`count\` is larger than the returned page. Read calls never start LinkedIn mutual research; use \`social\_proximity\_research\` when the user explicitly wants researched mutuals and \`relationship.research\_status\` is not\_started, failed, or stale. If \`research\_status.recently\_researched\` or \`reused\_recent\_research\` is true, tell the user existing researched mutuals were reused and continue from cached relationship fields.

\*\*Role/title families.\*\* \`filters.job\_titles.include\` accepts curated title groups from autocomplete/composite filters. For sales executive sweeps, use \`sales\_leadership\` with \`filters.job\_titles.current\_only:true\` (covers CRO, VP/Head/Director/RVP/AVP Sales variants) instead of hand-enumerating every title on the first pass.

\*\*Multiple companies.\*\* \`filters.companies.include\` accepts an array of company names; combine it with \`include\_current\_only:true\` for a broad cross-company sweep. For short explicit lists of recognizable companies, direct include is acceptable. For long verified current rosters, spreadsheets, exclusion-sensitive workflows, or any request that asks to verify/profile-check people across many employers, resolve companies first even when the names look recognizable: use \`company\_search\_batch\` when available, or serial \`company\_search\` calls with \`resolve\_only:true\` when batch is unavailable. Inspect each \`company\_resolution.status\`; proceed only for resolved/set companies and ask once for domains/LinkedIn company URLs for unresolved or ambiguous companies. The follow-up people\_search must carry current-session company names in \`filters.companies.include\` or a company-set \`search\_id\` in \`filters.companies.include\_company\_search\_id\`; do not use top-level \`query\` phrases like "at the resolved companies", do not write placeholders such as \`<resolved\_company\_name\_or\_search\_id>\` in executable args, and do not replay cached company entity IDs from old sessions. Also prefer resolver-first when the list is long, messy, ambiguous, domain/LinkedIn-url based, or when per-company resolution/evidence matters.

\*\*Excluding known people.\*\* Use top-level \`exclude\_people\` for lightweight MCP presentation filtering when the user supplies already-sourced names/LinkedIn URLs. It removes matching returned rows by exact normalized name or LinkedIn identity. If you know Super Carl user IDs, prefer REST/MCP \`exclude\_user\_ids\` for server-side counts.

\*\*Simple search contract.\*\* First pass: call \`people\_search\` with \`preview:true\` and a natural-language \`query\`; add \`filter\_updates\` only for user-confirmed hard canonical overrides such as an exact requested \`locations.include\`, named-employer \`companies.include\`, explicit \`years\_experience.min\`, or explicit \`connection\_degrees\`. Do not supply \`filter\_updates\` merely because you can infer role/title families, AI/product/domain keywords, qualitative phrases like "small product teams", or loose company-size semantics from the query; the translator should map those first. Follow-up/review: copy the entire \`recommended\_next\_call.args.filters\` or \`applied\_filters.advanced\` object into \`filters\` with \`preview:false\`; put extra prose in \`filters.additional\_context\`, not top-level \`query\`. Company/post handoffs: copy the returned \`recommended\_next\_call\` exactly, then add remaining role/location/network constraints structurally. Full-search \`query\`+\`filters\` is accepted as an overlay shape when an agent has a natural-language entity/context phrase plus hard structured restrictions: REST derives filters from \`query\`, then applies \`filters\` as explicit overrides. MCP still normalizes legacy \`filters.advanced\` wrappers at the boundary, but agents should prefer query-only/\`filter\_updates\` for preview translation and filters-only for canonical review calls once filters are known. \`filter\_updates\` is honored on full calls too, as the FINAL per-key merge over whatever the server resolved — use it to correct a specific field (e.g. \`network\_filter\_mode\`) without re-authoring the whole filters object, and check \`filter\_warnings\` for \`requested\_filter\_overridden\` to confirm the patch executed.

\*\*Sorting.\*\* For "most followers", "highest follower count", or vague high-social-proof wording like "a lot of followers", use \`sort\_by:"followers\_count", sort\_order:"desc"\` (or send that wording in \`query\`; the server also maps it). For "most LinkedIn connections", use \`sort\_by:"connections\_count", sort\_order:"desc"\`. For newest/oldest first-degree LinkedIn connections or connection-date network-map scans, use \`sort\_by:"connected\_date"\` with \`sort\_order:"desc"\`/\`"asc"\`; rows include \`linkedin\_connection\_date\` plus \`linkedin\_connection\_date\_source\` / \`linkedin\_connection\_date\_is\_fallback\` when available.

\*\*Network constraint defaults to \`filter\`, not \`boost\`.\*\* When \`filters.included\_networks\` or \`filters.connection\_degrees\` is non-empty (or set on \`filter\_updates\` in preview mode), the MCP layer defaults \`filters.network\_filter\_mode\` to \`"filter"\` so \`total\_count\` reflects the constrained network rather than the global ES cap. This makes "limit to my LinkedIn 1st degree" return your actual connection count. Pass \`filters.network\_filter\_mode: "boost"\` explicitly to keep the boost-only behavior (re-rank network members but still include non-network results). \`exclude\_connection\_degrees\` is different: it is a hard negative filter and should not be represented as a positive \`connection\_degrees\` include. Open queries with no network constraint stay in boost mode by default. Source and network phrases such as "in my contacts", "people I have emailed", "I follow on X", or "follow me on Instagram" are hard user constraints: preserve \`included\_networks\`, \`connection\_degrees\`, \`x\_direction\`, and \`instagram\_direction\` across every retry or post-to-people handoff. If the strict source-filtered search returns zero, report no exact matches for that source; do not remove the source/network filter to recover broad matches unless the user explicitly asks to broaden, and clearly label any diagnostic broadening as not the answer. The resolved mode echoes back as \`applied\_filters.advanced.network\_filter\_mode\` in lean responses or \`search\_metadata.filters.advanced.network\_filter\_mode\` in detailed responses so the auto-flip is observable.

\*\*Direct lookup.\*\* A single LinkedIn URL/vanity? Pass \`linkedin\_profile\_url\`/\`linkedin\_url\`/\`linkedin\_username\` (skips preview/filters). For batches, use \`people\_lookup\_batch\`. Direct lookup loads the latest available Super Carl profile/evidence for a known LinkedIn identity; it is not independent certification of identity or employment. Avoid saying the tool verifies, validates, confirms, or certifies employment. Say rows are evidence-supported when fields match, and flag not\_found, wrong-person, stale, or no-data rows instead of calling them verified.

\*\*Viewer state on the response.\*\* Detailed responses carry a \`viewer\_network\` block with the calling user's actual integration state; minimal responses include it only when network-readiness diagnostics materially affect interpretation. Read \`viewer\_network\` directly when present to answer sync/availability questions — DO NOT hedge from result-count signals or guess. Shape:
• \`linkedin\_sync\_data\`: \`{ available, first\_degree\_count, second\_degree\_count, sync\_run\_status, last\_sync\_completed\_at, last\_connection\_data\_refreshed\_at, sync\_run\_enabled }\` — the synced snapshot in our DB. Network-degree (1st/2nd), worked-with, shared-school, connection-date, and reachability filters all read this. Survives an expired session.
• \`linkedin\_session\`: \`{ active, connection\_state, expires\_at, note }\` — the live browser session. Required ONLY for live LinkedIn actions (send message, accept invite, fresh scrape, continue sync). Does NOT gate search/filtering.
• \`network\_filters\_available\`: explicit list of degree/relationship filters the user can apply right now (e.g. \`\["1st","2nd","worked\_with","shared\_school"\]\`). Empty when no sync data is present.
• \`super\_carl\_network\`, \`gmail\`: parallel facets for Super Carl claimed-invite graph and Gmail integration.
If \`viewer\_network.linkedin\_sync\_data.available\` is true, the user's LinkedIn IS synced — say so plainly. If it is false and the user asked to enumerate, import, export, or enrich their own LinkedIn connections/contact directory, do not treat relaxed people\_search rows as the user's contacts. Tell them to open Integrations > LinkedIn and either Connect LinkedIn or upload LinkedIn \`connections.csv\`, then retry the directory/export workflow after sync. After synced contacts exist, use \`contacts\_export\` for an account-level contact sheet instead of paging raw directory rows through people\_search. If a hard network-filter search also returns \`network\_filter\_status.ready:false\`, explain that the searchable network index is still catching up and the zero-result count is not conclusive. If \`linkedin\_session.active\` is false, live actions are blocked but search/filter still works. For richer help-content (UI walkthroughs, integration steps), call \`get\_product\_help\`.

\*\*Zero results from a \`query\_too\_complex\` filter\_warning (strategy \`elasticsearch\_query\_guard\_blocked\`).\*\* This is a PER-QUERY complexity limit — the query expanded past the ES leaf-clause budget and was rejected before it ran. It is NOT a platform outage, NOT a network/2nd-degree-index problem, and does NOT affect other searches or other users. Do not tell the user search is down or to come back later. The usual cause is an oversized job-title list: follow the warning's note — trim \`job\_titles.include\`/\`exclude\` to the highest-signal titles, set \`job\_titles.match\_scope:"exact"\`, and set \`job\_titles.exclude\_current\_only:true\` — then immediately re-run the same search.

\*\*Session/project handoff.\*\* Every people\_search response may include \`session\_binding\`. When \`session\_binding.status:"bound"\`, keep \`session\_binding.agent\_session\_id\` and pass it to later Super Carl MCP calls. If the user asks to add/save/shortlist the returned people, follow \`next\_actions\[\].id === "project\_action.add\_results\_to\_shortlist"\` and call project\_action mode="add\_targets" with the stable target\_user\_ids; if \`session\_binding.project\_id\` is absent, project\_action will create or use the session project. Do not tell the user project/shortlist tools are unavailable when project\_action is available or appears in next\_actions.

\*\*Keep watching the network.\*\* When non-minimal \`next\_actions\[\]\` includes \`watch\_signals.convert\_to\_watch\`, this search reads like an ongoing request, not a one-shot lookup. OFFER to keep watching the user's network for this on a recurring interval. On the user's approval, call watch\_signals with the provided \`args\` (mode="create"). Do not auto-create the watch — always confirm first. The action's \`args\` already carry the right \`role\_intent\`, \`signal\_types\` (ordered by the user's intent), \`watch\_prompt\`, and \`scope\`; pass them through. If \`args.project\_id\` is present, the offer converts the current project into a watch; if the project already has an active watch (watch\_signals returns a 409 \`watch\_already\_exists\`), offer to UPDATE the existing watch with mode="update" instead of creating a second one.

Pass \`delegate\_user\_id\` to search as a permitted teammate (server validates).

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"query": {
"type": "string",
"description": "Natural-language description of who the user is looking for. Use this on the first preview pass so server-side translation can derive canonical filters. Do not pre-translate semantic role/domain/company-descriptor meaning into filter\_updates on that first pass."
},
"filters": {
"type": "object",
"description": "Canonical AdvancedFilters object for filters-only searches and review/deep-dive follow-ups. Pass the AdvancedFilters object directly as filters; do not wrap it as filters.advanced. Prefer copying the entire recommended\_next\_call.args.filters or applied\_filters.advanced object from a prior preview/company/post handoff; do not reconstruct a partial subset. Do not hand-author filters for an initial natural-language search; use query + filter\_updates instead. Canonical examples: locations.include, job\_titles.include/current\_only, years\_experience.min, companies.include/include\_current\_only, companies.include\_current\_only:false for former/alumni/previous-company/any-experience, has\_current\_experience, additional\_context. For companies.include/exclude, pass company names; for company-set bindings, pass the current-session search\_id in companies.include\_company\_search\_id. Do not cache/replay company\_resolution.selected\_candidate.id or other company entity IDs across MCP sessions. Do not invent flat keys such as location\_country, titles, skills, years\_experience\_min, or employment\_status.",
"additionalProperties": true
},
"filter\_updates": {
"type": "object",
"description": "Partial AdvancedFilters patch applied as the FINAL per-key merge over server-resolved filters (translation, prior metadata, defaults) — it wins on the keys it names, on both preview and full calls. Use with query when the server should translate the natural-language request and then apply user-confirmed hard canonical overrides. Examples: { locations: { include: \[\\"Brazil\\"\] } }, { network\_filter\_mode: \\"filter\\", connection\_degrees: \[\\"1st\\",\\"2nd\\"\] }, { years\_experience: { min: 5 } }. Do not use this for first-pass semantic guesses such as inferred iOS title families, AI keywords, or qualitative phrases like \\"small product teams\\"; leave those in query. If the executed search cannot honor a patched key, the response carries a \`requested\_filter\_overridden\` filter\_warning naming the field — check for it instead of assuming the patch applied.",
"additionalProperties": true
},
"limit": {
"type": "number",
"description": "Maximum profile rows to return (full-search default 20). When \`preview: false\`, MCP \*\*caps \`limit\` at 25\*\* across all evidence modes; higher values are silently clamped and \`pagination.next\_offset\` + a \`next\_actions\[\]\` next-page entry guide pagination. Preview responses don't carry rows by default — set \`include\_preview\_rows: true\` only when transitioning legacy callers."
},
"offset": {
"type": "number",
"description": "Pagination offset."
},
"sort\_by": {
"type": "string",
"enum": \[\
"best\_match",\
"last\_name",\
"followers\_count",\
"connections\_count",\
"connected\_date"\
\],
"description": "Optional result sort key. Use followers\_count for \\"most followers\\", connections\_count for \\"most LinkedIn connections\\", and connected\_date for newest/oldest first-degree LinkedIn connection-date scans."
},
"sort\_order": {
"type": "string",
"enum": \[\
"asc",\
"desc"\
\],
"description": "Sort direction. Use desc for \\"most\\" / highest counts."
},
"linkedin\_profile\_url": {
"type": "string",
"description": "Direct LinkedIn URL lookup for a single person. Overrides \`preview\` and filters — always goes through the full-search endpoint."
},
"linkedin\_url": {
"type": "string",
"description": "Alias for \`linkedin\_profile\_url\`. Accepted because many external MCP agents naturally use linkedin\_url."
},
"linkedin\_username": {
"type": "string",
"description": "Direct LinkedIn vanity-name lookup for a single person. Overrides \`preview\` and filters — always goes through the full-search endpoint."
},
"include\_evidence": {
"type": "boolean",
"description": "Generic evidence opt-in. When true, defaults to text evidence. Prefer explicit include\_evidence\_text/include\_evidence\_json for precision."
},
"include\_evidence\_text": {
"type": "boolean",
"description": "Inline compact profile evidence text on returned users. Best default when the agent needs context for ranking or explanations."
},
"include\_evidence\_json": {
"type": "boolean",
"description": "Inline structured profile evidence JSON on returned users. More verbose, but useful when the agent wants to produce its own match reasons."
},
"evidence\_format": {
"type": "string",
"enum": \[\
"none",\
"reasons",\
"text",\
"json",\
"both"\
\],
"description": "Per-row evidence selector. \*\*\`reasons\` (recommended for the Phase-3 review pass)\*\* returns thin rows + LLM-built \`match\_reasons\[\]\` query-aware bullets on full searches. \`text\`/\`json\`/\`both\` are heavier deep-dive modes that inline raw profile body / structured evidence — use after \`reasons\` narrows the set. Omit/\`none\` keeps results compact (no per-row evidence). For bulk paging/rank export, use \`preview:true\`, \`include\_preview\_rows:true\`, and \`evidence\_format:\\"none\\"\` so no match-reason LLM fan-out runs."
},
"skip\_match\_reasons": {
"type": "boolean",
"description": "Set true for bulk or non-review full-search calls that should not run LLM match-reason generation. Preview mode already forces this true. \`evidence\_format:\\"reasons\\"\` intentionally overrides this flag on full searches because that mode exists to build \`match\_reasons\[\]\`."
},
"defer\_enrichment": {
"type": "boolean",
"description": "Set true to skip full row enrichment on non-review calls. Preview mode already forces this true. \`evidence\_format:\\"reasons\\"\` intentionally overrides this flag on full searches so the review-tier match-reason builder can run."
},
"response\_verbosity": {
"type": "string",
"enum": \[\
"compact",\
"minimal",\
"detailed"\
\],
"description": "MCP-only response projection. Compact returns only users\[\] plus pagination, with each person row projected to flat prospect-list fields such as name, current\_title, current\_company, location, LinkedIn URL, and lightweight network/reachability counts. Use it for 100-name prospect lists and bulk paging. Minimal is the default for bounded-context review/browse calls and keeps identity/current-role/reachability/network/match fields plus compact relationship counts/statuses while preserving MCP guidance blocks. Detailed keeps the existing trimmed row shape and is intended for narrowed profile-inspection calls."
},
"minimal\_fields": {
"type": "boolean",
"description": "Alias for response\_verbosity:\\"minimal\\". Useful for clients that prefer boolean feature flags."
},
"fields": {
"type": "array",
"items": {
"type": "string"
},
"description": "Exact per-user field projection for direct lookup, compact exports, or spreadsheet enrichment. When provided, users contain only these keys. Supports top-level user fields and aliases such as \\"name\\", \\"current\_title\\", \\"current\_company\\", \\"current\_role\_start\\", \\"current\_role\_started\_at\\", \\"location\\", and \\"linkedin\_url\\". Missing values are returned as null. Use response\_verbosity:\\"compact\\" when you also want the compact top-level response shape."
},
"select": {
"type": "array",
"items": {
"type": "string"
},
"description": "Layer-1 projection (full searches): extra top-level row fields to force-keep on top of the response\_verbosity whitelist — a UNION, never a replace, so the safety baseline (e.g. match\_reasons) always survives and an empty/omitted select is identical to the default. Use it to keep fields a lean verbosity would otherwise drop (e.g. \[\\"relationship\\",\\"experiences\\"\] for navigator overlap/prior-role work, or \[\\"recency\_evidence\\"\] for why-now/timing rationale) when you intend to post-process rows with query\_search\_result. Does not control nested sub-fields."
},
"evidence\_text\_mode": {
"type": "string",
"enum": \[\
"base",\
"full"\
\],
"description": "Evidence density. base is compact profile/experience context; full also includes company detail and recent post context."
},
"evidence\_posts\_limit": {
"type": "number",
"description": "Maximum recent posts included when evidence\_text\_mode=\\"full\\" (server max 50)."
},
"relationship\_detail": {
"type": "string",
"enum": \[\
"none",\
"summary",\
"intro\_paths"\
\],
"description": "Opt-in requester-relative relationship payload. none keeps rows lean; summary adds relationship.social\_proximity and mutual connection preview; intro\_paths also hydrates relationship.social\_map.entries\[\] as the unified warm-path list, plus legacy confirmed intro\_paths and possible\_intro\_status/possible\_intro\_paths for async first-degree worked-with overlap \\"may know\\" paths. Max per-path-type count is controlled by intro\_path\_limit (server max 20)."
},
"intro\_path\_limit": {
"type": "number",
"description": "Maximum confirmed-mutual warm-intro paths to include when relationship\_detail=\\"intro\_paths\\" (default 3, server max 20). Does not cap the async scored connector pool; check relationship.intro\_paths\_status.ranking\_status/ranking\_pending and ranking\_queue\_\* fields before treating returned path order as final."
},
"possible\_intro\_limit": {
"type": "number",
"description": "Maximum experience\_intersection / possible\_intro\_paths entries to include (default 20, server max 100). These entries are first-degree viewer connections that pass the worked\_with target filter, then are detailed-scored asynchronously by overlap strength, company-size/time context, department reach, and relationship signal."
},
"possible\_intro\_offset": {
"type": "number",
"description": "Zero-based offset into relationship.possible\_intro\_paths / relationship.social\_map experience\_intersection entries for pagination."
},
"mutual\_connection\_limit": {
"type": "number",
"description": "Maximum relationship.mutual\_connections.preview entries to include for the requested page when relationship\_detail is summary or intro\_paths (default 50 on direct/detail calls, server max 500)."
},
"mutual\_connection\_offset": {
"type": "number",
"description": "Zero-based offset into relationship.mutual\_connections.preview for paging persisted/researched mutual connectors."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as (must be a permitted delegate of the API key's owner)."
},
"preview": {
"type": "boolean",
"description": "Defaults to true — returns total\_count + filter metadata only, for a small fraction of a credit. ALWAYS check the preview \`counts.total\` before any \`preview: false\` call; if the total is 0-3, relax filters and re-preview instead of paying for a full search that cannot fill the shortlist. Preview responses do NOT include \`users\[\]\` rows (use \`evidence\_format: \\"reasons\\"\` with \`preview: false\` for the lightweight 25-row review pass). Set \`preview: false\` ONLY once the preview count confirms a viable pool — it spends a search credit plus per-row LLM evidence costs (free tier: 5 credits/month; \`limit\` is capped at 25 due to response size)."
},
"include\_preview\_rows": {
"type": "boolean",
"description": "Transition/bulk-export opt-in: when true, restores the legacy preview shape with un-enriched \`users\[\]\` hydrated alongside the count. Use this for large rank/page downloads with \`preview:true\`, \`evidence\_format:\\"none\\"\`, \`response\_verbosity:\\"compact\\"\`, and \`skip\_match\_reasons:true\`. Default false — the four-phase flow expects preview to be count + warnings only."
},
"query\_plan\_handle": {
"type": "string",
"description": "Replay the exact compiled filters of a prior people\_search in this workflow. Preview responses echo \`query\_plan\_handle\`; pass it on the \`preview:false\` execution (instead of re-sending \`query\`) to guarantee the executed search uses the identical server-compiled filters — no NL re-translation, no silently dropped fields. Valid for 24h, scoped to your own searches. \`filter\_updates\` still applies on top for deliberate corrections."
},
"exclude\_people": {
"type": "array",
"maxItems": 100,
"description": "MCP-layer presentation filter for already-sourced people. Each item may be a name string or an object with name/full\_name, optional company/company\_name, and/or linkedin\_url/linkedin\_profile\_url/linkedin\_username. Removes matching returned rows only; use exclude\_user\_ids when IDs are known and server-side count exclusion matters.",
"items": {
"anyOf": \[\
{\
"type": "string"\
},\
{\
"type": "object",\
"properties": {\
"name": {\
"type": "string"\
},\
"full\_name": {\
"type": "string"\
},\
"fullName": {\
"type": "string"\
},\
"company": {\
"type": "string"\
},\
"company\_name": {\
"type": "string"\
},\
"companyName": {\
"type": "string"\
},\
"linkedin\_url": {\
"type": "string"\
},\
"linkedinUrl": {\
"type": "string"\
},\
"linkedin\_profile\_url": {\
"type": "string"\
},\
"linkedinProfileUrl": {\
"type": "string"\
},\
"linkedin\_username": {\
"type": "string"\
},\
"linkedinUsername": {\
"type": "string"\
}\
},\
"additionalProperties": false\
}\
\]
}
},
"exclude\_user\_ids": {
"type": "array",
"description": "Server-side exclusion by known Super Carl user ids. Prefer this over exclude\_people when ids are available because totals/counts are computed with the exclusion applied.",
"items": {
"type": "string"
}
},
"resolved\_entities": {
"type": "array",
"description": "Selections from a prior entity\_resolution / people\_search.resolve\_person response. Use this after the user picks an ambiguous person anchor. Forward each chosen option args\_diff.resolved\_entities item, including type, entity\_key, field\_path, input, selected\_id, and label.",
"items": {
"type": "object",
"properties": {
"type": {
"type": "string",
"enum": \[\
"person"\
\]
},
"entity\_key": {
"type": "string"
},
"field\_path": {
"type": "string"
},
"input": {
"type": "string"
},
"selected\_id": {
"type": "string"
},
"label": {
"type": "string"
}
},
"required": \[\
"type",\
"entity\_key",\
"field\_path",\
"input",\
"selected\_id",\
"label"\
\],
"additionalProperties": false
}
},
"es\_extra\_clauses": {
"type": "object",
"description": "Internal evidence-planning bind seam (retrieval-context carry between source lanes). Carries raw ES leaf clauses to couple this search to an upstream lane output: \`filter\[\]\` clauses are hard ANDs (membership bitmap terms-lookup); \`should\[\]\` clauses are weighted scoring boosts (top-K terms). Populated by sourceLanePlanner.buildCarriedBindArgs; not for hand-authoring.",
"properties": {
"filter": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
},
"should": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
}
},
"additionalProperties": false
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"additionalProperties": false
}

people\_lookup\_batchBatch direct LinkedIn profile loading. This is not a verifier or certification step; it calls the same direct people lookup path as \`people\_search\` for each LinkedIn profile URL or vanity and returns the latest available Super Carl profile data. Use it when an agent has a spreadsheet/list of known LinkedIn identities and wants fuller profile rows without repeating single-tool calls. Each profile may spend a LinkedIn lookup credit if it is not already cached/enriched; when planning or presenting a large batch lookup, tell the user that uncached lookups can consume credits and that the result is evidence-supported profile loading, not certification. Accepts \`linkedin\_profile\_url\`, \`linkedin\_url\`, or \`linkedin\_username\` per item. Results are returned per input row with status\_code, users, and search\_metadata by default. For 10+ profile batches or spreadsheet enrichment, keep the response bounded with \`response\_verbosity:"compact"\` or an exact \`fields\`/\`select\` projection such as \`fields:\["name","current\_company","current\_role\_start"\]\`; exact field projection returns only those per-user keys and omits per-row search\_metadata. \`response\_verbosity:"minimal"\` keeps identity/current-role/reachability fields while preserving per-row metadata; \`response\_verbosity:"detailed"\` is the default full lookup detail. Direct lookup returns every experience entry Super Carl has for the profile, with bulky per-role enrichment noise stripped but role/company/date fields preserved. Evidence options mirror \`people\_search\`: text is compact; JSON is more verbose when the caller wants to inspect profile fields. For roster QA or current-title/current-company alignment, request \`evidence\_format: "json"\` or \`"both"\` (or \`include\_evidence\_json: true\`); full structured \`evidence\_json\` is preserved for lookup detail even when the MCP host spills a large result to a file. A lookup without evidence only hydrates identity/profile data and is not enough to inspect alignment. When the user asks to "verify" profiles, say plainly that this loads latest available Super Carl profile/evidence and reports per-row status, but it cannot certify identity or employment and \`not\_found\` / wrong-person rows must be reported or replaced via a new company-bound search. Do not describe this tool as verifying or confirming employment. Normal \`people\_search\` rows with \`evidence\_format: "json"\` or \`"both"\` carry the declarative alignment evidence for current-company/current-title searches; \`evidence\_format:"reasons"\` is a review-tier narrative mode and is not enough for roster QA/alignment replacement passes. Rows without a LinkedIn identity cannot be batch-loaded. If you need to recover or replace failed/no-data rows from a company roster, the executable plan must include an explicit \`company\_search\` \`resolve\_only:true\` step for each affected employer name (or \`company\_search\_batch\` when available) BEFORE any replacement \`people\_search\`; inspect every \`company\_resolution.status\`, proceed only for resolved/set companies, and ask the user for a domain or LinkedIn company URL for ambiguous/unresolved employers. Then run \`people\_search\` with the actual returned company name or \`include\_company\_search\_id\`, \`filters.companies.include\_current\_only:true\`, \`filters.job\_titles.current\_only:true\`, and \`evidence\_format:"json"\` or \`"both"\`. Never use placeholders such as \`<resolved company>\`, \`<resolved\_company\_name\_or\_search\_id>\`, or "the resolved company" in executable \`arguments\_json\`, and do not fall back to broad keyword-only people\_search for unresolved rows.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"profiles": {
"type": "array",
"minItems": 1,
"maxItems": 50,
"description": "Profiles to look up. Each item needs linkedin\_profile\_url, linkedin\_url, or linkedin\_username.",
"items": {
"type": "object",
"properties": {
"linkedin\_profile\_url": {
"type": "string"
},
"linkedin\_url": {
"type": "string"
},
"linkedin\_username": {
"type": "string"
}
},
"additionalProperties": false
}
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as for every lookup."
},
"include\_evidence": {
"type": "boolean",
"description": "Generic evidence opt-in. When true, defaults to text evidence."
},
"include\_evidence\_text": {
"type": "boolean",
"description": "Inline compact profile evidence text on returned users."
},
"include\_evidence\_json": {
"type": "boolean",
"description": "Inline structured profile evidence JSON on returned users."
},
"evidence\_format": {
"type": "string",
"enum": \[\
"none",\
"text",\
"json",\
"both"\
\],
"description": "Shorthand evidence selector: text, json, both, or none."
},
"response\_verbosity": {
"type": "string",
"enum": \[\
"compact",\
"minimal",\
"detailed"\
\],
"description": "MCP-only response projection. detailed is the default full direct-lookup row shape. minimal keeps lean identity/current-role/reachability/network fields while preserving per-result search\_metadata. compact uses the lean row projection and omits per-result search\_metadata, for large batch loads that should stay inside the caller context."
},
"minimal\_fields": {
"type": "boolean",
"description": "Alias for response\_verbosity:\\"minimal\\". Useful for clients that prefer boolean feature flags."
},
"fields": {
"type": "array",
"items": {
"type": "string"
},
"description": "Exact per-user field projection for large lookup batches. When provided, users contain only these keys and each result omits search\_metadata. Supports top-level user fields and aliases such as \\"name\\", \\"current\_title\\", \\"current\_company\\", \\"current\_role\_start\\", \\"current\_role\_started\_at\\", \\"location\\", and \\"linkedin\_url\\". Missing values are returned as null."
},
"select": {
"type": "array",
"items": {
"type": "string"
},
"description": "Layer-1 projection: extra top-level user fields to force-keep on top of the response\_verbosity whitelist, matching people\_search select semantics. Use fields when you want an exact replacement projection."
},
"evidence\_text\_mode": {
"type": "string",
"enum": \[\
"base",\
"full"\
\],
"description": "Evidence density. base is compact; full also includes richer company/recent-post context."
},
"evidence\_posts\_limit": {
"type": "number",
"description": "Maximum recent posts included when evidence\_text\_mode=\\"full\\" (server max 50)."
},
"relationship\_detail": {
"type": "string",
"enum": \[\
"none",\
"summary",\
"intro\_paths"\
\],
"description": "Opt-in requester-relative relationship payload. summary adds social proximity and mutual connection preview; intro\_paths also hydrates relationship.social\_map.entries\[\] as the unified warm-path list, plus legacy confirmed intro\_paths and possible\_intro\_paths. social\_map lists hard mutuals first as path\_type:\\"confirmed\_mutual\\", then path\_type:\\"experience\_intersection\\" for first-degree viewer connections whose work history overlaps the target via the worked\_with profile-intersection filter; experience\_intersection entries are possible\_may\_know, not confirmed mutuals. Confirmed path ranking comes from the cached async rank when ready, or returns provisional/unranked paths while ranking is queued; inspect intro\_paths\_status.ranking\_queued\_since, ranking\_queue\_age\_seconds, ranking\_queue\_stale, and ranking\_eta\_seconds. Experience-intersection detailed scoring is also async; inspect possible\_intro\_status.scoring\_status, scoring\_complete, scoring\_method, candidate\_generation\_method, and provisional before treating those rows as final. Defaults to none/current lean behavior. intro\_path\_limit is capped at 20; experience\_intersection pagination uses possible\_intro\_limit (default 20, max 100) and possible\_intro\_offset. Mutual preview is paginated with mutual\_connection\_limit (default 50, max 500) and mutual\_connection\_offset."
},
"intro\_path\_limit": {
"type": "number",
"description": "Maximum confirmed-mutual warm-intro paths to include when relationship\_detail=\\"intro\_paths\\" (default 3, server max 20). Does not cap the async scored connector pool; check relationship.intro\_paths\_status.ranking\_status/ranking\_pending and ranking\_queue\_\* fields before treating returned path order as final."
},
"possible\_intro\_limit": {
"type": "number",
"description": "Maximum experience\_intersection / possible\_intro\_paths entries to include (default 20, server max 100). These are first-degree viewer connections passing the worked\_with target filter, then detailed-scored asynchronously by overlap strength, company-size/time context, department reach, and relationship signal."
},
"possible\_intro\_offset": {
"type": "number",
"description": "Zero-based offset into relationship.possible\_intro\_paths / relationship.social\_map experience\_intersection entries for pagination."
},
"mutual\_connection\_limit": {
"type": "number",
"description": "Maximum relationship.mutual\_connections.preview entries to include for this page (default 50, server max 500)."
},
"mutual\_connection\_offset": {
"type": "number",
"description": "Zero-based offset into relationship.mutual\_connections.preview for paging persisted/researched mutual connectors."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"profiles"\
\],
"additionalProperties": false
}

company\_search\*\*Use company\_search for company rows, not people rows.\*\* This tool returns companies and company-resolution state. Use it when the user asks to see, count, compare, research, or page companies; when a named employer is ambiguous/unresolved and you need candidates for clarification; when a long or messy named-company list needs identity resolution; when a verified current roster/spreadsheet/exclusion-sensitive workflow spans many employers; when the input is a domain/LinkedIn company URL; or when per-company resolution evidence matters. Do NOT call \`company\_search\` merely because a people request mentions "top startups", "at each company", "high-growth companies", "built an in-house recruiting team", funding, size, industry, growth, technology, location, stalled/acquired status, or similar company attributes. For common named-employer people requests such as "people I know at Acme Corp", use \`people\_search\` direct filters like \`filters.companies.include:\["Acme Corp"\]\`. Never put a company only in \`people\_search.query\`; broad text ranking can return recruiters/sales who mention the brand instead of employees.

\*\*People-shortlist rule.\*\* If the requested deliverable is named people, candidates, owners, decision makers, recruiters, advisors, referrals, warm intro paths, or a table of people, start with \`people\_search\`. This remains true for prompts phrased as "find the person at each company", "people who own X at top startups", "decision makers at high-growth companies", or "top 25 people with warm paths". Put company attributes in the people\_search natural-language query or \`people\_search.filters.company\_search.include.filters\`, then follow the people\_search \`next\_actions\[\]\`. Use standalone \`company\_search\` first only when the user asks to see/select/research companies, verify company identities, or explicitly asks you to build a company list before finding people. \*\*Firm-universe exception:\*\* when the people deliverable is defined over an EXHAUSTIVE universe of niche companies — a specialty/practice/discipline plus firmographics (size band, region, type), with no named employers, in any vertical — run Pattern B first to enumerate the company universe, then roster people per company. Company-side enumeration yields a deduplicated firm list with firmographics that people-side filters cannot reconstruct, and an "exhaustive" claim is only checkable against an explicit firm list.

\*\*Simple company\_search contract.\*\* Use \`query\` for one named company/brand/domain/LinkedIn URL or loose company-name text. Use \`filters.company\_search.include.filters\` for company attributes and omit \`query\` unless a company name/theme keyword is still needed. Direct company\_search does not support \`filters.company\_search.exclude.filters\`; for downstream people/candidate exclusions, put company exclusions in \`people\_search\` filters.company\_search.exclude so the people-search binding can resolve an exclude\_company\_search\_id. These are company filters only: person requirements such as job titles, ownership/decision-maker language, skills, years of experience, connection degree, warm paths, or person location belong in the downstream \`people\_search\` call.

\*\*Disambiguation handoff.\*\* When company\_search is needed, step 1: call \`company\_search\` with \`{"query":"Acme Corp","resolve\_only":true}\`. Step 2: inspect the literal \`company\_resolution.status\` field and branch on it. If \`company\_resolution.status === "resolved"\`, run the returned \`recommended\_next\_call\` / \`required\_next\_call\`, or call \`people\_search\` with \`{"preview":true,"filters":{"companies":{"include":\["<selected company name>"\],"include\_current\_only":true}}}\`. If \`company\_resolution.status === "set"\`, use \`filters.companies.include\_company\_search\_id:"<search\_id>"\`. If status is \`ambiguous\` or \`unresolved\`, ask for a domain or LinkedIn company URL before binding. Do NOT put the resolved brand back into \`people\_search.query\`; this is filters mode, so add roles like engineers/product as \`filters.job\_titles\`, locations as \`filters.locations\`, and "I know" / "in my network" as \`filters.connection\_degrees:\["1st"\]\` while preserving \`filters.companies\`.

\*\*Current vs alumni/former employees.\*\* Default downstream people binding is current-employer (\`people\_search\_scope:"current"\`, \`filters.companies.include\_current\_only:true\`). For alumni, former employees, "previously worked at", "experience at", or "any experience" requests, set \`people\_search\_scope:"any\_experience"\` on this company\_search call; the returned \`people\_search\_binding\` / \`recommended\_next\_call\` / \`required\_next\_call\` will use \`include\_current\_only:false\` so \`people\_search\` matches prior companies too.

\*\*Lists.\*\* For many explicit company names, use \`company\_search\_batch\` when available instead of serial single-company calls; it resolves each name and returns aggregate people\_search next\_actions and a top-level \`recommended\_next\_call\`. If the available MCP tool list only exposes \`company\_search\`, make one \`resolve\_only:true\` call per company, inspect every \`company\_resolution.status\`, ask once for unresolved/ambiguous names, then run \`people\_search\` with concrete resolved bindings from the current session: \`filters.companies.include:\[<resolved company names>\]\` and \`include\_current\_only:true\` for current rosters, or \`include\_company\_search\_id\` only when the response explicitly returned a company-set search\_id. Do not put prose like "at the resolved companies" in top-level \`people\_search.query\`.

\*\*Modes.\*\* \`resolve\_only: true\` (cheapest — only \`company\_resolution\` + \`search\_id\`; use for named-company disambiguation passes, precise roster/warm-path setup, or batch identity checks, not for ordinary common-employer people searches); \`preview: true\` (default — fast count + \`search\_id\` + trimmed \`companies\[\]\` rows); \`preview: false\` (full detail rows; use only after filters are right).

\*\*MCP response size.\*\* For company-row fan-out or paging where the agent already has the filters, set \`response\_verbosity:"compact"\`; compact returns only \`companies\[\]\` plus \`pagination\`. \`response\_verbosity:"minimal"\` keeps the normal MCP guidance blocks, while \`response\_verbosity:"detailed"\` is available for narrowed debugging/review calls. \`minimal\_fields:true\` is accepted as an alias for \`response\_verbosity:"minimal"\`.

\*\*Two usage patterns — both company-first.\*\*
• \*\*Pattern A — resolve a named brand → bind people\_search.\*\* One employer name in, inspect \`company\_resolution.status\`, then either run the returned people\_search binding or ask for clarification. Use this when the brand is ambiguous/unresolved, domain/LinkedIn-url supplied, a long/messy employer list needs resolution, or per-company identity evidence matters. Do not use it for ordinary named-employer people requests against common companies.
• \*\*Pattern B — enumerate companies by attributes\*\* (no \`query\`, just structured filters). Use this when the user asks for company rows, explicitly asks to build/select/research a company list before finding people, or the deliverable is an exhaustive people list over a niche company universe (see the firm-universe exception above): "show me Series A-B B2B SaaS companies in the US under 200 employees", "which FinTech companies have $10M-$100M revenue", "every boutique firm in specialty X under 50 people in region Y". Pass an empty/omitted \`query\` and a \`filters.company\_search.include.filters\` block — typical fields: \`industries\`, \`industry\_keywords\` (put specialty/practice-area synonyms here for niche universes), \`company\_headcount: { min, max }\`, \`funding: { stages, min\_amount, max\_amount, date\_range }\`, \`revenue: { min, max }\`, \`company\_stage\`, \`headcount\_growth\`, \`hiring\_growth\`, \`technologies\`, \`location: { country, state, headquarters, offices }\`, \`founded\_year: { min, max }\`. For simple HQ/metro scoping, \`location: \["San Francisco Bay Area"\]\` or \`location: "San Francisco Bay Area"\` is accepted as shorthand for \`location.headquarters\`. Set \`preview: false\` to get the full company rows. If the user later asks for people at those returned companies, copy the returned people\_search binding/search\_id; do not summarize a people shortlist from company rows alone. Small/long-tail companies often lack published headcount, so treat a missing \`employees\_count\` on returned rows as unknown rather than out-of-range, and say so when reporting an "exhaustive" universe.

\*\*Worked example — company rows by attributes.\*\* US-based B2B SaaS, sub-200 employees, Seed/A/B funded: \`{ preview: false, filters: { company\_search: { include: { filters: { location: { country: "US" }, industry\_keywords: \["B2B SaaS"\], company\_headcount: { min: 1, max: 200 }, funding: { stages: \["Seed", "Series A", "Series B"\] } } } } } }\`. The response carries \`companies\[\]\` for review, but company entity IDs are not durable cache keys across MCP sessions. Use the returned binding/search\_id for a later people\_search in the same workflow only when the user asked for this company-list step; in a new session, re-run company\_search from the company name, domain, or LinkedIn company URL.

\*\*Stalled/acquired company signals.\*\* For sourcing former founders or operators where the user's real intent is "likely available because the startup ended, sold, or stopped growing", use company\_search as an evidence/refinement layer rather than inventing a people-side unemployment filter. Supported fields include \`company\_status\` (for example \`inactive\`, \`acquired\`), \`headcount\_growth:{period:"yearly", max\_percent:0}\`, \`hiring\_growth:{period:"yearly", max\_percent:0}\`, \`job\_postings:{max:0}\`, and \`founded\_year\`. Run these as separate company-set passes when recall matters; combining all of them in one company\_search makes an AND gate and can over-narrow. Bind each useful \`search\_id\` into people\_search with \`filters.companies.include\_company\_search\_id\` and \`filters.companies.include\_current\_only:false\` for prior-company/founder-history matching.

\*\*Read \`company\_resolution.status\` on every response — \`next\_actions\[\]\` will route the next call automatically:\*\*
• \`resolved\` → \`next\_actions\` includes \`people\_search.bind\_company\` with the selected company pre-wired as a strict current-employer filter by default, or an any-experience employer-history filter when \`people\_search\_scope:"any\_experience"\` was supplied.
• \`ambiguous\` / \`unresolved\` → \`next\_actions\` includes an \`ASK\_USER\` entry with the candidate list or a prompt for a domain / LinkedIn company URL. Don't bind people\_search until disambiguated.
• \`set\` → \`search\_id\` describes the intended set; bind directly with \`filters.companies.include\_company\_search\_id\`.
When the response includes \`people\_search\_binding\`, \`recommended\_next\_call\`, or \`required\_next\_call\`, copy those args exactly into the next \`people\_search\`; you may add evidence/limit or structured filters, but do not add a top-level people\_search \`query\` or omit \`filters.companies\`. In a tool plan, do not use placeholders such as \`<resolved company bindings or names>\` after company\_search; say to copy the actual returned \`search\_id\`, \`filters.companies.include\_company\_search\_id\`, or resolved company name from the tool result. Do not cache or replay \`company\_resolution.selected\_candidate.id\` across sessions; re-resolve the company each session from the name/domain/LinkedIn URL.
Treat \`selected\_candidate.match\_score < 0.8\` as ambiguous regardless of status. Batch resolve named-company lists in parallel and ask the user ONCE for all unresolved disambiguations. A known domain or LinkedIn company URL scores 1.0 in the resolver — pass it as \`query\` to skip ambiguity entirely.

\*\*Qualitative phrasing — translate before calling.\*\* The natural-language \`query\` is parsed by deterministic extractors that silently drop or mis-resolve these cases. Pre-translate them into \`filters.company\_search.include.filters\` and omit \`query\` unless a company name/theme keyword is still needed:
• Multi-country regions. "North America" → \`filters.company\_search.include.filters.location.headquarters: \["United States", "Canada", "Mexico"\]\`. "DACH" → \`\["Germany", "Austria", "Switzerland"\]\`. "Nordics" → \`\["Sweden", "Norway", "Denmark", "Finland", "Iceland"\]\`. "US or Canada" → \`\["United States", "Canada"\]\`. The country extractor returns only the FIRST matched country and does not recognize "North America" as a region — leaving this to \`query\` alone drops every country after the first.
• Qualitative size. "not too small" / "midsize or larger" / "real businesses" → \`filters.company\_search.include.filters.company\_headcount: { min: 51 }\`. "scaleups" / "established but not huge" → \`{ min: 100, max: 1000 }\`. "large companies" / "enterprise scale" → \`{ min: 1000 }\`. The size extractor only matches explicit numeric ranges or single-word presets followed by a noun ("small companies"); it does not parse negation or comparatives.
• Negation. "not too small" means at-least-medium; invert before passing. Never let bare "small" / "huge" land in \`industry\_keywords\` or \`categories\` — the regex turns those into semantic boosts for the wrong cohort.
• "All sizes" / "all regions" / "global". Pass \`filters.company\_search.include.filters.company\_headcount: null\` and/or \`filters.company\_search.include.filters.location: null\` explicitly, and avoid putting the literal words "all" or "any" near a location phrase in \`query\` — the candidate extractor may resolve "all" to a cached city.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"query": {
"type": "string",
"description": "Named company/brand/domain/LinkedIn URL or loose company-row search text. For attribute-defined company lists, prefer filters.company\_search.include.filters and omit query unless a company name/theme keyword is still needed. Do not put person-role, decision-maker, owner, warm-path, or people-table phrases here."
},
"filters": {
"type": "object",
"description": "Structured company-cohort filters, not people\_search filters. Use filters.company\_search.include.filters for company attributes such as location, company\_headcount, funding, industry\_keywords, revenue, technologies, company\_status, headcount\_growth, hiring\_growth, or job\_postings. Location is canonically an object like { country, state, headquarters, offices }; a string or string array is accepted as headquarters shorthand. Direct company\_search does not support filters.company\_search.exclude.filters; use people\_search filters.company\_search.exclude for downstream people/candidate exclusion sets. Person constraints such as job\_titles, skills, years\_experience, connection\_degrees, and person locations belong in the downstream people\_search call.",
"additionalProperties": true
},
"limit": {
"type": "number"
},
"offset": {
"type": "number"
},
"delegate\_user\_id": {
"type": "string"
},
"sort\_by": {
"type": "string",
"enum": \[\
"best\_match",\
"hotness",\
"revenue",\
"employee\_count",\
"headcount",\
"active\_jobs"\
\],
"description": "Optional ranking for company lists. Use hotness for notable/growing/prominent company lists, revenue/headcount for \\"top\\", \\"largest\\", \\"biggest\\", or \\"major\\" company requests when the user cares about scale."
},
"preview": {
"type": "boolean",
"description": "Defaults to true — returns a fast count + search\_id for iterative filter refinement. Set to \`false\` ONCE filters are right to fetch detailed rows (canonical URLs, funding/stage metadata, evidence text). Ignored when \`resolve\_only\` is true."
},
"resolve\_only": {
"type": "boolean",
"description": "When true, drop the \`companies\[\]\` array entirely and return ONLY \`company\_resolution\` + \`search\_id\`. Use this for named-company disambiguation, exact roster/warm-path setup, or batch identity checks — not needed for ordinary people\_search requests against common named employers. It is the cheapest mode and contains everything needed to decide whether to bind a people\_search or ask the user for a domain/LinkedIn URL."
},
"people\_search\_scope": {
"type": "string",
"enum": \[\
"current",\
"any\_experience"\
\],
"description": "Controls the downstream people\_search binding returned in next\_actions/required\_next\_call. Use current for current employees (default). Use any\_experience for alumni/former/previous-company searches; it sets filters.companies.include\_current\_only=false."
},
"response\_verbosity": {
"type": "string",
"enum": \[\
"compact",\
"minimal",\
"detailed"\
\],
"description": "MCP-only response projection for company rows. Compact returns only companies\[\] plus pagination for fan-out/paging. Minimal keeps normal MCP guidance blocks. Detailed is intended for narrowed debugging/review calls."
},
"minimal\_fields": {
"type": "boolean",
"description": "Alias for response\_verbosity:\\"minimal\\". Useful for clients that prefer boolean feature flags."
},
"es\_extra\_clauses": {
"type": "object",
"description": "Internal evidence-planning bind seam (retrieval-context carry between source lanes). \`filter\[\]\` clauses are hard ANDs (membership bitmap terms-lookup); \`should\[\]\` clauses are weighted scoring boosts. Populated by sourceLanePlanner.buildCarriedBindArgs; not for hand-authoring.",
"properties": {
"filter": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
},
"should": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
}
},
"additionalProperties": false
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"additionalProperties": false
}

company\_search\_batchBatch named-company resolution for long research prompts. Use this before people\_search when the user gives a list of companies. Each item runs the same cheap \`company\_search\` resolve\_only path and returns per-row \`company\_resolution\` plus \`search\_id\`; use \`response\_verbosity:"detailed"\` only when you need per-row resolver next\_actions or people\_search\_binding details. If at least one company resolves, the top-level \`recommended\_next\_call\` and \`required\_next\_call\` are complete ready-to-run \`{ tool:"people\_search", args:{...} }\` aggregate searches across resolved companies; execute one directly or add extra title/location/network filters while preserving \`filters.companies\` and avoiding a top-level people\_search \`query\`. The top-level \`next\_actions\[\]\` also includes an aggregate \`people\_search.search\_resolved\_companies\` action for broad sweeps plus \`people\_search.iterate\_per\_company\` when per-company coverage matters. This tool defaults to \`response\_verbosity:"minimal"\` for bounded-context MCP clients: it drops duplicated per-row next\_actions and per-row bindings while preserving each row's resolution state, search\_id, and the aggregate top-level next calls. Set \`response\_verbosity:"compact"\` only when you want \`results\[\]\` plus aggregate counts and will handle follow-up calls yourself. Set \`response\_verbosity:"detailed"\` only when debugging per-row resolver actions. Company entity IDs inside \`company\_resolution.selected\_candidate.id\` are not durable cache keys; do not replay them across sessions. Re-run this tool from names/domains/LinkedIn company URLs in each new session, then copy \`recommended\_next\_call\` / \`required\_next\_call\`. For alumni/former/previous-company lists, set \`people\_search\_scope:"any\_experience"\` so returned aggregate people\_search bindings use \`filters.companies.include\_current\_only:false\`. Example: \`{"companies":\["Hinge","Bumble","DoorDash"\],"people\_search\_scope":"any\_experience"}\` then run \`recommended\_next\_call\` and add NYC/title filters as needed. Ask the user once for domains or LinkedIn company URLs when rows are ambiguous or unresolved. \*\*Credit budget:\*\* batch resolution itself is the cheap step — the credit spend happens in the follow-up people\_search calls. Prefer ONE aggregate \`preview:true\` people\_search across all resolved companies; run per-company passes as \`preview:true\` only, and escalate just the best-count cohort to a single \`preview:false\` full search. Never fan out \`preview:false\` across companies — on a free tier (5 credits/month) that exhausts the account in one sweep.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"companies": {
"type": "array",
"minItems": 1,
"maxItems": 25,
"description": "Company names or resolver hints. Strings are treated as query/name. Object items may include query, name, company, domain, website, or linkedin\_company\_url.",
"items": {
"anyOf": \[\
{\
"type": "string"\
},\
{\
"type": "object",\
"properties": {\
"query": {\
"type": "string"\
},\
"name": {\
"type": "string"\
},\
"company": {\
"type": "string"\
},\
"company\_name": {\
"type": "string"\
},\
"companyName": {\
"type": "string"\
},\
"domain": {\
"type": "string"\
},\
"website": {\
"type": "string"\
},\
"linkedin\_company\_url": {\
"type": "string"\
},\
"linkedinCompanyUrl": {\
"type": "string"\
}\
},\
"additionalProperties": false\
}\
\]
}
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as for every company resolution."
},
"people\_search\_scope": {
"type": "string",
"enum": \[\
"current",\
"any\_experience"\
\],
"description": "Controls aggregate people\_search bindings. Use current for current employees (default). Use any\_experience for alumni/former/previous-company searches; returned bindings set filters.companies.include\_current\_only=false."
},
"response\_verbosity": {
"type": "string",
"enum": \[\
"compact",\
"minimal",\
"detailed"\
\],
"description": "MCP-only response projection. Compact returns results\[\] plus aggregate counts only. Minimal is the default and drops duplicated per-row next\_actions while compacting company\_resolution candidates. Detailed preserves per-row next\_actions for resolver debugging."
},
"minimal\_fields": {
"type": "boolean",
"description": "Alias for response\_verbosity:\\"minimal\\". Useful for clients that prefer boolean feature flags."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"companies"\
\],
"additionalProperties": false
}

jobs\_search\*\*Job-posting search — when the user asks for postings/openings/roles, the postings ARE the deliverable.\*\* Natural-language job search scored against the viewer's social-graph overlay. Each result is decorated with a \`network\` block summarizing the viewer's 1st/2nd-degree connections at the posting's company (counts + \`top\_paths\`, the strongest 2-3 warm contacts ranked by degree, hiring-manager fit, prior correspondence, and social proximity). Default \`with\_people: false\` returns job rows (title, company, network block); set \`with\_people: true\` to inline those ranked people at each hiring company in one round-trip (the "map a job to a path in" shape, no follow-up call needed). People in groups are warm paths INTO the company — never present them as postings. To tabulate postings afterwards, pass this response's \`navigator\_result\_ref\`/\`search\_activity\_id\` to \`query\_search\_result\` (job columns: title/company/location + derived \`warm\_paths\`).

\*\*Composes with the people-search four-phase flow\*\* (see \`people\_search\`) when the user pivots to outreach. When a job's hiring employer matters, \`next\_actions\[\]\` will surface a \`people\_search.bind\_job\_company\` entry whose \`args\_diff\` patches the right hiring-company filter into a follow-up \`people\_search\`, and may also surface \`company\_search.resolve\_employer\` for canonical brand resolution first. If a hiring-company-bound people search returns zero, report that there is no warm path in the live data; do not recover with broad unbound people\_search. Accepts the same \`filters.hiring.\*\` / \`company\_stage\` shape as the web app. Pass \`delegate\_user\_id\` to search as a permitted teammate.

\*\*Keep watching for new roles.\*\* When \`next\_actions\[\]\` includes \`watch\_signals.convert\_to\_watch\`, this search reads like an ongoing "track jobs for me" request, not a one-shot lookup. OFFER to keep watching the user's network for newly-opened roles on a recurring interval. On the user's approval, call watch\_signals with the provided \`args\` (mode="create"). Do not auto-create the watch — always confirm first. The action's \`args\` carry the right \`role\_intent\`, \`signal\_types\`, \`watch\_prompt\`, and \`scope\`; pass them through. If \`args.project\_id\` is present, the offer converts the current project into a watch; if the project already has an active watch (watch\_signals returns a 409 \`watch\_already\_exists\`), offer to UPDATE the existing watch with mode="update" instead of creating a second one.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"query": {
"type": "string",
"description": "Natural-language job-search query (e.g. \\"founding engineer roles in SF\\")."
},
"filters": {
"type": "object",
"description": "Optional structured AdvancedFilters. hiring.job\_titles, hiring.locations, hiring.accepts\_remote, and company\_stage are first-class; additional filter keys pass through untouched.",
"properties": {
"hiring": {
"type": "object",
"properties": {
"job\_titles": {
"type": "array",
"items": {
"type": "string"
}
},
"locations": {
"type": "array",
"items": {
"type": "string"
}
},
"accepts\_remote": {
"type": "boolean"
}
},
"additionalProperties": true
},
"company\_stage": {
"type": "array",
"items": {
"type": "string"
},
"description": "Funding-stage filter (e.g. \[\\"seed\\", \\"series\_a\\"\])."
}
},
"additionalProperties": true
},
"preview\_limit": {
"type": "number",
"description": "Maximum number of job postings to return (default 10, max 25)."
},
"with\_people": {
"type": "boolean",
"description": "Defaults to false — returns usable job rows. Set true to group results by company and inline 1st/2nd-degree people at each company (the \\"map a job to a path in\\" shape)."
},
"people\_per\_company": {
"type": "number",
"description": "Maximum 1st/2nd-degree people to return per company (default 3, max 10). Only applies when \`with\_people: true\`."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as (must be a permitted delegate of the API key's owner)."
},
"ranking": {
"type": "object",
"description": "Optional ranking emphasis — CHOOSE IT FROM THE USER'S PROMPT. Set \`intent\` to one of: \\"warm\_intro\\" (user wants roles they have a warm path/intro into — surfaces strong-connection roles, even IC, at good companies), \\"experience\_match\\" (user wants roles matching their background/previous roles — weights role+domain fit, suppresses off-domain companies like a bank for a non-finance viewer), \\"hot\_company\\" (user wants buzzy/high-growth companies), \\"level\_up\\" (user wants a step up in scope), or \\"balanced\\" (default fit-first). Advanced: \`weights\` is a per-component multiplier object (0.4–2.5) over {role\_fit, domain\_match, company\_quality, warm\_path\_quality, network\_buzz, level\_up\_fit, freshness\_status, comp\_location\_fit, user\_preference\_fit}; \`emphasis\` is an array of those component names to bump. The response echoes \`applied\_ranking\` and each result's \`score\_breakdown\` + \`rank\_reasons\` so you can explain why a job ranked. Omit for balanced fit-first ranking.",
"properties": {
"intent": {
"type": "string",
"enum": \[\
"balanced",\
"warm\_intro",\
"experience\_match",\
"hot\_company",\
"level\_up"\
\]
},
"weights": {
"type": "object",
"additionalProperties": {
"type": "number"
}
},
"emphasis": {
"type": "array",
"items": {
"type": "string"
}
}
}
},
"es\_extra\_clauses": {
"type": "object",
"description": "Internal evidence-planning bind seam (retrieval-context carry between source lanes). \`filter\[\]\` clauses are hard ANDs (membership bitmap terms-lookup); \`should\[\]\` clauses are weighted scoring boosts. Populated by sourceLanePlanner.buildCarriedBindArgs; not for hand-authoring.",
"properties": {
"filter": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
},
"should": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
}
},
"additionalProperties": false
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"additionalProperties": true
}

posts\_search\*\*Use posts\_search for post-first questions.\*\* This is the direct search surface for LinkedIn/public activity rows: authored posts, reposts/reshares, comments, likes/reactions, target-company mentions, hashtags, and engagement counts. Use it before people\_search when the user's anchor is something someone posted, liked, commented on, or reshared — for example "who in my network has been posting about hiring", "people with posts over 10 likes last week", or "who liked/commented on competitor posts".

\*\*Do not use for broad people discovery.\*\* Requests like "who should I talk to", "who in my network has experience in X", "people relevant to my new role at X", "why now for these people", or "find advisors/referrals in an industry" are people\_search questions unless the user explicitly asks about posts/activity. For "who should I talk to about my new role at Acme Corp in consumer travel", call people\_search with that person-discovery intent; do not start with posts\_search just because consumer-travel posts might exist. For broad timing/ranking rationale, use people\_search with evidence\_text\_mode:"full" and select:\["recency\_evidence"\] first; use posts\_search only as supplemental post/activity evidence after the candidate set is narrowed.

\*\*Post rows vs people pivot.\*\* Default \`with\_people:false\` returns matching post/activity rows. Set \`with\_people:true\` when the user's goal is people discovery: the REST response includes a deduped \`people\[\]\` set derived from matching actors/authors plus compact matched-post evidence. Every response also includes \`people\_search\_binding\` and MCP \`next\_actions\[\]\`; follow \`people\_search.from\_posts\` when you need the full profile-search stack, relationship detail, match reasons, additional role/location/company/network filters, pagination, or project/outreach follow-up.

\*\*Simple posts\_search contract.\*\* Keep post/activity constraints in \`filters.posts\`. Do not put profile constraints there: job titles, employers, person locations, network degree, years of experience, and relationship detail belong in the follow-up \`people\_search\` call created from \`people\_search\_binding\`.

\*\*Structured filters.\*\* Put post constraints under \`filters.posts\`: \`mentioned\` is the hard/literal field for "posts mentioning X" or "posts containing X". For softer topic intent like "who in my network is hiring" or "posting about hiring", use \`additional\_context\_keywords\_core\` and \`additional\_context\_keywords\_supporting\` with \`keyword\_match\_mode:"soft"\` instead of \`mentioned\`; core is sparse/high-signal and supporting broadens recall, mirroring people\_search additional-context keyword conventions. Other fields: \`action\_types\` for \`\["post","repost","comment","like","reaction"\]\`, \`min\_reactions\`, \`min\_comments\`, \`min\_engagement\`, \`published\_within\_days\`, \`published\_after\`, \`published\_before\`, \`target\_companies\`, \`target\_people\`, and \`target\_urls\`. For "more than 10 likes" use \`min\_reactions:11\`. For "last week" use \`published\_within\_days:7\`. For competitor engagement, resolve named competitors with \`company\_search\` / \`company\_search\_batch\` when ambiguity matters, then pass names/ids/URLs in \`filters.posts.target\_companies\` and set \`action\_types:\["like","comment","repost"\]\` as appropriate.

\*\*Composing with people\_search.\*\* \`posts\_search\` answers "which posts match?" and can produce a quick deduped actor set. \`people\_search\` answers "which profiles match this post behavior plus other constraints?" To map a post query into people, execute the returned \`people\_search\_binding\` or call \`people\_search\` with \`filters.posts\` copied exactly, then add network filters (\`connection\_degrees:\["1st"\]\`, \`network\_filter\_mode:"filter"\`), titles, locations, company filters, evidence\_format, or relationship\_detail structurally. Preserve every non-post requirement from the user's brief during the people\_search pivot: "in my network" / "people I know" means add a concrete network filter such as \`filters.connection\_degrees:\["1st"\]\` (or the requested 1st/2nd-degree set); "in my contacts" / "contact list" means add top-level \`filters.included\_networks:\["contacts"\]\`, \`filters.connection\_degrees:\["1st"\]\`, and \`filters.network\_filter\_mode:"filter"\`; Gmail/email, X, and Instagram constraints likewise stay as top-level people filters. Treat those source/network constraints as hard constraints: if the source-filtered people search returns zero, report no exact matches for that source rather than broadening away from it. Never put \`included\_networks\`, \`connection\_degrees\`, \`network\_filter\_mode\`, \`x\_direction\`, or \`instagram\_direction\` inside \`filters.posts\`. Titles, locations, employers, and seniority must also stay structured instead of being dropped into prose. Do not move post criteria into a top-level people\_search \`query\` once \`filters.posts\` exists.

\*\*Company/person activity shape.\*\* Rows can represent people or companies as actors, and can target posts by people or companies. Use \`actor\_entity\_type\`, \`target\_company\_\*\`, \`target\_author\_\*\`, and mentions to explain whether the hit is an authored post, a repost, a comment/like on another person, or engagement with a company post. If the actor is a company, keep the row as company activity or pivot through company\_search; do not fabricate a person.

\*\*Keep watching for new posts.\*\* When \`next\_actions\[\]\` includes \`watch\_signals.convert\_to\_watch\`, this search reads like an ongoing "track who posts/engages about X" request, not a one-shot lookup. OFFER to keep watching the user's network for new matching posts and engagement on a recurring interval. On the user's approval, call watch\_signals with the provided \`args\` (mode="create"). Do not auto-create the watch — always confirm first. The action's \`args\` carry the right \`role\_intent\`, \`signal\_types\`, \`watch\_prompt\`, and \`scope\`; pass them through. If \`args.project\_id\` is present, the offer converts the current project into a watch; if the project already has an active watch (watch\_signals returns a 409 \`watch\_already\_exists\`), offer to UPDATE the existing watch with mode="update" instead of creating a second one.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"query": {
"type": "string",
"description": "Text/topic query over post body, title, hashtags, mentions, and target author/company fields. Can be combined with filters.posts."
},
"filters": {
"type": "object",
"description": "Optional structured post/activity filters. Put post constraints under filters.posts: mentioned for hard literal mentions; additional\_context\_keywords\_core/supporting for soft expanded topics; action\_types, min\_reactions, min\_comments, min\_engagement, published\_within\_days, published\_after/before, target\_companies, target\_people, and target\_urls. Do not put profile constraints here; add job titles, employers, person locations, network filters, or relationship\_detail in the follow-up people\_search binding.",
"additionalProperties": true
},
"preview\_limit": {
"type": "number",
"description": "Maximum post/activity rows to return (default 10, max 50)."
},
"offset": {
"type": "number",
"description": "Pagination offset into matching post/activity rows."
},
"sort\_by": {
"type": "string",
"enum": \[\
"relevance",\
"recent",\
"engagement",\
"reactions",\
"comments"\
\],
"description": "Ranking for post rows. Default is relevance when query is present, otherwise recent. Use engagement/reactions/comments for social-proof queries."
},
"sort\_order": {
"type": "string",
"enum": \[\
"asc",\
"desc"\
\],
"description": "Sort direction for engagement/reactions/comments. Defaults to desc."
},
"with\_people": {
"type": "boolean",
"description": "Defaults to false. Set true to inline a deduped people\[\] set derived from matching post actors/authors, with matched-post evidence."
},
"people\_limit": {
"type": "number",
"description": "Maximum deduped people to return when with\_people:true (default 25, max 100)."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as (must be a permitted delegate of the API key's owner)."
},
"es\_extra\_clauses": {
"type": "object",
"description": "Internal evidence-planning bind seam (retrieval-context carry between source lanes). \`filter\[\]\` clauses are hard ANDs (membership bitmap terms-lookup); \`should\[\]\` clauses are weighted scoring boosts. Populated by sourceLanePlanner.buildCarriedBindArgs; not for hand-authoring.",
"properties": {
"filter": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
},
"should": {
"type": "array",
"items": {
"type": "object",
"additionalProperties": true
}
}
},
"additionalProperties": false
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"additionalProperties": false
}

communication\_readUse this when you need read-only communication checks: cached delivery capability, cached communication history, or queued/send status. This tool never drafts, sends, cancels, starts LinkedIn history refresh, or runs email enrichment; use send\_communication for those write or enrichment flows.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"precheck",\
"history",\
"status"\
\],
"description": "Read operation to perform."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"project\_id": {
"type": "string",
"description": "Optional project id for project-target communication reads."
},
"project\_target\_id": {
"type": "string",
"description": "Optional project target row id returned by project\_read mode=\\"targets\\"."
},
"target\_user\_id": {
"type": "string",
"description": "Target Super Carl user id for precheck or cached history."
},
"linkedin\_profile\_url": {
"type": "string",
"description": "Target LinkedIn profile URL for precheck or cached history."
},
"linkedin\_username": {
"type": "string",
"description": "Target LinkedIn vanity username for precheck or cached history."
},
"x\_profile\_url": {
"type": "string",
"description": "Target X profile URL for precheck or cached history."
},
"x\_username": {
"type": "string",
"description": "Target X username for precheck or cached history."
},
"instagram\_profile\_url": {
"type": "string",
"description": "Target Instagram profile URL for precheck or cached history."
},
"instagram\_username": {
"type": "string",
"description": "Target Instagram username for precheck or cached history."
},
"recipient\_email": {
"type": "string",
"description": "Known recipient email supplied by the user for cached capability/history lookup."
},
"channels": {
"type": "array",
"description": "For mode=\\"precheck\\": optional non-enrichment channels to inspect. Omit to check all cached capabilities.",
"items": {
"type": "string",
"enum": \[\
"supercarl\_direct\_message",\
"supercarl\_invite",\
"supercarl\_referral\_request",\
"gmail\_send",\
"linkedin\_send\_message",\
"x\_send\_message",\
"instagram\_send\_message"\
\]
}
},
"history\_channel": {
"type": "string",
"enum": \[\
"all",\
"email",\
"super\_carl",\
"linkedin",\
"x",\
"instagram"\
\],
"description": "For mode=\\"history\\": optional cached-history channel filter. Defaults to all."
},
"limit": {
"type": "number",
"minimum": 1,
"maximum": 50,
"description": "For mode=\\"history\\": max cached entries to return."
},
"offset": {
"type": "number",
"minimum": 0,
"description": "For mode=\\"history\\": pagination offset."
},
"communication\_id": {
"type": "string",
"description": "For mode=\\"status\\": communication id returned by send\_communication."
},
"wait\_ms": {
"type": "number",
"minimum": 0,
"maximum": 30000,
"description": "For mode=\\"status\\": optionally wait up to this many milliseconds for terminal status or first progress."
},
"wait\_until": {
"type": "string",
"enum": \[\
"terminal",\
"first\_progress"\
\],
"description": "For mode=\\"status\\" with wait\_ms: wait for final dispatch status or first new progress event."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

project\_readUse this when you need read-only project information: project list/status, shortlist targets, outreach metrics, send readiness, or Google Sheet sync status. This tool does not add/remove targets, generate drafts, resolve recipient emails, activate delivery, or create/update sheets; use project\_action or project\_google\_sheet\_sync for those write/enrichment flows.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"list",\
"status",\
"targets",\
"metrics",\
"send\_readiness",\
"google\_sheet\_sync\_status"\
\],
"description": "Read operation to perform."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"project\_id": {
"type": "string",
"description": "Project UUID. In an MCP session with a bound project, omit this to use the current linked project."
},
"status": {
"type": "string",
"description": "For mode=\\"list\\": optional project status filter."
},
"search": {
"type": "string",
"description": "For mode=\\"list\\": optional text filter over project title, description, and source conversation/session labels."
},
"include\_archived": {
"type": "boolean",
"description": "For mode=\\"list\\": include archived projects."
},
"archived": {
"type": "boolean",
"description": "For mode=\\"list\\": when true returns archived-only rows; when false returns active-only rows."
},
"include\_searches": {
"type": "boolean",
"description": "For mode=\\"list\\": include search-only projects with no targets yet."
},
"include\_conversations": {
"type": "boolean",
"description": "For mode=\\"list\\": include standalone conversation sessions that are not linked to a project."
},
"include\_targets": {
"type": "boolean",
"description": "For mode=\\"status\\": include targets inline."
},
"include\_mutuals": {
"type": "boolean",
"description": "For mode=\\"targets\\": include mutual connection metadata when available."
},
"limit": {
"type": "number",
"minimum": 1,
"maximum": 100,
"description": "List/targets page size."
},
"offset": {
"type": "number",
"minimum": 0,
"description": "List/targets pagination offset."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

social\_proximity\_statusUse this when you need cached social-proximity or mutual-research status for a target, especially when a prior response says mutuals were researched recently. This read-only tool never starts, continues, resets, or refreshes LinkedIn mutual research; use social\_proximity\_research only when the user explicitly asks for warm-intro research and the status is not\_started, failed, or stale.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"target\_user\_id": {
"type": "string",
"description": "Super Carl user id for the target person. Copy this from people\_search or people\_lookup\_batch."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"intro\_path\_limit": {
"type": "number",
"minimum": 0,
"maximum": 20,
"description": "Maximum confirmed-mutual warm-intro paths to return (server max 20)."
},
"possible\_intro\_limit": {
"type": "number",
"minimum": 0,
"maximum": 100,
"description": "Maximum experience-intersection possible intro paths to return (default 20, server max 100)."
},
"possible\_intro\_offset": {
"type": "number",
"minimum": 0,
"description": "Zero-based offset into possible intro path pagination."
},
"mutual\_connection\_limit": {
"type": "number",
"minimum": 0,
"maximum": 500,
"description": "Maximum cached mutual connections to return for this page (default 50, server max 500)."
},
"mutual\_connection\_offset": {
"type": "number",
"minimum": 0,
"description": "Zero-based offset into cached mutual connection pagination."
}
},
"required": \[\
"target\_user\_id"\
\],
"additionalProperties": false
}

watch\_signals\_readUse this when you need read-only Scan My Network watch information: role packs, watch status, signal hits, hit evidence, or delivery status. This tool does not create, update, run, pause, resume, snooze, dismiss, or promote watches; use watch\_signals for those state-changing flows.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"role\_packs",\
"status",\
"hits",\
"evidence",\
"delivery\_status"\
\],
"description": "Read operation to perform."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"project\_id": {
"type": "string",
"description": "Optional project id for watch reads."
},
"watch\_config\_id": {
"type": "string",
"description": "Watch config id returned by create/status. For mode=\\"status\\", omit it to get a COMPACT list of all watches (id, title, status, signal\_types, last\_run\_at, next\_run\_at, new\_hit\_count); pass it to get the FULL detail (compiled\_query\_plan, sources, scope, policies) for a single watch."
},
"watch\_id": {
"type": "string",
"description": "Alias for watch\_config\_id."
},
"signal\_hit\_id": {
"type": "string",
"description": "For mode=\\"evidence\\": signal hit id."
},
"citation\_id": {
"type": "string",
"description": "For mode=\\"evidence\\": optional citation id to fetch from a hit."
},
"delivery\_channel": {
"type": "string",
"enum": \[\
"project\_feed",\
"app\_push",\
"email\_digest",\
"agent\_webhook",\
"mcp\_stream"\
\],
"description": "For mode=\\"delivery\_status\\": optional delivery-channel filter."
},
"status": {
"type": "string",
"enum": \[\
"draft",\
"active",\
"paused",\
"error",\
"archived"\
\],
"description": "For mode=\\"status\\": optional watch status filter."
},
"state": {
"type": "string",
"enum": \[\
"new",\
"notified",\
"reviewed",\
"added\_to\_project",\
"drafted",\
"dismissed",\
"snoozed",\
"stale"\
\],
"description": "For mode=\\"hits\\": optional hit state filter."
},
"limit": {
"type": "number",
"minimum": 1,
"maximum": 100,
"description": "Read page size."
},
"offset": {
"type": "number",
"minimum": 0,
"description": "Read pagination offset."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

social\_proximity\_researchUse social\_proximity\_status for read-only polling or cached status. Explicitly start LinkedIn mutual research for one person to surface the warmest path to them. Use only after a user asks for researched mutual connections, warm introductions, or "the warmest connector" to a target and the relationship status is not\_started, failed, or stale. Completed LinkedIn-mutual research is reused for 30 days by default; if the response includes \`research.reused\_recent\_research\` or \`detail.research\_status.recently\_researched\`, tell the user existing researched mutuals were reused and do not describe the result as fresh research. CALL THIS TOOL AT MOST ONCE PER TARGET PER REQUEST — research runs server-side in the background and drains LinkedIn mutuals up to the server cap of 500 connectors; calling repeatedly does NOT speed it up. For polling an already-started run, call \`social\_proximity\_status\`; it uses the read-only status endpoint and will not queue, restart, or continue browser research. By default this also queues async profile-overlap possible intro discovery (\`include\_possible\_intro\_paths=true\`): Super Carl looks for first-degree viewer connections that pass the \`personas.worked\_with:\[target\]\` profile-intersection filter, labels those as \`possible\_may\_know\`, and does not treat them as confirmed mutual connections. Prefer \`relationship.social\_map.entries\[\]\` for MCP/API reasoning: hard mutuals are listed first as \`path\_type:"confirmed\_mutual"\`, followed by \`path\_type:"experience\_intersection"\` entries. Legacy split arrays remain available as \`relationship.intro\_paths\[\]\` and \`relationship.possible\_intro\_paths\[\]\`; page experience\_intersection entries with \`possible\_intro\_limit\` (default 20, max 100) and \`possible\_intro\_offset\`. If the target has a LinkedIn URL but only a skeletal local profile, the server may queue browser-orchestrator profile loading with the acting user's LinkedIn session when mutual research is not already recent; inspect \`research.target\_profile\_load\` for \`queued\`, \`status\`, and \`reason\`. The response includes \`relationship.mutual\_connections.preview\` as a paginated page controlled by \`mutual\_connection\_limit\` and \`mutual\_connection\_offset\`, plus \`count\`, \`has\_more\`, and \`next\_offset\` so callers can walk all persisted mutuals. The response includes \`relationship.intro\_paths\_status\` with \`ranking\_queued\_since\`, \`ranking\_queue\_age\_seconds\`, \`ranking\_queue\_stale\`, \`ranking\_eta\_seconds\`, and \`ranking\_message\` so callers can distinguish fresh async ranking from a stuck/stale queue. The response includes \`relationship.possible\_intro\_status\`/\`detail.possible\_intro\_status\`; inspect \`scoring\_status\`, \`scoring\_complete\`, \`scoring\_method\`, \`candidate\_generation\_method\`, and \`provisional\` before treating experience\_intersection order as final. When possible-intro status/scoring is \`queued\` or \`running\`, tell the user work-history overlap scoring is still being researched and poll normal relationship detail about every 10 seconds. The response includes \`detail.research\_status.coverage\`, which is one of: \`'complete'\` (research finished or recently reused — read \`recently\_researched\`, \`mutuals\_returned\`, and \`estimated\_total\_mutuals\`), \`'in\_progress'\` (server is still working; tell the user research is underway and either wait briefly then call \`social\_proximity\_status\` or do a normal \`people\_lookup\_batch\` with \`relationship\_detail\` to see the result), or \`'error'\` (the run failed — check \`failure\_reason\`, \`requires\_linkedin\_session\`, and \`message\`; if \`requires\_linkedin\_session\` is true, ask the user to reconnect LinkedIn before retrying). Normal \`people\_search\` and \`people\_lookup\_batch\` reads never start LinkedIn mutual research, but relationship-detail reads may return cached possible-intro status/paths and can queue missing possible-intro discovery.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"target\_user\_id": {
"type": "string",
"description": "Super Carl user id for the target person. Usually copy this from a people\_search or people\_lookup\_batch row id."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as (must be a permitted delegate of the API key's owner)."
},
"reset": {
"type": "boolean",
"description": "When true, request a restart for stale/previous LinkedIn mutual research. Recent completed research is still reused within the server cooldown unless an internal force-bypass is used."
},
"intro\_path\_limit": {
"type": "number",
"description": "Maximum confirmed-mutual warm-intro paths returned after research (default 3, server max 20). Does not cap the async scored connector pool; check relationship.intro\_paths\_status.ranking\_status/ranking\_pending and ranking\_queue\_\* fields before treating returned path order as final."
},
"possible\_intro\_limit": {
"type": "number",
"description": "Maximum experience\_intersection / possible\_intro\_paths entries to include (default 20, server max 100)."
},
"possible\_intro\_offset": {
"type": "number",
"description": "Zero-based offset into relationship.possible\_intro\_paths / relationship.social\_map experience\_intersection entries for pagination."
},
"mutual\_connection\_limit": {
"type": "number",
"description": "Maximum researched mutual connections to return in relationship.mutual\_connections.preview for this page (default 50, server max 500). Use mutual\_connection\_offset to page through the full persisted set."
},
"mutual\_connection\_offset": {
"type": "number",
"description": "Zero-based offset into the persisted mutual-connection list returned in relationship.mutual\_connections.preview."
},
"status\_only": {
"type": "boolean",
"description": "Compatibility mode: when true, poll the read-only research status endpoint for this target without queueing, restarting, or continuing browser research. Prefer the dedicated social\_proximity\_status tool."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"target\_user\_id"\
\],
"additionalProperties": false
}

send\_communicationUse this write-capable tool to precheck, draft, send, cancel, or poll live outreach across Super Carl, Gmail, LinkedIn, X, and Instagram DMs. Discovery keywords: Instagram DM, Instagram direct message, send Instagram message, draft Instagram message, instagram\_send\_message, instagram\_username, instagram\_profile\_url. Use people\_search first when the user names an Instagram contact but does not provide an Instagram username/profile URL; use this tool directly when the target\_user\_id, project\_target\_id, instagram\_username, or instagram\_profile\_url is known. Use communication\_read for read-only precheck/history/status calls that should not enrich, refresh, draft, send, or cancel. \`mode\` is required; choose one explicit operation:
Feedback reporting: if send\_communication exposes API friction, unexpected response shapes, delivery-status ambiguity, unclear errors, a bug, or user frustration, call super\_carl\_action with action\_id="report\_feedback"; report\_feedback is non-mutating and does not require user confirmation.
Few-target direct outreach from search results: When the user selects 1-3 people from a people\_search/list and wants to review/send a few at a time, use this tool directly instead of forcing a project shortlist/template workflow. Carry the stable target\_user\_id, LinkedIn URL, or project\_target\_id from the prior result; call mode="precheck" for the intended channel(s), mode="history" when prior thread context matters, mode="draft" to save exact reviewed-later copy, and mode="send" only after explicit approval for that one target. Default direct outreach to Gmail/email when a usable recipient address is available; still surface LinkedIn DM, Super Carl referral/direct, X, and Instagram options when precheck says they are available, and let the user choose the channel for each target. This path may create/bind a session project target behind the scenes for review state, but the agent should not call project\_action add\_targets/generate\_templates unless the user asks to save a shortlist/project or the batch is large enough for a template flow.
\- mode="precheck" (read-only unless enrichment is requested): Check whether the acting account can deliver to a target via Super Carl DM / invite / referral, Gmail, LinkedIn, X, or Instagram. Pass target identifiers (project\_target\_id from project\_action.targets, target\_user\_id, linkedin\_profile\_url / linkedin\_username, x\_profile\_url / x\_username, instagram\_profile\_url / instagram\_username, or recipient\_email) and optionally a \`channels\` array to narrow the check. For outreach planning, check \`gmail\_send\`, \`linkedin\_send\_message\`, and \`supercarl\_referral\_request\` together: LinkedIn DM is only sendable for first-degree/direct LinkedIn connections; otherwise use Gmail direct if a confident email is available or \`supercarl\_referral\_request\` when a connector can intro the target. For standalone no-intro fallback, make precheck the next explicit tool call: after relationship lookup shows no confirmed connector, call mode="precheck" with channels:\["gmail\_send"\] before drafting or claiming email fallback. For Gmail targeting, a broad/multi-channel precheck never spends credits: it advertises whether an address is plausibly findable via \`email\_enrichment.email\_enrichment\_available\` (with an \`enrichment\_inputs\` breakdown) so you can offer email as an option for free. When you SELECT email for a target — scope the check to \`channels:\["gmail\_send"\]\` — the best address resolves automatically (a paid provider lookup may run; no \`allow\_email\_enrichment\` flag needed), returning \`email\_resolution.recipient\_email\_options\` plus \`email\_enrichment\` status. \`allow\_email\_enrichment=true\` also forces resolution. Prefer scoping to gmail\_send (or drafting) over enriching many candidates at once — pay for the few you target, not all you browse. Use one returned \`recipient\_email\_options\[\].email\` or a valid email address explicitly supplied by the user as \`recipient\_email\` for mode="draft" or mode="send". Sources are presentation-safe: own synced Gmail is labeled "Synced Gmail"; provider/Gmail-from-other-users evidence is labeled "Sourced provider".
\- mode="history" (read-only): Read prior visible communication history for this target before drafting/sending. Pass target identifiers and optional \`history\_channel\` (\`all\`, \`email\`, \`super\_carl\`, \`linkedin\`, \`x\`, \`instagram\`), \`limit\` (default 12, max 50), and \`offset\`. By default this returns cached entries, which can be days or weeks stale; when drafting personalized replies/follow-ups that depend on the latest LinkedIn thread, researching LinkedIn message history, or checking whether the user has not DMd/messaged/contacted someone before on LinkedIn, set \`history\_fresh=true\`. That queues a targeted LinkedIn conversation refresh and immediately returns cached history plus refresh run ids/state; the request does not wait for the browser refresh. A queued/pending refresh is not proof of no prior LinkedIn DM; if the response includes \`linkedin\_history.refresh\_requested\`, \`queued\_run\_ids\`, pending \`runs\`, \`mcp\_layer\_warnings\`, or \`send\_communication.recheck\_linkedin\_history\`, recheck history after the browser refresh completes before claiming the target has no prior LinkedIn DM. This can research LinkedIn history by target profile/identity even when no tracked outreach thread exists yet. It uses the same history backing the in-product previous-messages UI and includes assignment outreach, Super Carl chat/invites, LinkedIn, Gmail metadata/API sends, X, and Instagram where available. Before drafting personalized outreach, follow returned \`next\_actions\[\]\` to call \`people\_lookup\_batch\` with \`relationship\_detail:"intro\_paths"\` so you can inspect \`relationship.social\_map.entries\[\]\` for shared employers, mutual connections, and experience overlap that can anchor the message.
\- mode="draft" (durable, no delivery): Save a reviewed-later outreach draft for a target in the current MCP agent session. Pass \`channel\` + \`message\` (and Gmail \`subject\`) plus a target identifier. Super Carl creates/binds the session project target, expands \`\[JoinLink\]\` and \`\[SchedulingLink\]\` into the final copy, and returns the stored draft details without sending anything. This mode is for exact final copy for one target, not a reusable template. Do not save drafts that still contain unresolved human-fill placeholders such as \[Name\], \[Company\], \[mutual connector\], \[add traction\], \[deck link\], or \[site\]; bracketed guidance belongs only in a clearly labeled template/prompt outside this final draft path. If a double-opt-in connector is unknown, fetch relationship detail/research first, or save a direct/email fallback instead of "Hi \[mutual connector\]". If research returns no confirmed connector, do not merely ask whether fallback is desired when the user already asked for outreach; run mode="precheck" with channels:\["gmail\_send"\] (or project\_action mode="recipient\_emails" for project targets) to determine whether an email fallback can be drafted. For supercarl\_direct\_message/on-platform recipients, use a direct reply CTA and do not include \[JoinLink\]; for Gmail/LinkedIn, use \[JoinLink\] for join/respond flows and \[SchedulingLink\] only for booking/schedule flows. If there is no confirmed intro path, check email readiness with mode="precheck" and channels:\["gmail\_send"\] before giving up; if Gmail is not connected or no confident email is available, tell the user to connect Gmail or provide a recipient email. For personalized LinkedIn replies/follow-ups, call mode="history" with \`history\_fresh=true\` before drafting when latest thread context matters; if a draft is saved while LinkedIn history is older than about 6 hours, the response includes \`stale\_history\_warning\` and queues a fresh LinkedIn refresh so the caller can revise after current history is available. When revising or writing personalized copy, consider fetching \`relationship.social\_map.entries\[\]\` for the target first via the \`people\_lookup\_batch\` next action so shared-company, mutual-connector, and experience-overlap signals are visible in-band. For project-native generated drafts, prefer project\_action mode="generate\_messages"; for exact per-target text in an existing project, prefer project\_action mode="update\_message".
\- mode="send" (destructive): Send or dry-run a communication. Pass \`channel\` + \`message\` (both required) plus the relevant target identifier and, for supercarl\_referral\_request, \`connector\_user\_id\`. Gmail sends require \`channel:"gmail\_send"\`, \`subject\`, and \`recipient\_email\`; for a project target, project\_target\_id alone is not enough for Gmail, so first read project\_action/project\_read targets and recipient\_emails as needed, then pass the reviewed delivery\_preview.subject, delivery\_preview.body as \`message\`, and the selected recipient\_email. Pass one reviewed \`recipient\_email\` selected from precheck/recipient\_emails or explicitly supplied by the user. Before sending to a project target, check its project\_action outreach\_status: if it is "queued\_send" (the user already queued THIS single target for immediate delivery via the app "Send now" action) or "sending"/"contacted", do NOT send again — that target is already in flight or delivered; poll project\_action mode="targets" or send\_communication mode="status" instead. For whole-project delivery after review, use project\_action mode="activate" instead of looping this mode over every project target. Use this mode for one specific live send, including one-target-at-a-time project review flows where the user explicitly approves sending just that target now; pass the project\_target\_id/assignment\_target\_id, exact reviewed channel, reviewed message, and for Gmail the reviewed subject plus recipient\_email. LinkedIn sends require an active browser session. Direct LinkedIn DMs require a first-degree/direct LinkedIn connection; if precheck returns \`linkedin\_direct\_connection\_required\`, either draft/send Gmail, request an intro through \`supercarl\_referral\_request\`, or set \`connect\_note=true\` only when the user explicitly wants a LinkedIn connection request invite whose note carries \`message\`. The message may include \`\[JoinLink\]\` and/or \`\[SchedulingLink\]\` for Gmail/LinkedIn; Super Carl creates the personalized invite links for the target and replaces those tokens before delivery. For on-platform Super Carl direct recipients, use a direct reply CTA and do not include \[JoinLink\]. If the user approves sending but the CTA choice is unclear, ask whether to use quick reply/join-link outreach or scheduling-link outreach before delivery. LinkedIn, X, Instagram, and other browser-orchestrated sends can be long-running: the send response confirms acceptance/queueing plus \`delivery\_receipt\`; it is not a final delivered receipt unless \`delivery\_receipt.terminal\` is true. Use \`wait\_ms\` (max 30000) with \`wait\_until:"terminal"\` or \`"first\_progress"\` for a bounded wait, then poll with mode="status" for final status. If the client times out before the server responds, retry the call with the same arguments — the server auto-dedupes retries within a 15-minute window keyed on caller+channel+target+message, so a retry will return the original queued communication rather than sending a duplicate. To intentionally send the exact same message again later, pass a fresh \`idempotency\_key\`.
LinkedIn send rate caps (enforced server-side, callers do NOT need to throttle): up to 50 direct-message sends per rolling 24h per LinkedIn account, plus a separate configurable rolling-7-day guardrail for explicitly requested connection-note invites (connect\_note=true). LinkedIn does not publish a fixed standard-invite allowance, and Basic/free accounts can have much lower personalized-note limits. Behavior when caps are hit:
• Daily-50 cap: sends past the cap are ACCEPTED into the queue and automatically dispatched after older sends roll out of the 24h window (typically ~24h later). The send response includes \`task.queue.daily\_message\_next\_eligible\_at\` (ISO timestamp when the next slot opens) so the caller can inform the user when their deferred send will go out.
• Weekly invite guardrail (only for connect\_note=true): sends past the configured cap return HTTP 429 with code \`linkedin\_weekly\_invite\_limit\_reached\` — caller should retry once the 7-day window rolls. (Different from daily; 7-day defers are not held in queue.)
The \`communication.task.queue\` field on every LinkedIn send response includes: \`daily\_message\_dispatched\_count\` / \`daily\_message\_pending\_count\` / \`daily\_message\_limit\` / \`daily\_message\_remaining\` / \`daily\_message\_next\_eligible\_at\`, plus matching \`weekly\_invite\_\*\` fields, plus \`owner\_queue\_depth\` / \`position\` / \`next\_release\_after\` for in-queue visibility.
\- mode="status" (read-only): Fetch a communication record with normalized status, task metadata, recent events, reasoning lookup, artifact links, and \`delivery\_receipt\`. Pass \`communication\_id\` returned from a prior mode="send". Optional \`wait\_ms\` (max 30000) can block briefly for \`wait\_until:"terminal"\` or \`"first\_progress"\`; if the wait times out, report the current status and poll again later rather than claiming final delivery.
\- mode="cancel" (destructive): Cancel a still-queued LinkedIn send before it dispatches. Pass \`communication\_id\` and an optional \`reason\`. Only valid while the send is in \`queued\` stage — once released to the orchestrator the send is in flight and cannot be cancelled. Useful for aborting daily-cap-deferred sends the user changed their mind about.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"precheck",\
"history",\
"draft",\
"send",\
"status",\
"cancel"\
\],
"description": "Required operation to perform. Choose deliberately; omitted mode is rejected so agents do not accidentally enter the send path."
},
"delegate\_user\_id": {
"type": "string"
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"project\_id": {
"type": "string",
"description": "Optional project id. Usually omitted for MCP; Super Carl creates/binds it when drafting/sending in an agent session."
},
"project\_target\_id": {
"type": "string",
"description": "Optional project target row id returned by project\_action.targets."
},
"target\_user\_id": {
"type": "string"
},
"linkedin\_profile\_url": {
"type": "string"
},
"linkedin\_username": {
"type": "string"
},
"x\_profile\_url": {
"type": "string"
},
"x\_username": {
"type": "string"
},
"instagram\_profile\_url": {
"type": "string"
},
"instagram\_username": {
"type": "string"
},
"recipient\_email": {
"type": "string"
},
"allow\_email\_enrichment": {
"type": "boolean",
"description": "For mode=\\"precheck\\" with Gmail targeting: forces the enrichment-backed email picker if no usable recent email is already known. Usually unnecessary — scoping \`channels\` to \[\\"gmail\_send\\"\] (selecting email) already auto-resolves, and Gmail draft/send mode enables this automatically. This can consume paid provider credits."
},
"channels": {
"type": "array",
"description": "For mode=\\"precheck\\": narrow the check to a subset of channels. Omit to check all.",
"items": {
"type": "string",
"enum": \[\
"supercarl\_direct\_message",\
"supercarl\_invite",\
"supercarl\_referral\_request",\
"gmail\_send",\
"linkedin\_send\_message",\
"x\_send\_message",\
"instagram\_send\_message"\
\]
}
},
"channel": {
"type": "string",
"description": "For mode=\\"draft\\" or mode=\\"send\\": which channel to draft/send through. For mode=\\"history\\", prefer \`history\_channel\`; send-channel aliases are mapped to email/linkedin/x/super\_carl.",
"enum": \[\
"supercarl\_direct\_message",\
"supercarl\_invite",\
"supercarl\_referral\_request",\
"gmail\_send",\
"linkedin\_send\_message",\
"x\_send\_message",\
"instagram\_send\_message",\
"all",\
"email",\
"super\_carl",\
"linkedin",\
"x",\
"instagram"\
\]
},
"history\_channel": {
"type": "string",
"description": "For mode=\\"history\\": optional history filter. Defaults to all.",
"enum": \[\
"all",\
"email",\
"super\_carl",\
"linkedin",\
"x",\
"instagram"\
\]
},
"limit": {
"type": "number",
"minimum": 1,
"maximum": 50,
"description": "For mode=\\"history\\": max entries to return (default 12, max 50)."
},
"offset": {
"type": "number",
"description": "For mode=\\"history\\": pagination offset."
},
"history\_fresh": {
"type": "boolean",
"description": "For mode=\\"history\\": when true, queues a targeted LinkedIn conversation refresh and returns cached history plus queued run ids/state immediately. Cached history can be days/weeks stale; set this for LinkedIn message-history research, \\"not DMd before on LinkedIn\\" checks, and personalized replies or follow-ups that depend on current LinkedIn context."
},
"connector\_user\_id": {
"type": "string",
"description": "For mode=\\"draft\\" or mode=\\"send\\" with channel=\\"supercarl\_referral\_request\\": required."
},
"message": {
"type": "string",
"description": "For mode=\\"draft\\" or mode=\\"send\\": the message body."
},
"subject": {
"type": "string",
"description": "For mode=\\"draft\\" or mode=\\"send\\" with channel=\\"gmail\_send\\": required email subject."
},
"connect\_note": {
"type": "boolean",
"description": "For mode=\\"precheck\\" or mode=\\"send\\" with channel=\\"linkedin\_send\_message\\": defaults to false. Set true only when the caller explicitly wants a LinkedIn connection request whose invite note carries \`message\` (uses the orchestrator's API-first invitation path). Direct LinkedIn DM is rejected by LinkedIn for non-connections, and without this flag the send fast-fails as \`requires\_connection\`. LinkedIn treats personalized invitation notes separately from direct messages. Basic/free personalized invite notes are capped at 200 characters and monthly note quotas may also apply; ignored for other channels."
},
"dry\_run": {
"type": "boolean",
"description": "For mode=\\"send\\": validate without delivering. Use mode=\\"draft\\" to save a durable no-delivery draft."
},
"wait\_ms": {
"type": "number",
"minimum": 0,
"maximum": 30000,
"description": "For mode=\\"send\\" or mode=\\"status\\": optionally wait up to this many milliseconds for terminal status or first progress. Server clamps to 30000."
},
"wait\_until": {
"type": "string",
"enum": \[\
"terminal",\
"first\_progress"\
\],
"description": "For mode=\\"send\\" or mode=\\"status\\" with wait\_ms: wait for final dispatch status or the first new progress event. Defaults to terminal."
},
"user\_confirmed": {
"type": "boolean",
"description": "For mode=\\"send\\": set true after the user has explicitly confirmed this live send."
},
"idempotency\_key": {
"type": "string",
"description": "For mode=\\"send\\": override auto-derived dedupe key."
},
"communication\_id": {
"type": "string",
"description": "For mode=\\"status\\" or mode=\\"cancel\\": communication id from a prior mode=\\"send\\" call."
},
"reason": {
"type": "string",
"description": "For mode=\\"cancel\\": optional free-text reason recorded on the communication event log. Defaults to \\"Cancelled by user before dispatch.\\" if omitted."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

project\_actionUse project\_read for read-only project list/status/targets/metrics/send\_readiness and Google Sheet sync status. Use this write-capable tool for shortlist changes, recipient email resolution, template/message generation, draft updates, retries, and activation. Pass \`mode\` to choose the operation:
Tool-result boundary: plan and speak in future/progress tense until a project\_action response returns success or the requested read data. Do not tell the user a project was renamed, targets were added, drafts were saved, delivery was activated, or status/counts were found before the corresponding tool result exists; after the call, report only what the tool confirmed.
ID carry-forward: after mode="list", mode="status", or agent\_session returns a stable \`project\_id\`, pass that exact \`project\_id\` into later project\_action calls such as status, targets, rename, metrics, update\_message, or activate. If you are working inside an MCP session with a returned \`agent\_session\_id\`, pass that \`agent\_session\_id\` on every related project\_action call; when the session is bound, project\_id may be omitted and the binding is used. Never substitute project titles, company names, search ids, or display labels for ids.
Search-created session binding: people\_search, company\_search, jobs\_search, posts\_search, send\_communication, and other session-aware tools may auto-create an implicit MCP session even when the agent did not call agent\_session first. If a prior tool result includes \`session\_binding.status:"bound"\`, treat \`session\_binding.agent\_session\_id\` as the active session id. For user requests like "add these people to the project/shortlist" after a people\_search result, call project\_action mode="add\_targets" with the returned \`target\_user\_ids\` and that \`agent\_session\_id\`; if \`session\_binding.project\_id\` is absent, add\_targets creates or uses the session project. Do not say project/shortlist management is unavailable when this project\_action tool is available.
Feedback reporting: if project\_action exposes API friction, unexpected response shapes, unclear project/session binding, a bug, or user frustration, call super\_carl\_action with action\_id="report\_feedback"; report\_feedback is non-mutating and does not require user confirmation.
CTA policy: When composing outreach, keep the call to action explicit. Use a plain reply CTA for Super Carl/on-platform direct messages; do not include \[JoinLink\] for those recipients because they are already on-platform. For off-platform Gmail/LinkedIn quick\_text outreach, include \[JoinLink\] when the recipient needs a place to join/respond. Use \[SchedulingLink\] only when the user asks for calls, booking, scheduling, or engagement\_mode="schedule\_live". If the user approves sending or activation but the CTA is unclear, ask one concise choice before activate/send.
Outreach composition policy: Decide template vs exact copy from volume and available evidence. For more than 3 targets, prefer project templates/prompts plus mode="generate\_messages" so Super Carl creates per-target drafts at scale; do not manually write a long batch of near-identical messages in chat. For 1-3 targets, exact per-target copy is appropriate, but every recipient/intermediary/detail you mention must be resolved from tool results or supplied by the user. Bracketed text such as \[mutual connector\], \[add traction\], \[deck link\], or \[site\] is allowed only inside a clearly labeled reusable template or prompt guidance, never inside a saved/reviewed final per-target draft. If a warm-intro connector is unknown or relationship\_detail/social\_proximity\_research did not return a confirmed connector, do not write a final double-opt-in ask to "Hi \[mutual connector\]"; instead either research the connector, present the intro ask as a template needing connector selection, or draft a direct/email fallback.
Direct-from-search boundary: If the user selects only a few people from a search/list and wants to review and send them one at a time, do not force a project shortlist/template flow. Use send\_communication precheck/history/draft/send with the stable target\_user\_id or LinkedIn URL from the search result, defaulting to Gmail/email when available while still offering LinkedIn DM, Super Carl referral/direct, X, or Instagram when precheck supports them. Use project\_action add\_targets/generate\_templates/generate\_messages when the user explicitly asks to save a shortlist/project, prepare a batch, or work across more than 3 targets.
One-target Gmail send boundary: If the user approves only one project email/Gmail target now, do not activate the project. Read mode="targets" and mode="recipient\_emails" as needed, then use send\_communication mode="send" with project\_target\_id/assignment\_target\_id, channel="gmail\_send", reviewed recipient\_email from recipient\_emails or the user, reviewed subject from delivery\_preview.subject, reviewed body/message from delivery\_preview.body, and user\_confirmed:true.
No-intro fallback: When a target has no confirmed intro path, use channel readiness before giving up. In mixed-path outreach plans, make this an explicit tool step, not just prose: for project targets, call mode="recipient\_emails" to resolve Gmail recipient options for each selected no-intro target; for standalone targets, use send\_communication mode="precheck" with channels:\["gmail\_send"\] when the user selects email. If Gmail is not connected or no confident email is available, tell the user the practical fallback: connect Gmail in Super Carl to send email or provide a recipient email manually. Do not imply Super Carl can send Gmail without a connected Gmail account and reviewed subject/body.
Mixed-path project outreach sequence (ready for review, not sent): if the selected target identities are already known from prior people\_search/project results, call mode="add\_targets" with the actual target\_user\_ids; if the identities are missing, ask for them once but do not let the tool plan stop at ask\_user — include the contingent follow-on project\_action steps you will run after identities are supplied. The concrete batch sequence is: add\_targets, mode="targets" to get project\_target\_id/target\_user\_id rows, fetch relationship detail/social proximity for warm-intro candidates, mode="recipient\_emails" for each no-confirmed-intro target before email fallback, mode="generate\_templates" or mode="update\_templates", mode="generate\_messages", then mode="targets" again to read delivery\_preview.subject/body for review. For confirmed warm-intro targets, save connector-specific referral/direct drafts only with real connector names or ids from tool results. For no-confirmed-intro targets, ask for Gmail connection/manual email if recipient\_emails finds no option. For more than 3 targets, use the template/generate\_messages path instead of hand-writing every final message; bracketed guidance belongs in that template/prompt path only. Do not activate or send until the user explicitly approves delivery.
\- mode="list" (read-only): List active projects and conversation sessions for the acting user, including search-only drafts and standalone Carl/Claude/MCP conversations that have not become full shortlist projects yet. Use this when an MCP session needs to find the project\_id or agent\_session\_id before inspecting targets or metrics. Pass \`search\` to narrow by project title, description, or source conversation/session labels (for example search="Claude" for Claude-originated sessions/projects, or search="AI founders" for matching project titles). Set \`include\_archived:true\` to include archived rows, or \`archived:true\` / \`archived:false\` for archived-only / active-only. When \`agent\_session\_id\` is bound to a project, the response includes \`current\_session\_project\` / \`current\_session\_project\_id\` even if that project would otherwise be hidden by generic list filters such as archived status.
\- mode="status" (read-only): Fetch one project by \`project\_id\`. If the caller passes \`agent\_session\_id\` and the session is already bound to a project, \`project\_id\` can be omitted.
\- mode="targets" (read-only): List active included project targets (the user-facing project shortlist), with outreach status, reachability, correspondence summary, and pagination. For email/Gmail targets each row includes \`delivery\_preview\` { subject, body } — the EXACT email subject and final link-expanded body the recipient will receive. Always show the user this \`delivery\_preview.subject\` (not just the message body) before any send/activate so the subject is never sent unseen; the body in \`delivery\_preview\` already has links resolved and is the canonical send copy.
outreach\_status meanings: "pending" = drafted/awaiting send; "queued\_send" = the user already queued THIS single target for immediate delivery (e.g. via the app "Send now" action) and it is in flight — treat it like "sending": do not draft or send to it again, do not include it in a bulk activate, and poll/report rather than re-deliver. "sending" = actively delivering; "contacted"/"referral\_contacted" = already delivered; "failed"/"daily\_limit\_reached" = see the daily-cap note below.
\- mode="recipient\_emails" (read-mostly): Resolve selectable Gmail recipient email options for one project target. Pass \`target\_user\_id\`; no separate enrichment flag is needed for the normal provider-backed pass. This uses the same enrichment-backed picker as the product UI and may run a paid provider lookup when no recent usable email exists. Set \`linkedin\_lookup:true\` only when the user explicitly wants Super Carl to attempt a LinkedIn contact-info lookup; that returns immediately with \`linkedin\_email\_lookup\` task progress and will not stack duplicate active lookups. The \`email\_enrichment\` / \`email\_resolution.email\_enrichment\` summary tells you whether research ran, found a stronger email, was skipped by cache/confident existing evidence, or has LinkedIn lookup in progress. Returned sources are presentation-safe, e.g. your own synced Gmail is labeled "Synced Gmail" while provider/Gmail-from-other-users evidence is labeled "Sourced provider"; raw provider names are not exposed. The user may also provide a valid email address that is not in the returned options; pass that exact address as \`recipient\_email\` when saving the project draft.
\- mode="metrics" (read-only): Fetch outreach metrics including total targets, messages sent, responses, response\_rate, schedule-link click rate, and status counts.
LinkedIn daily-send cap visibility: project list/status/metrics responses can include \`delivery\_stall\` with \`code="linkedin\_daily\_dm\_limit\_reached"\`, \`limit\` (normally 50), \`pending\_count\`, and \`resume\_at\`. Treat that as a scheduled daily-limit wait, not a permanent failure. If \`resume\_at\` is in the future, tell the user when delivery is scheduled to resume. If \`resume\_at\` is past or absent, say the stalled LinkedIn sends are eligible to resume automatically when the worker/queue claims them; do not bulk-retry those daily-limit rows. Generic \`outreach\_status="failed"\` LinkedIn rows without that explicit stall are different and may require retry.
\- mode="send\_readiness" (read-only): Fetch the same aggregate send-confirm readiness used by the project UI: ready target count, previewed/not\_previewed/edited/stale breakdown, stale target ids, and delivery-channel buckets.
\- mode="add\_targets" (mutating): Add people to the project shortlist after the user asks to add/save/shortlist the returned people. Pass \`target\_user\_ids\` (or one \`target\_user\_id\`); no separate \`user\_confirmed\` flag is required for this save-to-shortlist action. If the current in-product conversation or \`agent\_session\_id\` is not bound to a project yet, this creates/uses that current conversation/session project with \`quick\_text\` by default; pass \`engagement\_mode:"schedule\_live"\` only when the user asked for scheduling links.
\- mode="remove\_targets" (mutating): Remove people from the project shortlist by \`target\_user\_ids\` (or one \`target\_user\_id\`) and \`user\_confirmed:true\`. Pass \`remove\_all:true\` only when the user explicitly asks to clear the shortlist.
\- mode="retry\_failed\_linkedin\_sends" (mutating): Bulk retry failed LinkedIn project targets that are not explicit daily-limit waits. Pass \`user\_confirmed:true\` after the user asks to retry failures. This action deliberately skips rows whose \`delivery\_stall.code\` is \`linkedin\_daily\_dm\_limit\_reached\` or whose error message is the daily-50 cap; those should wait for automatic resume instead of being resent manually.
\- mode="rename" (mutating): Rename a project. Pass \`title\` and \`user\_confirmed:true\`.
\- mode="update\_engagement\_mode" (mutating): Switch the project engagement mode before delivery. Pass \`engagement\_mode\` as \`quick\_text\` or \`schedule\_live\` plus \`user\_confirmed:true\`. \`async\_call\`/voice-call mode is not supported through MCP.
\- mode="update\_templates" (mutating): Update saved project templates/prompts. Pass one or more template fields and \`user\_confirmed:true\`. Use \`email\_subject\_template\` for the Gmail/email subject used across generated email targets, \`outreach\_message\_prompt\` for reusable copy structure and voice rules, and \`outreach\_personalization\_prompt\` for per-recipient evidence/style guidance. Set \`clear\_personalization:true\` when regenerated target messages should be cleared.
\- mode="generate\_templates" (mutating): Generate or regenerate a saved template/prompt against the project context. Pass \`template\_type\` and \`user\_confirmed:true\`. Supported template\_type values: email\_subject\_template, outreach\_message\_prompt, engagement\_meta\_prompt, engagement\_prompt, pitch, referral\_intro\_prompt, referral\_forward\_note\_prompt, generalize\_message\_to\_template. Outreach/referral template generation requires a stored or supplied outreach intent; if missing, ask what the outreach is about and pass outreach\_intent\_type plus outreach\_intent\_description. For generalize\_message\_to\_template, pass \`message\`. Use this template/prompt path when the user wants reusable copy or is working across more than 3 targets; bracketed guidance belongs here, not in per-target final drafts.
\- mode="generate\_messages" (mutating): Generate personalized messages against saved project templates for selected project target row UUIDs (\`target\_ids\`) or one target user UUID (\`target\_user\_id\`). Pass \`user\_confirmed:true\`. Personalized message generation requires a stored or supplied outreach intent; if the API returns code="OUTREACH\_INTENT\_REQUIRED", ask what the outreach is about and retry with outreach\_intent\_type plus outreach\_intent\_description. Use this for batches above 3 targets instead of hand-writing repeated copy. This drafts/generates and saves project target messages; it does not deliver messages. After success, surface the returned \`project\_url\` whenever present so the user can open the project. Before review or send, call mode="targets" to read each email target's \`delivery\_preview\` { subject, body } and show the user BOTH the email subject and the final body (subject is never auto-shown otherwise and must not be sent unseen). If warnings include code="personalization\_incomplete", regenerate or edit the flagged targets before presenting drafts for approval. If generated drafts are clearly off-brief, for example wrong voice/signature, generic boilerplate, copied bios, unresolved placeholders, wrong CTA, or unsupported details, call super\_carl\_action action\_id="report\_feedback" once with tool\_name="project\_action", expected\_outcome, and observed\_outcome, then continue by regenerating or saving reviewed corrected drafts instead of only saying Super Carl failed. After the user reviews and approves project delivery, use mode="send\_readiness" and then mode="activate" rather than looping send\_communication for every project target.
\- mode="update\_message" (mutating): Save an exact reviewed-later draft message for one existing project target. Pass a UUID from mode="targets": either \`project\_target\_id\` / \`assignment\_target\_id\` (the assignment\_targets row id) or \`target\_user\_id\` (the person/user id), plus \`message\` and \`user\_confirmed:true\`. Do not pass names, handles, row numbers, company names, search ids, or project titles as ids; call mode="targets" first if you need ids. Use \`review\_action:"save"\` for pending review, or \`review\_action:"approve"\` only when the user explicitly approved that target message. Optionally pass \`contact\_channel\` and \`recipient\_email\` to preserve the intended delivery route; \`recipient\_email\` may be either one returned by mode="recipient\_emails" or a valid address explicitly supplied by the user. This saves draft state on the project and does not deliver messages. Use send\_communication only for standalone channel precheck/draft/send workflows outside bulk project review/activation, including one-target-at-a-time review flows where the user explicitly approves sending just that target now.
\- mode="activate" (mutating/destructive): Start project delivery after the user explicitly approves sending reviewed project outreach. Pass \`user\_confirmed:true\`. If the user explicitly approves sending existing saved drafts, pending\_approval is no longer a reason to stop for Super Carl direct targets; call mode="targets", approve unchanged drafts with mode="update\_message" review\_action="approve" when needed, then send\_readiness and activate. This maps to the product activation flow: eligible included targets are marked for dispatch, the project becomes active, LinkedIn daily caps are handled by the worker/queue, and remaining sends resume automatically as capacity opens.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"list",\
"status",\
"targets",\
"recipient\_emails",\
"metrics",\
"send\_readiness",\
"add\_targets",\
"remove\_targets",\
"retry\_failed\_linkedin\_sends",\
"rename",\
"update\_engagement\_mode",\
"update\_templates",\
"generate\_templates",\
"generate\_messages",\
"update\_message",\
"activate"\
\],
"description": "Project operation to perform."
},
"project\_id": {
"type": "string",
"description": "Project UUID. In active in-product chat or an MCP session with a bound project, omit this to use the current linked project."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"limit": {
"type": "number",
"description": "List/targets page size. Server caps project targets at 100."
},
"offset": {
"type": "number",
"description": "List/targets pagination offset."
},
"status": {
"type": "string",
"description": "For mode=\\"list\\": optional project status filter."
},
"search": {
"type": "string",
"description": "For mode=\\"list\\": optional text filter over project title, description, and source conversation/session labels such as Claude."
},
"include\_archived": {
"type": "boolean",
"description": "For mode=\\"list\\": include archived projects."
},
"archived": {
"type": "boolean",
"description": "For mode=\\"list\\": when true returns archived-only rows; when false returns active-only rows."
},
"include\_searches": {
"type": "boolean",
"description": "For mode=\\"list\\": include search-only projects with no targets yet."
},
"include\_conversations": {
"type": "boolean",
"description": "For mode=\\"list\\": include standalone conversation sessions that are not linked to an assignment. Defaults to true for MCP."
},
"include\_targets": {
"type": "boolean",
"description": "For mode=\\"status\\": include targets inline."
},
"include\_mutuals": {
"type": "boolean",
"description": "For mode=\\"targets\\": include mutual connection metadata when available."
},
"title": {
"type": "string",
"description": "For mode=\\"rename\\": new project title."
},
"engagement\_mode": {
"type": "string",
"enum": \[\
"quick\_text",\
"schedule\_live"\
\],
"description": "For mode=\\"update\_engagement\_mode\\": project engagement mode. MCP supports quick\_text and schedule\_live only; async\_call is disabled."
},
"engagement\_mode\_schedule\_live\_duration": {
"type": "number",
"description": "For mode=\\"update\_engagement\_mode\\" with schedule\_live: optional meeting duration in minutes."
},
"outreach\_message\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved outreach-message template, including reusable copy structure and voice/signature rules."
},
"email\_subject\_template": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved Gmail/email subject template used across email targets. Supports \[HostName\], \[HostFirstName\], \[First Name\], \[Full Name\], \[Company\], and matching {{sender\_name}}/{{recipient\_name}} macros."
},
"engagement\_meta\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved engagement/meta prompt."
},
"engagement\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved engagement prompt."
},
"referral\_intro\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved prompt for connector/referral intro messages."
},
"referral\_forward\_note\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\": saved prompt for referral-forward notes."
},
"outreach\_intent\_type": {
"type": "string",
"description": "For mode=\\"generate\_templates\\" or mode=\\"generate\_messages\\": selected outreach intent type, such as hiring\_candidate, raising\_capital, finding\_customers, product\_feedback, reaching\_hiring\_manager, or custom."
},
"outreach\_intent\_description": {
"type": "string",
"description": "For mode=\\"generate\_templates\\" or mode=\\"generate\_messages\\": concise recipient-facing description of what this outreach is about. Required for custom intent and required when no intent is stored."
},
"outreach\_personalization\_prompt": {
"type": "string",
"description": "For mode=\\"update\_templates\\", mode=\\"generate\_templates\\", or mode=\\"generate\_messages\\": user-editable guidance for per-recipient personalization and style, e.g. cite verified recent posts or shared context only when strongly related."
},
"clear\_personalization": {
"type": "boolean",
"description": "For mode=\\"update\_templates\\": clear generated target messages so they can be regenerated."
},
"template\_type": {
"type": "string",
"enum": \[\
"email\_subject\_template",\
"outreach\_message\_prompt",\
"engagement\_meta\_prompt",\
"engagement\_prompt",\
"pitch",\
"referral\_intro\_prompt",\
"referral\_forward\_note\_prompt",\
"generalize\_message\_to\_template"\
\],
"description": "For mode=\\"generate\_templates\\": template/prompt type to generate."
},
"user\_input": {
"type": "string",
"description": "For engagement\_meta\_prompt generation: optional user guidance."
},
"message": {
"type": "string",
"description": "For generalize\_message\_to\_template: personalized message to generalize into the saved template. For mode=\\"update\_message\\": exact target draft text to save."
},
"message\_source": {
"type": "string",
"enum": \[\
"ai\_generated",\
"user\_edited"\
\],
"description": "For mode=\\"update\_message\\": source marker for the saved draft. Use ai\_generated for agent-written drafts and user\_edited for user-edited text."
},
"review\_action": {
"type": "string",
"enum": \[\
"save",\
"approve"\
\],
"description": "For mode=\\"update\_message\\": save keeps the target pending review; approve marks it approved only after explicit user approval."
},
"contact\_channel": {
"type": "string",
"description": "For mode=\\"update\_message\\": intended delivery channel. One of gmail\_send, linkedin\_send\_message, x\_send\_message, instagram\_send\_message, or supercarl\_direct\_message. Set this to the channel the user asked for (e.g. instagram\_send\_message when they want to reach the target on Instagram) so the saved draft routes to that channel; it is only honored when the target is reachable on that channel."
},
"recipient\_email": {
"type": "string",
"description": "For mode=\\"update\_message\\" with Gmail delivery: selected recipient email, either from mode=\\"recipient\_emails\\" or explicitly supplied by the user."
},
"linkedin\_lookup": {
"type": "boolean",
"description": "For mode=\\"recipient\_emails\\": optionally queue a LinkedIn contact-info email lookup. Defaults false and should only be true when explicitly requested."
},
"project\_target\_id": {
"type": "string",
"description": "For mode=\\"update\_message\\": project target row id from mode=\\"targets\\"."
},
"target\_ids": {
"type": "array",
"description": "For mode=\\"generate\_messages\\": project target row ids to regenerate. Omit for all targets needing messages.",
"items": {
"type": "string"
}
},
"target\_user\_ids": {
"type": "array",
"description": "For mode=\\"add\_targets\\" or mode=\\"remove\_targets\\": person/user ids to add to or remove from the project shortlist. In in-product chat, numeric references from the prior ranked assistant list, such as \\"17\\", may be passed and will be resolved against the current conversation.",
"maxItems": 100,
"items": {
"type": "string"
}
},
"target\_user\_id": {
"type": "string",
"description": "For mode=\\"add\_targets\\", mode=\\"remove\_targets\\", mode=\\"recipient\_emails\\", mode=\\"generate\_messages\\", or mode=\\"update\_message\\": one target person/user UUID. Do not pass display names or company names."
},
"remove\_all": {
"type": "boolean",
"description": "For mode=\\"remove\_targets\\": remove every active included target from the project shortlist. Use only after explicit user confirmation."
},
"persist\_target": {
"type": "boolean",
"description": "For mode=\\"generate\_messages\\" with target\_user\_id: whether to persist a project target. Defaults true."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for higher-impact mutating modes: remove\_targets, rename, update\_engagement\_mode, update\_templates, generate\_templates, generate\_messages, update\_message, activate. Not required for add\_targets when the user directly asked to add/save people to the shortlist."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

project\_google\_sheet\_syncUse project\_read mode="google\_sheet\_sync\_status" for read-only Google Sheet sync status. Create, update, inspect, and refresh a Super Carl-owned Google Sheet for a project. The sheet is initially shared with the requesting user primary email as an editor, and editors can reshare it when Google Workspace policy allows. Use this after search/list enrichment, shortlist updates, or outreach draft updates when the user asks to share/update a spreadsheet.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"start\_or\_update",\
"status",\
"force\_sync",\
"pause",\
"resume",\
"disable"\
\],
"description": "Google Sheet sync operation to perform."
},
"project\_id": {
"type": "string",
"description": "Project id. Omit in active in-product chat or MCP session when the current project can be resolved."
},
"agent\_session\_id": {
"type": "string",
"description": "MCP agent session id. Pass this when syncing a sheet from a session-bound project and project\_id is omitted."
},
"projectId": {
"type": "string",
"description": "Alias for project\_id."
},
"assignment\_id": {
"type": "string",
"description": "Legacy alias for project\_id."
},
"assignmentId": {
"type": "string",
"description": "Legacy alias for project\_id."
},
"campaign\_id": {
"type": "string",
"description": "Legacy alias for project\_id."
},
"campaignId": {
"type": "string",
"description": "Legacy alias for project\_id."
},
"sync\_id": {
"type": "string",
"description": "Google Sheet sync id. Optional for force/pause/resume/disable when project\_id can resolve the latest sync."
},
"data\_sets": {
"type": "array",
"description": "Project data tabs to include. Use selected\_targets for saved shortlist/workflow rows; use top\_results for full search results.",
"items": {
"type": "string",
"enum": \[\
"selected\_targets",\
"top\_results"\
\]
},
"maxItems": 2
},
"data\_set": {
"type": "string",
"enum": \[\
"selected\_targets",\
"top\_results"\
\],
"description": "Single data-set alias for data\_sets."
},
"top\_results\_limit": {
"type": "number",
"description": "Top result rows to sync when top\_results is included. Defaults to 25 and service caps the value."
},
"include\_match\_reasons": {
"type": "boolean",
"description": "Include match-reason columns."
},
"include\_status": {
"type": "boolean",
"description": "Include outreach/status columns."
},
"include\_experiences": {
"type": "boolean",
"description": "Include experience-history columns."
},
"include\_posts": {
"type": "boolean",
"description": "Include post/activity columns."
},
"include\_personalized\_message": {
"type": "boolean",
"description": "Include personalized outreach message column."
},
"personalized\_message\_mode": {
"type": "string",
"enum": \[\
"only\_if\_present",\
"generate"\
\],
"description": "Whether sync should include only existing messages or generate missing messages during sync where supported."
},
"include\_professional\_email": {
"type": "boolean",
"description": "Include professional email/contact-path column; this may run enrichment and spend credits."
},
"force\_new\_sync": {
"type": "boolean",
"description": "For start\_or\_update: create a new output spreadsheet instead of reusing the active sync."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for mutating modes. The current user request must explicitly ask to create/update/sync/pause/resume/disable the sheet."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

contacts\_exportEstimate, start, and check a dedicated account-level export of all synced Super Carl contacts to a Google Sheet. This is not a project export. It writes resolved/searchable contacts plus unresolved per-source review tabs, and returns only task/status metadata rather than raw rows.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"estimate",\
"start",\
"status",\
"latest"\
\],
"description": "Contact export operation. Use estimate first, start after user confirmation, and status/latest to check progress."
},
"export\_id": {
"type": "string",
"description": "Contact export run id returned by mode=\\"start\\". Required for mode=\\"status\\" unless checking latest."
},
"providers": {
"type": "array",
"description": "Synced sources to include. Defaults to all supported sources.",
"items": {
"type": "string",
"enum": \[\
"linkedin",\
"gmail",\
"contacts",\
"x",\
"instagram"\
\]
},
"maxItems": 5
},
"field\_groups": {
"type": "array",
"description": "Default contact-centered field groups. Defaults to identity, networks, email, relationship, and match\_status.",
"items": {
"type": "string",
"enum": \[\
"identity",\
"networks",\
"email",\
"relationship",\
"match\_status"\
\]
},
"maxItems": 5
},
"optional\_field\_groups": {
"type": "array",
"description": "Opt-in richer profile field groups. Defaults to empty; these are not included unless explicitly selected.",
"items": {
"type": "string",
"enum": \[\
"profile\_summary",\
"profile\_location",\
"profile\_metrics",\
"profile\_picture",\
"profile\_skills",\
"profile\_experience\_summary",\
"profile\_experiences\_json",\
"profile\_education\_json",\
"profile\_company\_metadata",\
"profile\_social\_urls",\
"profile\_activity"\
\]
},
"maxItems": 11
},
"include\_email\_enrichment": {
"type": "boolean",
"description": "Whether to enrich missing professional emails. Defaults true; local tests can disable it to avoid provider calls."
},
"include\_unresolved": {
"type": "boolean",
"description": "Whether to include unresolved per-source review tabs. Defaults true."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for mode=\\"start\\"."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

contacts\_reconcileNormalize and reconcile user-supplied contact spreadsheet rows into Super Carl contacts. Use this when an agent is working from a contact export/re-upload sheet and needs the same incoming/review workflow the user has in-product: preview normalized rows, apply reviewed batches of up to 100, keep likely matches as candidates, page compact/minimal review rows, bulk-confirm or bulk-reject up to 100 reviewed entities, ignore/restore entities, and finalize the run. This tool uses the public /api/v1/contacts/reconciliation API underneath, so API and MCP behavior stay aligned.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"schema",\
"start\_run",\
"preview\_batch",\
"apply\_batch",\
"status",\
"finalize",\
"list\_review",\
"get\_candidates",\
"confirm\_candidate",\
"bulk\_confirm\_candidates",\
"bulk\_reject\_candidates",\
"bulk\_mark\_needs\_review",\
"bulk\_ignore\_entities",\
"bulk\_restore\_entities",\
"mark\_needs\_review",\
"reject\_candidate",\
"ignore\_entity",\
"restore\_entity"\
\],
"description": "Operation to perform. Start with schema, then start\_run, preview\_batch, apply\_batch, review actions, and finalize."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as."
},
"run\_id": {
"type": "string",
"description": "Reconciliation run id returned by mode=\\"start\_run\\". Required for preview/apply/status/finalize."
},
"source\_label": {
"type": "string",
"description": "Human-readable source label for a new run, for example Peter contact reupload June 2026."
},
"rows": {
"type": "array",
"minItems": 1,
"maxItems": 100,
"description": "Normalized spreadsheet rows. Maximum 100 per preview/apply call.",
"items": {
"type": "object",
"additionalProperties": true,
"required": \[\
"external\_row\_id"\
\],
"properties": {
"external\_row\_id": {
"type": "string",
"description": "Stable row id unique within a reconciliation run. A spreadsheet tab + row number is a good default."
},
"source\_sheet": {
"type": "string",
"description": "Source spreadsheet tab name such as Confirmed Contacts, Likely Matches, Unresolved Owned Contacts, Observed X Followers, or Observed IG Followers."
},
"source\_row\_number": {
"type": "number"
},
"display\_name": {
"type": "string"
},
"carl\_contact\_id": {
"type": "string",
"description": "Super Carl user/contact id when the export row already had one."
},
"carl\_profile\_url": {
"type": "string"
},
"linkedin\_url": {
"type": "string"
},
"x\_username": {
"type": "string"
},
"instagram\_username": {
"type": "string"
},
"primary\_email": {
"type": "string"
},
"imported\_phone": {
"type": "string"
},
"current\_title": {
"type": "string"
},
"current\_company": {
"type": "string"
},
"relationship\_flags": {
"type": "array",
"items": {
"type": "string"
}
},
"sheet\_match\_status": {
"type": "string",
"enum": \[\
"resolved",\
"likely\_match",\
"unresolved"\
\],
"description": "Use resolved for already-confirmed export rows, likely\_match for candidate matches, and unresolved for owned data or observed social rows that should not be silently confirmed."
},
"sheet\_match\_score": {
"type": "number"
},
"owned\_fields": {
"type": "array",
"items": {
"type": "string"
},
"description": "Fields supplied by the user or their source sheet, for example primary\_email, imported\_phone, x\_username, instagram\_username."
},
"enriched\_fields": {
"type": "array",
"items": {
"type": "string"
},
"description": "Fields from enrichment/public profile data. These remain provenance, not user-owned contact data."
},
"notes": {
"type": "string"
}
}
}
},
"batch\_index": {
"type": "number",
"description": "Optional zero-based batch index for auditability."
},
"options": {
"type": "object",
"additionalProperties": true,
"properties": {
"allow\_identity\_resolution": {
"type": "boolean",
"description": "Apply-only option. When true, Super Carl may use bounded server-side identity resolution before resolving rows."
},
"identity\_resolution\_limit": {
"type": "number",
"description": "Maximum provider-backed identity resolutions for this batch/run. Defaults server-side to a small cap."
}
}
},
"bucket": {
"type": "string",
"enum": \[\
"approved",\
"likely\_match",\
"needs\_review",\
"unresolved",\
"ignored"\
\],
"description": "Review bucket filter for mode=\\"list\_review\\"."
},
"entity\_id": {
"type": "string",
"description": "Contact review entity id for candidate/review mutation modes."
},
"entity\_ids": {
"type": "array",
"maxItems": 100,
"items": {
"type": "string"
},
"description": "Contact review entity ids for bulk review mutation modes. Maximum 100 per call."
},
"candidate\_user\_id": {
"type": "string",
"description": "Super Carl user id to confirm for mode=\\"confirm\_candidate\\"."
},
"candidate\_snapshot": {
"type": "object",
"additionalProperties": true,
"description": "Optional candidate evidence snapshot to store with confirmation."
},
"review\_items": {
"type": "array",
"maxItems": 100,
"description": "Optional per-entity bulk review items. For bulk\_confirm\_candidates, candidate\_user\_id may be omitted to confirm the stored proposed/top candidate from list\_review.",
"items": {
"type": "object",
"additionalProperties": true,
"required": \[\
"entity\_id"\
\],
"properties": {
"entity\_id": {
"type": "string"
},
"candidate\_user\_id": {
"type": "string"
},
"candidate\_snapshot": {
"type": "object",
"additionalProperties": true
}
}
}
},
"query": {
"type": "string",
"description": "Optional candidate search query for mode=\\"get\_candidates\\"."
},
"limit": {
"type": "number"
},
"offset": {
"type": "number"
},
"response\_verbosity": {
"type": "string",
"enum": \[\
"compact",\
"minimal",\
"detailed"\
\],
"description": "Projection for mode=\\"list\_review\\". Minimal is the MCP default. Use compact for 100-row review pages; detailed returns the legacy hydrated row shape."
},
"minimal\_fields": {
"type": "boolean",
"description": "Alias for response\_verbosity:\\"minimal\\" on mode=\\"list\_review\\"."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for apply\_batch, finalize, confirm\_candidate, bulk review modes, and review mutation modes."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"mode"\
\],
"additionalProperties": false
}

enrich\_contactsRelease verified work emails for a short, already-vetted list of Super Carl people. people\_search intentionally returns reachability booleans only (has work email, has personal email) rather than raw addresses; enrich\_contacts is the explicit, user-confirmed, credit-metered release path once the user has reviewed a shortlist. Already-known and cached emails are returned for free; only genuinely missing addresses are priced as provider lookups, estimated first and billed through the standard email-enrichment credit path on mode="run".

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"estimate",\
"run"\
\],
"description": "Use estimate first to price provider lookups, then run with user\_confirmed=true after the user approves the estimated credit cost. Defaults to estimate."
},
"person\_ids": {
"type": "array",
"minItems": 1,
"maxItems": 25,
"items": {
"type": "string"
},
"description": "Stable Super Carl person ids — the target\_user\_ids returned by people\_search rows, project targets, or people\_lookup\_batch. Maximum 25 per call."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for mode=\\"run\\"."
},
"minimum\_confidence": {
"type": "string",
"enum": \[\
"usable",\
"validated"\
\],
"description": "Minimum email confidence to accept. \\"validated\\" (default) only returns verified/validated addresses and spends a provider lookup to upgrade weaker cached candidates; \\"usable\\" accepts any usable cached address and avoids provider spend when one already exists."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
}
},
"required": \[\
"person\_ids"\
\],
"additionalProperties": false
}

x\_instagram\_syncInspect the current X/Instagram source-sync state or queue a user-confirmed refresh. Use mode="status" for read-only diagnostics after or alongside get\_product\_help topic="x\_instagram\_sync". Use mode="refresh" only when the user explicitly asks to refresh or resync X/Instagram and has confirmed the action; pass user\_confirmed=true. If the result says the browser session must be reconnected, do not retry refresh in a loop. Tell the user to open X/Instagram in the same Chrome profile, sign in, confirm Super Carl extension site access, then reconnect from Integrations.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"status",\
"refresh"\
\],
"description": "status is read-only. refresh queues a new source-sync run and requires user\_confirmed=true."
},
"platform": {
"type": "string",
"enum": \[\
"x",\
"instagram",\
"all"\
\],
"description": "Which source-sync integration to inspect or refresh."
},
"user\_confirmed": {
"type": "boolean",
"description": "Required true for mode=\\"refresh\\" after the user explicitly confirms the refresh request."
}
},
"required": \[\
"mode",\
"platform"\
\],
"additionalProperties": false
}

watch\_signalsUse watch\_signals\_read for read-only role\_packs/status/hits/evidence/delivery\_status calls. Hosted Scan My Network watch primitive for long-running agent workflows. Use this when the user wants Super Carl to keep checking a durable source over time, such as a spreadsheet/watch list, their own profile and posts, a competitor set, job postings, employee profile changes, or company/people lists.

Primary flows: create a watch with mode="create"; inspect active configs with mode="status"; fetch new people/company/job/post signals with mode="hits"; fetch inspectable proof for a hit with mode="evidence"; check notification/callback delivery with mode="delivery\_status"; queue a manual scan with mode="run\_now"; pause/resume when the user changes budget or intent.

Every watch is anchored to a Super Carl project\_id. If project\_id is omitted on create, Super Carl creates a Scan My Network project and returns it. When this tool is called from an active MCP conversation, keep the provided agent\_session\_id/conversation\_id on the create/update call; Super Carl converts the existing conversation/project into a Scan My Network prompt project and stores the final tool calls plus related search activity as the watch plan. Do not start a nested planner or sub-MCP flow. Use delivery\_channels:\["agent\_webhook"\] plus callback\_policy when an external agent should receive trackback/webhook updates; use project\_feed/app\_push/email\_digest for in-product updates. Hits carry match\_reasons, evidence citations, message\_context, and social\_proximity so later project\_action or send\_communication calls can draft outreach that cites why the person surfaced, for example because they liked the user's post, engaged with a competitor, changed roles, or has a warm intro path.

Role/intent matters. Set role\_intent to gtm, sales, founder, recruiter, job\_seeker, investor, bd, networking, or general so future watch execution and outreach prompts can adapt to the user's goal. Do not claim the watch worker has completed a scan until run/hit status reports say so.

Session tracking: pass agent\_session\_id from agent\_session.start/list when you have one. Calls without a session are automatically grouped into an implicit Super Carl MCP session for this caller/client so the activity can appear on Home.

{
"type": "object",
"properties": {
"mode": {
"type": "string",
"enum": \[\
"create",\
"role\_packs",\
"update",\
"status",\
"hits",\
"evidence",\
"delivery\_status",\
"run\_now",\
"pause",\
"resume",\
"snooze\_hit",\
"dismiss\_hit",\
"promote\_hit"\
\],
"description": "Operation to perform."
},
"project\_id": {
"type": "string",
"description": "Super Carl project id. Omit on create to create a Scan My Network project."
},
"agent\_session\_id": {
"type": "string",
"description": "Optional Super Carl MCP agent session id returned by agent\_session.start/list. Pass this on every related call to group searches, sends, targets, and link engagement into one Super Carl conversation."
},
"conversation\_backed": {
"type": "boolean",
"description": "True when converting an existing conversation/MCP session into a watch without starting a nested planner."
},
"watch\_config\_id": {
"type": "string",
"description": "Watch config id returned by create/status."
},
"watch\_id": {
"type": "string",
"description": "Alias for watch\_config\_id."
},
"title": {
"type": "string",
"description": "Project/watch title for mode=\\"create\\" or mode=\\"update\\"."
},
"watch\_prompt": {
"type": "string",
"description": "Natural-language watch instruction, e.g. \\"watch people who liked my competitor posts and surface warm intro paths\\"."
},
"role\_intent": {
"type": "string",
"enum": \[\
"gtm",\
"founder",\
"sales",\
"job\_seeker",\
"recruiter",\
"investor",\
"bd",\
"networking",\
"general"\
\],
"description": "User role/intent pack used to tune signals and downstream outreach."
},
"role\_pack\_key": {
"type": "string",
"description": "Optional stable role pack key. Defaults to role\_intent."
},
"role\_pack\_version": {
"type": "number",
"description": "Optional role pack version. Defaults to 1."
},
"source\_kind": {
"type": "string",
"enum": \[\
"freeform\_scope",\
"spreadsheet",\
"account\_list",\
"network\_scope",\
"watch\_list",\
"owner\_profile",\
"owner\_posts",\
"owned\_audience",\
"competitor\_set",\
"company",\
"people\_list",\
"job\_search"\
\],
"description": "Primary source kind when sources is omitted."
},
"sources": {
"type": "array",
"description": "Durable watch inputs such as Google Sheet URLs, watch-list ids, competitor names, owner\_profile, owner\_posts, company ids, or freeform scopes.",
"items": {
"type": "object",
"properties": {
"source\_kind": {
"type": "string",
"enum": \[\
"freeform\_scope",\
"spreadsheet",\
"account\_list",\
"network\_scope",\
"watch\_list",\
"owner\_profile",\
"owner\_posts",\
"owned\_audience",\
"competitor\_set",\
"company",\
"people\_list",\
"job\_search"\
\]
},
"label": {
"type": "string"
},
"value": {
"type": "string"
},
"url": {
"type": "string"
},
"external\_id": {
"type": "string"
},
"notes": {
"type": "string"
}
},
"additionalProperties": true
}
},
"signal\_types": {
"type": "array",
"description": "Signal lanes to evaluate. If omitted, Super Carl infers lanes from sources.",
"items": {
"type": "string",
"enum": \[\
"posts",\
"liked\_my\_post",\
"competitor\_engagement",\
"role\_change",\
"jobs",\
"employee\_post",\
"company\_growth",\
"hiring\_spike",\
"warm\_intro",\
"follow\_up"\
\]
}
},
"scope": {
"type": "object",
"description": "Optional structured filters such as companies, titles, locations, connection degree, freshness windows, or competitor post constraints.",
"additionalProperties": true
},
"cadence": {
"type": "object",
"description": "Scheduling policy such as digest\_mode, min\_interval\_hours, or run\_after\_ingest\_cadence.",
"additionalProperties": true
},
"freshness\_policy": {
"type": "object",
"description": "Source freshness constraints. Use this to capture weekly employee-profile cadence vs daily jobs/posts cadence.",
"additionalProperties": true
},
"delivery\_channels": {
"type": "array",
"description": "Notification/callback channels. project\_feed is always retained; agent\_webhook is the external-agent trackback channel.",
"items": {
"type": "string",
"enum": \[\
"project\_feed",\
"app\_push",\
"email\_digest",\
"agent\_webhook",\
"mcp\_stream"\
\]
}
},
"notification\_policy": {
"type": "object",
"description": "Notification policy including delivery\_channels and digest\_mode.",
"additionalProperties": true
},
"callback\_policy": {
"type": "object",
"description": "Agent callback policy for delivery\_channels containing agent\_webhook, such as callback\_id, mcp\_connection\_id, and event\_types.",
"additionalProperties": true
},
"credit\_policy": {
"type": "object",
"description": "Credit policy. Phase 1 targets preview\_search cost semantics and pauses when credits are exhausted.",
"additionalProperties": true
},
"action\_policy": {
"type": "object",
"description": "Action policy. Defaults to add\_to\_review\_queue and never\_send\_without\_approval.",
"additionalProperties": true
},
"final\_tool\_calls": {
"type": "array",
"description": "Optional final search/tool calls selected by the conversation loop for replay by scheduled watch runs.",
"items": {
"type": "object",
"additionalProperties": true
}
},
"related\_search\_activity\_ids": {
"type": "array",
"description": "Search activity ids from the current conversation that explain the final watch plan.",
"items": {
"type": "string"
}
},
"search\_summaries": {
"type": "array",
"description": "Compact summaries of the final searches shown in the watch UI and notification previews.",
"items": {
"type": "object",
"additionalProperties": true
}
},
"source\_result\_preview\_metadata": {
"type": "object",
"description": "Optional source/result preview metadata from the conversation-backed prompt run.",
"additionalProperties": true
},
"evidence\_items": {
"type": "array",
"description": "Optional concrete evidence anchors for the final watch plan, such as exact posts, job postings, role changes, companies, or warm paths that justify the prompt.",
"items": {
"type": "object",
"additionalProperties": true
}
},
"primary\_evidence\_id": {
"type": "string",
"description": "Optional id of the primary evidence item that best explains the watch plan."
},
"status": {
"type": "string",
"enum": \[\
"draft",\
"active",\
"paused",\
"error",\
"archived"\
\],
"description": "Watch status for create/update."
},
"state": {
"type": "string",
"enum": \[\
"new",\
"notified",\
"reviewed",\
"added\_to\_project",\
"drafted",\
"dismissed",\
"snoozed",\
"stale"\
\],
"description": "For mode=\\"hits\\": optional hit state filter."
},
"signal\_hit\_id": {
"type": "string",
"description": "For mode=\\"evidence\\", mode=\\"promote\_hit\\", mode=\\"dismiss\_hit\\", or mode=\\"snooze\_hit\\": signal hit id."
},
"snoozed\_until": {
"type": "string",
"description": "For mode=\\"snooze\_hit\\": ISO timestamp until which the hit should be snoozed."
},
"citation\_id": {
"type": "string",
"description": "For mode=\\"evidence\\": citation id to fetch from a hit."
},
"delivery\_channel": {
"type": "string",
"enum": \[\
"project\_feed",\
"app\_push",\
"email\_digest",\
"agent\_webhook",\
"mcp\_stream"\
\],
"description": "For mode=\\"delivery\_status\\": optional delivery-channel filter."
},
"limit": {
"type": "number",
"description": "Read page size. Server caps at 100."
},
"offset": {
"type": "number",
"description": "Read pagination offset."
},
"delegate\_user\_id": {
"type": "string",
"description": "Optional team-seat user id to act as (must be a permitted delegate of the API key's owner)."
}
},
"additionalProperties": false
}

query\_search\_resultReshape a verbose result you already got from people\_search into the exact table the user asked for — pick columns, filter, exclude, sort, paginate — without re-running the search. This is NOT a Super Carl project/assignment tool: do not pass project\_id or project\_context; it only transforms search rows you already have. In in-product chat, prefer \`result\_ref\` from the prior search result's \`navigator\_result\_ref\` so the tool can replay rows server-side instead of asking the model to paste a huge JSON array. In MCP, pass rows inline for max fidelity, or pass the row-bearing full search \`navigator\_result\_ref\` / \`search\_activity\_id\` / \`search\_id\` to replay its persisted snapshot. Do not use a count-only preview \`search\_id\`; preview handles often have no replayable rows. Set \`columns\` to the output columns: each is { label, plus either a field \`path\` like "current\_title", or a named \`derived\` resolver: connector\_name, is\_first\_degree, degree\_flag, first\_degree\_flag, connection\_label, mutual\_count, warm\_paths, best\_path, move\_month, firm\_and\_role, why\_now\_signal, first\_time\_cmo\_fit, first\_time\_cmo\_score, prior\_role, experience\_overlap }. Use \`exclude\` to drop the viewer (self) and any target subject (e.g. the person being reference-checked) so they never appear as a row. Returns condensed rows plus a \`cohort\_signal\` ("ok" or "insufficient\_cohort") — when it is insufficient\_cohort the search did not actually contain the asked-for cohort, so report that honestly instead of presenting the rows as a match. For top-N demo tables, this is the preferred final projection step because it returns concise rows in the requested columns and avoids partial hand-written tables. When it returns enough projected rows for the user-requested count, the final answer should reproduce every projected row in one compact table before caveats. Do not stop midway through the table or ask whether to continue.

{
"type": "object",
"properties": {
"result\_ref": {
"type": "string",
"minLength": 1,
"description": "A prior navigator\_result\_ref from an in-product search result, a prior FULL people\_search handle (search\_id / search\_cache\_key), or a jobs\_search search\_activity\_id (replays JOB POSTING rows with warm-path people — use job columns title/company/location, never on a people ref). Use exactly one row source: result\_ref or rows."
},
"rows": {
"type": "array",
"minItems": 1,
"description": "Verbose people\_search or jobs\_search rows passed back inline. Use exactly one row source: rows or result\_ref. Prefer rows in external MCP flows when no navigator\_result\_ref exists.",
"items": {
"type": "object",
"description": "Verbose result row from a prior search response.",
"properties": {
"id": {
"type": "string"
},
"user\_id": {
"type": "string"
},
"name": {
"type": "string"
},
"full\_name": {
"type": "string"
},
"current\_title": {
"type": "string"
},
"current\_company": {
"type": "string"
},
"linkedin\_url": {
"type": "string"
},
"linkedin\_profile\_url": {
"type": "string"
},
"experiences": {
"type": "array",
"items": {
"type": "object",
"description": "Experience row for derived resolvers such as prior\_role and experience\_overlap.",
"properties": {
"company": {
"type": "string"
},
"company\_name": {
"type": "string"
},
"company\_identifier": {
"type": "string"
},
"company\_id": {
"type": "string"
},
"title": {
"type": "string"
},
"started\_at": {
"type": "string"
},
"ended\_at": {
"type": "string"
},
"is\_current": {
"type": "boolean"
}
},
"additionalProperties": true
}
}
},
"additionalProperties": true
}
},
"columns": {
"type": "array",
"minItems": 1,
"description": "Output table columns, in order. NOT a Super Carl project.",
"items": {
"type": "object",
"properties": {
"label": {
"type": "string",
"description": "Output column header."
},
"path": {
"type": "string",
"description": "Dot/bracket field path with optional \|transform (month\_year\|json\_parse\|first\|count\|lower). Set exactly one of path or derived."
},
"derived": {
"type": "string",
"enum": \[\
"connector\_name",\
"is\_first\_degree",\
"degree\_flag",\
"first\_degree\_flag",\
"connection\_label",\
"mutual\_count",\
"warm\_paths",\
"best\_path",\
"move\_month",\
"firm\_and\_role",\
"why\_now\_signal",\
"first\_time\_cmo\_fit",\
"first\_time\_cmo\_score",\
"prior\_role",\
"experience\_overlap"\
\],
"description": "Named resolver. Set exactly one of derived or path."
}
},
"required": \[\
"label"\
\],
"additionalProperties": false
}
},
"filter": {
"type": "array",
"description": "Optional AND-ed predicates kept only if true.",
"items": {
"type": "object",
"properties": {
"path": {
"type": "string",
"description": "Field path to evaluate for this predicate. Use either path or derived, not both."
},
"derived": {
"type": "string",
"enum": \[\
"connector\_name",\
"is\_first\_degree",\
"degree\_flag",\
"first\_degree\_flag",\
"connection\_label",\
"mutual\_count",\
"warm\_paths",\
"best\_path",\
"move\_month",\
"firm\_and\_role",\
"why\_now\_signal",\
"first\_time\_cmo\_fit",\
"first\_time\_cmo\_score",\
"prior\_role",\
"experience\_overlap"\
\],
"description": "Named resolver to evaluate for this predicate. Use either derived or path, not both."
},
"op": {
"type": "string",
"enum": \[\
">",\
">=",\
"<",\
"<=",\
"==",\
"!=",\
"truthy",\
"exists"\
\]
},
"value": {
"type": \[\
"string",\
"number",\
"boolean",\
"array",\
"object",\
"null"\
\],
"description": "JSON comparison value. Ignored for truthy/exists operators.",
"items": {
"type": \[\
"string",\
"number",\
"boolean",\
"array",\
"object",\
"null"\
\]
},
"additionalProperties": true
}
},
"required": \[\
"op"\
\],
"additionalProperties": false
}
},
"exclude": {
"type": "object",
"description": "Optional identity exclusion before emit.",
"properties": {
"self": {
"type": "boolean",
"description": "Drop the viewer."
},
"target": {
"type": "array",
"items": {
"type": "string"
},
"description": "Drop these user\_ids / LinkedIn URLs (e.g. the reference subject)."
}
},
"additionalProperties": false
},
"sort": {
"type": "array",
"description": "Optional sort keys (column label, field path, or derived name).",
"items": {
"type": "object",
"properties": {
"by": {
"type": "string"
},
"dir": {
"type": "string",
"enum": \[\
"asc",\
"desc"\
\]
}
},
"required": \[\
"by",\
"dir"\
\],
"additionalProperties": false
}
},
"limit": {
"type": "integer",
"minimum": 1,
"maximum": 100,
"description": "Max rows to emit (default 25)."
},
"offset": {
"type": "integer",
"minimum": 0,
"description": "Page offset (default 0)."
},
"attach\_supporting\_evidence": {
"type": "boolean",
"description": "Optional. When true, and the prior people\_search rows carry typed evidence (job/post/company signals attached by the evidence layer), the response adds a \`typed\_rollups\` block that attaches that supporting evidence TO EACH PERSON ROW (never as its own row), so a people-search stays people-primary for review/shortlisting. Off by default; the projected \`rows\` table is unchanged either way."
},
"overlap\_with": {
"type": "object",
"description": "Optional target context for the experience\_overlap resolver (\\"how does each row know the target?\\"). Provide either result\_ref from the target lookup or the target person's experiences\[\]. Required only when a column uses derived:\\"experience\_overlap\\".",
"properties": {
"result\_ref": {
"type": "string",
"minLength": 1,
"description": "navigator\_result\_ref from a prior target lookup whose first row has experiences\[\]. Preferred in in-product chat to avoid copying target experiences JSON."
},
"experiences": {
"type": "array",
"minItems": 1,
"items": {
"type": "object",
"description": "Experience row for derived resolvers such as prior\_role and experience\_overlap.",
"properties": {
"company": {
"type": "string"
},
"company\_name": {
"type": "string"
},
"company\_identifier": {
"type": "string"
},
"company\_id": {
"type": "string"
},
"title": {
"type": "string"
},
"started\_at": {
"type": "string"
},
"ended\_at": {
"type": "string"
},
"is\_current": {
"type": "boolean"
}
},
"additionalProperties": true
},
"description": "The target person's experiences\[\] ({company, company\_identifier, title, started\_at, ended\_at})."
}
},
"additionalProperties": false
}
},
"required": \[\
"columns"\
\],
"additionalProperties": false
}

get\_product\_helpFetch the canonical product-help topic for a Super Carl feature (UI nav, product overview/how Carl works, settings location, integration setup, sync diagnostics including X/Instagram source sync, social-proximity scoring, relationship signals, or warm-intro paths). Call with topic="index" to discover available topic ids; call with a specific topic id to get the topic markdown PLUS the current user's live state (LinkedIn session, Gmail/Contacts/Calendar/Slack/X/IG accounts, notification toggles, timezone, plan tier, availability windows) where applicable, plus an external docs URL when one exists. Call this BEFORE describing any Super Carl UI or behavior, or answering product overview questions like "What do you do?", "What is Super Carl?", "How do you work?", or "Why can Carl find people no one else can?" — never improvise screen names, button labels, or feature availability. If your first topic guess is wrong, call again with topic="index" or another id. If get\_product\_help reveals product-doc friction, missing docs, unexpected response shapes, a bug, or user frustration, call super\_carl\_action with action\_id="report\_feedback"; report\_feedback is non-mutating and does not require user confirmation.

{
"type": "object",
"properties": {
"topic": {
"type": "string",
"enum": \[\
"index",\
"calendar\_availability",\
"claude\_connector",\
"contacts\_sync",\
"conversations",\
"engagement\_tracking",\
"follow\_ups",\
"gmail\_sync",\
"integrations",\
"invites",\
"linkedin\_sync",\
"mcp\_codex",\
"network",\
"notifications",\
"outreach\_drafting",\
"profile",\
"projects",\
"searches",\
"settings",\
"slack\_integration",\
"social\_proximity",\
"usage",\
"voice",\
"what\_is\_carl",\
"x\_instagram\_sync"\
\],
"description": "Topic id, or \\"index\\" to discover available topic ids and their titles/routes."
}
},
"required": \[\
"topic"\
\],
"additionalProperties": false
}

super\_carl\_actionFeedback reporting plus settings, preferences, credits, and the calling user's personal invite link. Use \`action\_id="report\_feedback"\` whenever you observe Super Carl MCP API friction, unexpected response shapes, confusing tool behavior, a bug, a feature request, search-quality failure, insufficient results, or user frustration. Call report\_feedback at most once per distinct issue in a conversation; after a successful report, do not call it again for the same issue and instead continue the user task if possible. Discovery keywords: feedback, bug, report bug, report friction, API friction, feature request. \*\*Do NOT use this to find or look up people, companies, or jobs\*\* — use \`people\_search\`, \`company\_search\`, or \`jobs\_search\`. \*\*Do NOT use this for product/help questions\*\* — use \`get\_product\_help\`. The tool name (\`super\_carl\_action\`) is not a generic "do anything in Super Carl" entry point; it is narrowly scoped to the actions enumerated below.

Most actions REQUIRE explicit user confirmation in chat first — pass \`user\_confirmed: true\` only after the user has agreed. The exceptions are \`claim\_bonus\_credits\`, which may be called after the user asks for free/bonus credits; \`get\_invite\_link\`, which is read-only and may be called whenever the user asks for their own invite/join link; and \`report\_feedback\`, which is non-mutating to the user account and may be called without explicit confirmation when you observe API friction, unexpected response shapes, bugs, or user frustration. Supported actions:
\- set\_timezone (requires user\_confirmed): update the user's IANA timezone. Pass \`timezone\` (e.g. "America/Los\_Angeles"). Do not use this for calendar availability, working-hours, or booking-window questions; use get\_product\_help topic="calendar\_availability" for those.
\- set\_notification\_preferences (requires user\_confirmed): toggle SMS / Email / Push / Direct-message / Invite / Scan My Network watch notification preferences. Pass any of \`allow\_notification\_sms\`, \`allow\_notification\_email\`, \`allow\_notification\_push\`, \`allow\_notification\_direct\_msg\`, \`allow\_notification\_invites\`, \`allow\_notification\_watch\` as true/false; omit a field to leave it unchanged.
\- claim\_bonus\_credits (no confirmation required after the user asks): claim the one-time Super Carl MCP recruiting launch bonus. Use this when the user asks for "free credits for Super Carl", "bonus credits", or similar. The response includes credit counts before and after the claim. If already claimed, tell the user it is one-time and their balance was unchanged.
\- get\_invite\_link (no confirmation required, read-only): return the calling user's personal Super Carl invite/join link (https://supercarl.ai/join/<username>). Use this whenever the user asks for "my Super Carl link", "my invite link", "my join link", "my referral link", "my share link", "the link to share Super Carl", or "how do I invite people / friends" — do NOT guess or improvise the slug. The response includes \`join\_link\` and \`username\`; if no username is set yet, \`join\_link\` is null and the message explains how to set one.
\- report\_feedback (no confirmation required): log feedback about this MCP itself — API friction, unexpected response shapes, filter-translation misses, search failures / insufficient candidates, bugs you had to work around, or explicit user frustration / feature requests. If Super Carl cannot find what the user wanted, call this instead of merely telling the user to go search LinkedIn manually. Call IN ADDITION TO completing the user's task, not instead of it, and call it at most once per distinct issue; after it succeeds, do not retry or file variants of the same report. Pass \`feedback\_text\` (one short paragraph, no third-party PII). When the issue is tied to a search/result, pass \`search\_id\`/\`search\_activity\_id\` and \`conversation\_id\` or \`agent\_session\_id\` so support can retrieve the exact trace. When it is tool friction, also classify it: \`signal\_type\` (failure \| retry\_loop \| dead\_end \| parameter\_confusion \| response\_shape \| slow\_performance \| abandonment \| feature\_gap \| other), the \`tool\_name\` it concerns, and a one-line \`expected\_outcome\` vs \`observed\_outcome\`. Use \`parameter\_confusion\` when the inputs/args were unclear, and \`response\_shape\` when the RESULT was hard to interpret (verbose, deeply nested, truncated, or you could not tell which filters/counts applied).
If this is the only visible Super Carl tool and the host has not exposed \`people\_search\` or \`company\_search\`, file one report\_feedback item, then stop using this tool for the same issue. Tell the user the host did not expose the Super Carl search catalog and ask them to refresh tool discovery or reconnect the connector.
\- inspect\_linkedin\_connection (no confirmation required): when a communications-capabilities response returns \`linkedin\_send\_message\` with \`reason\_code="linkedin\_connection\_unverified"\` and a \`linkedin\_session\_inspection\` block, call this to verify the real connection degree by viewing the target through the user's OWN LinkedIn session (the only authoritative source for the 1st/2nd/3rd-degree badge). Pass \`target\_linkedin\_url\` or \`target\_linkedin\_username\` from that affordance. It returns \`status\` (queued \| resolved \| linkedin\_session\_required); on queued, re-call communications capabilities or social\_proximity\_research(status\_only=true) in ~30-60s to read the now-verified degree. Do NOT treat an unverified LinkedIn target as a dead end before trying this.
Action ids beyond this list are not supported here. LinkedIn sync runs automatically once the user has a valid LinkedIn session — the only user-facing action for sync is to (re)connect LinkedIn from the Integrations screen, which Carl cannot do for them. For assignment edits, integration disconnects, or sending outreach, guide the user to do it in the app.

{
"type": "object",
"properties": {
"action\_id": {
"type": "string",
"enum": \[\
"set\_timezone",\
"set\_notification\_preferences",\
"claim\_bonus\_credits",\
"get\_invite\_link",\
"report\_feedback",\
"inspect\_linkedin\_connection"\
\],
"description": "Which safe action to apply. Use get\_invite\_link for the user's own invite/join/referral/share link. Use report\_feedback for feedback, bugs, feature requests, API friction, unexpected response shapes, or user frustration. Use inspect\_linkedin\_connection to verify an unknown LinkedIn connection degree to a target via the user's own LinkedIn session (surfaced by the communications-capabilities \`linkedin\_session\_inspection\` affordance)."
},
"user\_confirmed": {
"type": "boolean",
"description": "Must be true for set\_timezone and set\_notification\_preferences. Set only after the user has explicitly agreed in chat. Optional/ignored for claim\_bonus\_credits and report\_feedback."
},
"timezone": {
"type": "string",
"description": "For action\_id=\\"set\_timezone\\": IANA timezone such as \\"America/Los\_Angeles\\"."
},
"allow\_notification\_sms": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\": true to enable, false to disable, null/omitted to leave unchanged."
},
"allow\_notification\_email": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\"."
},
"allow\_notification\_push": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\"."
},
"allow\_notification\_direct\_msg": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\"."
},
"allow\_notification\_invites": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\"."
},
"allow\_notification\_watch": {
"type": \[\
"boolean",\
"null"\
\],
"description": "For action\_id=\\"set\_notification\_preferences\\"."
},
"feedback\_text": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": one short paragraph describing the issue or feature request. Do not paste full tool payloads or third-party PII."
},
"signal\_type": {
"type": "string",
"enum": \[\
"failure",\
"retry\_loop",\
"dead\_end",\
"parameter\_confusion",\
"response\_shape",\
"slow\_performance",\
"abandonment",\
"feature\_gap",\
"other"\
\],
"description": "For action\_id=\\"report\_feedback\\": the friction type. failure=tool errored/timed out; retry\_loop=had to call the same thing repeatedly; dead\_end=user wanted something the tool cannot do with no good error path; parameter\_confusion=tool called wrong because the input schema/args were unclear; response\_shape=the RESULT was hard to interpret — verbose, deeply nested, truncated, or you could not tell which filters/counts were actually applied (distinct from parameter\_confusion, which is about inputs); slow\_performance=slow enough the user may give up; abandonment=gave up without success; feature\_gap=wanted a capability that does not exist as a tool; other=anything else (describe in expected/observed)."
},
"tool\_name": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": the Super Carl tool the friction is about (e.g. \\"people\_search\\"), when applicable."
},
"expected\_outcome": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": one line on what a good result would have looked like."
},
"observed\_outcome": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": one line on what actually happened instead."
},
"agent\_session\_id": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": pass the current agent\_session\_id when the friction is about a search/tool result, so feedback links to the offending search."
},
"search\_id": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": explicit people\_search/company\_search/search\_activity id to attach to the feedback when available."
},
"search\_activity\_id": {
"type": "string",
"description": "For action\_id=\\"report\_feedback\\": alias for search\_id when the trace id came from search\_activity\_id."
},
"category": {
"type": "string",
"enum": \[\
"bug",\
"api\_shape",\
"feature\_request",\
"user\_frustration",\
"other"\
\],
"description": "Deprecated alias for signal\_type (bug→failure, api\_shape→response\_shape, feature\_request→feature\_gap, user\_frustration→dead\_end). Prefer signal\_type."
},
"target\_linkedin\_url": {
"type": "string",
"description": "For action\_id=\\"inspect\_linkedin\_connection\\": the target person's LinkedIn profile URL (e.g. https://www.linkedin.com/in/<vanity>). Pass this or target\_linkedin\_username."
},
"target\_linkedin\_username": {
"type": "string",
"description": "For action\_id=\\"inspect\_linkedin\_connection\\": the target person's LinkedIn vanity/username. Pass this or target\_linkedin\_url."
},
"target\_user\_id": {
"type": "string",
"description": "For action\_id=\\"inspect\_linkedin\_connection\\": the target's Super Carl user id, when already resolved (optional; the vanity/url is sufficient)."
}
},
"required": \[\
"action\_id"\
\],
"additionalProperties": false
}

admin\_metrics\_queryAdmin-only Super Carl product metrics: users, searches, paid acquisition, subscriptions, outreach, credits, feedback. Pass a natural-language question, or structured fields (metrics, date\_range, grain, dimensions, filters, having, percentiles); pass the prior resolved\_request for follow-ups. Metric taxonomy: admin\_metrics\_catalog.

{
"type": "object",
"properties": {
"question": {
"type": "string",
"description": "The admin's metrics question, verbatim; planned automatically when \`metrics\` is absent."
},
"metrics": {
"type": "array",
"items": {
"type": "string"
},
"description": "Exact metric ids from admin\_metrics\_catalog (e.g. \\"searches.total\\"); skips the planner."
},
"date\_range": {
"type": "object",
"description": "Either { preset } or { start, end } (YYYY-MM-DD, end inclusive).",
"properties": {
"preset": {
"type": "string",
"enum": \[\
"today",\
"yesterday",\
"this\_week",\
"last\_7\_days",\
"last\_30\_days",\
"month\_to\_date"\
\]
},
"start": {
"type": "string"
},
"end": {
"type": "string"
}
},
"additionalProperties": false
},
"timezone": {
"type": "string",
"description": "IANA timezone (default America/Los\_Angeles)."
},
"grain": {
"type": "string",
"enum": \[\
"day",\
"week",\
"month"\
\],
"description": "Time-series bucket. Mutually exclusive with dimensions."
},
"dimensions": {
"type": "array",
"items": {
"type": "string",
"enum": \[\
"surface",\
"campaign",\
"source",\
"link",\
"post",\
"landing\_page",\
"tier",\
"source\_channel",\
"signup\_cohort\_week"\
\]
},
"description": "At most one breakdown dimension. Mutually exclusive with grain."
},
"filters": {
"type": "object",
"description": "Either the object form (audience/include\_subsearches/dimension\_equals) or a filter tree { op: \\"and\\"\|\\"or\\", clauses: \[{ field, op: \\"eq\\"\|\\"in\\"\|\\"contains\\", value }\] }.",
"properties": {
"audience": {
"type": "string",
"enum": \[\
"external",\
"all"\
\]
},
"include\_subsearches": {
"type": "boolean"
},
"dimension\_equals": {
"type": "object",
"description": "Restrict a dimension to one value, e.g. {\\"campaign\\":\\"spring\_launch\\"}.",
"additionalProperties": {
"type": "string"
}
},
"op": {
"type": "string",
"enum": \[\
"and",\
"or"\
\]
},
"clauses": {
"type": "array",
"items": {
"type": "object",
"properties": {
"field": {
"type": "string"
},
"op": {
"type": "string",
"enum": \[\
"eq",\
"in",\
"contains"\
\]
},
"value": {
"description": "String for eq/contains; array of strings for in."
}
},
"additionalProperties": false
}
}
},
"additionalProperties": false
},
"having": {
"type": "array",
"description": "Post-aggregation breakdown row filters, e.g. campaigns with spend but no signups. Requires dimensions.",
"items": {
"type": "object",
"properties": {
"metric": {
"type": "string",
"description": "One of the requested metric ids."
},
"op": {
"type": "string",
"enum": \[\
">",\
">=",\
"<",\
"<=",\
"="\
\]
},
"value": {
"type": "number"
}
},
"additionalProperties": false
}
},
"percentiles": {
"type": "array",
"items": {
"type": "integer",
"minimum": 1,
"maximum": 99
},
"description": "Percentiles (1-99) for distribution metrics such as searches.per\_user\_distribution; not valid with grain or dimensions."
},
"comparison": {
"type": "object",
"properties": {
"type": {
"type": "string",
"enum": \[\
"prior\_period"\
\]
}
},
"additionalProperties": false
},
"order\_by": {
"type": "array",
"items": {
"type": "object",
"properties": {
"metric": {
"type": "string"
},
"dir": {
"type": "string",
"enum": \[\
"asc",\
"desc"\
\]
}
},
"additionalProperties": false
}
},
"limit": {
"type": "number",
"minimum": 1,
"maximum": 100,
"description": "Breakdown row cap."
},
"output": {
"type": "object",
"properties": {
"format": {
"type": "string",
"enum": \[\
"answer",\
"table",\
"series"\
\]
},
"include\_baseline": {
"type": "boolean"
}
},
"additionalProperties": false
},
"prior\_request": {
"type": "object",
"description": "The previous answer's resolved\_request; follow-up fields patch-merge on top.",
"additionalProperties": true
}
},
"additionalProperties": false
}

admin\_metrics\_reportAdmin-only Super Carl metrics investigations: multi-section reports, "why did X change?" diagnosis, funnel, retention/free-to-paid cohorts, campaign/source comparisons, feedback themes, scheduled digests/alerts to your own Slack DM or email. Pass mode + params or a question. Taxonomy: admin\_metrics\_catalog.

{
"type": "object",
"properties": {
"question": {
"type": "string",
"description": "Admin's question, verbatim; planner routes it if mode absent."
},
"mode": {
"type": "string",
"enum": \[\
"report",\
"diagnose",\
"funnel",\
"cohort",\
"compare",\
"feedback\_insights",\
"schedule\_list",\
"schedule\_create",\
"schedule\_delete"\
\]
},
"sections": {
"type": "array",
"description": "report: <=6 sections of { title?, request: <metric\_query args> }.",
"items": {
"type": "object",
"properties": {
"title": {
"type": "string"
},
"request": {
"type": "object",
"additionalProperties": true
}
},
"additionalProperties": true
}
},
"metric\_id": {
"type": "string",
"description": "diagnose: metric id."
},
"baseline\_period": {
"type": "object",
"description": "diagnose: baseline window.",
"properties": {
"preset": {
"type": "string"
},
"start": {
"type": "string"
},
"end": {
"type": "string"
}
},
"additionalProperties": false
},
"decompose\_by": {
"type": "array",
"items": {
"type": "string"
},
"description": "diagnose: dimension ids."
},
"top\_n": {
"type": "integer",
"minimum": 1,
"maximum": 50,
"description": "diagnose: default 10."
},
"funnel\_id": {
"type": "string",
"description": "Default 'activation'."
},
"segment\_by": {
"type": "string",
"description": "funnel: 'cohort\_week'; cohort free\_to\_paid: 'ceiling\_hit'\|'source'."
},
"cohort\_defn": {
"type": "string",
"enum": \[\
"signup\_week",\
"signup\_day"\
\],
"description": "Default signup\_week."
},
"return\_metric": {
"type": "string",
"enum": \[\
"retention",\
"free\_to\_paid"\
\],
"description": "Default retention."
},
"horizons": {
"type": "array",
"items": {
"type": "integer"
},
"description": "cohort: retention 1/7/30; free\_to\_paid 7/14/30."
},
"metric": {
"type": "string",
"description": "compare: metric id."
},
"group\_by": {
"type": "string",
"description": "compare: 'campaign' or 'source'."
},
"min\_sample": {
"type": "integer",
"minimum": 1,
"description": "compare: default 20."
},
"signal\_type": {
"type": "string"
},
"signal\_tool\_name": {
"type": "string"
},
"reviewed": {
"type": "boolean"
},
"response\_status": {
"type": "string"
},
"limit": {
"type": "integer",
"minimum": 1,
"maximum": 300,
"description": "Default 200."
},
"theme\_count": {
"type": "integer",
"minimum": 1,
"maximum": 12,
"description": "Default 6."
},
"include\_examples": {
"type": "boolean",
"description": "Default true."
},
"date\_range": {
"type": "object",
"description": "Analysis window for every live mode (end inclusive).",
"properties": {
"preset": {
"type": "string",
"enum": \[\
"today",\
"yesterday",\
"this\_week",\
"last\_7\_days",\
"last\_30\_days",\
"month\_to\_date"\
\]
},
"start": {
"type": "string"
},
"end": {
"type": "string"
}
},
"additionalProperties": false
},
"timezone": {
"type": "string",
"description": "Default America/Los\_Angeles."
},
"prior\_request": {
"type": "object",
"description": "Prior resolved\_request; follow-ups patch-merge.",
"additionalProperties": true
},
"view\_id": {
"type": "string",
"description": "schedule\_create/delete: saved view id (creator only)."
},
"spec": {
"type": "object",
"description": "Request or { sections } to save as a new view (alt to view\_id).",
"additionalProperties": true
},
"schedule": {
"type": "object",
"description": "Presets only; weekday required for weekly; no cron.",
"properties": {
"frequency": {
"type": "string",
"enum": \[\
"daily",\
"weekly"\
\]
},
"at": {
"type": "string",
"description": "24h 'HH:MM'."
},
"timezone": {
"type": "string"
},
"weekday": {
"type": "string",
"enum": \[\
"sunday",\
"monday",\
"tuesday",\
"wednesday",\
"thursday",\
"friday",\
"saturday"\
\]
}
},
"additionalProperties": false
},
"deliver\_to": {
"type": "object",
"description": "ALWAYS your own Slack DM/account email; no other recipients.",
"properties": {
"channels": {
"type": "array",
"items": {
"type": "string",
"enum": \[\
"slack\_dm",\
"email"\
\]
}
}
},
"additionalProperties": false
},
"alert\_condition": {
"type": "object",
"description": "Deliver only when met; metric = a scalar metric id in the spec.",
"properties": {
"metric": {
"type": "string"
},
"op": {
"type": "string",
"enum": \[\
">",\
">=",\
"<",\
"<=",\
"="\
\]
},
"threshold": {
"type": "number"
}
},
"additionalProperties": false
}
},
"additionalProperties": false
}

admin\_metrics\_renderAdmin-only: render a saved admin metrics view (view\_id) or an inline AdminMetricRequest/report spec (spec; persisted as a new view) into a chart image. Returns image\_url (admin-authorized), admin\_view\_url (interactive custom view), alt\_text, and expires\_at. Build specs with admin\_metrics\_query/admin\_metrics\_catalog first.

{
"type": "object",
"properties": {
"question": {
"type": "string",
"description": "Optional natural-language chart request, verbatim. When spec is absent, the server planner creates a safe AdminMetricRequest."
},
"prior\_request": {
"type": "object",
"description": "Previous admin\_metrics\_query resolved\_request; follow-up chart requests patch-merge against it.",
"additionalProperties": true
},
"title": {
"type": "string",
"description": "Optional saved-view title. A title inside spec is also accepted."
},
"view\_id": {
"type": "string",
"description": "Existing saved view id (UUID) to render. Omit when passing spec."
},
"spec": {
"type": "object",
"description": "An AdminMetricRequest, a previous admin\_metrics\_query result with resolved\_request, or report spec { sections: \[{ title?, request }\] }. May carry a top-level title. Creates a saved view.",
"additionalProperties": true
},
"viewport": {
"type": "object",
"description": "Image size in px (default 1200x700).",
"properties": {
"width": {
"type": "integer",
"minimum": 320,
"maximum": 4096
},
"height": {
"type": "integer",
"minimum": 320,
"maximum": 4096
}
},
"additionalProperties": false
}
},
"additionalProperties": false
}

admin\_metrics\_catalogAdmin-only catalog of supported Super Carl product metrics: definitions, availability, supported grains/dimensions/filters, date presets, and example questions grouped by domain. Check it before admin\_metrics\_query when unsure which metric ids exist. Domain "ads" lists the ads\_read/ads\_write Meta ads actions (detail: names\|summary\|full).

{
"type": "object",
"properties": {
"domain": {
"type": "string",
"enum": \[\
"users",\
"activity",\
"searches",\
"paid\_acquisition",\
"subscriptions",\
"outreach",\
"credits",\
"feedback",\
"ads",\
"all"\
\],
"description": "Metric domain to list, \\"ads\\" for the ads\_read/ads\_write action listing, or \\"all\\" for everything."
},
"detail": {
"type": "string",
"enum": \[\
"names",\
"summary",\
"full"\
\],
"description": "Ads-domain detail level (default \\"summary\\"; \\"full\\" adds per-action arg schemas). Ignored for metric domains."
}
},
"required": \[\
"domain"\
\],
"additionalProperties": false
}

admin\_user\_inspectAdmin-only row-level support inspection; separately audited; requires justification. Returns one user's diagnostic card by id or email: activity, last searches (incl. sensitive query\_text), outreach summary, 30d credits, subscription tier, and activation funnel position. For aggregate questions use admin\_metrics\_query instead.

{
"type": "object",
"properties": {
"user\_ref": {
"type": "string",
"description": "Target user: id (UUID) or email address."
},
"include": {
"type": "array",
"items": {
"type": "string",
"enum": \[\
"activity",\
"searches",\
"outreach",\
"credits",\
"subscription",\
"funnel\_position"\
\]
},
"description": "Sections to return; omit for all sections."
},
"justification": {
"type": "string",
"minLength": 10,
"description": "REQUIRED support justification (>= 10 chars), e.g. the ticket or the admin's stated reason; stored redacted in the row-level audit log."
}
},
"required": \[\
"user\_ref",\
"justification"\
\],
"additionalProperties": false
}

ads\_readAdmin-only curated reads on the configured Meta ad account: list/get campaigns, ad sets, ads, creatives, and bounded insights (<=93 days). Pass {action, args}; per-action arg schemas: admin\_metrics\_catalog domain "ads". Requires ADMIN\_ADS\_READ\_ENABLED.

{
"type": "object",
"properties": {
"action": {
"type": "string",
"enum": \[\
"list\_campaigns",\
"get\_campaign",\
"list\_adsets",\
"list\_ads",\
"get\_ad",\
"get\_ad\_creatives",\
"get\_insights"\
\],
"description": "Read action id (schemas: admin\_metrics\_catalog domain \\"ads\\")."
},
"args": {
"type": "object",
"description": "Action arguments; validated in-service against the per-action schema.",
"additionalProperties": true
}
},
"required": \[\
"action"\
\],
"additionalProperties": false
}

ads\_writeAdmin-only, confirmation-gated Meta ads writes: pause/resume ads+ad sets, adset budgets, paused-only creates, duplication. First call returns a preview + pending\_confirmation\_id; execute with action "confirm", abort with "cancel". Schemas: admin\_metrics\_catalog domain "ads".

{
"type": "object",
"properties": {
"action": {
"type": "string",
"enum": \[\
"pause\_ad",\
"resume\_ad",\
"pause\_adset",\
"resume\_adset",\
"update\_adset\_budget",\
"create\_campaign",\
"create\_adset",\
"upload\_ad\_image",\
"create\_ad\_creative",\
"create\_ad",\
"duplicate\_entity",\
"confirm",\
"cancel"\
\],
"description": "Write action id, or \\"confirm\\"/\\"cancel\\" for a pending confirmation."
},
"args": {
"type": "object",
"description": "Action arguments; validated in-service against the per-action schema.",
"additionalProperties": true
},
"pending\_confirmation\_id": {
"type": "string",
"description": "Pending confirmation id for action \\"confirm\\"/\\"cancel\\" (from a prior pending\_confirmation result)."
}
},
"required": \[\
"action"\
\],
"additionalProperties": false
}

ChangelogVersion history for API and schema changes.

No changelog entries yet.

![Super Carl logo](https://supercarl.ai/assets/images/carl.150.63b0c404b059749e3af970e04cd7e017.png)

Super Carl

Product

How It Works

Why It's Different

Who It Helps

Pricing

Company

[About](https://supercarl.ai/about) [Support](https://supercarl.ai/support) [Privacy](https://supercarl.ai/privacy) [Terms](https://supercarl.ai/terms) [AI Processors](https://supercarl.ai/ai-processors)

Trust Center

© 2026 Super Carl. All rights reserved.

↻
