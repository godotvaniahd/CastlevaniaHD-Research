# Leaderboards (mode, filter, table; pages 0x30, 0x31, 0x32, 0x33)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not built; [ ] = not read. **Opus RE pass 1: 2026-12-03 (batch 7)** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (the 0x33 widget init multiplies by `0x821db770` = 0.6667). Shared pieces: [shared-widgets.md](shared-widgets.md) (book, frame hint §2, hold repeat §7b, widget tables as data §11), lobby popup: [save-popups-notices.md](save-popups-notices.md), score upload (page 0x25): [online-results-extras.md](online-results-extras.md).

**Cut in our build** (DECISIONS.md: no Leaderboards / Replays screens; Xbox LIVE service). This doc keeps the full read so a later decision (Q14, Q15) has the data; nothing here is to be built until main answers.

| Field | Value |
|---|---|
| Page id(s) | **0x30** mode pick, **0x31** filter (Single Player / Co-op), **0x32** filter (Survival), **0x33** table |
| Ctor / vtable (exe) | 0x30: factory sets save `+1` = 0x27 (return page), vtable `0x821e9000`, object 0x4c B (ctor `0x8242cdb0`, init `0x8242ce88`); 0x31: vtable `0x821e901c`, object 0x98 B (ctor `0x8242da68`, init `0x8242dbb8`); 0x32: ctor `0x8242efc0`, vtable `0x821e9038`, object 0x4c B (ctor `0x8242f308`); 0x33: ctor `0x824297d0`, vtable `0x821e8fe4`, object 0x398 B (ctor `0x82429a68`) |
| Callers | main menu Leaderboards row (0x27 -> 0x30); pause menu Leaderboards (in-stage book, page 1 on leave); 0x30 -> 0x31 / 0x32; 0x31 / 0x32 -> 0x33; 0x33 Get Film -> 0x2f (replays.md) |
| Godot today | none (cut, DECISIONS) |
| Test | none |
| M3 task file | M3/14 (nothing to build while cut) |
| Built from guesswork | nothing built |

## Save bytes (leaderboard selection, save singleton `0x82223348()`)
`+0` mode (0 Single Player, 1 Co-op, 2 Survival); `+1` return page (0x27 from the main menu factory case 0x30); `+2` filter (0 Normal chapter, 1 Hard chapter, 2 This Month, 3 This Week, 4 Survival Overall); `+3` chapter index (stage list); `+0x40` network trigger silent (set during a film download); `+0xfc7` in a stage; `+0x4b50` trial.

## Routines (step 1)
| Routine | Exe | What it does |
|---|---|---|
| 0x30 vtable | `0x821e9000` | dtor `0x8242cba8`, vt+0xc -> input `0x8242cfa8`, vt+0x10 `0x8242cc70`, vt+0x14 -> draw-prep `0x8242d430`, vt+0x18 `0x8242cd58` |
| 0x30 init | `0x8242ce88` | 10 widgets; pen `+0x28`; cursor `+0x34` from save `+0` (1 -> 1, 2 -> 2, >= 3 reset to 0); signed in `+0x48`; came from 0x27 `+0x49`; came from 0x27 and signed in: popup kind 2 = **16/636 "Replays created by players using downloadable content may not be accessible."** (type 1, 256 x 70), closes on any result |
| 0x30 input | `0x8242cfa8` | table "Input" |
| 0x31 vtable | `0x821e901c` | vt+0xc -> input `0x8242ddf0`, vt+0x10 -> `0x8242e5e8`, vt+0x14 -> draw-prep `0x8242e710`, vt+0x18 `0x8242da10` |
| 0x31 init | `0x8242dbb8` | 23 widgets; markers `+0x5c` (`0x823db980(1)`); pens left `+0x60`, right `+0x64`; left cursor `+0x74` from save `+2` (0..3, >= 4 reset to 0); chapter row `+0x78` from save `+3` and focus right (`+0x84` = 1) when the previous page was 0x33; count `+0x7c` = stage-list size; top `+0x80`; scroll bar `+0x88`; popup `+0x8c` |
| 0x32 vtable | `0x821e9038` | dtor `0x8242f100`, vt+0xc `0x8242f1c0` -> input `0x8242f3c8`, vt+0x10 `0x8242f1c8`, vt+0x14 `0x8242f2a8` -> draw `0x8242f758`, vt+0x18 `0x8242f2b0`; widgets `0x8242f958`; cursor from save `+2` (2 -> 1, 3 -> 2, else 0) |
| 0x33 ctor | `0x824297d0` | object `0x82429a68` (10 row records of 0x40 B at `+0xe0`; state `+0x360`; page `+0x364`; popup `+0x374`); widgets `0x8242ad50`; pen `+0x98` (`0x823dc9a0`); view `+0xa8` = 0 (Friends); view texts `0x8242b810`; **banned-players list fetch `0x8243f1a8`**; state 9 |
| 0x33 object ctor | `0x82429a68` | allocates the LIVE stats object `0x8291d960` (0x1490 B, `0x824444a8`) if absent, resets it, own-XUID cache `0x8243f118` |
| 0x33 dtor | `0x82429b90` | frees the popup, pen, the blacklist buffer, the LIVE object (`0x8291d960` = 0) and the cleaned top list `+0x380` |
| 0x33 vtable | `0x821e8fe4` | dtor `0x824298b0`, vt+4 `0x823d9f48`, vt+8 `0x823d8b20`, vt+0xc `0x82429918` -> input `0x82429d30`, vt+0x10 `0x82429920` (state `0x8242c280`, pen, draw flag `+0xd9`: page drawn, not leaving, no leaf between 0.3 (`0x821c1240`) and 0.333; popup update), vt+0x14 `0x82429a08` -> draw-prep `0x8242a788`, vt+0x18 `0x82429a10` (widgets `0x823da700` while drawn, popup `0x823dcd28`) |
| 0x33 states | `0x8242c280` | table "0x33 states" |
| 0x33 query | `0x8242c130`, `0x8242c738`, `0x82444258` | board id (below); query type `+0x36c`: view 0 Friends -> 2, view 1 My Score -> 1 (first query of the view and the player not banned) else 0, view 2 Overall -> 0; start rank 1, or the paging rank `+0xb8` (backward: `+0xb8` - 99 when >= 100); 100 rows, columns 1 and 0xfffa (`0x82444258`); popup 16/467 "Loading leaderboards..." (type 0); state 1 |
| 0x33 rows | `0x8242bae0`, `0x8242b938`, `0x8242b1a0` | fills up to 10 rows from the result: rank, score (u64 `+0xe8`), XUID `+0xf0`, gamertag (string `+0xf8`), character byte `+0x114`, has-film byte `+0x115`; banned players ranked <= 100 are skipped and the ranks renumbered from the cleaned top list (`+0x380`, banned count `+0x390`); film flag cleared in the trial or in a stage; character names from the character table `0x8291d968` (0x328 B records, name `+0x245`, length `+0x244`), unknown -> "????????" (`0x821e8fd8`); count widget 34 = total (- banned count when view != 0), "%d" |
| 0x33 draw-prep | `0x8242a788` | table "Pictures, sprites, pens" |
| blacklist | `0x8243f0a0` (state), `0x8243f118` (own XUID), `0x8243f1a8` (start), `0x8243f248` (poll), `0x8243f3d8(xuid)` (is banned) | state 0 idle, 1 loading, 2 loaded, 3 none. Start: no own XUID -> 3; else state 1 and the LIVE object's file read (`+0x1028` vt+8). Poll: buffer `+0x1470` / size `+0x1474` must start with `*BLH`, u32 version 0x20, u32 count n, list of n sorted u64 XUIDs at +0x20; valid -> state 2 and own-banned flag `+0x18` (binary search), else 3. **Also used by page 0x25**: an own-banned player uploads nothing (online-results-extras.md) |

## Input (CONFIRMED; SE kinds per the table `0x823dc270`: 0 cancel, 1 move, 2 `0xd9`, 3 NG, 4 OK (plays kind 1 too), 6 page, 8 `0xde`)
| Page | Input | Effect |
|---|---|---|
| all | not signed in (`0x824420f0`) | OK popup **16/398 "You have been disconnected from\nXbox LIVE."** (0x30: 16/397 at the start when never signed in), SE 3; A / B then leave to page 1 in a stage (`[0x8291d9c8]+8` bit 6; texture group 2 released) else to save `+1`, SE 0 + 6 |
| 0x30 | up / down | rows 0..2 wrap, SE 1 |
| 0x30 | A | pen check, save `+0` = row, next {0x31, 0x31, 0x32}[row] forward, SE 4; SE 6 when the check ends |
| 0x30 | B | back to page 1 (in a stage) or save `+1`, SE 0 + 6 |
| 0x31 left | up / down | rows 0..3 wrap, SE 1 |
| 0x31 left | A | SE 4; rows 0 / 1 (Normal / Hard): left pen check, focus right (chapter list); rows 2 / 3 (This Month / This Week): only when the LIVE object is freed (`0x8291d960` == 0), save `+2` = 2 / 3, page 0x33 forward, SE 6 at the end |
| 0x31 left | B | page 0x30 backward, SE 0 + 6 |
| 0x31 right | down / up | moves without wrap, scrolls when the row leaves top..top + 6 (scroll at row >= top + 3); a **fresh** press at the last row wraps to 0 (at 0 to the last); LT / RT: +-6 rows and +-6 top; SE 1 on any change; markers pulse 0.5 s |
| 0x31 right | A | needs `0x8291d960` == 0: save `+2` = (left row 0 ? 0 : 1), save `+3` = chapter index, page 0x33 forward, SE 4 |
| 0x31 right | B | focus left, SE 0 |
| 0x32 | up / down | rows 0..2 wrap, SE 1 |
| 0x32 | A | needs `0x8291d960` == 0: save `+2` = {4, 2, 3}[row], page 0x33 forward, SE 4 |
| 0x32 | B | page 0x30 backward, SE 0 + 6 |
| 0x33 list | up / down | cursor `+0xd0` within the loaded rows (up to 10), SE 1; a fresh up on row 0 / down on the last row loads the previous / next 10 (Friends: top -+ 10; My Score / Overall: ranks before the first / after the last loaded row), cursor 9 / 0, SE 2 |
| 0x33 list | LT / RT (9 / 10, hold repeat) | previous / next 10 as above, SE 2 |
| 0x33 | LB / RB (7 / 8, hold repeat) | view -1 / +1 (0 Friends, 1 My Score, 2 Overall; no wrap), new query, SE 2; only in the list or the empty state |
| 0x33 list | X | Gamer Card: signed in and the row's XUID valid (`0x822243a8`): `XShowGamerCardUI` (`0x826564e0`); else SE 3 |
| 0x33 list | A | **Get Film**, Single Player only (save `+0` == 0): row has a film: Yes / No popup **16/598 "Download?"** (state 4); no film, rank <= 10 and not in a stage: OK popup **16/637 "Replay data unavailable."** (state 6); else nothing |
| 0x33 | B | back to {0x31, 0x31, 0x32}[save `+0`] **backward**, SE 0 + 6 |

## 0x33 states (`+0x360`, `0x8242c280` + input)
| State | Meaning |
|---|---|
| 9 | start: waits for the blacklist (`0x8243f248`); loaded -> query Overall from rank 1 (100 rows), popup 16/467, state 10; none -> 11 |
| 10 | waits for the query and >= 1000 ms (`0x825fcf60` ms clock); builds the cleaned top list (banned removed, ranks renumbered); -> 11 |
| 11 | first view query (`0x8242c130`, Friends) -> 1 |
| 1 | loading popup 16/467; waits for the query and **>= 1000 ms**; rows filled: list -> 3 via 2 (popup closed); no rows: popup **16/478 "No leaderboard data."**, error: **16/615 "Error occurred while loading Ranking Data."** (type 0), state 0 |
| 0 | empty / error: only B, LB / RB |
| 3 | list (input above) |
| 4 | "Download?" Yes: popup **16/597 "Please wait..."** (type 4, progress bar), SE 8, save `+0x40` = 1, download of the row XUID's film for this board (3 MB buffer `0x300000`, `[0x8291d9c0]+0x20` or `+0x1c`); state 5. No: popup closed, SE 0, state 2 |
| 5 | progress = download fraction x 100 (clamp 0..100) in the popup; done: save `+0x40` = 0; ok and the film's score (`+0x34`) equals the row's score: **page 0x2f forward** (film playback, replays.md); else popup **16/599 "Download failed."** (type 3), state 6 |
| 6 | waits for the popup result, state 2 |
| 2 / 8 | close popup -> 3 |
| 7 | A -> 8 (SE 4), B -> 3 (SE 0); no writer of state 7 found in the 0x33 code (dead) |

## Board ids (`0x8242c738` -> `0x824443e0(mode, kind, hard, chapter number - 1)`)
| Mode | Normal chapter c | Hard chapter c | This Month | This Week | Overall |
|---|---|---|---|---|---|
| Single Player | 3 + (c - 1) | 0x13 + (c - 1) | 0x23 | 0x24 | - |
| Co-op | 0x35 + (c - 1) | 0x25 + (c - 1) | 0x45 | 0x46 | - |
| Survival | - | - | 0x48 | 0x49 | 0x47 |
Chapter number = first u32 of the stage-list record (`0x82592710(save +3)`); `& 0xf` (16 chapters per block).

## Exe data (CONFIRMED 2026-12-03)
### Widget tables (data arrays, shared-widgets.md §11; 1080p)
| Page | ids | style | xy | scale | align | tracking | n | static init |
|---|---|---|---|---|---|---|---|---|
| 0x30 | `0x821cbe24` | `0x821cbe4c` | `0x828fcb10` | `0x828fcb60` | `0x821cbe74` | `0x821cbe9c` | 10 | none |
| 0x31 | `0x821cbc48` | `0x821cbcc0` | `0x828fcbe8` | `0x828fcca0` | `0x821cbd20` | `0x821cbd80` | 23 | `0x82813c38`: chapter rows x = 1520 (`[0x82926af0]`) |
| 0x32 | `0x821cbb4c` | `0x821cbb78` | `0x828fcd90` | `0x828fcde8` | `0x821cbba4` | `0x821cbbd0` | 11 | none |
| 0x33 | `0x821cbf10` | `0x821cbfa8` | `0x828fc878` | `0x828fc9a8` | `0x821cc040` | `0x821cc0d8` | 38 | none |

- **0x30**: 0 hint 16/475 "Check the leaderboards." (960, 87) 1.4; 1 "Leaderboards" 16/279 (790, 595) 1.5; 2..4 Single Player 16/238 / Co-op Mode 16/133 / Survival Mode 16/138 at x 1360, y 510 / 661 / 812, 1.2 x 1.4 (black rows `0x821cbec4`); 5..7 red copies at - (1, 1); 8 OK (654, 957); 9 Back (894, 957).
- **0x31**: 0 hint 16/279 (fixed); 1 "Leaderboards" (630, 281) 1.8; 2 mode line (save `+0` 0 "Single Player" else "Co-op Mode") (577, 458) 1.5; 3 "By Chapter" (670, 525); 4 Normal (700, 587), 5 Hard (700, 651), tracking -50; 6 "Overall" header (670, 714); 7 This Month (695, 780); 8 This Week (695, 844); 9..12 red copies; 13..19 "Chapter %d" rows, centred, x 1520, y 482 + 64 k; 20 chapter red copy; 21 OK (654, 957); 22 Back (894, 957). Black rows [4, 5, 7, 8] (`0x821cbddc`), chapter map `0x821cbca4`. Chapter list, scroll bar and markers drawn only while the left row < 2; chapter red copy while focus right.
- **0x32**: 1 "Leaderboards" (630, 281) 1.8; 2 "Survival Mode" (577, 458) 1.5; 3..5 Overall / This Month / This Week at x 670, y 557 / 685 / 813 (black rows `0x821cbbfc`); 6..8 red copies; 9 OK (654, 957); 10 Back (894, 957).
- **0x33** (all scale 1.1 unless noted; style 0 / tracking -100 unless noted):

| # | Widget | Position | Notes |
|---|---|---|---|
| 0 | hint, per view: 16/263 "Friend Ranks", 16/258 "Your Rank", 16/260 "Overall Rank" | (960, 87) 1.4 | style 1 |
| 1 | 16/279 "Leaderboards" | (536, 227) 1.8 | |
| 2 | mode: 16/238 / 16/133 / 16/138 by save `+0` | (565, 290) 1.2 x 1.4 | |
| 3 | filter: 16/104 Normal, 16/103 Hard, 16/474 This Month, 16/479 This Week, 16/477 Overall by save `+2` | (565, 349) 1.2 x 1.4 | tracking -50 |
| 4 | chapter (`0x823dc200`, chapter number), empty for filter >= 2 | (835, 349) 1.2 x 1.4 | |
| 5..8 | column heads 16/279, 16/257 "Gamertag", 16/465 "Character Used", 16/480 "Score" | (530 / 790 / 1220 / 1698, 405) | white |
| 9..11 | tabs 16/464 "Friends", 16/476 "My Score", 16/570 "Overall" | (1238 / 1440 / 1650, 360) 1.5 | style 1; view tab white, others black |
| 12 | 16/470 "Change Filter" | (1480, 314) | LB / RB legend |
| 13..22 | character names | x 1220, y 472 + 48 k, 1.2 x 1.4 | black |
| 23..32 | red copies | (1219, 471 + 48 k) | red, only on the cursor row |
| 33 | 16/471 "Registered Players" | (1236, 990) | |
| 34 | count "%d" | (1810, 990) | right aligned, tracking -50 |
| 35 | 16/146 "Gamer Card" | (1428, 207) 1.0 | X legend |
| 36 | 16/294 "Back" | (754, 1007) 1.0 | B legend |
| 37 | 16/266 "Get Film" | (1428, 261) 1.0 | shown only as below |

### Pictures, sprites, pens
- Pictures: 0x30 `rank1_l0` (464, 144) / `rank1_r0` (1168, 144); 0x31 `rank2_l0` / `rank2_r0`; 0x32 `rank4_l0` / `rank4_r0`; 0x33 `rank5_l0` only, at (464, 144) (book `+0x268`).
- Legend cells (`ranktex_0`, A (0, 32)-(48, 80), B (48, 32)-(96, 80), X (96, 32)-(144, 80)) at text - (54, 37): 0x30..0x32 A (600, 920), B (840, 920); 0x33 X at Gamer Card, B at Back, A at Get Film.
- Pens: 0x30 / 0x32 row - (40, 17); 0x31 left row - (40, 15), right row - (120, 17); 0x33 (550, row y - 17), moved on every cursor change (`0x8242b118`).
- 0x31 markers: up / down pair at x 1500, y 400 / 880; up shown when top > 0, down when count >= 8 and top < count - 7. Scroll bar (1721, 415), length 484, 7 visible.
- 0x33 sprites from `ranktex_0` (book `+0x1ac`):
  - tab plates at (1201, 323) (32, 128)-(256, 176), (1412, 323) (0, 80)-(256, 128), (1618, 323) (48, 176)-(256, 256); view tab f1 1.2 colour (0, 0, 0), others f1 1.1 colour (0x59, 0x49, 0x2f) (f1 = draw-order value, not a scale: FACTS "Menu draw helpers"; cells at their own size);
  - LB arrow (1310, 285) (0, 0)-(80, 32) hidden on view 0; RB arrow (1394, 285) (80, 0)-(160, 32) hidden on view 2;
  - rank digits 18 x 48 cells (18 d, 224)-(18 d + 18, 272), own size, right aligned from x 655 leftwards in 18 px steps (up to 10 digits), y = row y - 42; score digits the same from x 1786 (clamp 9 999 999, up to 7 digits); cursor row adds a second pass at (-1, -1), f1 1.2, cells v 272..320;
  - film icon (700, row y - 36) (160, 0)-(208, 32) on rows with a film (Single Player only);
  - Get Film: A cell + widget 37 only on the cursor row when rank <= 10 and not in a stage (Single Player only).
- 0x33 gamertags: drawn glyph by glyph (`0x823db130`, font texture `gamertag0` book `+0x1b0`) at x 750, y 440 + 48 k; cursor row style 2, others 1.

## Checklist
- [x] 1. Page and class: four pages, vtables, objects, callers, save bytes (above).
- [x] 2. Layout: tables above; not built (cut). **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 3. Texts and fonts: every id above; gamertag font texture; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 4. Cursor and input: input table; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 5. Transitions and timings: page flow, loading >= 1000 ms, marker pulse 0.5 s; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 6. Sounds: SE kinds in the input table; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 7. Data shown and source: board ids, query types, 100 rows, blacklist, renumbering; Xbox LIVE only (Q14). **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 8. Actions, popups and sub-pages: popups and states above, Get Film -> 0x2f, Gamer Card (Q12, Q15). **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 9. Online, co-op, DLC and trial variants: DLC popup on 0x30, trial / in-stage film rules, in-stage leave to page 1. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 10. Glyphs and help bar: legend cells, LB / RB arrows, "Change Filter"; not built. **Closed 2026-12-24 (M8/06):** read; the whole page is cut on purpose (DECISIONS: no Leaderboards / Replays), nothing to build.
- [x] 11. Docs: this file; FACTS.md line; online-results-extras.md blacklist row fixed.
- [ ] 12. Render + test: nothing built (cut).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED items: none marked in the doc (no INFERRED / INFERRED / GAP / by-eye lines); screen is CUT in our build (DECISIONS, Xbox LIVE service), nothing shipped.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** agrees: 0x30 mode pick = `RankingMenu_Root`, 0x31 filter Single Player / Co-op = `RankingMenu_Single`, 0x32 filter Survival = `RankingMenu_Survival`, 0x33 table = `RankingMenu_Ranking`, each with the 8-slot vtable per shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon vt+0xc, 5 onUpdate = vt+0x10, 6 onDrawPaper = vt+0x14, 7 onDrawFront = vt+0x18; all inherit MenuBase SetPos/SetColor). Methods match: `Single::Internal::changeTab` / `getChapterIndex` / `setChapter` / `setUpScrollBar` / `updateArrow` (chapter filter), `Ranking::Internal::loadTopRanking` / `loadBlackList` / `searchRankingData` / `waitLoad` / `drawOneScore` / `drawRankingData` / `drawReplay` (table + Get Film), `RankingMenuData::IsChapterNeeded` / `IsReplayable`. No structural difference. CLEAN.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: `RankingMenuData` (chapter-needed / replayable flags) and `getViewID` = leaderboard view id source; `loadBlackList` = a blocked-player filter the doc does not list (check the Xenon table routine `0x33` for an equivalent). Names only.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** INFERRED items left open: none; the `loadBlackList` question is a possible gap in the Xenon read, only relevant if the screen is ever built.

## Fix list (Sonnet; only if main reverses the cut, Q14)
- **MN-leaderboards-1 (keep the cut documented):** nothing to build now; DECISIONS keeps Leaderboards cut. If Q14 brings them back, build 0x30..0x33 from the tables above through `MenuWidgetTable` (ask the `tools/menu_tables.mjs` owner for `lb_mode`, `lb_filter`, `lb_survival`, `lb_table` with the addresses above and the 0x31 x = 1520 patch).
- **MN-leaderboards-2 (input + states, only after Q14):** input table and 0x33 states, incl. the 1000 ms minimum loading time, paging by 10, LB / RB views without wrap, B backward to 0x31 / 0x32.
- **MN-leaderboards-3 (pause menu row):** the pause menu keeps its Leaderboards row in the exe (pause.md); ours follows DECISIONS. No change unless Q14.

## Questions for main (numbering continues Q11..Q13)
- **Q14** Leaderboards (0x30..0x33): Answered 2026-12-04: stays cut (DECISIONS); page 0x25 uploads nothing in ours.
- **Q15** Get Film (0x33 A, Single Player top 10): downloads another player's film and plays it on page 0x2f. Depends on Q14 and the Replays decision (replays.md).
- Gamer Card (0x33 X): same as Q12.
