---
name: branch-explainer-deck
description: Turn a git branch, pull request, diff or code-review tour into a fun, visual slide deck that explains the change to a team — emoji-heavy flowcharts with short labels, no text blocks, the real explanation in speaker notes. Use this whenever the user points at a branch, PR, commit range or diff and asks to explain it, present it, demo it, walk the team through it, make slides/a deck/a presentation about it, or "make it visual" — even if they don't say "deck" (e.g. "help me present feature/seat-holds at standup", "explain this PR to my team", "turn this diff into something I can show").
---

# Branch Explainer Deck

Build a short presentation that explains a code change to teammates. The house style:

- **Emojis carry the meaning, words are labels.** Every slide is a picture: flowcharts of boxes joined by arrows, each box an emoji plus a 1–4 word label. Big numbers, chips and comparison cards are fine. No paragraphs, no bullet lists of sentences.
- **Speaker notes carry the explanation.** Every slide gets 2–5 plain sentences in its notes so the presenter knows exactly what to say. This is where the real technical detail lives.
- **Truthful.** Every label, number and status code comes from the branch. Never invent statistics, names or behaviour. If you aren't sure how something works, read the code until you are, or leave it out.

The audience is the presenter's own team: developers, QA, maybe a PM. Aim for "I got it in 10 minutes and laughed once".

## 1. Find the change

Work out what "the branch" means, then collect the material.

**In a repo (Claude Code, Cowork, a terminal):**

```bash
git fetch --all --prune
BRANCH=<branch the user named, or the current one: git rev-parse --abbrev-ref HEAD>
BASE=<base the user named, else the default branch: git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##'>
MB=$(git merge-base origin/$BASE $BRANCH)   # fall back to $BASE if there's no origin
git log --oneline $MB..$BRANCH
git diff --stat $MB..$BRANCH
git diff $MB..$BRANCH -- . ':(exclude)*.lock' ':(exclude)**/Migrations/*.Designer.cs'
```

Read the full diff in pieces if it is large (per directory). Also look for: the PR description (`gh pr view <branch> --json title,body,url` if `gh` is available), the linked story/ticket text, ADRs or docs touched by the branch, and config files (timeouts, limits, feature flags).

**No repo access (e.g. claude.ai):** use whatever the user gives you — a pasted diff, a PR page, a review tour, or files. If they named a branch but you can't reach the repo, say so and ask them to paste the diff or connect GitHub; don't guess the contents.

Never commit, push, or modify the branch. This skill only reads.

## 2. Understand it before drawing it

Write yourself a short private outline (not shown to the user) answering:

1. **Problem** — what went wrong or was missing before? Who felt it?
2. **Idea** — the one-sentence fix.
3. **Mechanisms** — the 3–6 moving parts a teammate must understand: new endpoints/lifecycle, data model or migration, the key algorithm, concurrency/locking, caching, permissions, UI flow, config.
4. **Edge cases** — idempotency, retries, failures, cleanup, what happens on conflict.
5. **What users/clients see** — status codes, messages, screens. Note privacy points (what's logged vs shown).
6. **Tests** — what kinds exist (unit, integration, e2e), notable test tricks (fake clocks, two users, concurrency tests).
7. **Numbers** — files changed, commits, lines added/removed (from `--stat`). Only real numbers.
8. **Open questions & risks** — anything that conflicts with a doc/ticket/decision, TODOs, magic numbers, behaviour a reviewer flagged. These deserve a loud slide.

## 3. Outline the deck (8–14 slides)

Use this skeleton and drop or merge slides that don't apply:

| # | Slide | Shape |
|---|---|---|
| 1 | Cover | 3 giant emojis, feature name, `PR #` / branch name in mono |
| 2 | 😱 The problem | flowchart ending in a "bad outcome" box (orange) |
| 3 | 💡 The fix | two parallel chains: "what the actor does" / "what everyone else now sees" |
| 4–8 | One mechanism per slide | the flowchart pattern that fits (see `references/style.md`) |
| … | 🧩 Edge cases | 2–4 mini three-box chains, one per case |
| … | 🧪 By the numbers | 3 big-number cards + chips for test types |
| … | 🤔 Needs a decision | accent-colored slide: X 🆚 Y cards + a small chain showing the risk (only if there is an open question) |
| last | 🙏 Questions? | dark slide, mirror of the cover |

Slide titles are one emoji + 2–5 words ("⚡ Two fans, same instant"), always in the same grammar.

Read `references/style.md` now — it has the palette, box styles, label-length limits and the five flowchart patterns (chain, two-lane, converge, split, hub) with exact geometry.

## 4. Build it

Pick the first output that's available:

1. **A Slides artifact type exists** (claude.ai / Cowork `Artifact` tool lists a "Slides" type): make the deck from that type. Read `references/slides-artifact.md` for how this style maps onto it (pinned flowchart hosts, `<x-connector>` coordinates, sized boxes). Follow the type's own instructions for files and publishing.
2. **Otherwise**: produce one self-contained HTML deck from `assets/deck-template.html`. Copy the template, keep its `<style>` and `<script>`, and replace the example `<section>`s with yours. Its flowcharts are drawn automatically: you place boxes on a CSS grid and list links like `data-links="a>b, b>c, c<>d"` — no coordinates. Save it next to the work (e.g. `docs/presentations/<branch>.html` in a repo, or the outputs folder) and tell the user how to open it (arrow keys to move, `N` toggles notes, `F` fullscreen).
3. If the user asked for PowerPoint/Google Slides specifically, use that format's skill instead, keeping this visual style.

Do the fit checks in `references/style.md` by arithmetic while writing. Don't screenshot or render to verify unless the user asks.

## 5. Hand it over

Reply briefly: the link/path, the slide list as one line each (emoji title → what it shows), and call out the "needs a decision" slide if there is one. Offer to adjust tone (more/less emoji, more technical labels) or add a slide.

## Example

Branch `feature/seat-holds` (a made-up ticketing app) added a hold table so two fans can't buy the same concert seat. A good deck:
cover 🎟️🎸🔒 → 😱 two fans → same seat → both pay → sold twice → 💡 fan A's checkout holds the seat / fan B's seat map greys it out → 🔌 checkout lifecycle hub (start, renew, read, drop a seat, pay, 20s lapse → back on the map) → 🗄️ "seat already held?" split to 409/201 → 💓 heartbeat two-lane (tab open loop / tab closed → 20s → released) → ⚡ converge of two starts into the unique index, split into winner/loser → 🗺️ seat map minus held minus sold → ⛔ refusal split: screen says "someone else has this seat", logs show the session id only → 🧩 edge cases → 🧪 files / commits / lines from `git diff --stat` → 🤔 20s heartbeat 🆚 10-minute checkout timeout → 🙏.
