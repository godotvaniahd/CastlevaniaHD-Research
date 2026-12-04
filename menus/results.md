# Results
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (`0x821db770`).

| Field | Value |
|---|---|
| Page id(s) | 0x26 (factory `0x82417e48` index 0x24 = `0x82418c10`) |
| Class (exe) | page alloc 0xa0, base `0x823d9de8`, vtable `0x821e8e8c`: dtor `0x8241e230` (`0x8241e288`), slots 1 / 2 base `0x823d9f48` / `0x823d8b20`, input vt+0xc `0x8241e3c0` -> `0x8241e600`, update vt+0x10 `0x8241e3c8`, draw-prep vt+0x14 `0x8241e4b0` -> `0x8241eaf8`, draw vt+0x18 `0x8241e4b8`; body (0x17c bytes) ctor `0x8241e538`, widgets + values `0x8241ef18`; body `+0x68` = pad, `+0x6c` = user index (`0x82619bf0`); player cards `0x82401300(1)` |
| Caller | after the stage: the session task `0x8247ee40` case 5 sets the book start page 0x25 (`[[0x8291d954]]+0x398` = 0x25, cards `0x82401300(1)`; the same as `0x82419dc0(2)`); page 0x25 (`0x8241f778`, riffle base `0x823db4c0` with next page 0x26; online it waits for the other members, [online-results-extras.md](online-results-extras.md)) riffles into 0x26 |
| Godot today | `godot/ui/screens/results_screen.gd` (`ResultsScreen extends MenuFrame`, built 2026-11-22, MN-results-1..6); Next wiring `godot/main/main.gd` `_stage_done` |
| Test | `godot/tests/ui/results_page_test.gd` (layout, values, input / flow, ranking), `session_test`, `kill_credit_test`; render `godot/tests/tools/results_render.gd` |
| M3 task file | M3/02, M3/09; scores in [RESULTS.md](../RESULTS.md) |
| Built from guesswork | (was: the whole layout, formats, "(A) Next", player list, no SE / timer / ending: replaced from the exe 2026-11-22). Left: page flip art (stand-in sweep), page picture ids read 2026-11-27 (solo right page = s_result_r0, MN-results-8), solo character art built (MN-results-7), ending page not built |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| body ctor | `0x8241e538` | clears the 26 widget slots, 6 team entries (`+0x70`, 0x24 bytes each), book `+0x150`, state `+0x160` = 0, timer `+0x15c` = 0, popup `+0x154`, save helper `+0x174`, handle `+0x168` = -1, film flag `+0x178` = 0; online (`save+0xfc6` == 0) and `0x82441fb0()` false -> `0x82441a38(1)` | `_ready` | INFERRED |
| widgets + values | `0x8241ef18` | 26 text widgets from the tables below, all black (0, 0, 0, 255); widget 23 = "Save Film" in solo, "" online; the six numbers and the clear time (below); team entries online | `_ready`, `create` | INFERRED (by eye) |
| input (vt+0xc) | `0x8241e600` | state switch `+0x160` 0..7 (listing; the decompile drops it), below; nothing while leaving (`book+0x99`) or while a lobby popup (`[0x8291d950]`, `0x82400cf0`) is up | `_unhandled_input` | INFERRED (A only) |
| update (vt+0x10) | `0x8241e3c8` | `+0x14c` = book shown (`book+0x98`); `+0x14d` = shown and not leaving and no page flip between 0.2 and 0.8 (`0x82103d38`, `0x821c497c`); popup update `0x823ddc08`, save helper update `0x823dbcc0` | none | NOT BUILT |
| draw-prep (vt+0x14) | `0x8241eaf8` | widget visibility = `+0x14c` (widget 0 always hidden); page pictures, character art, glyphs, team names (below) | `_ready` | INFERRED |
| draw (vt+0x18) | `0x8241e4b8` | while `+0x14d`: text widgets `0x823da700`, popup `0x823dcd28`, save helper dialog | `Label`s | INFERRED |
| dtor | `0x8241e288` | `+0x178` == 0 -> `0x8241a118(1)` (meaning unread); frees popup, helper, handle, widgets | none | NOT BUILT |
| "Saving..." popup | `0x8241f6d0` | lobby popup `0x823ddba0`, text 0xb0015 "Saving…", type 0; only reached from state 5 (below: no writer of states 4 / 5 found) | none | dead code |

## Checklist
- [x] 1. Page and class: factory case, page class, body, every vtable slot and the state switch read (table above).
- [~] 2. Layout: widgets at the exe positions / scales / alignments (720p table, `results_page_test`, render looked at), page pictures `result_l0` / `result_r0` at the exe origins on the `MenuFrame` book. Solo art built 2026-11-27 (`chara_SELnn` top-left (774, 222.67) own size, MN-results-7). Missing: the shared frame's picture ids for page 0x26 (`+0x244` / `+0x248` / `+0x24c`).
- [x] 3. Texts and fonts: style 0 mlscv / style 2 garricob at px 38 x scale x 2/3 with the x / y scale split and the exe tracking, all black; clear time `%2d:%02d.%02d`. (Online names use the frame font: the book font `+0x1b0` is unread, see step 9.)
- [x] 4. Cursor and input: A = Next (SE kind 8), online 30.0 s auto-advance (online only), B / X nothing (X = Save Film is cut with Replays, DECISIONS); `results_page_test`.
- [~] 5. Transitions and timings: opens with a page-flip sweep (text hidden 0.3 s, SE kind 6; stand-in art, the shared book flip is unread), Next leaves with SE kind 6 to the solo lobby / team lobby (main.gd), chapter 6 raises `ending` (used when a listener exists). Missing: the real book riffle 0x25 -> 0x26 as a page, the ending page 0x3e itself ([ending.md](ending.md) has no fix list yet), clearing save `+0xfb0`.
- [x] 6. Sounds: A / timeout kind 8 `SE_SYS_OK2`, leaving kind 6 `SE_SYS_PAGE` (trial refusal kind 3 is cut with the trial); tested via the sound log.
- [x] 7. Data shown and source: six scores clamped 0..99999 (Total after the sum), clear time = min(elapsed, limit) truncated, `--:--.--` unless cleared (tests).
- [~] 8. Actions, popups and sub-pages: Next saves (`SaveData.save_point` in the `next` handler) as in the exe. The save request's "Create save data now?" box when no save exists is built through `SaveMessage` (save-popups-notices.md MN-save-popups-notices-1; caller list in screen-settings.md).
- [~] 9. Online, co-op, DLC and trial variants: team ranking on the right page (all members, sorted, ties share a rank, tested), 30 s auto-advance online. Missing: the book name font `+0x1b0` (frame font used), the tie order of the sort (INFERRED: stable), the host / client page 0xc / 0xd split (main.gd returns to the team lobby for both), the right page picture `+0x248` for online (same `result_r0` as solo).
- [~] 10. Glyphs and help bar: the `ranktex_0` A cell (0, 32, 48, 48) at (972, 608), "Next" at (1008, 632.67); no X / "Save Film" (Replays cut). Built 32 px = own size (MN-results-7, 2026-11-27).
- [x] 11. Docs: this file; FACTS.md lines 2026-11-22; RESULTS.md and SAVE.md corrected (Save Film is X, not Y).
- [x] 12. Render + test: `results_page_test` (all green, solo and online), `results_render.gd` looked at (solo, online).

## Exe data (CONFIRMED 2026-11-22)
### Widgets (`0x8241ef18`; ids `0x821cc888`, style `0x821cc8f0`, x / y `0x828fbf68`, scale x / y `0x828fc038`, align `0x821cc958` (0 left / 1 centre / 2 right), tracking `0x821cc9c0`; 1080p, y = text bottom; tracking px = v x 0.001 x 36 for style 0, x 24 for style 2)
| # | Text | style | 1080p x, y | scale | align | tracking | 720p |
|---|---|---|---|---|---|---|---|
| 0 | (hint, empty) | 0 | 960, 87 | 1.4 | centre | 0 | always hidden |
| 1 | "Results" 0x10025a | 0 | **816**, 273 (x from the static init `0x8280f838` = (1168 + 464) / 2, the left page centre) | 1.8 | centre | -100 | (544, 182) |
| 2 / 4 / 6 / 8 / 10 / 12 | Kill Score 0x1001e6 / Gold Score 0x1001e5 / Item Score 0x1001e7 / Time Bonus 0x1001e8 / No Damage Bonus 0x1001e9 / Total Score 0x1001eb | 0 | 552, 426 / 518 / 614 / 710 / 806 / 922 | 1.0 x 1.2 | left | -100 | x 368, bottoms 284 / 345.33 / 409.33 / 473.33 / 537.33 / 614.67 |
| 3 / 5 / 7 / 9 / 11 / 13 | the six numbers (`%d`) | 2 | 1070, 476 / 572 / 668 / 764 / 876 / 965 | 2.7 x 2.5 | right | -50 | right edge 713.33, bottoms 317.33 / 381.33 / 445.33 / 509.33 / 584 / 643.33 |
| 14 | "Clear Time" 0x100100 | 0 | 1355, 298 | 1.2 | left | -100 | (903.33, 198.67) |
| 15 | clear time | 2 | 1500, 357 | 2.0 x 2.1 | left | -50 | (1000, 238) |
| 16 | "Team Ranking" 0x1001ea (online only) | 0 | 1260, 488 | 1.2 | left | -100 | (840, 325.33) |
| 17..22 | rank numbers (online only, k < members) | 2 | 1260, 550 + 64 k | 1.7 | left | -50 | x 840, bottoms 366.67 + 42.67 k |
| 23 | "Save Film" 0x1001f8 (solo; "" online) | 0 | 1286, 949 | 1.0 | left | -100 | (857.33, 632.67) |
| 24 | "Next" 0xb0006 (shown when a film exists) | 0 | 1671, 949 | 1.0 | left | -100 | (1114, 632.67) |
| 25 | "Next" 0xb0006 (shown when no film exists) | 0 | 1512, 949 | 1.0 | left | -100 | (1008, 632.67) |
Widget 23 is visible only when "a film exists" = not trial (`save+0x4b50`), not a replay (`save+0xfc8`) and `0x82476868()` (a film was recorded): with Replays cut (DECISIONS) this is never true, so the exe would show only "Next" at x 1512.

### Draw-prep (`0x8241eaf8`)
- Page pictures (read 2026-11-27, CONFIRMED, [shared-widgets.md](shared-widgets.md) §6; book texture group 1): book `+0x244` = **`result_l0`** at (464, 144) and `+0x248` = **`result_r0`** (online) / `+0x24c` = **`s_result_r0`** (solo) at (1168, 144) (`0x823da0c8`); solo (save `+0xfc6`) also the selected character's art: book `+0x314` = handle `+0x308`, loaded by the book's per-character loader (decompile line ~307843, `0x8245cdd8` kind 4) from the character record string `+0x1c5` = **`data/menu/chara_SEL%02d.dds`** (format `0x821e9338`, NN = character id - 1; DLC characters: their package path prefix), drawn by `0x823da0c8` with **top-left (1161, 334)** (`0x821e00b0` / `0x821e00b4`) at **the texture's own size** (f4 = f5 = -1 -> width / height of the texture, 704 x 896, so it runs off the bottom of the screen), colour white; the 1.1 passed in f1 is the draw-packet value (`0x82471558` `+0x19c`), not a scale (grimoire-top.md "Pictures"). 720p: top-left (774, 222.67), 469.33 x 597.33 (CONFIRMED 2026-11-27).
- Glyphs from the book's glyph texture `+0x1ac` (`0x823da2d0`; the 1.2 in f1 is not a scale, the 48 px cell is drawn at its own size), each at its label's (x - 54, y - 37): X cell (u 96..144, v 32..80) at (1232, 912) next to "Save Film" (only when a film exists); A cell (u 0..48, v 32..80) at (1617, 912) with a film, else at **(1458, 912)** next to the single "Next". 720p: A at (972, 608), 32 x 32 (corrected 2026-11-27; was read as 38.4 px). The cells are the pause legend's `ranktex_0` cells (pause.md); book `+0x1ac` = `ranktex_0` CONFIRMED 2026-12-03 (texture name table `0x821d03e8` index 9).
- Team names (online only, for each member i): drawn letter by letter (`0x823db130`) with the book font `+0x1b0` from x 1344, baseline y 517 + 64 i (720p (896, 344.67 + 42.67 i)).

### Values (`0x8241ef18`)
- Numbers: Kill `0x82223f00`, Gold `0x82223ff8`, Item `0x822240f0`, Time Bonus save `+0x4bc8`, No Damage Bonus save `+0x4bc4`, Total = their sum; each shown clamped to 0..99999 (< 0 -> 0, > 99999 -> 99999), format `%d` (`0x821e8360`).
- Clear time: not a replay and stage `+0x4c` < 1 (stage not cleared) -> `--:--.--` (`0x821e8430`); else cs = int(min(stage elapsed `+0x50`, limit `+0x64` (<= 0 -> 5999, `0x821df6c8`)) x 100) (truncated), format `%2d:%02d.%02d` (`0x821e843c`: minutes space-padded) of (cs / 6000, cs % 6000 / 100, cs % 100); a replay reads cs from the recorder (`[0x8291d9c0]+0x24` -> `+0x30`).
- Team ranking (online): members = session count (`[0x82903500]` vt+0x34; 0 in solo); entry i = {member index, score `0x82402160(lobby, id)`, gamertag `0x82441cb0`}, sorted by `0x82420d68` (comparator `0x8241f660` on the score; order between equal scores INFERRED); rank text of entry k = 1 + the index of the first entry with that score (ties share a rank: 1, 1, 3); entries past the count blank.

### Input and states (`0x8241e600`, listing)
| State | Does |
|---|---|
| 0 | online only (`save+0xfc6` == 0): timer `+0x15c` += dt. **A (pad 0xd) or timer > 30.0 s** (`0x821bfa84`) -> trial: state 1 (upsell, handle `0x825ae938`); replay: state 7; else the save request helper (0x14 bytes, `+0x174`, `0x824420f0` called) and state 2; SE kind 8. **X (pad 0xf, not Y)** with solo, not trial and a film recorded -> state 6, SE kind 8 |
| 1 | trial upsell (cut): waits for the offer task; A -> close (`0x825a2398(0.5)`), then page {1, 2} = title; X -> marketplace offer `0x58410a7a` when signed in, else SE kind 3 |
| 2 | waits until the save request `0x823dbc00` returns (asks "Create save data now?" when no save exists, SAVE.md) -> state 3 |
| 3 | waits until the helper's busy byte `+0x10` clears (the save job) -> state 7 |
| 4 / 5 | A -> save job `0x8259e7b8(1, 3)` / then `(2, 0)` + "Saving…" popup; no writer of 4 or 5 found in this class (dead) |
| 6 | film: `+0x178` = 1, next page **0x2e** param 0 (the film save page, PAGE_INVENTORY 0x2d..0x2f), SE kind 6 |
| 7 | next page: replay -> **0x27** main menu; solo -> **0x28** solo lobby, or **0x3e** (save `+0xfb0` = 0) when stage `+0x10` == 6 and `+0x4c` == 1 (chapter 6 cleared: the staff roll, CONFIRMED 2026-12-03, [ending.md](ending.md)); online -> **0xc** on the host (`0x82441b00` && `0x82441f48`), **0xd** on a client; param 0; book `+0x99` = 1 (leaving), SE kind 6 |
Buttons: pad ids 0xd A, 0xe B, 0xf X, 0x10 Y (the phrase-button table `0x821d4740`). B does nothing on this page.

## Fix list (Sonnet; values above)
- **[built 2026-11-22; partial: flip art stand-in, picture ids, no solo character art] MN-results-1 (book page):** rebuild `results_screen.gd` as a `MenuFrame` page (the same frame / book as the lobby pages of batch 1) instead of its own brown `CanvasLayer` and parchment; it opens with the frame's page riffle after the stage (page 0x25 is a plain riffle in solo); page pictures: keep `result_l0` / `result_r0` until the shared frame's picture ids are read (M3/14), drawn at the frame's left / right page origins (464, 144) / (1168, 144) 1080p = (309.33, 96) / (778.67, 96); solo: the selected character's art at (774, 222.67) x 1.1 (1080p (1161, 334)), the anchor as the frame's other character art (select-character.md).
- **[built 2026-11-22] MN-results-2 (layout + texts + legend):** widgets at the 720p values of the table (mlscv for style 0, garricob for style 2, sizes = 38 px x scale x 2/3 with the x / y scale split, tracking v x 0.001 x 36 or 24 x 2/3), all black; "Team Ranking" and the rank numbers only online; legend: the `ranktex_0` A cell (0, 32, 48, 48) drawn 38.4 x 38.4 at (972, 608) and "Next" at (1008, 632.67) (no film exists in our build, so no "Save Film" / X); drop the "(A) Next" label. Test: label / value positions of rows 0 and 5, Next and glyph positions.
- **[built 2026-11-22] MN-results-3 (values):** each number clamped to 0..99999 for display (Total clamped after the sum); clear time: `--:--.--` unless the stage was cleared (result 1), else cs = int(min(elapsed, limit) x 100) truncated, `"%2d:%02d.%02d" % [cs / 6000, cs % 6000 / 100, cs % 100]` (fix `format_time`, which rounds and pads with 0). Test: 100000 -> 99999, -5 -> 0, 75.239 s -> " 1:15.23".
- **[built 2026-11-22; "Create save data now?" through `SaveMessage` since 2026-11-28; partial: no ending page] MN-results-4 (input + flow):** A -> SE kind 8, the save point (with the "Create save data now?" box when no save exists, once save-popups-notices.md is built), then leave with SE kind 6: solo -> solo lobby, or the ending page (0x3e, ending.md) when chapter 6 (stage 00_08) was cleared, clearing save `+0xfb0`; online -> the team lobby (host / client page) as now; online only: after 30.0 s without A the same path runs by itself (timer runs only online). B and X do nothing (X = Save Film is cut with Replays). Test: SE log, 30 s advance online only, chapter-6 branch.
- **[built 2026-11-22; partial: frame name font] MN-results-5 (team ranking, online):** replace the left "Players" list INFERRED with the exe's right-page list: names from x 896, baseline 344.67 + 42.67 i (book font; use the frame's name font until `+0x1b0` is read), rank numbers garricob x 1.7 at x 840, bottoms 366.67 + 42.67 k, sorted by score high to low, ties share a rank (1, 1, 3); the local player is in the list (all members). Test: scores [500, 500, 300] -> ranks 1, 1, 3.
- **[built 2026-11-22] MN-results-6 (test):** `godot/tests/ui/results_page_test.gd` for MN-results-2..5 (solo and online variants).
- **MN-results-7 (solo character art + glyph size, RE 2026-11-27; BUILT 2026-11-27, `results_page_test`):** solo only (not online): draw `res://assets/ui/menu/chara_SEL%02d.png` (NN = character id - 1) with its top-left at (774, 222.67) and size = texture size x 2/3 (469.33 x 597.33; it is clipped by the screen bottom), white, above the right page picture and below the text; and draw the A glyph cell 32 x 32 (not 38.4) at (972, 608). Test: art rect (774, 222.67, 469.33, 597.33) solo, absent online; `GLYPH_PX` 32.
- **MN-results-8 (page pictures + riffle, BUILT 2026-11-28: pictures s_result_r0 solo / result_r0 online, `ResultsScreen.riffle` = PageRiffle factor 0.8 with SE kind 6 at each period end replaces the open SE; the riffle runs on the Results screen itself, page 0x25 is not a separate page; results_page_test):** right page picture = `s_result_r0.png` in solo, `result_r0.png` online (left `result_l0.png` both); page 0x25 before Results = the shared riffle page (MN-shared-4: 0.1 s period, SE kind 6 each, ready at 0.75 s) instead of the sweep stand-in. Test: solo uses s_result_r0, online result_r0.

## Build notes (2026-11-22, Sonnet)
- The character art line of MN-results-1 was not built: the art is the picture loaded from the character record string `+0x1c5`. Resolved 2026-11-27: that string is `data/menu/chara_SEL%02d.dds` (the extracted `chara_SELNN.png` has a transparent background), anchor = top-left, own size; build it with MN-results-7.
- Clear time: `ResultsScreen.create` applies min(elapsed, limit) (limit <= 0 -> 5999) before the truncating format; `session_test` expects "12:34.25" for 754.256 s.
- `ResultsScreen` keeps the `others` field (other players, slot order) and adds `members` (online, local included); the old `labels` dictionary is replaced by `texts` / `text_of(key)` / `widget(key)`.
- Online is detected from the roster (`player_names` / `other_scores`); chapter 6 = `stage_id == "00_08"` cleared (result 1).

- **Widget table switch-over (2026-12-04):** `ResultsScreen` reads the widget table `results` (static init x 816 of widget 1 patched in `tools/menu_tables.mjs`); the team names (book font, x 896) stay code constants. `results_page_test` passes.
