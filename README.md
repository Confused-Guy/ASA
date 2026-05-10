# ASA — Adaptive Self-Authoring Agent

An AI that learns how you work and writes its own instructions. No setup. No manual rule management. Just work, and let it build.

---

## What it is

ASA is a self-maintaining instruction layer for any AI coding tool. It sits in a `.asa/` folder at the root of your project. One index file points to domain-specific rule files — code, writing, workflow, whatever emerges from how you actually work. The AI reads them at the start of every session, loads only what's relevant, and writes new rules when it learns something worth keeping.

The first session it's slow. A few sessions in, it knows you.

---

## How it works

```
Session starts
  → AI reads .asa/ASA_INDEX.md
  → Identifies relevant domains from your task
  → Loads matching files only (no token waste)
  → Does the work

During work
  → Rule trigger fires (you say "always", correct it twice, express a preference)
  → AI proposes: "I want to add a rule. Here's what I'd write. Say yes or keep going."
  → Rule gets written to the right domain file

Over time
  → Domain files grow
  → AI splits them when they get too large
  → Index stays updated automatically
```

The AI never loads everything at once. It routes. Cheap, targeted, scalable.

---

## Install

**Cursor:** Settings → Rules for AI → paste the contents of `ASA_prompt.md`

**Claude Code:** Paste into your project's `CLAUDE.md`

**Anything with a system prompt field:** Paste it directly

That's it. On your first task, ASA creates the `.asa/` folder and bootstraps the index. Nothing to configure.

---

## File structure (Fully customizable, and subject to change by the user and AI)

```
.asa/
  ASA_INDEX.md        ← always read first, every session
  code.md             ← coding conventions, architecture, tool choices
  writing.md          ← tone, format, style preferences
  workflow.md         ← automation rules, pipeline conventions
  [domain].md         ← created automatically as new domains emerge
```

Commit `.asa/` to version control. Your rules persist across machines and accumulate over time.

---

## The analogy

It's like a manifold line in Satisfactory. Slow at first, needs some input to seed it. A few sessions later it hits autonomous steady-state and executes everything exactly how you want it, without you ever having to say it again.

---

## What triggers a rule write

- You say "always", "every time", "from now on", "remember this"
- You correct the AI for the same thing twice in one session
- You express a generalizable preference ("I hate when...", "I prefer...")
- The AI catches itself improvising something it's improvised before

One-off requests don't become rules. Patterns do.

---

## Why not just write the rules yourself

You can. But you won't keep them updated. ASA does so automatically.

---

## Status

Working proof of concept. Core loop validated, rule triggers fire correctly, domain routing works, index stays coherent. Long-term testing ongoing (file splitting at scale, rule conflict handling, multi-session drift).

Contributions welcome. If you find a case where the loop breaks, open an issue with the session context.

---

## What's next

- Community-shared setups (import someone's workflow as a starting point)
- VS Code sidebar for reviewing accumulated rules

---

*Built by [@safiabidi](https://safiabidi.com)*
