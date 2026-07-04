# Repository---Humanizer — a book/media companion wiki

An LLM-maintained **companion wiki for reading**. As you read a book (or watch a
series), you drop each chapter into `raw/` and ask your LLM agent to ingest it.
The agent builds and maintains interlinked pages for characters, places, themes,
and plot — a spoiler-safe, ever-growing companion, like a personal fan wiki that
writes itself as you go.

It's built on the [LLM Wiki](docs/llm-wiki.md) pattern: instead of re-deriving
knowledge from raw documents on every question (RAG), the LLM **compiles a
persistent, interlinked wiki once and keeps it current**. The cross-references
are already there; the synthesis already reflects everything you've read.

> You curate sources and ask questions. The LLM does the reading, summarizing,
> cross-referencing, filing, and bookkeeping. Obsidian is the IDE, the LLM is the
> programmer, the wiki is the codebase.

## Layout

```
raw/          immutable source documents (chapters) — the LLM never edits these
wiki/         the LLM-generated, interlinked knowledge base
  index.md      catalog of every page
  log.md        append-only history of ingests/queries/lints
  overview.md   the book's evolving synthesis + reading progress
  characters/   places/   themes/   plot/   sources/
docs/         the original LLM Wiki pattern description
CLAUDE.md     the schema — how the LLM maintains this wiki (read this first)
```

## How to use it

1. **Open the repo in your LLM agent** (Claude Code, Codex, etc.). It reads
   [`CLAUDE.md`](CLAUDE.md) and knows how to operate the wiki.
2. **Ingest a chapter.** Add a file under `raw/<work>/chNN-<slug>.md` and say:
   *"Ingest Chapter 2."* The agent writes a summary, updates character/place/
   theme/plot pages, and refreshes `index.md`, `overview.md`, and `log.md`.
3. **Ask questions.** *"How has Alice's character developed so far?"* The agent
   reads the relevant pages, answers with citations, and can file good answers
   back into the wiki so your explorations compound.
4. **Lint periodically.** *"Health-check the wiki."* The agent flags
   contradictions, orphan pages, missing cross-references, and spoiler leaks.

**Pairs beautifully with [Obsidian](https://obsidian.md/):** open `wiki/` as a
vault to browse the `[[wikilinks]]`, use graph view to see the shape of the
story, and let the agent edit while you read alongside.

## The seeded example

This repo ships with *Alice's Adventures in Wonderland* (Lewis Carroll, 1865,
public domain) ingested through **Chapter 1**, so you can see the conventions in
action before adding your own book:

- Source: [`raw/alice-in-wonderland/ch01-down-the-rabbit-hole.md`](raw/alice-in-wonderland/ch01-down-the-rabbit-hole.md)
- Summary: [`wiki/sources/alice-in-wonderland-ch01.md`](wiki/sources/alice-in-wonderland-ch01.md)
- Start browsing: [`wiki/index.md`](wiki/index.md) · [`wiki/overview.md`](wiki/overview.md)

To start your own wiki, delete `raw/alice-in-wonderland/` and the example
`wiki/` pages (or keep them as a reference), then ingest your first chapter.

## Spoiler discipline

Every wiki page carries an `updated_through` field marking how far it's been
read. The agent only writes what's been revealed up to the latest ingested
chapter — it won't spoil what's ahead, even for a book it already knows.
