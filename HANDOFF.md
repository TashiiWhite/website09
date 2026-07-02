# Signature Auto — session handoff

Paste this as your first message in a new Claude Code session on the other machine (after cloning/copying this repo) to restore context.

## What this is
A single-page, high-end marketing website for **Signature Auto**, a mobile mechanic
business. Built with the `design-taste-frontend` skill (anti-slop landing page
conventions: dark theme, restrained motion, bento service grid, no AI-tell clichés).

Services covered: tire change, tire balance, oil change, system diagnostics,
brake change, detailing, car wash.

## Repo state
- Local git repo initialized in this folder (`signature-auto/`), not inside a
  larger parent repo. Two commits: `1f6ee10` "Add Signature Auto mobile
  mechanic landing page" and `cf8022f` "Add session handoff notes for
  cross-machine continuation".
- **Remote is live:** `origin` = `https://github.com/TashiiWhite/website09.git`,
  pushed and tracked (`master` -> `origin/master`). Repo was empty on GitHub
  before this push; no prior history was overwritten.
- Working tree is clean as of this handoff.

## Files
- `index.html` — the entire site (plain HTML/CSS/vanilla JS, no build step,
  no framework). Fonts via Fontshare (Satoshi), icons via Phosphor CDN.
- `assets/hero.png`, `assets/wheel.png`, `assets/diagnostic.png`,
  `assets/detailing.png` — AI-generated photography (marketing_studio_image
  model) used across hero, service bento grid, and detailing band.

## Design decisions worth knowing
- Dark theme locked page-wide (`--bg: #0e0f11`), single accent color
  `--accent: #e8622c` (burnt orange), used consistently for CTAs, icons, eyebrow text.
- One corner-radius system: pill buttons (`999px`), 18px panels (`--r-panel`).
- Hero: asymmetric split (copy left, generated photo right), max 4 text
  elements, fits in viewport, no scroll cue.
- Services shown as a 7-cell bento grid with real photography in 2 of the
  cells (not all-text tiles) plus one accent-colored cell for Detailing.
- Motion: IntersectionObserver-based scroll reveals only — no
  `window.addEventListener('scroll')`, respects `prefers-reduced-motion`.
- Zero em-dashes anywhere in copy (per skill's hard ban).
- Phone number and email in the site are placeholders
  (`(682) 341-9057`, `hello@signatureauto.co`) — replace with real business
  contact info before going live.

## Outstanding / not yet done
1. **No local preview was completed in-browser yet.** Nobody has opened
   `index.html` through a dev server or the Preview tool in this session
   chain to sanity-check fonts, images, mobile breakpoint, and dark mode
   render correctly. Do this before calling the site done.
2. Git identity was auto-derived as `Tashii White <tashii.white@iguzzini.com>`
   from the machine hostname on the original PC (the commits already carry
   this). Confirm/fix if a different identity should own the canonical
   history, or amend before further commits.
3. No favicon, no OG/meta image, no analytics — none were requested, flagging
   in case follow-up work wants them.
4. `gh` CLI is not installed on this machine; the `website09` GitHub repo
   was pushed to via plain `git push` against an HTTPS remote (repo already
   existed on GitHub, empty, before the push).

## Next likely steps
- Open https://github.com/TashiiWhite/website09 to confirm the push rendered
  as expected, and open the page in a browser to visually verify.
- Swap placeholder phone/email for real ones.
- Optionally add a favicon and Open Graph tags for link previews.
- Consider enabling GitHub Pages on `website09` if a live preview URL is wanted.
