# Personal AI Wiki — Design

**Date:** 2026-06-02
**Status:** Approved design, ready for implementation planning

## Overview

A personal, LLM-maintained knowledge base about **AI** (models, techniques,
concepts, people, orgs, tools, papers), built on the pattern from
[Karpathy's LLM-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Instead of re-retrieving raw documents at query time, the LLM agent
**incrementally builds and maintains a persistent wiki**. Knowledge compounds
across sessions: the user supplies sources and good questions; the agent does
the summarizing, cross-referencing, and consistency bookkeeping.

The primary input is **web articles & blog posts** (added by URL). Storage is
**plain markdown + git** — readable in any editor, no Obsidian dependency.

## Architecture — three layers

1. **Raw layer** — captured source material, in two stages (`inbox` → `sources`).
2. **Wiki layer** — extracted, cross-referenced knowledge in typed subfolders.
3. **Schema layer** — `CLAUDE.md` defining conventions and the
   ingest / query / lint workflows.

A fourth, optional construct — **domain forks** (`domains/`) — layers extra
domain-specific rules and material on top of the base schema for deep
sub-domains.

## File structure

```
personal-llm-wiki/
  CLAUDE.md              # schema, conventions, workflows (the agent's instructions)
  index.md               # catalog of all wiki pages, grouped by type
  log.md                 # append-only activity log (ingests, queries, lints)

  raw/
    inbox/               # ORIGINALS: yyyy-mm-dd-name.{html,pdf,docx,...}
      assets/            # original images/files, as downloaded
    sources/             # faithful markdown copyedit, 1:1 with inbox
      assets/            # renamed, meaningfully-named assets

  wiki/
    models/              # Claude, GPT-4, Llama, ...
    techniques/          # RAG, RLHF, fine-tuning, chain-of-thought, ...
    concepts/            # attention, scaling laws, alignment, emergence, ...
    people/              # researchers, founders
    orgs/                # Anthropic, OpenAI, DeepMind, ...
    tools/               # PyTorch, LangChain, vLLM, ...
    papers/              # per-paper synthesis pages
    entities/            # catch-all named entities (datasets, benchmarks, events, products)
    queries/             # answered questions filed back as Q&A synthesis pages
    synthesis/           # cross-cutting pages weaving multiple sources/topics together

  domains/
    <domain-name>/       # domain fork: extra rules + material applied during processing
      SCHEMA.md          # domain-specific instructions, layered on top of base CLAUDE.md
      ...                # domain glossaries, reference material, etc.
```

### Layer boundaries (important)

- `raw/inbox/` is **immutable originals**. The agent reads but does not edit.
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
links** (e.g. `[Transformers](../concepts/transformers.md)`), kept **bidirectional**
(if A links to B, B links back to A).

```markdown
---
title: Claude
type: model
aliases: [Claude Opus, Claude 3]
tags: [llm, anthropic]
sources: [raw/sources/2026-06-02-introducing-claude.md]
related: [../orgs/anthropic.md, ../concepts/rlhf.md]
created: 2026-06-02
updated: 2026-06-02
---

## Summary
One-paragraph synthesis.

## Key facts
- ...

## Connections
- Built by [Anthropic](../orgs/anthropic.md)
- Trained with [RLHF](../techniques/rlhf.md)
```

Page `type` values: `model`, `technique`, `concept`, `person`, `org`, `tool`,
`paper`, `entity`, `query`, `synthesis` (one per wiki subfolder).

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
   - If a domain fork is active, apply its `SCHEMA.md` rules during extraction.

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
general wiki. Each `domains/<name>/` contains a `SCHEMA.md` with
domain-specific instructions (extra conventions, glossaries, extraction rules)
that the agent **reads and layers on top of the base `CLAUDE.md`** during
ingest when that domain is active. Domain-specific reference material can live
alongside `SCHEMA.md` in the same folder.

## Conventions

- **Slugs:** lowercase-kebab-case filenames (`chain-of-thought.md`).
- **Dates:** ISO `yyyy-mm-dd`; convert relative dates to absolute.
- **Spelling:** Canadian English throughout.
- **Faithfulness rule:** `raw/sources/` stays 100% true to the original;
  synthesis lives only in `wiki/`.
- **Cross-references:** bidirectional relative markdown links.
- **Git:** plain markdown, committed after each ingest and lint.

## Setup deliverables

1. `git init` the repository.
2. Create the directory skeleton above (with `.gitkeep` in empty dirs).
3. Author `CLAUDE.md` (schema + the three workflows + conventions).
4. Seed `index.md` (empty catalog grouped by type) and `log.md` (empty log).
5. Initial commit.

## Out of scope (YAGNI)

- Obsidian-specific features (wikilinks, graph view, Dataview).
- Local search engine / embeddings index (revisit only if the wiki grows large).
- Non-URL source automation beyond manual file drops into `raw/inbox/`.
