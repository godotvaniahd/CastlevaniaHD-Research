# Replays (My Saved Films; pages 0x2d, 0x2e, 0x2f)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not built; [ ] = not read. **Opus RE pass 1: 2026-12-03 (batch 7)** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (the widget init multiplies by `+0xae4` / `+0xae8` = 0.6667). Shared pieces: [shared-widgets.md](shared-widgets.md), lobby popup: [save-popups-notices.md](save-popups-notices.md), storage jobs: [SAVE.md](../SAVE.md) (job starter `0x8259e7b8`, types 5..8 = replays), film playback start: [loading.md](loading.md) (page 0x23).

**Cut in our build** (DECISIONS.md: no Replays screen; Results X "Save Film" cut too, results.md). This doc keeps the full read for a later decision (Q15, Q16); nothing here is to be built until main answers.

| Field | Value |
|---|---|
| Page id(s) | **0x2d** My Saved Films (kind 0: both tabs, play / delete), **0x2e** save the own film (kind 1: tab 0), **0x2f** save a downloaded film (kind 2: tab 1) |
| Ctor / vtable (exe) | factory cases 0x2d / 0x2e / 0x2f: alloc 0xa0, `0x82432310(kind)`: page base `0x823d9de8`, vtable `0x821e90b8`, texture group 9 (`0x82419f88(9)`, released in the dtor), page object 0xb08 B (ctor `0x8242fca0`, init `0x8242fd98`) |
| Callers | main menu Replays row (0x27 -> 0x2d); Results X "Save Film" (0x26 -> 0x2e, results.md); leaderboard table Get Film after the download (0x33 -> 0x2f forward, leaderboards.md) |
| Godot today | none (cut, DECISIONS) |
| Test | none |
| M3 task file | M3/14 (nothing to build while cut) |
| Built from guesswork | nothing built |

## Routines (step 1)
| Routine | Exe | What it does |
|---|---|---|
| ctor | `0x82432310(kind)` | page base, vtable `0x821e90b8`, texture group 9 (`replay_L0` / `replay_R0`), object, init |
| object ctor | `0x8242fca0` | state `+0` = 0, timer `+4`, kind `+0xc`, two lists of 0x508 B at `+0xd0` (top `+0`, cursor `+4`, 20 records of 0x40 B from `+8`), tab `+0xae0` = (kind == 2 ? 1 : 0), popup `+0xaf0`, error `+0xaf8` / text `+0xafc`, leave flag `+0xb00`, saved flag `+0xb01` |
| init | `0x8242fd98` | render slot; scroll bar `+0xcc` (`0x823dfc60`): (1079, 416), length 500, 7 visible, 20 entries; widgets `0x82431248`; markers `0x824320e0`; pen `+0xb8`; redraw flag `+0xaec`; cards mode 0 (`0x82401300(0)`) |
| dtor | `0x824323b8` | popup, pen, markers, 41 widgets, scroll bar; texture group 9 released |
| vtable | `0x821e90b8` | vt+0xc `0x824324a8` -> input `0x8242feb0`, vt+0x10 `0x824324a0` -> update `0x82430b88`, vt+0x14 `0x824324b0` -> draw-prep `0x82430d40`, vt+0x18 `0x824324b8` (widgets `0x823da700` while drawn, popup `0x823dcd28`) |
| update | `0x82430b88` | draw flag `+0xc9` (page drawn, not leaving, no leaf between 0.2 and 0.8); states `0x82430328`; row texts `0x82431770` (on the redraw flag); markers; pen y; scroll bar top; popup update |
| states | `0x82430328` | table "States" |
| input | `0x8242feb0` | only while the page is current and the list is ready (`+0xaed`); table "Input" |
| draw-prep | `0x82430d40` | widget visibility; pictures `replay_L0` (464, 144), `replay_R0` (1168, 144) (book `+0x2f8` / `+0x2fc`); gamertags `0x824310d8`; sprites `0x82431e58`; pen; scroll bar; markers: up shown when top > 0, down when top < 13 |
| widgets | `0x82431248`, texts `0x82431548` | 41 widgets, positions from `0x82903af8` (static init `0x828148f8`), table below; all black, red copies 38..40 red |
| row texts | `0x82431770` | 7 visible rows (table below); the cursor row also fills the detail panel; red copies moved to the cursor row |
| date | `0x82431640` | record date by the console region (`0x82931b80` / `+0x84`): `%4d/%02d/%02d %02d:%02d:%02d` (Y/M/D), `%02d/%02d/%d ...` or `%d/%d/%d ...` (`0x821e9054` / `0x821e9074` / `0x821e9090`) |
| gamertag glyphs | `0x824310d8`, `0x82430e98` | gamertag (record, 16 chars) drawn glyph by glyph from `gamertag0` (book `+0x1b0`): 14 x 21 cells, 13 per row, A-Z rows 0-1, a-z rows 2-3, digits and others row 4 (+ 5 rows per colour style); advance 14, 11 for `1 I r t`, 7 `i`, 10 `j`, 8 `l`, x 1.5; own cell size, f1 1.1 |

## States (`+0`, `0x82430328`; jobs of `0x8259e7b8(0x82931eb8, type, arg)`, result `0x82931ed8`)
| State | Meaning |
|---|---|
| 0 -> 2 | wait while save `+0x41` is set; list hidden; job 1 (storage device select, arg 2) -> 3 |
| 3 | device result: 0x4c7 (cancelled) -> leave (0x20); other error -> error popup; ok -> 4 |
| 4 | job 5 (enumerate films): arg 1 for kind 1 (tab 0), 2 for kind 2 (tab 1), 3 for kind 0 (both) -> 5 |
| 5 | fills the 20 records per tab from `0x82932030` (+ 0xaa0 per tab, 0x88 B per film): XUID, gamertag, date, clear time, score, chapter, character, Hard flag, playable status (`0x824766a0`: 0 ok, 2 stage / character missing, 4 made before the title update, other corrupt); list shown, state 1 |
| 1 | idle (input) |
| 0xd / 0xe | "Play the saved film?" (16/608, Yes / No) -> Yes 10, No back to 1 |
| 10 / 0xb | job 7 (load film, slot = cursor + 100 x tab + 1) -> error popup, or replay prepare (`0x82478ae8`) -> 0xc |
| 0xc | replay check (`[0x8291d9c0]+0x276c`): -1 -> "The film is corrupted." (16/557); 1 -> 0x1f |
| 0x1f | page **0x23 forward** (replay start, loading.md), SE 6 |
| 0x13 / 0x14 | "Save film?" (16/267, Yes / No; empty slot) -> Yes 8 |
| 0x16 / 0x17 | "Overwrite this film?" (16/603; used slot) -> Yes 8 |
| 8 / 9 | job 6 (save film, slot as above); popup **11/29 "Saving content. \nPlease don't turn off your console."** type 4, bar = t x 33.33 (clamp 0..100), **at least 3.0 s**; ok -> saved flag, 4 (list re-read); error -> popup |
| 0x19 / 0x1a | "Are you sure you want to delete this film?" (16/575) -> Yes 6 |
| 6 / 7 | job 8 (delete film) -> record cleared, 1; error -> popup |
| 0x10 / 0x11 | "Any unsaved data will be lost.\nAre you sure?" (16/401) -> Yes 0x20 |
| 0x1c / 0x1d / 0x1e | OK popup (type 3) with the text `+0xafc` or the error text: 0x12 / 0x15 / 0x48f -> 16/391 "No storage device is selected."; 0x70 -> 16/389 "Unable to save because there is\nnot enough free space."; 0x570 / 0x571 -> 16/557 "The film is corrupted."; other -> kind 0 16/457 "No saved films found.", else 16/390 "Unable to save."; every Xbox error sets the leave flag -> 0x21 after OK |
| 0x20 / 0x21 | leave **backward** to the page we came from (page base `+0x84`), SE 6 |

## Input (CONFIRMED; SE kinds: 0 cancel, 1 move, 3 NG, 4 OK)
| Input | Effect |
|---|---|
| up / down (press + hold repeat) | cursor 0..19 of the tab, no wrap; window of 7 rows follows (top = cursor when above, top + 1 when below); SE 1 |
| LB / RB (fresh, kind 0 only) | tab 0 "My Saved Films" (16/501) <-> tab 1 "Download Saved Films" (16/502), no wrap; SE 1; widget 2 text |
| A, kind 0 | film ok: pen check, SE 4, state 0xd; film with a status: SE 3 + OK popup 16/635 "Unable to replay. Required stage and/or character unavailable." (status 2), 16/645 "You cannot view this saved film\nbecause it was created before the\nTitle Update." (4), 16/557 (other); empty slot: SE 3 |
| A, kind 1 / 2 | pen check, SE 4, state 0x13 (empty slot) or 0x16 (used slot) |
| Y | used slot: state 0x19 (delete), SE 4; empty: SE 3 |
| X | used slot: Gamer Card of the film's player: no chapter in the header -> SE 3 + 16/557; XUID not valid -> SE 3 + 16/408 "You are not authorized to view\nthis gamer card."; `XShowGamerCardUI` fails -> SE 3 + 16/632; empty: SE 3 |
| B | kind 0, or a film was saved on this visit: leave (0x20), SE 0; kind 1 / 2 unsaved: state 0x10 (warning popup), SE 0 |

## Exe data (CONFIRMED 2026-12-03)
### Widgets (positions `0x82903af8` after the static init `0x828148f8`; texts `0x82431548`; scale 1.0 unless noted; align 0 left / 1 centre / 2 right)
| # | Widget | Position | Scale / align |
|---|---|---|---|
| 0 | hint: kind 0 16/439 "View saved films.", else 16/266 "Get Film" | (960, 87) | 1.4, centre |
| 1 | 16/280 "Replays" | (780, 273) | 1.5, centre, tracking 150 |
| 2 | kind 0: tab name 16/501 / 16/502; else empty | (780, 354) | 1.3, centre, tracking -300 |
| 3 | detail: character name (character table `+0x29c` text) | (1264, 472) | left |
| 4 / 5 | 16/618 "Difficulty" / "Normal" 16/104 or "Hard" 16/103 | (1264, 520) / (1780, 520) | left / right |
| 6 / 7 | 16/620 "Chapter" / "%d" | (1264, 568) / (1780, 568) | left / right |
| 8 / 9 | 16/594 "Score" / "%d" | (1264, 616) / (1780, 616) | left / right |
| 10 / 11 | 16/619 "Clear Time" / "%d:%02d.%02d" (1/100 s) | (1264, 664) / (1780, 664) | left / right |
| 12 | date | (1780, 712) | right |
| 13 | 16/146 "Gamer Card" | (1318, 800) | left |
| 14 | 16/503 "Delete" | (1318, 856) | left |
| 15 | kind 0 16/269 "Play Film", else 16/504 "Save Film" | (1318, 912) | left |
| 16 | 11/5 "Back" | (1318, 968) | left |
| 17 + 3k | slot number "%d" (1..20) | (536, 472 + 72 k) | 1.5, centre |
| 18 + 3k | "Chapter %d" (`0x823dc200`) | (628, 480 + 72 k) | left |
| 19 + 3k | character name (character table `+0x2a4` text, unknown "????????") | (1056, 480 + 72 k) | right |
| 38..40 | red copies of the cursor row's 17 / 18 / 19 | moved to the cursor row | as the row |
Detail panel and the row's chapter / name only for a used slot whose header has a chapter.

### Sprites, pens (`ranktex_0`, book `+0x1ac`; own size, f1 1.1 = draw-order value, not a scale)
- Legend cells at x 1264: X (96, 32)-(144, 80) at y 764, Y (144, 32)-(192, 80) at 820, A (0, 32)-(48, 80) at 876, B (48, 32)-(96, 80) at 932.
- Kind 0: LB arrow (484, 322) (0, 0)-(80, 32), RB arrow (996, 322) (80, 0)-(160, 32).
- Film icon per used row at (560, 416 + 72 k): (0, 320)-(64, 384), unplayable status (64, 320)-(128, 384).
- Gamertag per used row at (628, 416 + 72 k); the cursor row's also at (1264, 400).
- Pen (512, 452 + 72 (cursor - top)). Markers (`0x823db980(1)`): up (800, 384), down (800, 920).

## Checklist
- [x] 1. Page and class: three kinds of one class, vtable, object, callers (above).
- [x] 2. Layout: tables above; not built (cut). **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 3. Texts and fonts: every id above; gamertag glyph font; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 4. Cursor and input: input table; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 5. Transitions and timings: states, saving at least 3.0 s, leave backward, play -> 0x23; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 6. Sounds: SE kinds in the input table; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 7. Data shown and source: film records from the storage enumeration (20 per tab); Xbox storage only (Q16). **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 8. Actions, popups and sub-pages: play / save / overwrite / delete / gamer card popups and errors above. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 9. Online, co-op, DLC and trial variants: playable status (stage / character missing = DLC, title update), downloaded tab. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 10. Glyphs and help bar: legend cells, LB / RB arrows; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 11. Docs: this file; FACTS.md line; PAGE_INVENTORY corrected (was INFERRED).
- [ ] 12. Render + test: nothing built (cut).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED items: only the PAGE_INVENTORY correction (formerly INFERRED, now read); screen is CUT in our build (DECISIONS), so nothing shipped; no INFERRED / GAP / by-eye items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** agrees: page class `ReplayMenu_Root` with a `ReplayMenu_Root::Mode` ctor arg (= the doc's kind 0 / 1 / 2 for pages 0x2d / 0x2e / 0x2f, one class, one factory helper `0x82432310(kind)`), 8-slot vtable per shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon vt+0xc, 5 onUpdate = vt+0x10, 6 onDrawPaper = vt+0x14, 7 onDrawFront = vt+0x18; all inherit MenuBase SetPos/SetColor). Methods match: `Internal::Initialize`, `Select`, `Update` / `updateMain`, `DrawPaper` / `DrawFront`, `drawTag` / `drawTagChar` / `drawTagText` (tabs), `drawScrollBar` / `initScrollBar` / `updateScrollBar`, `createArrow` / `updateArrow` / `drawArrow`, `createCursor` / `decideCursor` / `resetCursor`, `setDialog` / `checkDialog` / `updateDialog` / `drawDialogPaper` / `drawDialogFront` (delete / overwrite confirm), `setDateText`, `setErrorCode`, `getCharaNameTextID`. No structural difference. CLEAN.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: `setErrorCode` and `getText*` helpers (Align / FontSize / FontType / Position / Scale / Spacing) name the text-format switch; `RankingMenuData::IsReplayable` links to the leaderboard Get Film path. Names only.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** INFERRED items left open: none beyond the CUT status; nothing to settle.

## Fix list (Sonnet; only if main reverses the cut, Q16)
- **MN-replays-1 (keep the cut documented):** nothing to build now. If Q16 brings films back: the page from the tables above (41 widgets, 7-row window over 20 slots, two tabs), states and input as read, local storage instead of Xbox content (20 films per tab, slot = cursor + 100 x tab + 1).
- **MN-replays-2 (Results X, only after Q16):** Results "Save Film" (X) opens 0x2e (results.md MN-results), cut today.

## Questions for main (numbering continues Q11..Q15)
- **Q16** Replays (0x2d..0x2f): Answered 2026-12-04: stays cut (DECISIONS), with the Results "Save Film".
- Gamer Card (X): same as Q12.
