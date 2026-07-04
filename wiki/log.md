# Log

Append-only, chronological record of what happened in the wiki. Each entry
starts with `## [YYYY-MM-DD] <type> | <title>` so the log stays greppable:
`grep "^## \[" wiki/log.md | tail -5`.

Types: `ingest` · `query` · `lint` · `schema`.

---

## [2026-07-04] schema | Wiki initialized (book-companion, LLM Wiki pattern)
Established the three-layer structure (`raw/`, `wiki/`, `CLAUDE.md`), page
conventions, and ingest/query/lint workflows. Added `docs/llm-wiki.md` reference.

## [2026-07-04] ingest | Alice — Ch. 1: Down the Rabbit-Hole
Source: `raw/alice-in-wonderland/ch01-down-the-rabbit-hole.md`.
Created: alice, the-white-rabbit, dinah, the-rabbit-hole, the-hall-of-doors,
the-garden, curiosity, size-and-transformation, nonsense-and-childlike-logic,
the-pursuit-of-the-white-rabbit, alice-in-wonderland-ch01, overview.
Updated: index. (12 pages created, index + log updated.)
