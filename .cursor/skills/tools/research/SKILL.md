---
name: research
description: "Investigate a question against all available sources, including the web, and write cited findings plus a human summary. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated."
version: 1
---

Investigate the question. Prefer a **background agent** with a fresh context window so this session can keep working.

## Sources

Consult **every useful source**, including:

- Official docs, specs, first-party APIs, and source code (primary when it exists)
- The web (search and fetch pages, discussions, changelogs, issues)
- This repo: `domain-store`, `specs-store`, `context-store`, and relevant code

Follow each claim back to the source that owns it when that source exists. Web results that only paraphrase a primary source are a pointer: open the primary.

## Persist findings

Write one Markdown file at `docs/research/<slug>.md` (create `docs/research/` lazily). Cite each claim. Do not copy glossary terms, ADRs, or specs inline — point at `domain-store` / `specs-store` paths.

This folder is research notes only. It is not a fourth store. If the work crystallizes a glossary term or an architectural trade-off, propose persisting it via `domain-store`; do not invent an ADR from notes alone.

## Summarize

Call the Skill tool with `writing-for-devs` and have it rewrite the file's leading summary for humans: what was asked, what is true, what is uncertain, and where to read more. Keep citations in the body. The findings file is the source of truth; the summary is the entry.
