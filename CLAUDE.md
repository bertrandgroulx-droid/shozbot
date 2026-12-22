# shozbot.com — the studio site

Read this first. It is the map for every future session in this repo.

## What this is

The **Shozbot** studio homepage, and the front door for every app Bertrand
makes. Plain HTML and CSS — no framework, no build step. Open `index.html` in
a browser and what you see is what ships.

Brand tagline: **Handmade apps for curious minds**.

**Second line, for the slots the tagline does not fit: "Made out of curiosity."**
(2026-10-06.) A sign-off, a comment reply, a sticker — never a replacement. The
tagline stays the tagline: it is on the site, the banners and the LinkedIn page,
and a tagline's strength is repetition.

It earns its place by being a pun that is true both ways — the apps were made
because Bertrand was curious, and they were made for curious people.
**"Be Curious" was the first candidate and was dropped**: it is a corporate
value at a dozen large companies and the slogan of half the science museums in
the world, and it *instructs* the reader where the tagline *flatters* them.
"For curious minds" tells someone they already are one; "be curious" implies
they are not yet. Any future second line has to clear that bar.

The mascot is a photograph of a real handmade robot — wood-block body, wire
limbs, resin hands and feet, purple-and-white mohawk. Its physical, slightly
wonky quality is the whole point of the brand. **Never redraw, filter or
stylise the photo.** The drawn icons in `assets/icons/` are a separate thing:
they exist only because the photo turns to mush at 16 pixels.

## Who this is for

Bertrand owns this and is not a programmer. Explain things in plain language,
one step at a time, and never ask him to edit code or config. When you need
him, stop and say so in a numbered list.

## URLs

`shozbot.com` is a Vercel project serving this repo. Every app keeps living in
its own repo with its own deploys; `vercel.json` rewrites map studio URLs onto
wherever each app actually is.

| Path on shozbot.com | Actually served from | Rewrite in place? |
|---|---|---|
| `/` | this repo | — |
| `/statterbrain/` | `statterbrain.vercel.app` | yes |
| `/better-weather/` | `bertrandgroulx-droid.github.io/better-weather` | yes |
| `/mogo/` | `…github.io/mogo` | yes |
| `/word-square/` | `…github.io/word-square` | yes |
| `/word-ninja/` | `…github.io/word-ninja` | yes |
| `/letter-drop/` | `…github.io/letter_drop` (note the underscore) | yes |
| `/fauxcabulary/` | `…github.io/fauxcabulary` | yes |
| `/acronumbskull/` | `…github.io/acronumbskull` | yes |
| `/would-you-rather/` | `…github.io/would-you-rather` | yes |
| `/puzzling/` and `/puzzling/<game>/` | `…github.io/puzzling-collection` — one rewrite for the whole repo | yes |
| `/real-estate-poc-seattle/` | `home-valuation-site.vercel.app/` (Vercel project in team shozbot; prefix stripped) | yes |
| `/calgary-property-assessment-explainer/` (+ `guide`) | `home-valuation-site.vercel.app/calgary/` (prefix swapped for `/calgary`) | yes |

`/<app>` without the trailing slash redirects to `/<app>/`, so relative links
inside each app resolve correctly.

**The two home-valuation apps (added 2026-12-03)** sit on the Technical shelf
beside Statterbrain (cards added later the same day, Calgary first, one per
row) and are hidden from search engines (their own site sends
`X-Robots-Tag: noindex`). Their
pages fetch data from paths under their own shozbot.com prefix, and send
visitors of the old `home-valuation-site.vercel.app` addresses across with the
same hostname-guarded redirect the other apps use. Their source is the private
`home-valuation` and `home-valuation-site` repos.

**This file is not on the public site** (`.vercelignore`, Bertrand's ask 2026-12-03): it lived at shozbot.com/CLAUDE.md until then. Keep it listed there.

**Property apps: what changed (news from the home-valuation project).** The
Seattle and Calgary apps are built in a separate Claude project, which adds a
line here after each change that reaches the live site, newest first. Read it
before touching their rewrites or homepage cards. The full detail is in the
commit history of `home-valuation-site`.

- 2026-12-16: Calgary full app shows "How the 8 were chosen" right under the
  comparables map, and the comparables list pop-up carries it too (full app and
  guide). Nothing changed on shozbot.com itself.
- 2026-12-15: Calgary guide has property tax as its own step 3, between
  "Select a property" and the walkthrough, now called "Explain assessment"
  (step 4); Compare two is step 5. Nothing changed on shozbot.com itself.
- 2026-12-14: Calgary guide shows the written tax explanation under its tax
  bars, as the full app does. Nothing changed on shozbot.com itself.
- 2026-12-14: Calgary tax section has a "Calgary Tax Changes Explained" button
  opening a one-page PDF (calgary-tax-changes-explained.pdf, served beside the
  page). Nothing changed on shozbot.com itself.
- 2026-12-14: Calgary tax bars gain a third bar: 2027 tax if the property's
  value drops 2.5%, as the City expects for the typical house. Nothing changed
  on shozbot.com itself.
- 2026-12-14: Calgary 2027 tax explanation rewritten to start from the
  City's 12.9% and say plainly who pays more or less than that. Nothing
  changed on shozbot.com itself.
- 2026-12-14: Calgary property details page always shows the tax
  explanation under the tax bars (no longer behind an (i)). Nothing changed on
  shozbot.com itself.
- 2026-12-14: Calgary property details page and guide show how the property
  tax splits between the City and the provincial school tax, 2026 and 2027
  (2027 school part marked as an estimate). Nothing changed on shozbot.com itself.
- 2026-12-14: Calgary property details page and the guide's property heading
  show the property tax (2026, and 2027 if the value stays the same). Nothing
  changed on shozbot.com itself.
- 2026-12-14: Calgary page shows an estimated 2027 property tax for each
  property if its City value stayed the same (list column, download, map
  hover, notes), from the City's approved 2027 budget. Nothing changed on
  shozbot.com itself.
- 2026-12-11: Calgary property list sorts by clicking column headings, has a
  Community column and appeal columns on every list; the map's hover card names
  any appeal and a "Clear map selection" button sits top right. Nothing changed
  on shozbot.com itself.
- 2026-12-11: Calgary property list shows appeal details (result, original and
  after-appeal values) when "Appealed properties only" is ticked, and has a
  "Download this list" button. Nothing changed on shozbot.com itself.
- 2026-12-11: Calgary map draws every property dot the same size (the test
  properties used to look slightly bigger). Nothing changed on shozbot.com itself.
- 2026-12-11: Seattle map now matches Calgary's: scroll or pinch to zoom,
  "Zoom to a box", dots grow with zoom, faster hover. No change to its address
  or data files.
- 2026-12-11: Calgary page notes properties whose 2026 City value was appealed
  (from the City's open appeal list) and its map has an "Appealed properties
  only" tick. Nothing changed on shozbot.com itself.
- 2026-12-03: Calgary map works more like Google Maps: scroll or pinch to zoom,
  drag anywhere to move, a clearer "Zoom to a box", dots that grow as you zoom.
  Nothing changed on shozbot.com itself.
- 2026-12-03: The Winnipeg version is retired for good, at Bertrand's request.
  It was taken off `home-valuation-site` (`/winnipeg` now returns "not valid")
  and its data deleted. Never add a Winnipeg app, card, rewrite or link here.
- 2026-12-03: Both apps moved under shozbot.com (`/real-estate-poc-seattle/`
  and `/calgary-property-assessment-explainer/`); share links point here and
  old vercel.app links forward. Both have a first-visit "How would you like to
  start?" choice (Guide or Full app; `?fresh=1` shows it again).

**Bridge rewrites `/calgary/{allhomes.json,homes/*,cityavg/*}` and `/kc/*`**
(2026-12-03): the pages as first served under shozbot still fetch their data
from those root paths. Once both pages fetch from their own prefix, these can
go — check the live pages' fetch paths first.

**A rewrite is a shop window, not a copy.** Vercel fetches each app from
GitHub Pages on every request and serves it under shozbot.com. Two consequences
people get wrong:

- **The old `github.io` addresses still work and still matter.** They are not
  legacy links kept alive out of politeness — they are where the files
  actually are. If Pages stopped serving one, `shozbot.com/<app>/` would break
  with it.
- **The old addresses now redirect** (added 2026-09-22). Each app's `<head>`
  carries a canonical link to its shozbot.com address plus a small script that
  sends github.io visitors across. Done because saved data is per-address:
  scores, streaks and recent cities live against whichever address they were
  made on, so straddling both quietly splits a player's progress in two — and
  Phase 4b's streaks would make that worse.

**The hostname test in that script is load-bearing.** The file served at
`shozbot.com/<app>/` *is* the github.io file, so without
`if (location.hostname !== "bertrandgroulx-droid.github.io") return;` the
redirect fires at shozbot.com too and loops the browser for ever. Do not
"simplify" it away. The canonical link is unconditional, which is correct —
it names the same target from either address.

**Letter Drop is the exception to watch.** Its `index.html` is generated by
`tools/build_single.py` from `dev.html`, so the edit goes in `dev.html` and the
build is re-run; editing the built file alone gets undone by the next build.
Its studio path is also `letter-drop` while the repo is `letter_drop`.

Verified before pushing: a unit test of the guard across six hostnames
(github.io redirects and carries query and hash; shozbot.com, www, the
vercel.app address, localhost and an empty hostname all do not), plus each
app's own browser smoke test — Better Weather, Word Square, Word Ninja and
Letter Drop's 51 tests all pass with the change in. Word Ninja failed once on
a timing assertion (`remaining <= 90.01`) and passed on re-run both with and
without the change, so that is a flaky test rather than a regression.

**Statterbrain moved on 2026-09-22 and is the one rewrite that works
differently.** The seven github.io apps are served from a folder named after
the app, so their rewrites keep the prefix: `/mogo/x` → `…github.io/mogo/x`.
Statterbrain has a Vercel project all of its own, serving the app from the root
of that deployment, so its rewrite **strips** the prefix: `/statterbrain/x` →
`statterbrain.vercel.app/x`. What puts the prefix back into the page is Vite's
`base` (below), not the rewrite.

Because of that `base`, the built `index.html` asks for
`/statterbrain/assets/…`, which does not exist at the root of Statterbrain's own
deployment. Two things keep the old `statterbrain.vercel.app` link alive
anyway: the same canonical-plus-guarded-redirect pair the other apps carry
(hostname `statterbrain.vercel.app` this time), and a `vercel.json` in the
Statterbrain repo rewriting `/statterbrain/:path*` back to `/:path*`, which
makes the app resolve there for anyone whose browser does not run the script.

## Layout of this repo

```
index.html          the homepage
404.html            the robot, a dry line, a way home
site.css            all of the site's styling; design tokens live at the top
vercel.json         rewrites and redirects for every app
site.webmanifest    installable-to-home-screen metadata
sitemap.xml         robots.txt
assets/
  photos/                   the photographs exactly as Bertrand sent them
  robot.png / .webp         cut out of the photo, 766×900
  robot-small.png / .webp   160px wide, for the footer
  robot-three-eyes*         the second robot — he is the 404 page
  social/                   square opaque icons for LinkedIn (1200/400/300),
                            plus the five banners
  social/carousels/         one PDF per app for the weekly LinkedIn posts, and
                            under <app>/ the phone screenshots each was built from
  og.png                    1200×630 share preview
  favicon.svg .ico, apple-touch-icon.png, icon-192.png, icon-512.png
  icons/                    the three browser-icon candidates as SVG
  apps/                     each app's own icon, copied from its repo
  fonts/jetbrains-mono-latin.woff2  the wordmark face, self-hosted, variable
  fonts/karla-latin.woff2           the tagline face, self-hosted, variable
kit/                shared studio kit — see below
preview/            decision pages for Bertrand; noindex, not linked from the site
tools/make-icons.py  rebuilds the whole favicon set from one candidate SVG
tools/make-social.py rebuilds the share image and the LinkedIn icons
tools/make-banner.py rebuilds all five banners
tools/make-carousel.py builds a LinkedIn carousel PDF for one app from phone screenshots
tools/fonts/         static JetBrains Mono, used only for drawing the share image
```

## Brand

Set in `site.css` under `:root`, sampled from the robot itself:

| Token | Value | Where it came from |
|---|---|---|
| `--mohawk` | `#6c4fa3` | the mohawk, deepened so it passes AA on paper |
| `--mohawk-deep` | `#4a3372` | badge text |
| `--mohawk-soft` | `#efe9f7` | badge background |
| `--wood` / `--wood-light` | `#8a7457` / `#c8a87a` | the head and body blocks |
| `--resin-orange/yellow/blue/red` | `#f08a18` `#ffd23f` `#2d54cd` `#8b1d1e` | hands, feet, chest stripe |
| `--paper` / `--ink` | `#f4f5f7` / `#1a1b1e` | page and text — **cool neutral since 2026-10-11**, see below |

The mascot photographs live in `assets/photos/`. The cut-outs in `assets/` were
made from them with `rembg` (the `isnet-general-use` model, alpha matting on),
which is what kept the mohawk fibres and the wire limbs intact. If a photo is
ever replaced, cut the new one the same way rather than by hand.

There is a **second robot** — blue-and-white chevron body, teal-and-red mohawk,
three brass sockets for eyes. He is the 404 page: a different robot makes
"This page wandered off" land better than the mascot does.

One thing to know if his cut-out is ever regenerated: both rembg models leave a
faint ghost of the white door frame behind his head, above the head's top edge
and to the right of the mohawk. It is low-alpha, so it reads as a pale smear
rather than an obvious rectangle, and it is easy to miss. The fix was to clear
the alpha right of the mohawk's own solid edge for every row above the head.

Purple and the robot carry the design; the resin colours are accents only.
There is a dark-mode block right below the light tokens — change a colour in
both places.

**The page went cool and neutral on 2026-10-11.** It launched on a warm
off-white (`#faf7f2`) with text, grey and hairlines all warmed to match, sampled
to sit with the robot's wood. Bertrand's verdict after three weeks: "too taupe
and yellow", "feels old". Four options were put on the real homepage with a
switcher (`preview/palette.html`, still there): as it was, plain white, neutral
off-white, and cool light grey. He chose **cool light grey**: page `#f4f5f7`,
cards white, ink `#1a1b1e`, muted `#656a73`, hairlines `#e2e4e9`, shadows tinted
cool. Plain white was passed over because the white cards vanished into it. The
same values went into `make-social.py`, `make-banner.py` and `make-carousel.py`,
and the share image and all five banners were regenerated; the posted Better
Weather deck was left as it is, and the next deck picks the new values up.
Dark mode was already neutral and did not change. `--wood` and `--wood-light`
are no longer used anywhere on the site; they stay as tokens for the record.

Wordmark: **JetBrains Mono Bold, lowercase `shozbot`** — Bertrand's pick
(option B1), tracked at `letter-spacing: -0.02em` (his pick K2). Casing is set
in exactly one place, `.wordmark { text-transform }` in `site.css`, and the
tracking sits right beside it. `kit/kit.css` repeats the same tracking for the
bar at the top of every app — change both together.

A monospaced face gives every pair the same gap, so `zb` gets the room `ot`
needs. Bertrand knows, and has parked it: a custom wordmark with the pairs
drawn or hand-kerned properly is a later job, not a bug to fix now.

Tagline: **Karla Medium**, via `--font-tagline`. It is deliberately the one
line on the site that is not mono — the mono reads as software, the tagline
should read as a person. Do not fold it back into `--font-display`.

`preview/brand.html` still shows the first-round candidates.

Browser icon: **`assets/icons/studio-robot.svg`** — the drawn robot that used
to be Statterbrain's favicon. Bertrand moved it to the studio: it is the
Shozbot mark now, and Statterbrain gets a new icon of its own later, built
around a brain. Until that happens the Statterbrain card on the homepage shows
this same robot, so the card and the browser tab match each other; that
resolves itself when the new Statterbrain icon lands.

The three drawn candidates from the first round are still in `assets/icons/`
in case they are ever wanted. To switch the whole set to any of them:

```
python3 tools/make-icons.py option-2-monogram
```

That rewrites `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`,
`icon-192.png` and `icon-512.png` in one go. It needs `pillow` and `cairosvg`.

## The shared studio kit

`kit/kit.css` and `kit/kit.js` put a slim dark bar at the top of every app with
`← shozbot` linking home. One line goes into each app:

```html
<script src="https://shozbot.com/kit/kit.js" defer></script>
```

**All nine apps load it** (2026-09-22) — the eight github.io ones and
Statterbrain. It does two jobs: the link home, and GoatCounter. Both therefore
change in one file rather than eight. Since the byline replaced the bar, seven
apps take their credit from `data-by` and Statterbrain loads the kit purely to
be counted (`data-no-bar`).

Options on the tag: `data-app="Word Ninja"` names the app on the right of the
bar; `data-hide-standalone` hides the bar when running from a phone home
screen; `data-no-bar` counts without a bar; `data-no-count` is the reverse.
Everything is namespaced `shozkit-`, the script is safe to include twice, and
the CSS is fetched from shozbot.com.

**Nothing carries `data-hide-standalone` any more** (2026-09-22). It existed
because the bar cost 30px of a phone screen; every app has since moved to the
byline, which has nothing worth hiding. The option is still in `kit.js` for a
future app that wants a bar.

### The byline — `data-by`, which replaced the bar everywhere

**No app has the bar now** (2026-09-22). Instead the words **by shozbot** sit
just after whatever `data-by`'s selector matches — the app's own name or
tagline — clickable, going to the studio. It borrows a line the app already
draws, so where it runs on after a name it costs no height at all;
`data-by-block` puts it on its own line, which costs about 30px.

| App | Where its credit hangs |
|---|---|
| Better Weather | `.brand .name`, centred under the app name |
| Word Ninja | `.brand .name`, centred under the app name |
| Letter Drop | `.bar h1`, centred under the title |
| Word Square | `.meta .puz` — **not** under its name; see below |
| Mogo, Fauxcabulary, Acronumbskull, Would You Rather | `data-by-block` under the tagline |
| Statterbrain | written into the app, not injected; see below |

**Better Weather and Word Ninja show their names again.** Both hid them below
420px and 400px to make room. A two-column grid puts the app's emoji beside a
stacked name-over-credit, and neither top row got any taller: their heights
were already set by the search box and the buttons, so two small lines dropped
into space that was always there. Keeping Better Weather's sun costs its search
box 33px on a small iPhone — dropping `.brand .logo` gets that back if it ever
matters more.

**Word Square is deliberately different.** Its own stylesheet says "Two
segmented controls need the room; the wordmark is the first to go", and on a
phone the wordmark is already gone. Bringing it back pushed the `?` off a
375px screen. So its credit rides the `.meta` row beside the puzzle date
instead, with `margin-right: auto` on it to keep the timer at the far end.

**Statterbrain writes its own, and loads the kit with `data-no-bar`.** Its
sidebar unmounts whole when collapsed, so a node the kit had inserted would go
with it and never come back. The credit is JSX in `src/components/Sidebar.tsx`
with `.studio-credit` in `src/index.css`, at the foot of the sidebar so it is
on every page. Per Bertrand: a desktop app may be **more brazen in size and
positioning**, so it is 12px and plainly legible rather than the phone apps'
whisper. The kit still counts the visit.

Measured across all eight at iPhone SE, iPhone 14 and Pixel 7 sizes: every one
shows the credit, none shows a bar, nothing is clipped, nothing scrolls
sideways, and a tap reaches shozbot.com. Height cost is zero everywhere except
Fauxcabulary and Acronumbskull, which gain about 30px on pages that already
scroll.

Three things about it not to undo:

- **It is never hidden when installed.** The bar was, because it was lost
  playing area. A credit line has nothing worth hiding, so `data-by` ignores
  `data-hide-standalone` entirely.
- **The hit area is twice the height of the words.** They are about 16px tall,
  small for a thumb, so the link carries padding with a matching negative
  margin — vertical padding on an inline box is not added to the line height,
  so the layout does not move. That only holds where nothing sits within 10px
  above or below, which is why the **block** form gives the space back
  honestly: Mogo's "Surprise me with a country" button sits 8px under its
  tagline and the padded link reached into it and would have swallowed taps.
- **A real underline, not a bottom border.** The border was drawn across the
  padding as well and came out 6px wider than the words.

If the selector matches nothing the kit says nothing, rather than dropping a
stray credit somewhere unintended — so an app that renames its title element
loses its credit quietly instead of putting it in the wrong place.

**The trade, stated plainly.** The bar said "← shozbot" and nobody had to work
out what it was. A small grey credit is quieter and someone has to notice it.
That is the cost of the 30px; Bertrand knows and chose it.

**Statterbrain is allowed to be louder.** Bertrand's instruction, 2026-09-22:
it is a desktop app, so its credit "can be more brazen in its size and
positioning". Don't shrink it to match the phone apps. The phone apps'
restraint is a phone constraint, not a house style.

**Every option hides the bar and only the bar.** `data-hide-standalone` used to
`return` out of the whole script, which quietly stopped the visit being counted
as well — an app used mostly from a home screen would have looked unused.
Caught by a test that fakes `display-mode: standalone` and asserts the bar is
gone *and* the GoatCounter tag is still there. Keep that shape: decide about the
bar, then count regardless.

### The daily-puzzle kit — `kit/daily.js`, carried as a copy by five games

Added 2026-10-12, Bertrand's call: **Letter Drop, Fauxcabulary and Acronumbskull
got a daily puzzle, and all five daily games (those three plus Word Square and
Word Ninja, which already had one) present it the way the Puzzling games do.**
Would You Rather is the one game left out, deliberately: it has no answer and
no score, so a daily question is not a challenge.

**What "the way Puzzling does it" means**, and what every one of the five now
does: opens straight into today's puzzle, or today's results if already played;
a line under the name reading **Daily No. 285 · Mon, Oct 12** with **Past
puzzles** and **Random puzzles** beside it (on a random puzzle: **Today's
puzzle** and **Past puzzles**); one puzzle per day, the same for everyone,
numbered by the day of the year, at the game's default settings — other sizes,
levels and speeds are Random puzzles; results in one order — score large,
verdict, streak (`4 days in a row`, only from 2), the saved line, the game's own
recap, then **Play random puzzles · Share · Past puzzles · Play it again**;
the **first finished score is kept** and replays never overwrite it; a share
text of the shape `Fauxcabulary No. 285 · Oct 12` / `7/10 🟩🟩⬜…` / the
address; Past puzzles listing the previous 100 days with the kept score; URL
state `?daily=YYYY-MM-DD`, `?past`, `?practice`. Each game keeps its own look —
the consistency is flow and vocabulary, not skin.

**The logic lives in one file, `kit/daily.js`**, with no DOM and no styling:
day numbering, a seed per day, first-score-kept records, the streak, the
standard wording, the share text. Node tests in `kit/test/`. **Each game
carries its own byte-identical copy** (`shozbot-daily.js`; Letter Drop's in
`src/` and inlined by its build) so a game works with shozbot.com down and its
tests run offline — the same reasoning as Puzzling's per-game shell. Change the
canonical copy, then copy it into all five; the copies must stay identical
(`cmp` them). The storage shape, `<game>:daily:<iso>` → `{score, max, results,
recap, at}`, is the one the Puzzling collection page reads for "Played today",
so a studio-wide "played today" marker is possible later.

Per-game decisions worth knowing before touching any of them:

- **Fauxcabulary and Acronumbskull** draw the day's ten from all three levels
  mixed, keep their own six-tier rank line as the verdict (the kit's generic
  verdict is unused), and keep per-level bests for Random puzzles. They differ
  in one place: Acronumbskull's rules are a How to play panel reached from a
  link in the daily line that opens once on a first visit; Fauxcabulary's stay
  in a fold-out box under the cards. Acronumbskull ranks its deck by a hash so
  that adding a word to the bank only changes the days that word wins; in
  Fauxcabulary adding or removing a word changes every day's deck from that
  deploy on. Both repos' old test suites had been broken since the
  2026-09-22 redirect (they grabbed the first inline script, now the redirect)
  and were repaired in the same pass.
- **Letter Drop** scores out of the deal's own ceiling (`15 / 18`), draws the
  day's word from the Tricky pool, saves the day only when the run is closed
  (won, gave up, struck out, or a perfect run revealed — a dead end is not
  closed, because undo is the designed way out), disables undo once saved,
  treats a hinted daily as practice (not saved, not shared), hides the level
  slider during the daily, and uses pushState so the back button works between
  a past day, the list and today. Rebuilding its word list reshuffles every
  day's word: it has no written schedule.
- **Word Square**'s daily is 4×4 Easy; the other three settings are Random
  puzzles. Score = tray letters placed without a hint (`9 / 10` after one
  hint). The bank is shuffled once per year from a seed and the day number
  walks it, so no grid repeats inside 200 days. The old `ws-streak` and every
  finished old daily were migrated into kit records — a finished 4×4 Easy with
  its full score, other sizes as "Solved" without one. Today's grid changed on
  deploy day.
  **The finished grid is shown before the score** (Bertrand, the same day): a
  solve leaves the square on screen with a **See your score** button where
  Hint, Shuffle and Clear were; the results carry **See the grid** beside Play
  it again; and a played day reopens on the grid it was played on, not the
  results. The record carries the finished grid (`recap.cells`) since
  2026-10-12, so a past day comes back whatever the draw does later; a day
  migrated from the old game is rebuilt from its `recap.words` (an order of n
  words whose columns are all words too); a day with neither, solved at
  another size before scores were kept, goes straight to the results with
  See the grid hidden. Found by Bertrand the same day: a past day showed its
  score, and See the grid showed an empty square.
  Word Square alone does this, because the finished square is the satisfying
  thing there in a way a list of ten words is not.
- **Word Ninja**'s daily is Slow; Fast is a random choice. `max` is null, so
  the share reads `Score 229`. The verdict is the end reason ("The clock ran
  out."). Old `wn-daily:slow:*` records were migrated (every one found); fast
  dailies folded into the Fast random best. Today's letters changed on deploy
  day because the seed changed.

**What the kit should do next**, raised by every worker and not yet done — do
these together and recopy all five: `shareText` should join a multi-line grid
with a newline (two games strip the space it adds); `savedLine` for practice
says "Random puzzle scores are not saved", untrue for the four games that keep
a random best (each writes around it); `verdict` for `max === null` is a saved
line, not a verdict; `share` has no textarea fallback; `label` should offer the
bold day number as HTML; `create` should accept `location`/`navigator` like it
accepts `storage`/`now`, for tests; a `remove(key)`; an optional `at` on
`save` for migrations; and the header should say that `recap` is the game's own
and that a game wanting stable history should write a schedule as Puzzling
does.

### The share icon on every phone app (2026-10-19)

Bertrand's ask, after Better Weather got one in another chat: every phone app
carries the same small share icon — Better Weather's upload-arrow glyph, an
18px drawing in a 34×34 round hit area, muted at rest. A tap opens the share
sheet on a phone (`navigator.share({ title, url })`), copies the link with a
"Link copied" toast on a laptop, or shows the link itself in the toast where
neither exists. The address is always built from the page's canonical link,
never `location.href`, because the same file is served from github.io and
saved progress lives per address.

**The link is a deep link only for a specific day's puzzle** (Bertrand's rule,
which removed the need for random-puzzle seeds): a daily game showing a day's
puzzle, in play or on its results, shares `?daily=YYYY-MM-DD` with the title
"<Game> · Daily No. N"; a random puzzle, the Past puzzles list and anything
else share the plain address. Letter Drop keeps its existing `?word=` for a
random puzzle since it costs nothing. Mogo shares `?country=<ISO code>` when a
country is on screen — the code is decoded from the flag emoji, since the data
has no code field — and opening such a link shows that country, then clears
the query from the address so a later spin is not undone by a reload. Would
You Rather shares its plain address and still stores nothing.

**Placement: left of How to play**, Bertrand's choice. Letter Drop (the button
row), Word Square and Word Ninja (the `?` top right, same size and centre),
Acronumbskull (the How to play link in the daily line). Fauxcabulary had its
rules in a fold-out under the cards with no header link; its rules moved into
a dialog like Acronumbskull's, reached from a How to play link in the daily
line, with the icon left of it — so the two siblings now match, except that
Acronumbskull opens its rules once on a first visit and Fauxcabulary does not.
Mogo and Would You Rather have no help button, so the icon sits at the right
end of the title row. Word Square's top bar has no room below 365px wide, so
there the same button moves to the end of the Past puzzles row. Each game's
results screen keeps its own Share button for the score text; this is a second,
different share.

The eight Puzzling games got a note with the same rules; their shell can do it
once for all eight. Better Weather's button was built in the other chat that
now edits that app; this checkout of it is behind.

### What the kit had to learn about the apps

Three things that were wrong in the first cut and only showed up by rendering it
against real apps, so don't undo them:

- **Every app's `<body>` is a column flex container, and four of them centre
  their items.** That shrink-wrapped the bar to the width of its own text and
  floated it mid-screen. `align-self: stretch`, `flex: 0 0 auto` and
  `grid-column: 1 / -1` on `.shozkit-bar` are what make it a bar.
- **Apps pad their own body**, so the bar sat inside that padding with a strip
  of app background above it. `insert()` measures the body's padding and pulls
  the bar back out with negative margins.
- **A column flex body puts its gap between every pair of children, and the bar
  arrived carrying one.** Better Weather's 18px gap made a 38px bar cost 56, and
  that is what pushed its tab strip half off an iPhone 14. `insert()` now
  cancels the row gap with a matching negative bottom margin, so **the bar costs
  an app its own height and nothing more**. Only for a column — a row flex
  container's gap between items is the *column* gap, and cancelling its row gap
  would take back space the bar never took.

**The bar is 30px on screens up to 640px wide and 38px above that** (the media
query in `kit.css`). Several apps are built to fill exactly one phone screen
with nothing spare, so those 8px matter there; on a desktop the bar has room to
be comfortable. It does make the back link a slightly smaller tap target on a
phone, which is the accepted trade.

**`--shozkit-height` is the contract for anything that sizes itself to the
viewport.** The bar is in the normal flow, so it pushes ordinary content down —
but two kinds of rule ignore it and end up wrong: anything positioned `fixed`
or `absolute` stays put and sits underneath, and anything measured in `vh`
claims the whole viewport and overflows by the height of the bar. Both read the
variable, with a `0px` fallback that keeps them correct when the kit is absent:
`top: calc(10px + var(--shozkit-height, 0px))` for a pinned control,
`height: calc(100% - var(--shozkit-height, 0px))` for a full-height shell.
Statterbrain's `#root` is the live user — its `.app` shell was `height: 100vh`
and would have overflowed. Mogo's sound toggle was the first user and was
deleted hours later. **It is declared in `kit.css`, not measured in
JavaScript** — the stylesheet loads async, so measuring the bar on insert reads
its unstyled height and publishes roughly half the real number.

Word Square's help modal backdrop sits under the bar rather than over it. That
is deliberate: the way back out stays reachable.

### What the bar costs each app (measured 2026-09-22, phone widths)

Rendered at iPhone SE, iPhone 14 and Pixel 7 sizes, in each app's actual playing
state rather than its opening screen — several of them sit behind a first-visit
overlay that has to be dismissed first or the measurement is of the overlay.

**Only Better Weather was hurt.** It is the one app with a fixed-height element
that cannot give way (`#hourly` 172px and `#daily` 196px), so the bar pushed its
Weather/Map tab strip off the bottom: 27px over on an iPhone 14 where it used to
fit exactly. Fixed by the gap cancellation and the 30px phone bar above, plus
two changes in the app — its own `body { gap }` went 18px → 12px (four gaps down
the page, so every pixel there counts four times), and its kit tag gained
`data-hide-standalone`. Dropping the always-on Alerts line from the summary card
the same day gave back another 24px. Every size from an iPhone 13 mini up then
fit with the bar in and the tabs whole.

**It has since moved to the byline and has no bar at all.** `body { gap }` is
left at 12px even so: the trim was made for the bar, and putting 18px back
changes nothing anywhere except making an iPhone SE 12px worse.

**Mogo, Word Square, Word Ninja, Letter Drop, Fauxcabulary and Acronumbskull all
take the bar with zero overflow** at every size tested, because their layouts
flex rather than fix. Word Ninja is worth remembering as the one with
`overflow: hidden` on its body — it cannot scroll, so anything that overflowed
there would be silently clipped rather than reachable. It isn't, but that is the
app to re-check first after any kit change.

**Better Weather still does not fit an iPhone SE**, and never did: 120px over
with no bar at all, against 142px with it. That is the app's own layout, not the
bar, and fixing it means making the two forecast strips shrink on short screens.
Not done; Bertrand knows.

### Would You Rather, added 2026-09-22

The ninth app, and the first added after the studio existed, so it is the
worked example of what joining takes. It is a single self-contained
`index.html` with no build step, deployed to GitHub Pages by its own
`.github/workflows/pages.yml`, and its card sits on the **Games** shelf.

That shelf used to be called **Word games**, and it was renamed because Would
You Rather is not about words at all. Five of the six still are; if that ever
reads wrong, the heading is one line in `index.html`.

What it took, which is the checklist for the tenth: the canonical link and the
guarded redirect in the app's `<head>`, the kit tag with
`data-by="header .tagline" data-by-block`, a redirect and two rewrites in
`vercel.json`, a card on the homepage, a line in `sitemap.xml`, and its icon
copied to `assets/apps/` at 192px to match the other PNGs.

**Its read-aloud feature and voice picker were removed the same day**, on
Bertrand's call — the same one he made about Mogo's sound and voice options,
"a whim to explore". Gone with them: the `.icon-btn` rules, `speak()` and its
`SpeechSynthesisUtterance`, the voice list and `onvoiceschanged`, and the
speech cancel in Start Over. **The app now stores nothing at all.**

**Its manifest was missing and was added the same day.** It was the one app
the front door carried that could not be installed to a home screen: two
favicons and an Apple touch icon, but no `manifest.webmanifest`, so Android
had nothing to install from and no browser had a colour for its own bar.
`icons/icon-192.png` was resized from the 512 for the same reason.

**Its two colours are sampled from the rendered page, not read off a CSS
variable** — worth knowing before anyone "corrects" them to match `:root`. The
background gradient carries two radial overlays, so `--bg1` (`#0b0416`) is far
darker than anything actually drawn. The top strip, where the browser's bar
meets the page, measures `#2e1b43`, and the body averages `#21122e`; those are
the theme and background colours respectively. Orientation is deliberately left
unset rather than locked to portrait the way Word Square's is — this app is a
centred column and reads fine either way.

### The three shelves, their taglines, and why Technical is not "Start here"

Renamed 2026-09-25 at Bertrand's request. The shelf names **what it holds**
rather than where to begin, so more technical apps can join Statterbrain on it.
It is still the only shelf that is not phone-first.

**The order is Everyday, Technical, Puzzling, Games** (Puzzling before Games since 2026-10-20, Bertrand's call — the eight daily games are the newer, bigger thing and he wants them seen first; Games sat before Puzzling from 2026-10-10 to then; the first two since 2026-10-03). The install note names the shelves in the same order.
Technical used to be first. It moved because Better Weather is the app the
launch post leads with, and the app a shared link lands people on should be the
first thing they see — a reader who has to scroll past a desktop statistics
workbench to reach it has already been given a reason to leave. Technical stays
second rather than last: Statterbrain is the credibility piece for the oil and
gas audience and the SAGA relationship, and burying it would cost more than the
scroll saves.

**All three now carry a tagline** (2026-09-25), which is where the studio's
range lives on the page:

| Shelf | `.section-note` |
|---|---|
| Technical | deep practice, made usable |
| Everyday | small efficiencies · phone-first |
| Games | a puzzle is exercise · phone-first |
| Puzzling | a new puzzle every day, nine ways · phone-first |

Bertrand wanted the range stated and the games framed as exercise rather than
only fun. This is where that went, rather than a paragraph in the hero: the
homepage's job is to get someone into an app, and prose explaining the page
above the page works against it. The games line in particular has to sit beside
the games — in an About section it is a claim, above the six cards it is a
frame.

**`white-space: nowrap` came off `.section-note` when they grew.** As the word
"phone-first" it fitted anywhere; as a phrase it ran off the edge of a small
phone. Measured at 1280, 430, 390, 375 and 320px: nothing overflows and nothing
scrolls sideways, and at 320px the note wraps to a second line, which is the
graceful failure rather than a bug.

**The claim is deliberately soft.** "A puzzle that makes you work is exercise"
is unarguable; "improves cognitive function" is a claim that would have to be
defended, and brain-training companies have been fined over exactly that. Keep
it as invitation, not promise.

### The skills line under each game card

Added 2026-10-03. Each of the six Games cards carries a quiet line under its
description naming what the game asks of you:

| Game | Skills line |
|---|---|
| Word Square | Deduction · Spatial reasoning |
| Word Ninja | Quick recall · Hand-eye timing |
| Letter Drop | Spotting patterns · Planning ahead |
| Fauxcabulary | Word roots · Judging plausibility |
| Acronumbskull | General knowledge · Resisting the obvious |
| Would You Rather | Weighing trade-offs · Knowing your own mind |

It is what turns the Games shelf's "a puzzle is exercise" from a claim the
heading makes into something the cards show.

**The wording is what you use, never what it improves.** "Quick recall" is
unarguable; "improves recall" is the claim brain-training companies have been
fined over. Same line the shelf note draws, held six more times — and the one
thing here not to soften.

**Plain English, not the clinical vocabulary.** "Quick recall", not "lexical
retrieval"; "Spotting patterns", not "pattern recognition under load". The
clinical register is more precise and reads as a lab, which fights a brand whose
mascot is a photograph of a wood block.

**Two each, and never Vocabulary.** The first cut gave four of them three tags
led by Vocabulary; Bertrand cut it on 2026-10-03 and was right. Four of these
are word games, so "Vocabulary" was true on all four and told a reader nothing
the title had not — it was spending the most prominent slot on the least
informative word, and crowding the pair that actually separates one game from
the next. Acronumbskull lost "Judging plausibility" in the same pass rather
than Vocabulary, which it never had: Fauxcabulary keeps that one, so the two
sibling guess-which-is-real games now read differently instead of echoing.

**Thirteen cards wear a "Daily" pill beside the name** (2026-10-19, Bertrand's
pick from three options: the pill, a live "Played today" line read from the
games' saved scores, or a calendar glyph with today's number). It is
Statterbrain's "Best on desktop" pill sized down (`.badge--daily`), on the
five daily Games and all eight Puzzling games; Would You Rather has none. The
"Played today" line is the natural follow-up and is not built. The sentences
below still stand, so the fact is said twice on those five cards; Bertrand
asked for each separately and has not asked to drop either.

**Five of the six descriptions end "A new … every day"** (2026-10-14,
Bertrand's ask: the homepage should say the games have daily puzzles). It is
said per card, in the description's own voice ("A new grid every day", "Ten
new ones every day"), rather than in the shelf note, because Would You Rather
has no daily and the note frames the whole shelf. Not a badge, for the reason
below.

**They have to differ, or they are noise.** Six cards reading the same two
words would be skipped by everyone. Word Square deduces, Letter Drop sequences,
Word Ninja is the only one with a clock and a moving target, and Would You
Rather is about preference rather than knowledge — which is the card that
proves the vocabulary has range, and the reason the shelf is called Games
rather than Word games.

**`.card-skills` is separated by a hairline, not by space.** A gap and a smaller
size were both tried and both failed: the description's own line spacing
swallows them and the tags read as another sentence of the paragraph. A
`border-top` in `--line` is what makes it a different kind of information. The
colour is `--mohawk` at full strength rather than `--muted` — in `--muted` it was
the same colour as the text directly above it, and `--mohawk` is the value that
was deepened to pass AA on paper, so an opacity on top of it would give that
back.

**Not a badge row.** Six cards each wearing three pills would shout louder than
the descriptions they sit under. The point of the line is that it waits to be
noticed by someone weighing one game against another.

Pushing the line to the foot of each card so all six align on one baseline was
tried (`align-self: stretch` plus `margin-top: auto` under a `:has()` rule) and
removed — it fought the card's own grid for a gain the hairline already
delivers, and left the cards with uneven trailing space anyway.

### Everyday and Games say "phone-first"

Added 2026-09-22. The section headings carry a quiet `.section-note` beside
them, the mirror of Statterbrain's "Best on desktop" badge.

**The wording matters and was chosen against Bertrand's first suggestion.** He
proposed "Everyday (phone apps)"; the note says **phone-first** instead, because
every one of those apps works perfectly well on a laptop — rendered at 1440px
all seven fit with nothing clipped and no sideways scroll — they are simply
designed for a phone, sitting small and centred in a lot of empty space.
"Phone apps" would read as *only* works on a phone and cost clicks from the
desktop visitors a shared link mostly reaches. Bertrand confirmed the framing.

The note is deliberately not in the `h2`'s uppercase and tracking: it should
read as an aside rather than part of the label. It sits before the heading's
`::after`, which is the rule that fills the rest of the row.

### The add-to-home-screen note

Added 2026-09-22, Bertrand's idea, sitting above **Everyday**: a `<details>`
that opens to three-step instructions for iPhone and for Android.

**The instructions are written on the page rather than linked out to Apple's
and Google's own help pages.** Those URLs move and get renamed, the steps are
shorter than the click-through would be, and it keeps the page self-contained
like everything else here. If outbound links are ever wanted instead, check the
URLs first — they cannot be verified from this container.

**The iPhone step names the button, not the browser** (2026-09-25). It used to
say Safari. Since iOS 16.4, Chrome, Edge and Firefox can all add a web app to
the home screen, and every one of them puts it behind the same Share button —
so naming the button is shorter *and* true of more phones than naming Safari
was. Android still names Chrome, because its menu differs by browser.

**Statterbrain is deliberately outside it**, and the note now says so by
name rather than by position. It used to sit between **Technical** and
**Everyday** saying "the apps *below*", which excluded the one desktop app
precisely because of where it sat. The 2026-10-03 reorder broke that: with
Everyday first and Technical second, "below" would have started recommending
Statterbrain for a phone. It reads **"Add the Everyday and Games apps to your
home screen"** instead, which is placement-proof — it can be moved again
without quietly changing what it claims. It now sits between Everyday and
Technical, which keeps it near the phone apps without pushing Better Weather
down the page.

**It only says what is true because every app supports it**: all nine declare
`display: standalone` with icons in their manifests, checked before the note
was written. If a future app skips its manifest, this note starts lying about
it — which is a second reason the manifest belongs on the checklist for the
tenth app.

`<details>` rather than JavaScript, so it costs a line when closed and the page
keeps working with scripts off. The default disclosure triangle is replaced
with a `+` / `−` in the mohawk colour.

### The LinkedIn link in the footer (2026-12-15)

Bertrand's ask: a way off the homepage to the studio's LinkedIn page,
<https://www.linkedin.com/company/shozbot/> (his address, confirmed). It is
the "in" mark drawn inline with the words **Shozbot on LinkedIn** beside it,
on a line of its own under the address (`.footer .social`, a `fit-content`
flex row so it never shares a line with "Say hello"). The mark takes the text
colour, so it goes mohawk on hover with the words. The footer's "Made by
Bertrand" still goes to his personal profile; this is the page the carousels
are posted from. Checked at 1280 and 390px, light and dark. It shipped hidden
for a few minutes while the address was confirmed; the `hidden` is gone.

### The Statterbrain card carries two links, and is not an `<a>`

The card's description names **type-well curve work** as what the app is for,
rather than describing it generically (2026-09-25, Bertrand's call). That is the
phrase his audience would recognise and search for, and it matches how
Statterbrain describes itself on its own welcome screen.

Added 2026-09-22 at Bertrand's request: the card credits the course Statterbrain
supports — **Type-Well Curve Fundamentals at SAGA Wisdom** — linking to
`https://sagawisdom.com/courses/type-well-curve-fundamentals/`. That URL and the
course's name are not typed from memory: they are `COURSE` in Statterbrain's own
`src/lib/links.ts`, which is where to check them if either ever changes.

**The card is a `<div>`, not an `<a>`, and must stay that way.** HTML does not
allow one link inside another, and this card now needs two. The whole card is
still clickable: `.card-title-link::after` is stretched over it with
`position: absolute; inset: 0`, and the card is `position: relative` so that
lands on the card rather than the page.

Three things about it that are easy to break:

- **Only the course link is lifted above the overlay, not the whole credit
  line.** `position: relative` on `.card-aside a` alone. Put it on `.card-aside`
  and the space around the words becomes a dead patch in the middle of a card
  that is meant to be clickable everywhere.
- **The credit's rules are qualified `.card--feature .card-aside`.** Unqualified,
  `.card--feature p` wins on specificity and hands the credit its 56ch
  max-width, so it refuses to wrap in its own column and squeezes the
  description hard enough to push the badge onto a line of its own.
- **`.nowrap` holds "Type-Well" together.** In a narrow column, line breaking
  treats the existing hyphen as a break opportunity and splits it as
  "Type-" / "Well", which reads as a typo. No `hyphens` value prevents that.

The card also lost its own `:focus-visible` when it stopped being a link, so
`.card--feature:has(.card-title-link:focus-visible)` puts the lift back.

Verified by clicking by coordinate at 1280px and 390px: the card body, the icon
and the space beside the credit all go to `/statterbrain/`, and the course words
go to SAGA Wisdom. Note that a locator click will *fail* on the card's inner
elements — Playwright refuses to click something covered, and names
`.card-title-link` as the interceptor. That is the stretched link working, not a
bug.

## Storage-key prefixes

All apps share the `shozbot.com` origin now, so unprefixed localStorage keys
would collide between them. The studio site itself stores nothing. Current
state, found by reading each repo (Phases 3 and 4 fix the unprefixed ones):

| App | Keys today | Target prefix |
|---|---|---|
| Better Weather | `bw-recents`, `bw-units` | `betterweather:` |
| Mogo | none — see below | `mogo:` |
| Fauxcabulary | **done 2026-10-12**: `fauxcabulary:` (bests, level, voice, seen, `daily:<iso>`), old `fauxcabulary.*` migrated once and removed | `fauxcabulary:` |
| Acronumbskull | **done 2026-10-12**: `acronumbskull:` likewise | `acronumbskull:` |
| Word Square | **done 2026-10-12**: `wordsquare:` (`daily:<iso>`, size, mode, help-seen, `p:<id>`), old `ws-*` migrated and removed | `wordsquare:` |
| Word Ninja | **done 2026-10-12**: `wordninja:` (`daily:<iso>`, best, speed, help-seen), old `wn-*` migrated and removed | `wordninja:` |
| Letter Drop | **done 2026-10-12**: `letterdrop:` (`daily:<iso>`, level, seen), old `letterdrop.*` migrated and removed | `letterdrop:` |
| Statterbrain | none found in `src/` | `statterbrain:` |
| Would You Rather | none — see below | `wouldyourather:` |

Migrate existing keys when prefixing, so nobody loses a high score. The five
games did it the same way: copy each old key once, never over an existing
prefixed one, then delete the old key.

Mogo and Would You Rather are the exceptions, for the same reason. Mogo used to
store `mogoSound` and `mogoVoice`; Would You Rather stored `wyr-voice`. The
read-aloud features behind all three were removed on 2026-09-22, so anyone who
used them before then still has a dead key sitting in their browser. **Do not
migrate any of them** — they belong to nothing. Deleting them during the Phase
4 pass would be a tidy way to see the back of them.

## How it deploys

**Live since 2026-09-22 at <https://shozbot-chi.vercel.app>.**

The Vercel project is called **shozbot** and is linked to this repo. Its
production branch is `claude/festive-wozniak-mu5wnh`, which is also this repo's
default branch — there is no `main`. Push to that branch and Vercel redeploys
within a minute. There is no build command; Vercel serves the files as they are.

**shozbot.com now points at it.** DNS stays at **Squarespace**. **Do not move
the nameservers to Vercel**: the mail records live in that entry and would not
come along.

### The Squarespace DNS as it now stands (2026-09-28, done)

**Custom records** — the two that point the domain at Vercel:

| Type | Name | Data |
|---|---|---|
| A | `@` | `216.198.79.1` |
| CNAME | `www` | `5972798cadb59f73.vercel-dns-017.com` |

That CNAME is unique to this domain and will not match anything documented
elsewhere. Squarespace dropped the trailing dot Vercel showed; that is fine.

**Preset blocks** — `Squarespace Domain Connect` (one harmless `_domainconnect`
CNAME) and `Titan Email` (two MX, an SPF TXT, a DMARC TXT).

**Two blocks were removed and should not come back.** `Squarespace Defaults`
held four A records for `@` on Squarespace's own IPs plus a `www` CNAME and an
HTTPS record — five competing answers to "where does shozbot.com live", which
would have made the site work about one time in five. And the old
`Email Security` block declared `v=spf1 -all` with DMARC `p=reject`, meaning
"no server may send as this domain"; Titan's setup replaced it. If either
reappears, something has re-run a Squarespace preset and it needs removing again.

Verified by resolver on 2026-09-22: `shozbot.com` → `216.198.79.1`, and
`www.shozbot.com` resolves to Vercel addresses.

**Mail is fully set up as of 2026-09-28.** `shozbot@shozbot.com` is a real Titan
mailbox ($4/month) and the footer address stands as written. The dangerous
`v=spf1 -all` is gone — Titan's setup replaced it with
`v=spf1 include:spf.titan.email ~all` and a permissive DMARC (`p=none`), which is
correct for a domain that now sends mail. **DKIM was added on 2026-09-28** and
Titan has verified it: one further custom record, a TXT on the `_domainkey`
selector Titan generated, holding the key it issued. Without it Gmail trusts the
mail less; with it, a test message from that address reached a Gmail inbox, which
is the check worth passing because Gmail is the strict one. The key is Titan's —
if it is ever regenerated, that record's value has to be replaced by hand.

### Verified on the live deployment, 2026-09-22

Bertrand clicked through all of it. The homepage, the 404, and every one of the
seven rewritten apps load *and work* — not merely load. `/mogo` without the
trailing slash redirects correctly. The phone layout is fine.

The one failure was the expected one — Better Weather's radar map came up blank,
because the Mapbox token is restricted by URL. **Fixed the same day**: Bertrand
added shozbot.com to the allowed URLs on the "github for better weather" token,
and the basemap now draws behind the radar at shozbot.com. No code changed.

## Ground rules

- Cost ceiling **was** $0/month beyond the domain. Bertrand revised it on
  2026-09-22: Titan Email at **$4/month**, his words, "an acceptable small fee
  for a professional impression". That is the only ongoing cost and it is a
  deliberate exception, not the new normal — anything else that would cost
  money, stop and ask.
- Free, no ads, no payments, no accounts, no tracking that needs a cookie
  banner.
- Never delete a repo or a Vercel project.
- Small commits, clear messages.

## What reading the other repos turned up

Notes for Phases 2–4, gathered by reading the code rather than guessing.

**Statterbrain has no URL router.** It is Vite + React 19, and pages are held
in a `PageId`-keyed `ROUTES` record in `src/routes.tsx` — the address bar never
changes. So there were no inner URLs to refresh and no deep links to break, and
`base: '/statterbrain/'` in `vite.config.ts` did most of the move. **What it
did not do is the part to remember**: Vite rewrites only the asset URLs it can
see for itself — `index.html`, CSS `url()`, and anything reached through an
`import`. A path built as a string at runtime it cannot see, and there were
twelve of those (`fetch('/probit-example.csv')`, `src="/brand/…"`, and so on).
They now go through `asset()` in `src/lib/asset.ts`, which prepends
`import.meta.env.BASE_URL`. **Any new reference to a file in `public/` has to
use it** — a bare `/…` path will work in `npm run dev` and 404 in production.

`public/manifest.webmanifest` is a third case: Vite copies `public/` byte for
byte, so its `start_url`, `scope` and icon paths carry `/statterbrain/`
hard-coded. If the base path ever changes, that file changes by hand.

**Better Weather needs no weather key, but it does use a Mapbox one.**
*Confirmed broken off-origin on 2026-09-22.* The forecast comes from Open-Meteo,
which takes no key. The radar map uses a *public* Mapbox token (`pk.…`,
base64-encoded in `index.html` only to keep GitHub's secret scanner quiet) and
that token is **restricted by URL**, so the map goes blank anywhere but the
address it was set up for. Nothing is leaking — a public token is meant to be
visible.

The token belongs to Mapbox account **bertrandgroulx**, token id
`cmtlzfbq601pr34pyumqbofm4`; that id is how to pick it out of a list. The fix is
adding `shozbot.com` to its allowed URLs — Bertrand's account, so his to do. No
code change and no deploy: the token in the page stays exactly as it is.

**Dropping Mapbox is a one-line change, and both fallbacks are already
written.** Setting `MAPBOX_TOKEN` to `""` makes `radar.js` serve OpenStreetMap
tiles instead of `mapbox/dark-v11` (`addBasemap`), and makes `forwardGeocode`
call Open-Meteo instead of Mapbox.

**What that actually costs is the search, not the map.** Mapbox geocoding finds
street addresses, shops and landmarks; Open-Meteo's finds **cities only** — the
code comment says as much. Someone searching their suburb or a landmark would
stop getting results. The basemap change is milder but not nothing: the Mapbox
style is dark, chosen so the coloured radar reads clearly on top of it, and
plain OSM is light and busy underneath an overlay.

**What is not at stake either way:** the radar imagery itself comes from
RainViewer and the forecast from Open-Meteo, both free and neither touching
Mapbox.

It calls two Mapbox endpoints, and **which billing metric each lands on matters
if anyone sets a usage alert**:

- `api.mapbox.com/styles/v1/mapbox/dark-v11/tiles/{z}/{x}/{y}` — the basemap.
  `radar.js` draws it with **Leaflet's `L.tileLayer`, not Mapbox GL JS**, so it
  bills as **Raster Tiles API**. It does **not** touch "Map Loads for Web",
  which is a GL JS metric — an alert set there would read zero for ever.
- `api.mapbox.com/search/geocode/v6/forward` — the city search. This is the
  **Geocoding API**, and specifically the temporary/standard kind: the URL
  carries no `permanent` flag, so "Permanent Geocoding API" is the wrong row.
  It is also **not** the "Search Box API", which is a separate product on
  `/search/searchbox/v1/` despite the similar name.

**A usage notification warns, it does not protect.** Mapbox's own wording on
that screen: notifications "never pause your service — usage beyond the free
tier is billed as usual". With a card on file the only hard stop is removing
the card.

**Every app is dependency-free static HTML** except Statterbrain, which is the
only one with a build step.

## Still open

- **Analytics is on the studio pages only, not the apps.** GoatCounter, added
  2026-09-22 to `index.html` and `404.html`; numbers at
  <https://shozbot.goatcounter.com>. Cookieless and identifies nobody, which is
  what keeps the homepage's "asks you for nothing" line honest — do not swap in
  anything heavier without changing that copy too.

  The snippet loads `async`, so the page renders fine with the counter
  unreachable; verified with it blocked. The one edit to what GoatCounter
  supplied was making its protocol-relative `//gc.zgo.at/...` an explicit
  `https://`.

  **All nine apps are counted too**, through `kit/kit.js` rather than a
  snippet pasted into each. Paths separate them automatically, so
  `/mogo/` and `/word-ninja/` show up as distinct pages.

  **The 404 page counts every miss as one line, `/404`** (2026-12-20,
  Bertrand's pick after seeing the list fill with `/product/…` and
  `/news/….html` addresses titled "Nothing here — Shozbot"). Those are bots
  walking the domain with stock path lists, probably from a previous owner's
  site shape; each miss used to take its own line. `window.goatcounter =
  { path: '/404', title: 'Not found: ' + location.pathname }` is set before
  `count.js` loads, so the requested address survives as the title and the
  misses are still counted. The alternative, not counting the 404 at all,
  was passed over so a broken real link still shows.
- **The share preview works** — Bertrand pasted shozbot.com into a message on
  2026-10-10 and the card showed. `assets/og.png` and the meta tags stand.
- **Mapbox: usage alerts are set** (Bertrand, 2026-10-10), so the card on the
  account is a known, watched risk rather than a silent one. `MAPBOX_TOKEN = ""`
  stays the escape hatch if a bill ever threatens.
- A new Statterbrain icon, built around a brain, replacing the robot it lent
  to the studio.
- **LinkedIn content, once the site is live.** Bertrand wants to post about
  Shozbot there. `assets/social/shozbot-icon-*.png` is already sized for the
  profile or page image — square, opaque, and inset so LinkedIn's circular crop
  takes only flat colour. **The banners are done too** (2026-09-22):
  `linkedin-banner-1584x396.png` for a personal profile,
  `linkedin-cover-1128x191.png` for a company page, and
  `shozbot-banner-1536x768.png` (2:1), `shozbot-banner-1512x256.png` (5.9:1) and
  `shozbot-banner-4200x700.png` (6:1), the last three asked for by size — all
  five from `tools/make-banner.py`.

  **Both leave the bottom-left corner deliberately empty.** LinkedIn drops the
  profile picture or the page logo over that corner, so anything there is
  hidden. Checked by compositing the photo circle onto the banner at the size
  and offset LinkedIn uses. The robot also sits further in from the right edge
  than looks natural in isolation, because a phone crops the sides — at a 66%
  centre crop the wordmark, the tagline and the robot all still survive, and at
  the original spacing the robot lost an arm.

  The 1536x768 one is **not** laid out around that overlap, because 1536x768 is
  not a LinkedIn banner slot — it is composed as a standalone image, centred,
  with the robot given the room the taller shape allows. If it turns out to be
  for a profile after all, it needs the bottom-left kept clear like the others.

  The 1512x256 one **is** laid out around the overlap, because it is exactly
  the company cover's 5.9:1 shape at a larger size, which suggests it sits
  under a logo — and an empty corner costs nothing if it turns out not to. It
  is drawn at that size rather than enlarged from the 1128px cover, which would
  soften the type and the photograph.

  The 4200x700 one follows the 1536x768's reasoning rather than the cover's: it
  is not a LinkedIn slot either, so it is composed for itself and the type sits
  nearer the left edge than the cover's does.

  **`make-banner.py` now refuses to upscale the robot.** The cut-out is 766x900,
  and a banner asking for more than 900px of robot would stretch a photograph
  past its own resolution — the mohawk fibres and the wire limbs are the first
  things to go to mush. The script raises rather than quietly shipping a soft
  one, and says to re-cut a larger `robot.png` from `assets/photos/` instead.
  Worth knowing before adding a sixth size: at 700px tall the robot is already
  at 616px, so a much taller banner will hit it.

  **A YouTube banner was added on 2026-10-14**, `youtube-banner-2560x1440.png`,
  from the same tool, for the Shozbot channel Bertrand is setting up for
  Statterbrain's training videos. YouTube shows a different crop of one
  2560×1440 image on every screen — the whole thing on a TV, a 2560×423 strip
  on a laptop, only the middle 1546×423 on a phone — so everything is composed
  inside that central safe area at the LinkedIn profile banner's proportions,
  the rest is plain paper, and there is no purple rule because on a TV it
  would cut across the middle of the picture. The profile picture is the
  existing 1200px square icon. The channel's description and the set-up steps
  are in the chat of that date; nothing about them lives in the repo.

  The writing itself is still to do.

  **The launch post went out 2026-10-06 and reached little**, which is normal
  for a first post on a new topic and is why the plan moved to a weekly
  series: one app per Tuesday, a carousel of that app's own screens.
  `tools/make-carousel.py` builds each one; Better Weather's is done
  (`assets/social/carousels/`, 2026-10-08) **and posted on 2026-10-10**.
  **Statterbrain's is built** (2026-10-26, `statterbrain-carousel.pdf`, seven
  slides: cover on the Welcome page, one per tool, close) **and posted**
  (Bertrand, confirmed 2026-12-03).
  Two things differ from the Better Weather deck, both because it is a
  desktop app: the slides are **square** (the deck sets `size`; a landscape
  shot on a 4:5 slide left half of it empty), and **the screenshots were
  captured here**, not on Bertrand's phone — the built app at 1440×900, 2×,
  loading its own shipped example datasets, so nothing is fabricated the way
  a forecast from fixture data would be. The tool slides crop the sidebar off
  (`crop`, 432px at 2×, measured off the shot); the cover keeps it. The
  close's robot is smaller (`robot_height`) and the text stops short of him.
  Pillow in this container only imports under `python3.12`; the default
  `python3` is 3.11 without it. **The copy is the tool names and what each
  computes** (Bertrand, same day, on a first cut with question-style titles
  like "Is it lognormal?": "make it feel a little more technical … consistent
  with it being a training technical tool"). Titles are "Probit Analysis",
  "Sequential Accumulation" and so on; the lines beneath name the quantities
  — R², P10:P90 ratio, separation, the trumpet envelope — rather than
  selling. Karla has no η glyph, so "eta squared" is spelled out.

  **Puzzling's is built** (2026-11-16, `puzzling-carousel.pdf`, eleven
  slides: a cover of the nine icons in a 3×3 grid, one slide per game in the
  collection page's order, a close carrying the CBC credit line). Back to
  4:5, one shot per game, random puzzles so no day's answer is given away.
  **The shots are a mix since 2026-11-17.** The Puzzling chat shipped the
  ladder for Whittle, Snowball and Switcheroo that morning, and all nine were
  recaptured here by `tools/capture-puzzling.mjs` (each game at iPhone 14 Pro
  Max size, 430×932 at 3×, timer off, first-visit card dismissed, played to
  its moment by reading the answer from the game's own puzzle list, then cut
  32px under the last non-white row, so those shots take `trim (0, 0)` and no
  `keep`). Bertrand then chose to **keep his own phone shots for Common Thread, Stowaway,
  Soundalike, Switcheroo and Three of a Kind** and take the captures for
  Whittle, Snowball, Tumble and Splice; the deck spec carries
  both kinds. (His Switcheroo shot is of the layout before the ladder, so it
  no longer matches the live game; his call.) The close ends "A puzzle
  that makes your brain work is exercise." (his wording, same day). The games
  are static pages with no outside data, so a capture here shows exactly what
  a phone shows, unlike a weather forecast. The cover is not a screenshot: `tools/cover-puzzling.html` rendered
  in Chromium at 936×1000 (2×), and a `plain` flag on the slide skips the
  rounded corners and hairline a phone shot gets. The post opens with a
  Common Thread clue from the game's own list, MASTER · MOUTH · MEAL, answer
  withheld so the comments supply it; no tags on Peter Brown or Piya
  Chattopadhyay — the email to the show is the first contact, and a tag in a
  reply is fine once either of them engages. **Bertrand's final text
  (2026-11-18)** opens "Let's start with a puzzle.", puts "Got it? Put your
  answer in the comments." right under the three words, then "Puzzling is a
  collection of nine daily word games for your phone. Free, no ads, no
  sign-up, and they run from your home screen like an app.", the CBC credit,
  "A puzzle that makes your brain work is exercise. Fifteen minutes of
  recall and deduction during your morning coffee.", and the address last.
  The posting steps are in his Word document "Puzzling on LinkedIn" (sent in
  chat, not in the repo). **Posted, and the email to The Sunday Magazine
  sent** (Bertrand, confirmed 2026-12-03). All three decks of the series are
  out; the next LinkedIn piece needs a new subject.

  **Three rules Bertrand set on the first cut, which hold for every deck.**
  The screen is the slide: title and one short line above, the screenshot
  taking everything else. No purple anywhere on a slide — "that looks ugly",
  his words, and he is right that it fights the app's own dark palette. The
  robot appears on the close only, where there is no screenshot for him to
  compete with.

  **The screenshots are his, from his phone, never captured here.** Every
  weather API is blocked from this container, and a forecast built from
  fixture data would be a fabrication on a brand whose claim is honesty. The
  phone also has the compass, which is the only way to shoot Find the Moon.
  A deck previews with labelled placeholders before any shot exists.

  **Panels get cropped to the panel.** A modal that opens over the app leaves
  the bottom half of the screen dimmed and empty; `keep` in the slide spec
  cuts the shot at the panel's foot, measured off the screenshot, and the
  chart then fills the slide's width instead of sitting height-bound at 43%.
  Full-screen shots (the main screen, the Moon and Daylight panels that run
  to the bottom, the radar) stay whole. The status bar and home-indicator
  strip are trimmed off every shot — they are the phone, not the app.
- **Puzzling: eight daily word games joining the site (in progress, 2026-10-10).**
  Built in a separate chat, in one repo:
  <https://github.com/bertrandgroulx-droid/puzzling-collection>, live at
  `bertrandgroulx-droid.github.io/puzzling-collection/`, with its own home page
  listing the eight games. The handoff note is a Claude Doc:
  <https://claude.ai/code/artifact/5ed9fbbb-6631-4adb-a8c6-d5e9dd7d99ff>.
  Bertrand's calls so far: one repo for the collection, all eight on the site,
  the collection named **Puzzling** (a plain word; the show's name only ever
  appears in the credit), and the credit **"inspired by That's Puzzling!"**
  shown plainly — the handoff note's "never name the show" rule is overridden
  by him, because getting the show's attention is the point. Puzzle master is
  Peter Brown, host Piya Chattopadhyay, show *The Sunday Magazine* on CBC Radio.
  No "Collection" suffix on shelf names.

  The games load shared files from `../shared/`, which breaks under a
  per-game rewrite. Recommended fix: serve the whole repo under **one prefix**,
  `/puzzling/:path*` → `…github.io/puzzling-collection/:path*`, so the games
  live at `shozbot.com/puzzling/<game>/`, `../shared/` resolves on its own, and
  the collection's home page comes free at `shozbot.com/puzzling/`. No packer,
  no `apps/` folder, one redirect and one rewrite instead of sixteen.
  **Live since 2026-10-10**, Bertrand's call. One lesson from it: a game
  folder with its trailing slash (`/puzzling/whittle/`) came back 404 under
  the `:path*` catch-all alone — the slash was dropped on the way to GitHub
  Pages, which answered with a redirect, which Vercel turned into a 404. An
  explicit rule for `/puzzling/:dir/` keeps the slash, and a redirect sends
  `/puzzling/whittle` to `/puzzling/whittle/` so Pages never gets to answer
  that case. Checked live: the collection page, two game folders, the shared
  stylesheet and the icons all resolve.

  **On the homepage since 2026-10-10 as a shelf of its own** (after Games until 2026-10-20, before it since),
  Bertrand's call between two mock-ups (the other put the eight inside Games;
  both are gone now that the real page is the record). The shelf carries a
  `.section-credit` paragraph under its heading naming the segment, the show
  and Peter Brown, saying every clue is original and that Shozbot is not
  affiliated with CBC — prose at reading size, because it has to be found by
  the people it names. Icons live in `assets/apps/puzzling/` as SVG, plus
  `assets/apps/puzzling.svg` for the collection itself, unused so far. The
  install note names Puzzling too; all eight manifests declare `standalone`.
  The Puzzling repo did its part the same day, checked on the live page:
  canonical link to `shozbot.com/puzzling/<game>/`, the guarded redirect
  with the github.io hostname test and a `/puzzling-collection/` →
  `/puzzling/` path swap, and the kit tag with `data-by=".top .name h1"
  data-by-block`. Bertrand tapped through on his phone. The move is complete;
  the games count as the tenth to seventeenth apps. The eight
  skills lines reuse "Quick recall", "Lateral thinking" and "Working under a
  clock" twice each — raised with that chat, not yet changed.

  **The collection page is linked from the heading row** (2026-10-20).
  Bertrand found that `shozbot.com/puzzling/` was live but nothing on the
  homepage reached it: every card goes straight to its game. A quiet
  **See the collection** link (`.section-link`) sits at the far end of the
  Puzzling heading row, after the rule, via `order`. It is a link beside the
  heading rather than the heading itself, so the four headings stay the same
  kind of thing; the other three shelves have no page of their own and get
  no link. Below 640px the row becomes a grid and the link drops to a line of
  its own under the heading, because on the row it squeezed the note into a
  four-line column. Measured at 320, 375, 390 and 1280px, light and dark.

  **The collection page carries the same eight skills lines** (Puzzling chat,
  2026-10-20, after a note from here), word for word, and the Tumble
  description was brought into step on this side ("An anagram game: …").
  Two things that chat reported back, so nobody "fixes" either: its skills
  line is in its muted grey, **bold**, not its accent blue — bold is what
  separates it from the description there, where the homepage's line is
  regular weight and leans on colour instead, which is why `.card-skills`
  stays `--mohawk` (the muted try is documented above); and at 375px its How
  to play pill is a touch smaller than the studio's share-icon spec so the
  longest game names hold one line beside the icon.

  **Snowball, the ninth Puzzling game, joined on 2026-11-01** (the Puzzling
  chat's handoff doc; found by re-reading it at Bertrand's prompt). Live at
  `shozbot.com/puzzling/snowball/`, the card sits between Whittle and Tumble
  as the collection page orders it: "Start with three letters and add one at
  a time to match three clues, so the word grows." Skills line "Growing words
  · Spotting the gap", on no other card. Its icon is Whittle's mirror, copied
  to `assets/apps/puzzling/snowball.svg`; it takes the Daily pill and a
  sitemap line, and every "eight" on the homepage (the meta description, the
  shelf note, the comments) became nine. For the credit table: its origin is
  the show's Add Three segment. The games are now the tenth to eighteenth
  apps. The same doc also records, with nothing for the studio to do: a game's
  name in its header now goes to the collection page (2026-10-24), results
  lead with "Next game" and each manifest's scope is the whole collection
  (2026-10-31). The doc's own checklist still marks the studio's 10 October
  steps "To do" and its skills table still carries three pairs no page uses;
  both are stale, not instructions.

  **A share image for the collection page lives here** (2026-11-10, Bertrand:
  "make the puzzling page shareable"). `shozbot.com/puzzling/` had a canonical
  link and a description but no share icon and no Open Graph tags, so a
  pasted link showed no card. Both fixes are in the Puzzling repo (a note went
  to that chat: the icon at the right end of the title row, the tag set the
  homepage carries), but the picture is served from this one so that side
  needs only the tags: `assets/og-puzzling.png`, 1200×630, the studio's paper
  and type with the nine game icons in a row, drawn by rendering
  `tools/og-puzzling.html` in Chromium at 1200×630 (the icons are SVG and
  this container has no cairosvg, so the browser is the rasteriser; serve the
  repo root and screenshot that page to redraw it, e.g. after a tenth game).
  The studio's own `assets/og.png` is unchanged.

  **The Puzzling games need a schedule file per year, and 2027's was missing
  as of 2026-12-22.** Each game serves `daily-2026.js` and the shell loads
  `daily-<year>.js` for today; with none, `setFor` returns null and the game
  opens on Random puzzles with no message. Checked live: all nine 404 on
  `daily-2027.js`. A note went to the Puzzling chat asking for the nine
  files before 1 January and a visible fallback line. **The studio's five
  daily games need nothing for a new year**: `kit/daily.js` seeds from the
  date, and Word Square reshuffles its bank per year from a seed. Check the
  nine `daily-<year>.js` files again each December.

  **The Puzzling games put every clue on a warm paper card** (that chat,
  2026-10-24, Bertrand's pick from mock-ups): light `#faf5ec` with labels in
  `#7a5a2e`, dark `#26211a` with `#d9b98a`. It is a surface tint so the clue
  stands apart from the rest of the screen, not a new accent — blue still
  means "act here" there. Nothing on the studio side uses or matches it, and
  nothing should: those warm values are the games' own, not the studio's
  cool-neutral palette.
- **The LinkedIn series runs every two weeks**, not weekly (2026-10-10). Order:
  Better Weather, Statterbrain, then Puzzling.
- **Statterbrain videos on YouTube: the first is live** (2026-10-26),
  <https://youtu.be/6wJHXD5RzAc>, "Statterbrain Overview" (2:25, not the
  five minutes the doc's script planned — Bertrand's correction when the site
  called it a five-minute tour), from the "Shozbot on YouTube" doc (setup, recording with the Xbox Game Bar, the six-video list,
  two scripts). It is linked, never embedded — an embedded player sets
  YouTube's cookies and the homepage promises none — from two places: the
  Statterbrain card's credit line on the homepage, on its own line under the
  SAGA Wisdom credit (lifted above the card's stretched link like the course
  link, by the existing `.card-aside a` rule), and Statterbrain's Welcome page
  under Learn more (`VIDEOS` in `src/lib/links.ts`). **The second, Probit
  Analysis, went live the same day** (<https://youtu.be/sIrYckw3wUc>): the
  Welcome page now names each video on one line ("Or pick one: Overview ·
  Probit Analysis · Multivariate Analysis · Type-well
  Curve · Sequential Accumulation · Estimator Tool" — all six from the doc's
  list went live on 2026-10-26: <https://youtu.be/cep125AmpuI>,
  <https://youtu.be/0BxgGw-tURg>, <https://youtu.be/Ae8B_SFNbFs>,
  <https://youtu.be/5KNv8aWO0qU>), and the homepage
  card's "Watch the videos" goes to the channel's **Statterbrain playlist**,
  <https://www.youtube.com/playlist?list=PLDAvDnVIwSSU>, all six in order
  (`PLAYLIST` in links.ts; the Welcome line ends "or play all six in a row").
  The playlist id is shorter than most and is correct: Bertrand's screenshot
  of the loaded page settled it. **Both links became buttons the same day**
  (Bertrand: the text links were "kind of bland"): on the homepage a filled
  mohawk pill with a play glyph, `.card-cta`, under the credit with a muted
  "Six short tours, one per tool" line — the only solid purple on the page,
  which is what makes it read as the thing to press; `.card-aside a { color:
  inherit }` outranks a lone class, so its colour rule is qualified with
  `.card-aside`. On the Welcome page, a `btn btn--primary` in Statterbrain's
  own blue, which there means "act here", with the per-video names kept as a
  small line beneath. A seventh video is one line in `VIDEOS`
  plus adding it to the playlist on YouTube; the homepage needs nothing.
- **A custom wordmark, later.** JetBrains Mono at -0.02em is what ships, and
  Bertrand is happy with it for now, but he wants to come back to a properly
  kerned or custom-drawn `shozbot` at some point. Raise it, don't act on it.
