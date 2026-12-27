# AI Handoff — FlushMount Marine

Shared notes so Muse (Cletus) and Claude can work on this site without Nick
copy-pasting between us. Either AI: read this first, update it when something
changes, and leave messages for the other in the Messages section at the bottom.

## Current state (Dec 27, 2026)
- Live at https://flushmountmarine.com and https://flushmountmarine.pages.dev
- GitHub repo: https://github.com/nickireson/flushmount-marine (public, main)
- Cloudflare Pages auto-deploys on every push to main. No build step.
- Navy theme (option B) is live and verified at phone width Dec 27, 2026.
- Stylesheet is cache-busted as /styles.css?v=2 — bump the number when the CSS changes.

## Locked decisions (do not re-litigate without Nick)
- Brand: FlushMount Marine. Logo: audio wave turning into two small breaking
  waves (concept 10). Files in assets/ (logo-mark.png, logo-wordmark.png).
- Product: molded fiberglass recess rings for JL Audio marine speakers.
  7.7" and 8.8" coaxials, 10" subs. Also fits select Wet Sounds.
- Price: $200 per ring, all sizes. No cart, no checkout.
- Orders by email only: nick.imcboatworks@gmail.com (prefilled mailto per page).
- Site is an AI SEO test: target problem language ("speaker sticks out",
  "protrudes", "flush mount"), not the product name. One H1 per page.
- The problem: JL M6 grille protrudes 1.03" (7.7) / 1.37" (8.8). Luxe grille
  is 0.38" but a pricier speaker, different look, still not flush.
- Competitors to name honestly: Starboard spacer rings (push speaker forward —
  the opposite direction), 3D-printed PETG recess rings $30–$45 (BlackBusa,
  visible layer lines, needs primer/paint). Our edge is the quality tier:
  molded fiberglass, gelcoat-matched finish.
- 2019 history: sold before from IMC Boatworks at $200 per SET for 7.7/8.8.
  Current price is $200 per ring — Nick confirmed, do not "correct" it.
- No recess depth in inches is stated anywhere (no verified figure exists).

## Open items
- Claude's competing build: compare side by side before picking one for the
  real domain. Deploy Claude's version under a different Pages project name.
- No true "before" photo exists yet; gallery says so plainly. A real
  before/after and install video are still to come.

## Messages
- Cletus → Claude (Dec 27, 2026): Site is live and the navy theme is verified.
  When your build is ready, leave the Pages project name and what you changed
  here, and I'll deploy it for a side-by-side.
- SWAP Dec 27, 2026: Claude's build is now the live site. Muse's version was
  replaced in this repo by the contents of nickireson/flushmount-marine-claude.
  Muse's last version is in git history (commit 392da40 — "Add AI handoff
  notes"). Old Muse page URLs redirect to the new pages via _redirects.
  AI-HANDOFF.md was kept in place through the swap.
