# Traceability

Maps stated requirements/goals to verification status. Updated at each milestone
council review (see `AGENTS.md` § Milestone review process). Not a substitute for
`ISSUES.md` — this tracks *closure of stated requirements*, `ISSUES.md` tracks
*defects and deferred work*.

Status values: `Met`, `Partial`, `Not started`, `Deferred` (explicitly out of scope for the milestone that recorded it, not merely unstarted — see M6-6).

**Path note:** Milestones 0–2 below predate the Milestone 3 restructure and
refer to `index.html`, `css/`, `js/`, `data/`, `source/`, `tools/`, and
`docs/` at the repository root — accurate at the time each was written. As
of Milestone 3, the world-history project (and those paths) live under
`projects/world-history/`; see the Milestone 3 section. Historical entries
are left as originally recorded rather than rewritten. This also applies to
`README.md` section citations below (e.g. "README.md § Recommended site
structure", "§ Data authority", "§ core idea"): that content moved wholesale
to `projects/world-history/README.md` in Milestone 3 — the root `README.md`
today only has `## Structure` and `## Projects` sections. Follow the cited
section name into `projects/world-history/README.md` instead.

---

## Milestone 0 — Repository reset & data intake

Goal (`AGENTS.md` Phase 0 / `IMPLEMENTATION_PLAN.md` Phase 0): replace disposable
repo contents with a clean project structure and bring the source workbook in.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M0-1 | Recommended site structure in place (`index.html`, `css/`, `js/`, `data/`, `source/`, `tools/`, `docs/`) | README.md § Recommended site structure | Met | Directories created; docs moved into `docs/`; workbook moved into `source/` |
| M0-2 | Docs readable from paths `AGENTS.md`/README point to | AGENTS.md § Read first | Met | `docs/STATUS.md`, `docs/DATA_MODEL.md`, `docs/VISUALIZATION.md`, `docs/IMPLEMENTATION_PLAN.md` now exist at those paths |
| M0-3 | No disposable/unrelated content remains | README.md § Purpose ("current contents disposable") | Met | Portfolio-template `index.html`/`static/`, `HotelList.txt`, `chat_log.md` removed |
| M0-4 | Excel workbook present as source of truth | README.md § Data authority | Met | `source/world_history_chart_dataset_v2.xlsx` added |
| M0-5 | Workbook row counts match documented counts | docs/STATUS.md | Met | Verified: Boxes 198/198, SEAIs 83/83, Population 390/390, Regions 89/89 |
| M0-6 | No production backend/DB/auth/API keys introduced | AGENTS.md § Project intent | Met | Reset introduced only static assets and docs |

### Data validation spot-checks (informational, feeds Phase 1 `validate_data.py`)

| Check | Result |
|---|---|
| Duplicate `box_id` | none found (198 unique) |
| `start_year <= end_year` | holds for all rows with both years present |
| `color_hex` matches `#RRGGBB` | all 198 valid |
| `box_id` confidence vocabulary in use | `High`, `Medium` |
| Duplicate `seai_id` | none found (83 unique) |
| Orphan `SEAIs.box_id` (no matching Box) | none |
| Orphan `Population.box_id` (no matching Box) | none |
| TODO placeholder URL count | Boxes 198/198, SEAIs 83/83 (expected — see ISSUE-002) |
| `Population.population` filled | 0/390 (expected — see ISSUE-003) |
| Duplicate `Regions.region_id` | 5 groups repeat by design, one row per country (see ISSUE-001) |

### Milestone 0 council review

Reviewed 2026-09-06 against commit `3f84688`: data integrity PASS, static-site
architecture/constraints PASS, process & documentation consistency
PASS_WITH_MINOR_ISSUES (wording/process nits, no gatekeeper findings — see
`ISSUES.md` § Milestone council reviews). Merged to `main`.

## Milestone 1 — Data build pipeline

Goal (`docs/IMPLEMENTATION_PLAN.md` Phase 1): convert the Excel workbook to
validated JSON, failing the build on structural problems and warning on
content-quality issues.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M1-1 | Build script reads `source/*.xlsx`, writes `data/*.json` | README.md § Data authority, IMPLEMENTATION_PLAN.md Phase 1 | Met | `tools/build_data.py`; run produces `data/{boxes,seais,population,regions}.json` |
| M1-2 | Fails on duplicate IDs | IMPLEMENTATION_PLAN.md Phase 1 | Met | `wh_data.py` `validate_boxes`/`validate_seais`/`validate_population`; verified against an injected duplicate `box_id` (exit 1, no output written) |
| M1-3 | Fails on broken foreign keys | IMPLEMENTATION_PLAN.md Phase 1 | Met | `SEAIs.box_id`/`Population.box_id` checked against `Boxes`; verified via injected corruption (cascading FK errors correctly detected) |
| M1-4 | Fails on malformed years | IMPLEMENTATION_PLAN.md Phase 1 | Met | numeric-type check on all year fields |
| M1-5 | Fails on invalid population ranges | IMPLEMENTATION_PLAN.md Phase 1 | Met | `population > 0`, `low <= population <= high` |
| M1-6 | Fails on unknown relation types | IMPLEMENTATION_PLAN.md Phase 1 | Not started | No `Links` table exists yet (tracked as ISSUE-004); nothing to validate until Phase 3 |
| M1-7 | Warns on TODO URLs, missing population, low-confidence records, suspicious dates | IMPLEMENTATION_PLAN.md Phase 1 | Met | Verified: real workbook run produces exactly 671 warnings (198 Box + 83 SEAI TODO URLs, 390 unfilled Population rows), 0 errors |
| M1-8 | `data/*.json` reproducible from `source/*.xlsx`, never hand-edited | AGENTS.md § Source of truth | Met | `data/README.md` states the rule; build overwrites deterministically on every run |
| M1-9 | No runtime Python — build-time only | AGENTS.md § Project intent | Met | `tools/` scripts run only at build time; no Python referenced from `index.html`/`js/` |

### Milestone 1 council review

Reviewed 2026-09-06 against commit `74459d7`: data integrity PASS, static-site
architecture/constraints PASS, process & documentation consistency
PASS_WITH_MINOR_ISSUES (a misfiled issue entry and two stale-docs nits, no
gatekeeper findings — see `ISSUES.md` § Milestone council reviews). Merged to
`main`.

## Milestone 2 — Minimal static application

Goal (`docs/IMPLEMENTATION_PLAN.md` Phase 2): a genuinely interactive first
slice on top of Phase 1's generated JSON — separate data loading, state
management, and rendering; select a box and see an inspector; at least one
filter.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M2-1 | Data loading is a separate module from rendering/state | IMPLEMENTATION_PLAN.md Phase 2 | Met | `js/data.js` only fetches/indexes; no DOM references |
| M2-2 | State management is a separate, minimal module | IMPLEMENTATION_PLAN.md Phase 2 | Met | `js/state.js`: `createStore()` (get/set/subscribe), no rendering logic |
| M2-3 | Runs as a static site with no build step | AGENTS.md § Project intent | Met | Plain ES modules loaded via `<script type="module">`; no bundler |
| M2-4 | Select a historical box | README.md § core idea, V1-5 | Met | Box list items are `<button>`s; click toggles `selectedBoxId` |
| M2-5 | Updates an inspector | README.md § core idea, V1-6 | Met | `renderInspector` shows name/dates/region/span/confidence/notes/url/SEAIs |
| M2-6 | At least one region filter | README.md § core idea, V1-7 | Met | `region-filter` `<select>` populated from `regionGroups()`, filters the list |
| M2-7 | Interactive marks don't require hover; keyboard-accessible | AGENTS.md § accessibility | Met | Real `<button>` elements (native click + Enter/Space + Tab focus); `:focus-visible` style in `css/history.css` |
| M2-8 | Color is not the sole encoding for selection state | AGENTS.md § accessibility | Met | Selected item also gets bold text + a checkmark (`::before`), not just background color |
| M2-9 | Runtime behavior verified, not just claimed | Process norm established during Milestone 1 (not yet written into AGENTS.md) | Partial | Node (built-in fetch) against a local static server + a minimal DOM stub: `loadAllData`/`regionGroups` against real `data/*.json`, `createStore` pub-sub semantics, full `app.js` wiring (click-to-select, filter narrowing, selection-clear-on-filter-change) — verification performed and independently reproduced by the Milestone 2 data-integrity/architecture council reviewers, but not captured as a committed, repeatable test file (see ISSUE-009) |

### Milestone 2 council review

Reviewed 2026-09-06 against commits `7511bee`/`3881455`: data integrity
PASS_WITH_MINOR_ISSUES, static-site architecture/constraints & accessibility
PASS, process & documentation consistency PASS_WITH_MINOR_ISSUES. No
gatekeeper findings; a real sort-order bug and an unhandled-rejection gap
were fixed inline, `js/README.md`/`docs/STATUS.md` refreshed, two new minor
issues tabled (ISSUE-009, ISSUE-010) — see `ISSUES.md` § Milestone council
reviews. Merged to `main`.

## Milestone 3 — Site restructure

Goal (user request, relayed 2026-09-06): make the repository root a modest
personal landing page for erikson1970, move the World History Explorer to
live under `projects/world-history/`, and put the site in a shape that
supports adding further projects later — without breaking the existing
project or losing its history.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M3-1 | World History Explorer fully relocated to `projects/world-history/` with no broken internal paths | User request | Met | Whole tree moved as one `git mv` commit (`121b4ff`, git-detected 100% renames); internal relative references between `index.html`/`css/`/`js/`/`data/` are unaffected since the whole subtree moved together |
| M3-2 | Root becomes a modest personal landing page (Viking/Nordic/French-themed), not the world-history project | User request | Met | New root `index.html` + `css/site.css`: navy/forest-green ground, gold/bronze accents, serif display headings, CSS-only knotwork divider, user's verbatim bio copy |
| M3-3 | Root design supports future project expansion | User request | Met | `.project-list`/`.project-card` pattern designed for repeated `<li>` entries; root `README.md` documents adding a `projects/<name>/` directory per new project |
| M3-4 | Moved project verified functional at its new nested path | Process norm (established Milestone 1/2) | Partial | Local static server + `curl` against `projects/world-history/`, `css/history.css`, `js/app.js`, `data/boxes.json` (independently reproduced by the Milestone 3 path/link-integrity council reviewer); `python3 tools/validate_data.py` run from `projects/world-history/` (671 warnings, 0 errors, unchanged — independently reproduced); a Node `loadAllData()` run against the moved JSON was also performed (198/83/390/89 rows, unchanged) but, like the Milestone 2 runtime checks (see M2-9, ISSUE-009), was not captured as a committed, repeatable test file — downgraded from Met to Partial for this sub-claim during Milestone 3 reconciliation |
| M3-5 | `ISSUES.md`/`TRACEABILITY.md` kept shared at repository root, one continuous history | User request (explicit choice over per-project split) | Met | Neither file moved; both got a "Path note" explaining pre-Milestone-3 entries reference now-superseded root-relative paths |
| M3-6 | `AGENTS.md`/`README.md` updated to describe the new structure | Process norm (docs must match reality) | Met | `AGENTS.md` gained a "Repository structure" section and updated paths throughout; root `README.md` rewritten for the personal-site framing; old `README.md` moved to `projects/world-history/README.md` with a historical note added |
| M3-7 | No production backend/DB/auth/API keys introduced | AGENTS.md § Project intent | Met | Restructure introduced only static HTML/CSS and doc changes |

### Milestone 3 council review

Reviewed 2026-09-06 against commit `ce8b234`: path & link integrity PASS,
static-site architecture/constraints & accessibility PASS_WITH_MINOR_ISSUES,
process & documentation consistency PASS_WITH_MINOR_ISSUES. No gatekeeper
findings; a missing project-card heading and a missing font preconnect were
fixed inline, stale `README.md` section citations were addressed by
extending the Path note above, and M3-4 was downgraded to Partial to match
its actual evidence — see `ISSUES.md` § Milestone council reviews. Merged to
`main`.

## Milestone 4 — Plotly alluvial prototype (Phase 3)

Goal (`docs/IMPLEMENTATION_PLAN.md` Phase 3): create a minimal `Links` table
for a small subset and a Sankey/alluvial view over it, with nodes ordered
chronologically, clickable links, selected-node-updates-inspector, and the
page remaining static.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M4-1 | Minimal `Links` table for a chosen subset | IMPLEMENTATION_PLAN.md Phase 3 | Met | 7-row Links sheet added to the workbook covering the Mediterranean/Europe candidate list (all 9 named boxes: Roman Empire, Western Roman Empire, Byzantine Empire, Frankish Kingdom, West Francia, Kingdom of France, East Francia, Holy Roman Empire, Ottoman Empire); China cluster deliberately left for a later pass (see ISSUE-004 note) |
| M4-2 | `Links` fields match `DATA_MODEL.md` §5 | docs/DATA_MODEL.md | Met | `link_id`, `source_box_id`, `target_box_id`, `year`, `relation_type`, `weight_basis`, `confidence`, `source_url`, `notes` all present; `relation_type` drawn from the recommended vocabulary |
| M4-3 | Build/validation extended to cover `Links` | docs/DATA_MODEL.md §8, IMPLEMENTATION_PLAN.md Phase 1 | Met | `validate_links()` in `tools/wh_data.py`: checks `link_id` uniqueness, source/target FK existence against `Boxes`, malformed year, `relation_type` membership (classified as ERROR, not the file's usual WARNING-for-vocabulary default, per Phase 1's explicit "fails on unknown relation types"); year-outside-combined-span is a WARNING. `build_data.py` writes `data/links.json`. Verified: clean run unchanged at 671 warnings/0 errors (Links adds none); a deliberately corrupted `relation_type` and a broken FK were each independently confirmed to block the build (ERROR, exit 1, no output written) |
| M4-4 | M1-6 ("fails on unknown relation types"), previously Not started, now actually testable | IMPLEMENTATION_PLAN.md Phase 1 | Met | See M4-3; M1-6 above should be read as superseded by this row now that `Links` exists |
| M4-5 | Nodes ordered chronologically | IMPLEMENTATION_PLAN.md Phase 3 acceptance criteria | Met | `buildSankeyFigure()` in `js/sankey.js` derives node `x` from `start_year` (clamped `[0.02, 0.98]`) and passes `arrangement: "fixed"` to Plotly, which strictly enforces the given coordinates instead of auto-laying-out nodes (AGENTS.md § Visualization semantics forbids auto-reordering); verified via a Node unit test against real generated data confirming monotonic x-ordering |
| M4-6 | Links clickable | IMPLEMENTATION_PLAN.md Phase 3 acceptance criteria | Partial | `renderSankey()` wires a `plotly_click` handler that distinguishes link clicks (`point.source`/`point.target` present) from node clicks and calls `onSelectLink`/`onSelectBox` accordingly; the pure event-routing logic and `js/app.js` wiring were verified. A real, independently-verified click path also exists via the `#alluvial-list` keyboard/AT alternative (see M4-11), which calls the identical `onSelectLink`/store code and was confirmed end-to-end in the fake-DOM harness. Still Partial because the Plotly chart's own `plotly_click` firing on a real rendered SVG could not be exercised in this environment (no browser) — see M4-8 |
| M4-7 | Selected node/link updates inspector | IMPLEMENTATION_PLAN.md Phase 3 acceptance criteria | Met | `js/app.js`: `onSelectBox`/`onSelectLink` callbacks set `selectedBoxId`/`selectedLinkId` (mutually exclusive) on the shared store; `renderInspector` branches to `renderLinkInspector` when a link is selected, showing source → target, year, relation type, confidence, notes, source URL. Verified end-to-end for both the box-click path and the link-click path (via `#alluvial-list`, see M4-11) in the fake-DOM harness — this row covers the store/render logic itself, which is fully exercised regardless of which UI element triggers it (chart vs. fallback list); the *chart's own* click-firing is M4-6's remaining caveat |
| M4-8 | Page remains static (no backend, no build step at runtime) | IMPLEMENTATION_PLAN.md Phase 3 acceptance criteria, AGENTS.md § Project intent | Partial | Plotly loaded via a pinned-version CDN `<script>` (`cdn.plot.ly/plotly-2.35.2.min.js`, reachability verified with `curl -I`); `renderSankey()` call in `main()` is `await`ed inside a try/catch (covering both a synchronous throw and an async `Plotly.newPlot` rejection) so a CDN/offline failure degrades to a text fallback rather than breaking the rest of the page. `links.json` itself is now fetched separately from the required tables (see M4-12) so even a broken/missing Links file can't take down the box list/inspector/filter either. Verified via a Node fake-DOM harness (fetch redirected to a local static server, deliberately no `window.Plotly` to exercise the fallback path): data loads, summary renders, 198 boxes render, region filter (13 options) narrows the list, box click and `#alluvial-list` link click both populate the inspector correctly, filter change resets it, and the alluvial container shows the expected caught fallback message. Marked Partial because this environment has no real browser to confirm actual Plotly chart rendering or genuine `plotly_click` firing — the fallback path and all non-Plotly wiring are the parts that are Met |
| M4-9 | Accessible alternative for a chart with no native text alternative | AGENTS.md § accessibility | Met | `<div id="alluvial" role="img" aria-label="...">` plus `aria-describedby` pointing at a visually-hidden, keyboard-focusable `#alluvial-list` of real `<button>`s (one per link: source → target, year, relation type) that call the same `onSelectLink` path as a chart click. Added during Milestone 4 council reconciliation after the architecture/accessibility reviewer noted the original `role="img"`/`aria-label`-only treatment gave AT/keyboard users no way to browse or select individual links, unlike the box list's real `<button>` pattern (M2-7). `.visually-hidden:focus-within` (`css/history.css`) makes a focused item visible rather than only technically present in the DOM. Verified via the fake-DOM harness: 7 items render, and simulating a click on the first one correctly populates the inspector. Ribbon-width caveat (equal-weight placeholder, not population-based) stated in visible text above the chart too, not just the aria-label |
| M4-10 | No production backend/DB/auth/API keys introduced | AGENTS.md § Project intent | Met | Phase 3 added only a workbook sheet, Python validation code, generated JSON, and static JS/CSS/HTML; the Plotly CDN script is a static asset load, not a backend dependency |
| M4-11 | Chart theme consistency and defensive-coding gaps closed during reconciliation | Milestone 4 architecture/accessibility council review | Met | Three findings fixed inline: (1) `renderSankey()` now reads `--bg`/`--fg` off `:root` via `getComputedStyle` and sets `paper_bgcolor`/`plot_bgcolor`/`font.color` so the chart matches the page's light/dark theme instead of always rendering an opaque white rectangle; (2) `buildSankeyFigure()` guards the case where no referenced box has a numeric `start_year` — an empty `years` array previously produced `Math.min()`/`Math.max()` of `+Infinity`/`-Infinity`, and `-Infinity || 1` still evaluates to `-Infinity` (truthy in JS), silently yielding `NaN` node x-positions; now falls back to `0`/`0` when the array is empty; (3) `renderSankey()` is now `async` and its caller `await`s it, so an asynchronous `Plotly.newPlot` rejection is caught by `js/app.js`'s try/catch instead of becoming an unhandled promise rejection |
| M4-12 | `links.json` load failure isolated from the required-data load | Milestone 4 architecture/accessibility council review | Met | `js/data.js`'s `loadAllData()` previously fetched `links.json` in the same `Promise.all` as `boxes`/`seais`/`population`/`regions`, so a single broken/missing Links file would reject the whole call and show "Failed to load data," taking down the box list/inspector/filter too. Split into required (`FILES`, hard-fails) and optional (`OPTIONAL_FILES`, catches and defaults to `[]` with a `console.warn`) — matching the graceful-degradation principle already established for the Plotly-load failure itself (M4-8) |

### Milestone 4 council review

Reviewed 2026-09-06 against commit `65f38ab` (branch `feature/alluvial-prototype`),
three lenses:

| Reviewer | Verdict |
|---|---|
| Data integrity | PASS_WITH_MINOR_ISSUES |
| Static-site architecture/constraints & accessibility | PASS_WITH_MINOR_ISSUES |
| Process & documentation consistency | PASS_WITH_MINOR_ISSUES |

No gatekeeper findings. Fixed inline: a real accessibility gap (the Plotly
widget alone gave AT/keyboard users no way to browse or select a link —
added the `#alluvial-list` keyboard-focusable fallback, M4-9); a real
theme-consistency bug (Plotly chart ignoring the page's dark mode, M4-11); a
real robustness gap (a broken `links.json` could take down the whole page,
not just the alluvial section, M4-12); a latent `NaN`-node-position edge
case and an un-awaited `Plotly.newPlot` promise (both M4-11); a misleading
alluvial-note sentence that read as one chained succession rather than 7
discrete links (`index.html`); a JSDoc gap (`linksById` missing from
`loadAllData`'s comment); and an opaque validation error message for a
missing `relation_type` (now says "missing relation_type" instead of
"relation_type None not in [...]"). Tabled as new minor issues rather than
fixed: ISSUE-011 (the `DATA_MODEL.md` §8 "transition year sensible" check is
a loose union-envelope heuristic, not a real sensibility check). Extended
existing entries: ISSUE-009 (this is the third milestone where runtime JS
verification was performed but not committed as a repeatable test file);
ISSUE-010 (commit granularity improved to 3 commits this milestone, still
not fully resolved). M4-6/M4-7/M4-8 wording reconciled so a Partial rating
doesn't overclaim what's actually verified — see `ISSUES.md` § Milestone
council reviews. Merged to `main`.

## Milestone 5 — D3 timeline prototype (Phase 4)

Goal (`docs/IMPLEMENTATION_PLAN.md` Phase 4): render source-poster-inspired
boxes from `Boxes` as an SVG timeline, with correct dates, matching colors,
click selection, date zoom/filter, and SEAI overlay.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M5-1 | Boxes render at correct dates | IMPLEMENTATION_PLAN.md Phase 4 acceptance criteria | Met | `buildTimelineLayout()` in `js/timeline.js` maps each in-view box to `{effectiveStart, end}`; `renderTimeline()` draws a `d3.scaleLinear` x-axis over `[yearStart, yearEnd]` and positions each bar accordingly. Verified by `js/timeline.test.mjs` (committed, run with `node js/timeline.test.mjs`) against the real generated `data/boxes.json`: rows sort ascending by `effectiveStart`, narrowing the year range correctly drops boxes entirely outside it, and region filtering never mixes regions |
| M5-2 | Colors match source data | IMPLEMENTATION_PLAN.md Phase 4 acceptance criteria | Met | Bar `fill` is `box.color_hex` directly (same field the box list's swatch already uses), falling back to a neutral gray only if a box is missing one |
| M5-3 | Click selection works | IMPLEMENTATION_PLAN.md Phase 4 acceptance criteria | Partial | `renderTimeline()` wires a click handler on each row's `<g>` calling `onSelectBox(box.box_id)`, which `js/app.js` routes to the same shared `selectedBoxId` the box list uses (mutually exclusive with `selectedLinkId`, matching the existing pattern). The event-routing/store logic was code-reviewed against the identical, already-verified pattern in `js/sankey.js`/`js/app.js`; unlike Milestone 4, this round did not rebuild the fake-DOM harness to simulate an actual click event on a rendered D3 element (cost-conscious tradeoff this milestone — see council review note below), so real click-firing on the rendered SVG is unverified in this environment |
| M5-4 | Date zoom/filter works | IMPLEMENTATION_PLAN.md Phase 4 acceptance criteria | Met | Plain `<input type="number">` "From year"/"To year" controls (not a D3 brush — chosen specifically because a brush needs real mouse-drag events this no-browser environment can't simulate, whereas a number input's `change` event and resulting `buildTimelineLayout()` output are Node-testable) drive `state.yearStart`/`yearEnd`, with a guard in `js/app.js` rejecting a reversed range (`yearStart > yearEnd`) before it ever reaches the store — `d3.scaleLinear` doesn't throw on one, it just silently draws chronology backwards. Verified by `js/timeline.test.mjs`: narrowing the range to 1900–2000 removes every box whose `end_year` predates it or whose real/effective start postdates it |
| M5-5 | SEAIs can be overlaid | IMPLEMENTATION_PLAN.md Phase 4 acceptance criteria | Met | `buildTimelineLayout()` builds `seaiMarkers` from `seaisByBoxId`, filtered to the current year range and gated on `state.showSeais` (wired to a checkbox); `renderTimeline()` draws each as a `d3.symbolDiamond` path — a distinct shape, not just a color dot, per AGENTS.md's "color isn't the sole encoding." Verified by `js/timeline.test.mjs`: `showSeais:false` yields zero markers, `showSeais:true` yields a nonempty set, and every marker's year falls within the current domain |
| M5-6 | ISSUE-005 boxes (no legible start date) don't get a fabricated coordinate | AGENTS.md § Historical-data discipline; docs/STATUS.md limitation #2 | Met | The 6 null-`start_year` boxes get `approxStart: true` and an `effectiveStart` pinned to the current view's left edge (`state.yearStart`), not an invented year; `renderTimeline()` draws these with a dashed (`stroke-dasharray`) stroke — the whole bar's outline, not literally just its left edge (an SVG `<rect>` doesn't support per-side dashing without extra path work). Verified by `js/timeline.test.mjs`: exactly the 6 known ISSUE-005 boxes (`US_INDIG`, `CA_INDIG`, `AR_INDIG`, `AU_INDIG`, `UK_CELTIC`, `JP_JOMON`) carry `approxStart`, all six clamp to `domainStart`, and all six correctly drop out once the visible range starts after their real `end_year` (confirmed with a 1900–2000 window; their actual `end_year`s range from **-300** (`JP_JOMON`) to 1788 (`AU_INDIG`), not 43–1788 as an earlier draft of this row incorrectly stated) |
| M5-7 | Page remains static; D3 CDN failure degrades gracefully | IMPLEMENTATION_PLAN.md Phase 4, AGENTS.md § Project intent | Partial | D3 loaded via a pinned-version CDN `<script>` (`cdnjs.cloudflare.com/.../d3/7.9.0/d3.min.js`, reachability verified with `curl -I`); `renderTimelineView()` in `js/app.js` wraps `renderTimeline()` in a plain synchronous try/catch (simpler than the Sankey pattern, M4-8, since `renderTimeline()` has no promises to await) so a missing `window.d3` shows a text fallback instead of breaking the rest of the page. `buildTimelineLayout()` itself has no D3/DOM dependency at all and is directly unit-tested by `js/timeline.test.mjs`. Marked Partial for the same reason as M4-8: no real browser in this environment to confirm actual D3 SVG rendering or genuine click-firing |
| M5-8 | No independent hidden-list fallback for the timeline chart (deliberate, documented) | AGENTS.md § Accessibility | Met | Unlike `#alluvial-list` (M4-9), the timeline intentionally has no hidden-button mirror of its own: `js/app.js`'s `filteredBoxes()` (box list) filters only by region, while `buildTimelineLayout()` filters by region *and* year range, so the box list is always a superset of what the timeline draws for any filter combination — every box shown here is already in the box list, which is fully keyboard-operable and drives the identical `selectedBoxId`. `#timeline` still carries `role="img"`/`aria-label`, and both `index.html`'s visible `.timeline-note` and this table's reasoning state the justification explicitly, so the omission reads as a decision, not an oversight |
| M5-9 | No production backend/DB/auth/API keys introduced | AGENTS.md § Project intent | Met | Phase 4 added only static JS/CSS/HTML, a pinned CDN script load, and a `package.json` (`{"type":"module"}`, needed only so Node can run `js/timeline.test.mjs` — it changes nothing about how the browser loads the site) |

### Milestone 5 council review

Reviewed against commits `d80728f`/`212409b` (branch `feature/timeline-view`),
three lenses:

| Reviewer | Verdict |
|---|---|
| Data / content integrity | PASS_WITH_MINOR_ISSUES |
| Architecture / static-site constraints & accessibility | PASS_WITH_MINOR_ISSUES |
| Process & documentation consistency | PASS_WITH_MINOR_ISSUES |

No lens found a data-corruption or accessibility gatekeeper defect; the process
lens flagged two gatekeepers, both about this document and `ISSUES.md`
disagreeing with themselves, and both fixed inline below rather than tabled:

- **This table's own "v0.1 definition of done" section still said V1-4
  ("Simple timeline") was "Not started"** in the same commit that added this
  Milestone 5 section claiming M5-1 "Met" — fixed by superseding V1-4 below,
  the same way V1-3 was updated after Milestone 4.
- **ISSUE-009 (no committed test suite for `js/`) was not extended for what
  would have been its 4th recurrence** — this time actually fixed rather than
  re-tabled: `js/timeline.test.mjs` is now a committed, repeatable test for
  `buildTimelineLayout()` (run with `node js/timeline.test.mjs`; a
  `package.json` with `"type": "module"` was added so Node can load it and
  `./timeline.js` directly, no scratch-copy workaround needed). This closes
  the gap for `timeline.js` specifically — `sankey.js`, `app.js`, `data.js`,
  and `state.js` remain uncovered, so ISSUE-009 stays open with a note
  rather than resolved outright. `renderTimeline()`'s actual D3/DOM behavior
  and real click-firing are still unverified in this no-browser environment
  (see M5-3/M5-7 above) — the new test only covers the pure half.

Also fixed inline (real code changes, not just tabled):
- **Reversed year-range bug** (architecture finding): setting "From year" >
  "To year" didn't crash, but `d3.scaleLinear` silently drew the axis and
  every bar's chronology right-to-left with no warning — a real, if
  non-crashing, violation of AGENTS.md's "chronology must remain
  semantically correct." `js/app.js`'s year-input handlers now reject (and
  visually revert) a change that would put `yearStart` past `yearEnd` or
  vice versa, before it ever reaches the store.
- **Dead SEAI tooltip** (architecture finding): `.seai-marker`'s
  `pointer-events: none` in `css/history.css` meant the diamond's `<title>`
  tooltip (added in `renderTimeline()`) could never actually receive a
  hover. Removed the `pointer-events: none` rule.
- **Wrong evidence numbers and citations** (data-integrity and process
  findings, both independently caught the same errors): M5-6's stated
  `end_year` range for the six ISSUE-005 boxes ("43–1788") omitted
  `JP_JOMON`'s -300 and its "dashed left edge" description overstated what
  the CSS actually draws; its `AGENTS.md` citation ("§ data honesty") didn't
  match any real heading. All three corrected above.
- **Imprecise code comment** (data-integrity finding): `js/timeline.js`'s
  comment describing how many SEAIs lack a numeric year said "a handful";
  the real dataset has exactly one. Corrected.

Tabled as new minor issues (not gatekeepers): **ISSUE-012** (no resize
re-render for the timeline SVG, unlike the Sankey diagram's
`responsive: true`; a handful of prehistoric-landmark SEAIs whose real year
predates their parent box's own span by millennia can visually detach from
their row if a user widens "From year" far enough to bring them into view).
Also updated inline: `ISSUE-005`/`ISSUE-003` now note this milestone's use
of them (matching the existing `ISSUE-004` pattern); `ISSUE-010` notes
Milestone 5 landed as 2 commits, back from Milestone 4's 3. Milestone
approved to merge to `main`. See `ISSUES.md` § Milestone council reviews for
the full write-up (also backfilled there: a Milestone 4 section that should
have existed already but didn't, caught during this review).

## Milestone 6 — Cross-panel selection sync (Phase 5)

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M6-1 | Selecting a box anywhere (box list, Sankey node, or timeline bar) sets the same shared `selectedBoxId`, reflected in every panel (inspector, box list, timeline bar outline, Sankey node outline) | IMPLEMENTATION_PLAN.md Phase 5: "Selecting one entity anywhere should update every panel" | Partial | `js/app.js`'s `store.subscribe` callback re-runs `renderList`/`renderInspector`/`renderTimelineView`/`renderSankeySelection` on every state change; `js/sankey.js`'s `applySankeySelection` outlines the matching node via `Plotly.restyle`. Code-reviewed against the identical, already-verified pattern from Milestones 4/5; no browser in this environment to confirm the actual rendered outline, same caveat as M5-3/M5-7 |
| M6-2 | Selecting a link anywhere (alluvial-list button, Sankey link) sets shared `selectedLinkId`, reflected in inspector, alluvial-list `.selected`/`aria-pressed`, Sankey link color + endpoint node outline, and the timeline's two endpoint boxes (`.link-endpoint`) | Same | Partial | `js/app.js`'s `renderAlluvialListSelection`/`renderTimelineView` (resolves `data.linksById.get(selectedLinkId)` to a `Set` of endpoint `box_id`s, passed to `renderTimeline` as `state.linkHighlightBoxIds`); `js/sankey.js`'s `computeSankeyHighlight` (outlines the selected link's two endpoint nodes, added during council reconciliation — see M6-7). Same DOM-rendering caveat as M6-1 |
| M6-3 | Sankey selection sync doesn't re-register the `plotly_click` handler on every selection change | Avoids a real bug class: N re-renders would fire a click N times | Met | `applySankeySelection` uses `Plotly.restyle` (updates trace styling only), never `Plotly.newPlot`; the click handler stays the one bound once in `renderSankey`. Confirmed by code inspection — `renderSankey`/`applySankeySelection` are separate exported functions, the latter never calling the former |
| M6-4 | The selection→style computation is a pure, Node-testable function, matching the existing `buildSankeyFigure`/`buildTimelineLayout` split | Project convention (see M5-1's evidence) | Met | `computeSankeyHighlight(links, boxIds, state, colors)` in `js/sankey.js` has no Plotly/DOM dependency; `applySankeySelection` is now a thin wrapper reading CSS custom properties and calling `Plotly.restyle`. Verified by new committed `js/sankey.test.mjs` (run with `node js/sankey.test.mjs`) — 23 assertions, all passing, also covering `buildSankeyFigure` (Phase 3, previously untested) |
| M6-5 | A `box_id`/`link_id` not present in the Sankey's 7-link subset (e.g. selected via the box list) highlights nothing, rather than throwing or mis-highlighting | Correctness / defensive handling | Met | `js/sankey.test.mjs`: "unknown selectedBoxId/selectedLinkId highlights nothing" assertions pass against real `data/links.json` |
| M6-6 | Deep-link URL query params (`?box=BYZANTINE&year=537`, IMPLEMENTATION_PLAN.md Phase 5's own example) | IMPLEMENTATION_PLAN.md Phase 5, explicitly framed there as "Possible future deep link" | Deferred | Explicit scope decision, not an oversight: the plan's own wording marks it as a future item, not a Phase 5 acceptance criterion. Not implemented this milestone |
| M6-7 | New selection UI doesn't use color as the only cue | AGENTS.md § Accessibility ("color isn't the sole encoding") | Met | `#alluvial-list button.selected` mirrors `.box-item.selected`'s existing treatment: background + bold + a leading checkmark (`::before`), not a color change alone; the timeline's `.link-endpoint` stroke is a distinct outline from `.approx-start`'s dashed one, and explicitly resets `stroke-dasharray` so the two cues stay distinguishable even on a box that's both. Originally missed for the Sankey diagram itself — a selected link's ribbon was color-only (`computeSankeyHighlight`'s `linkColor`, no other channel on a Plotly Sankey link) — flagged as a council-review gatekeeper finding and fixed during reconciliation: a selected link now also outlines its two endpoint nodes via `node.line` (the same mechanism a selected box already used), verified by `js/sankey.test.mjs`'s "endpoint nodes are outlined" assertions |
| M6-8 | Semantic-zoom timescale requirement folded into a development phase and recorded in traceability | User instruction, 2026-09-07: "fold that into one of the development phases... add the requirement to our traceability file" | Met | `docs/IMPLEMENTATION_PLAN.md` new "Phase 5.5" section (ordered before Phase 6); TS-1..TS-11, at the time documentation only, not yet implemented — see "Milestone 7 — Semantic zoom time scale (Phase 5.5)" below for the implementation and updated status |
| M6-9 | No production backend/DB/auth/API keys introduced | AGENTS.md § Project intent | Met | This milestone changed only static JS/CSS/HTML/Markdown; no new dependency, network call, or CDN source beyond the two already in use (`cdn.plot.ly`, `cdnjs.cloudflare.com/.../d3`) |

### Milestone 6 council review

Reviewed against commit `6e5681a` (branch `feature/shared-interaction`),
three lenses:

| Reviewer | Verdict |
|---|---|
| Correctness & data-fidelity | PASS |
| Accessibility & UX | PASS_WITH_MINOR_ISSUES |
| Architecture & docs/process | PASS_WITH_MINOR_ISSUES |

Two gatekeeper findings, both fixed inline before merge:
- **Sankey selected-link was color-only** (accessibility gatekeeper): with
  a link selected, `computeSankeyHighlight()` colored its ribbon `accent`
  but forced every node's outline to 0 width — a pure color-only encoding,
  violating AGENTS.md's "color isn't the sole encoding" (and M6-7's table
  row above had claimed "Met" without disclosing the gap). Fixed by having
  `computeSankeyHighlight()` also outline the selected link's two endpoint
  nodes via `node.line`, the same mechanism a selected box already used.
  `js/sankey.test.mjs` gained two assertions confirming exactly those two
  nodes (and nothing else) get outlined.
- **`ISSUES.md` missing a Milestone 6 note** (architecture gatekeeper):
  both `js/sankey.test.mjs`'s header comment and M6-4's evidence above
  point at `ISSUES.md` for ISSUE-009's partial resolution, but ISSUES.md
  itself hadn't been touched — breaking the pattern set at Milestones 4/5
  of annotating an issue the moment new test coverage lands. Fixed by
  adding a "Note (Milestone 6)" to ISSUE-009 (see `ISSUES.md`).

Also fixed inline (minor, not gatekeepers):
- **Dashed/solid CSS comment inaccuracy** (accessibility finding):
  `.timeline-bar.link-endpoint`'s comment claimed a solid stroke
  ("not dashed like `.approx-start`") but never reset
  `stroke-dasharray`, so a box that was both `.approx-start` and
  `.link-endpoint` still rendered dashed. Added `stroke-dasharray: none;`
  to the rule so the comment's claim is actually true.
- **Status vocabulary didn't list `Deferred`** (architecture finding):
  the new value used at M6-6 wasn't declared in this file's own
  status-vocabulary line. Added it, with a parenthetical distinguishing it
  from `Not started`.
- **`js/README.md` didn't mention `sankey.test.mjs`** (architecture
  finding): the parallel `timeline.js` paragraph names its test file
  explicitly; the `sankey.js` paragraph didn't. Added a sentence naming
  `computeSankeyHighlight()` and the test file's run command.

Accepted as documented, not further changed (correctness lens, all
minor): (1) `applySankeySelection()`'s `Plotly.restyle` calls aren't
awaited/queued — two rapid selections could in principle resolve out of
order, transiently showing a stale highlight; noted in a code comment
rather than adding cancellation/queueing machinery, since the store
re-renders full current state on every `set()` and the gap self-corrects
on the very next change. (2) A pre-existing asymmetry (toggling a box off
in the box list doesn't toggle other panels' display off the same way) is
out of scope for this milestone, left as-is. (3) ISSUE-005's empty-years
guard remains untested against a real empty-subset case — low-priority,
left untested.

No new issue filed this milestone. `ISSUE-009` gained a Milestone 6 note
(second module with committed coverage); `ISSUE-010`/`ISSUE-003` unaffected.
Milestone approved to merge to `main`. See `ISSUES.md` § Milestone council
reviews for the corresponding entry there.

## Milestone 7 — Semantic zoom time scale (Phase 5.5)

Requirement captured 2026-09-07 (user-authored `docs/timescaleRequirement.md`),
folded into `docs/IMPLEMENTATION_PLAN.md` as "Phase 5.5" during Milestone 6,
now implemented: a new pure module (`js/timescale.js`) plus its use as the
single shared x-position source for both the timeline (Phase 4) and the
Sankey diagram (Phase 3), and a new "Time compression" slider control.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| TS-1 | Nonlinear "semantic zoom" year→x mapping: `p = 1 / (1 + (M/3000) * 2^s)`, `x = 1 - (a/M)^p` | docs/timescaleRequirement.md § Core Mapping | Met | `js/timescale.js`'s `semanticTimeScale()` implements exactly this formula (the multiplicative form, not the additive one the doc warns against); `js/timescale.test.mjs`'s "Zoom behavior" assertions confirm `M=3000,s=0 → p=0.5` and `M→0 → p→1` |
| TS-2 | Boundary conditions: `yearToX(tMin) == 0`, `yearToX(tMax) == 1` | docs/timescaleRequirement.md § Validation | Met | `js/timescale.test.mjs` "Boundary conditions" — exact equality at all 5 tested `s` values |
| TS-3 | Monotonic for all `t1 < t2`, any valid `M > 0`, `s in [-2, 2]` | docs/timescaleRequirement.md § Validation | Met | `js/timescale.test.mjs` "Monotonicity" sweeps 5 window sizes (including a near-degenerate one) × 6 scaler values × years both inside and outside `[tMin, tMax]` (needed since `js/timeline.js`'s `xClamped` relies on the scale not blowing up for out-of-domain years) |
| TS-4 | Inverse transform (`xToYear`) round-trips within float tolerance | docs/timescaleRequirement.md § Implementation Guidance / Validation | Met | `js/timescale.test.mjs` "Round trip" — 11 representative years including two outside `[tMin, tMax]`, tolerance `1e-6` |
| TS-5 | Reusable `semanticTimeScale({tMin, tMax, scaler})` module, not baked into one view's rendering code | docs/timescaleRequirement.md § Implementation Guidance | Met | `js/timescale.js` has zero D3/DOM/Plotly imports; both `js/timeline.js` and `js/sankey.js` import and call it independently |
| TS-6 | Shared scale: every time-based element in a view (box start/end, SEAIs, event markers, succession transitions, Sankey/alluvial node x, population knot points, ticks) uses the same transform — no mixed linear/semantic placement within one view | docs/timescaleRequirement.md § Shared Scale | Partial | `js/timeline.js`'s `buildTimelineLayout()` builds one `scale` instance and uses it for box bars, SEAI markers, and axis ticks alike; `js/sankey.js`'s `computeSankeyNodeX()` builds an equivalent instance from the same `state.yearStart/yearEnd/timeScale`, so Sankey node x and the timeline agree. Population knot points aren't part of this (Phase 6 doesn't exist yet — `Population` is still a 0%-filled scaffold, ISSUE-003), so that element of the list is not yet applicable, not unmet |
| TS-7 | Coordinate stability: mapping depends only on `[tMin, tMax, s]`, never on SEAI/box/population filtering or event density | docs/timescaleRequirement.md § Coordinate Stability | Met | `semanticTimeScale()`'s signature has no other inputs; `js/timescale.test.mjs` "Coordinate stability" confirms two instances built from identical `[tMin, tMax, s]` agree exactly |
| TS-8 | User-adjustable slider, range `[-2, 2]`, default `0`, labeled for effect (e.g. "Ancient detail ↔ Recent detail") — raw exponent not exposed | docs/timescaleRequirement.md § User Control | Met | `index.html`'s `#time-scale` (`type="range" min="-2" max="2" step="0.1" value="0"`), labeled "Time compression (ancient detail ↔ recent detail)"; `js/state.js`'s `timeScale: 0` default; only the slider's own `s` value is shown, never `p`/exponent |
| TS-9 | Ticks generated in calendar time first, then transformed (not evenly spaced screen ticks reverse-mapped); density adapts to zoom level | docs/timescaleRequirement.md § Tick Generation | Met | `js/timescale.js`'s `timeTicks(tMin, tMax)` picks candidate tick *years* from a fixed interval list before any x-transform is applied; `js/timeline.js`'s `renderTimeline()` only ever calls `scale.yearToX()` on those years, never the reverse. Interval chosen from `span / 10`, so density adapts as the visible range narrows |
| TS-10 | Updates interactively (slider drag, zoom) without a full page reload; cheap enough to recompute continuously during drag | docs/timescaleRequirement.md § Performance | Met | Slider bound to the `input` event (fires continuously while dragging), not `change`; timeline redraws its SVG per state change (same full-redraw approach as the pre-existing region/year filters, 198-box dataset), Sankey uses `Plotly.restyle` (no full re-render) — no page reload in either path |
| TS-11 | Optional: animate the layout smoothly while zooming | docs/timescaleRequirement.md § Zoom Interaction ("if technically practical") | Deferred | Explicitly framed as optional in the source doc; not attempted this milestone — logged in `ISSUES.md` |

### Milestone 7 council review

Reviewed commit `887f483` (branch `feature/semantic-zoom-scale`) vs. `main`
at `2df28c3`, three lenses:

| Reviewer | Verdict |
|---|---|
| Correctness & data-fidelity | PASS |
| Accessibility & UX | PASS_WITH_MINOR_ISSUES |
| Architecture & docs/process | PASS |

One gatekeeper finding, fixed inline before merge: **tick label "0 CE"**
(accessibility gatekeeper) — `js/timeline.js`'s `formatTickYear` rendered a
tick landing on calendar year 0 as "0 CE", but `docs/DATA_MODEL.md`
documents that this dataset has no historical year zero, and the app's own
default `-3000..2026` view produces exactly such a tick (TS-9's "density
adapts to zoom level" claim was accurate, but didn't account for this
label being wrong at the *default* zoom). Fixed at the source: `timeTicks()`
now excludes an exact-0 tick candidate (new assertion in
`timescale.test.mjs`); `formatTickYear` also independently guards year 0
(and the `-0` `Math.round` can produce for a fractional year) for any
future reuse as a hover/inspector label.

Also fixed inline (minor, not gatekeepers):
- `js/sankey.test.mjs` didn't exercise `computeSankeyNodeX`'s null-`start_year`
  fallback (ISSUE-005) — added a synthetic-box test case.
- `js/timeline.js`'s tick rendering recomputed `scale.yearToX(year)` a
  second time per tick instead of reusing the `x` already computed on each
  `layout.ticks` entry — simplified to reuse it.

Tabled (see `ISSUES.md`): ISSUE-013 (smooth zoom animation, explicitly
optional per the spec) and new ISSUE-014 (the time-scale slider's `input`
listener re-renders every panel, not just the ones depending on
`timeScale` — no debounce/RAF throttle). ISSUE-010 (commit granularity)
noted as regressed further this milestone (a single commit). Milestone
approved to merge to `main`.

## Milestone 8 — Second project: Representing 3D shapes

Goal (user request, 2026-10-12): publish the "Epicycle Airframes" study as a
new project, "Representing 3D shapes: Epicycles vs wires vs mesh", with a
folder of the STL and SCAD files available to download.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M8-1 | Project lives in its own `projects/<name>/` directory and is linked from the root landing page | AGENTS.md § Repository structure | Met | `projects/representing-3d-shapes/` (`index.html`, `stl/`, `scad/`, `README.md`); new `.project-card` in root `index.html` |
| M8-2 | Page renders and its 3D bench works as a static page | User request | Met | Served with `python3 -m http.server` and captured in headless Chrome 2026-10-12: bench, chart, size table and the Draco overlay on the King Air all drew; inline script passes `node --check`. Not a committed, repeatable test |
| M8-3 | STL and SCAD files downloadable from the page | User request | Met | "Files" table links three files in `stl/` and four in `scad/` by relative path; every linked file exists in the project directory. Three third-party STLs were withdrawn on 2026-10-12 for unconfirmed licence terms (ISSUE-016, `LICENSES.md`) |
| M8-4 | No backend, database, auth, API keys or runtime Python | AGENTS.md § Project intent | Met | One static HTML file plus binary/text downloads; external loads are three.js r128 + OrbitControls (cdnjs, jsDelivr) and Google Fonts |
| M8-5 | Page content reproducible from sources in the repo | Process norm (cf. AGENTS.md § Source of truth, written for world-history) | Partial | Pipeline vendored as `projects/representing-3d-shapes/tools/` (ISSUE-017 resolved); `build_page.py site` run there reproduced `index.html` byte for byte. Prose ranges and OpenSCAD scores are still hand-entered, and a full `run_all.py` re-run from inside the repo was not executed |
| M8-6 | `AGENTS.md`/`README.md` describe the new project | Process norm (docs must match reality) | Met | Root `README.md` structure tree and project list, `AGENTS.md` § Repository structure, project `README.md` |
| M8-7 | Bench extended: up to 200 loops and 3,000 harmonics, a slice-loop variant that forces a 90° crossing loop through every saddle and extremum, colour-by-time, sampling-speed and uses sections | User request (2026-10-12 follow-up) | Met | Regenerated `projects/representing-3d-shapes/index.html` on `feature/crossing-rule`; served locally and captured in headless Chrome with the crossing variant on the King Air and colour-by-time on the A319 spiral; inline script passes `node --check`. Same caveats as M8-2 and M8-5 |

### Milestone 8 council review

Reviewed 2026-10-12 inline by the driving session, not by an independent
council (ISSUE-015): content integrity PASS_WITH_MINOR_ISSUES, static-site
architecture/constraints PASS, process & documentation consistency
PASS_WITH_MINOR_ISSUES. No gatekeeper findings; ISSUE-015, ISSUE-016 and
ISSUE-017 tabled — see `ISSUES.md` § Milestone council reviews. Merged to
`main` at the site owner's request.

## Milestone 9 — Plant models and HVAC sections

Goal (user request, 2026-10-12): publish the interactive plant models as
sub-pages of a `projects/plant_models/` section, and the heat pump analysis
under a `projects/HVAC-stuff/` section, both reachable from the landing page.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M9-1 | `projects/plant_models/index.html` exists and links each plant model as a sub-page | User request | Met | Six sub-directories (`counterflow-hx/`, `hx-tank-loop-v2/`, `hx-tank-loop-v3/`, `pwr-plant-v4/`, `pwr-plant-v5/`, `pwr-plant-v5-1/`), each with `index.html`, linked from the section page |
| M9-2 | Heat pump analysis nested under `projects/HVAC-stuff/` | User request | Met | `projects/HVAC-stuff/index.html` links `ground-source-heat-pump/index.html` |
| M9-3 | Both sections reachable from the root landing page | AGENTS.md § Repository structure ("link it from the root landing page") | Met | Two new `project-card` entries in root `index.html` |
| M9-4 | Pages are complete HTML documents and navigable back up the tree | Static-site norm | Met | Every new page starts with `<!DOCTYPE html>`, has one `<title>`, and a breadcrumb to its section and to the root; an ad hoc link check (not committed, ISSUE-018) found 0 broken relative links, confirmed by the council |
| M9-5 | No backend, database, auth, API keys or runtime Python | AGENTS.md § Project intent | Met | Each page is one self-contained HTML file; only external load is Google Fonts; inline scripts parse (ad hoc `new Function` check on all seven, not committed — ISSUE-018) |
| M9-6 | `README.md`/`AGENTS.md` describe the new sections | Process norm (docs must match reality) | Met | Root `README.md` structure tree and project list, `AGENTS.md` § Repository structure, a `README.md` in each section |
| M9-7 | Page sources traceable | Process norm (cf. AGENTS.md § Source of truth) | Partial | Pages are copies of files developed outside this repo (`Energy-Flow/visualization/`); each section `README.md` records the origin. No build step, so the copy in this repo is the published source. Tabled as ISSUE-018 |

### Milestone 9 council review

Reviewed 2026-10-12 by an independent council of three subagent reviewers:
content integrity PASS_WITH_MINOR_ISSUES, static-site architecture/constraints
PASS, process & documentation consistency PASS_WITH_MINOR_ISSUES. No gatekeeper
findings; minor nits fixed inline, ISSUE-018 tabled — see `ISSUES.md` §
Milestone council reviews. Merged to `main`.

## Milestone 10 — RBMK-1000 model

Goal (user request, 2026-10-14): a minimal RBMK-1000 model, scoped by an
expert council (neutronics, thermal-hydraulics, accident sequence), that
reproduces the initiating excursion and first steam explosion of 26 April 1986,
published as a sub-page of `projects/plant_models/`.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M10-1 | Model includes the council's must-haves: positive void coefficient scaling with margin, xenon pit, four axial layers, positive scram from graphite displacers, ORM in equivalent rods, prompt-supercritical-capable kinetics, TG-8 pump coastdown, near-saturated inlet, steam-explosion end condition | Council plan, user choice of four layers | Met | `projects/plant_models/rbmk-1986/index.html` § How it works; implicit six-group kinetics with adaptive steps |
| M10-2 | Replay of the night reproduces the history qualitatively | Council validation targets | Met | Ad hoc headless runs (not committed, cf. ISSUE-018): ORM ≈ 7 at 01:22:30; AZ-5 drives reactivity to ≈ 2 β and the model ends in a steam explosion 4.3 s after AZ-5 at ≈ 7× nominal (instruments' last reading ≈ 10×) |
| M10-3 | Counterfactuals behave as the page describes | Council counterfactual list | Met | Same runs: hold 700 MW, ORM 15, post-1986 rods and post-1986 core all end in shutdown; no extra pumps and turbine-trip scram armed still explode, and the page says so |
| M10-4 | Linked from the plant-models section and docs | AGENTS.md § Repository structure | Met | Card on `projects/plant_models/index.html`; section `README.md`; root `README.md` and landing page text |
| M10-5 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only; inline script parses (ad hoc check, ISSUE-018) |

### Milestone 10 council review

Reviewed 2026-10-14 by an independent council of three subagent reviewers:
content integrity & physics, static-site constraints and process &
documentation each PASS_WITH_MINOR_ISSUES. No gatekeeper findings; minor
nits fixed inline, ISSUE-018 extended — see `ISSUES.md` § Milestone council
reviews. Merged to `main`.

## Milestone 11 — PWR plant lab v5.2, v5.1 retired

Goal (user request, 2026-10-18): publish PWR plant lab v5.2 (limit board with
overrides, smarter trip arming, fast rod insertion, maximum power by pump
line-up, larger pressurizer and charging system, regular and fast rod speeds),
retire v5.1 from the published site, and replace the "no naval reactor design
data" statement on every page with one saying all values come from published,
publicly available sources.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M11-1 | v5.2 published as a sub-page | User request | Met | `projects/plant_models/pwr-plant-v5-2/index.html`, card on `projects/plant_models/index.html` |
| M11-2 | v5.1 retired | User request | Met | `projects/plant_models/pwr-plant-v5-1/index.html` is now a redirect stub to v5.2; its card is replaced by the v5.2 card |
| M11-3 | Statement replaced on every page | User request | Met | `grep` for "design data is used or implied" finds nothing in `projects/`; v4, v5 and v5.2 pages and the section page and README carry the new wording |
| M11-4 | v5.2 behaves as described | Process norm | Met (ad hoc) | Ad hoc headless runs, not committed (ISSUE-018, cf. ISSUE-009): all presets 10 min without trips; scram recovery without a low-pressure re-trip; RCP-2 loss at full power runs back to the one-pump limit without a scram |

### Milestone 11 council review

Reviewed 2026-10-18 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS,
process & documentation PASS_WITH_MINOR_ISSUES. No gatekeeper findings; minor
nits fixed inline — see `ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 12 — Einstein Refrigerator Lab

Goal (user request, 2026-11-04): a model of the Einstein refrigerator and related
heat-driven machines with several working pairs, scaled to real commercial or
documented units, with a choice of heat sources and heat sinks; published under
`projects/plant_models/` once working.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M12-1 | Working pairs: ammonia, butane–ammonia–water (Einstein–Szilard), LiBr–water, and other common pairs | User request | Met | Seven pairs: Einstein–Szilard, Platen–Munters NH3–H2O–H2, LiBr–water single and double effect, NH3–water, silica gel–water, activated carbon–methanol |
| M12-2 | Scaled to actual systems | User request | Met (ad hoc) | Each pair reproduces its anchor unit's rated capacity and COP exactly at the rated point (Yazaki WFC-SC10 35.2 kW / 0.70; Robur GA ACF 60 17.7 kW / 0.71; 1 MW double effect / 1.40; RV fridge 80 W / 0.25; Oxford Einstein–Szilard 40 W / 0.25; 10 kW silica gel / 0.55); ad hoc headless runs, not committed (ISSUE-018) |
| M12-3 | Heat sources: biomass, fossil fuel, RTG, waste/process heat, plus suggestions | User request | Met | 17 sources incl. gas, propane, kerosene, pellets, steam, electric, CHP jacket water, exhaust, process, data-centre, district heating, geothermal, three solar collector types, Pu-238 and Sr-90 |
| M12-4 | Heat sinks: air, waste water, river/ocean, plus suggestions | User request | Met | 10 sinks incl. fans, natural convection, cooling tower, river, sea surface, deep sea, sewer, ground loop, heating loop (heat-pump mode), radiative sky |
| M12-5 | Linked from the plant-models section | AGENTS.md § Repository structure | Met | Card on `projects/plant_models/index.html`, entry in the section `README.md` |
| M12-6 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only; inline script parses |

### Milestone 12 council review

Reviewed 2026-11-04 by an independent council reviewer covering all three
lenses. Content integrity first returned FAIL: each working pair defined `aux`
twice, so the pressure-equalizing gas (hydrogen, ammonia) was overwritten by the
auxiliary-power fraction and the diffusion machines lost their gas in the
fluids panel, mimic and P–T note. Fixed by renaming the numeric key `auxE` in
the source and the published copy, and re-checked headlessly. Static-site
constraints PASS; process & documentation PASS_WITH_MINOR_ISSUES (stale
"not modelled" suggestions, README alignment, root blurbs), all fixed inline.
See `ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 13 — Einstein Refrigerator Lab v1.1

Goal (user request, 2026-11-04): model counterflow and parallel flow wherever heat or
mass is exchanged and show stream directions in the animation; show what is in each
tube between the stages and whether it is rich or poor; add an energy Sankey beside
the block diagram and a simple isometric size comparison with a familiar object;
make every example breakable by adjusting its flows or conditions.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M13-1 | Counter/parallel flow modelled for generator, absorber (heat and mass), condenser, evaporator, solution heat exchanger; directions animated | User request | Met (ad hoc) | ε-NTU per exchanger in `exchangers()`; segmented controls; direction lanes in every vessel (adsorbent beds show loading instead) and the SHX; headless checks not committed (ISSUE-018) |
| M13-2 | Contents and rich/poor mix of each tube shown | User request | Met | Numbered tubes with mix bars on the diagram and a tube table (from → to, contents, mix, state, temperature, pressure) for all four machine topologies |
| M13-3 | Sankey with scaled bands adjacent to the block diagram | User request | Met | `drawSankey()`; beside the diagram at ≥ 1560 px, below it on narrower screens |
| M13-4 | Isometric size comparison with a known object | User request | Met | `drawSize()`; person, kitchen fridge, fire truck, Cape-style house, village church; automatic choice |
| M13-5 | Each example breakable by flows or conditions | User request | Met (ad hoc) | Flows-and-faults panel (heating, cooling, chilled, solution / bubble pump / bed cycle, pressure-gas charge, rectifier, air leak, fouling, level, anti-crystallization); presets lock unit count; 4,760 fault combinations finite (ISSUE-018) |
| M13-6 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only |

### Milestone 13 council review

Reviewed 2026-11-04 by an independent council reviewer covering all three
lenses. Content integrity first returned FAIL: the LiBr crystallization check
let the strong solution leave the solution heat exchanger colder than the
cooling water, and parallel flow pushed it the wrong way. Fixed: the cold-end
temperature is now bounded at absorber + 5 K with parallel flow leaving it
warmer, and crystallization comes from stronger solution (low flow, cold sink,
hot drive). Also fixed inline: unit count no longer carries over after a
preset, the ammonia rectifier outlet temperature, and the prose. Static-site
PASS; process & docs PASS_WITH_MINOR_ISSUES (wording). See `ISSUES.md`
§ Milestone council reviews. Merged to `main`.

## Milestone 14 — Einstein Refrigerator Lab v1.2

Goal (user request, 2026-11-06): heat source at the bottom of the block diagram;
double-check the animated flow directions; mark flows driven by gravity or buoyancy;
show combustion air and flue where fuel burns, including shared or preheated air.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M14-1 | Heat source at the bottom, under the heated vessel | User request | Met | `cycleSpec()` layout: source box under the generator (or the bubble pump for Einstein–Szilard); vessels placed roughly by elevation |
| M14-2 | Animated flow directions checked | User request | Met (ad hoc) | Every tube's path starts on its source vessel and ends on its destination for all 7 pairs (33 tubes); in-vessel lanes follow inlet sides; bubble pump lifts rich solution absorber → generator (correct for Platen–Munters); check not committed (ISSUE-018) |
| M14-3 | Gravity / buoyancy driven flows marked | User request | Met | Tags: gravity (condensate, weak solution, heavy gas, butane return, falling film), buoyancy (lean hydrogen), bubble lift, natural draft / convection |
| M14-4 | Combustion air and flue marked for burning sources, incl. shared and preheated air | User request | Met | `airMode()` + selector; ambient intake, shared lower vent (RV/vaccine), flue-gas air preheater (+6 points efficiency); not shown for process or waste heat |
| M14-5 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only |

### Milestone 14 council review

Reviewed 2026-11-06 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS,
process & documentation PASS_WITH_MINOR_ISSUES. No gatekeepers. The bubble-pump
direction (absorber → generator) was confirmed correct for Platen–Munters. Fixed
inline: adsorption trap icon, shared-air label for water sinks, preheater
animation path, tube count, prose. Tabled: in parallel-flow mode the absorber,
condenser and evaporator lanes flip against their drawn inlet pipes (headers
reversed inside the shell). See `ISSUES.md` § Milestone council reviews.
Merged to `main`.

## Milestone 15 — Exhaust-Driven Car AC Lab

Goal (user request, 2026-11-06): an Einstein-style AC plant for an automobile driven
by engine exhaust heat, with a demand model for the car interior heated by its
surroundings; placed with the other absorption plants.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M15-1 | Exhaust-driven Einstein-style AC for a car | User request | Met | `simulate()`: drive cycle → engine load → exhaust heat and temperature → exhaust heat exchanger → generator with thermal mass and bypass → machine (Einstein–Szilard default, plus diffusion, NH3–H2O, LiBr, zeolite) |
| M15-2 | Cabin demand model heated by the environment | User request | Met | Two-node cabin (air + interior): solar through glass, sol-air conduction scaling with speed, ventilation and leakage with latent load, occupants, hot soak; thermostat |
| M15-3 | Scaled to published prototypes | Project practice | Met (ad hoc, order of magnitude) | Prototypes report about 0.5 kW at idle and 2–3 kW at load from 3–16 kW of exhaust heat (Hilali & Söylemez; Vicatos et al.); the model gives 0.05–0.2 kW at idle in hot climates and 2–3.5 kW on the highway from a hotter, larger exhaust stream; compressor reference 6 kW; checks not committed (ISSUE-018) |
| M15-4 | With the other absorption plants | User request | Met | Card in the heat-driven refrigeration section of `projects/plant_models/index.html`; README entry |
| M15-5 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only |

### Milestone 15 council review

Reviewed 2026-11-06 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS,
process & documentation PASS_WITH_MINOR_ISSUES. No gatekeepers. Fixed inline:
the compressor reference car now sizes its coil load from its own cabin (it had
borrowed the heat-driven car's), LiBr crystallization latches, both cars pay for
the condenser fan, the playback scrubber resets after a preset, dead code
removed, M15-3 reworded to an order-of-magnitude match, ISSUE-018 count
corrected to ten. See `ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 16 — Exotic heat engines section: Thermoacoustics Lab

Goal (user request, 2026-11-06): start a new section for exotic heat engines,
beginning with thermoacoustic heat engines and heat pumps. Cover the basic devices
through advanced layouts (gas diodes), the LANL gas-fired thermoacoustic natural-gas
liquefier, the Space Shuttle thermoacoustic refrigerator (NPS STAR, 1992) and the
later Penn State / Ben & Jerry's chiller (2004). The root README and landing-page
plant-models blurbs also gain the Milestone 15 car air conditioner.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M16-1 | New section for exotic heat engines | User request | Met | `projects/exotic-heat-engines/` with section `index.html` and `README.md`; linked from the root landing page, root `README.md` and `AGENTS.md` § Repository structure |
| M16-2 | Thermoacoustic engines from basic to advanced | User request | Met | Rijke tube; standing-wave refrigerator and prime mover (Swift 1988 short-stack theory, Tijani 2002 normalization); traveling-wave Stirling engine with jet pump ("gas diode") and tapered buffer tube |
| M16-3 | LANL gas-fired LNG liquefier | User request | Met | Engine + orifice pulse-tube refrigerator; burned/liquefied split; 1989 electric demo (≈9 %, its standing-wave engine stood in for by the traveling-wave model with fixes off, as the page says), 2002 Praxair prototype (≈500 gal/day of LNG), 10,000 gal/day target |
| M16-4 | Ben & Jerry's / Penn State and the Space Shuttle refrigerator | User request | Met | Examples "inspired by" STAR (STS-42, January 1992) and the 2004 Ben & Jerry's chiller; page states the real units' differences |
| M16-5 | Model checked against a published machine | Project practice | Met (ad hoc) | Tijani refrigerator: model no-load limit ≈ −62 °C vs −65 °C measured; Backhaus & Swift: 29 % / 42 % of Carnot / 880 W vs 30 % / 41 % / ≈890 W; checks not committed (ISSUE-018) |
| M16-6 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only |

### Milestone 16 council review

Reviewed 2026-11-06 by an independent council reviewer covering all three
lenses. Content integrity first returned FAIL: the Gedeon-streaming heat leak
was displayed 1000× too large (more than the heater power). Fixed by defining
the leak in watts as a share of the heater power. Also fixed inline: the
amplitude-cap message, LNG examples sized to their quoted output, the 1999
efficiency and power figures separated, the Ben & Jerry's stand-in claim
tempered, heat-rejected accounting, AGENTS.md wording, and this milestone's goal
wording. Static-site PASS; process & docs PASS_WITH_MINOR_ISSUES. See
`ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 17 — Power generation section, PWR v6 published

Goal (user request, 2026-11-06): publish the v6 natural-circulation PWR; put all reactor
plants and the RBMK under a new "Power generation" page, with sub-sections for famous
failures and fictional plants (Root › Plant models › Power generation › nuclear plants +
Famous failures + Fictional plants); give Famous failures the RBMK plus to-do
placeholders for well-known failures, including SL-1, EBR-I and Three Mile Island.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M17-1 | Publish PWR v6 | User request | Met | `projects/plant_models/power-generation/pwr-plant-v6/` wrapped from `Energy-Flow/visualization/pwr_plant_v6.html`; 300 s headless run holds 101 % power, DNBR 1.93, no trip (ad hoc, ISSUE-018) |
| M17-2 | Power generation page with nuclear plants | User request | Met | `power-generation/index.html` lists PWR v4, v5, v5.2, v6 and links the two sub-sections; Plant models index shows one Power generation card |
| M17-3 | Famous failures sub-section with RBMK and to-dos | User request | Met | `power-generation/famous-failures/index.html`: RBMK model + TODO cards for SL-1, EBR-I, BORAX-I, Three Mile Island, Windscale, NRX, Fermi 1, Lucens, Fukushima Daiichi, Sayano–Shushenskaya |
| M17-4 | Fictional plants sub-section | User request | Met | `power-generation/fictional-plants/index.html` placeholder |
| M17-5 | Old addresses keep working | Project practice | Met | Redirect stubs at `plant_models/pwr-plant-v4/`, `-v5/`, `-v5-2/`, `rbmk-1986/`; `pwr-plant-v5-1/` retargeted; moved pages' breadcrumbs updated to the new depth |
| M17-6 | Static-only pages | AGENTS.md § Project intent | Met | No new external loads |

### Milestone 17 council review

Reviewed 2026-11-06 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS
(every relative link, breadcrumb and redirect target resolves), process &
documentation PASS_WITH_MINOR_ISSUES. No gatekeepers. Fixed inline: SL-1,
Windscale and TMI-2 wording on the to-do cards, ISSUE-018 nesting count.
See `ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 18 — Fictional plants: the Nixon from Saturn Run

Goal (user request, 2026-11-06): model the fictional US spaceship *Nixon* from *Saturn Run*
(Sandford & Ctein, 2015) from the authors' note and reactor excerpts. Decisions (user):
the novel's full-text scale (about 10 GWt per core, about 9 GW of waste heat); plant plus
mission budget; closed Brayton conversion with a Carnot check; Reactor 2 shutdown and
ribbon-damage scenarios.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M18-1 | Book-scale plant | User decision | Met | Author mode: 2 × 10 GWt, 55 % → 11 GWe, 9 GW waste heat (VASIMR losses on their own radiators) |
| M18-2 | Ribbon radiator | Authors' note | Met | Both-face flux 2εσT⁴ at the alloy freezing point (about 61 kW/m² at 605 °C vs the note's 65); alloy flow = Q/L; freezing time and sail geometry from ribbon thickness and speed; damage throttles the reactors |
| M18-3 | Mission budget like the authors' spreadsheet | User decision | Met (ad hoc) | Variable-exhaust constant-acceleration programme, braking only as hard as needed (coasting when even the weakest thrust is too much), arrival checked against distance, capture burn includes the arrival speed; scanned for the fastest arrival: 1,500 t dry, mass ratio ≈10 → 158 days, exhaust 45–300 km/s (book: 4–5 months, mass ratio 10, 35–300 km/s); straight-line, no solar gravity, stated on the page (ISSUE-018) |
| M18-4 | Closed Brayton with Carnot check | User decision | Met | Recuperated He–Xe Brayton, pressure ratio optimized; page shows that 55 % at a 600 °C radiator exceeds Carnot for any reachable hot-end temperature (rejection at about 910 K needs about 1,750 °C even ideal, about 4,250 °C for this Brayton; at 1,300–1,500 °C the cycle gives about 3–12 %) |
| M18-5 | Scenarios: Reactor 2 shutdown, ribbon damage | User decision | Met | Presets; shutdown from day 30 → about 195 days, R2 goes dark in the animation; 45 % sail loss → reactors throttled to about 93 % |
| M18-6 | Placed under Power generation › Fictional plants | User request | Met | `power-generation/fictional-plants/saturn-run-nixon/`; card on the shelf and on Power generation |

### Milestone 18 council review

Reviewed 2026-11-06 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS,
process & documentation PASS_WITH_MINOR_ISSUES. No gatekeepers. Fixed inline:
the voyage stopped about 0.2 AU short of Saturn (deceleration now targets the
remaining distance, coasts when even minimum thrust is too much, and capture
removes the arrival speed; the programme search scans instead of bisecting);
the Reactor 2 shutdown now runs the plant through two phases instead of
scaling a possibly throttled power twice; prose efficiency range (3–12 %) and
Carnot figure (about 1,750 °C) made consistent; the Brayton preset mentions the
sail overload; the radiator alloy is labelled as assumed. The book facts the
reviewer could not confirm from the summary (oxygen–hydrogen exhaust tuning,
1970s coffee-can reactor, Orbiter) are in the authors' note supplied by the
user. See `ISSUES.md` § Milestone council reviews. Merged to `main`.

## Milestone 19 — Cosmology section: Expanding Sphere Redshift Lab

Goal (user request, 2026-12-27): build version 1 of the simulator specified in
`projects/cosmology/expanding-sphere/SPEC.md` and open a Cosmology section for it.
Gravity (SPEC section 14) is out of scope.

| Req | Requirement | Source | Status | Evidence |
|---|---|---|---|---|
| M19-1 | New Cosmology section | SPEC § 2 | Met | `projects/cosmology/` with section `index.html` and `README.md`; linked from the root landing page, root `README.md` and `AGENTS.md` § Repository structure |
| M19-2 | Physics matches the acceptance tables | SPEC § 12 | Met | `?test=1` runs 53 checks, all passing (tolerance 1e-4 or tighter), covering every row of the tables |
| M19-3 | Two observers, sky views, readouts, shared charts, observable-universe edge and optional lines | SPEC §§ 7–10 | Met | `projects/cosmology/expanding-sphere/index.html` |
| M19-4 | Four expansion laws, editable arrangement, eight presets | SPEC §§ 3–5, 10 | Met | Same page; preset figures quoted in the text re-derived from the model |
| M19-5 | 360 px to desktop, light and dark, keyboard, reduced motion | SPEC § 11 | Met (ad hoc) | Headless Chrome checks, not committed |
| M19-6 | Static-only, self-contained page | AGENTS.md § Project intent | Met | One HTML file, Google Fonts only |

### Milestone 19 council review

Reviewed 2026-12-27 by an independent council reviewer covering all three
lenses: content integrity PASS_WITH_MINOR_ISSUES, static-site constraints PASS,
process & documentation PASS_WITH_MINOR_ISSUES. No gatekeepers. The reviewer's
own integrator, written from the SPEC formulas, agreed with the page on 4,230
observations. Fixed inline: the first-light caption (and SPEC § 10) wrongly said
every observer sees galaxies in order of starting distance; captions for
blueshifts seen from C, for no light at all, for nothing moving or growing, and
for a near-immediate turnaround; legend entries for lines that are not drawn.
See `ISSUES.md` § Milestone council reviews. Merged to `main`.

## v0.1 definition of done (forward-looking; not yet in scope)

Tracked here so later milestones can check items off against `AGENTS.md`'s
"Definition of done for v0.1" without re-deriving the list.

| Req | Requirement | Status |
|---|---|---|
| V1-1 | Runs as a static site | Met (Milestone 2) |
| V1-2 | Loads generated JSON | Met (Milestone 2) |
| V1-3 | Interactive chronological Sankey/alluvial subset | Partial (Milestone 4, small 7-link Mediterranean/Europe subset; see M4-6/M4-8 caveats) |
| V1-4 | Simple timeline | Partial (Milestone 5; a first D3 Gantt-style bar-per-box timeline exists with click selection, year-range filter, and SEAI overlay — see M5-1..M5-9 — but not yet the poster's own lane/segment geometry or population-based width) |
| V1-5 | Select a historical box | Met (Milestone 2 box-list; Milestone 4 adds alluvial node/link selection for the Links subset, see M4-6) |
| V1-6 | Updates an inspector | Met (Milestone 2) |
| V1-7 | At least one region filter | Met (Milestone 2) |
| V1-8 | Deployable to GitHub Pages | Met (live since Milestone 0; Milestone 2 content not yet merged to `main`) |
