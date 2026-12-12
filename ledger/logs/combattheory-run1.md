# DESIGN-LOG: Combat Theory

Run: DADA, Full (new site from six JSON files), Adaptive, cost `lean`. Date: 2026-12-12. Written after the build from decisions and measurements made during it; the Decision Records were not written move by move.

## 1. Traversal Plan

**Brief (the owner's words):** "Next site to build out reading from format hut expand a lot build nice dada graphic etc etc". **Reading, unconfirmed:** "format hut" has no referent I could find. I read it as "build the site from the repository's own JSON data", and I documented that format on the site's Data page. "Expand a lot" is read as adding concepts. "Build nice dada graphic" is read as a bold first-screen graphic from a DADA run.

**Mode:** Adaptive: a reference site for readers, so Most Advanced Yet Acceptable governs. **Run type:** Full (the repository held six JSON files and nothing else). **Cost:** `lean`: five Haiku seats chosen from `pick_panel.py` (it asked for eight; lean takes the required ones), one WHOLE round, fixes measured afterwards. S2 and S3 are not met and the log says so.

**Tooling:** `pick_panel.py`; sub-agents (one per seat, verdicts filed to a panel directory, three at a time); headless Chromium via Playwright; `check_floor.py`; `measure.py` (contrast preset); Pillow-free palette maths in `_src/color.py`; the site's own `_src/check.py`. No graph-rendering tool was available: the Mermaid marking below is plain text.

**Seed (labels copied from `references/anchor-graph.md`):** Stance: Thoughts on Design (Paul Rand) → Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann) → Rule: Interaction of Color (Josef Albers) → Breaker: Making and Breaking the Grid (Timothy Samara). Counterpoint (dotted edge from a chosen node): `samBreak -.->|loosens| mb`, i.e. Samara loosens Müller-Brockmann. Data-graphic anchor reached for the instrumentation seat: The Visual Display of Quantitative Information (Edward Tufte), with its dotted counterpoint `lupiDear -.->|hand-drawn data art answers| tufteV`.

**Panel (from `pick_panel.py --mode adaptive --run-type full --data-graphic`, lean subset):** Critic: Usability (Krug), Critic: Provocateur (Debord), Critic: Inclusion (Mace), Critic: Evidence (Cairo), Critic: Evidence (Tufte). Not seated for cost: Shklovsky, Holmes, Hollis (the rotation seat). Dotted pair on the panel: Krug and Debord.

**Palette source:** the affiliation fills of APP-6 and MIL-STD-2525 map symbols: friend blue #80E0FF, hostile red #FF8080, neutral green #AAFFAA, unknown yellow #FFFF80, civilian purple #AA80FF, suspect orange #FFB347. One per field. Chosen because the site's subject is military doctrine, and these are the colours a map symbol already uses for sides. Hex values are as I recall the standards, not copied from them (the About page says so). Min pairwise ΔE76 = 37.5. Reserved signal colour: white, used for focus rings and the current-page mark on the dark slab. Zones: a dark map-board slab (hero, page heads) where the hues run at full strength; warm paper for reading; each field's own colour on its concept pages' head.

### Pages (inventory before the first move)
Home (the poster), Concepts (filter browser), Timeline, Sources, Data format, About, 404, and one page per concept (30). Multi-page because the content is six jobs: orient, browse, place in time, show provenance, document the format, explain.

### R0 premortem: the inherited artifact, measured
The repository held six JSON files (32 KB), no README, no site. `ExpeditionaryWarfare.json` did not parse (stray `{` at line 87). The six files have six different shapes. They hold 5 dates the site could use (the others are practices or terms). A panel round on a site that did not exist was not possible; the premortem is the measurement above and the decisions it forced: a tolerant renderer, an editorial catalogue, and a visible account of what is source and what is mine.

### Frontier
| Candidate | Reached via | From anchor | Status |
|---|---|---|---|
| Palette from the standard's own colours | solid edge | Interaction of Color (Josef Albers) | TAKEN (M2) |
| One grid for every page; data shapes unified by a catalogue | solid edge | Grid Systems in Graphic Design (Josef Müller-Brockmann) | TAKEN (M1) |
| Loosen the grid: a full-strength colour wall as the landing | dotted edge | Making and Breaking the Grid (Timothy Samara) | TAKEN (M3) |
| Hand-drawn or ornamental data art on the landing | dotted edge | The Visual Display of Quantitative Information (Edward Tufte) | DEFERRED: the glyph strips are drawn from the data, so the counterpoint is applied in kind, not in ornament |
| Timeline chart for the whole set | incoming edge | Visual Display of Quantitative Information | TAKEN (M5) |
| Area-proportional tiles (counts as area) | panel, Tufte F2 | Visual Display of Quantitative Information | DEFERRED: see resolutions |
| Real-phone, screen-reader, forced-colours run | panel, Mace | Principles of Universal Design | DEFERRED: needs a device |

## 2. Decision Records

## Move M1: One data model for six shapes (KEEP-THE-RULE)
Depends on: none. Anchors: Stance Thoughts on Design (Paul Rand) | Rule Grid Systems in Graphic Design (Josef Müller-Brockmann) | Breaker Making and Breaking the Grid (Timothy Samara) | Counterpoint Samara loosens Müller-Brockmann (dotted).
Intent: the six files share nothing but a top-level key. A tolerant renderer prints any shape (key → heading, string → paragraph, list → list, object of strings → term list). An editorial `catalog.json` adds what the files lack: field, year, one line, links. The grid is the data grid: every concept page has the same frame whatever its content.
Formal argument: claim, one page template serves all 30; grounds, the shapes differ but the frame does not; warrant, Müller-Brockmann's grid asks the system to be fixed so the content can vary.
Alternatives rejected: (1) rewrite the six files into one schema: destroys the owner's data and its provenance; (2) hand-write 30 pages: drifts from the data. Consequence: editorial fields live apart from source fields, so the Sources page can say which is which. Fence: a grid exists so that unlike things read alike. Frontier effect: adds the Sources and Data pages.
Advanced pole: pages generated from the data with no per-page code. Acceptable pole: every page looks like every other, and says where it came from.

## Move M2: Palette from map symbols (KEEP-THE-RULE)
Depends on: none. Anchors: Rule Interaction of Color (Josef Albers); Counterpoint `albers -.->|experiential counterpoint to| itten`, not used. Intent: six fields, six hues from one standard, each field also a shape. Measured: ΔE76 ≥ 37.5; ink on every fill ≥ 6.3:1; every fill ≥ 3:1 on the slab. Alternatives rejected: paper-ink-one-accent house palette; camouflage greens and khakis (low separation, cliché). Consequence: pastels fail as text on paper, so on paper the hues appear only as bars and fills with ink text. Fence: the standard's colours mean sides on a map; here they mean fields, and the About page says the borrowing is approximate.

## Move M3: The poster (BREAK)
Depends on: M1, M2. Anchors: Breaker Making and Breaking the Grid (Timothy Samara); Counterpoint Samara loosens Müller-Brockmann (dotted, applied); Rule Interaction of Color (Josef Albers).
Intent: the landing is one composed figure that summarises the site: six full-strength colour blocks on a heavy grid, one per field, each with its count, a strip of marks drawn from the data (one per concept, placed by year, rings for undated), its year span and its oldest and newest names. Each block is one link. It breaks the site's own quiet paper pages with a loud edge-to-edge colour wall.
Formal argument: the landing must summarise every topic and be legible; the marks and numbers come from the data at build time and are checked by `check.py`.
Alternatives rejected: (1) one big timeline as the hero: 30 labelled marks do not survive 375 px; (2) a "map of ideas" with my placement: an opinion drawn as if it were data. Consequence: the equal-size tiles invite Tufte's objection that area carries nothing; accepted and answered in the resolutions. Fence: the grid's job is to make unlike things comparable; the break keeps the grid (3×2, 2×3) and loosens only colour and weight.
Advanced pole: a colour wall as the data graphic. Acceptable pole: each block says in words what it holds and links to it.
Reception: first screen measured at 1280×800 (poster bottom 700) and 375×812 (bottom 780), no sideways scroll.

## Move M4: Browser and pages (KEEP-THE-RULE)
Depends on: M1. Anchors: Rule Grid Systems in Graphic Design (Josef Müller-Brockmann). Filter by field, era and source, free-text search, address updates so a view can be shared; every card holds in the page without JavaScript. Concept pages carry a status banner (repository file vs added), the content as written, links to related concepts and to the rest of the field. Alternatives rejected: a search box alone (no way to see the shape of the set); client-side routing (needs script to read a page).

## Move M5: Timeline and honesty about dates (KEEP-THE-RULE)
Depends on: M1, M3. Anchors: Rule Grid Systems in Graphic Design; Anchor The Visual Display of Quantitative Information (Edward Tufte). 25 dated concepts drawn on a linear scale from 1800 to 2010 with a labelled break before the one earlier mark (Sun Tzu); five undated concepts are not drawn and are listed. The chart is hidden under 761 px; the by-era list holds the same concepts at every size and the chart is `aria-hidden`. Alternatives rejected: a log scale (reads as precision it lacks); dating the five by guess.

## Move M6: Post-panel fixes (ADAPT)
Depends on: M3, M5. Applied after the round and measured, not re-judged: qualify the headline as an editor's selection; a one-line legend for the Repository file / Added tags; "Check first" on added pages' side panel; forced-colours borders; a visible scale-break glyph on every poster strip; APP-6 wording changed to "in the manner of, approximate"; a short phone lede carries "Tap a block to browse it" above the fold.

## 3. Panel Reports

### Panel, WHOLE, round R1 (artifact examined: `site/` after the build and the floor fixes, screenshots in the panel directory, `_src/`)
| Critic | Anchor used | Observed in the work | Verdict | Requested change |
|---|---|---|---|---|
| Critic: Usability (Krug) | Don't Make Me Think | six tiles above the fold, each a link; phone nav labels at 12px and crowded; the only "open a block" cue is a caption below the fold on a phone; the tags need decoding | PASS | bigger nav or two rows; cue above the fold; a legend for the tags |
| Critic: Provocateur (Debord) | The Society of the Spectacle | "30 ideas about how wars are fought" reads as the extent of the subject; the Boyd attribution is memory stated plainly; the caption's ticks differ from the timeline's; the phone caption is below the fold | OBJECT | qualify the headline; scope the memory notice; align ticks; move the instruction |
| Critic: Inclusion (Mace) | The Principles of Universal Design | no forced-colours rule; focus ring judged from CSS only; 44px targets and spacing pass on the CSS evidence; 12px labels on phone | OBJECT | forced-colours block; run a real Tab sequence |
| Critic: Evidence (Cairo) | How Charts Lie | printed counts, 25/5 dated split and era sums match the data; the About page states the standard's colours as fact although the hex values were recalled | OBJECT | reword; say the values are approximate |
| Critic: Evidence (Tufte) | The Visual Display of Quantitative Information | counts, positions and eras recomputed and match; the home strips hide a 2,300-year gap with no break mark; equal tiles encode no count | OBJECT | draw a break glyph; consider area or neutral fills |
Statements of meaning: thirty ideas, six fields, one colour each. Artist questions: none asked (lean). Andon pulled: no.

#### Resolutions, round R1
| Finding | Resolution |
|---|---|
| Krug: phone nav labels are 12px and crowd each other | OVERRULE (premise refuted: `check_floor.py` 12/12 at 360, 390 and 430, no text under 12px, no target under 44px, adjacent targets 44+ px; a second row costs 44px of the fold and would push the poster off the first screen) |
| Krug: the only next step is a caption below the fold on a phone | ADAPT (M6): the phone lede now ends "Tap a block to browse it" above the tiles; first-screen bottom is unchanged at 780 |
| Krug: tags need decoding | ADAPT (M6): a one-line legend above the concept grid says what Repository file and Added mean |
| Krug: the timeline chart is dense | OVERRULE (premise refuted: the by-era list carries the same data at every size and the chart is aria-hidden; no change needed) |
| Debord: the headline reads as the extent of the subject | ADAPT (M6): the lede opens "An editor's selection", on desktop and on phone; `check.py` asserts both strings |
| Debord: the Boyd attribution is memory stated plainly, outside the notice | ADAPT (M6): an added page's side panel now says "Check first: work, author and date above are from memory"; the page-level banner already covers the whole page |
| Debord: caption ticks (1800, 1900, 2000) differ from the timeline labels (also 1850, 1950) | OVERRULE (premise refuted: they are two figures; the strips have exactly the three ticks the caption names, and the timeline labels its own axis) |
| Debord: the phone caption is below the fold | ADAPT (M6): the cue moved into the lede (same change as Krug's) |
| Mace: no forced-colours rule | ADAPT (M6): a `forced-colors: active` block gives tiles, cards, chips, buttons and banners a `CanvasText` border; checked by screenshot in Chromium's forced-colours emulation before the fix (tiles lost their edges) |
| Mace: focus visibility was judged from CSS only | ADAPT: a real Tab sequence was run over the home, concepts and a concept page: every stop shows a 3px outline, white on the dark slab and ink on paper, all in view. Not run on a screen reader |
| Mace: 12px labels on phone | DEFERRED: legibility at 12px on a real phone is not tested here; the floor's 12px minimum holds |
| Cairo: the About page states the standard's colours as fact | ADAPT (M6): "in the manner of ... the hex values are approximations recalled from those standards, not copied from them"; README says the same |
| Cairo: added concepts are from memory | DEFERRED: not checkable here; every added page says so and the Sources page lists the work named for each |
| Tufte: the home strips hide a 2,300-year gap | ADAPT (M6): a visible scale-break glyph on every strip; the caption names it |
| Tufte: undated rings share the strip's left edge | DEFERRED: the caption says "rings are undated"; a separate lane would cost the poster's height. Left as a recorded cost |
| Tufte: equal tiles encode no count | OVERRULE (premise refuted: tile area is not claimed to encode count; the figure printed in each block is the count, colour names the field, and the caption says "each block is a field"; area-proportional blocks would shrink three-concept fields below a legible size on a phone) |

## 4. Anchor Ledger
| Anchor | Role | Status | Evidence | Replacement or note |
|---|---|---|---|---|
| Thoughts on Design (Paul Rand) | Stance | KEEP | form and content stayed in step: each page's frame is the data's | survived Tufte's area objection |
| Grid Systems in Graphic Design (Josef Müller-Brockmann) | Rule | KEEP | one frame for 37 pages; the floor holds on all of them | |
| Interaction of Color (Josef Albers) | Rule | KEEP | six hues at ΔE ≥ 37.5, ink on each ≥ 6.3:1 | hues never appear as text on paper |
| Making and Breaking the Grid (Timothy Samara) | Breaker | KEEP | the poster; survived Tufte F2 on a stated reason | |
| samBreak -.-> loosens -> mb | Counterpoint | applied | M3 keeps the 3×2 and 2×3 grid and loosens colour and weight | |
| The Visual Display of Quantitative Information (Edward Tufte) | Instrument | KEEP | recomputed by the seat; its break and area findings drove M6 | |
| lupiDear -.-> answers -> tufteV | Counterpoint | declined | strips are drawn from data; ornament would add ink without information | |

## 5. Compliance Check
- [x] Tooling inventory done: see section 1; no graph tool available
- [x] Mode stated with the reason: Adaptive, section 1
- [x] Panel seated from `pick_panel.py` (lean subset, reason stated); each seat briefed from its `seats/` file; bound stated (lean: one round)
- [x] Seed with exact labels, one dotted counterpoint, living Frontier
- [x] Run type stated: Full; no freeze applied (nothing existed)
- [x] Mobile Floor: `check_floor.py` 12/12 at 360, 390 and 430 on all 37 pages, re-run on the final build after the panel fixes; the contrast preset is clean on the seven non-concept pages and a concept page. Needs a phone: touch, notch, one-handed reach
- [x] Shadw and Vercel: root and inner `vercel.json`, `fluid.json`, root redirect, root-anchored `.vercelignore`, absolute `og:image`; `check.py` fails if they disagree; longest packed path 48 bytes
- [x] Palette derived from the topic (APP-6 / MIL-STD-2525), one hue per field, ΔE ≥ 37.5, contrast measured, never by hue alone (shape and name too). Dark palette: the site has no dark theme; the slab is the dark zone and is measured
- [x] Landing leads with one graphic that summarises all six fields, complete above the fold at 1280×800 (bottom 700) and 375×812 (bottom 780), no sideways scroll
- [x] A BREAK move taken (M3)
- [~] Decision Records written before each move: NO. They were written after the build from my decisions and measurements; this log says so at the top
- [x] Panel Report per round: one round, five seats, each citing something observable
- [x] Every OBJECT resolved as ADAPT, OVERRULE or DEFERRED; dependents noted
- [ ] S2 (every required critic PASS): not met; four OBJECT
- [ ] S3 (two quiet WHOLE rounds): not met; one round only (lean)
- [x] S4 (ambition push): the break glyph and the lede cue were applied to the boldest move and measured (poster bottom 700 and 780 unchanged); not re-judged
- [x] S5: the dotted edges leaving used anchors are applied (Samara) or declined (Lupi) with reasons
- [x] Every figure the artifact prints re-measured at the final state by `check.py` (counts, spans, undated counts, filter counts, hue separation, contrast, links)
- [x] Anchor Ledger complete; graph updated as text
- [x] Double-loop paragraph (below)
- [ ] Run recorded in the DADA ledger: done after this push, by the conductor, ungraded
- [x] Final reply states mode, tools, stop conditions, skips

**Open frontier / resume point:** a second WHOLE round on the post-panel state (Krug, Debord, Mace, Cairo, Tufte at `full` cost); a real phone, screen reader and forced-colours pass; a check of the 24 added entries against their sources; an undated lane or area-proportional blocks if Tufte's F2 is pressed.

**Double loop.** The criterion held. The panel was the weak part: three of five seats (Krug, Mace, Cairo) mostly read screenshots and CSS and could not run the keyboard or a screen reader, so the access verdict is on CSS evidence plus my own Tab run. The graph worked for the poster (a loosened grid) but has no anchor for editorial honesty: a site that adds 24 entries to a repository's six needs an anchor for provenance. **Graph amendments:** add a rule node for provenance and source labelling (the three kinds of statement on the Sources page); seat a historian (Hollis) on any run that adds factual content, since no seat here could check the added entries.

## Graph (text)
`rand2 → mb`, `rand2 → albers`, `samBreak -.-> mb` (applied), `tufteV` (instrument, kept), `lupiDear -.-> tufteV` (declined). Visited: rand2, mb, albers, samBreak, tufteV. Kept: all five.

## 6. After delivery: a spacing and copy pass
Applied after the panel, measured and not re-judged. Phone: `.wrap{padding:0 14px}` had reset the vertical padding of every section, so content touched the header band; now only the sides are set (measured: content starts 26px below the header). Desktop: header text and body text sat on different left edges on About, Sources and Data; they now share one. The status link sits on its own line. Headings balance. Status wording no longer says "for this site" twice; repository bylines read "Ancient practice", not "No single date · Ancient practice; the term is much later". `check_floor.py` still 12/12 on all 37 pages.
