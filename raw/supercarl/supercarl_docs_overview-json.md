---
site: supercarl
source_url: https://supercarl.ai/docs/overview.json
crawled_at: 2026-07-06T22:58:09Z
---

```json
{
  "version": "v1",
  "generated_at": "2026-07-06T22:57:50.582Z",
  "api": {
    "version": "v1",
    "basePath": "/api/v1",
    "auth": {
      "header": "X-API-Key",
      "scopes": [
        "search",
        "profiles-read",
        "enrich",
        "communications",
        "contacts-read",
        "contacts-write",
        "contacts-delegate-resolve"
      ]
    },
    "pagination": {
      "limitParam": "limit",
      "offsetParam": "offset"
    },
    "limits": {
      "resultsSnapshotMax": 25,
      "previewEnrichable": false
    }
  },
  "quick_start": {
    "steps": [
      "Create an API key in Integrations > Connections. API keys are available on any plan; usage still consumes the owner credit pool.",
      "Call /api/v1/credits to inspect the shared account credit pool, current-key usage, and the live search rate card before you scale up.",
      "Poll /api/v1/credits/status (or read X-Carl-Credits-* response headers on any authenticated call) to stay under your 30-day rolling credit ceiling. Exhaustion returns HTTP 402 with a credits_exhausted body — see credit_enforcement in the docs schema.",
      "Lookup a person by LinkedIn username or full LinkedIn profile URL using /api/v1/search/people (linkedin_username or linkedin_profile_url).",
      "Use the returned user_id to fetch cached profile chunks from /api/v1/profiles/:id/chunks.",
      "Call /api/v1/communications/capabilities before sending to learn which channels are actually available for the acting user and target.",
      "Create dry-run or live sends with /api/v1/communications; use GET /api/v1/communications/:id or /stream for status and artifacts.",
      "Use /api/v1/projects to list project workspaces, /targets to list/add/remove shortlist targets, /metrics to read outreach response rates, /templates to update saved templates, /messages/generate to draft personalized target messages, /target-users/:id/message or /targets/:id/message to save exact drafts, /send-readiness to check review state, and /activate to start approved project delivery.",
      "Run people searches with /api/v1/search/people; use description (alias query) which is auto-translated into structured filters unless you supply filters directly.",
      "Use /api/v1/search/people/enrich with a search_id to enrich one result or an entire page."
    ],
    "note": "All API usage draws from the same account credit pool as in-app searches. Use /api/v1/credits for the live rate card and billing semantics. Communications are currently documented as not separately credit-billed.",
    "curl": "curl -X POST https://api.supercarl.ai/api/v1/search/people \\\n  -H \"X-API-Key: \" \\\n  -H \"Content-Type: application/json\" \\\n  -d '{\n    \"linkedin_profile_url\": \"https://www.linkedin.com/in/reidhoffman/\"\n  }'\n\n# Read cached chunks only\ncurl -X GET https://api.supercarl.ai/api/v1/profiles//chunks?posts_limit=10 \\\n  -H \"X-API-Key: \"\n\n# Check message-channel readiness\ncurl -X POST https://api.supercarl.ai/api/v1/communications/capabilities \\\n  -H \"X-API-Key: \" \\\n  -H \"Content-Type: application/json\" \\\n  -d '{\n    \"linkedin_profile_url\": \"https://www.linkedin.com/in/reidhoffman/\"\n  }'\n\n# List project workspaces and target response metrics\ncurl -X GET https://api.supercarl.ai/api/v1/projects \\\n  -H \"X-API-Key: \"\n\ncurl -X GET https://api.supercarl.ai/api/v1/projects//metrics \\\n  -H \"X-API-Key: \""
  },
  "data_scale": {
    "as_of": "2026-04-03",
    "overview": "Static platform-scale figures for integration planning, agent routing, and evaluation workflows. These are published values, not live query-time counters.",
    "coverage_note": "Current ingest cadence is approximately 75M profile updates per week. That operating rate is intended to support practical LinkedIn-wide coverage as the current rollout completes over the next few weeks.",
    "notes": [
      "These figures are grounded in production ingest programs and are published statically so public endpoints remain cheap and predictable.",
      "The public API focuses on search and enrichment speed; it does not compute expensive live corpus counts per request.",
      "Provider names are intentionally omitted from public metadata. Use the dataset shape and refresh cadence below instead."
    ],
    "corpus": [
      {
        "key": "profiles",
        "label": "Profiles",
        "count": 1000000000,
        "display": "1B+"
      },
      {
        "key": "companies",
        "label": "Companies",
        "count": 50000000,
        "display": "50M+"
      }
    ],
    "weekly_updates": [
      {
        "key": "profile_updates",
        "label": "Profile updates",
        "count": 75000000,
        "display": "75M+",
        "period": "week"
      }
    ],
    "monthly_updates": [
      {
        "key": "profile_updates",
        "label": "Profile updates",
        "count": 300000000,
        "display": "300M+",
        "period": "month"
      },
      {
        "key": "company_updates",
        "label": "Company updates",
        "count": 50000000,
        "display": "50M+",
        "period": "month"
      },
      {
        "key": "job_posting_updates",
        "label": "Job posting updates",
        "count": 10000000,
        "display": "10M+",
        "period": "month"
      },
      {
        "key": "post_activity_updates",
        "label": "Post and activity updates",
        "count": 25000000,
        "display": "25M+",
        "period": "month"
      }
    ]
  },
  "mcp": {
    "connector_url": "https://api.supercarl.ai/mcp",
    "transport": "streamable_http",
    "overview": "Super Carl ships a remote MCP server so agents (Claude, Claude Code, Cursor, Cowork, etc.) can run people / company / job / post search (with social-graph overlay), reconcile contacts, check channel readiness, draft/send communications, and manage project state using the same REST API the web and mobile apps use. The catalog is unified around flag-driven tools: `people_search` and `company_search` both default to `preview: true` so agents can iterate on filters cheaply before spending a search credit; flip to `preview: false` once filters are right to fetch enriched rows. `jobs_search` returns usable job rows by default; set `with_people: true` for the 'map a job to a path in' shape. `posts_search` returns matching post/activity rows by default; set `with_people: true` for a deduped actor/author set and follow `people_search_binding` for full profile search. `contacts_reconcile` previews and applies up to 100 normalized contact rows at a time, exposes compact/minimal review projections, and can bulk confirm/reject up to 100 review rows per call. `project_action` covers project list/status/targets/add_targets/remove_targets/metrics/rename/template/generation/update_message/activate operations for MCP sessions that need to continue work after search or outreach.",
    "add_to_claude": {
      "title": "Add Super Carl as a custom connector in Claude",
      "steps": [
        "Open Claude → Settings → Connectors → Add custom connector.",
        "Remote MCP server URL: https://api.supercarl.ai/mcp",
        "Leave Client ID and Client Secret blank — Super Carl supports Dynamic Client Registration (RFC 7591), so Claude registers itself automatically.",
        "Click Add. Claude will open a Super Carl sign-in page; authorize the scopes you want the agent to use.",
        "That's it — your Super Carl tools (agent_session, people_search, people_lookup_batch, company_search, company_search_batch, jobs_search, posts_search, social_proximity_research, social_proximity_status, contacts_export, contacts_reconcile, send_communication, project_action, project_google_sheet_sync, watch_signals, get_product_help, super_carl_action) are now available to Claude."
      ],
      "note": "If Claude prompts for Connector Tool permissions, grant Always allow to read-only search/help tools when appropriate and keep mutating tools such as send_communication and project_action on Needs approval unless you explicitly want Claude to run them without per-call confirmation. Super Carl advertises stable MCP tool metadata and read/write annotations, but persistence of Claude permission choices is controlled by Claude. If you are using Anthropic Cowork, your workspace admin must also allowlist api.supercarl.ai under Admin Settings > Capabilities > Code execution > Network egress > Additional allowed domains. Anthropic does not gate this centrally."
    },
    "oauth": {
      "spec": "OAuth 2.1 + PKCE (S256) + RFC 8707 Resource Indicators",
      "authorization_server": "https://api.supercarl.ai",
      "discovery": {
        "protected_resource": "https://api.supercarl.ai/.well-known/oauth-protected-resource",
        "authorization_server": "https://api.supercarl.ai/.well-known/oauth-authorization-server",
        "jwks": "https://api.supercarl.ai/.well-known/jwks.json"
      },
      "endpoints": {
        "registration": "https://api.supercarl.ai/oauth/register",
        "authorize": "https://api.supercarl.ai/oauth/authorize",
        "token": "https://api.supercarl.ai/oauth/token"
      },
      "scopes_supported": [
        "search",
        "profiles-read",
        "enrich",
        "communications",
        "contacts-read",
        "contacts-write"
      ],
      "access_token": {
        "alg": "RS256",
        "audience": "https://api.supercarl.ai/mcp",
        "lifetime_seconds": 1800
      },
      "refresh_token": {
        "rotation": true,
        "lifetime_seconds": 2592000
      },
      "registration_modes": [
        "Dynamic Client Registration (RFC 7591) — default, no pre-coordination required.",
        "Client ID Metadata Documents — honored when the client_id is an HTTPS URL pointing at a hosted metadata JSON document (planned, not strictly required for directory listing)."
      ],
      "supported_redirect_uris": [
        "https://claude.ai/api/mcp/auth_callback",
        "https://claude.com/api/mcp/auth_callback",
        "RFC 8252 loopback (http://127.0.0.1:/...) for Claude Code and local MCP clients",
        "Any other HTTPS callback"
      ]
    },
    "api_key_alternative": {
      "overview": "Programmatic / script callers can bypass OAuth and authenticate with a long-lived API key. This is useful for CLI tools, services, and other non-interactive MCP clients.",
      "header": "X-API-Key",
      "scopes": [
        "search",
        "profiles-read",
        "enrich",
        "communications",
        "contacts-read",
        "contacts-write"
      ],
      "note": "API keys can be created by the account owner under Integrations > Connections on any plan. The /mcp endpoint accepts API keys via X-API-Key or Authorization: Bearer carl_."
    },
    "tools": [
      {
        "name": "agent_session",
        "scope": "communications",
        "read_only": false,
        "destructive": false,
        "modes": [
          "start",
          "list",
          "status",
          "switch_project",
          "close"
        ],
        "notes": "Starts, resumes, inspects, switches, or closes an MCP agent session. Pass the returned agent_session_id on related search, project, sheet, watch, and communication calls so Super Carl can group the work and bind it to the right project."
      },
      {
        "name": "people_search",
        "scope": "search",
        "read_only": true,
        "destructive": false
      },
      {
        "name": "people_lookup_batch",
        "scope": "search",
        "read_only": true,
        "destructive": false,
        "notes": "Batch direct lookup for known LinkedIn URLs/usernames or Super Carl person ids. Use this for uploaded lists, profile-loading follow-ups, relationship_detail reads, or exact identity rows rather than broad discovery."
      },
      {
        "name": "company_search",
        "scope": "search",
        "read_only": true,
        "destructive": false
      },
      {
        "name": "company_search_batch",
        "scope": "search",
        "read_only": true,
        "destructive": false,
        "notes": "Batch named-company resolution for spreadsheets, rosters, exclusions, and long/messy employer lists. Inspect each company_resolution.status and bind only resolved/set companies into people_search."
      },
      {
        "name": "jobs_search",
        "scope": "search",
        "read_only": true,
        "destructive": false
      },
      {
        "name": "posts_search",
        "scope": "search",
        "read_only": true,
        "destructive": false
      },
      {
        "name": "social_proximity_research",
        "scope": "search",
        "read_only": false,
        "destructive": false,
        "notes": "Explicitly starts LinkedIn mutual research for one target and returns social proximity relationship detail plus warm-intro paths. Completed research is reused for 30 days by default; callers should report that existing researched mutuals were reused instead of describing a fresh research run. If the target profile is skeletal but has a LinkedIn URL and research is not already recent, this can also queue browser-orchestrator profile loading and reports research.target_profile_load. Cached relationship detail is read through people_search / people_lookup_batch with relationship_detail."
      },
      {
        "name": "social_proximity_status",
        "scope": "search",
        "read_only": true,
        "destructive": false,
        "notes": "Reads cached social-proximity and LinkedIn mutual-research status for one target without starting, continuing, resetting, or refreshing browser research. Use this for polling and for recent researched mutuals."
      },
      {
        "name": "send_communication",
        "scope": "communications",
        "read_only": false,
        "destructive": true,
        "modes": [
          "precheck",
          "history",
          "draft",
          "send",
          "status",
          "cancel"
        ],
        "notes": "Polymorphic: mode is required. mode=\"precheck\" is read-only channel-readiness check; mode=\"history\" reads previous visible communication history for a target; mode=\"draft\" stores expanded no-delivery outreach copy for review; mode=\"send\" is the destructive outbound send (with idempotency dedupe and explicit user confirmation); mode=\"status\" polls a prior send; mode=\"cancel\" cancels queued LinkedIn sends before dispatch."
      },
      {
        "name": "project_action",
        "scope": "communications",
        "read_only": false,
        "destructive": false,
        "modes": [
          "list",
          "status",
          "targets",
          "recipient_emails",
          "metrics",
          "send_readiness",
          "add_targets",
          "remove_targets",
          "retry_failed_linkedin_sends",
          "rename",
          "update_templates",
          "generate_templates",
          "generate_messages",
          "update_message",
          "activate"
        ],
        "notes": "Polymorphic project API dispatcher. Read modes list projects, include the current_session_project when agent_session_id is bound, fetch one project, list active included targets, resolve recipient emails, report outreach response metrics, and summarize send readiness. Mutating modes add/remove shortlist targets, rename the project, update saved outreach/referral/engagement templates, generate saved templates and personalized target messages, save exact target drafts, activate reviewed delivery, or retry non-limit LinkedIn failures. Mutating modes require user_confirmed=true in MCP."
      },
      {
        "name": "project_google_sheet_sync",
        "scope": "communications",
        "read_only": false,
        "destructive": false,
        "modes": [
          "start_or_update",
          "status",
          "force_sync",
          "pause",
          "resume",
          "disable"
        ],
        "notes": "Creates, shares, refreshes, pauses, resumes, or disables a Super Carl-owned Google Sheet sync for a project. Use it after project_action saves selected targets, ranked rows, or drafts. The requester is editor and may reshare the output sheet; the tool does not grant arbitrary third-party access to another user-owned source sheet."
      },
      {
        "name": "contacts_export",
        "scope": "search (legacy MCP); contacts-read for newly scoped API clients",
        "read_only": false,
        "destructive": false,
        "modes": [
          "estimate",
          "start",
          "status",
          "latest"
        ],
        "notes": "Estimates, starts, and checks the account-level all-contacts Google Sheet export. The export now separates confirmed contacts, likely matches, unresolved owned contacts, observed X/Instagram follower rows, enriched public profile fields, and metadata."
      },
      {
        "name": "contacts_reconcile",
        "scope": "search or contacts-read for schema/start/preview/status/review reads; contacts-write for apply/finalize/review mutations",
        "read_only": false,
        "destructive": false,
        "modes": [
          "schema",
          "start_run",
          "preview_batch",
          "apply_batch",
          "status",
          "finalize",
          "list_review",
          "get_candidates",
          "confirm_candidate",
          "bulk_confirm_candidates",
          "bulk_reject_candidates",
          "bulk_mark_needs_review",
          "bulk_ignore_entities",
          "bulk_restore_entities",
          "mark_needs_review",
          "reject_candidate",
          "ignore_entity",
          "restore_entity"
        ],
        "notes": "API-backed contact reconciliation workflow for agents and CLI clients. Normalize spreadsheet rows, preview batches up to 100 rows, apply reviewed batches, keep likely matches as candidates, page review rows with response_verbosity compact/minimal/detailed, and perform single-row or bulk confirm/reject/needs-review/ignore/restore operations. Existing MCP connectors with search can run schema/start/preview/status/review reads; mutating modes require contacts-write and user_confirmed=true."
      },
      {
        "name": "watch_signals",
        "scope": "search",
        "read_only": false,
        "destructive": false,
        "modes": [
          "create",
          "role_packs",
          "update",
          "status",
          "hits",
          "evidence",
          "delivery_status",
          "run_now",
          "pause",
          "resume",
          "snooze_hit",
          "dismiss_hit",
          "promote_hit"
        ],
        "notes": "Creates and manages hosted Scan My Network watches anchored to a Super Carl project. Use it when the user wants ongoing monitoring, webhook/project-feed updates, evidence inspection, or promotion of qualified hits into outreach workflows."
      },
      {
        "name": "get_product_help",
        "scope": "product_knowledge",
        "read_only": true,
        "destructive": false,
        "notes": "Topic catalog + per-user live state (LinkedIn / Gmail / Calendar / Slack / X / Instagram / notification toggles / timezone / plan tier / availability). Pass topic=\"index\" to discover topic ids."
      },
      {
        "name": "super_carl_action",
        "scope": "product_knowledge",
        "read_only": false,
        "destructive": false,
        "action_ids": [
          "set_timezone",
          "set_notification_preferences",
          "claim_bonus_credits",
          "report_feedback"
        ],
        "notes": "Dispatcher for safe per-user actions. set_timezone and set_notification_preferences require user_confirmed=true; claim_bonus_credits and report_feedback do not. claim_bonus_credits is a one-time MCP recruiting launch bonus and returns credit counts before/after the grant."
      }
    ],
    "rest_passthrough": [
      {
        "method": "POST",
        "path": "/api/v1/search/people/preview",
        "description": "Preview search for iterative refinement."
      },
      {
        "method": "POST",
        "path": "/api/v1/companies/search/preview",
        "description": "Preview company search for company-first workflows."
      },
      {
        "method": "POST",
        "path": "/api/v1/search/people",
        "description": "Run a full search or enrich results."
      },
      {
        "method": "POST",
        "path": "/api/v1/search/jobs/preview",
        "description": "Natural-language job search scored against the viewer social-graph overlay."
      },
      {
        "method": "POST",
        "path": "/api/v1/search/jobs/with-people",
        "description": "The 'map a job to a path in' surface — jobs grouped by company with inline network people at each."
      },
      {
        "method": "POST",
        "path": "/api/v1/search/posts/preview",
        "description": "Direct post/activity search over posts, likes, comments, reposts, target companies/people, dates, and engagement counts."
      },
      {
        "method": "POST",
        "path": "/api/v1/search/posts/with-people",
        "description": "Post/activity search with a deduped people set derived from matching actors/authors and a people_search binding for full profile pivots."
      },
      {
        "method": "POST",
        "path": "/api/v1/relationships/social-proximity/research",
        "description": "Explicitly start LinkedIn mutual research for a target when not recently researched and return current warm-intro paths."
      },
      {
        "method": "GET",
        "path": "/api/v1/relationships/social-proximity/research/status",
        "description": "Read cached social-proximity and mutual-research status without starting or refreshing browser research."
      },
      {
        "method": "POST",
        "path": "/api/v1/communications/capabilities",
        "description": "Check channel readiness for outbound communication."
      },
      {
        "method": "POST",
        "path": "/api/v1/communications",
        "description": "Draft, send, or dry-run outbound communication."
      },
      {
        "method": "POST",
        "path": "/api/v1/communications/history",
        "description": "Read previous visible communication history for a target."
      },
      {
        "method": "GET",
        "path": "/api/v1/communications/:communicationId",
        "description": "Fetch communication status, task metadata, and artifacts."
      },
      {
        "method": "GET",
        "path": "/api/v1/projects",
        "description": "List active projects for the acting user; current_project_id surfaces a session-bound project even when filtered out."
      },
      {
        "method": "GET",
        "path": "/api/v1/projects/:projectId",
        "description": "Fetch one project with optional targets/search results."
      },
      {
        "method": "GET",
        "path": "/api/v1/projects/:projectId/targets",
        "description": "List active included targets for a project."
      },
      {
        "method": "POST",
        "path": "/api/v1/projects/:projectId/targets",
        "description": "Add people to a project shortlist."
      },
      {
        "method": "DELETE",
        "path": "/api/v1/projects/:projectId/targets",
        "description": "Remove people from a project shortlist."
      },
      {
        "method": "GET",
        "path": "/api/v1/projects/:projectId/metrics",
        "description": "Fetch outreach response rates and status counts for a project."
      },
      {
        "method": "PATCH",
        "path": "/api/v1/projects/:projectId",
        "description": "Rename or update basic project fields."
      },
      {
        "method": "PUT",
        "path": "/api/v1/projects/:projectId/templates",
        "description": "Update saved project outreach/referral/engagement templates."
      },
      {
        "method": "POST",
        "path": "/api/v1/projects/:projectId/templates/generate",
        "description": "Generate saved project templates from project context."
      },
      {
        "method": "POST",
        "path": "/api/v1/projects/:projectId/messages/generate",
        "description": "Generate personalized messages against saved project templates."
      },
      {
        "method": "GET",
        "path": "/api/v1/network/summary",
        "description": "Confirm the vantage-point user's social-graph ingestion status (LinkedIn / Gmail / X / Instagram / Super Carl connections) before relying on graph-aware filters."
      }
    ],
    "legacy_schema_endpoint": {
      "path": "/public/docs/mcp",
      "note": "Serves the MCP tool-schema JSON for inspection and tooling. This is NOT the connector URL — point your MCP client at /mcp instead."
    },
    "notes": [
      "`people_search` first pass: use `query` with `preview:true`; add `filter_updates` only for user-confirmed hard canonical patches, not semantic guesses like inferred role families, AI keywords, or qualitative phrases such as \"small product teams\". Review/deep-dive: copy the entire `recommended_next_call.args.filters` or `search_metadata.filters.advanced` object into `filters` with `preview:false`; do not reconstruct a partial subset. Full `query`+`filters` calls are blocked; preview `query`+`filters` calls are tolerated by treating `filters` as `filter_updates`.",
      "`people_search` AdvancedFilters supports has_current_experience:false for no-current-role / no-new-role-yet refinements; coverage depends on profile experience-date freshness.",
      "`company_search` with preview:true returns a company search_id that can be passed into filters.companies.include_company_search_id or exclude_company_search_id for people searches.",
      "`people_search` and `people_lookup_batch` accept relationship_detail:\"summary\" or \"intro_paths\" for social proximity, mutuals, and warm-intro paths. Read calls never start LinkedIn mutual research; use social_proximity_research for explicit fresh mutual research.",
      "MCP tools map onto the REST endpoints via `preview` / `with_people` flags; there is exactly one implementation of each operation.",
      "`posts_search` is the direct activity/post surface for \"posting about\", \"liked/commented on\", \"reposted\", target-company engagement, date windows, and reaction/comment thresholds. For literal mention requests use `filters.posts.mentioned`; for soft topic/signal intent use `filters.posts.additional_context_keywords_core/supporting` with `keyword_match_mode:\"soft\"`. It returns matching rows plus `people_search_binding`; execute that binding when you need full profile filters, relationship detail, or deduped people review.",
      "`send_communication` is polymorphic and requires an explicit mode: mode=\"history\" before drafting to inspect prior outreach, mode=\"precheck\" for channel readiness, mode=\"draft\" to save expanded no-delivery copy for review, mode=\"send\" to deliver (destructive, idempotency-deduped, and requires user_confirmed=true unless dry_run=true), mode=\"status\" to poll a prior send (LinkedIn sends can be long-running), and mode=\"cancel\" to cancel queued LinkedIn sends before dispatch. Same delegate_user_id model as search.",
      "`project_action` is the MCP project-control surface: list projects, inspect the active session project, list active targets, read outreach response rates, save reviewed target drafts, check send readiness, activate approved delivery, rename the project, update saved templates, generate templates, and generate target messages without sending.",
      "For multi-step MCP workflows, carry stable ids forward: pass the returned agent_session_id on every related search/project/sheet/watch/communication call, and pass returned project_id / current_session_project_id into later project_action calls when operating on a specific project.",
      "`super_carl_action` with action_id=\"claim_bonus_credits\" grants the one-time MCP recruiting launch bonus when a user asks for free/bonus Super Carl credits; return the before/after credit counts and tell repeat claimers it is one-time. `super_carl_action` with action_id=\"report_feedback\" is the feedback loop for this MCP itself — call it when you hit API friction, unexpected response shapes, bugs, or explicit user frustration / feature requests. It writes into the shared feedback table the Super Carl team triages and does NOT require user_confirmed.",
      "`get_product_help` covers any \"where do I…\" / \"how do I…\" question about Super Carl itself; it returns the topic markdown plus the current user's live state for that area (integration sessions, sync status, notification toggles, timezone, plan tier, availability). Pass topic=\"index\" first if you don't know which topic fits."
    ],
    "usage_rubric": {
      "flag_model": "Use `people_search` and `company_search` with `preview: true` (default) to count matches and iterate on filters cheaply. Set `preview: false` ONCE the filter feels right to fetch enriched rows. `jobs_search` returns usable job rows by default; set `with_people: true` when the user wants to know which jobs they have a path into. `posts_search` returns post/activity rows by default; set `with_people: true` when the user asks who posted/liked/commented/reposted, then execute `people_search_binding` for full profile review.",
      "typical_flow": [
        "1. User asks a natural-language question ('who do I know that ...')",
        "2. Call people_search with { query, preview: true }. If you must pin hard user-confirmed constraints on that first pass, add canonical filter_updates; otherwise let the natural-language translator map roles, skills, and company descriptors. Look at total_count.",
        "3. If total_count is 0, say so and suggest relaxing filters.",
        "4. If total_count is too large (>100 or so), narrow with filter_updates or copy search_metadata.filters.advanced into filters and call people_search again with preview: true.",
        "5. Once total_count is reasonable (~1-100), call people_search with { filters, preview: false } using the copied entire canonical filters object, not top-level query, so you don't re-parse the description or drop translated constraints. Render the returned rows."
      ],
      "direct_lookup": "For a single known person, pass people_search { linkedin_profile_url } or { linkedin_username } — direct lookup ignores `preview` and filters.",
      "jobs_flow": "jobs_search returns usable rows (title, company, network block) by default. Set with_people: true when the user wants the 'which jobs do I have a path into' shape — results group by company with 1st/2nd-degree people inlined at each.",
      "posts_flow": "posts_search returns matching post/activity rows by default. Use filters.posts.mentioned for hard/literal \"posts mentioning X\"; use filters.posts.additional_context_keywords_core/supporting with keyword_match_mode:\"soft\" for broader topic/signal searches such as \"who is hiring\". Other fields: action_types, min_reactions/min_comments/min_engagement, published_within_days, target_companies/target_people/target_urls. Set with_people:true for a quick deduped people set, or execute the returned people_search_binding and add network/title/location/company filters structurally.",
      "communications_flow": "Always pass an explicit send_communication mode. Call mode=\"history\" before drafting when prior outreach matters. Use mode=\"draft\" when the user should review exact copy first; Super Carl stores the draft on the MCP session assignment target and expands [JoinLink]/[SchedulingLink] so the agent sees the final links. Use mode=\"send\" only when the user has approved delivery; Gmail requires subject.",
      "project_flow": "Use project_action mode=\"list\" or agent_session.status to find the active project id; when agent_session_id is bound, list returns current_session_project/current_session_project_id even if the generic list is empty. Copy returned agent_session_id/project_id values into subsequent calls instead of reusing names or titles. Use mode=\"targets\" to show active included targets, mode=\"metrics\" to report outreach response rates, mode=\"update_message\" or mode=\"generate_messages\" to draft target messages, mode=\"send_readiness\" to summarize review state, and mode=\"activate\" after explicit send approval. When the user asks you to draft outreach/messages/best asks for selected people, save the useful project state too: add_targets for the selected people, then update_message review_action=\"save\" for exact reviewed-later drafts. A target with outreach_status=\"queued_send\" was already queued for immediate single-target delivery by the user (app \"Send now\"); treat it as in flight like \"sending\" — do not re-draft, re-send, or include it in a bulk activate. Use agent_session mode=\"list\" to list/resume sessions and mode=\"switch_project\" with agent_session_id + project_id when the user wants this MCP session to work against a specific existing project."
    },
    "curl_examples": "# Discover the authorization server + JWKS\ncurl -s https://api.supercarl.ai/.well-known/oauth-protected-resource\ncurl -s https://api.supercarl.ai/.well-known/oauth-authorization-server\n\n# Dynamic Client Registration (RFC 7591)\ncurl -X POST https://api.supercarl.ai/oauth/register \\\n  -H \"Content-Type: application/json\" \\\n  -d '{\n    \"client_name\": \"My MCP Client\",\n    \"redirect_uris\": [\"https://my-client.example/callback\"],\n    \"token_endpoint_auth_method\": \"none\"\n  }'\n\n# Smoke-test /mcp with an API key (no OAuth required for scripts)\ncurl -X POST https://api.supercarl.ai/mcp \\\n  -H \"X-API-Key: \" \\\n  -H \"Content-Type: application/json\" \\\n  -H \"Accept: application/json, text/event-stream\" \\\n  -d '{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"tools/list\"}'",
    "privacy_policy": "https://supercarl.ai/privacy",
    "terms_of_service": "https://supercarl.ai/terms",
    "support_contact": "support@supercarl.ai",
    "directory_status": "preparing_submission"
  },
  "credit_enforcement": {
    "overview": "Super Carl charges credits for billable actions. Every authenticated response on enforced routes carries X-Carl-Credits-* headers; when the account owner hits the ceiling, mutating endpoints return HTTP 402 with a credits_exhausted body and MCP tool calls return a structured tool error.",
    "docs_url": "https://supercarl.ai/docs#credits",
    "policy": {
      "window_days": 30,
      "window_semantics": "The window begins at the timestamp of your first billable action inside the current window and closes 30 days later. When the ledger has no events inside the window, window_start and reset_at are both null and no reset timestamp is emitted until the next billable action.",
      "pool_scope": "Credits are pooled per account owner. Team seats and delegated calls draw from the owner's pool.",
      "tiers": [
        {
          "tier": "free",
          "credit_cap": 5,
          "window_days": 30
        },
        {
          "tier": "starter",
          "credit_cap": 50,
          "window_days": 30,
          "price_usd": 8,
          "estimated_detailed_searches": 500
        },
        {
          "tier": "starter_annual",
          "credit_cap": 50,
          "window_days": 30,
          "price_usd": 6.4,
          "estimated_detailed_searches": 500
        },
        {
          "tier": "pro",
          "credit_cap": 1000,
          "window_days": 30
        },
        {
          "tier": "annual",
          "credit_cap": 1000,
          "window_days": 30
        },
        {
          "tier": "team",
          "credit_cap": 1000,
          "window_days": 30
        }
      ],
      "admin_bypass": "Admin users bypass the block entirely — headers still emit, but 402 responses are never returned for them."
    },
    "debit_actions": [
      {
        "area": "People search (full)",
        "action_type": "search",
        "action_subtype": "results",
        "sources": [
          "POST /api/v1/search/people",
          "POST /search (in-app)"
        ]
      },
      {
        "area": "People search preview",
        "action_type": "search",
        "action_subtype": "preview",
        "sources": [
          "POST /api/v1/search/people/preview",
          "peopleSearchPreviewTool (agents / MCP)"
        ]
      },
      {
        "area": "Company search preview",
        "action_type": "search",
        "action_subtype": "preview",
        "sources": [
          "POST /api/v1/companies/search/preview",
          "companySearchPreviewTool (agents / MCP)"
        ]
      },
      {
        "area": "Job search (preview / with-people)",
        "action_type": "search",
        "action_subtype": "preview",
        "sources": [
          "POST /api/v1/search/jobs/preview",
          "POST /api/v1/search/jobs/with-people"
        ]
      },
      {
        "area": "Post/activity search (preview / with-people)",
        "action_type": "search",
        "action_subtype": "preview",
        "sources": [
          "POST /api/v1/search/posts/preview",
          "POST /api/v1/search/posts/with-people"
        ]
      },
      {
        "area": "Campaign export",
        "action_type": "search",
        "action_subtype": "export",
        "sources": [
          "campaignGenerationRoutes (outreach campaign data-set export)"
        ]
      },
      {
        "area": "Outreach delivery",
        "action_type": "outreach",
        "action_subtype": "on_platform | off_platform",
        "sources": [
          "Assignment worker post-send (LinkedIn + Super Carl direct message)"
        ]
      },
      {
        "area": "Voice sessions",
        "action_type": "voice_minutes",
        "action_subtype": null,
        "sources": [
          "Recorded when a voice session ends (actual duration)"
        ]
      },
      {
        "area": "LLM token usage",
        "action_type": "tokens",
        "action_subtype": "openai",
        "sources": [
          "tokenUsageService (every OpenAI call)"
        ]
      }
    ],
    "response_headers": {
      "applies_to": "Every authenticated response on routes wired to the enforceCreditCeiling pre-handler (full public search + enrich + campaign-export surface). Headers emit on successful responses and on the 402 exhaustion response.",
      "headers": [
        {
          "name": "X-Carl-Credits-Tier",
          "type": "string",
          "example": "free",
          "omitted_when": null,
          "description": "Account-owner tier slug. One of free, starter, starter_annual, pro, annual, team."
        },
        {
          "name": "X-Carl-Credits-Limit",
          "type": "integer",
          "example": "5",
          "omitted_when": "Tier is unlimited (limit === null).",
          "description": "Credit cap for the current window."
        },
        {
          "name": "X-Carl-Credits-Used",
          "type": "integer",
          "example": "4",
          "omitted_when": null,
          "description": "Credits consumed in the current window. 0 when the window is empty."
        },
        {
          "name": "X-Carl-Credits-Remaining",
          "type": "integer",
          "example": "1",
          "omitted_when": "Tier is unlimited (remaining === null).",
          "description": "limit minus used, clamped at 0."
        },
        {
          "name": "X-Carl-Credits-Reset-At",
          "type": "string (RFC 3339)",
          "example": "2026-05-14T17:22:03.000Z",
          "omitted_when": "Window is empty (no usage yet — window_start is null).",
          "description": "When the current window closes."
        },
        {
          "name": "X-Carl-Credits-Window-Days",
          "type": "integer",
          "example": "30",
          "omitted_when": null,
          "description": "Window length in days. Always present."
        }
      ]
    },
    "exhaustion_response": {
      "http_status": 402,
      "body_shape": "CreditsExhaustedError",
      "example": {
        "error": "credits_exhausted",
        "message": "You've used all 5 credits in your current credit period.",
        "tier": "free",
        "limit": 5,
        "used": 5,
        "remaining": 0,
        "reset_at": "2026-05-14T17:22:03.000Z",
        "upgrade_url": "https://supercarl.ai/upgrade",
        "docs_url": "https://supercarl.ai/docs#credits"
      },
      "client_detection_field": "error",
      "client_detection_value": "credits_exhausted",
      "notes": [
        "Key off the `error` field for client branching on HTTP responses.",
        "The parallel MCP structured error uses `error_code` rather than `error` — see mcp_error below.",
        "Clients should open upgrade_url to let the user upgrade."
      ]
    },
    "mcp_error": {
      "overview": "MCP has no HTTP-header surface at the tool layer, so credit metadata travels inside tool responses. Successful tool calls carry structuredContent.credits; over-limit tool calls return a tool error.",
      "success_annotation": {
        "shape": "CreditsAnnotation",
        "example": {
          "structuredContent": {
            "credits": {
              "tier": "free",
              "limit": 5,
              "used": 4,
              "remaining": 1,
              "reset_at": "2026-05-14T17:22:03.000Z"
            }
          }
        }
      },
      "over_limit_response": {
        "shape": "McpCreditsExhaustedError",
        "text_template": "Your Super Carl credits are used up. You've used {used}/{limit} credits in your current credit period. Share {upgrade_url}; free users can upgrade to Starter for 50 credits per month. Credits refresh on {reset_date} (in ~{days_left} days).",
        "example": {
          "isError": true,
          "content": [
            {
              "type": "text",
              "text": "Your Super Carl credits are used up. You've used 5/5 credits in your current credit period — credits refresh on 2026-05-14 (in ~21 days).\n\nAction required: tell the user they are out of Super Carl credits and cannot run more searches, outreach, or enrichment until they upgrade or wait for the reset. Share this upgrade link with them: https://supercarl.ai/upgrade Upgrading to Starter gives them 50 credits per month.\n\nUpgrade: https://supercarl.ai/upgrade\nDocs: https://supercarl.ai/docs#credits"
            }
          ],
          "structuredContent": {
            "error_code": "credits_exhausted",
            "tier": "free",
            "limit": 5,
            "used": 5,
            "remaining": 0,
            "reset_at": "2026-05-14T17:22:03.000Z",
            "upgrade_url": "https://supercarl.ai/upgrade"
          }
        },
        "client_detection_field": "structuredContent.error_code",
        "client_detection_value": "credits_exhausted"
      }
    },
    "status_endpoints": [
      {
        "endpoint": "GET /api/v1/credits/status",
        "auth": "X-API-Key",
        "description": "API-key authenticated rolling-window status. Mirrors the X-Carl-Credits-* headers. Safe to poll.",
        "response_shape": "CreditStatusResponse"
      },
      {
        "endpoint": "GET /users/me/credits/status",
        "auth": "session JWT",
        "description": "Session-authenticated variant used by the in-app out-of-credits modal and balance banner. Identical response shape; Cache-Control: no-store so retries after upgrade see fresh values.",
        "response_shape": "CreditStatusResponse"
      }
    ],
    "upgrade_url": "https://supercarl.ai/upgrade"
  }
}

```
