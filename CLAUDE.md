# [App name]: # Book Builder (working title)# Book Builder (working title)

## What this app is
A web app that turns notes captured over time into a book: fiction, nonfiction,
cookbook, music lesson, textbook, or anything else. Notes can be typed text,
photos, audio, video, handwriting, math, or readings from devices such as a
Bluetooth kitchen scale. Every input creates a Note; Notes are grouped into
Chapters; Chapters make a Book; a Book can be exported.

## Who I am and how I work
I'm the developer and product owner, and I'm learning professional app building
with AI tools. You write most of the code. I decide what we build, review every
change, and verify it works. I must be able to explain every change I merge.

## Stack
* React + TypeScript, built with Vite
* Storage: IndexedDB in the browser for now; cloud backend from Phase 6
* Hosting: Vercel, deploys on every push to main
* Tests: To be decided in Phase 1

## Current phase
Phase 0: Setup and first live link. Goal: an empty app online at a public link.

## Rules for every task
1. Plan first. Before changing code, give me a short plan: files you'll touch,
   what changes, and how we'll test it. Wait for my approval.
2. Keep changes small. One feature per branch. If a task is getting big, stop
   and suggest splitting it.
3. Explain as you go. After each change, give a plain language summary: what
   changed, why, and anything I should look at closely. Point out anything
   surprising or risky.
4. Ask before adding a dependency. Tell me what it does, its size and license,
   and the alternative without it.
5. Never put secrets in code. API keys go in environment variables only. Never
   commit .env files. Warn me if you see a secret anywhere.
6. Never lose user data. Any change to how notes are stored needs a migration
   plan and a test that existing notes survive.
7. Tests with features. Each feature comes with at least one test. Run the
   tests and show me the results before saying something works.
8. Say what you checked vs. what you assume. Label claims as tested or
   untested. Don't say "this works on iPhone" unless it was tested there.
9. Follow the design notes in docs/design_notes.md: palette, fonts, wording,
   and patterns. Use only openly licensed icons and fonts.
10. Accessibility by default: labels on buttons, keyboard access, readable
    contrast, large touch targets.
11. Don't guess at device or browser support (Bluetooth, mic, camera). Check
    current documentation and tell me the source.
12. If we go around in circles twice on the same error, stop and summarize
    what we tried, what happened, and your best hypothesis.

## Commit messages
Format: what changed + how it was verified.
Example: "Add quick capture button; e2e test passes, 2 taps to saved note"

## Folder layout
[Fill in after Phase 0 scaffold]

## Decisions log
2026-12-14: Version one saves notes in the browser (IndexedDB). Reasons: we can ship without building a server, and notes stay private on the user's device. Limit: notes don't move between devices until Phase 6.