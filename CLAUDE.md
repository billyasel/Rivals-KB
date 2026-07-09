# Rivals-KB — Competitive Landscape Knowledge Base

A persistent, LLM-maintained wiki analyzing ~45 companies in the networking / CRM / relationship-intelligence / GTM-automation space. The raw layer is crawled website content; the wiki layer is your synthesis of what each company is, does, sounds like, and believes — structured so the common threads between rivals surface as links in the Obsidian graph.

**Goal:** for each company, capture the product/features, about/company story, tone of voice, vision/positioning, and overall gist from its website — thoroughly but in a consistent structure, so cross-company patterns (shared categories, overlapping features, rival positioning, common enemies) become visible as `[[wikilinks]]`.

## Layers

1. **`raw/`** — immutable crawled website markdown, one folder per company (e.g. `raw/attio/`). Each file has frontmatter with `site`, `source_url`, `crawled_at`. **Never modify anything in `raw/`.** `raw/_run-summary.md` records the crawl run. Note: `raw/atrios/` has no usable content (crawl blocked).
2. **`wiki/`** — LLM-owned synthesis layer. You create, update, and cross-link everything here. The user reads it in Obsidian (graph view matters — link liberally and precisely).
3. **`CLAUDE.md`** — this schema. Update it when conventions evolve; note schema changes in the log.

## Wiki structure

```
wiki/
  index.md           # catalog of all pages — read this FIRST when answering queries
  log.md             # append-only chronological record of ingests/queries/lints
  Landscape.md       # evolving synthesis: the map of the whole space
  companies/         # one page per company (the core unit)
  concepts/          # shared themes: categories, features, positioning patterns
  analyses/          # filed query answers: comparisons, deep-dives, matrices
```

## Conventions

- **Filenames are link targets.** Use the company's real display name in Title Case: `Attio.md`, `Clay.md`, `People Data Labs.md`. The raw folder name is often a domain slug (`ctd`, `me`, `data`) — determine the actual company name from the site content and name the page after that, recording the slug in frontmatter.
- **Wikilinks everywhere.** Link company↔company (rivals, comparisons, integrations mentioned on their sites), company↔concept, analysis↔everything it draws on. A link to a not-yet-existing concept page is fine — it marks a page worth creating. Prefer `[[Exact Page Name]]`; use `[[Page|display text]]` when needed for prose flow.
- **Frontmatter on every wiki page** (enables Dataview + graph filtering):

  Company pages:
  ```yaml
  ---
  type: company
  name: Attio
  slug: attio          # raw/ folder name
  website: https://attio.com
  categories: [ai-crm, gtm-platform]   # kebab-case, reuse existing ones from index.md
  status: ingested     # ingested | partial | no-content
  ingested: 2026-07-07
  source_pages: 15
  ---
  ```

  Concept pages: `type: concept`. Analysis pages: `type: analysis`, plus `date:`.
- **Citations.** When a claim comes from a specific raw page, cite it inline as a plain relative link, e.g. `([source](../../raw/attio/attio_home.md))`. Don't wikilink into `raw/` — keep the graph clean of source files.
- **Categories are a controlled vocabulary.** Before inventing a new category tag, check the Concepts section of `index.md` and reuse. Each category should eventually have a concept page.

## Company page template

Every company page follows this skeleton (omit a section only if the site genuinely gives nothing; say so if notable):

```markdown
# {Name}

> One-sentence gist in their own register — what they are and for whom.

## Gist
2–4 sentences: what the company is, the job it does, who it's for, how it's positioned. This is the summary a reader gets from hovering the link.

## Product & Features
Thorough. The actual product surface: core objects/workflows, named features, AI capabilities, integrations, platform vs. point-tool, pricing model if shown. Use subheads/bullets. Link shared capabilities to concept pages, e.g. [[Data Enrichment]], [[AI Agents for GTM]].

## About & Story
Founding story, team, funding, location, stage — whatever the site reveals. Company-stated facts only; flag inference as inference.

## Tone & Voice
How the website *sounds*: register, vocabulary, design-adjacent cues visible in copy, who they're performing for. Quote 1–3 short representative lines.

## Vision & Positioning
The world they claim we're moving toward, the enemy/status quo they define themselves against, category they claim ([[AI-Native CRM]], [[Relationship Intelligence]]…), explicit competitor call-outs.

## Connections
- **Rivals / overlaps:** [[Company]] — one clause on the nature of the overlap.
- **Concepts:** the [[concept]] pages this company instantiates.
- **Mentions:** companies this site names directly (comparisons, integrations, customers).

## Sources
Raw pages read, as a bullet list of relative links with one-line descriptions.
```

## Concept page template

```markdown
# {Concept}

Definition in 2–3 sentences — what the pattern is and why it matters in this landscape.

## Companies
- [[Company]] — how they instantiate it (one line each).

## Notes
Variations, tensions, contradictions between companies' takes on it.
```

## Workflows

### Ingest (one company)
1. List and read **all** files in `raw/{slug}/` (they're small crawled pages; read them all, home page first).
2. Write/update `wiki/companies/{Name}.md` per the template.
3. Update or create the `wiki/concepts/` pages the company touches (add it to their Companies list).
4. Update `wiki/index.md`: fill in the company's row (real name, categories, one-liner, status); add any new concept pages.
5. Update `wiki/Landscape.md` if the company shifts the overall map (new cluster, new tension).
6. Append to `wiki/log.md`.
7. Briefly report key takeaways to the user — especially surprising positioning or strong overlaps with already-ingested companies.

Default to ingesting in batches the user requests. When ingesting multiple companies, still do the cross-linking pass per company — don't defer links to "later."

### Query
1. Read `wiki/index.md` to find relevant pages; drill into them (fall back to `grep -ril` over `wiki/` then `raw/` if the index doesn't surface it).
2. Synthesize with citations.
3. If the answer is durable (comparison, matrix, cluster analysis), file it as `wiki/analyses/{Descriptive Name}.md`, link it from the pages it covers, add to index and log.

### Lint
Health-check the wiki: contradictions between pages, orphan pages (no inbound links), concepts mentioned but pageless, companies missing from concept lists, stale index rows, broken wikilinks. Report findings, fix mechanical issues, log the pass.

## Log format

Append-only entries in `wiki/log.md`, newest last:

```
## [YYYY-MM-DD] ingest | Attio
One–three lines: what was created/updated, notable findings.
```

Prefixes: `ingest | query | lint | schema`. Parseable via `grep "^## \[" wiki/log.md | tail -5`.
