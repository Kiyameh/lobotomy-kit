---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
disable-model-invocation: true
version: 1
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) — not the current workspace.

Include a "suggested skills" section naming which skills the next agent should call the Skill tool for. Use this repo's skill names (`grill-me`, `to-spec`, `implement`, `prototype`, `research`, `test-driven-development`, stores, etc.).

Do not duplicate content already captured in `specs-store` (`docs/specs/`), `domain-store` (`docs/GLOSSARY.md`, `docs/adr/`), `context-store` (`.cursor/context/`), issues, commits, or diffs. Reference them by path instead.

Redact secrets, API keys, passwords, and personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
