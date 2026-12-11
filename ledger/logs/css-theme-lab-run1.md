# DESIGN-LOG: CSS Theme Lab

Run: DADA, Full (a revamp of an existing artifact, so function, data, URLs and hooks are measured at R0 and kept or replaced on purpose), Adaptive, lean cost. Brief (the person's words): "reorganize redo revamp ... push main complete dada rerun swappable css themes lab".

## 1. Traversal Plan

**Mode:** Adaptive: the work is a tool people use to choose and copy a theme. **Run type:** Full. **Cost:** lean: four Haiku seats, one WHOLE round, fixes measured afterwards (a Bounded run; S2 and S3 will not be met and the log says so).
**Tooling:** `pick_panel.py` (seats), sub-agents (one per seat, verdicts filed to a panel directory), headless Chromium via Playwright, `check_floor.py`, the build's own `_src/check.py`. No graph tool available; the Frontier is a table.
**Seed (labels copied from `references/anchor-graph.md`):** Stance: Thoughts on Design (Paul Rand) → Rule: Interaction of Color (Josef Albers) → Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann) → Breaker: Making and Breaking the Grid (Timothy Samara); counterpoint by dotted edge: Samara "loosens" Müller-Brockmann (`samBreak -.->|loosens| mb`). Supporting system anchor: NYCTA Graphics Standards Manual (Massimo Vignelli, Bob Noorda), the model for a token contract.

### R0 premortem: the inherited artifact, measured
- **What it is:** one 43 KB `index.html` that discovers stylesheets from the GitHub API of a different repository (`ThothDivision/CSS-BANK`), fetches each, and shows it in an iframe with generated samples (the "Selector Lab"), plus six stylesheets in the repository root.
- **Broken:** pointed at another repository, so in this repository it shows `LOAD ERROR` (HTTP 404 on its own stylesheet fetch, measured at 1280 × 800 and 375 × 812) and its built-in fallback lists five themes, not six (`defense-atlas.css` is missing from it).
- **Mobile Floor (`check_floor.py`, 360/390/430 px):** 9 of 12 hold; 15 touch targets under 44 px, 27 text nodes under 12 px, 18 failing rows on the M10 row.
- **First screen:** a tool shell with no graphic; the preview frame's bottom edge is at 884 px (1280 × 800) and 1433 px (375 × 812).
- **What it never did:** swap anything. A stylesheet written for another page's classes was shown against generated boxes, so the visitor could not see one design under six themes.
- **Frozen at R0 (function worth keeping):** browse the six themes, preview at three viewport sizes, inspect each sheet's own selectors, open its source, deep-link a theme (`?theme=`). All carried over (see M2 and M3).

### Frontier
| Candidate | Reached via | From anchor | Status |
|---|---|---|---|
| One token contract every theme maps onto, so one page can be re-skinned | NYCTA standards manual: one system, many applications | Vignelli, Noorda | TAKEN (M1) |
| Landing: the same page rendered six ways in one figure | Albers: a colour is only itself in context, so show it in context | Albers | TAKEN (M3, BREAK) |
| Swap, Compare and Native views in one lab | Grid rule: one frame, many contents | Müller-Brockmann | TAKEN (M2) |
| Reorganise: themes in `themes/`, generator in `_src/`, site in `site/` | Grid rule | Müller-Brockmann | TAKEN (M4) |
| Rewrite the six native sheets onto the contract | Samara loosens the grid | Samara | DEFERRED (out of scope: the native sheets are preserved as authored) |
| User-supplied stylesheet upload | Lab as a tool | none | DEFERRED (needs sandboxing; a follow-up) |

## 2. Decision Records

## Move M1: One token contract (KEEP-THE-RULE)
Depends on: none
Anchors: Stance: Thoughts on Design (Paul Rand) | Rule: Interaction of Color (Josef Albers) | Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann) | Counterpoint: Making and Breaking the Grid (Timothy Samara), dotted edge `loosens` from Müller-Brockmann
Intent: the six sheets target different DOMs, so they cannot be swapped for each other. Define 19 roles (`--t-*`); each theme maps each role onto its own custom property, a translucent value flattened over its background, a hand-set literal, or (for on-accent) the best-contrast of three candidates.
Formal argument: claim, one page can be re-skinned by any theme; grounds, every mapping is data in `_src/themes.py` and the build fails when a mapped variable is missing; warrant, Albers (a colour is only itself in context) needs the same context for all six, and Müller-Brockmann's grid needs one frame.
Alternatives rejected: (1) rewrite the six sheets onto one class set (destroys the originals; DEFERRED under Samara); (2) load each sheet against the specimen page (shows nothing, class names do not match).
Consequence: 28 of 114 values are set by hand and are the least certain part; they are labelled so on the Contract page.
Fence: a swap shows colour, radius and two font stacks, not the original project's page. Said on three pages.
Advanced pole: a live re-skin of one real-looking page from six unrelated sheets. Acceptable pole: a plain table of what each token is, per theme.
Frontier effect: opens M2 (views), M3 (landing), M4 (layout).

## Move M2: Three views in one lab (KEEP-THE-RULE)
Depends on: M1
Anchors: Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann) | Stance: Thoughts on Design (Paul Rand)
Intent: Swap (one page, pick a theme), Compare (two themes side by side, both pickers above), Native (the original sheet loaded whole in an iframe over a generated sampler, with the sheet downloadable). State lives in the URL hash so a view can be shared.
Formal argument: claim, the visitor can answer "what does it look like, and what is in the sheet"; grounds, three views share one rail and one inspector (token table with measured contrast); warrant, one frame, many contents.
Alternatives rejected: (1) a tab per theme (six views to learn); (2) a diff view of two sheets (answers a question nobody asked).
Consequence: the lab chrome must stay neutral so six themes read as the subject: night `#111215`, paper `#f5f4f1`, signal rebeccapurple `#663399` (`#b99be6` on dark), a real CSS keyword, chosen because the subject is CSS. The themes supply every other colour.
Advanced pole: Compare and Native in a static page. Acceptable pole: the old viewer's functions (browse, three widths, source, deep link) all kept.
Frontier effect: opens R1 findings on names and ARIA.

## Move M3: Landing, "One page. Six skins." (BREAK)
Depends on: M1, M2
Anchors: Breaker: Making and Breaking the Grid (Timothy Samara) | Rule: Interaction of Color (Josef Albers) | Counterpoint: Samara loosens Müller-Brockmann
Intent: the landing graphic is the lab's own subject: the same mini page six times on one grid, one per theme, each a link into the lab. It summarises the whole site (the other pages are Lab, Themes, Contract).
Formal argument: claim, the strongest proof that six themes are one page is to show them at once; grounds, tile bottom edge 756 px at 1280 × 800 and 721 px at 375 × 812, no sideways scroll; warrant, Albers.
Alternatives rejected: (1) a hero chart of selector counts (true, but a chart about sizes, not looks); (2) a single large specimen with a switcher (one theme at a time hides the point).
Consequence: on phones the mini tile is trimmed (nav, paragraph, input, third chip hidden) to stay above the fold.
Fence: the grid of six equal tiles is the rule being kept; the break is that the tiles are not equal in colour, the page is dark where the themes are light.
Advanced pole: six skins at once. Acceptable pole: each tile has a name, a mode, and an "Open" cue (arrow only on phones).
Frontier effect: tile legibility objections (R1).

## Move M4: Reorganise (KEEP-THE-RULE)
Depends on: none
Anchors: Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann)
Intent: sheets to `themes/` (byte-identical, checked with `cmp` against the first commit), generator in `_src/`, static site in `site/`, a root redirect, the Shadw and Vercel files, a root-anchored `.vercelignore`.
Alternatives rejected: leaving the six files in the repository root (the old layout; mixes content and the page).
Consequence: `check.py` fails if a native copy drifts from `themes/`, if the printed figures drift, or if any path is too long for Shadw's ustar packer.

## Move M5: Post-panel fixes (ADAPT)
Depends on: M1, M2, M3
Intent: the R1 findings resolved below. Applied after the round and measured, not re-judged.

## 3. Panel Reports

### Panel, WHOLE, round R1 (artifact examined: `site/` at the first full build, screenshots and `_src/` source)
| Critic | Anchor used | Observed in the work | Verdict | Requested change |
|---|---|---|---|---|
| Critic: Usability (Krug) | Don't Make Me Think | Five-second test passes; probe traced Defense Atlas tile to `[data-theme="defense-atlas"]` in `themes.css`; "Native" segment beside a "Native CSS" button; clipped table; Theme B below A's preview on a phone; tiles not obviously clickable | OBJECT | Rename the button, add a scroll cue, put both selectors above, add an Open cue |
| Critic: Provocateur (Debord) | The Society of the Spectacle, theses 1 and 4 | "Sampled as written" while 48 of 115 classes are drawn; override statement incomplete; "by hand" label wrong for DevFabric surface; on-accent "chosen" not counted; 741 method unstated; "type" is two stacks | OBJECT | Reword each claim to what is drawn and computed |
| Critic: Inclusion (Mace) | Principles of Universal Design | Selected state by fill only; `aria-label` on divs; `role=tab` without panels; "Copied" not announced; `</main>` closes early; six identical h3 in tiles; dead `href="#"`; focus ring on light specimen | OBJECT | Plain toggle buttons with `aria-pressed`, forced-colours rule, announce copy, fix landmarks |
| Critic: Evidence (Cairo) | How Charts Lie | Independent recount reproduced per-theme counts, 205 KB and 19 roles; 741 is a sum (637 distinct); DevFabric surface is a composite; four font stacks truncated; "7 of 8" is text on background only; one sheet has a dark block the lab never reads | OBJECT | State the basis, relabel, show full stacks, add pairs, name the unread block |
Statements of meaning: the lab says "one page, six skins; the originals untouched".
Artist questions: not asked (lean run).
Critic questions: none filed.
Opinions: as the table.
Andon pulled: no. Seat sources: Mace read source only (her browser could not reach the local server), so her focus-ring finding F10 was verified by my own Tab screenshot, below.

#### Resolutions, round R1
| Seat | Finding | Resolution |
|---|---|---|
| Krug: "Native" segment vs "Native CSS" button | ADAPT (M5): button renamed "Download sheet" |
| Krug: themes table clipped, no cue | ADAPT (M5): scroll shadows on the table wrapper |
| Krug: Compare mobile, Theme B below A | ADAPT (M5): both selectors above both specimens (one column on phones, selectors adjacent) |
| Krug: tiles not obviously clickable | ADAPT (M5): visible "Open →" cue, arrow only on phones (a wrapped label made the grid uneven at 375) |
| Mace: selected tab by fill only | ADAPT (M5): bottom bar and bold on the pressed view; `forced-colors` rule |
| Mace: `aria-label` on a plain div | ADAPT (M5): groups get `role="group"`; the contrast chips lose the label |
| Mace: `role=tab` without panels | ADAPT (M5): plain buttons with `aria-pressed` |
| Mace: "Copied" not announced | ADAPT (M5): written into `#live` |
| Mace: `</main>` closes early | ADAPT (M5): `<main>` wraps the splash and the explainer |
| Mace: six identical h3 in tiles | ADAPT (M5): tile content is `aria-hidden`, tile name carries theme and mode, mini heading is a `div` |
| Mace: mode dropped on phone | ADAPT (M5): in the link's accessible name |
| Mace: dead specimen link and controls | ADAPT (M5): note above the specimen, link is a span, specimen controls leave the tab order (0 focusable measured) |
| Mace: focus ring on the light specimen unverified | OVERRULE (premise refuted: the specimen controls are now out of the tab order; the ring on the lab's own controls measured `3px solid` plus a two-ring shadow in a Tab screenshot at Docs Green) |
| Debord: "sampled as written" | ADAPT (M5): says what is drawn: plain elements and up to 48 single-class selectors, whole sheet loaded |
| Debord: "only override is scrolling" | ADAPT (M5): names scrolling, spacing and the sample grid |
| Debord: DevFabric surface "by hand" | ADAPT (M5): "flattened from --bg-card", and the count is 28 |
| Debord + Cairo: on-accent shown "chosen", not counted | ADAPT (M5): "chosen by contrast", stated on the Themes page |
| Debord + Cairo: "741" basis | ADAPT (M5): 741 is a per-sheet sum; 637 distinct; method printed on the Themes page |
| Debord: "type" is two stacks | ADAPT (M5): "17 colour and radius values and 2 font stacks; no sizes or weights" |
| Cairo: font stacks truncated | ADAPT (M5): full values shown |
| Cairo: "7 of 8" is text on background only | ADAPT (M5): ten pairs, adding muted on surface and on bg2; Docs Green is 7 of 10 and says so |
| Cairo: unread `[data-theme="dark"]` block | ADAPT (M5): named on the Contract page ("What the lab reads") |

## 4. Anchor Ledger
| Anchor | Role | Status | Evidence | Note |
|---|---|---|---|---|
| Thoughts on Design (Paul Rand) | Stance | KEEP | the lab asks one question of every theme; survived Debord's "the sample stands in for the sheet" by saying what is sampled | |
| Interaction of Color (Josef Albers) | Rule | KEEP | six themes shown in the same context on the landing | |
| Grid Systems in Graphic Design (Josef Müller-Brockmann) | Rule | KEEP | one frame, three views; survived Krug's Compare finding by moving both selectors above | |
| Making and Breaking the Grid (Timothy Samara) | Breaker | KEEP | the landing is a grid of six unequal skins | dotted edge to Müller-Brockmann applied (M3); rewriting the native sheets onto the contract DEFERRED |
| NYCTA Graphics Standards Manual (Vignelli, Noorda) | System | KEEP | one contract, many applications (M1) | |

## 5. Compliance Check
- [x] Tooling inventory: `pick_panel.py`, sub-agents (one per seat, verdicts filed to `panel2/`), headless Chromium via Playwright, `check_floor.py`, `_src/check.py`; no graph tool, so the Frontier is a table and the graph is not rendered.
- [x] Mode Adaptive (a tool people use); run type Full (a revamp, function frozen at R0 and carried over); cost lean.
- [x] Panel from `pick_panel.py`: Krug, Debord, Mace, Cairo, dotted pair Krug and Debord. Model per seat: Haiku. Bound: one WHOLE round, fixes measured afterwards.
- [x] Seed with exact labels and one dotted counterpoint; Frontier above.
- [x] Mobile Floor: R0 9 of 12 on the inherited page; final 12 of 12 at 360, 390 and 430 px (`check_floor.py --web site`). A real phone was not available.
- [x] Shadw and Vercel files: root and inner `vercel.json`, `fluid.json`, root redirect, root-anchored `.vercelignore`, absolute `og:image` on `https://css-bank-theme-lab.shadw.app`; checked by `check.py`. The address is a guess: the repository name has underscores, which a hostname cannot, so I chose the hyphenated form. Not verified live.
- [x] Palette from the topic: rebeccapurple signal; every other colour comes from the six themes; contrast measured.
- [x] Landing graphic summarises the site and is complete on the first screen: bottom edge 756 px at 1280 × 800, 721 px at 375 × 812, no sideways scroll.
- [x] BREAK taken: M3.
- [x] Every OBJECT resolved (table above). Dependents reopened: M2 and M3 reopened by the Krug and Mace findings and fixed in M5.
- [ ] S2 not met (no round after the fixes). [ ] S3 not met (no quiet second round). [x] S1: no OPEN items. [x] S5: the one dotted edge is applied (M3) and the rewrite it offers is DEFERRED with a reason. S4: the push on the landing (an "Open" cue, then arrow-only on phones) was measured: bottom edge 740 px, then 721 px at 375 × 812.
- [x] Figures re-measured at the final state (after the last edit): per-theme selectors 248/54/112/97/54/176 = 741 sum, 637 distinct, 205 KB, 28 of 114 hand-set, contrast pairs 10 each with Docs Green 7 of 10; `check.py` recomputes each and fails on drift.
- [x] Double loop below.
- Skipped or not met: a second panel round; a real phone; screen reader and forced-colours use (the rule is written, not seen); the Mace seat read source only; Cairo did not measure on a phone; the DADA graph was not rendered; the scroll-shadow cue on the Themes table was added but not looked at on a real device.

**Double loop.** The graph served the landing (Albers, Samara) but offered nothing on *claims about a sample*: Debord and Cairo both found that the first draft said more than it drew. Amendment: add an anchor for "state what the sample is" (a Rule node from Tufte's data-ink and omitted-basis principle) and seat Cairo from R0, not only for the figures. The criterion (MAYA) held; the panel was lean, so the fixes are unjudged.
