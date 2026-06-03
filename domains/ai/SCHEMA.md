# Domain Fork: AI

A worked example of a domain fork. It **adds rules on top of** the base
[`../../CLAUDE.md`](../../CLAUDE.md) when ingesting AI-related material. It holds
**rules and reference material only** — every page it produces is written to the
root `wiki/`, with the extra types below becoming additional `wiki/` subfolders.

## When this fork applies

Apply these rules during ingest when a source is about AI — models, training
methods, ML/AI research, AI tooling, or AI organizations.

## Extra page types

In addition to the core types, AI material uses these types (each a new
subfolder under the root `wiki/`):

- `model` → `wiki/models/` — specific models (e.g. Claude, GPT-4, Llama).
- `technique` → `wiki/techniques/` — methods (RAG, RLHF, fine-tuning, CoT).
- `tool` → `wiki/tools/` — frameworks/libraries/products (PyTorch, vLLM).
- `paper` → `wiki/papers/` — per-paper synthesis pages.

## Extraction rules

- **`model` pages** — capture, when stated: parameter count, context window,
  modality, training method, release date, developer ([link to the `org`](../../wiki/orgs/)),
  and licence/availability.
- **`technique` pages** — capture: the problem it solves, a one-line mechanism,
  trade-offs, and which models/tools use it (cross-link them).
- **`tool` pages** — capture: what it does, language/ecosystem, and the
  techniques/models it supports.
- **`paper` pages** — capture: authors ([link to `person`](../../wiki/people/)),
  publishing org, year, the core contribution, method, and key results. Link to
  the concepts/techniques it introduces or builds on.

## Conventions

- Inherit everything from the base `CLAUDE.md` (faithfulness rule, Canadian
  English, bidirectional cross-references, ISO dates).
- Prefer linking to an existing `concept`/`technique` page over duplicating an
  explanation inside a `model` or `paper` page.
