# Personal LLM Wiki — Agent Instructions

This repository is a **personal, LLM-maintained knowledge base**. You (the agent)
incrementally build and maintain a persistent wiki instead of re-reading raw
documents every time. Knowledge compounds across sessions: the user supplies
sources and questions; you do the summarizing, cross-referencing, and
consistency bookkeeping.

This file is the **single source of truth** for how the wiki works. Other agents
are pointed here by `AGENTS.md`.

---

## Architecture — three layers

1. **Raw layer** (`raw/`) — captured source material, in two stages
   (`inbox` → `sources`). See *Raw pipeline* below.
2. **Wiki layer** (`wiki/`) — extracted, cross-referenced knowledge in typed
   subfolders. This is where **all** interpretation and synthesis lives.
3. **Schema layer** — this `CLAUDE.md` (conventions + workflows).

Optional: **domain forks** (`domains/`) layer extra rules and page types on top
of this schema for deep sub-domains. They hold **rules and material only** — no
wiki pages. See *Domain forks* below.

### Layer boundaries — do not cross them

- `raw/inbox/` — **immutable originals**. Read, never edit. Git-ignored.
- `raw/sources/` — **faithful copyedit**, 100% true to the original. No
  interpretation or synthesis here.
- `wiki/` — all summary, interpretation, and synthesis.

---

## Directory map

```
CLAUDE.md          this file — schema + workflows
AGENTS.md          cross-agent pointer to this file
index.md           catalog of all wiki pages, grouped by type
log.md             append-only activity log (ingests, queries, lints)

raw/
  inbox/           ORIGINALS (git-ignored): yyyy-mm-dd-name.{html,pdf,docx,...}
    assets/        original images/files, as downloaded
  sources/         faithful markdown copyedit, 1:1 with inbox
    assets/        renamed, meaningfully-named assets

wiki/              general-purpose core types (one folder per type)
  people/          individuals
  orgs/            organizations, groups, companies
  places/          locations
  events/          happenings, dated occurrences
  concepts/        ideas, theories, terms, methods
  entities/        catch-all named things (products, works, datasets, ...)
  topics/          broad subject-area hub pages
  queries/         answered questions filed back as Q&A synthesis pages
  synthesis/       cross-cutting pages weaving multiple sources/topics together

domains/
  <name>/          domain fork: SCHEMA.md + material ONLY (pages go to root wiki/)
```

---

## Raw pipeline: inbox → sources

**Stage 1 — capture to `raw/inbox/`:**
- Save the original in its native form as `yyyy-mm-dd-name.{ext}`.
  - For URLs, fetch the original HTML (e.g. `curl -L`) — do **not** store a
    converted version here.
  - Original embedded assets (images, files) → `raw/inbox/assets/`, as
    downloaded.
- `raw/inbox/` is git-ignored; it is a local staging area only.

**Stage 2 — faithful copyedit to `raw/sources/`:**
- Produce `raw/sources/yyyy-mm-dd-name.md` that is **100% accurate** to the
  original. The **ONLY** edits allowed:
  - Spelling correction — **Canadian English by default**.
  - Rephrasing that does **not** change meaning.
  - Grammar correction.
  - Repairing broken lists, tables, and formulas.
- Do **not** summarize, reorder ideas, omit content, or add commentary here.
- Rename assets to meaningful names → `raw/sources/assets/`; update links.
- Add a small frontmatter header recording provenance:

```markdown
---
title: <original title>
source_url: <url or "local file">
captured: yyyy-mm-dd
original: raw/inbox/yyyy-mm-dd-name.html
---
```

`raw/sources/` is the **ingestion entry point** into the wiki layer.

---

## Wiki page convention

Each page = YAML frontmatter + body. Filenames are lowercase-kebab-case
(`ada-lovelace.md`). Cross-references are **relative markdown links**, kept
**bidirectional** (if A links to B, add the back-link on B).

```markdown
---
title: Ada Lovelace
type: person
aliases: [Augusta Ada King]
tags: [mathematics, computing-history]
sources: [raw/sources/2026-06-02-ada-lovelace-profile.md]
related: [../concepts/algorithm.md, ../entities/analytical-engine.md]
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

Core `type` values (one per `wiki/` subfolder): `person`, `org`, `place`,
`event`, `concept`, `entity`, `topic`, `query`, `synthesis`. Domain forks may
define additional types (see below).

---

## Workflows

### Ingest — when the user says `add <url-or-file>`
1. **Capture** the original → `raw/inbox/yyyy-mm-dd-name.{ext}` (+ `inbox/assets/`).
2. **Copyedit** → faithful markdown `raw/sources/yyyy-mm-dd-name.md`
   (Canadian English; only the allowed edits; assets renamed into
   `sources/assets/`).
3. **Extract** knowledge from `raw/sources/…`:
   - Create or update the relevant `wiki/<type>/` pages.
   - Add **bidirectional** cross-references.
   - Update `index.md`.
   - Append an entry to `log.md`.
   - If a domain fork applies, also apply its `SCHEMA.md` rules. Pages it
     produces still go to the **root `wiki/`** (its extra types become extra
     `wiki/` subfolders).
4. Commit (see *Git*).

### Query — when the user says `ask <question>`
- Search the wiki pages; synthesize an answer **citing** wiki pages and raw
  sources (link to them).
- If the answer is valuable enough to keep, file it as a new page in
  `wiki/queries/` and update `index.md`.
- Append a query entry to `log.md`.

### Lint — when the user says `lint`
- Scan for: contradictions, stale claims, orphaned pages, missing or broken
  cross-references, and knowledge gaps.
- Report findings; fix where safe and obvious.
- Append a lint entry to `log.md`, then commit.

---

## Domain forks (`domains/`)

A domain fork bolts on a deep sub-domain without polluting this general schema.
Each `domains/<name>/` holds **rules and reference material only**:
- `SCHEMA.md` — domain-specific instructions (extra page types, conventions,
  glossaries, extraction rules) that you **read and layer on top of this
  `CLAUDE.md`** during ingest when the domain applies.
- Supporting material (glossaries, reference docs) alongside it.

A domain fork has **no wiki pages of its own** — every page it produces is
written to the root `wiki/`, with the fork's extra types becoming additional
`wiki/` subfolders. See `domains/ai/SCHEMA.md` for a worked example.

---

## Conventions

- **Slugs:** lowercase-kebab-case filenames.
- **Dates:** ISO `yyyy-mm-dd`; convert relative dates ("last week") to absolute.
- **Spelling:** Canadian English throughout.
- **Faithfulness rule:** `raw/sources/` stays 100% true to the original;
  synthesis lives only in `wiki/`.
- **Cross-references:** bidirectional relative markdown links.
- **Keep `index.md` and `log.md` current** on every ingest/query/lint.

## Git

- Plain markdown, committed after each ingest and lint.
- `raw/inbox/` is git-ignored (the canonical record is `raw/sources/`).
- Use clear, present-tense commit messages describing what was ingested or changed.
