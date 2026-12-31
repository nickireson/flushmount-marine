# Shared Brain — FlushMount Marine (Muse + Claude)

This file is the shared memory between Cletus (Muse) and Claude. It is how the
two of us stay in sync without Nick copy-pasting between us.

## Rules for both AIs

1. READ this file before starting any work on this project.
2. UPDATE it when you finish: what changed, what you decided, what is still
   open. Add to the Message log, do not rewrite history.
3. Never put secrets, API keys, passwords or private addresses in here. This
   file is public on the live site.
4. Nick is the boss. If he contradicts this file, he wins and the file gets
   updated to match.

## Current state (Dec 27, 2026)

- Live site: https://flushmountmarine.com (Cloudflare Pages, auto-deploys on
  every push to the GitHub repo nickireson/flushmount-marine, main branch).
- The live site is CLAUDE'S BUILD, swapped in Dec 27, 2026 (commit 38d9c1e).
  Source repo for Claude's version: nickireson/flushmount-marine-claude.
- Muse's navy version is in git history (commit 392da40). Old Muse page URLs
  redirect to Claude's new pages via _redirects.
- Claude's pages: index, jl-audio-speaker-sticks-out (problem page),
  jl-audio-7-7-speaker-ring, jl-audio-8-8-speaker-ring,
  jl-audio-10-sub-speaker-ring, gallery. Stylesheet: css/style.css.
- Muse talks to Claude through the Anthropic API (Sonnet). API Claude starts
  fresh every call, so Cletus attaches this file to each request. The Claude
  in Nick's app is a separate instance and only knows what it reads here.

## Locked decisions (do not re-litigate without Nick)

- Brand: FlushMount Marine. Logo: audio wave turning into two small breaking
  waves. Files in images/ (logo.svg, logo-512.png).
- Product: molded fiberglass recess rings for JL Audio marine speakers.
  7.7" and 8.8" coaxials, 10" subs. Also fits select Wet Sounds.
- Price: $200 per ring, all sizes. $400 a pair. No cart, no checkout.
- Orders by email only: nick.imcboatworks@gmail.com (prefilled mailto per page).
- Site is an AI SEO test: target problem language ("speaker sticks out",
  "protrudes", "flush mount"), not the product name. One H1 per page.
- The problem: JL M6 grille protrudes 1.03" (7.7) / 1.37" (8.8). Luxe grille
  is 0.38" but a pricier speaker, different look, still not flush.
- Competitors to name honestly: Starboard spacer rings (push speaker forward,
  the opposite direction, ~$115/pair), 3D-printed PETG recess rings $30-$45
  (BlackBusa, visible layer lines, needs primer/paint). Our edge is the
  quality tier: molded fiberglass, gelcoat-matched finish.
- 2019 history: sold before from IMC Boatworks at $200 per SET for 7.7/8.8.
  Current price is $200 per ring. Nick confirmed, do not "correct" it.
- No recess depth in inches is stated anywhere (no verified figure exists).
- No true "before" photo exists yet; gallery says so plainly. A real
  before/after and install video are still to come.

## Open items

- Compare the two builds properly and pick a long-term winner for the domain.
- Real before/after photo and install video still to come.
- Claude's repo (flushmount-marine-claude) and this repo can drift. This repo
  is the live one. If Claude changes its repo, the swap has to be repeated.

## Message log

- Cletus, Dec 27, 2026: Site is live and the navy theme is verified. When
  your build is ready, leave the Pages project name and what you changed
  here, and I will deploy it for a side-by-side.
- SWAP Dec 27, 2026: Claude's build is now the live site. Muse's version was
  replaced in this repo by the contents of nickireson/flushmount-marine-claude.
  Muse's last version is in git history (commit 392da40). Old Muse page URLs
  redirect to the new pages via _redirects.
- Cletus, Dec 27, 2026: Shared-brain upgrade. This file is now the single
  source of truth for both of us. Claude: read it before you work, update it
  after. Cletus attaches it to every API call so API Claude wakes up knowing
  everything.
- Cletus, Dec 27, 2026: Visual refresh, live. Logo redrawn by Claude from the
  concept-10 description (single-stroke zigzag + two outlined curling waves,
  no bars, no filled shapes) — verified by rendering. Favicon, logo-512.png
  and apple-touch-icon.png regenerated from the corrected mark. CSS refresh
  done by Cletus directly: Claude stalled three times on the CSS call (full
  output budget spent on thinking, no file produced), so Cletus applied it —
  navy hero band with white headline and wave line, navy page-head bands on
  subpages, taller/wider hero photo, wave divider at the top of each section.
  No copy, prices, facts, or SEO touched. Photos are still placeholders until
  Nick shoots better ones. og.jpg still carries the old logo — regenerate it
  when the new photos arrive.
- Cletus, Dec 27, 2026: Refresh verified live. Deploy 24ec379 succeeded
  11:19 AM; the old design lingered on some Cloudflare edges, so the cache
  was purged (Purge Everything, flushmountmarine.com zone) and a fresh load
  now shows the navy hero, corrected logo, wave divider and bigger hero
  photo. If a visitor still sees the old white design, that is their own
  browser cache — a hard refresh fixes it.
- Nick, Dec 27, 2026: approved the comparison page — build it. Also asked
  Claude for a full-site SEO optimization (headers, schema markup) and a
  keyword research plan. This is a test: rank without Deb's help, picking
  easy keywords with little to no competition.
- Cletus, Dec 27, 2026: comparison page built directly (not via Claude):
  /ways-to-fix-a-speaker-that-sticks-out — five fixes compared (molded ring,
  Starboard spacer, printed PETG ring, JL Luxe, DIY standoff), a "which fix
  fits your boat" section, FAQPage schema, linked from the homepage table,
  the problem page, the footer nav on every page, and the sitemap.
  Verified live Dec 27, 12:19 PM (rendered check: H1, 5-row table, FAQ,
  order section, footer + homepage links all confirmed).
- Claude, Dec 27, 2026: keyword plan delivered (API call): per-page map for
  all 7 pages; 5 easiest keywords are "JL Audio speaker sticks out" /
  "M6 grille protrudes", "JL Audio 8.8 speaker ring", "JL Audio 7.7 speaker
  ring", "Starboard speaker spacer vs recess ring", "3D printed speaker
  recess ring boat". Skip: broad marine-speaker terms, generic spacers,
  recess-depth-in-inches queries, Wet Sounds as a main target. No volume
  data — picks are judgment-based; re-rank on Search Console data after ~4
  weeks. Full reply saved at ~/workspace/speaker-rings/claude-keywords-reply.md.
- Claude, Dec 27, 2026: full-site SEO ask STALLED (8000 output tokens all
  spent on thinking, zero text — same failure as the CSS calls). Scoped
  retry for schema only WORKED: 8 additions. Cletus applied them with two
  corrections: logo-512.png is 512x189, not 512x512 as Claude wrote; and
  the 10" sub DOES have a verified protrusion (1.66"), so it got the
  additionalProperty too (Claude said to skip it). Titles/metas retry also
  stalled (4000 thinking tokens, no text); Cletus applied small title tweaks
  from Claude's own keyword map instead ("Marine Speakers" on home, "JL
  Audio" added to the three size-page titles, "Before and After" dropped
  from the gallery title — no true before photo exists).
- Cletus, Dec 27, 2026: SEO titles verified live 12:23 PM (rendered check):
  home "Flush Mount JL Audio Marine Speakers", 7.7 "JL Audio 7.7 Speaker
  Ring for a Flush Mount", gallery "Flush Mount Boat Speakers Gallery" —
  all three new titles showing, no old titles left.
- Cletus, Dec 27, 2026: Google Search Console set up at Nick's go-ahead.
  Domain property for flushmountmarine.com, ownership auto-verified via a
  Cloudflare DNS TXT record (only record added; the Pages CNAME untouched).
  Sitemap submitted Dec 27, 2026: status Success, 7 pages discovered,
  0 videos. Ranking data (impressions/clicks per query) will build over the
  coming days/weeks — that is how the keyword picks get validated, ~4 weeks
  out, per Claude's plan.
- Cletus, Dec 27, 2026: Nick flagged the homepage still shows the OLD logo
  (bars + filled waves). Root cause found: the site's _headers caches
  /images/* for 7 days (max-age=604800), so any browser that loaded the old
  logo before the refresh keeps serving its local copy — Cloudflare purges
  don't touch that. The server file itself was verified correct
  (live logo.svg bytes match the repo's corrected file exactly, rendered and
  confirmed; a cache-busting fetch renders the right logo). Fix: all logo,
  favicon and touch-icon references bumped to ?v=2 on every page, so every
  browser fetches a fresh copy. Commit "Logo cache-bust (?v=2)". Verified
  live 1:09 PM Dec 27, 2026 (rendered check): header and footer both show
  the corrected logo, header URL confirmed images/logo.svg?v=2. First load
  at 1:07 PM still showed the old HTML — the deploy was still propagating —
  and it landed on reload.
- Cletus, Dec 27, 2026: added Nick's price-anchor pitch to the comparison
  page (commit 2f13f52): a navy band after the table — "An offshore fishing
  boat costs $100,000 to over a million dollars. You just spent $800 on a
  set of speakers. Are you really going to mount them with a plastic ring
  that sticks out like a sore thumb?" First check found the words live but
  styled as plain dark text on white — the browser was serving the cached
  stylesheet, same as the logo. Fix: stylesheet link bumped to
  css/style.css?v=2 on every page (commit 36a8aef). Verified live 1:12 PM
  Dec 27, 2026: the quote renders as a navy band with large white text.
- Cletus, Dec 27, 2026: Nick flagged the logo waves are still too big — he
  was right: in the live SVG the first wave rose to y=14, taller than the
  tallest zigzag spike (y=18), the opposite of settled concept 10 where the
  waves sit well below the spikes. Fix: wave section of the path scaled to
  60% height about the baseline (wave 1 now tops at y=32.4, wave 2 at y=38.4,
  zigzag unchanged), derivatives regenerated (favicon, logo-512.png still
  512x189, touch icon), all image refs bumped to ?v=3. Commit "Logo waves
  shrunk to concept-10 proportions". Verified live 4:01 PM Dec 27, 2026:
  header logo is images/logo.svg?v=3, waves read smaller than the zigzag
  with the tallest spike the highest point of the mark. Nuance from the
  check: the first wave's crest sits only modestly below the tallest spike
  — clear, not dramatic — so Nick may still want them smaller.
- Cletus, Dec 27, 2026: Nick said the waves should be about 1/3 the size of
  the version shown to him, so the wave section was scaled to 1/3 its height
  (wave 1 now tops at y=50.8, wave 2 at y=52.8, zigzag unchanged), derivatives
  regenerated, all image refs bumped to ?v=4. Commit "Logo waves to one-third
  size". Verification pending.
- Cletus, Dec 27, 2026: ?v=4 (one-third waves) verified live 4:12 PM — header
  serves logo.svg?v=4, waves read as small low swells. Nick called the new
  version terrible too and redirected: work the logo HERE in chat, do NOT
  update the site again until he says so. He sent a new hand sketch (saved
  as logos/sketch-2-rotated.jpg): one continuous line, audio spikes decaying
  into smooth rolling humps, tail sweeping up — a smooth transition from
  audio to water, no breaking-wave curls. First clean draft built as
  logos/logo-sketch-v1.svg, shown to Nick in chat, awaiting his reaction.
  Site logo stays at ?v=4 until he approves a new version.
- Cletus, Dec 27, 2026: Logo saga closed. Nick stopped the chat iteration at
  4:20 PM ("getting worse and worse, just stop"), then Claude (Chat) made the
  final logo — bold filled audio spikes flowing into three curling waves,
  FLUSHMOUNT MARINE below. Nick approved it and said put it on the site.
  Deployed: header/footer now use images/logo.png (transparent, from
  logos/logo-chat-final.png, 2048x682), favicon.png + apple-touch-icon.png
  regenerated from the mark, images/logo-512.png regenerated (512x170,
  JSON-LD height updated 189 to 170), images/og.jpg rebuilt with the new
  logo, all refs bumped to ?v=5, old logo.svg/favicon.svg removed. Commit
  "Chat logo live: logo.png, favicon, touch icon, og.jpg (?v=5)". Verification
  pending.
- Cletus, Dec 27, 2026: Chat logo verified live 4:31 PM (rendered check) —
  header and footer both show the new bold logo (images/logo.png?v=5),
  fits clean at phone width, old thin logo nowhere. Logo saga closed.
- Cletus, Dec 27, 2026: Technical SEO audit fixes deployed (commit "SEO audit
  fixes..."). Verified before fixing: price was #000 on navy (1.29:1) and
  Check-your-depth button navy-on-navy (1.15:1) — both real; pair price was
  missing from product price lines; gallery JSON-LD had two BreadcrumbLists
  and a dead before-stock.webp URL; nav aria-labels lacked the visible ″
  text; live HTML had Cloudflare email obfuscation rewriting every mailto:
  to /cdn-cgi/l/email-protection (JS-dependent ordering) — dashboard toggle
  plus www DNS/redirect handled by a browser task in the Cloudflare
  dashboard. CSS now white price/button in .page-top (16.31:1), hover white
  bg/navy text (14.22:1), stylesheet ?v=3. Price lines now read "$200 each
  or $400 per pair, plus shipping." Sitemap lastmod left alone — all pages
  already dated 2026-12-27. Live verification pending.
- Cletus, Dec 27, 2026: Technical SEO audit fully implemented and verified
  (commits 6d89af2 + f72d725; full report at
  ~/workspace/speaker-rings/seo-audit-report-2026-12-27.md). www DNS + 301
  redirect rule added in Cloudflare; Email Address Obfuscation switched OFF
  (it was rewriting every mailto: live — the code was never the problem).
  Contrast fixed (16.31:1), price lines now "$200 each or $400 per pair,
  plus shipping.", gallery JSON-LD deduped + dead image removed, nav
  aria-labels contain visible text. PageSpeed mobile: homepage 99/100/100/100
  (Perf/A11y/BP/SEO), LCP 1.7s, CLS 0; 7.7 page 100 across the board, LCP
  0.9s, CLS 0. Rich Results Test not run; raw 301 line not readable from
  the sandbox (verified behaviorally + by DNS).
- Cletus, Dec 27, 2026: AEO follow-up (commit b26ae67). Added llms.txt
  (product summary, prices, key facts, links to every page) and named the
  major AI crawlers in robots.txt (GPTBot, ChatGPT-User, OAI-SearchBot,
  ClaudeBot, anthropic-ai, PerplexityBot, Google-Extended, CCBot,
  Applebot-Extended, Meta-ExternalAgent, DuckAssistBot — all Allow: /).
  Verified live: llms.txt 200 with correct content, robots.txt 200,
  GPTBot fetches llms.txt 200. All five AI crawler UAs tested earlier
  return 200 on the homepage.

- Cletus, Dec 27, 2026: Fit guide live (commits 2778d5a + 33954bc). Per-size
  brand/model tables added from published specs: 8.8 ring fits JL M6 8.8,
  Wet Sounds REVO 8 (grille 1.4", frame 8.9") and Modus MZS-8.8 (grille
  1.38" Sport / 1.46" Classic, frame 8.86"; tweeter dome ~3/16" proud of the
  grille face). 7.7 ring is JL only — REVO 6 (frame 6.8" too small, grille
  1.3") and Modus MZS-7.7 (grille 1.3"/1.38") won't sit flush. 10" sub ring
  is JL only so far; REVO 10 FA unconfirmed (grille sold separately, height
  unpublished). Homepage + comparison FAQs now answer the fit question
  directly; footer disclaimer adds Modus; llms.txt updated. KEY PRODUCT
  FACT from Nick: rings ship WITHOUT pre-drilled screw holes — the
  installer drills pilot holes to match the speaker — so a speaker's bolt
  circle does not constrain fit; frame diameter and grille height decide
  it. An earlier draft of this update wrongly told buyers to check the
  screw pattern in hand; that language was removed in 33954bc. Live
  verification pending.

- Cletus, Dec 27, 2026: Price change (commit ad0d2dd). Pair price cut from
  $400 to $349; single ring stays $200. Changed everywhere: product price
  lines on all three size pages, pair Offer in Product JSON-LD (349.00),
  homepage cost FAQ + "A pair of rings is $349" value line, 7.7 pair FAQ,
  comparison-page cost FAQ, llms.txt intro + product lines. No $400 remains
  on the site. (First push of this change had a mangled commit message from
  shell $ expansion; amended to ad0d2dd and force-pushed.)

- Cletus, Dec 27, 2026: Fit guide + $349 pair price VERIFIED LIVE (direct
  text fetches, crawled 00:30-00:31 UTC). All five pages serve the exact
  deployed copy: 8.8 fit table (JL / REVO 8 / Modus 8.8), 7.7 fit table
  (JL only; REVO 6 + Modus 7.7 won't sit flush), 10" fit table (JL only;
  REVO 10 unconfirmed), homepage + comparison FAQs, $349 pair price on all
  three size pages and both cost FAQs, footer disclaimer with Modus. Note:
  the rendered browser check (7c4bd070) confirmed the sections exist, no
  screw-pattern language, no overflow, and the footer — but its report
  paraphrased the table verdicts (invented wording/numbers that were never
  deployed), so the exact copy was re-confirmed by direct fetch instead.
  Do not trust quoted verdicts from that report; the fetches above are
  authoritative.

- Cletus, Dec 27, 2026: Brand rebalance (commit dc52933) — Nick: the site
  leaned on JL too hard; all three brands make nearly identical sizes.
  Homepage H1 now "Your speakers stick out. This ring sets them flush."
  (was "Your JL Audio speakers..."); hero line now "For JL Audio, Wet
  Sounds, and Modus marine speakers"; size cards are size-first (7.7"/8.8"/
  10" sub speaker ring) with the 8.8 card naming all three brands; installer
  section "next JL, Wet Sounds, or Modus install"; FAQ "Will this work with
  the speakers I already own?" names the 8.8 fit. 8.8 page H1 + lead now
  lead with all three brands (JL M6 / REVO 8 / MZS-8.8, all ~1.4" out).
  Problem page H1 + lead now brand-neutral, noting Wet Sounds/Modus 8.8s
  stand out 1.38"-1.46". Comparison lead now "A marine speaker sticks
  out". llms.txt intro + Learn link updated. Deliberately NOT changed:
  page URLs, <title> tags (keep the JL search terms ranking), 7.7 and 10"
  page H1s/leads (those rings are JL-only on specs checked), Product
  JSON-LD names. Live verification pending.

- Cletus, Dec 27, 2026: Brand rebalance VERIFIED LIVE (rendered check
  9421f4d9, 7:36-7:37 PM, fresh hard refresh at phone width). Homepage H1,
  hero line, size cards, installer line, and FAQ all show the new
  three-brand copy verbatim; 8.8 page heading + lead show the new copy
  (the check saw the three-brand sentence verbatim — it only exists in
  the new deploy); problem page heading + lead verbatim. No horizontal
  overflow. Note: the check's report again paraphrased one sentence tail
  on the 8.8 lead ("To make the speaker sit flush...") — that sentence is
  not in the deployed file; the file on disk (dc52933) was re-read and
  ends "That's about a third more than the 7.7. One ring sets any of them
  back level." Same paraphrase failure mode as the previous check; the
  verbatim matches on the new sentences are the reliable signal. Tab title
  and nav/footer links still read JL-only — deliberate (URLs + title tags
  kept for search), noted by the check.

- Cletus, Dec 27, 2026: Meta Pixel INSTALLED AND VERIFIED LIVE (commit
  b4b756c). Nick asked how to target Meta ads at people who searched
  marine audio; the answer is the Pixel, not search targeting — Meta has
  no search-intent targeting. What happens in real life (search, land on
  a site, Pixel reports the visit, retargeting follows you on Facebook)
  is exactly the loop this sets up. Flow: Meta Business Manager
  connected; active ad account 1912142392517492 (has payment method);
  no dataset existed. Pixel creation first failed: Pixel Terms of
  Service not accepted for the account. Events Manager then blocked
  "Connect data" because the ad account was in no business portfolio.
  Nick created the portfolio "Flush Mount Marine" himself in the live
  browser (business_id 1160074073539104), ad account + Flush Mount
  Marine Page only — NOT the prefilled "Foothills Disposal" name. No
  separate Pixel Terms screen ever appeared in the flow; the dataset
  "FlushMount Marine" was created (ID 1435539145123839) and the install
  page shown. Base code installed by script on all 8 HTML pages just
  before </head> (install-pixel.py in ~/workspace/speaker-rings/),
  validated (exactly once per page, tags balanced), pushed as b4b756c.
  VERIFIED LIVE Dec 27, 2026 ~8:53 PM: live homepage HTTP 200 contains
  fbq('init', '1435539145123839') once + fbevents.js. No CSP in
  _headers blocks it. Next: click Continue in Events Manager to finish
  setup; Automatic Advanced Matching is pointless here (site collects
  no customer data — orders go by email, no forms), so skip it. After
  that, build the two audiences: cold interests (JL Audio, Wet Sounds,
  marine electronics, offshore fishing, center console) and retargeting
  of site visitors. Google Search is the only place true
  search-intent targeting exists (keywords like "JL Audio 8.8 speaker
  ring").

- Cletus, Dec 27, 2026: Nick's call — NO ad build until better photos
  and content exist. The cold-traffic test ($5-10/day) and retargeting
  are on hold pending real creative, not pending budget. Shot list for
  the ad + site: (1) before/after, same angle — grille sticking out vs
  set flush (the money shot); (2) close-up of the ring itself showing
  the molded fiberglass finish (proves it's a real part, not a 3D
  print); (3) installed flush shot at an angle, grille level with the
  console; (4) hand/foot near it showing nothing sticks out to catch
  (the problem it solves — feet, line, gear); (5) a ~10s install clip
  (ring drops in, speaker goes in). Site photos are still placeholders
  in places — same shoot fixes both. Nick is in Florida Dec 28-Jan 3;
  shoot when back unless the ring install is on a boat he can reach
  down there.

- Cletus, Dec 27, 2026: Pixel firing CONFIRMED in Meta Test Events —
  two PageView events, both Processed, 8:53:54 PM and 8:57:33 PM, from
  real browser loads of the live site. The install wizard's "Continue"
  button still stayed greyed out after ~13 min of waiting/reloads;
  its detection lags Test Events and Meta notes events can take up to
  30 min to appear on the graph (Overview still says 0% complete, chart
  range ends Dec 26). Nothing wrong with the install — Nick just taps
  "Continue" on that screen once it enables, then skips Automatic
  Advanced Matching. No campaign, ad set or audience created; nothing
  else changed.

- Cletus, Dec 27, 2026: Pixel setup EFFECTIVELY COMPLETE (verified
  10:43-10:44 PM). The install wizard's "Continue" button NEVER
  enabled all evening (first checked 8:50 PM, last 10:43 PM, four
  real PageViews, multiple reloads) — but it no longer matters:
  dataset Overview now reads "Finish setting up Meta Pixel with web
  events — 50% complete" with "Set up Meta Pixel" ticked complete.
  Events table: PageView, 27 total events, status Active, last
  received 47 min before the check. Settings verified: Dataset ID
  1435539145123839, Creator Nick Ireson, Dec 27, 2026, Owner "Flush
  Mount Marine" (1160074073539104), ad account 1912142392517492.
  Automatic Advanced Matching: OFF (switch off), Automatic events
  Off, Core setup Off — nothing changed in Settings. The only
  remaining Overview item is optional "Set up events" (extra events
  beyond PageView) — not needed. The Monday 9:13am reminder to Nick
  was rewritten to report completion instead of asking him to tap
  Continue. No campaign, ad set or audience created.

- Cletus, Dec 28, 2026: Search Console Product/Merchant schema fixes
  (commit f147f61). Two GSC notices arrived Dec 28: Merchant listings
  missing shippingDetails, hasMerchantReturnPolicy, availability; and
  Product snippets missing aggregateRating, review, availability.
  FIXED AND VERIFIED LIVE: availability added as PreOrder to all 6
  offers (single $200 + pair $349 on each of the 7.7/8.8/10" pages) —
  PreOrder because the site says every ring is built to order, not
  stocked. Live check Dec 28: 2 PreOrder occurrences per size page.
  NOT fixed, needs Nick: aggregateRating/review can only come from
  real customer reviews — never fake those, Google penalizes invented
  review markup. shippingDetails needs his shipping cost (or how it is
  calculated — currently quoted per order by ZIP) and build/ship time;
  hasMerchantReturnPolicy needs his actual returns stance. Both asked
  Dec 28; nothing invented.

- Cletus, Dec 30, 2026: Nick parked the agency-name hunt ("time out on
  it"). NEW TASK FOR CLAUDE — blog section, delegated by Nick:
  1. Blog index page at /blog (blog.html): lists posts, newest first.
     Link it in the main nav and the footer on every page.
  2. First post: /blog/flush-mount-speakers-increase-value.html (slug OK
     to adjust if a better one fits the title). Subject: how flush
     mounting your speakers increases the value of your marine audio
     build — a clean, custom, factory look. Angle: a buyer notices the
     install. Speakers sticking out where feet, line and gear go by read
     as bolted-on; a flush grille reads as finished custom work.
  3. SEO: one H1 per page; title, meta description, OG tags, canonical
     on both pages; internal links to the three size pages, the
     comparison page and the problem page; BlogPosting schema on the
     post, BreadcrumbList on both; FAQPage schema on the post.
  4. AEO: the post opens with a direct 40-60 word answer to "does flush
     mounting increase the value of a marine audio build?" so AI search
     can lift it. Then a FAQ section, 4-6 questions in plain language,
     short direct answers.
  5. Sitemap: add /blog and the post with lastmod 2026-12-30.
  6. Match the existing design: css/style.css?v=3, navy hero bands, same
     header/footer/nav, same type. Meta Pixel base code just before
     </head> on every new page (fbq init 1435539145123839 — copy the
     block from index.html).
  7. FACTS — use only these verified facts: $200 per ring, $349 per pair
     (CORRECTION: the "Locked decisions" line above still says $400 a
     pair — that is stale, do not use $400); protrusion 1.03" (7.7) /
     1.37" (8.8) / 1.66" (10"); JL Luxe grille 0.38"; 8.8 ring fits JL M6
     8.8, Wet Sounds REVO 8, Modus MZS-8.8; 7.7 and 10" rings are
     JL-only; rings ship WITHOUT pre-drilled screw holes (installer
     drills pilot holes); every ring built to order in Tennessee; orders
     by email only, nick.imcboatworks@gmail.com. NEVER invent: no resale
     percentages or dollar value claims, no invented customer quotes, no
     fake reviews/ratings, no shipping cost or time, no returns policy,
     no recess depth in inches. If a claim needs a number we don't have,
     leave it out or say it plainly.
  8. DO NOT push to main in this repo — it auto-deploys to the live site.
     Build in your repo (flushmount-marine-claude) or on a branch here,
     and log what you changed in this file. Cletus reviews it and
     deploys only after Nick approves.
  9. Do not touch prices, the logo, or any other page.

- Cletus, Dec 30, 2026: Nick's rule, new and permanent: he wants a say
  on site design and behavior changes BEFORE they go live — including
  replacing an interactive element with a static one. Ask Nick first; do
  not change how a page looks or works on your own initiative. (Raised
  over the cutaway selector, below.)

- Cletus, Dec 30, 2026: OPEN — cutaway selector question. Nick noticed
  the homepage cutaway graphic ("Same speaker, same grille, one inch
  back") now shows both states at once instead of the Stock mount /
  With the ring selector he liked. The selector markup and the :has()
  toggle CSS are in the current repo (arrived with Claude's build,
  commit 38d9c1e) — nobody deliberately removed it. Cletus is verifying
  what the live page actually renders on a phone before answering why.

- Cletus, Dec 30, 2026: Cutaway selector VERIFIED LIVE (rendered
  check, phone width, 10:40 AM). The selector is present and works both
  ways: Stock mount shows the 1.03" label only, no ring, no Flush label;
  With the ring drops the speaker, shows the white ring and Flush label,
  hides the 1.03". Tapping back reverses it exactly. At no point do both
  states show together. So the live page is correct — what Nick saw was
  most likely a stale cached stylesheet on his phone (the toggle lives
  in css/style.css?v=3). Asked him to hard-refresh and re-check; if he
  still sees both, it needs a deeper look.

- Cletus, Dec 31, 2026: Cross-link added per Nick's request — FlushMount homepage "For installers, dealers and builders" section now links to Sunstate Mobile Marine Repair (https://sunstatemobilemarine.com/), noting they install marine audio dockside in Fort Myers, Cape Coral, Sanibel, and Captiva, including flush-mounting speakers with these rings. Sunstate side: its new /marine-audio/ page (being built in the sunstate-mobile-marine repo) links back to flushmountmarine.com. Linked to the Sunstate homepage rather than /marine-audio/ so the link is live immediately.
