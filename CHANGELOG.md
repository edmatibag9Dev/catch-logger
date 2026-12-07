# Changelog

All notable changes to Catch Logger are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/), newest first; dates are America/Los_Angeles.
Gitignored data files (exported trip CSV/JSON, `.env`, `CONFIG.local.md`) are never committed.


## [2.1.1] — 2026-12-07

### Changed — the headline total now says whose price it is

The sticky footer shows the **cheaper** of the two processors, but the per-fish
prices in the catch list are always Fisherman's. When Five Star wins, the lines
do not sum to the headline and nothing on screen explained why — a day's fish
could add up to one number while the bar below showed a smaller one.

No arithmetic changed. Both numbers were always right; only one of them was
labelled.

- The footer caption now names the processor being quoted: `trip estimate · Five Star`.
  On a tie it reads `either`.
- The catch list carries a one-line note that per-fish prices are Fisherman's.

### Added

- **A version in the header** (`Offline · saves to this phone · v2.1.1`), from a
  single `APP_VERSION` constant. There was no way to tell which build was on the
  phone — which is how a cost fix got tested against the wrong tab and the result
  misread as a failure.
- 6 DOM assertions (33 → 39), including that the footer label flips to Five Star
  at the same moment the total does.

Service worker cache bumped `catch-logger-v3` → `catch-logger-v4`.


## [2.1.0] — 2026-12-07

### Fixed — the dock path pooled under-12 pounds and tested the pool

Reconciling a paid invoice against the app showed the two disagreeing. Part of
that gap was a real bug.

`actualDays()` turned the dock's bulk figures into synthetic fish — one 12 lb+
block and one under-12 block per species — and then priced the under-12 block
through the ordinary per-fish tier test. Two 11.5 lb yellowtail pool to 23 lb,
`23 < 12` is false, so they silently repriced at $1.95 instead of $2.80.

Those pounds are under-12 pounds **by construction**: they were typed off the
invoice's small-fish lines, where the processor already made the call fish by
fish at the scale. The block must not be re-tested. `dockFish()` now flags it
`u12pool:true` and `isUnder12()` honours the flag. The species gate still binds
— the flag cannot make a Wahoo under-12 eligible — and nothing on the estimate
side sets it, so logged fish are unaffected.

This is the **same error** as the v1 value-added bug that prompted the v2
rewrite: pooled pounds tested against a per-fish threshold. It survived because
it sat in `index.html`, outside `engine.js` and outside the tests, and because
every earlier invoice happened to have under-12 blocks that were themselves
under 12 lb. The earlier trip on file could not have caught it.

### Changed

- **`dockFish()` moved into `engine.js`** from `index.html`. Code that picks a
  rate is cost math and belongs under test, wherever it used to sit.
- `dockFish()` clamps under-12 pounds to the species total, so a typo in the
  under-12 field can no longer invent pounds.

### Added

- **Golden-invoice tests.** Paid Fisherman's invoices now reproduce to the cent
  as acceptance tests. They are catch records and bill amounts, so the real ones
  live in `goldens.local.json` (gitignored); `goldens.example.json` holds
  synthetic cases of the same shape so a fresh clone still runs the gate.
- 16 new engine assertions (61 → 77), covering pooled under-12 blocks, the
  species gate against the flag, value-added riding only the 12 lb+ block, and
  the clamp.
- `SPEC-catch-log.md` §3.1 now states the estimate-side and dock-side tier
  rules separately. They were always different; only one was written down.
- `goldens.example.json` — the committed, synthetic golden cases, and
  `goldens.local.json` in `.gitignore` for the real ones.

### Note — one invoice line is still unexplained

One invoice billed a fish **over 12 lb at the under-12 rate**. The app
reproduces it, because the dock path takes the invoice's under-12 pounds as
stated. Whether the processor mis-keyed it or
“Fish Under 12 lbs” is a selectable *option* rather than a weight tier is an
open question for the counter — the invoice's own column header is **Option**.
If it is an option, the estimate side's model of the tier needs revisiting too.

Service worker cache bumped `catch-logger-v2` → `catch-logger-v3`.


## [2026-10-10] — LICENSE names the GitHub handle

### Changed
- `LICENSE`: the copyright holder is now the GitHub handle `edmatibag9Dev` instead of the owner's
  full name. Public repos attribute to the handle (repo standard §8).
## [2026-10-10] — Conform to repo standard 2026-10-09

Documentation and repo-hygiene only. No change to the app, the cost engine, or stored data.

### Changed
- `CONTRIBUTING.md` replaced with a verbatim copy of the current canonical standard
  (the repo held an older 2026-06-02 version). No repo-specific rules were in the old copy.
- `README.md` — the merged "Overview / Purpose" section is split into its own
  **Project Overview** and **Purpose** sections, and "Known Limitations / Workarounds"
  into **Known Limitations** and **Workarounds** (one workaround per limitation).
  Owner's full name removed from the public README. Added a "Last updated" line.
- `AGENTS.md` — added the `Standard:` stamp line, a final verification gate that runs
  `repo-check.py`, and refreshed the File map rows for `CONTRIBUTING.md` and `.gitignore`.
- `CHANGELOG.md` — now declares Keep a Changelog format.

### Added
- `.gitignore` entries required by the standard: `.env`, `.env.*`, `!.env.example`,
  `CONFIG.local.md`, `*.bak*`, `.venv/`, `__pycache__/`, `node_modules/`.

## [2.0.0] — 2026-07-12

Per-fish catch logging. **Breaking** — new storage key, new cost model, and two
corrections to the processing math that change what you'll be quoted.

### Fixed — the value-added model was wrong

Both errors were carried identically by v1, the Numbers calculator, and the planner
webpage. All three agreed with each other, and all three were wrong — which is
exactly why penny-for-penny parity checks never caught it.

- **The 15 lb value-added minimum is per FISH, not a pooled per-species total.**
  v1 pooled a species' value-added pounds for the day and tested that pool against
  the minimum, so two 10 lb yellowfin (20 lb pooled) could bill as 20 lb of smoke —
  value-added the processor will not perform. Pounds do not pool across fish. A
  15 lb allocation must come from a single fish of at least 15 lb.
- **Canning had no minimum at all.** `spCost()` applied the minimum to smoke and
  jerky but passed canning straight through unchecked; the rates sheet label even
  read *"Value-added minimum (smoke/jerky)"*. Canning carries the same 15 lb
  minimum. A 5 lb canning entry used to bill $27.50 that would never appear on a
  real invoice.
- **Sub-minimum value-added is now blocked at input.** v1 silently zeroed it and
  billed those pounds as plain fillet, with nothing on screen to say so.

### Changed — tier is species-gated

- Under-12 pricing now depends on the species *and* the fish's weight. Wahoo,
  Bluefin, and White Seabass never price at Fisherman's under-12 rate no matter how
  small the fish. Yellowtail, Yellowfin, Rockfish, Lingcod, Dorado, and Halibut do.
- Because every value-added fish is ≥ 15 lb (hence ≥ 12 lb), its fillet remainder
  always bills at the 12 lb+ rate. **Tier now only matters for fish carrying no
  value-added.**

### Added

- **Per-fish logging.** Every fish gets a row: species, whole weight, time, notes.
  One entry serves as the legal count record, the catch journal, and the cost input.
- **Fish count** — captured for the first time, and required by law. Pounds drift;
  count doesn't.
- **Under-12 pounds are now derived, never typed.** The most error-prone field in
  v1 is gone.
- **Value-added is allocated from a specific fish.** The affordance appears only on
  a fish that can actually source it (≥ 15 lb, eligible species), with a live
  remaining-allowance readout and the minimum stated before you hit it.
- Species tile grid — two taps to log a fish. No dropdown on a rolling deck.
- Four new species: **Dorado, White Seabass, Halibut, Lingcod**, plus **Other**
  (custom name + under-12 toggle; custom species never carry value-added).
- Borderline flag (`~`) on fish between 10–14 lb, where a rail estimate can flip
  rate tiers.
- Sticky day/trip totals bar on the log page.
- **Count-integrity check at the Dock** — fish logged vs. fish the processor scaled.
- `navigator.storage.persist()`, and a richer CSV export (compliance count table +
  fish-by-fish journal detail).
- Cost engine extracted to **`engine.js`** — one source of truth, no more copies to
  drift.
- Test suites: `test-engine.js` (61 assertions) and `test-dom.js` (33 assertions).

### Removed

- Bulk pounds-per-species entry, and the hand-typed under-12 field.
- The day-level value-added panel on the At-sea tab — value-added lives on the fish now.
- The `sub` and `tier` species flags, and the "value-added comes off the big fish
  first" ambiguity. We now know exactly which fish went to smoke.

### Migration

v1 data is **not** converted. Bulk pounds cannot be faithfully expanded into fish
rows (a 180 lb yellowtail total is not one 180 lb fish), and v1's value-added
figures may encode pricing the processor won't honor. On first load, v1 state is
preserved under `catchlogger.v1.backup` and offered as a JSON download from the
Summary tab. v2 starts with a clean trip.

### Known follow-on

The Numbers calculator (`Saltwater_Fish_Processing_Calculator.xlsx`) and the planner
webpage still carry the old pooled minimum and the missing canning minimum. **Until
they're fixed they will disagree with this app — and this app is the correct one.**
`Catch_Logger.html` in the project root is a stale v1 clone and should be deleted.

## [1.0.0] — 2026-06-21

### Added
- Initial release: offline, installable PWA for logging a saltwater trip's catch
  and estimating fish‑processing cost with no internet at sea.
- **At sea** tab — per‑day catch log by species (pounds), optional value‑added panel
  (smoke / jerky / canning, collars, gill & gut, shipping boxes), per‑day cheaper‑
  processor result, running trip estimate, auto‑save to local storage.
- **Dock** tab — whole‑trip actual weights by species (one drop‑off), processor
  selection, real invoice entry, and invoice‑vs‑computed reconciliation.
- **Summary** tab — estimate vs. actual (pounds + cost), CSV export via iOS share
  sheet, copy‑to‑clipboard trip summary, full JSON backup, and an editable rates panel.
- Cost engine mirrors the Saltwater Trip Planner webpage and Numbers calculator
  penny‑for‑penny (12 lb+ / under‑12 tiers, under‑12 split for yellowtail & yellowfin,
  value‑added 15 lb minimum, collars, gill & gut, cash/card fees, $100 deposit, shipping).
- Service worker for full offline operation after first load; web manifest and
  branded home‑screen icons (180 / 512).
- Two processors with June 2026 published rates: Fisherman's Processing, Five Star.

### Notes
- Deposit applied once at the trip level (cleaner than the Numbers sheet's per‑day display).
- All catch data stays on the device; only the blank app is hosted.
