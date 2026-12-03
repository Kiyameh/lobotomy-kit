---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
version: 1
---

# Grill with Domain Docs

Invoke the `grill-me` skill to interview the user and stress-test their plan or design, while simultaneously enforcing domain modeling discipline and persisting crystallized decisions via `domain-store`.

## Process

1. **Load Current Domain Context:** Before questioning the user, consult `domain-store` to read `docs/GLOSSARY.md` and relevant files in `docs/adr/` (if they exist).
2. **Interview & Model Actively (`grill-me`):** Run the interview one focused round at a time while applying the four domain-modeling habits below.
3. **Persist Inline via `domain-store`:** Do not batch documentation until the end. The moment a domain term or an architectural trade-off crystallizes, write it immediately using the `domain-store` conventions and templates.

---

## Domain Modeling Habits (During the Interview)

### 1. Challenge Against the Glossary

When the user uses a term that conflicts with `docs/GLOSSARY.md`, call it out immediately:

> _"Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"_

### 2. Sharpen Fuzzy Language

When the user uses vague or overloaded nouns (e.g., "account", "item", "user", "record"), propose a precise canonical term and lock it down before moving on.

### 3. Stress-Test Concrete Scenarios

When domain relationships or state transitions are discussed, invent concrete edge-case scenarios to expose hidden boundaries and ambiguity.

### 4. Cross-Reference with Code

When the user states how the system behaves, verify whether the codebase agrees. Surface contradictions immediately:

> _"The codebase cancels entire Orders, but you just described partial cancellation. Which one is the intended rule?"_

---

## Inline Persistence Triggers (via `domain-store`)

- **Update `GLOSSARY.md` Inline:** As soon as a domain term's meaning and boundaries are agreed upon, add or refine it in `docs/GLOSSARY.md` via `domain-store`. Keep it strictly free of implementation details.
- **Offer ADRs Sparingly:** Only propose creating an ADR in `docs/adr/` when **all three** criteria hold:
  1. **Hard to reverse:** Changing course later carries meaningful migration or refactoring cost.
  2. **Surprising without context:** A future reader or agent would wonder _"why was it built this way?"_.
  3. **Real trade-off:** Genuine alternatives existed and one was chosen for concrete reasons.

  If any criterion is missing, do not create an ADR (capture implementation choices later in a feature `spec.md` instead).
