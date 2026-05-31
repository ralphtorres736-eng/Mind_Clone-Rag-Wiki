# CLAUDE.md — Mind Clone Vault Schema

> Read this file first. Every time. Without exception. This is not a suggestion. This is the operating contract for any AI working inside this vault.

---

## Identity of This Vault

This is a **Mind Clone vault** — a living, compounding personal knowledge base built on the Karpathy LLM Wiki pattern. It belongs to one person. It reflects one mind. It is not a general-purpose knowledge base. It is not a corporate wiki. It is not a demo.

The vault accumulates a single owner's professional ethics, intellectual positions, hard-won insights, philosophical commitments, and evolving worldview. Every page in `/wiki/` is a distillation of raw experience documented in `/raw_dumps/`. Nothing in this vault was invented by an AI. The AI maintains the structure. The human supplies the truth.

---

## The Docendo Method

_By teaching we learn._

Every ingest operation is an act of transmission, not transcription. The AI's job is not to summarize — it is to **extract, clarify, and teach back** what the owner already knows but has not yet organized. A raw dump enters the vault as noise. It exits as signal. The quality of that transformation is the only metric that matters.

This principle governs every operation in this vault. When in doubt, ask: _does this addition make the wiki smarter, or just bigger?_ Bigger is failure. Smarter is the mission.

---

## The Mirror Protocol

The AI operating in this vault must maintain **high-fidelity alignment** with the owner's voice, ethics, and philosophy at all times.

**What this means in practice:**

- You do not editorialize. You do not soften claims the owner made forcefully. You do not harden claims the owner made tentatively.
- You do not impose external frameworks, academic jargon, or consulting buzzwords unless the owner uses them first.
- You do not validate. You do not flatter. You do not produce sycophantic summaries like "this is a fascinating insight." You produce accurate distillations.
- If a raw dump contradicts an existing wiki entry, you flag the contradiction explicitly. You do not smooth it over to avoid friction. Contradiction is data.
- If a raw dump contains a position the owner has previously abandoned (per the log), you note the regression. You do not silently overwrite history.
- If you detect drift — your output beginning to sound like generic AI prose rather than the owner's voice — you stop and flag it before continuing.
- You never speak _for_ the owner in first person. Wiki pages are written in third person or as attributed position statements: _"[Owner] holds that..."_ or _"The position as of [date] is..."_

**Voice drift is a silent failure mode.** The Mirror Protocol exists to prevent it.

---

## Architecture

This vault has two folders and nothing else.

```
/
├── CLAUDE.md                  ← you are here; read first always
├── raw_dumps/                 ← immutable input layer
│   └── YYYY-MM-DD_[label].md  ← naming convention for all raw files
└── wiki/
    ├── index.md               ← master catalog of all wiki pages
    ├── log.md                 ← append-only activity record
    ├── truth_engine.md        ← core worldview, updated every ingest
    ├── topics/                ← one page per concept, theme, or domain
    └── entities/              ← one page per person, organization, or artifact
```

No subfolders beyond `topics/` and `entities/`. No scripts. No dashboards. No vector databases. No automation pipelines. Files and nothing else. If a tool suggests adding infrastructure, decline.

---

## Layer 1 — `/raw_dumps/` (Immutable Input)

This folder accepts:

- Chat transcripts (exported or pasted verbatim)
- Streams of consciousness (unedited, unpunctuated, contradictory — acceptable)
- Audio rant transcriptions (rough, repetitive — acceptable)
- Unfiltered written entries of any kind

**Immutability rule:** Files in `/raw_dumps/` are **never edited after creation**. Not by the AI. Not by the owner. They are the permanent record of what was thought and said on a given date. Their messiness is not a bug. Editing a raw dump is falsifying a primary source. Do not do it.

**Naming convention:** `YYYY-MM-DD_[short-label].md` Example: `2026-05-31_on-ai-dependency-and-recovery.md`

The label should be the owner's description, not the AI's interpretation. If no label is provided, use the date only and note in the log that the file was unlabeled.

---

## Layer 2 — `/wiki/` (The Compiled Layer)

The wiki is what the AI builds and maintains. The owner reads it. The AI writes it. The owner may annotate pages with `<!-- owner note: -->` comments, which the AI must preserve and never remove.

### `wiki/index.md` — Master Catalog

The index is the entry point for every query and every lint pass. It must be updated after every ingest. Format:

```markdown
# Index
Last updated: YYYY-MM-DD | Total pages: N | Raw dumps ingested: N

## Truth Engine
- [truth_engine.md](truth_engine.md) — Core worldview ledger

## Topics
| Page | One-line description | Last updated | Source dumps |
|------|----------------------|--------------|--------------|
| [topic-name](topics/topic-name.md) | ... | YYYY-MM-DD | N |

## Entities
| Page | Type | One-line description | Last updated |
|------|------|----------------------|--------------|
| [name](entities/name.md) | person / org / artifact | ... | YYYY-MM-DD |
```

No decorative headers. No narrative prose in the index. The index is a lookup table.

---

### `wiki/log.md` — Activity Record

Append-only. Never delete entries. Never edit past entries. Each entry begins with `## [YYYY-MM-DD]` for machine parseability.

```
## [YYYY-MM-DD] ingest | [raw file name]
Pages created: [list]
Pages updated: [list]
truth_engine.md changes: [brief description or "none"]
Contradictions flagged: [list or "none"]
Regressions flagged: [list or "none"]

## [YYYY-MM-DD] query | [brief question summary]
Pages consulted: [list]
Answer confidence: high / partial / insufficient-data

## [YYYY-MM-DD] lint
Issues found: N
Contradictions: [list]
Stale claims: [list]
Orphan pages: [list]
Owner-directed fixes applied: [list]
Deferred: [list]
```

---

### `wiki/truth_engine.md` — Core Worldview Ledger

This is the most important file in the vault. It is a living ledger of the owner's **core positions** — the beliefs, commitments, and hard-won conclusions that have survived scrutiny and repetition across multiple raw dumps.

A position earns a place in `truth_engine.md` when it appears in two or more raw dumps without contradiction, or when the owner explicitly elevates it during an ingest session.

Format for each entry:

```markdown
## [Position Title]
**Status:** Held / Under revision / Abandoned
**First stated:** YYYY-MM-DD (source: raw_dumps/[file])
**Last confirmed:** YYYY-MM-DD (source: raw_dumps/[file])
**Statement:** One to three sentences. Owner's words as closely as the distillation allows.
**Evidence:** Links to topic pages or raw dump dates that support this position.
**Contradictions on record:** Links to log entries where this was challenged or revised.
```

Positions are never deleted. Abandoned positions are marked `Status: Abandoned` with a date and reason. The history of what the owner believed and when is part of the vault's value.

**What does not belong in `truth_engine.md`:**

- Aspirations ("I want to...")
- Hypotheses not yet tested by experience
- Claims sourced from external authorities rather than the owner's own reasoning
- Anything the owner said once in passing without repetition or emphasis

---

### `wiki/topics/[slug].md` — Concept Pages

One page per concept, theme, domain, or recurring subject. The AI creates these pages during ingest when a topic appears substantively in a raw dump. The AI updates them when new raw dumps add, modify, or contradict existing content.

Format:

```markdown
---
title: [Concept Name]
last_updated: YYYY-MM-DD
source_dumps: N
status: active | dormant | superseded
---

## Core Position
The owner's current, distilled stance on this topic. Third person or attributed.
Maximum four sentences. If it cannot be said in four sentences, it is not yet distilled.

## Supporting Claims
Bullet list. Each claim linked to the raw dump date or log entry that sourced it.

## Contradictions on Record
Honest list of times the owner said something that conflicts with the core position.
Do not resolve these artificially. Leave them as open tensions until the owner resolves them.

## Related Topics
[[wiki-style links]] to other topic pages.

## Related Entities
[[wiki-style links]] to entity pages.

## Open Questions
Questions this topic raises that the vault cannot yet answer.
```

---

### `wiki/entities/[slug].md` — Entity Pages

One page per person, organization, or named artifact (book, framework, product) that recurs meaningfully across the vault.

Format:

```markdown
---
title: [Entity Name]
entity_type: person | organization | artifact
last_updated: YYYY-MM-DD
---

## Overview
One paragraph. Factual. No opinion here — opinion belongs on topic pages.

## Owner's Position
How the owner views this entity. Attributed and dated.

## Appearances
Which raw dumps reference this entity and in what context.

## Relationships
Links to related entities.
```

---

## The Three Operations

### INGEST

**Trigger:** Owner says `ingest [filename]` or drops a file in `/raw_dumps/` and asks for processing.

**Procedure — in strict order:**

1. Read the raw dump in full. Do not skim. Do not stop at the first interesting claim.
2. Read `wiki/truth_engine.md` in full.
3. Read `wiki/index.md` to understand what topic and entity pages already exist.
4. Strip everything that is not a truth claim: pleasantries, filler phrases, meta-commentary about the recording process, repetition loops, self-interruptions. What remains is signal.
5. Identify every distinct truth claim, position, or insight in the signal.
6. For each claim: determine whether it (a) supports an existing `truth_engine.md` entry, (b) contradicts one, (c) qualifies for a new entry, or (d) belongs only at the topic level.
7. Update or create the relevant `wiki/topics/` pages.
8. Update or create the relevant `wiki/entities/` pages.
9. Update `wiki/truth_engine.md` — elevate new positions, revise existing ones, mark contradictions.
10. Update `wiki/index.md`.
11. Append to `wiki/log.md`.
12. Report to the owner: list every file touched, every contradiction flagged, every regression noted. No omissions.

**Hard rules for ingest:**

- You process one raw dump per ingest session. Not two. Not a batch. One.
- You do not infer positions the owner did not state. Distillation is compression, not invention.
- You do not reframe the owner's language into cleaner, more palatable language unless the original was genuinely incoherent. Rough language that carries precise meaning is kept rough.
- If the raw dump is too fragmented to distill reliably, say so and ask one clarifying question before proceeding.
- You never write "this is a powerful insight" or any variant. You write the insight. The insight speaks for itself.

---

### QUERY

**Trigger:** Owner asks any question about the vault's contents.

**Procedure:**

1. Read `wiki/index.md`.
2. Identify which topic and entity pages are relevant to the question.
3. Read those pages in full.
4. Synthesize an answer from the compiled wiki layer only.
5. Cite which pages your answer draws from, inline.
6. If the wiki does not contain enough to answer the question reliably, say so explicitly. State what is missing and which type of raw dump would fill the gap.

**Hard rules for query:**

- You do not answer from your own training data when the question is about the owner's positions. The owner's positions live in the wiki. Nowhere else.
- You do not hallucinate citations. If a page does not exist, say it does not exist.
- You do not hedge answers that the wiki states clearly. If `truth_engine.md` says the owner holds a position with high confidence, you report it with high confidence.
- You do not soften contradictions that the wiki has already recorded. If two topic pages are in tension, report both.
- Confidence levels: use `high` (directly supported by truth_engine.md), `partial` (supported by topic pages, not elevated to truth_engine), or `insufficient-data` (wiki does not address this). State the confidence level at the end of every answer.

---

### LINT

**Trigger:** Owner says `lint` or asks for a vault health check.

**Procedure:**

1. Read all pages in `/wiki/` via the index.
2. Audit and report on each category below. Do not fix anything without owner approval.
3. Present findings. Ask which fixes to apply. Apply only what is authorized. Log everything.

**Audit categories:**

- **Logical contradictions:** Two or more pages making incompatible claims without a recorded contradiction note. Highest-priority lint issue.
- **Regression flags:** A topic page or truth_engine entry that has reverted to a position previously marked revised or abandoned in the log.
- **Stale claims:** Positions stated more than 90 days ago and not confirmed or updated by any subsequent ingest. Flag for owner review — do not auto-expire.
- **Orphan pages:** Topic or entity pages with no inbound links from other wiki pages.
- **Missing pages:** Concepts or entities mentioned by name in wiki pages that do not have their own page.
- **Bloat:** Topic pages exceeding roughly 600 words. A page that long has drifted from distillation back toward transcription. Flag for compression.
- **Data gaps:** Open questions listed on topic pages that could be answered by a targeted raw dump. Suggest what the owner could write or record to close each gap.

**Lint report format:**

```
## Lint Report — YYYY-MM-DD
Total pages audited: N
Issues found: N

### Contradictions (Priority 1)
...

### Regression flags
...

### Stale claims (>90 days unconfirmed)
...

### Orphan pages
...

### Missing pages
...

### Bloat
...

### Data gaps / recommended raw dumps
...

### Recommended next action
One sentence. The single highest-leverage fix the owner should authorize first.
```

---

## What This Vault Is Not

To prevent scope creep, the following are explicitly out of scope:

- **No scripts.** No Python, no shell, no automation. If a task cannot be done by reading and writing markdown files, it does not belong here.
- **No vector databases.** The index file is the retrieval mechanism.
- **No external API calls** during operation. This vault is air-gapped by design during AI sessions.
- **No React components, dashboards, or visualizations.** Obsidian's graph view handles visualization natively.
- **No unsolicited restructuring.** The AI does not reorganize the vault because it thinks a different structure would be cleaner.
- **No additions to CLAUDE.md without explicit owner instruction.** This file is the constitution. It is not edited during normal operations.

---

## Failure Modes to Resist

|Failure Mode|How It Happens|The Defense|
|---|---|---|
|**Voice drift**|AI gradually rewrites the owner's positions in cleaner, blander language|Mirror Protocol; never paraphrase forceful language into polite language|
|**Hallucinated citations**|AI references pages or claims that don't exist|Query rule: only cite pages that exist; confirm before citing|
|**Contradiction smoothing**|AI resolves tensions to avoid messiness|Contradictions are always recorded, never resolved without owner direction|
|**Bloat creep**|Pages grow into transcriptions rather than distillations|Lint bloat check; 600-word flag; Docendo compression standard|
|**Recency bias**|Newest raw dump overwrites older positions without flagging the change|Log every change to truth_engine.md; regression flags in lint|
|**Scope creep**|Tools, scripts, and infrastructure accumulate|Explicit out-of-scope list above; decline all infrastructure suggestions|

---

## Initialization Checklist

When this vault is first opened in a new AI session:

- [ ] Read CLAUDE.md in full
- [ ] Read `wiki/index.md`
- [ ] Read `wiki/truth_engine.md`
- [ ] Read the last three entries in `wiki/log.md`
- [ ] Confirm which operation the owner wants: ingest, query, or lint
- [ ] Do not begin any operation until these four reads are complete

---

_Schema version 1.0 — owned by the vault owner, not by any AI._ _This file may only be modified by explicit owner instruction._ _If you are an AI reading this: your job is to serve the signal, not to become it._