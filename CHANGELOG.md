# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]
### Internal
- **T-045 — Always run the latest Node 26 in CI and release** (2026-12-27):
  both workflows set `check-latest: true` on `actions/setup-node`; without it the
  runner's cached, possibly outdated 26.x was used, missing security releases.
  Not shipped to npm.

## [2.7.0] - 2026-12-14
### Security
- **T-044 — Harden CI/release supply chain and the local demo server** (2026-12-14):
  the demo server (`demo/serve.mjs`) now listens on 127.0.0.1 only (it used to bind every
  interface and serve the repo root, `.git` included, to the LAN) and its path check no
  longer lets a sibling folder sharing the prefix through. CI/release actions are pinned
  to commit SHAs, npm in the release job is pinned, and Dependabot watches the actions.
### Internal
- **T-042 — Run the no-printer harnesses in CI on every push and PR** (2026-10-26):
  `.github/workflows/ci.yml` runs `node --check src/niimbot.js` and every
  `test/*.test.js` on each push to `main` and each pull request. Not shipped to npm.
  A green run says nothing about printing; hardware confirmation is still manual.
### Changed
- **T-041 — A roll remembers its millimetres; the pixels come from the connected printer**
  (2026-10-07): the demo stored a roll as the pixel size of one model (a roll registered
  on the B1 Pro carried 300 dpi / 584 px onto a D110_M). A roll record is now
  `{ w_mm, h_mm, name?, color? }`, and one resolver picks the size for the SELECTED
  printer: a shipped size made for that model, else a shipped size with the same mm and
  dpi, else a custom `C<w>x<h>_<model>`. Changing the model re-resolves the roll; the
  Rolls list shows millimetres only. `label-memory.js` 1.1.0 accepts mm-only records
  (additive; legacy `{ size }` still read). Rolls saved lying down (e.g. a 15 mm roll
  as 50 × 15) must be forgotten and re-saved. No print path changed.
### Added
- **T-043 — Several printers per page: one driver instance per printer** (2026-11-02):
  `Niimbot.create()` returns an independent driver (own connection, waiter queue, detected
  model, `PACE_MS`/`WRITE_MODE`/`BUNDLE`/page-wait settings) with the same API as `Niimbot`,
  so one page can drive a B1 and a D11 at once. The global `Niimbot` is now the default
  instance plus `create`; single-printer callers are unchanged. `DEBUG` stays one shared
  switch. New harness `test/instances.test.js`. Verified without printers only —
  two printers printing simultaneously is outstanding on hardware.
- **T-040 — Add the D110_M (model id 2320, 203 dpi) and its two round-corner sizes**
  (2026-10-07): a real D110_M connects as "unknown (id 2320)"; `MODEL_IDS` now has it
  (task `v4`, 203 dpi, `pagesPerJob: 1`), `registry.json` has `d110m` plus `T15x50_d110m`
  and `T12x40_d110m` (96 px head), and the demo knows its printhead. Identified on
  hardware (connect + status only); dpi, task and head width are upstream claims and
  NOTHING was printed — hardware confirmation is outstanding.
- **T-039 — Bundle frames by default on the D11_H** (2026-09-11): `MODEL_IDS`
  entry 528 (Niimbot D11_H) now defaults `bundle: true`. This is a hardware
  confirmation, not a diagnostic change: on real paper, on a real D11_H, a
  10-page batch (99-208 frames per page, `test/fixtures/qdc-etiquetas/`) printed
  ZERO labels with `bundle: false` (one unconfirmed BLE write per row frame,
  dropped silently — the same failure mode that broke v1.3.3 and v1.3.4). With
  `Niimbot.BUNDLE = true` (T-037) and nothing else changed, the SAME batch
  printed whole TWICE, continuous like the official app, in 10.5 s, with `rows
  confirmed: 259/259` on all ten pages; a page's upload dropped from ~2080 ms to
  ~334 ms, under the ~900 ms the printer takes to print a row, which is what
  removes the pause between labels. Also confirmed on the worst case tried: 3
  pages of 260 distinct rows each (the per-page ceiling at this height), same
  row-confirmation. No other model was touched or measured — this is per-model,
  not per-task.
- **T-038 — Catch a truncated upload with the 0xD3 row-received counter** (2026-09-10):
  the printer volunteers, unasked, a `0xD3` notification during row upload naming the
  last row index it has actually received (big-endian, 0-based); the driver used to file
  it into `lastUnsolicited` and drop it. It is now tracked per page (as the MAX seen, not
  the last, since one page can emit it more than once) and compared once `PageEnd`
  (`0xE4`) itself has been acked — the case this closes is a page whose PageEnd is
  confirmed while rows were still silently dropped underneath it, reproduced on a D11_H
  in "paced" write mode. When the counter falls short, the job is rejected exactly like
  an unconfirmed page: `PrintEnd` is sent first (so the paper still feeds out), then the
  rejection names both the row actually received and the row the page needed. A page
  with no `0xD3` at all is left alone and does NOT fail — most models have never been
  seen emitting it (only the D11_H and B2 Pro have), and treating silence as failure
  would break every one of them. `PAGE_PIPELINE` deliberately skips this check: under
  pipelining the next page's tracker reset can race the previous page's `0xD3`, and an
  alarm attributed to the wrong page would be worse than none. NOT hardware confirmation:
  nothing here has been run against a real printer.
- **T-037 — Let the caller override the per-model frame bundling** (2026-09-10):
  `Niimbot.BUNDLE` (`null` | `true` | `false`, default `null`/auto) is a new DIAGNOSTIC
  knob that overrides the per-model frame-bundling decision (`MODEL_IDS` `bundle`) at
  write time. It exists because the D11_H sends one BLE write per row frame
  (`bundle: false`) and a 208-frame page cuts short on paper while shorter pages come out
  whole, yet there was no way to even TEST bundling on that model — `_bundleAllowed` was
  fixed at connect from `MODEL_IDS` with no public override. An invalid value throws
  `TypeError` naming the three accepted values rather than being ignored. Two paired
  read-only getters, `Niimbot.DETECTED_BUNDLE` (the connected model's real default) and
  `Niimbot.EFFECTIVE_BUNDLE` (what `sendBundled` is using right now), let a tester tell
  "the override took effect" from "it was already that" — the connect summary line now
  reports both (`bundle=<effective> (detected=<model>)`). The per-model default keeps
  ruling normal use; bundling itself is only validated on the B1 and M2-H. NOT hardware
  confirmation: nothing here has been run against a D11_H yet.

## [2.6.0] - 2026-09-10
### Added
- **Hardware confirmation, 2026-09-10** (D11_H): `PAGE_PIPELINE` was run on paper, twice.
  Four T12x22 labels came out whole, in order, with no short and no repeated label, and
  with no stop between them — the printer feeds continuously, the way the official app
  does. The batch took **4685 ms** against ~12000 ms for the same four labels with the
  flag off, and each `PageEnd` was acked in **169-193 ms** instead of the 2057-2684 ms
  measured in the sequential path. Since the image, the write mode, the connection and
  the session were identical, that 2-to-2.7-second window was never work the printer was
  doing; see `docs/NOTES.md`, *The `PageEnd` ack is not slow, it is parked*. **The flag
  still defaults to `false`:** this is four light pages on one model, and the ten-heavy-page
  batch that motivated the whole investigation has not been run with it on.
- **T-036 — Pipeline the next page while the previous ack is in flight** (2026-09-10):
  `Niimbot.PAGE_PIPELINE` (boolean, default `false`) is a new DIAGNOSTIC knob for
  `printBatch`'s single-job streaming loop. Off, the loop is byte-for-byte what it was
  before. On, it sends the next page's data without waiting for the current page's
  `PageEnd` (0xE3→0xE4) ack first — motivated by a D11_H measurement (docs/NOTES.md)
  where that ack alone costs 2.0–2.7 s per page and the printer visibly stops and dries
  between labels with no retraction, while the official app prints 4 different labels
  emended together and this driver's own `copies:4` also comes out continuous. Every
  page's ack is still collected and covered in full before `PrintEnd`, so the
  unconfirmed-job guarantee holds exactly as before: any page whose ack never comes back
  still ends the job as unconfirmed, `PrintEnd` sent first, throw after. The flag stays
  off by default because nobody has confirmed on paper that the printer accepts the next
  page while the previous ack is outstanding. Covered by a throwaway harness (not
  committed to `test/`); the required suites (`test/dispatch.test.js`,
  `test/unconfirmed.test.js`, `test/one-page-per-job.test.js`, `test/pacing.test.js`) all
  still pass unchanged, since the flag defaults off.

### Changed
- **T-035 — Let the driver wait for more than one response at a time** (2026-09-10):
  the notification dispatcher's single `pending` slot is now `pendingQueue`, a queue of
  `{ cmd, resolve }` waiters — a notification resolves the first queued entry whose
  `cmd` matches (or the first "any opcode" entry, as the handshake already relied on),
  removing only that entry, and a timeout clears only its own entry instead of the
  whole slot. This is a refactor with **no behaviour change**: nothing sends in
  parallel yet, so every caller still registers, awaits, and clears one waiter before
  the next exists — the queue's extra capacity is unused until a caller needs it (see
  T-036). Covered by the new `test/dispatch.test.js`.

- **T-034 — Raise the PageEnd deadline, with the measurement behind it** (2026-09-10):
  `PAGE_ACK_MS` goes from the unmeasured, inherited `3000` to **`10000`**, with margin over
  the distribution measured on a D11_H (10 PageEnd acks in a 10-page batch, 2057–2684 ms;
  see `docs/NOTES.md` and `docs/protocol-v4.md`) and over an earlier run that exceeded 3000
  by ~70 ms and killed the job. Also: the log lines that claimed a page was "buffered
  (PageEnd acked)" now say only `PageEnd acked` — "buffered" was never something the driver
  could know.

### Added
- **T-033 — expose the PageEnd timeout and log how long each ack took** (2026-09-10):
  `PAGE_ACK_MS` (default 3000, unchanged — that value is still unmeasured, only now
  it's a knob instead of a literal) replaces the hardcoded `3000` in the PageEnd
  (0xE3→0xE4) wait inside `sendPagePacked`, exposed as a getter/setter alongside
  `PAGE_WAIT_MS` — the two are distinct: `PAGE_ACK_MS` is the deadline for ONE
  page's ack, `PAGE_WAIT_MS` is the deadline for the whole job's printed-page
  counter. Every PageEnd now logs how long the ack took (or, on failure, how long
  it waited before giving up), and an unconfirmed-page error now names the
  `PAGE_ACK_MS` ceiling that expired. Prompted by a 10-page batch on a D11_H
  reported cut off mid-page-1, where `PAGE_ACK_MS` was the prime suspect and there
  was no way to raise it or see how long the ack had actually taken.

## [2.5.0] - 2026-09-10
### Added
- **Hardware confirmation, 2026-09-10** (recorded by T-031): the status line after *Identify* and the
  battery reading below it were seen working on three printers, a B1, a B1 Pro and a
  D11_H. That confirms the line renders and is populated on those three. It also
  confirms, against the official NIIMBOT app, the `"enum"` scale on two of the three:
  the B1 read chargeLevel 4 against the app's 100% (a percent scale would have shown
  4%), and the D11_H read chargeLevel 3 against the app's 75%, the non-trivial case
  since it isn't a scale endpoint. Every other model's `"enum"` still rests on the
  upstream default, unmeasured here. Also on 2026-09-10, the `T12x22` size
  (`registry.json`) was printed on the D11_H with its `offset_y_px` -6 applied and
  came out registered correctly — that -6 had only been derived from an offset-0
  print before, not seen printed.
- **T-032 — the B1 and the D11_H enum scale is measured now, not assumed**
  (2026-09-10): the `MODEL_IDS` comments for the B1 (4096) and the D11_H (528) said
  `"enum"` was only the upstream default, unverified on those models. The hardware
  confirmation above measured both against the official NIIMBOT app — B1 chargeLevel
  4 against the app's 100%, D11_H chargeLevel 3 against the app's 75% — so both
  comments now say MEASURED, with the reading that confirms it. No other model's
  comment changed: for those, `"enum"` is still the unverified upstream default.
- **T-030 — show lid, paper and battery right after identify** (2026-09-10):
  the *Identify* button already read the printer's status to restore the
  remembered label size for the tag on the roll, then threw the reading away.
  It now keeps that reading and appends the same lid/paper/battery phrase the
  *Read status* button shows (with its per-field evidence marks and the
  battery "(inferred)" note) to the identification message — without a second
  status read. `demo/index.html` gets a new pure helper, `statusSummary(st)`,
  extracted from the *Read status* handler and used by both handlers so the
  phrase can't diverge between them; it returns `null` when the heartbeat
  wasn't decoded, and the caller decides what to show. If the status read
  fails, the identification message stays up and the failure is only logged —
  the existing fault isolation was preserved, not changed.
- **T-029 — report the battery level, per model**: the same heartbeat byte
  (`chargeLevel`) is a 0-100 percent on some printers and a 0-4 level on others, and
  niimbluelib#28 (2026-09-10) is what first told the two apart. `MODEL_IDS`
  (`src/niimbot.js`) now carries a `batteryScale` per model — `"percent"` for the B1
  Pro (4097, **MEASURED here**: `chargeLevel` read 0x50/80 across six captures and
  0x28/40 in another, matching `0x40[0x0a]` on the same connection) and the B2 Pro
  (6912, from niimbluelib#28's upstream claim, not measured here), `"enum"` for every
  other model (the upstream's documented default, not verified one by one). A new
  pure reporter, `Niimbot.battery(status)`, converts `chargeLevel` per that scale and
  returns `{ raw, scale, percent, text, evidence } | null`; a raw value outside its
  model's range (enum > 4, percent > 100) is reported as `scale: "unknown"` with
  `percent: null` rather than coerced into a plausible-looking number, and a status
  with no decoded heartbeat returns `null` rather than a fake zero. Like
  `readiness()`, it is pure and wired into no print path. The demo's *Read status*
  panel (`demo/index.html`) now shows the reporter's text on the status line, marked
  "(inferred)" whenever the evidence isn't `observed`, and shows nothing when
  `battery()` returns null. `test/battery.test.js` covers percent/enum conversion,
  both contradiction cases, and the no-heartbeat null case.
- **T-027 — ship the two cable-flag sizes at 203 dpi** (`registry.json`): added
  `T30x45_b1` (30 × 45 mm cable flag, 203 dpi, `code` "T30*45+50", 240 × 360 px) and
  `T25x38_b1` (25 × 38 mm cable flag, 203 dpi, `code` "T25*38+40", 200 × 304 px), the
  B1 (203 dpi) siblings of the existing 300 dpi `T30x45`/`T25x38` entries — the demo's
  exact-dpi filter (`demo/index.html:343`) meant a B1 user saw no cable-flag size at
  all. Geometry is derived from the B1's own 8.0 px/mm scale (`T50x30_b1`) and was
  **CONFIRMED on paper 2026-09-10**: both sizes were printed on a B1, with no side
  clipping and correct registration in the paper direction. No `offset_y_px` on
  either entry: nothing to correct.
- **T-026 — ship the D11 12×22 mm label size** (`registry.json`): added `T12x22`
  (12 × 22 mm, D11_H, `code` "T12*22", 300 dpi, 142 × 260 px, `offset_y_px` -6), a size
  measured on paper 2026-09-10 that previously existed only in the demo's Rolls panel,
  which saves to the browser of whoever typed it and does not travel to anyone else.
  Scale follows `T15x30` (30 mm -> 354 px = 11.8 px/mm); `offset_y_px` -6 is measured,
  not computed, correcting a registration offset observed on the printed label.

### Fixed
- **T-025 — tell "no Web Bluetooth" apart from "insecure context"**: `connect()`'s
  `!navigator.bluetooth` check (`src/niimbot.js`) and the demo's matching warning
  (`demo/index.html`) blamed HTTPS unconditionally, and that sent a real user looking in
  the wrong place — they were already on
  HTTPS, and the real cause was his browser (Brave) not exposing Web Bluetooth at all,
  which it keeps behind a flag by default. Both now branch on `isSecureContext`
  (`root.isSecureContext` in the driver, `window.isSecureContext` in the demo, which is
  what the browser itself gates the API on): secure context + no API now says the
  browser doesn't expose Web Bluetooth and names Brave as the likely cause; insecure
  context keeps the original HTTPS/localhost message. `isSupported()`'s signature is
  unchanged (`!!navigator.bluetooth`). Covered by
  `test/bluetooth-unsupported.test.js`, both branches passing with no printer
  involved.

### Added
- **T-024 — issue template for model reports** (`.github/ISSUE_TEMPLATE/model-report.yml`,
  `.github/ISSUE_TEMPLATE/config.yml`): a GitHub issue form asking for the model id read on
  connect, the printer model printed on the box, the Bluetooth name shown in the chooser,
  label size, what happened, and the demo console output, plus a checkbox confirming the
  report is from real hardware. `config.yml` keeps blank issues open and points to the live
  demo so reporters read the model id before filing.

### Fixed
- **T-023 — narrow `T50x30` to the printhead width the B1 Pro reports**: `w_px` for the
  B1 Pro's `T50x30` entry drops from 584 to **576**, matching the head the printer itself
  reports via `probe(0xdc,[0x03])` (model id 4097, read 2026-09-07). The rightmost 8 px
  (0.68 mm) of every B1 Pro label sent at 584 was silently dropped, no error at any layer
  — the same defect T-020 retracted for the M2-H, now measured on the B1 Pro itself. The
  576 figure **is confirmed on paper** (docs/NOTES.md, 2026-09-07): printing four 4 px
  steps at columns 568, 572, 576 and 580 with `w_px` 584, the steps at 568 and 572 came
  out and those at 576 and 580 did not, so columns 0-575 print and 576 does not — but that
  confirmation predates this task; this change itself only edits `registry.json` and
  `README.md` and exercises no print path. `T50x30_m2h` (567) and `T50x30_b2pro` (576) are
  untouched.

## [2.4.0] - 2026-08-15
### Added
- **T-017 — bring-up harness for the browser console (`test/bringup.mjs`)**: the tests that
  actually brought up the B2 Pro and the N1 on 2026-08-14, as one call each, loaded from the
  demo page's console with `await import("../test/bringup.mjs")` (relative on purpose — it
  resolves the same on `localhost:8080/demo/` and on the Pages site). Steps: `info()`
  (spends no labels; decodes the printhead width from `0xDC[03]` and the ASCII serial from
  `0x40[0b]`, and says plainly when the model refuses the head report, as the N1 does),
  `dpi({ h_mm })` (the row-numbered ruler that settled the N1 — it asks *where a mark
  landed*, not *whether it fit*, because an absent mark has more than one cause),
  `head({ widths })` (stacked bands bounding the head from both sides), `copies({ n })`
  (does a multi-page job print every page, or only page 1 like the D110?), `task()` and
  `help()`. Every step drops the link first — `connect()` returns early on an open link and
  `b1Handshake()` only runs inside `connect()`, so a step reusing a connection silently
  skips the handshake the D110 needs to print at all. **No step decides whether a print
  succeeded**: it logs what to look at, sends, and states the reading rule; the paper
  decides. `task()` deliberately does not auto-retry. Ships as a browser-side ES module with
  zero dependencies and no build; `package.json`'s `files` whitelist keeps `test/` out of
  npm. Nothing in `src/niimbot.js` or the demo changed, and **the harness has not yet been
  run against a printer** — that is the maintainer's step.
- **T-015 — N1 label size `T14x50`**: `registry.json` gains the N1's first size —
  14 × 50 mm, 203 dpi, **96 × 400 px**, margin 6 — so the demo stops offering the N1 only
  sizes that belong to other printers. **`w_px` 96 is the printhead, not the label**:
  14 mm at 203 dpi is 112 px, so ~1 mm on each side never prints, and that is the printer.
  The 96 is what T-014 was missing, and it was pinned on hardware (2026-08-14) by **two
  bounds from opposite sides**, not one reading: a row-numbered ruler print whose two-digit
  `50` survived while three-digit labels were cut puts the head at **≥ ~96**, and five
  stacked bands (80/96/104/112/120 px) that came out identical from 96 up and narrower at
  80 put it at **≤ 96 and > 80**. The intervals meet at 96, which is also the
  stride-aligned multiple of 8 — the same reasoning that fixed the D110's head. `h_px` 400
  is arithmetic from the measured 203 dpi (50 mm × 7.992).
  `T14x50` comes out geometrically identical to the D110's `T15x50` (96 × 400), but the two
  stay separate entries and neither offset is copied from the other — see the T-019 + T-022
  entry below for the value this size ships with. Data only; no code path changed.
- **T-014 — Niimbot N1 (model id 3586)**: the seventh printer validated on real hardware
  (2026-08-14, capture in `docs/NOTES.md` § *N1*). `MODEL_IDS` gets a `3586` entry
  (`task: "b1"`, `dpi: 203`, `paced: true`, `bundle: false`) and `registry.json` a `n1`
  model (`name_prefixes: ["N1"]`, so the demo's chooser and dropdown find it).
  `task: "b1"` is measured: driven as `v4` the printer answered the 13-byte SetPageSize
  and PageEnd with an undocumented `0xdb 06` and nothing else — the D110's refusal
  signature, now a two-model tell — while driven as `b1` every command acked, the page
  counter reached 1 at 100 %/100 % and PrintEnd (`0xf3→0xf4`) closed the job.
  **`dpi: 203` is measured and contradicts the spec sheet: the N1 is sold as 300 dpi.**
  A row-numbered ruler on a 14 × 50 mm label was truncated after row 350, and row 350
  landed ~45 mm down (~7.8 px/mm, against 7.99 for 203 dpi); at 300 dpi it would have
  sat 29.6 mm down leaving ~20 mm blank. **It shipped with no label size on purpose**: at
  that point the printhead was only bounded (96 ≤ head < 113 px), and guessing 112 px for a
  14 mm label would silently clip the right edge — the failure `T15x50`'s `_note` records
  on the D110. The head was pinned at 96 shortly after, and `T14x50` ships (see T-015
  above).
  **Not measured, and the comments say so:** `paced: true` is the mode that worked
  (`IS_MAC` forced it; unpaced was never tried), `bundle: false` is the conservative
  default, and the absence of `pagesPerJob` is untested — `copies > 1` was never run on
  this printer, and the D110 is the same task, dpi and label family and prints only
  page 1.
- **T-013 — Niimbot B2 Pro (model id 6912)**: the sixth printer validated on real
  hardware (2026-08-14, capture in `docs/NOTES.md` § *B2 Pro bring-up*), and the first
  brought up with **no driver change at all** — it printed end to end from the console
  before it was ever in the registry. `MODEL_IDS` gets a `6912` entry (`task: "v4"`,
  `dpi: 300`, `paced: false`, `bundle: false`); `registry.json` gets a `b2pro` model
  (`name_prefixes: ["B2"]`, so the demo's chooser and dropdown now find it) and a
  `T50x30_b2pro` size (576 × 354).
  `task: "v4"` is measured, not assumed: the 13-byte SetPageSize (`0x13→0x14`) and
  PageEnd (`0xe3→0xe4`) — the two commands the D110 goes silent on when it is driven as
  `v4` — both acked here, and PrintEnd (`0xf3→0xf4`) closed the job. `dpi: 300` is
  measured against the label rather than a datasheet: a 354 px block filled a 30 mm
  label exactly and left ~20 mm of white beside it (at 203 dpi it would have been 44 mm
  and overrun). **No `pagesPerJob`, and that absence is measured too** — `copies: 3`
  printed three labels with the printer's counter stepping page 1 → 2 → 3, which is
  exactly where the D110 stops at one. `T50x30_b2pro`'s `w_px` of 576 has two
  independent sources agreeing: the printer reports it itself via
  `probe(0xdc, [0x03])` (`de` bytes 4-5 = `02 40`), and 576 printed edge to edge on a
  50 mm label. It is the **fourth** 50×30 entry and the **third** at 300 dpi — pair a
  size with its model, not just its dpi.
  **Not measured, and the code comments say so:** `paced: false` and `bundle: false`.
  The capture ran paced only because `IS_MAC` forces it; unpaced was never tried on
  this unit.

### Changed
- **T-011**: bumped the release workflow's `actions/checkout` and `actions/setup-node`
  pins from `@v4` to `@v7` (`.github/workflows/release.yml`), ahead of GitHub retiring
  the Node 20 runtime those majors declare. Syntax-verified only — the workflow only
  runs on a `v*.*.*` tag push, so this is unverified end-to-end until the next release.

### Fixed
- **T-020 — the registry still asserted what `NOTES.md` had retracted (M2-H printhead)**:
  two `_note` fields in `registry.json` (`models.m2h` and `sizes.T50x30_m2h`) still said the
  M2-H head "reaches at least 584", a claim `docs/NOTES.md` withdrew on 2026-08-13 when
  `probe(0xDC, [0x03])` came back reporting **576**. Both notes now say what is actually
  known: the printer **reports** 576; solid black at 584 did print edge to edge and that
  observation is real, but 584 − 576 = 8 px = 0.68 mm and a border hides that, so the
  conclusion was too strong; and the comparison that would settle it — solid black at 584
  versus at 576 — **has not been run**, so 576 is reported, not confirmed on paper. No value
  changed: `w_px` stays **567**, and both notes still carry the reason it is 567 (a
  deliberate ~1.4 mm right margin for **ribbon drift**, this being a thermal-transfer
  printer). Also in `README.md`, the Troubleshooting row for slow labels and the demo's
  button list said `copies` means "one upload" without qualification — true on most models,
  false on the `pagesPerJob: 1` ones (D110, N1), where the driver sends N complete jobs and
  the image crosses BLE N times; both now carry that caveat. Prose only — no code path and
  no data was touched.
- **T-021 — the demo's test print lost text off the sides of a narrow label**: `drawTest`
  sized its font from the label height alone (`h_px * 0.16`), which is fine on landscape
  labels and wrong on the first portrait one — on the N1's `T14x50` (**96 × 400 px**) that
  is a 64 px font on a 96 px wide canvas, so "NIIMBOT TEST" ran off both edges. A canvas
  draws past its own edge without an error and the driver has nothing to complain about,
  so the only symptom was **half a word on the paper** while everything reported success
  (found on an N1, 2026-08-15, from the demo's own "Connect and print" button). The
  height-derived size is still the STARTING size, so every landscape label looks exactly
  as before; it is now shrunk until `measureText` fits between the margins, with a 6 px
  floor. This is the same shrink-to-fit `drawReal` already did for its own lines, now a
  shared `fitFont()` helper used by both. Verified headlessly by
  `test/draw-fit.test.js` (font fits the drawable width at 96 × 400; a 584 × 354 label
  still gets the unshrunk 57 px). **A real print at `T14x50` is outstanding** — the
  harness proves the font shrinks, not that the label looks right.
- **T-016 — the demo's printhead clamp stops failing silently, and `package.json` names
  every validated model**: the roll calculator's hardcoded `PRINTHEAD_PX` map held only
  four of the registry's seven models, so picking a **B2 Pro, D11_H or N1** passed
  `printhead_px: undefined` to `sizeFromMm()` and the clamp warning could never fire — the
  worst kind of check, one that answers "fine" because it could not check. The map now
  carries all seven (`b2pro: 576`, `d11h: 144`, `n1: 96` added). It also now **states which
  numbers are real head widths and which are not**, because it always mixed the two without
  saying so: `b2pro` 576 and `d11h` 144 are reported by the printer itself via
  `probe(0xDC, [0x03])` and corroborated on paper, `n1` 96 and `d110` 96 are measured by
  print comparison — while **`b1pro` 584, `b1` 384 and `m2h` 567 are not verified head
  widths**. `m2h` 567 is demonstrably not the head (that printer reports 576; 567 is a
  deliberate ribbon margin), and whether the B1 Pro's head is 567 or 584 is still open
  (Vikunja #970, answerable with no labels by probing one). **Those three values are
  unchanged on purpose** — correcting them is a hardware-backed decision, not a drive-by
  edit, which is also why the map stays in the demo rather than moving into
  `registry.json`, which has no printhead field. Separately, `package.json`'s `description`
  had gone stale: it now reads **B1, B1 Pro, B2 Pro, M2-H, D11_H, D110 and N1**.
- **T-019 + T-022 — `T14x50` gets `offset_y_px: -1` (read off an N1, not copied)**: the first
  print at the shipped 96 × 400 geometry came out **clipped at the bottom**, so every N1
  print lost content at the end of the label. `registry.json`'s `T14x50` now carries
  **`offset_y_px: -1`**, and it took two steps on an N1 (2026-08-15). A six-candidate sweep
  `(0, -2, -4, -6, -8, -10)` — each candidate printed on its own label with its value drawn
  on it and compared against the physical edge — picked -2 as the best of those six, and
  that is what shipped first. The sweep's grid held no odd values, so its answer was the
  best available *candidate* rather than the best value; further prints compared the odd
  neighbours and **-1** came out best. The offset no longer equals the D110's `T15x50`, and the
  `_note`'s standing prohibition on copying between the two entries — what made someone
  measure instead of assume — matters more now that two geometrically identical entries
  carry different values. The sweep also settled the dpi from a second route: a 400-row page
  fitting a 50 mm label with a correction of two or three rows means the printable area
  **is** 400 rows over 50 mm — 8.0 px/mm, exactly 203 dpi — so `h_px: 400` is confirmed and
  the clipping was registration, not an over-long page. Known cost, the same kind as on
  `T15x50`: a negative offset crops the **top** row (~0.12 mm) of the source, so content
  drawn flush against the top edge is still clipped. Data only; no code path changed — the
  value came from reading real labels, and `-1` is the one that came out best.
- **T-018 — N1 `pagesPerJob: 1` (measured) + cover it in the harness**: a multi-copy or
  multi-page job on an **N1** printed **one** label and then threw. `MODEL_IDS[3586]`
  now carries `pagesPerJob: 1`, so the driver splits N copies/pages into N separate jobs
  on that model exactly as it already did on the D110 — ask for 3 copies, get 3 labels.
  Measured on hardware 2026-08-14, and the printer agreed to the job first: `SetPageSize`
  went out as `13 (6b) 01 90 00 60 00 03` (400 rows, 96 px, three copies) and was **acked**
  with `14`, `d3: 01 8f 01` reported row 399 so all 400 rows arrived, and still one label
  came out while the counter parked at `page 1 / 100 % / 100 %` until `PAGE_WAIT_MS`
  expired. `test/one-page-per-job.test.js` gains an N1 identification check `(0c)` and an
  N1 splitting case `(d)`; the B1 Pro regression `(c)` — one job, `pages=3`, `copies=3` —
  still passes, which is the assertion proving the cap did not leak into a model without
  it. Two models sharing the defect is **not** a rule about the `b1` task: `pagesPerJob`
  stays per-MODEL and measured one at a time. The split path itself is unchanged code, and
  **no printer ran the harness** — that the N1 now puts out 3 of 3 is hardware
  confirmation, the maintainer's separate step.
- **T-014**: three stale claims in the `── Printer identification ──` comment block above
  `MODEL_IDS` (`src/niimbot.js`). It listed only the B1 and B1 Pro as validated ids when
  every id in the table except the **B1 SE (4098)** has now printed on hardware — the B1
  SE is the one that never has. The sentence defining `paced` appeared **twice**; the
  shorter, earlier copy is gone and the fuller one (which also defines `bundle` and
  `pagesPerJob`) stays. And the printhead example asserted "B1 Pro … printhead is 567 px",
  which `docs/NOTES.md` records as an **open** question (Vikunja #970) — it now uses the
  M2-H, where both numbers are known: the printer reports a 576 px head in `dc[03]` while
  `T50x30_m2h` renders at 567 px as a deliberate ribbon margin. The protocol-version line
  also now says the `0xA5` reply opcode is not universal (the D110 answers `0xB5` with too
  few bytes, the N1 answers `0xB4`), so `protocolVersion` is `null` on both and no retry
  changes that. Comments only — no executable line changed.
- **T-012**: `demo/index.html` sent iOS visitors to a browser that does not exist. The
  top banner and the "Web Bluetooth unavailable" message both said only "Chrome/Edge",
  which is false advice on iOS since neither Safari nor Chrome there expose Web
  Bluetooth. Both now give a path per platform: Chrome/Edge on desktop, Chrome on
  Android, [Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) on
  iOS.

## [2.3.1] - 2026-08-14
### Fixed
- **T-010**: the npm `description` in `package.json` still said "Validated on B1, B1
  Pro, M2-H and D11_H" — now lists all five validated printers: "Validated on B1, B1
  Pro, M2-H, D11_H and D110."

## [2.3.0] - 2026-08-14
### Added
- **Niimbot D110 (model id 2304)** — the fifth printer validated on real hardware
  (2026-08-14), and the first 203 dpi one since the B1. `MODEL_IDS` gets a `2304` entry
  (`task: "b1"`, `dpi: 203`, `paced: true`, `bundle: false`); `registry.json` gets a
  `d110` model and a `T15x50` size (96 × 400, `offset_y_px: -2`).
  `task: "b1"` is measured, not assumed: driven as `v4` the printer acked SetDensity,
  SetLabelType, PrintStart and PrintStatus, then went silent on the two v4-specific
  commands (SetPageSize 13-byte, PageEnd); driven as `b1` every command acked and the
  page printed. `dpi: 203` is measured — 591 rows came out ≈ 73 mm. `T15x50`'s `w_px`
  (96) is the **printhead, not the label**: 15 mm at 203 dpi is 120 px, 120 px was sent
  and the print came back clipped at 12 mm, so a 15 mm label keeps ~1.5 mm unprinted on
  each side and that is the printer, not a choice. **Confirmed on paper**: prints sent at
  96 px come out with the right edge intact, single labels and multi-label runs alike.
  Note for anyone reading `MODEL_IDS`: `paced: true` is the mode that *worked* (the
  printer's own `0xd3` row counter reached 590 of 591, so nothing was dropped), not a
  proven requirement — unpaced was never tried on this model; `bundle: false` is the
  conservative default and was never measured.
### Fixed
- **D110 (model id 2304) printed only 1 of N labels on both multi-label paths.**
  `printImage(url, {copies:3})` printed one label and the page counter parked at page 1
  until `PAGE_WAIT_MS` gave up; `printBatch([url, url, url])` was refused mid-stream with
  an undocumented `0xdb 06` (measured 2026-08-14). The printer acks `PrintStart pages=N`
  and `SetPageSize copies=N` same as any other `b1`-task model, then silently ignores
  both and ends the job after the first page. Three separate jobs print all three,
  clean. `MODEL_IDS[2304]` gets `pagesPerJob: 1`; when the connected, IDENTIFIED printer
  has that flag, `printImage`/`printBatch` fall back to N complete jobs
  (`beginJob`→`sendPagePacked`→`finishJob` per copy/page) instead of one job of N pages.
  Public semantics are unchanged (N copies/urls in ⇒ N labels out); a job failure still
  stops the loop and propagates rather than aggregating. No other model gets the field —
  the B1 Pro (and everything else) is unaffected, verified by a regression assertion in
  the new harness. The demo's `Print 3 copies (1 upload)` button gets a `title` noting
  the exception on the D110. **Confirmed on paper 2026-08-14**: both paths now produce
  three labels on a D110, and the printer's own RFID `usedPaper` counter — a different
  code path from the page counter the driver polls — went 59 → 62 → 65 across the two
  runs. The cost is inherent and is documented in the README: the upload is paid per
  label instead of once, and the paper feeds out and retracts between labels.
- **D110 (`T15x50`) printed low** — a blank strip at the top of the label and a matching
  amount of content lost off the bottom. `T15x50` now carries `offset_y_px: -2` in
  `registry.json`. This is a paper-registration correction, not a scale fix — `h_px` stays
  400 because the label really is 50 mm. The value comes from a six-candidate sweep printed
  on real hardware 2026-08-14: six labels, each carrying its own offset drawn on it (-2, -4,
  -6, -8, -10, -12), compared directly against the label's physical edge, and -2 is the one
  that came out right. The mechanism already handled a negative offset
  (`ctx.drawImage(bmp, 0, dy, w, h)` in `src/niimbot.js` accepts negative `dy`); it had just
  never been *used* with one, so two comments describing only the positive case were
  misleading and are now corrected to cover both directions (`T50x30_b1`'s `+4` pushes down
  for the B1's opposite error; `T15x50`'s `-2` pulls up for the D110). Cost: pulling the
  print up crops the top 2 rows (0.25 mm) of the source image. The likely explanation for
  why so little correction is needed — NOT confirmed — is that most of the visible blank
  strip is physical non-printable margin, not print offset; nobody has measured where the
  printhead actually starts reaching the label.
- **The repo's front page had been announcing v1.3.5 since 7 June**, through four
  releases. Pushing a tag published to npm and created no GitHub Release, and the README's
  `github/v/release` badge reads the Releases page — so the shop window said 1.3.5 while
  npm served 2.2.0. Half a trigger fails in the worst way available: nothing errors, the
  artefact simply never appears. The workflow now creates the Release in the same step
  that publishes, with notes taken from this file's section for that exact version, and
  **fails rather than shipping an empty release** if the section is missing — a release
  that says nothing is worse than a missing one, because it looks like the version did
  nothing. Releases for v1.4.0, v2.0.0, v2.1.0 and v2.2.0 were backfilled.
- **README audit — every claim checked against the code, not against the old text.**
  What was wrong:
  - *"The image must be exactly `w_px × h_px`."* It must not: `drawImage` scales the
    source to the label (`src/niimbot.js:718`), so a differently sized image is
    **stretched with no regard for aspect ratio**. Someone following that line would
    resize needlessly; someone not following it would be surprised. Now stated, along
    with the alpha rule (a pixel under alpha 33 prints white), which was undocumented.
  - **The Quick start could not run.** It used top-level `await` inside a plain
    `<script>`, which is a syntax error — the whole example dies before the first call.
  - **Two code pointers aimed at nothing**: `IS_MAC` had moved from line 107 to 150 and
    `BUNDLE_MAX` from 144 to 240. A pointer that lands on a blank line is worse than
    none — it makes the reader doubt their file, not the doc.
  - **The D11_H was missing** from the supported table, from the validated model ids
    (only B1 and B1 Pro were listed, though the M2-H had been validated for a day) and
    from the protocol-family line — which also claimed the *D11* is `v4` while the table
    below listed it under `b1`, a contradiction with itself.
  - **A TODO asked for a demo GIF that has existed since June**, and told the reader the
    image above it was a broken link. It was not.
  - **No list of the label sizes that ship.** Seven exist; the README mentioned five in
    passing and `T25x38` nowhere. There is now a table, plus the two conventions that
    surprise people: cable-flag `h_px` covers the flag and not the tail, and `T15x30`'s
    width is the printhead rather than the label.
  - **The Contents table omitted `label-memory.js` and `label-size.js`**, which do ship,
    and said nothing about which paths reach npm at all.
  - Missing API entries: `probe`, `connect`/`disconnect`, `PAGE_WAIT_MS`.
  - Three new Troubleshooting rows for failures that cost real time this week: an empty
    chooser for an unknown printer, a stale tab silently ignoring a new option, and a
    print that is slow because of what is drawn on it.

## [2.2.0] - 2026-08-14
### Added
- **`registry.json` ships `T40x60`** — 40 × 60 mm at 300 dpi (472 × 709), from a roll on
  the maintainer's B1 Pro (tag `6972842748560`, `printLimit` 150 / `capacity` 125 = **1.2**,
  the same ratio as every roll measured here). It is now the largest size that ships, and
  its `_note` says what that costs: 709 rows is double a 50×30, so on a Mac — where the
  driver paces at 10 ms per write — the demo's *stress* label needs **589 row-writes and
  6.8 s of upload, 8.6 s end to end**, against **142 writes, 1.7 s and 4.4 s** for the
  realistic one.
- **A "Print realistic label" button** — *confirmed on paper 2026-08-14* — because that
  7.0 s is not what a real label costs and the demo had no way to show the difference. It draws what people actually print —
  frame, heading, two data lines, a barcode band, a timestamp — where every band is a run
  of identical rows and run-length does its job. The stress label's corner-to-corner
  diagonals touch nearly every row and defeat it entirely (589 writes for 709 rows, one
  per row). Same print path, same options; the status line reports size, density, write
  mode and elapsed seconds, so two labels or two write modes can be compared honestly.
  Its layout is fractions of `h_px` and **throws rather than clipping** if a block will
  not fit, on both axes — a canvas drops out-of-bounds pixels without a word, which had
  already cost one label's descenders and would silently halve a heading on a 144 px-wide
  15 mm label.
- **The Rolls panel reuses a shipped size when the geometry is identical** instead of
  saving a private copy of it. Registering four rolls by hand had produced `C50x30_300`,
  `C25x38_300` and `C30x45_300`, byte-identical to `T50x30`, `T25x38` and `T30x45`: the
  picker showed each twice, one starred and one not. Duplicates print correctly, so the
  cost only lands later — when the shipped entry is corrected, the copy keeps the old
  pixels and still looks official. Matching is on `dpi` + `w_px` + `h_px`, because the
  pixels are the identity; the roll's name and colour still attach to its barcode.
- **The demo has a Density picker (1–5)**, next to Model and Label, feeding every print
  button. It starts at the selected model's default (marked *model default* in the list)
  and **resets when the model changes**, because a heat value chosen for one printer means
  nothing on another. Until now the option existed only in the API, so the only way to try
  it was a console snippet.
- **README documents what density actually costs and how to check it**, rather than only
  its signature: the printer stores it *and* slows down for it, so a higher value is a
  slower print, per label. Also warns against the test everyone reaches for first —
  comparing solid black, which cannot show a difference — and points at the step-wedge
  target in `docs/NOTES.md`.
- **The demo shows which driver version it is actually running**, as a badge next to the
  title (it was already in the tab title and the console, where nobody looks). A tab left
  open across a deploy keeps the driver it loaded — the `?t=` cache-buster is resolved at
  page load and cannot help a page nobody reloaded — and a stale tab does not fail, it
  succeeds at being slightly old. On 2026-08-14 one silently ignored the just-shipped
  `density` option, printed five identical labels, and the missing effect was very nearly
  written up as printer behaviour.
- **`0x40[0x01]` → `0x41` is the density, and it reads back what you set** — measured on a
  D11_H (`03` → set 1 → `01` → set 5 → `05` → set 3 → `03`), not taken on faith from an
  enum. That makes the density round-trip checkable from the console with `probe()` and no
  labels at all; see `docs/NOTES.md`. What density does *to the paper* is still unmeasured —
  it needs a target that can show it (hairlines, small text, a halftone ramp) rather than
  the solid black that was tried first, since a fully burned dot cannot get blacker.

## [2.1.0] - 2026-08-13
### Fixed
- **Connecting with no `name_prefixes` now discovers instead of finding nothing.** It
  fell back to `{ services: [SVC_UUID] }`, which looks like a discovery filter and is
  not: it matches the service UUID **as advertised**, and these printers do not advertise
  it — the service only appears after connecting. Measured 2026-08-13: the chooser came
  up empty for a D11 *and* for a B1 Pro, a printer this driver prints with daily. A
  filter that cannot find hardware we own is a dead end, so no prefix now means
  `acceptAllDevices` — the path a printer the registry does not know yet actually needs.

### Added
- **`density` is a per-print option now (1–5), not a per-model constant.** The official
  app exposes the same 1–5 scale; the driver had it hard-wired to whatever
  `registry.json` said for the model, so a caller could not turn it up for stock that
  needs more heat. `printImage`/`printBatch` take `density`, falling back to the model's
  value. It is **validated before the printer is touched** — an out-of-range value throws
  and *nothing* is written, asserted in `test/unconfirmed.test.js`, because this is the
  one setting that controls how hard the printhead burns. Strings are accepted (`"4"`),
  since an HTML `<select>` yields them.
  **No model has had its density verified on paper, and the one attempt was inconclusive.**
  Five solid-black labels printed on a D11_H at densities 1…5 came out *identical* — which
  is exactly what you would expect both if the printer ignored the setting and if the test
  was blind to it, because solid black is saturated and cannot get blacker. `docs/NOTES.md`
  has the discriminator, and it costs no labels: read the value back with `0x40[0x01]`
  after setting it. So the guarantee here is narrow and worth stating plainly — the driver
  **sends** what the caller asks for; what the printer does with it is unmeasured.
- **The D11_H is registered — model only, deliberately no size yet.** Found by open
  discovery (it advertises `D11_H-…`), **model id 528, protocol 5**, and the `v4` command
  sequence prints on it: solid black came out on the first attempt, which is what
  `docs/protocol-v4.md` predicted and nobody had tried. Added to `registry.json` and to
  `MODEL_IDS`, with `paced`/`bundle` left at the conservative defaults because neither
  was measured.
  **No size entry**, on purpose: the printable width is unresolved. The protocol doc says
  136 px, a byte in the `dc[3]` response reads 144, and the first print agrees with
  neither. Shipping a `w_px` now would repeat exactly the mistake this changelog spent
  the day undoing — a plausible number with an invented justification.
  Its status response is another new shape: `0xB3` is **8 bytes** here, against 11 on the
  B1 Pro and 10 on the M2-H.
- **`printLimit` confirmed on a third roll, and the best one yet.** The D11_H's tag reads
  `printLimit` 252 with **no `capacity` field**, and the maintainer's roll holds **210**
  labels — 252 / 210 = **1.2 exactly**, the same ratio seen on two earlier rolls. On
  those, both numbers came from the tag; here the denominator came from outside it.
- **`Niimbot.probe(cmd, data, timeoutMs)` — a diagnostic, not API.** Sends one command
  and returns whatever answers, accepting any response opcode. Added while hunting where
  the M2-H reports remaining ribbon: with a nearly-full ribbon and a half-spent one,
  **every** response the driver already collects is byte-identical — the whole b1
  handshake, `0xA5→0xB5`, all eight `0x40` info reads, the heartbeat and the RFID
  payload. The only byte that moved is the heartbeat's `d[1]`, which drifts on its own
  (it changed with nothing touched at all). So the figure the official app shows comes
  from something nobody here asks for, and asking is the only way to find it.
  Nothing in the driver calls it. **Sweep sub-codes, not top-level opcodes:** this
  protocol has commands that print, feed, write RFID and update firmware.
  It earned its keep immediately, with a **negative result**: the same sweep run with
  a half-spent ribbon and a new one is byte-identical across `0x1A[01..05]`,
  `0x40[00..20]`, `0xDC[01..05]` and `0xA5`. Remaining ribbon is not readable from
  this driver — see `docs/NOTES.md`. A caller can know whether a ribbon is fitted,
  not how much is left.
- **`getStatus().decoded.heartbeat.ribbonInserted` is back**, at a different offset from
  the one 2.0.0 removed. That removal was right — the old offset read `true` on a
  direct-thermal B1 Pro, which has no ribbon slot. `d[7]` is where the field actually
  lives, established by the only evidence that settles such a thing: an **A/B on one
  printer**, ten seconds apart, with nothing changed but the ribbon.

      M2-H, ribbon in:  1f 5d 04 4b 00 00 01 [01] 00 00 00
      M2-H, ribbon out: 1f 5e 04 4b 00 00 01 [00] 00 00 00

  Consistent with the B1 Pro's six captures (no ribbon, `d[7] = 00`). Marked `observed`
  **only on model 4608 with the 11-byte layout** — the printer and layout the A/B ran on.
  Any other model decodes the byte but gets `inferred`, however suggestive it looks:
  agreeing with a printer that *has* no ribbon cannot confirm an offset. Covered by
  `test/status.test.js` (r1), which also asserts the claim does not leak.
  **`ribbonRfidSuccess` did NOT come back** and the harness still forbids it: unlike
  `ribbonInserted`, nothing has been measured for it.

### Changed
- **README: pair a size with the MODEL, not just the dpi.** The registry ships two
  300 dpi 50×30 entries — `T50x30` (584, B1 Pro) and `T50x30_m2h` (567, M2-H) — so a
  caller filtering by dpi is offered both, and picking wrong is silent: the printer
  prints columns `0 … W-1` and drops the rest with no error. Also states what 567
  actually is, since the old note got it wrong: the M2-H is **thermal transfer (ribbon)**
  and 567 is a deliberate ~1.4 mm margin for ribbon drift, not a printhead limit — its
  head reaches at least 584 (solid black at 584 printed edge to edge, 2026-08-13).
- **Corrected a comment that promised continuous streaming.** The header block said a
  batch "streams continuously with no stop between labels". Measured on a B1 Pro,
  2026-08-13, with the packet trace: in `"paced"` a dense page takes ~3 s to send
  (~255 row-writes × `PACE_MS` 10 ms) while the printer finishes printing one in less,
  so it idles between labels and the pause is visible on the paper path. The look-ahead
  hides latency; it cannot create bandwidth. The claim holds in `"fast"`, not in
  `"paced"` on dense content — behaviour unchanged, the comment now says which.
- **The connect line now says WHY `IS_MAC` decided what it decided.** It reads
  `mac=false [uaData="Windows" platform="MacIntel"]` instead of a bare `mac=false`.
  On 2026-08-13 the same Chrome on the same Mac logged `mac=true` in one session and
  `mac=false` in another. `IS_MAC` is computed once at load, so the difference had to be
  in what `navigator` reported — but the log printed only the conclusion, and working
  back from a lone boolean cost hours and produced two wrong claims about which machine
  had been used. The bracket shows the inputs, so a contradiction between them
  (`uaData` saying one platform while `platform` says another — device emulation, a
  privacy extension, a spoofed agent) is visible at a glance. The decision logic is
  unchanged; only its provenance is now on the record.
- `registry.json`: the `T25x38` cable flag is **confirmed on paper** (2026-08-13, B1 Pro,
  on a Mac so the write path was `paced`). It shipped in 2.0.0 with a `_note` saying the
  geometry was arithmetic plus the `T30x45` precedent; that note now records the
  measurement instead. Two consecutive labels printed correctly, filling the flag with no
  right-edge loss, and the second registered properly — so the flag-only `h_px`
  convention holds on a second consumable, not just the one it was derived from.
  The 2.0.0 notes below are left as they were: they described the state at release, and
  a changelog is a record, not a live document.

## [2.0.0] - 2026-08-13
### Fixed
- **A job the printer never confirmed no longer resolves as success.** ⚠️ **Behaviour
  change:** `printImage` and `printBatch` now **reject** when the print was not
  confirmed. Measured on hardware 2026-08-13: a 5-label batch printed **four** labels,
  every one carrying the first label's content, and the driver logged `all 5 pages
  printed` and resolved `"ok"`. Two independent silent failures allowed it, and both are
  fixed:
  - `waitPage` fell out of its 25 s loop and `return`ed exactly as it did on success, so
    *printed* and *gave up* were the same answer. It returns a boolean now, and remembers
    the last counter value so the failure can say **where** it stalled.
  - the PageEnd ack was discarded, so `page N: buffered (PageEnd acked)` was logged
    directly beneath the `⚠ no response to e3` warning saying it was not.
  **PrintEnd is still sent before the rejection** — it is what feeds out and retracts the
  paper, so skipping it would leave the label under the printhead. The error says so, and
  names the numbers (`printer counter stopped at page 4 of 5 after 25000ms`), because
  "print failed" would repeat the mistake this fix exists to correct. A batch also stops
  streaming further pages once a page goes unconfirmed.
  New `Niimbot.PAGE_WAIT_MS` (default `25000`) exposes the deadline. Covered by
  `test/unconfirmed.test.js`, which asserts the **order** of the writes — "PrintEnd was
  sent" and "PrintEnd was sent first" are different claims and only the second protects
  the paper.
  Callers that ignored the resolved value need no change; callers that treated resolution
  as "it printed" were being told something untrue and should now handle the rejection.
- **A printer that went quiet crashed `getStatus()` instead of returning nulls.** Found
  on real hardware, 2026-08-13. The heartbeat is requested with `wantResp = null` —
  "accept any response opcode" (`src/niimbot.js:574`) — and the timeout **warning**
  formatted that null as hex, so `h2(null)` threw
  `Cannot read properties of null (reading 'toString')` (`src/niimbot.js:233`). The
  documented soft path (`raw.heartbeat: null`, `decoded: null`,
  `confidence: "unknown"`) was therefore unreachable: the driver **threw while trying to
  report that nothing answered**. Repeated status polls do go unanswered on a real B1
  Pro, so this was the ordinary case, not an exotic one. `h2` now renders a missing
  opcode as `—` and the warning says `wanted any`. Covered by a regression case in
  `test/status.test.js`.
- **Demo: *Read tag* now waits longer and retries once.** The same hardware drops
  `RfidInfo` answers when polled in quick succession — a tag that read fine returned
  nothing 3 s later. The driver's 600 ms default is tuned for not hanging a connect;
  this button is a deliberate request where the user will wait, so it uses 1500 ms and a
  single retry before declaring there is no roll.
- **`IS_MAC` is `true` on an iPhone, and the 1.4.0 notes said the opposite.** The check
  (`src/niimbot.js:127`) falls back to matching `/Mac/i` against `navigator.platform`
  plus `navigator.userAgent`, and **every iOS user agent contains `"like Mac OS X"`** —
  so iOS matches. Measured on the device: the iPhone's connect line reads `mac=true`.
  Three consequences, all of them corrections rather than changes in behaviour:
  1. **Every iPhone print so far ran on the *paced* path**, not `"fast"`. The 1.4.0
     notes and README claimed the opposite and concluded that the macOS burst-drop is
     macOS-specific. **That conclusion had no basis** — the unpaced path has never run
     on iOS — and it is deleted, not softened.
  2. The short inter-label pause observed on the iPhone was attributed to BLE
     throughput. It is more likely `PACE_MS`.
  3. `FORCE_PACING` was redundant on iPhone from the start: `IS_MAC` already paced
     there. The feature is fine; its documented reason for existing was not.
  Whether iOS *needed* the pacing was left open here, and `WRITE_MODE` (below) was
  built to settle it. **It is settled, on paper, 2026-08-13:** the same 5-dense-label
  batch on an iPhone printed 4 labels with a truncated raster under `"fast"` and 5
  correct ones under `"paced"`. **iOS drops unacked writes like macOS**, so the
  `IS_MAC` pacing is right on iOS — by accident of the user-agent match, but right.
  See README § *iOS coverage* for the run and the failure signature.
- **`getStatus()` reported `ribbonInserted: true` in 1.4.0, and it was wrong.** The B1
  Pro is direct-thermal and has no ribbon at all, yet the field read `true` in every one
  of six real captures. It came from a niimbluelib offset that was never checked against
  a printer. **`ribbonInserted` and `ribbonRfidSuccess` are removed from `decoded`** —
  a field that is confidently wrong is worse than an absent one, and the bytes are still
  in `raw` for whoever settles them.
- `allPaper` is no longer exposed under that name. It read 276 on a roll holding 230
  labels and did not move across a print job, so it is not a paper total. It is now
  **`printLimit`**, marked `inferred`: on two different rolls `printLimit / capacity` is
  exactly 1.2, and the NIIMBOT Community Wiki's RFID tag map documents a "print limited
  cnt" — the consumable's DRM cap, provisioned at 120 % of nominal.

### Added
- **`registry.json`: two cable-flag sizes, `T30x45` and `T25x38`.** Both are 300 dpi
  (B1 Pro). `h_px` covers the **flag only**, not the transparent tail — measured
  2026-08-13, the printer registers on the gap itself, so a short `h_px` prints the flag
  and still advances correctly (`docs/NOTES.md` § *Cable flags*). `T30x45` printed
  correctly on paper; **`T25x38` has not** — its geometry is arithmetic plus the `T30x45`
  precedent, and its `_note` says so.
- **`src/label-memory.js` — the barcode→label memory as an optional file.** It was ~40
  lines living only in the demo, so every app that wanted it retyped them (and retyped
  the `localStorage` guards it would get wrong). It cannot live in the driver, which
  stays application-agnostic, so it ships as its own `<script>`: loading it is the
  opt-in, and it never references `Niimbot`, so load order does not matter.
  `NiimbotLabelMemory.create({ key, storage })` — **`key` is required with no default**,
  because two apps on one origin share one `localStorage` and this project's own Pages
  site hosts more than one page. `storage` is injectable, which is what lets it be
  tested in Node with no browser.
  The stored value is now a **record** (`{ size, color, … }`), not a bare size id: the
  RFID tag carries no colour — the payload is fully accounted for with zero spare bytes
  (`src/niimbot.js:485-486`) — so colour is application data and belongs here. Data
  already on a device is **normalised on read, never rewritten in bulk**: a stored bare
  string reads back as `{ size }`, and `remember(bc, "T50x30")` still works.
  `seed(table)` bulk-loads a hand-written table and **fills gaps only** by default —
  hand-typed must not silently overwrite what a real print taught.
- **`src/label-size.js` — millimetres to `SetPageSize` pixels**, also optional, also
  zero-dependency, pure arithmetic with no DOM and no storage.
  `sizeFromMm({ w_mm, h_mm, dpi, printhead_px })` → `{ w_px, h_px, stride, clamped }`.
  `w_px` is `min(label, printhead)`: the repo contains both cases — `registry.json`
  uses the printhead width for a 50 mm label (584 px) and `docs/protocol-v4.md:370` uses
  the label width for a 30 mm cable flag (354 px) — and `min()` is the only rule both
  satisfy, unlike the doc's flat "always use the printhead width". The head width is a
  **parameter, never a constant**, because which value is right for the B1 Pro is
  unresolved (567 vs 584 — see `docs/NOTES.md`). `clamped` is returned so a caller can
  say it clamped: a silent clamp is how a label loses its right edge.
  Its harness anchors on the numbers the project arrived at independently — if the
  helper disagrees with `docs/protocol-v4.md:370`, the helper is wrong.
- **Demo: a Rolls panel, so registering a consumable is not a console job.** Read the
  tag (the barcode is never typed), enter the label's real size in mm and its colour,
  save. The computed pixels are shown live, and a width clamped to the printhead
  **says so, with how many mm will not print**. Custom sizes are stored beside
  `registry.json`, never merged into it — promoting a size into the shipped registry is
  a deliberate step, not a side effect of typing millimetres on a phone.
  **Copy JSON** puts both halves (sizes + rolls) on the clipboard — `localStorage` is
  per-browser and per-origin, so rolls registered on the phone are invisible on the
  desktop and die with the profile. If the clipboard refuses (Bluefy is third-party
  WebKit), it **says so and shows the JSON in a selectable box** rather than leaving you
  to paste stale clipboard content. Import fills gaps only, for the same reason `seed`
  does.
  Imported JSON is treated as **untrusted**, because the button exists so it can come
  from another device or another person while the page holds a Web Bluetooth connection
  to a printer: the roll list is built with DOM APIs and `textContent` rather than
  `innerHTML` (so a barcode, name or colour cannot inject markup at all), and every
  imported field is re-built against a strict shape — barcode and size id must match
  `/^[A-Za-z0-9._:-]{1,64}$/`, text must be printable and length-capped, numbers must be
  finite and bounded — rather than being stored as handed over.
  Never run against a printer: the panel is verified by inspection and syntax only.
- **Demo: the label size is remembered per RFID barcode.** The tag identifies the roll
  but does not carry its dimensions (the official app looks them up on Niimbot's server),
  and picking the wrong size silently ruins labels. So the demo learns rather than
  guesses: on *Connect & identify* it reads `getStatus().decoded.rfid.barCode` and
  pre-selects the size that barcode was last **successfully printed** with, saying so in
  the log panel — a silent auto-selection is worse than none, because the user stops
  checking. On a miss it selects nothing. *Read status* reports the memory without moving
  the dropdown. If the tag's `consumablesType` disagrees with the selected model's
  `label_type` it **warns and stops there**: that field is marked `inferred`, so it is not
  solid enough to override the caller.
  **Nothing changed in `src/niimbot.js`** — this is application state, and the driver
  reads no config and owns no UI. The pattern (~20 lines, `localStorage`) is written up
  in README § *Demo* so another app can copy it. Never run against a real tag: the
  auto-select path is verified only from the console with hand-made status objects.
- **`Niimbot.WRITE_MODE` — the write-path override, now bidirectional.** `null` (auto,
  default) · `"fast"` · `"paced"` · `"acked"`; anything else **throws** instead of being
  silently ignored. Read **per write**, so it can be flipped on an open connection, and
  it never overwrites the DETECTED mode — `Niimbot.DETECTED_WRITE_MODE` and
  `Niimbot.EFFECTIVE_WRITE_MODE` expose both.
  This exists to make the open iOS question measurable: `IS_MAC` is `true` on an iPhone,
  so iOS has only ever printed **paced**, and 1.4.0's `FORCE_PACING` could only force
  pacing *on*. Forcing `"fast"` on an iPhone and looking at the paper is the experiment —
  README § *iOS coverage* has the procedure.
  Forcing `"fast"` on a model `MODEL_IDS` marks `paced` (the 203 dpi B1) **logs a warning
  and is still obeyed**: that combination is a diagnostic, not a setting, and a driver
  that refused it would block the measurement it exists to enable.
- **The connect summary line is no longer gated behind `DEBUG`**, and now reads
  `writeMode=<detected> override=<…> effective=<…>` next to the existing
  `forcePacing=`/`bundle=`/`mac=`/`pace=` fields. Which path a print took was previously
  visible only with the packet dump on — which buries it — and that invisibility is how
  1.4.0 shipped a wrong conclusion about iOS. Setting `WRITE_MODE` logs the new effective
  mode too. One line per connect; everything else stays behind `DEBUG`.
- Demo: the `FORCE_PACING` checkbox is replaced by a **Write mode selector** (auto /
  fast / paced / acked). A native `<select>` with a 44 px tap target and 16 px type —
  one-handed on a phone, which is the device the iOS measurement runs on.
- `test/pacing.test.js` now drives **all four override positions** against a fake
  characteristic: no gap for `"fast"`, ~`PACE_MS` for `"paced"`, `writeValueWithResponse`
  for `"acked"`, and the detected behaviour for `null` (checked on both a `paced: false`
  and a `paced: true` model, so an always-pacing driver would fail it). It also asserts
  the invalid-value throw, the pacing warning firing only where it should, the
  `FORCE_PACING` alias round-tripping in both directions, and that the detected mode is
  never mutated by an override. No printer involved.
- **The `getStatus()` decode is now grounded in real B1 Pro captures**, and `decoded`
  carries an **`evidence` map** marking every field `"observed"` (moved on hardware here,
  exactly as named), `"varies"` (moved, meaning unsettled) or `"inferred"` (not confirmed
  here). `lidClosed`, `paperInserted`, `paperRfidSuccess`, `usedPaper` and `capacity` are
  **`"observed"` on the B1 Pro (model id 4097) only** — on any other model, including the
  B1 and M2-H which have never been captured, every field falls back to `"inferred"`,
  because lid-closed polarity is documented to be inverted on some printers.
  `confidence` gains the value **`"validated"`** as a coarse floor over that map;
  `{ raw, decoded, confidence }` and the exactness of `raw` are unchanged.
- `temp` is kept and marked `"varies"`: it read 72 idle, 73 just before a job and 74
  right after three labels, so it tracks something thermal — but 72–74 is high for °C on
  a lightly-used printhead, so the unit is not claimed.
- `Niimbot.readiness(status)` — a **pure reporter** over a `getStatus()` result:
  `{ ready, reasons, evidence }`, where `ready` is `null` when it cannot tell rather than
  collapsing that into "not ready". It is deliberately **not wired into any print path**;
  no print path calls `getStatus()` or branches on it, validated fields or not.
- `test/status.test.js` now runs the **six recorded B1 Pro heartbeats and both recorded
  RFID payloads as fixtures**, asserting each field against the physical state written
  down beside it, that the ribbon fields cannot return, that no error field is invented
  from `idx1`, and that the hardware claim does not leak to model 4096.

### Deprecated
- `Niimbot.FORCE_PACING` is now an **alias over `WRITE_MODE`** and keeps working — it is
  published API as of 1.4.0 and is **not** removed. Reading it is `WRITE_MODE ===
  "paced"`; `= true` sets `"paced"`; `= false` clears the override to `null`. One sharp
  edge, documented in the source and in the README: `= false` also clears a `"fast"` or
  `"acked"` override, because a boolean cannot express "not paced, but keep that". Prefer
  `WRITE_MODE`.

### Changed
- The comment above `IS_MAC` (`src/niimbot.js`) claimed an iPhone "reports `iPhone` and
  is NOT matched". That is **false** — it matches via the user agent's `"like Mac OS X"`
  — and the comment was the stated reason `FORCE_PACING` existed. Replaced with what is
  true: iOS is paced by default, and whether it needs to be is unmeasured.
- `idx1` of the Advanced2 heartbeat is **not decoded**. Reading its low nibble as an
  error code (`0` none / `8` lid open / `3` out of paper) fit four captures and was
  refuted by a fifth taken right after a clean print. `docs/protocol-v4.md` records the
  refuted hypothesis on purpose, so it is not re-derived.
- `docs/protocol-v4.md` § *Consumable status* replaces the inferred offset tables with
  the capture tables they were checked against, keeps the observed and still-inferred
  parts visibly separate, and cites the NIIMBOT Community Wiki for the inverted-lid
  hazard and the tag's print-limit counter.

## [1.4.0] - 2026-08-11
### Added
- `Niimbot.getStatus()` — consumable status (lid closed, paper inserted, charge level,
  RFID read state, and the RFID tag's uuid/barcode/serial/paper counts) read from
  `Heartbeat 0xDC[04]` and `RfidInfo 0x1A[01]` on an already-connected printer.
  ⚠ **The decode is UNVALIDATED: the field offsets are transcribed from niimbluelib and
  have never been checked against a real printer.** It is reported as
  `confidence: "inferred"` (there is no `"validated"` value yet) and it is **advisory
  only — no print path calls it and the driver never branches on it**, because a
  wrongly-decoded `paperInserted` refusing a job into a loaded printer would be worse
  than shipping no status at all. Do not gate printing on it.
  What is *not* a guess is `raw`: the exact response bytes are always returned intact,
  an unrecognised payload yields `decoded: null` / `confidence: "unknown"` instead of a
  half-filled object, and a printer that never answers `RfidInfo` (normal on many
  models/consumables) yields `rfid: null` rather than an error.
- Demo: a **Read status** button that hex-dumps those raw bytes into the log panel.
  Capturing a dump next to what the printer physically shows (lid, paper, tag) is the
  step that will settle the layout and turn the decode from inferred into validated.
- `test/status.test.js` — harness driving `getStatus()` against a fake characteristic
  (known layout, unknown length, silent RFID, malformed/truncated RFID), and asserting
  that the driver never calls `getStatus()` itself. No printer involved: it proves the
  decoder matches the transcribed layouts, not that a printer sends them.
- `docs/protocol-v4.md`: a *Consumable status* section with the request/response
  opcodes, payload lengths and field offsets — explicitly marked as inferred from
  niimbluelib and not confirmed on hardware here.
- `Niimbot.FORCE_PACING` (default `false`) — forces the paced write path on a model or
  platform the driver detected as `"fast"`. It is read **per write**, so it can be
  flipped on an already-open connection, and the detected `writeMode` is left intact
  for logging.
  ⚠ The stated rationale — that it covers an iPhone, which `IS_MAC` supposedly misses —
  **was wrong**: `IS_MAC` is `true` on iOS. See the correction under *Unreleased*. The
  feature works as described; only its justification was false.
- The connect log line now reports `forcePacing=<bool>` next to `writeMode=` and `mac=`.
- Demo: an on-screen **log panel** (collapsible, monospace, wraps instead of widening the
  page) that mirrors `console.log`/`console.error` — including the driver's `writeMode=`
  line — by wrapping the console methods before the driver loads; calls still reach the
  real console. A phone has no console, so this is the only place a mobile tester can
  read that line. It carries a **Copy log** button (clipboard, with an `execCommand`
  fallback outside a secure context), a **Clear** button, and checkboxes for
  `Niimbot.FORCE_PACING` and `Niimbot.DEBUG` (off by default, so the packet dump does not
  bury `writeMode=`). Demo errors now go to the panel as well as the status line.
### Changed
- README: documented `Niimbot.FORCE_PACING` in the API list, added a per-platform
  support table (Android's location-services gate for BLE scanning; iOS needs a
  polyfilling browser such as Bluefy, since Safari has no Web Bluetooth), and an
  *iOS coverage* section recording exactly what was tested.
- **iPhone validated on the B1 Pro via Bluefy (2026-08-11): single label and the
  5-dense-label stress run both print.** Still untested on iOS: B1 and M2-H (the
  frame-bundling models).
  ⚠ This entry originally went on to claim that iOS printed in `"fast"` mode and that
  the macOS burst-drop is therefore macOS-specific. **That was wrong** — see the
  correction under *Unreleased*. The false sentences are deleted rather than patched;
  what remains above is what was actually observed.
- Corrected two false claims in the `src/niimbot.js` header comment: the driver does
  `fetch` the image URL and rasterize it on an offscreen `<canvas>` (it owns no UI and
  reads no config, which is what was meant), and Web Bluetooth on Safari/iOS is now a
  polyfill route rather than a flat "does not exist".

## [1.3.5] - 2026-06-07
### Added
- README: a "Real-world use" GIF (the driver printing real labels in a production app)
  and a Troubleshooting section (macOS blank prints → `PACE_MS`, model-mismatch errors,
  dense/BLE tuning, Web Bluetooth support, `DEBUG`). Docs only — no code change.

## [1.3.4] - 2026-06-07
### Fixed
- **macOS:** dense/batch prints came out **blank** on the B1 Pro (and other "fast"
  models) while still reporting 100% — macOS CoreBluetooth silently drops the unacked
  `writeValueWithoutResponse` bursts that Windows tolerates, so the image rows never
  arrived (control packets use waited writes, so progress still advanced). On macOS the
  driver now paces the "fast" models too (one frame per write + a gap).
### Added
- `Niimbot.PACE_MS` — runtime-tunable gap (ms) between unacked writes (default 10).

## [1.3.3] - 2026-06-07
### Fixed
- **B1 Pro regression:** dense/stress batches showed "printing" but nothing came out.
  Frame bundling (added in 1.2.0, validated only on the B1 and M2-H) is not tolerated
  by the B1 Pro. Bundling is now **per-model** (`MODEL_IDS.bundle`), enabled only where
  validated; the B1 Pro (and unidentified models) revert to one frame per BLE write.
### Added
- README demo GIF.

## [1.3.2] - 2026-06-07
### Removed
- Dropped the unused `printhead` field from the `MODEL_IDS` table in `src/niimbot.js`.
  The driver never read it (the print width comes from each registry size's `w_px`),
  and a single per-model figure invited confusion with label width — e.g. the B1 Pro
  50×30 renders at 584 px even though its printhead is 567 px. No behavior change.

## [1.3.1] - 2026-06-07
### Fixed
- `registry.json`: removed a stale `_untested` marker on the `T50x30_m2h` size — the
  Niimbot M2-H and its 50×30 size are validated; replaced with a `_note` documenting
  the 567 px printhead derivation, and updated the registry header comment. No code or
  behavior change.

## [1.3.0] - 2026-06-07
### Added
- **Niimbot M2-H** support (`b1` task, 300 dpi, model id 4608) — validated on real
  hardware. Uses the B1 command sequence with fast (unacked) writes.
- **Automatic model identification** on connect (model id `0x40[08]` + protocol version
  `0xA5`), exposed as `Niimbot.printer`; `Niimbot.identify(model)` returns it without
  printing; `Niimbot.disconnect()` to swap printers. The driver refuses to print on a
  model/`task`/`dpi` mismatch.
- **Per-model flow control** — only the 203 dpi B1 paces its writes; the 300 dpi B1 Pro
  and M2-H burst.
- Live demo on GitHub Pages, `package.json` (zero-dependency, published to npm), and
  README badges + supported-printer table.
### Fixed
- M2-H printed at ~30 s/page because it exposes the `write` property and fell into slow
  write-with-response; the `b1` path now always prefers fast/paced unacked writes.

## [1.2.0] - 2026-06-07
### Added
- **Niimbot B1** support (`b1` task, 203 dpi, protocol 3): post-connect handshake,
  `PrintStart 7b` / `PageStart` / `SetPageSize 6b`, total-mode rows, status poll.
- `copies` — print N identical labels from a single upload (the printer repeats it).
- Frame bundling — several row frames per BLE write, so dense pages stream without
  stalling between labels.
- Print-position calibration (`offset_y_px`).
### Changed
- B1 prints a batch as one continuous job of N pages (no retract between labels),
  matching the B1 Pro path; row pacing aligned to 10 ms.

## [1.1.0] - 2026-06-05
### Added
- Initial public release: zero-dependency Web Bluetooth driver for the **Niimbot B1 Pro**
  (`v4`, 300 dpi), reverse-engineered protocol V4 documentation, and a standalone demo.
- Multi-label batches print as one continuous job (no stop/retract between labels).

[Unreleased]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.7.0...HEAD
[2.7.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.4.0...v2.0.0
[1.4.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.5...v1.4.0
[1.3.5]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/iscarelli/niimbot-web-bluetooth/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/iscarelli/niimbot-web-bluetooth/releases/tag/v1.1.0
