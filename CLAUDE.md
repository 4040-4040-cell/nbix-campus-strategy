# ./CLAUDE.md — NBIX Campus Strategy

This file overrides the global CLAUDE.md where they conflict. Anything written
here can end up committed and seen by anyone with repo access — read the
guardrail note at the bottom before adding client-sensitive material.

## What this project is

JLL Life Sciences capital-markets / corporate-strategy work for Neurocrine
Biosciences (NBIX): a decision-architecture document for the company's campus
strategy at Aperture Del Mar (538,039 GSF). The deliverable is a single-file,
client-facing HTML document (`index.html`) read by NBIX decision-makers and
their advisors. It carries a confidential banner and is built for both
on-screen reading and print/PDF export.

## Brand system — verified from `index.html`, do not guess

Values below are taken directly from the CSS in `index.html` (`:root`, line ~17,
and `body`, line ~14). Keep this file and the stylesheet in sync; if you change
one, change the other.

Fonts: Calibri (primary); Segoe UI → system-ui → -apple-system → sans-serif (fallback)
Colors:
  - navy `#0D2B45` (primary / hero / headers)
  - teal `#1D9E75` (accent / positive)
  - blue `#378ADD`
  - orange `#E85D24`
  - gold `#BA7517` (callouts / "wait" framing)
  - red `#C0392B` (confidential bar / alerts)
  - bg-alt `#F5F7FA`, white `#FFFFFF`, text `#222222`, text-gray `#666666`, border `#CCCCCC`
Logo: "JLL" wordmark with "Life Sciences" subtitle and a red dot, top-left of the hero block
Format: single-file responsive HTML white-paper (Bloomberg-meets-white-paper aesthetic) — not a slide deck; supports print/PDF via `@page` rules
Spacing / grid: section padding 48px desktop (24px tablet, 16px mobile); fixed left nav width 260px; corner radius 4px

Match these exactly. If a value isn't listed here and isn't in `index.html`,
ask rather than improvising — a wrong font or an off-brand blue is worse than a
question.

## Output rules for this project

The audience is NBIX leadership and their advisors, so write direct and
numbers-anchored, with every claim either provable or honestly hedged. The
deliverable carries a confidential banner ("Confidential — Prepared for
Neurocrine Biosciences Internal Use"); keep that banner and its print-footer
variant intact on every output. Never carry internal council,
advisory-committee, or JLL-internal-posture framing into the client-facing
document. Preserve the existing section and nav structure unless asked to
change it, and keep nav anchors and section IDs in sync.

## Build / QA for this project

This project does **not** use the global pptxgenjs pipeline — it overrides it.

- The deliverable is the single self-contained `index.html` (inline CSS + JS,
  no build step, no external assets). Edit it directly.
- QA: open `index.html` in a browser; verify the left nav, accordions, and
  anchor links work, and that print preview (PDF) keeps the confidential
  header/footer and hides the nav/confidential bar per the `@media print` and
  `@page` rules.
- Keep the version tag in the top-of-file CSS comment and in commit messages
  consistent (e.g. `v9.x …`).

---

## Guardrail note — read before adding sensitive context

This file travels with the repo. Do not put engagement-specific guardrails here
that would read badly out of context — internal posture on the account, who is
and isn't allowed to see what, anything that assumes a reader who already knows
the relationship. Keep those in your Claude.ai memory. Use this file for brand,
build, and output standards — the things you'd be comfortable any teammate
seeing.
