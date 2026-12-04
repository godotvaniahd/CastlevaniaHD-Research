# Select a Chapter
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | 0x20 Select a Chapter (solo lobby row 1; online: host Select a Chapter and client Request a Chapter); 0x21 = chapter map confirm page (A confirm / B back to 0x20; who opens it is unread, see step 1) |
| Class (exe) | 0x20: page vtable `0x821e8798` (base `0x823d9de8`), body (0x39c bytes) ctor `0x824142b0`, init `0x82414380`; 0x21: ctor `0x824163f8`, vtable `0x821e87b4`, body 0x4c bytes, init `0x824166e8`, input `0x824168b8` |
| Godot today | `godot/ui/screens/solo_lobby.gd` mode CHAPTERS (`_enter`, `_chapter_rows`, `_draw_left`, `_on_tab`, `_on_button`) |
| Test | `godot/tests/ui/select_chapter_test.gd`, `lobby_unlock_test.gd`, `boss_marker_test.gd` |
| M3 task file | M3/03 |
| Built from guesswork | layout and fonts, LT / RT paging (9 rows: exe moves 1), LB / RB SE, the "LB Difficulty" legend (not in the exe), unset High Score dashes (9: exe 8), Best Time minutes format, Difficulty label always shown |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| init | `0x82414380` | Hard unlocked flag `+0x70` = `0x822251e0(save, 6, 0, lobby)`; difficulty `+0x60` = min(game state `+0xfc4`, 1); lists `0x82415af8`; cursor = entry whose record id == game state `+0x4714`, else 0 (and `+0x4714` := first id); solo writes `+0xfc3` = that entry's chapter index at once; top = cursor (cursor - 1 when it is the last); widgets `0x824153b0`; per-chapter map pictures (record `+0x14`, marker shorts `+0x18` / `+0x1a`) `0x824760c0`; `ui_guid00` widget; markers `0x82415568`; pen; rows `0x82415780`; difficulty text; title `0x824159e0`; scrollbar (x 1043, y 432, length 480, 2 visible); pen `0x82415678` | `_enter(Mode.CHAPTERS)`, `_chapter_rows` | INFERRED (layout) |
| list build | `0x82415af8` | per difficulty 0 / 1 a list of (record id, chapter index) for every chapter record that `0x82225238(save, id, hard, lobby)` opens (online client: also id 1 always considered), sorted `0x82415d88`; empty list -> flag `+0x6f` (page leaves at once) | `chapter_rows`, `LevelRegistry.open_numbers` | FAITHFUL (rule in FACTS), sort not compared |
| widgets | `0x824153b0` | 18 widgets (table below) | `_draw_left` | INFERRED (positions by eye) |
| rows | `0x82415780(top)` | 2 rows: "Chapter N" (`"%s %1d %s"` with 16/289 "Chapter" + id + "", i.e. "Chapter 1 "), High Score, Best Time of the shown difficulty | `_draw_left` | INFERRED (formats differ, below) |
| pen + red copy | `0x82415678(row)` | pen (name x - 20, name y - 19); red copy on the cursor name | `MenuList._place_pen` | INFERRED |
| title | `0x824159e0` | right-page chapter title = record `+0xc`, garricob 1.8 x 2 centred, y 320 (350 when two lines), x 0 in its own frame (placement on the right page not read) | `_draw_left` (872, 192) | INFERRED |
| input | `0x82414908` | below | `_on_confirm`, `_on_back`, `_on_tab`, `_on_button` | INFERRED |
| draw | `0x82415010` | rows beyond the count hidden; "Difficulty" + value visible only when Hard is unlocked; page art; **chapter map at (1264, 400)** (f1 = 1.1: draw-packet value, not a scale) and the **boss marker = `ui_guid00` anim 0 "boss_bat" at (1264 + marker x, 400 + marker y), f1 = 1.2 (not a scale: own size)**; glyphs (2 more when Hard is unlocked); pen, scrollbar, markers | map / `boss_icon` | INFERRED (map point is CONFIRMED now) |
| 0x21 | `0x824163f8`, `0x824166e8`, `0x824168b8` | map + marker of the chapter in game state `+0xfc3` (online: lobby `+0xcc`), two `ui_guid00` widgets; A -> solo 0x28 param 1 (online: back to the lobby page, chapter = requested `+0x33`, notify), SE kind 4 + 6; B -> 0x20 param 1, SE kind 0 + 6 | none | NOT BUILT (caller unread: no request of 0x21 found in 0x20 or the solo lobby; likely online only) |

## Checklist
- [x] 1. Page and class: 0x20 and 0x21 classes and routines read; 0x21 purpose settled (map confirm), its caller unread (roadmap M3/14).
- [x] 2. Layout: read (below); built 2026-11-22 (MN-select-chapter-1: names x 373.33 bottoms 334.67 / 505.33, stats arrab 32 px, values right at 672, Difficulty only when Hard is unlocked, scrollbar (695.33, 288) 320 long, map top-left (842.67, 266.67) at x 2/3, boss bat own size x 2/3 (was 0.8, corrected 2026-11-27); text bottom = baseline; marker art stays triangles; right-page title placement still unread).
- [x] 3. Texts and fonts: unset High Score 8 dashes, Best Time `% 2d` minutes via `SoloLobby.format_best_chapter` (MN-select-chapter-2). **Open:** the shared `format_best` (Grimoire Time Left) keeps `%02d` until the Grimoire batch reads its own format.
- [x] 4. Cursor and input: top-row / bottom-row scroll rule (`MenuList.scroll_up_row` 0), LT / RT +-1, wrap only on a fresh press, start top = cursor (MN-select-chapter-3).
- [~] 5. Transitions and timings: A -> lobby (stores chapter + difficulty), B -> lobby built; 0x21 not built (caller unread).
- [x] 6. Sounds: LB / RB toggle plays kind 2 (SE_SYS_CURSOL) and no move SE (`MenuList.tab_se` = -1, `_on_tab` plays it); LT / RT kind 1 (INFERRED: not read).
- [x] 7. Data shown and source: list rule, High Score / Best Time per chapter and difficulty (save words `+0x1018 + (0xcb7 + 2 (id - 1) + d) x 4` / `(0xcf7 + ...)`), map picture and marker per record built; formats fixed (step 3).
- [~] 8. Actions, popups and sub-pages: A stores `+0xfc3` (chapter index), `+0xfc4` (difficulty), save byte `+0x36fc` (`SaveData.O_LAST_STAGE`) = record id (built); 0x21 not built.
- [~] 9. Online, co-op, DLC and trial variants: online host / client paths read (lobby `+0xc8` / `+0xcc` / `+0x32` / `+0xd0` fields, notify `0x8247d6c8(1, ..)`); online lobby build is M5.
- [~] 10. Glyphs and help bar: legend OK (436) / Back (596), bottom 675.33, 25 px built, the invented "Difficulty" legend removed; legend cells are real `ButtonPrompts` cells at text - (36, 24.67) INFERRED (M3/14); the LB / RB glyphs (drawn only when Hard is unlocked, positions not read) are omitted (roadmap M3/14); circles stay stand-ins.
- [x] 11. Docs: this file, FACTS.md lines 2026-11-22, MENU_REFERENCE dashes corrected.
- [x] 12. Render + test: `select_chapter_test` (MN-select-chapter-1..3, MN-select-chapter-4) + `lobby_unlock_test` (RT / LT now +-1, score dashes, chapter best time), `boss_marker_test` green; no render image taken.

## Exe data (CONFIRMED, 2026-11-22)
### Widgets (`0x824153b0`; ids `0x821d06c0`, style `0x821d0708`, x / y `0x828fbb58`, scale `0x828fbbe8`, align `0x821d0750`, tracking -100 for all; 1080p, y = text bottom)
| # | Text | style | 1080p x, y | scale | align | 720p |
|---|---|---|---|---|---|---|
| 0 | hint 0x10005d "Select the chapter you want to take on." | 0 | 960, 87 | 1.4 | centre | (640, 58) |
| 1 | "Select a Chapter" 0x100200 | 0 | 786, 254 | 1.4 | centre | (524, 169.33), 35.47 px |
| 2 | "Difficulty" 0x100106 (only when Hard is unlocked) | 1 arrab | 784, 323 | 1.5 | centre | (522.67, 215.33), 32 px |
| 3 | Normal 0x100068 / Hard 0x100067 (only when Hard is unlocked) | 1 | 784, 377 | 1.5 | centre | (522.67, 251.33) |
| 4 / 9 | row name "Chapter N " | 0 | 560, 502 / 758 | 1.4 | left | x 373.33, bottoms 334.67 / 505.33 (pitch 170.67), 35.47 px |
| 5 / 10 | "High Score" 0x1001e1 | 1 | 560, 572 / 828 | 1.5 | left | bottoms 381.33 / 552 |
| 6 / 11 | high score (`%d`, unset `--------` = 8 dashes) | 1 | 1008, same | 1.5 | right | right edge 672 |
| 7 / 12 | "Best Time" 0x1001e2 | 1 | 560, 620 / 876 | 1.5 | left | bottoms 413.33 / 584 |
| 8 / 13 | best time (`% 2d:%02d.%02d` from centiseconds: minutes space-padded to 2; unset (>= 600000) `--:--.--`) | 1 | 1008, same | 1.5 | right | right edge 672 |
| 14 | red cursor copy of the name | 0 | name (-1, -1) | 1.4 | left | colour (255, 0, 0) |
| 15 / 16 | OK 0x10011f / Back 0x100126 | 0 | 654 / 894, 1013 | 1.0 | left | (436, 675.33), (596, 675.33) |
| 17 | chapter title (record `+0xc`) | 2 garricob | 0 (own frame), 320 (+30 when two lines) | 1.8 x 2.0 | centre | |
Pen nib (name x - 20, name y - 19) = 720p (360, bottom - 12.67). Markers (`0x823db980(1)`): (769, 408) / (769, 908) = 720p (512.67, 272) / (512.67, 605.33). Scrollbar: x 1043, y 432, length 480 = 720p (695.33, 288), 320 long. Map picture top-left (1264, 400) = 720p (842.67, 266.67); boss bat = `ui_guid00` anim 0 at map + (record marker x, y) (1080p units, not scaled by the map parameter), f1 1.2 is not a scale (grimoire-top.md "Pictures"): own size, 720p scale 2/3.

### Input (`0x82414908`; pad ids LB 7, RB 8, LT 9, RT 10)
- Empty list: leave to 0x28 param 0 at once.
- Up (held + repeat): cursor - 1; when cursor <= top and top > 0, top - 1. At row 0 the wrap to the last (top = n - 2) only on a fresh press.
- Down: cursor + 1; when cursor >= top + 1, n > 2 and top < n - 2, top + 1. At the last row the wrap to 0 (top 0) only on a fresh press.
- LT (held + repeat): cursor - 1 (min 0) and top - 1 (min 0). RT: cursor + 1 (max n - 1) and top + 1 (max n - 2). The marker on that side pulses (0.5).
- LB or RB (repeat trigger): only when Hard is unlocked (`+0x70`): difficulty toggles, cursor 0, top 0, list and difficulty text rebuilt, SE kind 2; no move SE on that frame.
- Cursor change: SE kind 1, pen / red copy, map + title of the new chapter.
- A: pen check (`0x823dca50(-1)`), solo: `+0xfc3` = chapter index, `+0xfc4` = difficulty, save byte `+0x36fc` = record id, next page 0x28 param 1; SE kind 4, kind 6 when the check ends.
- B: next page 0x28 param 1 at once (nothing stored), SE kind 0 + 6.

## Fix list (BUILT 2026-11-22 by Sonnet: MN-select-chapter-1..4, `select_chapter_test`; values above)
- **MN-select-chapter-1 (layout):** CHAPTERS mode: rows pitch 170.67: name x 373.33 bottom 334.67 / 505.33, mlscv 35.47 px (tracking -2.4); "High Score" / "Best Time" arrab 32 px at x 373.33, bottoms 381.33 / 413.33 (+170.67), values right-aligned at 672; red copy (-0.67, -0.67); pen nib (360, name bottom - 12.67); "Select a Chapter" centred (524, 169.33) 35.47 px; "Difficulty" + value centred at x 522.67, bottoms 215.33 / 251.33, arrab 32 px, **shown only when Hard is unlocked** (drop the red hard label); markers at (512.67, 272) / (512.67, 605.33); bone scrollbar (695.33, 288) length 320; legend OK (436, 675.33), Back (596, 675.33), no "Difficulty" legend text (the exe draws only LB / RB glyphs, and only when Hard is unlocked; their position is not read: omit them, roadmap M3/14 line); map picture top-left (842.67, 266.67); boss bat at map + marker x 2/3, scale 0.8. Test `godot/tests/ui/select_chapter_test.gd`.
- **MN-select-chapter-2 (formats):** `format_score`: unset = "--------" (8 dashes); `format_best`: `"%2d:%02d.%02d"` (minutes space-padded, e.g. " 5:03.21"), unset "--:--.--"; row label "Chapter %d" (the exe's trailing space is invisible). Fix `MENU_REFERENCE.md` (done 2026-11-22) and every other user of these helpers (the Grimoire Time Left (`grimoire.gd:596`) calls `format_best`: check its own exe format in the Grimoire batch before sharing; update `lobby_unlock_test.gd` lines 95 / 96). Test: format_score(-1), format_best(30321), format_best(600000).
- **MN-select-chapter-3 (input):** scroll rule (up keeps the cursor on the top row, down on the bottom row while scrolling), wrap only on a fresh press, LT / RT = cursor and top +-1 (not 9), LB / RB toggle plays SE kind 2 (`SE_SYS_CURSOL`) with no move SE, cursor 0 / top 0 after the toggle (built). Test: n = 6, RT from 0 -> cursor 1 top 1; held down at the end stays; LB SE log.
- **MN-select-chapter-4 (test):** `select_chapter_test.gd` for MN-select-chapter-1..3; keep `boss_marker_test.gd` and change its INFERRED note (the draw point is now CONFIRMED, `0x82415010`).

- **Widget table switch-over (2026-12-04):** `SoloLobby` CHAPTERS mode reads `select_chapter` (title, Difficulty, names 4 / 9, High Score / Best Time rows, legend 15 / 16; widget 17 x is the page code's own frame). Look unchanged (render compared).
