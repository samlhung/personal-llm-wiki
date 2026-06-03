# Personal LLM Wiki — Design

**Date:** 2026-06-02
**Status:** Approved design, ready for implementation planning

## Overview

A general-purpose, LLM-maintained personal knowledge base, built on the pattern
from [Karpathy's LLM-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Instead of re-retrieving raw documents at query time, the LLM agent
**incrementally builds and maintains a persistent wiki**. Knowledge compounds
across sessions: the user supplies sources and good questions; the agent does
the summarizing, cross-referencing, and consistency bookkeeping.

The wiki is **domain-general** — it can hold knowledge about anything (people,
ideas, organizations, events, ...). Deep, specialized subjects are added as
**domain forks** (e.g. AI) that layer extra rules and page types on top of the
general core, without polluting it.

The primary input is **web articles & blog posts** (added by URL). Storage is
**plain markdown + git** — readable in any editor, no Obsidian dependency.

## Architecture — three layers

1. **Raw layer** — captured source material, in two stages (`inbox` → `sources`).
2. **Wiki layer** — extracted, cross-referenced knowledge in typed subfolders.
3. **Schema layer** — `CLAUDE.md` defining conventions and the
   ingest / query / lint workflows. `AGENTS.md` is a thin cross-agent entry
   point that redirects any non-Claude agent to `CLAUDE.md` as the single
   source of truth, so the schema is never duplicated.

A fourth, optional construct — **domain forks** (`domains/`) — layers extra
domain-specific page types, rules, and material on top of the base schema for
deep sub-domains.

## File structure

```
personal-llm-wiki/
  CLAUDE.md              # schema, conventions, workflows (the agent's instructions)
  AGENTS.md              # cross-agent entry point; thin pointer to CLAUDE.md
  .gitignore             # ignores raw/inbox/ (originals are not tracked)
  index.md               # catalog of all wiki pages, grouped by type
  log.md                 # append-only activity log (ingests, queries, lints)

  raw/
    inbox/               # ORIGINALS (git-ignored): yyyy-mm-dd-name.{html,pdf,docx,...}
      assets/            # original images/files, as downloaded
    sources/             # faithful markdown copyedit, 1:1 with inbox
      assets/            # renamed, meaningfully-named assets

  wiki/                  # general-purpose core types
    people/              # individuals
    orgs/                # organizations, groups, companies
    places/              # locations
    events/              # happenings, dated occurrences
    concepts/            # ideas, theories, terms, methods
    entities/            # catch-all named things (products, works, datasets, ...)
    topics/              # broad subject-area hub pages
    queries/             # answered questions filed back as Q&A synthesis pages
    synthesis/           # cross-cutting pages weaving multiple sources/topics together

  domains/
    <domain-name>/       # domain fork: RULES + material only (no wiki pages here)
      SCHEMA.md          # domain-specific instructions, layered on top of base CLAUDE.md
      ...                # domain glossaries, reference material, etc.
                         # pages it produces still go to the root wiki/ (using its extra types)
```

### Layer boundaries (important)

- `raw/inbox/` is **immutable originals**. The agent reads but does not edit.
- `raw/inbox/` is **not tracked by git** by default (see `.gitignore` below) —
  the faithful `raw/sources/` version is the canonical, version-controlled
  record, so the bulky originals need not bloat the repo history.
- `raw/sources/` is a **faithful copyedit** — 100% true to the original.
  Interpretation and synthesis do **not** belong here.
- `wiki/` is where **all interpretation, summary, and synthesis** lives.

## Raw pipeline: inbox → sources

**Stage 1 — capture to `raw/inbox/`:**
- Save the original in its native form (HTML via `curl`, PDF, Word, etc.) as
  `yyyy-mm-dd-name.{ext}`.
- Original embedded assets (images, files) → `raw/inbox/assets/`, as downloaded.

**Stage 2 — faithful copyedit to `raw/sources/`:**
- Produce a markdown version at `raw/sources/yyyy-mm-dd-name.md` that is **100%
  accurate** to the original. The **only** edits allowed:
  - Spelling correction — **Canadian English by default**.
  - Rephrasing that does **not** change meaning.
  - Grammar correction.
  - Repairing broken lists, tables, and formulas.
- Assets renamed to meaningful names → `raw/sources/assets/`, links updated.

`raw/sources/` is the **ingestion entry point** into the wiki layer.

## Wiki page convention

Each page = YAML frontmatter + body. Cross-references use **relative markdown
links** (e.g. `[Backgammon](../topics/backgammon.md)`), kept **bidirectional**
(if A links to B, B links back to A).

```markdown
---
title: Ada Lovelace
type: person
aliases: [Augusta Ada King]
tags: [mathematics, computing-history]
sources: [raw/sources/2026-06-02-ada-lovelace-profile.md]
related: [../concepts/algorithm.md, ../orgs/analytical-engine-project.md]
created: 2026-06-02
updated: 2026-06-02
---

## Summary
One-paragraph synthesis.

## Key facts
- ...

## Connections
- Worked on the [Analytical Engine](../entities/analytical-engine.md)
- Pioneered the concept of an [algorithm](../concepts/algorithm.md)
```

Core `type` values (one per wiki subfolder): `person`, `org`, `place`, `event`,
`concept`, `entity`, `topic`, `query`, `synthesis`. Domain forks may define
additional types (see below).

## Workflows (defined in CLAUDE.md)

### Ingest — `add <url-or-file>`
1. **Capture** original → `raw/inbox/yyyy-mm-dd-name.{ext}` (+ `inbox/assets/`).
2. **Copyedit** → faithful markdown at `raw/sources/yyyy-mm-dd-name.md`
   (Canadian English; only the allowed edits above; assets renamed into
   `sources/assets/`).
3. **Extract** knowledge from `raw/sources/…`:
   - Create/update relevant `wiki/<type>/` pages.
   - Add bidirectional cross-references.
   - Update `index.md`.
   - Append an entry to `log.md`.
   - If a domain fork applies to the material, also apply its `SCHEMA.md` rules.
     Any pages it produces are still written to the root `wiki/` (using the
     fork's extra types as additional `wiki/` subfolders).

### Query — `ask <question>`
- Search wiki pages; synthesize an answer citing wiki pages **and** raw sources.
- Optionally file a valuable answer back as a new page in `wiki/queries/`.
- Append a query entry to `log.md`.

### Lint — `lint`
- Scan for: contradictions, stale claims, orphaned pages, missing/broken
  cross-references, and knowledge gaps.
- Report findings; optionally fix.
- Append a lint entry to `log.md`.

## Domain forks (`domains/`)

A domain fork lets the user bolt on a deep sub-domain without polluting the
general schema. Each `domains/<name>/` holds **rules and reference material
only** — a `SCHEMA.md` with domain-specific instructions (extra page types,
conventions, glossaries, extraction rules) that the agent **reads and layers on
top of the base `CLAUDE.md`** during ingest when that domain applies, plus any
supporting material alongside it. **A domain fork contains no wiki pages of its
own** — every page it produces is written to the root `wiki/`, with the fork's
extra types becoming additional `wiki/` subfolders.

**Example — `domains/ai/`:** adds AI-specific page types `model`, `technique`,
`tool`, and `paper`, plus an AI glossary and extraction rules (e.g. "for a model
page, capture parameter count, context window, training method, and licence").
Pages of those types live in `wiki/models/`, `wiki/techniques/`, etc. This
keeps AI knowledge deep and structured while the general core stays simple.

## Conventions

- **Slugs:** lowercase-kebab-case filenames (`ada-lovelace.md`).
- **Dates:** ISO `yyyy-mm-dd`; convert relative dates to absolute.
- **Spelling:** Canadian English throughout.
- **Faithfulness rule:** `raw/sources/` stays 100% true to the original;
  synthesis lives only in `wiki/`.
- **Cross-references:** bidirectional relative markdown links.
- **Git:** plain markdown, committed after each ingest and lint. `raw/inbox/` is
  git-ignored by default (canonical record lives in `raw/sources/`).

## Setup deliverables

1. `git init` the repository.
2. Create the directory skeleton above (with `.gitkeep` in empty tracked dirs)
   and a `.gitignore` that excludes `raw/inbox/`.
3. Author `CLAUDE.md` (schema + the three workflows + conventions), and an
   `AGENTS.md` that points other agents to `CLAUDE.md` as the source of truth.
4. Seed `index.md` (empty catalog grouped by type) and `log.md` (empty log).
5. Provide `domains/ai/SCHEMA.md` as a worked example domain fork.
6. Initial commit.

## Out of scope (YAGNI)

- Obsidian-specific features (wikilinks, graph view, Dataview).
- Local search engine / embeddings index (revisit only if the wiki grows large).
- Non-URL source automation beyond manual file drops into `raw/inbox/`.
