# DESIGN-LOG: California Real Estate Investment (legacy theming)

Run: DADA, Full (a makeover of an existing artifact: its look, structure and pages may change; its function, the colour variable names and the light and dark idea are the frozen part), Adaptive, lean cost. Brief (the person's words): "real esate acompany with a legacy theming dada run push mian". I read "legacy theming" as: keep the original page's own CSS-variable theming mechanism and its blue and orange as a theme, and extend it to several themes. That reading is mine and was not confirmed with the person.

## 1. Traversal Plan

**Mode:** Adaptive: a company-style site people browse and choose a look on. **Run type:** Full. **Cost:** lean: five Haiku seats chosen by `pick_panel.py` (it asked for eight; lean takes the required ones), one WHOLE round, fixes measured afterwards. A Bounded run: S2 and S3 will not be met and the log says so.
**Tooling:** `pick_panel.py`, sub-agents (one per seat, verdicts filed to a panel directory), headless Chromium via Playwright, `check_floor.py`, `measure.py`, Pillow for pixel contrast, `_src/check.py`. No graph tool; the Frontier is a table.
**Seed (labels copied from `references/anchor-graph.md`):** Stance: Thoughts on Design (Paul Rand) → Rule: Interaction of Color (Josef Albers) → Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann) → Breaker: Complexity and Contradiction in Architecture (Robert Venturi); dotted counterpoint `venturi1 -.->|less is a bore answers| mies`: Rule: Less Is More (Ludwig Mies van der Rohe).

### Pages (inventory before the first move)
Home, Properties, Themes, About (with the notice), 404. A single page was the inherited shape; it is split because the content is four different jobs (choose a look, browse, understand the mechanism, read the notice).

### R0 premortem: the inherited artifact, measured
- **What it was:** one 3 KB `index.html`, one `styles.css`, one `script.js` with a Toggle Theme button that flips `body.dark`; `Inter` named but never loaded; no Shadw files; no favicon, og tags or notice beyond a closing disclaimer.
- **Mobile Floor (`check_floor.py`, 360/390/430):** 8 of 12 hold; page scrolls sideways (178 px at 430), 4 targets under 44 px, 4 under 24 px, 8 contrast rows failing.
- **Claims:** "fully compliant with all regulatory standards", "solid returns", "carefully vetted" and "transparency, compliance" with nothing behind them; the disclaimer is the last block of the page.
- **Contrast:** white header text on the gradient's light end `#2196f3` is 3.1:1; the orange `#ff8f00` on white is 2.3:1.
- **First screen:** a blue bar and two lines of text; no graphic.
- **Frozen at R0 (worth keeping):** the blue and orange palette and its seven variable names; light and dark; a single stylesheet with custom properties. All carried over (M1).

### Frontier
| Candidate | Reached via | From anchor | Status |
|---|---|---|---|
| Keep the original's variable names as "the legacy contract" and let themes redefine them | Rand: one idea, kept legible | Thoughts on Design | TAKEN (M1) |
| Four themes from California building eras, each with its own hue, shown as houses on one street | Albers: a colour is itself in context | Interaction of Color | TAKEN (M2, BREAK: the page changes under the visitor) |
| Pages, grid, filters by era and region | Müller-Brockmann: one grid, many contents | Grid Systems | TAKEN (M3) |
| Counterpoint: the plain, unornamented page the original was | Mies: less is more, answered by Venturi's "less is a bore" | Less Is More | TAKEN (M4: Legacy stays the default; the eras are opt-in) |
| Real contact form, listings feed, maps | none | none | DEFERRED (out of scope: the brief is a themed demo; real data would need real data and a regulated-offer review) |
| A user-supplied theme builder | the lab idea | none | DEFERRED (a follow-up) |

## 2. Decision Records

## Move M1: The legacy contract (KEEP-THE-RULE)
Depends on: none
Anchors: Stance: Thoughts on Design (Paul Rand) | Rule: Interaction of Color (Josef Albers) | Counterpoint: Less Is More (Ludwig Mies van der Rohe), dotted edge from Complexity and Contradiction in Architecture (Robert Venturi)
Intent: a theme is a block of the original page's own CSS variable names, set on `<html>` (`data-theme`, `data-mode`), with `body.dark` still working. Legacy (the original blue and orange) stays the default; the four era themes are opt-in.
Formal argument: claim, the original mechanism is enough to carry five themes; grounds, one `themes.py` generates every block and `check.py` measures 110 text and background pairs from the same data; warrant, Rand (one idea, kept legible) and Mies (the plain default is kept, not decorated away).
Alternatives rejected: (1) a new token system with new names (discards the "legacy" the brief names); (2) four separate stylesheets swapped by `<link>` (flashes and drifts).
Consequence: the original failed contrast in two places (white on `#2196f3` 3.1:1, orange on white 2.3:1), so Legacy differs from the original in four stated ways (Themes page).
Fence: the original's `body.dark` rule exists because the page needed a dark mode on one class; it is kept as an alias.
Advanced pole: five themes from one variable set. Acceptable pole: the original page is unchanged in `legacy/` and its colours are the default.
Frontier effect: opens M2, M3.

## Move M2: One street of four era houses (BREAK)
Depends on: M1
Anchors: Breaker: Complexity and Contradiction in Architecture (Robert Venturi) | Rule: Interaction of Color (Josef Albers)
Intent: the first screen is a street of four houses, one per building era, each drawn in that era's own colours on a fixed California dusk panel; choosing one re-themes the whole site. The graphic is the control and the site's whole contents (the four eras are the four themes and the four property groups).
Formal argument: claim, the theming is the site's subject, so it is the first screen; grounds, house row bottom 597 px at 1280 × 800 and ground strip bottom 665 px; at 375 × 812 the strip ends at 794 px; warrant, Albers (a colour is itself only in context: the page changes under the visitor).
Alternatives rejected: (1) a hero photograph of California property (stock, and a claim about real property); (2) a theme-picker row of swatches (loses the era as a thing you can see).
Consequence: the dusk panel is fixed so the era colours keep their strength whichever theme is on; its text is measured separately (ten fixed pairs in `check.py`).
Fence: Venturi's complexity is the contradiction that the visitor chooses the company's look; the rule being broken is that a company's brand is fixed.
Advanced pole: the site's identity is switchable. Acceptable pole: Legacy loads first, and Home, Properties, Themes and About are plain pages.
Frontier effect: house legibility (R1).

## Move M3: Pages and the properties browser (KEEP-THE-RULE)
Depends on: M1
Anchors: Rule: Grid Systems in Graphic Design (Josef Müller-Brockmann)
Intent: Home, Properties (nine illustrative properties, filtered by era and region, filter kept in the address), Themes, About with the notice, 404; one header, theme bar and footer.
Alternatives rejected: a single page (the inherited shape; four jobs in it); a contact form (collects personal data; the notice says the site collects nothing).
Consequence: every page carries the demo strip and footer; `check.py` fails a page without them.

## Move M4: Claims removed (KEEP-THE-RULE, the Mies counterpoint)
Depends on: M3
Anchors: Counterpoint: Less Is More (Ludwig Mies van der Rohe)
Intent: remove "fully compliant with all regulatory standards", "solid returns" and "carefully vetted"; no prices, yields or addresses; say it is a demo on every page.
Consequence: the demo has less to say than a real company page would; that is the point of the notice.

## Move M5: Post-panel fixes (ADAPT)
Depends on: M1 to M4
Intent: the R1 findings, resolved below; applied after the round and measured, not re-judged.

## 3. Panel Reports

### Panel, WHOLE, round R1 (artifact examined: `site/` at commit 6ef3248, screenshots, `_src/`)
| Critic | Anchor used | Observed in the work | Verdict | Requested change |
|---|---|---|---|---|
| Critic: Usability (Krug) | Don't Make Me Think | five-second test passes on identity; the route to the listings was hidden until a house was picked; houses read as captions; headline is a riddle; card art repeats | OBJECT | show the link on load, cue the houses, state the offer, vary the art |
| Critic: Provocateur (Debord) | The Society of the Spectacle | "legacy" is partly a label (no `--header-bg`, `body.dark` gone); copy claims more than drawn ("the whole page changes", properties "below"); privacy and contrast wording over-broad | OBJECT | make legacy real or say less; fix nine pieces of copy |
| Critic: Inclusion (Mace) | The Principles of Universal Design | stale hash empties the list; no dark toggle on phone home; focus ring on the blue header unmeasured; house button names an action; five identical h3 | OBJECT | fix each |
| Critic: Evidence (Cairo) | How Charts Lie | independent recompute reproduces 110 of 110 pairs, 47.7, 3.1:1, 2.3:1, counts and legacy byte-identity; but the dusk panel colours are outside the 110 pairs; evidence cites scripts not in the repo; hue check mislabelled | OBJECT | add the dusk pairs, scope the claims, relabel |
| Critic: Social (Papanek) | Design for the Real World | demo labelling is thin for a money page; no inputs for a money decision; theming is styling | OBJECT | state offer and risk above the fold; add figures; notice in body type |
Statements of meaning: one street, four eras; the site wears the one you pick.
Artist questions: not asked (lean run).
Critic questions: none filed.
Opinions: as the table.
Andon pulled: no. Seat sources: Mace could not open the pages in a browser (her request to `127.0.0.1` returned 405) and read source and screenshots; Cairo recomputed with her own script.

#### Resolutions, round R1
| Seat | Finding | Resolution |
|---|---|---|
| Krug: route to listings hidden until a house is picked, cut at the fold | ADAPT (M5): "Browse the properties" is on load in the ground strip (bottom 653 px at 1280 × 800, 788 px at 375 × 812) |
| Krug: houses read as captions | ADAPT (M5): a visible instruction, "Choose a house to re-theme the whole site", above the street |
| Krug: headline is a riddle, business named only in the brand | ADAPT (M5): an eyebrow line and a lede say what the site is above the headline's fold |
| Krug: cards 1-2 and 3-4 show identical art | ADAPT (M5): second and third cards of an era are mirrored on a different dusk tint |
| Debord: Legacy is a label: no `--header-bg`, `body.dark` gone | ADAPT (M5): every theme emits `--header-bg`; `body.dark` switches dark mode again; the Legacy dark primary and secondary are the original's; `check.py` asserts the original values in `legacy/` |
| Debord: deviations paragraph omits changes | ADAPT (M5): the four differences are listed with their computed ratios |
| Debord: "the whole page changes" | ADAPT (M5): "the page's colours, type and corners change; this dusk panel stays" |
| Debord: "filed by era below" with no cards on Home | ADAPT (M5): "Properties are filed by era" on the Properties page |
| Debord: "stores one thing" and "collects nothing" | ADAPT (M5): two settings named; `check.py` fails on a form, an outside link or a network call |
| Debord + Cairo: "every text and background pair" | ADAPT (M5): scoped to 11 pairs per theme and mode, plus four fixed dusk pairs checked in `check.py` |
| Debord: README gives a live address that returns 502 | ADAPT (M5): README says intended address |
| Debord + Cairo: check_floor.py and the pixel samples are not in the repo | ADAPT (M5): the repo's own claims rest on `check.py`; the floor and pixel figures are logged here as measured with DADA's tools, which are not in this repo |
| Debord: "legacy theming" read as colour variables, unconfirmed | DEFERRED: the reading is stated at the top of this log and in the reply; only the owner can confirm |
| Mace: stale filter hash gives an empty list | ADAPT (M5): unknown era and region values are dropped on read; `#era=bogus&region=Coast` now shows 3 of 9 with Coast checked |
| Mace: no theme select or dark toggle on phone home | ADAPT (M5): a Dark mode button in the ground strip on phones; the theme itself is chosen with the houses |
| Mace: focus ring on the blue header | ADAPT (M5): a white 3px ring with a header-coloured gap on the header; measured `rgb(255, 255, 255)` outline, 8.6:1 against `#0d47a1` |
| Mace: house button names an action | ADAPT (M5): the name is the era and its years; the group is labelled by the instruction line |
| Mace: five identical h3 on the Themes page | ADAPT (M5): each reads "<theme> specimen" |
| Cairo: the dusk panel's colours are unchecked | ADAPT (M5): ten fixed dusk pairs in `check.py`, each required to appear in `style.css` |
| Cairo: the hue check is mislabelled | ADAPT (M5): relabelled "the five declared theme hues" |
| Papanek: investor audience assumed | OVERRULE (premise refuted: the site names no audience; it says on every page that it is a demonstration) |
| Papanek: state offer and risk above the fold | ADAPT (M5): the eyebrow says "demo company site, not an offer" above the headline; there is no investment, so no risk to describe |
| Papanek: no price, yield or minimum | OVERRULE (premise refuted: the notice says the properties have no prices or returns; adding figures would fabricate returns on a site that looks like a company) |
| Papanek: notice in body-size type above the cards | ADAPT (M5): a bordered notice at body size above the filters |
| Papanek: properties below the fold on phone | OVERRULE (premise refuted: the properties link is on the first screen at both sizes; the First screen rule makes the graphic the subject) |
| Papanek: theming is styling, not use | OVERRULE (the brief is theming; the themes also give a dark mode and a serif or sans choice; recorded as a disagreement) |

## 4. Anchor Ledger
| Anchor | Role | Status | Evidence | Note |
|---|---|---|---|---|
| Thoughts on Design (Paul Rand) | Stance | KEEP | one mechanism, kept legible; survived Debord's "legacy is a label" by making the original names real | |
| Interaction of Color (Josef Albers) | Rule | KEEP | a theme is seen in context on the whole page; the dusk panel keeps era hues constant | |
| Grid Systems in Graphic Design (Josef Müller-Brockmann) | Rule | KEEP | one header, theme bar and footer on five pages | |
| Complexity and Contradiction in Architecture (Robert Venturi) | Breaker | KEEP | the company's look is the visitor's choice; survived Krug's "houses read as captions" by adding a cue | |
| Less Is More (Ludwig Mies van der Rohe) | Counterpoint (dotted from Venturi) | KEEP | Legacy loads first; unsupported claims removed (M4) | applied |

## 5. Compliance Check
- [x] Tooling inventory: `pick_panel.py`, sub-agents (one per seat, verdicts filed to `panel3/`), headless Chromium via Playwright, `check_floor.py`, `measure.py`, Pillow pixel sampling, `_src/check.py`. No graph tool, so the Frontier is a table and the graph is not rendered.
- [x] Mode Adaptive (a company-style site people browse); run type Full (a makeover; function and variable names frozen); cost lean.
- [x] Panel from `pick_panel.py`: it asked for eight seats; I seated five, the required ones (Debord, Mace, Cairo, Papanek for a money page) plus Krug, all Haiku, one round. Not seated: Shklovsky, Holmes, Munari. Dotted pair: Krug and Debord. Bound: one WHOLE round, fixes measured afterwards.
- [x] Seed with exact labels and one dotted counterpoint; Frontier above.
- [x] Run type: Full; no freeze broken (the seven variable names and the light and dark idea kept).
- [x] Mobile Floor: R0 on the inherited page 8 of 12 (sideways scroll 178 px at 430, 4 targets under 44 px); final 12 of 12 at 360, 390 and 430 (`check_floor.py --web site`, run after the last edit). A first run read gradient backgrounds as white and failed M10 (11 rows); solid fallback colours were added under the gradients and the probe then read real values. Pixel sampling with text hidden, four states (Legacy light at 1280 and 375, Craftsman dark at 1280, Contemporary dark at 375): no text under its need except two artefacts (the gold check glyph in a pseudo-element, and a wrapper span that contains a filled button). No sideways scroll at 360, 390, 430 and 768 on five pages. A real phone was not available.
- [x] Shadw and Vercel files: root and inner `vercel.json`, `fluid.json`, root redirect, root-anchored `.vercelignore`, absolute `og:image` on `https://realestatedemo-legacy.shadw.app`; checked by `check.py`. The address is the repository name in lower case, as the DADA rule says; not verified live (it returned 502 before this push).
- [x] Palette from the topic: California building eras (Craftsman moss and copper, Spanish terracotta and Talavera blue, Mid-century mustard and teal, Contemporary glass blue) plus the original's blue and orange; min pairwise ΔE76 between the five theme hues 47.7 (≥ 30); 110 of 110 text pairs at 4.5:1 and ten fixed dusk pairs, light and dark; no meaning by colour alone (house names, a check on the selected house and the selected chips).
- [x] Landing graphic summarises the whole site (four eras = four themes = four property groups) and is complete on the first screen: house row and ground strip bottom 665 px at 1280 × 800 and 794 px at 375 × 812; no sideways scroll.
- [x] BREAK taken: M2. [x] Decision Record before each move. [x] Every OBJECT resolved (table above); dependents of M1 and M2 reopened and fixed in M5.
- [ ] S2 not met (no round after the fixes). [ ] S3 not met. [x] S1: Frontier items are TAKEN or DEFERRED with a reason. [x] S5: the one dotted edge (Venturi to Mies) is applied (M4). [ ] S4 not performed: no separate escalation of the Breaker after the panel; the lean bound stopped the run.
- [x] Figures re-measured at the final state, after the last edit: nine properties (nine cards), five themes, four houses, 110 of 110 pairs, ten dusk pairs, ΔE 47.7, 3.1:1 and 2.3:1 and 2.2:1, all recomputed by `check.py`, which exits non-zero on drift.
- [x] Double loop below.
- Skipped or not met: a second panel round; a real phone; screen-reader and forced-colours use (the rule is written, not seen); the Mace seat could not open the pages in a browser; a keyboard walk of every state; the live Shadw address; the DADA graph was not rendered; S2, S3, S4.

**Double loop.** The graph served the landing and the theming (Albers, Venturi, Mies) but offered nothing on *what a demonstration site may claim*: the panel's longest list was copy that said more than the page did, and a money-page seat (Papanek) and a claims seat (Debord) pulled in opposite directions on whether to add figures. Amendment: add a Rule anchor for "a demo states what it is and invents no figures" and seat Debord and Cairo from R0. The criterion (MAYA) held; the panel was lean, so the fixes are unjudged.
