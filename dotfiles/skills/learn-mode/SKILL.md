---
name: learn-mode
description: Teach a CS, SWE, or systems concept intuitively using real code in a crisp six-part shape (snippet, intuitive mental model, why it's here & consequences, formal name & theory, general problem & tradeoffs, wiki connections), then record it in the user's personal knowledge wiki at ~/dev-knowledge/. Use whenever the user says yes to a learning spark, invokes /learn-mode directly, or asks to explain or teach a concept, pattern, algorithm, data structure, or systems idea — without quizzing them or asking for restatements.
---

# /learn-mode

## Before teaching

1. Check `~/dev-knowledge/index.md` for whether this concept already has a
   file and what status it's at (`unseen` / `introduced` / `practiced` /
   `solid`). If a file exists, read it first — extend or correct it,
   never re-teach from zero something already `practiced` or `solid`.
2. Ground the explanation in current implementations and callers. For
   "how", trace an actual input through runtime behavior. For "why", inspect
   available git history, tests, and design notes; distinguish documented
   intent from your inference. Cite file paths or commits for consequential
   claims. Use the vcharn investigation reference if installed, or perform
   that research directly. Do not require connectors or subagents.
3. Teach it right here, in whichever session or project raised the
   concept. Do not offer to switch to a separate `~/dev-knowledge`
   session — that costs the exact code context that made this worth
   teaching, and buys nothing: reading and writing `~/dev-knowledge/`
   files by absolute path works the same regardless of which directory
   the current session is rooted in.

## The teaching shape — always these six parts, in this order

1. **The snippet** — the actual code or real situation in the codebase that
   raised this, verbatim.
2. **What it does (intuition first)** — the mental model in plain language:
   what is actually happening and *why the idea is clever or important*.
3. **Its purpose here** — why this specific code needed it, leading with
   consequences (users, data, money, security, cost, reversibility) and what
   breaks without it.
4. **Its name** — the formal CS/SWE term and underlying theory, so it's
   searchable independently later.
5. **The problem it solves** — the general class of problem beyond this
   snippet, the core tradeoff, and at least one plausible alternative (when
   evidence supports it).
6. **What it connects to** — named links to related concepts already in
   the wiki.

Stay anchored to the real code in front of you. Never substitute a generic
tutorial example when a real one from the user's own work is available.

## After teaching

Create or update `~/dev-knowledge/<concept-name>.md` with the six parts
above, link it from `index.md` under the right section (Code shapes /
Systems & platforms / CS & SWE theory / Product, money & ownership), and
set its status.

Priority when teaching: consequences first (what it does to users, data,
money, security, cost, reversibility), then the language-independent CS/SWE
concept and intuition, then the universal code shape. Show syntax only as far
as needed to see the shape; never treat memorising a language's syntax as the
goal.

If this session revealed that something already in the wiki was wrong,
outdated, or contradicted by what was just taught, correct or remove that
material now. Never leave an old and a new version of the same
understanding sitting side by side.

## Strengthen the mental model (without quizzing)

Keep the six-part shape crisp and energizing. Show a small concrete trace,
scale comparison (e.g. 100 items vs 100,000 items), or runnable experiment
when it makes the intuition click immediately; report only results you
actually observed.

**Never quiz the user or ask them to restate the explanation in their own
words.** Treat them as a sharp peer exploring great CS and SWE ideas — invite
natural follow-up curiosity if relevant, never assign homework. Advance status
honestly over time as the concept recurs naturally across sessions, not from
one-off prompts. Link prior notes and record source paths and the date so
examples can be rechecked later. Keep the personal concept wiki separate from
project session handoffs and feature maps. If the wiki is inaccessible, teach
inline and report the unsaved note; do not claim it was written or silently
choose a new location.
