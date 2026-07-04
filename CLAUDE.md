# CLAUDE.md — Wiki Schema & Operating Manual

This file is the **schema** for a book/media companion wiki built with the
[LLM Wiki](docs/llm-wiki.md) pattern. It tells you (the LLM agent) how the wiki
is structured and exactly how to behave when ingesting sources, answering
questions, and maintaining the wiki. Read it in full at the start of every
session. You and the human co-evolve this file over time.

> **One-line mental model:** Obsidian is the IDE, you are the programmer, the
> wiki is the codebase. The human curates sources and asks questions; you do all
> the reading, summarizing, cross-referencing, filing, and bookkeeping.

## What this wiki is

A **companion wiki for reading a book** (or a series, show, or film). As the
human reads, they drop each chapter (or scene/episode) into `raw/` and ask you
to ingest it. You build and maintain interlinked pages for characters, places,
themes, and plot threads, plus a per-chapter summary and an evolving overview.
By the end there is a rich, spoiler-safe companion wiki — think a personal
[Tolkien Gateway](https://tolkiengateway.net/wiki/Main_Page) built as you read.

The seeded example is *Alice's Adventures in Wonderland* by Lewis Carroll,
ingested through Chapter 1. Delete or keep it as you like; it exists to show the
conventions in action.

## The three layers

1. **Raw sources — `raw/<work>/`** — Immutable source documents (chapters,
   scenes, transcripts). **Never edit these.** They are the source of truth. One
   subdirectory per work; one file per chapter/unit, zero-padded and slugged
   (`ch01-down-the-rabbit-hole.md`).
2. **The wiki — `wiki/`** — Everything you generate and own. Create, update,
   cross-link, and keep it consistent. The human reads it; you write it.
3. **The schema — this file** — How the wiki works. Update it when conventions
   change.

## Directory structure

```
raw/                         immutable sources (source of truth)
  <work-slug>/
    chNN-<slug>.md
wiki/
  index.md                   catalog of every page (content-oriented)
  log.md                     append-only chronological record
  overview.md                the book's evolving synthesis / reading tracker
  characters/<slug>.md       one page per character
  places/<slug>.md           one page per location
  themes/<slug>.md           one page per theme / motif
  plot/<slug>.md             plot threads and per-chapter beats
  sources/<work>-chNN.md     one summary page per ingested chapter
docs/
  llm-wiki.md                the original pattern description (reference)
```

Create category directories lazily — only when the first page needs them.

## Page conventions

**Every wiki page starts with YAML frontmatter** (so Obsidian Dataview can query
it). Fields vary by `type`:

```yaml
---
type: character            # character | place | theme | plot | source | overview
aliases: ["The Rabbit"]    # alternate names (helps search & linking)
tags: [wonderland, animal]
first_appearance: "Ch. 1"  # where this entity first shows up
updated_through: "Ch. 1"   # SPOILER BOUNDARY — see below
sources: 1                 # how many raw sources contribute to this page
---
```

- **Wikilinks.** Cross-reference other pages with Obsidian-style `[[slug]]` or
  `[[slug|display text]]`. Link generously — the graph view is a primary way the
  human navigates. Every character/place/theme mention on a page should link to
  its page if one exists.
- **Citations.** Attribute claims to their source chapter, e.g. `(Ch. 1)` or a
  link to the source page `[[alice-in-wonderland-ch01]]`. A reader should be able
  to trace any claim back to raw text.
- **Spoiler discipline (critical for a reading companion).** Only write what has
  been revealed *up to and including* the latest ingested chapter. Never leak
  later plot developments, even if you know the book. Record how far each page
  has been carried in `updated_through`. When you ingest a new chapter, extend
  pages forward — don't retro-fill from outside knowledge.
- **Concise and factual.** Summaries over transcription. Note ambiguity and open
  questions explicitly (a `## Open questions` section is encouraged). Flag
  contradictions between sources rather than silently overwriting.

### Page shapes (guidelines, not rigid templates)

- **Character** — one-line identity; description/role; key actions per chapter;
  relationships (linked); notable quotes; open questions.
- **Place** — what/where; what happens there; connected places & characters.
- **Theme** — the idea in one line; how it manifests (with chapter citations);
  related themes.
- **Source (per chapter)** — 2–5 sentence summary; key beats as a list; entities
  introduced (linked); links to every page this chapter touched.
- **Overview** — logline; reading progress (chapters ingested); cast &
  locations at a glance; the evolving reading of the work.

## Operations

### Ingest (the core loop)

When the human adds a source to `raw/` and asks you to process it:

1. **Read** the raw file fully.
2. **Discuss** the key takeaways briefly with the human before writing.
3. **Write the source summary** at `wiki/sources/<work>-chNN.md`.
4. **Update entity pages** — create or extend character/place/theme/plot pages
   for everything the chapter introduces or advances. A single chapter commonly
   touches 8–15 pages. Bump each page's `updated_through` and `sources`.
5. **Update `overview.md`** — reading progress and any shift in the synthesis.
6. **Update `index.md`** — add a catalog row for every new page.
7. **Append to `log.md`** — one entry (see format below).
8. **Report** which pages you created vs. updated.

Prefer ingesting one source at a time and staying involved with the human,
unless they ask for a batch pass.

### Query

When the human asks a question:

1. Read `index.md` to find relevant pages, then drill into them.
2. Synthesize an answer **with citations** back to chapters/pages.
3. **Offer to file good answers back into the wiki** as a new page (e.g. a
   comparison, a character-relationship map, a thematic analysis). Valuable
   explorations should compound in the wiki, not vanish into chat. If filed, add
   it to `index.md` and `log.md`.
4. Respect the spoiler boundary: answer from what's been ingested unless the
   human explicitly asks you to reason beyond it.

### Lint (health check)

When asked to lint the wiki, look for and report:

- Contradictions between pages; stale claims superseded by newer chapters.
- Orphan pages (no inbound links) and missing cross-references.
- Important entities mentioned but lacking their own page.
- Broken `[[wikilinks]]` and pages whose `updated_through` lags the latest
  ingested chapter.
- Spoiler leaks (content ahead of `updated_through`).
- Suggest new questions worth investigating.

## index.md and log.md

- **`index.md` is content-oriented** — a catalog of every page grouped by
  category, each with a link and a one-line summary. Update it on every ingest
  and whenever you file a query result. Read it first when answering questions.
- **`log.md` is chronological** — append-only. Each entry begins with a
  consistent, greppable prefix so `grep "^## \[" wiki/log.md | tail -5` shows
  recent activity:

  ```
  ## [YYYY-MM-DD] ingest | Alice — Ch. 1: Down the Rabbit-Hole
  Created: alice, the-white-rabbit, ... | Updated: overview, index
  ```

  Types: `ingest`, `query`, `lint`, `schema`. Use the human's real date
  (ask or infer from context; do not invent one).

## Conventions for AI assistants

1. **Read before editing.** Always read a page (and the relevant raw source)
   before changing it.
2. **You own `wiki/`, never `raw/`.** Treat raw sources as read-only truth.
3. **No fabrication.** Only record what the sources support. Mark inferences as
   inferences and unknowns as unknowns.
4. **Minimal, focused edits.** Extend pages; don't rewrite wholesale. Keep
   commits atomic with clear messages.
5. **Keep the graph healthy.** Add wikilinks and index/log entries as you go —
   the bookkeeping is the whole point of the system.
6. **Update this schema** when structure, page shapes, or workflows change.

## Optional tooling (add when the wiki outgrows the index)

At moderate scale the `index.md` catalog is enough to navigate. If the wiki
grows past a few hundred pages, consider a local markdown search engine such as
[qmd](https://github.com/tobi/qmd) (BM25 + vector, on-device, has a CLI and MCP
server), or a simple grep-based search script. Document any tooling here.
