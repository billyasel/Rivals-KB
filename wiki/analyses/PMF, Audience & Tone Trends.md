---
type: analysis
date: 2026-07-08
---

# PMF, Audience & Tone Trends

Cross-corpus analysis of who the ~40 ingested companies are selling to, where product-market fit is (and isn't) showing up in their own self-presentation, and the recurring tonal/pitch strategies. Drawn from the Gist and Tone & Voice sections of every company page plus [[Landscape]].

## 1. Who they're appealing to

The corpus sorts into six audience tiers, and almost nobody is selling to classic enterprise:

| Audience | Companies | Notes |
|---|---|---|
| **Capital & dealmakers** (VC/PE, founders raising) | [[Affinity]], [[Metal]], [[Connect The Dots]] (VC/PE verticals), [[Slashy]] (investors) | The one segment with an entrenched incumbent (Affinity, 1,700+ institutions). Metal is its founder-side mirror. |
| **Founder-led sales & SMB teams** | [[Lightfield]], [[Folk]], [[Attio]], [[Gojiberry]] | "Salesforce wasn't built for a Series A" ([[Metal]]) is the shared subtext: the buyer is the founder-operator, not the CIO. |
| **GTM/RevOps practitioners** | [[Clay]], [[Orange Slice]], [[Origami]], [[Kondo]] (SDRs), [[The Swarm]], [[Super Carl]] | Sold as identity as much as tooling — Clay invented the "[[GTM Engineering|GTM engineer]]", The Swarm coined "Go-To-Network". |
| **The networked individual** (prosumer) | [[Dex]], [[Goodword]], [[Mesh]], [[Table]], [[Walnut]], [[Happenstance]], [[Kondo]] | Consultants, MBA students, founders, realtors — people whose *network is their livelihood*. Explicitly anti-pipeline ([[Personal CRM]]). |
| **Everyone / consumers** | [[Poke]], [[Pally]], [[Tomo]], [[Avec]], [[Beeper]], [[Series]], [[Zo]], [[Sauna]], [[NOX]] | The democratization pitch: EA-for-everyone ([[Pally]]: help "reserved for the powerful and the wealthy… handed to everyone"). |
| **Organizations & machines** | [[Intros AI]] (communities), [[Chief AI]] (gov/C-suite), [[data.Flowers]] (associations), [[People Data Labs]], [[Super Carl]], [[Social Physics Lab]] (developers/agents) | The B2B2C and infrastructure buyers — including, increasingly, **the AI agent itself** as the audience (see §2.4). |

**Trend: the buyer has moved down-market and down-org.** Nearly every pitch targets an individual with a credit card — founder, GTM engineer, SDR, solo operator, consumer — not a procurement process. Pricing confirms it: a dense prosumer band at **$12–30/mo** (Dex $12, Granola $14, Poke $19, Tomo $20, NOX $25, Slashy $25–30), credit-metered self-serve for GTM tools ($100–400/mo: [[Gojiberry]], [[Orange Slice]]), free tiers almost everywhere. Only [[Affinity]], [[Chief AI]], and [[Lightfield]]'s top tier ($3,000+/workspace, forward-deployed) sell high-touch.

**Trend: identity marketing over feature marketing.** The strongest positioning doesn't describe a user, it *mints* one: "GTM engineer" ([[Clay]]), "super connector" ([[Goodword]]: "We help every professional become a super connector"), "tastemakers" ([[Atrios]]), "highly networked individuals" ([[Superconnector]]), "data-driven founders" ([[Metal]]). The product is a badge for a self-image the company invented.

## 2. Where PMF is showing (and how it's pursued)

### 2.1 PMF concentrates where pain is monetary and urgent
The companies claiming real traction sit where a missed relationship costs money *this quarter*: pipeline ([[Clay]] 500k+ GTM teams), dealflow ([[Affinity]] 18T+ emails processed), fundraising ([[Metal]] — Techstars' default across 10,000+ founders), intros at scale ([[Boardy]] 135k+ intros, $67B capital introduced). By contrast the [[Personal CRM]] cluster — where the pain is diffuse guilt about neglected relationships — visibly fights retention ([[Dex]] claims 30k users after 7 years) and compensates with habit-app framing.

### 2.2 Time-to-value compression as the PMF strategy
The self-serve generation competes on minutes, not features: "Live in 5 minutes" ([[Gojiberry]]), "Three steps. Zero setup." ([[Orange Slice]]), sub-30-second setup ([[Vellum]]), "First results today." The implicit theory: in a crowded space, PMF is found by whoever gets to the aha-moment before the trial curiosity expires.

### 2.3 Distribution hacks substitute for category creation
Only Clay truly built a category. The rest pursue PMF through channels: **comparison/programmatic SEO machines** ([[Folk]], [[Vellum]], [[Kondo]], [[Origami]], plus the profile-page directories of [[Happenstance]], [[Mesh]], [[Village]]) and **the Claude/MCP ecosystem** — the single most common third-party dependency in the corpus ([[Landscape]] tension #7). [[Orange Slice]]'s `npx` command and [[Super Carl]]'s agent-readable docs treat *someone else's agent* as the distribution surface ([[Network as API]]).

### 2.4 The audience is becoming the agent
The most forward-leaning PMF bet: your customer's AI, not your customer. [[Super Carl]]'s docs are written *to* the consuming agent ("Context guidance" per page); [[Connect The Dots]], [[The Swarm]], [[Goodword]], [[NOX]], [[Metal]] all expose their graphs via MCC/MCP. This is PMF hedging — if the interface war is lost to Claude/ChatGPT, be the data layer inside the winner.

### 2.5 Bundling signals feature-moat exhaustion
[[Table]] bundles enrichment + bot-free meeting notes + auto-intros; [[NOX]] eats personal CRM from the inbox side; every assistant is "one step from everyone else's category" ([[Landscape]] cluster 7). When features converge this fast, the moat rhetoric migrates to data, memory, and network ([[Company Brain]], [[Pooled Networks]]) — and, tellingly, several companies now *sell that thesis to users*: "In the age of AI, your network is your moat" ([[Goodword]]).

## 3. Tonality & pitch trends

### 3.1 Everyone pitches against an enemy
Anti-positioning is near-universal; the enemies form a map of their own:
- **Legacy CRM / Salesforce-era data entry** — [[Attio]], [[Lightfield]], [[Metal]], [[Folk]] ([[AI-Native CRM]])
- **Cold outreach & spam** — [[Connect The Dots]] ("Cold emails get deleted. Warm introductions get meetings."), [[The Swarm]], [[Gojiberry]]
- **LinkedIn** — [[Connect The Dots]] ("LinkedIn shows connections. CTD shows relationships."), [[Kondo]], [[Walnut]] (vs. the static resume)
- **Meeting bots / surveillance** — [[Granola]] ("No bot. No notification."), [[Table]], [[NOX]] (on-device)
- **The attention economy** — [[Avec]] ("Your inbox is not your life."), [[Series]] ("No scrolling. No vanity. Just people.")
- **Static databases** — [[Origami]] (vs. ZoomInfo/Apollo), [[data.Flowers]] ("fossil data")
- **Each other** — [[Orange Slice]] and [[Origami]] vs. Clay's complexity; [[Vellum]]'s comparison-SEO vs. every rival assistant

### 3.2 The product as a character
[[Product as Persona]] is the era's defining tonal move: [[Boardy]] speaks entirely in first person ("I know who you should meet before you do"), [[Poke]] is "as real as a friend," [[Town]]'s Townies have names and email addresses, [[Tomo]] texts in lowercase gen-z, and even B2B [[Attio]] anthropomorphizes ("Picks up leads at 2am."). The pitch beneath it: you're not buying software, you're hiring someone.

### 3.3 The humanism paradox
AI companies selling *humanity* is the corpus's most striking register: "Our mission is to nurture human relationships. It will become even more important in the age of AI" ([[Table]]); "Keep it simple, keep it human" ([[Pally]]); "Every relationship, remembered" ([[Mesh]]); [[Dex]]'s thoughtfulness-and-Dunbar framing; [[Granola]]'s presence-and-discretion brand. Warmth is the differentiator precisely because the underlying capability (automation) is what users fear.

### 3.4 Register maps to buyer — a tonal spectrum
- **Blunt money-talk** for gig/sales audiences: [[Superconnector]] ("Stop Chasing. Start Closing."), [[Origami]] (templates "ready to steal"), [[Slashy]] (hustle-empathetic YC register)
- **Stat-and-system talk** for ops buyers: [[Attio]], [[Metal]] ("precision game"), [[Village]] (counters, ×26 multipliers), [[People Data Labs]] (match rates, latency)
- **Craft-and-care** for prosumers/consumers: [[Clay]] ("built with love"), [[Folk]] ("beautifully simple"), [[Avec]], [[Pally]]
- **Manifesto/essay** for believers and talent: [[Lightfield]], [[Sauna]], [[NOX]], [[Sentience]], [[data.Flowers]], [[Social Physics Lab]]
- **Trust-posture copy** cutting across all of them: bot-free, on-device, compliant, "yours" ([[Landscape]] tension #6) — the tonal separator from the spam-adjacent last generation.

### 3.5 Tone as a PMF signal
The registers correlate with traction. Companies with claimed scale speak in **customer numbers and concrete workflows** (Clay, Boardy, Happenstance 400k users, Tomo 500k users, Granola's dense practical content). The **grandiose-manifesto** register clusters at the pre-PMF end: [[Sentience]] ("Path to Emulating the Mind"), [[Social Physics Lab]] (civilizational claims, no customers addressed), [[Walnut]] ("cognitive legacy," invite-only), [[NOX]] ("The greatest messaging platform on earth"). A rough law of this landscape: **the size of the claimed vision is inversely proportional to the amount of demonstrated usage** — with [[Lightfield]] and [[Sauna]] as the interesting middle cases that use essays as credibility rather than compensation.

## Bottom line

The space has collectively abandoned enterprise sales for individual-first PMF: mint an identity, price at prosumer levels, compress time-to-value to minutes, and distribute through SEO and the Claude/MCP ecosystem. Tonally, everyone (a) fights a named enemy, (b) personifies the product, and (c) sells human warmth as the wrapper on automation. The traction, by the companies' own telling, concentrates where relationship failure has an immediate dollar cost — pipeline, deals, fundraising — while the personal-relationship products compensate for diffuse pain with care-register branding, and the most cosmic voices belong to the products with the least visible usage.
