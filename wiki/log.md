---
type: log
---

# Log

Append-only record of wiki operations, newest last. Entry format: `## [YYYY-MM-DD] prefix | Subject` where prefix ∈ ingest, query, lint, schema.

## [2026-07-06] schema | Crawl run
Firecrawl crawl of 44 sites completed: 517 pages captured into `raw/`, 15 pages/site limit, depth 3. `atrios` failed (site blocks automated access). See `raw/_run-summary.md`.

## [2026-07-07] schema | Wiki bootstrap
Created CLAUDE.md (schema: layers, conventions, company/concept templates, ingest/query/lint workflows), wiki skeleton (`companies/`, `concepts/`, `analyses/`), index.md with all 45 companies as pending, Landscape.md stub, and this log. No companies ingested yet.

## [2026-07-07] ingest | Attio
Created Attio.md + first 5 concept pages (AI-Native CRM, AI Agents for GTM, Data Enrichment, Email Sequencing, Workflow Automation). Key finding: Attio has pivoted hard to "revenue platform" with a named roster of 8 AI agents; forbids cold outreach on its own sequences; customer base is AI-startup-heavy (Granola is both customer and integration).

## [2026-07-07] ingest | Affinity
Created Affinity.md + concepts Relationship Intelligence, Warm Introductions, Automated Activity Capture. Key findings: category-definer for relationship intelligence; comparison-page arsenal explicitly targets Attio; Alliances = cross-firm network pooling; own content ranks Claude and Granola above itself as VC AI tools.

## [2026-07-07] ingest | Avec
Created Avec.md + concept AI Email & Messaging. Consumer swipe-first AI email client (Berkeley; Lightspeed/Haystack-backed); anti-attention-economy positioning — an outlier vs. the GTM cluster.

## [2026-07-07] ingest | Beeper
Created Beeper.md; added to AI Email & Messaging. Automattic-owned universal chat app on Matrix; privacy/open-source identity; Desktop API is the hook that makes it upstream infrastructure for relationship tools.

## [2026-07-07] ingest | Boardy
Created Boardy.md (partial, 1 page) + concepts AI Matchmaking, Product as Persona. First-person AI superconnector; company fully hidden behind the character; 135k+ intros / $67B capital claimed.

## [2026-07-07] ingest | Clay
Created Clay.md + concept GTM Engineering. Orchestration-layer positioning (complements Salesforce/HubSpot, unlike Attio); Anthropic & OpenAI are flagship customers; huge programmatic-SEO + partner-agency + job-board flywheel around the "GTM engineer" role.

## [2026-07-07] ingest | Connect The Dots
Created Connect The Dots.md (slug ctd) + concept Network as API. Salesforce-veteran founders; anti-LinkedIn/anti-cold-outreach warm-path graph; deepest MCP/Claude integration seen yet; ghost emails; free individual tier undercuts Affinity from below.

## [2026-07-07] ingest | data.Flowers
Created data.Flowers.md (slug `data`) + concept Ecosystem Mapping. Founder-led studio (Aleks Jakulin, PNG co-creator); "living data"/data-sovereignty manifesto; serves associations/events/consultants, not GTM teams.

## [2026-07-07] ingest | Folk
Created Folk.md; cross-linked into 6 concepts. SMB "beautifully simple" AI CRM; research assistant openly powered by People Data Labs + Perplexity; writes Attio migration guides; MCP-forward.

## [2026-07-07] ingest | GBrain, Chief AI
Created GBrain.md (partial; Garry Tan OSS agent-brain, YC company-brain RFS) + Chief AI.md (govtech principal-operations platform, Denver Mayor flagship). New concepts: Company Brain, AI Chief of Staff.

## [2026-07-07] ingest | Dex
Created Dex.md + concept Personal CRM. YC S19 personal CRM; anti-sales-CRM identity; KIT cadence engine. Important disambiguation surfaced: clay.earth ("Clay/Mesh", personal CRM) != clay.com (Clay, GTM platform).

## [2026-07-07] ingest | Gojiberry
Created Gojiberry.md + concept Intent Signals. French autonomous sales agent; "target conversations, not profiles" doctrine; agrees cold outbound is dead but answers with timing (intent) not trust (warm intros); Claude/LinkedIn MCP interface.

## [2026-07-07] ingest | Goodword
Created Goodword.md. Networking copilot (Dell/Fischer); voice-call debriefs; tiered network sharing; Claude MCP; explicit "copilot not agent" stance vs Boardy-style brokers; integrates Granola + Luma.

## [2026-07-07] ingest | Granola
Created Granola.md + concept Meeting Intelligence. Bot-free AI notepad; anti-Otter/Fireflies positioning; integration hub consumed by Attio, Affinity, Goodword; Briefs feature drifts toward Company Brain.

## [2026-07-07] ingest | Happenstance
Created Happenstance.md + concept Pooled Networks (retro-linked CTD, Affinity, Goodword, Boardy). AI network search with friend pooling + huge public-profile SEO surface; Sidedoor job-referral wedge.

## [2026-07-07] ingest | NOX
Created NOX.md (slug heynox). AI unified inbox, on-device wedge; names Beeper/Poke/Texts/Front in comparison pages; OpenAI-backed but ships Claude Sonnet 4.5; iMessage-CRM feature encroaches on personal CRMs; Caspian assistant teased.

## [2026-07-07] ingest | Humans&
Stub only: all 6 crawled humansand.ai pages contain just the Terms of Use (JS-rendered site). Marked no-content; re-crawl candidate.

## [2026-07-07] ingest | Intros AI
Created Intros AI.md. Community-matchmaking SaaS (Brunch Guy origin story); B2B2C angle vs consumer superconnectors; Techstars/Morning Brew/On Deck cases.

## [2026-07-07] ingest | Lightfield
Created Lightfield.md. Tome founders' AI-native CRM; "world model" taxonomy vs AI-washed CRMs; anti-knowledge-graph essay (tension w/ GBrain/graph vendors); agentic migration = "moats dissolving" thesis; recommends Folk, compares Attio.

## [2026-07-07] ingest | Mesh
Created Mesh.md (slug `me`, me.sh). Personal/team relationship memory; likely clay.earth's rebrand (inference via Dex's "Clay (Mesh)" review); Happenstance-style public-profile SEO directory.

## [2026-07-07] ingest | Metal
Created Metal.md + concept Fundraising Intelligence. Founder-side mirror of Affinity; Autopilot "capital back office" agent; MCP plan tier; Techstars default platform across 10k founders.

## [2026-07-07] ingest | Orange Slice
Created Orange Slice.md. Indie-priced Clay rival; strongest "distribute via Claude Code/MCP" pattern in corpus (npx one-liner + published cold-email skill file); Pirros case replaced 1 FTE.

## [2026-07-07] ingest | Origami
Created Origami.md. Prompt-to-list AI SDR; long-tail/local-business data wedge vs ZoomInfo/Apollo; explicitly anti-Clay-complexity; built-in email + LinkedIn sequencing; pure programmatic-SEO site.

## [2026-07-07] ingest | Pally, People Data Labs
Created Pally.md (text-message chief of staff for everyone; integrates Granola) and People Data Labs.md (+ concept B2B Data-as-a-Service; $45M Series B, CEO transition, Job Posting API). PDL confirmed as Folk's enrichment supplier — first explicit supply-chain edge in the graph.

## [2026-07-07] ingest | Poke
Created Poke.md. Interaction Co.'s text-native assistant; Recipes/Kitchen platform + API + MCP; Poke Human at Ultra tier; named rival of NOX; near-identical pitch to Pally.

## [2026-07-07] ingest | Sauna
Created Sauna.md + concept Personal Software. Multiplayer AI coworker (YC/Spark); on-demand bespoke apps (incl. a personal CRM, founder CRM, Superhuman clone) — generates category rivals as disposable software; connects to Lightfield's dissolving-moats thesis.

## [2026-07-07] ingest | Sentience
Created Sentience.md + concept Digital Twin. Total-capture digital twin (NYC, Mac beta); 7-phase mind-emulation master plan; team twins chattable on site.

## [2026-07-07] ingest | Series
Created Series.md (partial, 4 pages). AI-friend social network in iMessage (The Founder Series, Inc.); anti-scroll positioning; Forbes/WSJ press.

## [2026-07-07] ingest | Slashy
Created Slashy.md. YC S25 AI email client; founders literally work as users' EAs ("Be the Product"); voice-learning drafts + owed-reply tracking; positions vs Gemini-in-Gmail and post-Superhuman.

## [2026-07-07] ingest | Social Physics Lab
Created Social Physics Lab.md (partial, 2 pages). Math-prodigy protocol lab; agents negotiating trust/IP directly — theoretical endgame of the warm-intro/matchmaking cluster.

## [2026-07-07] ingest | Super Carl
Created Super Carl.md (partial; crawl captured docs only). Most agent-first architecture in corpus: people search + enrichment + multi-channel outreach (incl. a native referral primitive) entirely via API/MCP with agent-directed docs.

## [2026-07-07] ingest | Superconnector
Created Superconnector.md. Paid-intro marketplace with published bounty economics (AngelList $750-3,750/lead); philosophical rival to Boardy (monetize vs automate the superconnector); commodified-trust tension noted in Warm Introductions.

## [2026-07-07] ingest | The Swarm, Eigen
Created The Swarm.md (Go-To-Network hive + data platform; ex-Sequoia founder; closest CTD rival; sells both app and data) and Eigen.md stub (no-content, jobs link only).

## [2026-07-07] ingest | Tomo
Created Tomo.md (partial, 3 pages). Consumer personal AI via SMS; accountability/companion framing distinguishes it in the assistant cluster; 500k users claimed.

## [2026-07-07] ingest | Town
Created Town.md. Personified Townies w/ dedicated emails; A2A assistant collaboration GA; Anthropic primary provider; Series A June 2026; best safety-approvals articulation in assistant cluster.

## [2026-07-07] ingest | Kondo
Created Kondo.md (slug trykondo). Superhuman-for-LinkedIn productivity layer; draws the productivity-vs-automation compliance line; HubSpot DM sync; pure SEO-content site.

## [2026-07-07] ingest | Table
Created Table.md (slug usetable). Most feature-convergent personal CRM: Dex+Granola+Goodword behaviors in one Mac app; claims "first AI-native personal CRM."

## [2026-07-07] ingest | Vellum
Created Vellum.md. Pivoted from LLM tooling to open-source personal AI assistant; credential-isolation trust wedge; wages comparison-SEO war on Lindy/Manus/Copilot/Cowork; corrected earlier guess that Vellum was fundraising-related.

## [2026-07-07] ingest | Village
Created Village.md. Reach-maximalist relationship intelligence (inferred 2nd/3rd degree from public data, 4.77B relationships); app+API; giant programmatic directory; sharpens the privacy-vs-reach axis vs CTD.

## [2026-07-07] ingest | Walnut, Zo
Created Walnut.md (partial; network second-brain + multi-agent networking) and Zo.md (personal cloud computer; skills marketplace; Brooklyn). All 44 crawlable companies now ingested; atrios remains no-content.

## [2026-07-07] ingest | Atrios
Upgraded atrios from no-content to partial: the single crawled signup page reveals a paid-intro marketplace ("tastemakers", both sides paid) — direct Superconnector rival. Index row corrected.

## [2026-07-07] lint | Full-graph pass
Post-ingest lint: fixed 6 broken wikilinks (Heynox→NOX, Intros→Intros AI, Orangeslice→Orange Slice, Me.bot→Mesh, de-linked Superhuman/Texts); zero orphan pages; zero pending index rows. Final counts: 45 company pages, 24 concept pages, Landscape synthesis written (8 clusters, 7 tensions).

## [2026-07-08] query | PMF, Audience & Tone Trends
Filed wiki/analyses/PMF, Audience & Tone Trends.md from Gist + Tone sections of all company pages. Key findings: near-total abandonment of enterprise sales for individual-first PMF ($12–30/mo prosumer band); identity-minting as positioning (GTM engineer, super connector, tastemakers); universal anti-positioning; tone correlates inversely with demonstrated traction (manifesto register clusters pre-PMF). Linked from index and Landscape.
