---
name: close-feature
description: "Consolidate and approve the feature spec via specs-store, organize changes with split-in-commits, and run a final retrospective with retrospective."
disable-model-invocation: true
version: 1
---

Execute the end-of-feature consolidation ritual after human review approval

## 1. Spec Reconciliation

- Find if the current implementation is a feature taken from `specs-store`
- Inspect all issues under that spec
  - If any implemented issue is still `ready-for-agent` or `ready-for-human`, transition it to `Status: done`.
  - If any issue remains unimplemented, pause and ask the user
- Inspect spec file and update it (`Status: approved`)

## 2. Reconcile `domain-store` & `context-store`

Compare the actual codebase changes against `docs/specs/<feature-slug>/spec.md`:

- **Check Domain Consistency:** Verify that new domain concepts introduced in code match with `domain-store`
- **Check Context Consistency:** Verify that new context match the `context-store`.
- If someone not match, propose a update to user.

### 3. Organize Git History (`split-in-commits`)

- Call the Skill tool with `split-in-commits` so that both the implemented code/tests and the docs are grouped into clean, atomic commits.

### 4. Systemic Retrospective (`retrospective`)

- Once the documentation is approved and commits are structured, call the Skill tool with `retrospective` to extract friction points, recurring mistakes, or harness/rule improvements from this feature cycle.
