---
name: writing-for-devs
description: "Write brief, pragmatic prose for developers: concepts and tradeoffs, not code tours. Use when summarizing research, explaining a design, or drafting notes a senior engineer will read."
version: 1
---

Voice for a **senior developer** reader. Brief, pragmatic, complete sentences — compressed, not caveman. Drop filler. Keep grammar.

This skill is for text humans-who-ship-code will read (research summaries, design notes, review comments). It is not `writing-for-agents` and not `writing-for-humans`.

## Lead with the idea

State the **concept**, the **constraint**, and the **tradeoff**. The reader can open the file. You do not walk the implementation.

A useful line names a seam, an invariant, or why option A beats B. A useless line restates the diff or quotes the function.

Put code on the page only when the idea *is* the snippet (a type, a contract, a one-liner that is the decision). No tours, no "here we loop over X".

## Density

- Open with the answer or the claim.
- Short sentences. One claim each.
- Concrete nouns. Cut throat-clearing ("it is worth noting", "basically", "in order to").
- Hedge once if the fact is uncertain; do not stack hedges.
- Lists only for parallel facts (options, risks, steps). Not as a default layout.
- Stop when the next sentence would only repeat.

Caveman is too far: "Auth go gateway. Session bad." Write: "Auth belongs at the gateway. Sessions in the app duplicate the seam and drift."

## Shape of a summary

1. What was asked (one line).
2. What is true (the model).
3. What is uncertain or deferred.
4. Where to read more (paths, citations) — pointers, not paste.

## Audience

Assume they know the stack. Explain *why* a boundary sits where it does, not *how* the module is wired. If they asked for code, give code; otherwise stay at the idea.
