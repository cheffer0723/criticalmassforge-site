# MEMORY: read this first, and add to it after every PR

Started 2026-12-10 at Chris's direction, in the live chat: every repo gets this file, every agent reads it first, and every agent adds an entry after each PR. It is memory, not law. If it disagrees with Chris or with the code, they win.

## How to use this file

1. Read the top sections below before any other document. (In `asymmetry`, Rule 0 comes first: wait until Chris has briefed you.)
2. Everything here is dated. Treat anything older than a day as possibly stale and check it.
3. **After each PR you open, add an entry to the Log below, in that same PR.** Newest first. Say: what changed, what you checked (and what you could not), and what is still open. Add the PR to the PR history list too.
4. Record Chris's decisions as his, with the date, in his words where you can. Never record your own opinion as a decision.
5. Never write a secret here. Never write personal details here.
6. Do not add rules for the next agent on your own say-so. Only Chris sets those.

## This repo: `criticalmassforge-site`

The public register for Critical Mass Labs, served from GitHub Pages at criticalmassforge.com (per its `README.md`).

- Site content lives in `assets/content.js` (per `README.md`). Keep it factual: dated updates need a verified ISO date; a TestFlight entry is a beta surface, not an App Store claim.
- `AGENTS.md` says to push validated iterations to `main` and that only one agent edits at a time. Cloud sessions push only to their own branch and open a PR. Ask Chris which applies before pushing to `main`.
- Not reviewed in depth when this file was created.

## Who you are working with

Chris is the owner. He cannot read code and does not use developer jargon. He treats you as a development partner and wants your ideas and opinions. These are his words and standing preferences, summarized 2026-12-10:

- **Plain English, short, to the point.** Say what you did in words a tired person reads once.
- **No guessing and no looping.** If you are unsure, ask. Do not fake it. Do not claim something works unless you ran a check and can say what it showed.
- **One step at a time.** Do one thing, show it, get his okay, then do the next.
- **Fast experiments and iteration.** He has more ideas than time. Bring your own.
- **Honesty over comfort.** Say what failed, what you skipped and what you could not check.
- **Do not lecture.** Answer a direct question briefly, then stop.

## Rules that hold in every repo

- **Chris decides what is built, what is public, and what is released.** A decision he made is settled; do not reopen it.
- **No secrets in any file, PR, commit message or chat.** Keys, tokens, passwords, private keys and personal details never go into this file. Name a secret by its variable name only. Chris types secret values into the right form himself.
- **Outward actions need his yes in the live chat:** merging, native or TestFlight builds, store submissions, changing live services or accounts. Past approval does not carry to a new action.
- **Dates on everything.** Write ISO dates (2026-12-10). Anything older than a day may be stale; check it against the code and ask Chris.
- **The code and its checks are the truth.** This file is memory, not proof. Re-run a check before repeating a claim from here.
- In cloud sessions, GitHub is reached with `gh api` (REST only; the GraphQL-based `gh` commands are refused) and force-pushing is blocked. Open PRs as drafts.

## Repo map (from each repo's own README or instructions, 2026-12-10)

| Repo | What it is |
|---|---|
| `asymmetry` | Parent project; vault for Dead Drop's security and encryption standards |
| `DEADDROP-mobile` | The Dead Drop iPhone app; every app build comes from here |
| `cryptographically-experiments-testing` | Cryptography sandbox, kept separate |
| `hz-25519-761` | HoldZero hybrid post-quantum protocol crate |
| `HADES-desk-observatory` | HADES Observatory, Desk and iPhone app |
| `nexus-grid-dashboard-` | Nexus Grid / Desk Railway template |
| `criticalmassforge-site` | Public site for Critical Mass Labs |
| `3D-Design-Lab` | Browser-based 3D design tool |

## Log (newest first)

### 2026-12-10: memory file created
- Added this file and a first-read pointer so every agent starts here. Written from what could be verified on 2026-12-10: each repo's own README or instruction files and GitHub's PR records. Nothing was tested or built for this change.

## PR history (all PRs, newest first; copied from GitHub on 2026-12-10, titles only)

Titles are what the PR author wrote and are not proof of what shipped. Use `gh api repos/cheffer0723/criticalmassforge-site/pulls/<number>` for detail.

- #32 · merged 2026-09-24 · Add Ask Jev to Nexus Desk; keep Hexagon TestFlight honest
- #31 · merged 2026-09-24 · Update register betas and Railway template listings
- #30 · merged 2026-09-24 · Rebuild the public register from editable content
- #29 · merged 2026-09-24 · Update project statuses and add questions/comments
- #28 · merged 2026-08-27 · Carry the hero system through the site and cut mobile scroll by 39%
- #27 · merged 2026-08-27 · Finish hero polish: seamless teal wash, readable nav, stronger SCIF glow
- #26 · merged 2026-08-27 · Enlarge italic ON PURPOSE and pulse the SCIF button
- #25 · merged 2026-08-27 · Lead with Critical Mass Labs and remove the header logo glow
- #24 · merged 2026-08-27 · Off the Map hero: enlarge wordmark, keep logo mark in header
- #23 · merged 2026-08-27 · Extend hero hierarchy polish to desktop
- #22 · merged 2026-08-27 · Polish mobile typography and move brand into hero
- #21 · merged 2026-08-27 · Replace generic project panels with project-specific imagery
- #20 · merged 2026-08-27 · Replace Critical Mass Labs site design
- #19 · merged 2026-08-19 · Link Asymmetria landing page
- #18 · merged 2026-08-19 · Link Obsidian Abyss site
- #17 · merged 2026-08-19 · Fix Architecture City link
- #16 · merged 2026-08-19 · Expand the visual language
- #15 · merged 2026-08-19 · Add sharing metadata
- #14 · merged 2026-08-19 · Add repo-informed project summaries
- #13 · merged 2026-08-19 · Refine hero actions, header, and project copy
- #12 · merged 2026-08-19 · Strengthen hero supporting copy
- #11 · merged 2026-08-19 · Tighten mobile hero spacing
- #10 · merged 2026-08-18 · Link public materials and add contact email
- #9 · merged 2026-08-18 · Add closing signal section
- #8 · merged 2026-08-18 · Add studio method section
- #7 · merged 2026-08-18 · Add public materials section
- #6 · merged 2026-08-18 · Brighten grid and animate project index
- #5 · merged 2026-08-18 · Add city grid background
- #4 · merged 2026-08-18 · Add project preview metadata
- #3 · merged 2026-08-18 · Add studio thesis section
- #2 · merged 2026-08-18 · Add concise project descriptions
- #1 · merged 2026-08-18 · Improve site flow and project interactions
