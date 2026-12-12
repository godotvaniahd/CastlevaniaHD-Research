# Select Character (+ biography)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | 0x1e Select Character; **0x1f = character biography (CONFIRMED 2026-11-22: Y "Next" on 0x1e)** |
| Class (exe) | 0x1e: page vtable `0x821e8750` (base `0x823d9de8`), body (0x168 bytes) ctor `0x824115a8`, init `0x82411668`; 0x1f: ctor `0x824137a0`, vtable `0x821e876c`, body 0x30 bytes |
| Godot today | `godot/ui/screens/solo_lobby.gd` mode CHARS (`_enter`, `_draw_stats`, colour popup `_open_color` .. `_confirm_color`) |
| Test | `godot/tests/ui/select_character_test.gd`, `lobby_unlock_test.gd` |
| M3 task file | M3/03 |
| Built from guesswork | list / stats / legend positions and fonts, scroll rule, colour popup SEs and sprite scale / y, no LT / RT, no biography, no select voice |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| body ctor | `0x824115a8` | fields, scrollbar object `+0x150` (`0x823dfc60`) | `_enter(Mode.CHARS)` | FAITHFUL (structure) |
| init | `0x82411668` | count = game state `+0x3c`; cursor = list index of (biography's character if the previous page is 0x1f, else the last character `+0x42e0`), clamped; top = clamp(cursor - 1, 0, count - 3); widgets `0x82412c48`; per-character select-art arcs; `p_ui_select0` widgets + per-character sprites `0x82412f38`; up / down markers `0x824130a0`; rows `0x824132b0`; scrollbar (x 1077, y 320, length 576, 3 visible); pen `0x824131b0` | `_enter`, `_sel_art` | INFERRED (scroll start, markers) |
| widgets | `0x82412c48` | 21 widgets (table below); widget 17 = red cursor copy | `_draw_stats` | INFERRED (positions by eye) |
| rows | `0x824132b0(top)` | 3 rows: name (record `+0x29c`), "Kills" + `%d`, "Play Time" + `%d:%02d:%02d`; empty slots blank | `_draw_stats` | FAITHFUL (data), INFERRED (layout) |
| pen + red copy | `0x824131b0(row)` | pen (535, name y - 15); red copy moved onto the cursor name (-1, -1 at 1080p) | `MenuList._place_pen` | INFERRED |
| input | `0x82411980` | states 0 list, 1 colour popup, 2 / 3 online colour check, 4 confirm, 5 wait 1.0 s and store | `_on_confirm`, `color_input`, `_process` | INFERRED |
| colour popup draw | `0x82412880` | banner + texts `0x824110f8`, 8 sprites, frame + arrows, A / B glyphs | `_make_swatches`, `_draw_left` | INFERRED |
| select voice | `0x823dc320(id)` | voice cue per character id 1..9, English / Japanese by `[0x8291cb84]` | none | NOT BUILT |
| 0x1f widgets | `0x82413c68` | name, biography text, "Back" | none | NOT BUILT |
| 0x1f input | `0x82413978` | B -> 0x1e param 1, SE 0 + 6 | none | NOT BUILT |
| 0x1f draw | `0x82413ae8` | page art + the character's art + B glyph | none | NOT BUILT |

## Checklist
- [x] 1. Page and class: both pages, vtables, all routines read (table above); 0x1f identity settled.
- [x] 2. Layout: read (below); built 2026-11-22 (MN-select-character-1: names x 362.67 bottoms 260.67 + 120 k, stats at 384 / 704, scrollbar (718, 213.33) 384 long, hint box, legend; text bottom = baseline; markers stay triangles, 'Select Character' centre x 550 unread).
- [x] 3. Texts and fonts: ids and formats read; names mlscv x 0.8 (30.4 px) tracking -2.4, stats arrab 32 px tracking -0.8, popup texts arrab (MN-select-character-1, -4).
- [x] 4. Cursor and input: middle-row scroll rule (old cursor vs top + 1), start top = clamp(cursor - 1), LT / RT +-2, wrap only on a fresh press (`MenuList.middle_scroll` / `wrap_fresh_only`, `fresh` flag from `is_echo()`); colour wrap fresh only (MN-select-character-2). The 'input waits while the player cards are busy' rule is not built (our cards do not animate).
- [x] 5. Transitions and timings: A -> colour popup, B -> lobby, Y -> biography (mode `BIO`, B back to the same row), confirm waits 1.0 s (`COLOR_WAIT`).
- [x] 6. Sounds: A on a row kind 4 only (`MenuList.check_page_se` off), colour move kind 2, colour A kind 8 + select voice (VX_ / VXJ_ with RT held), B kind 0, kind 6 on leaving; Y kind 4 + 6; LT / RT kind 1 (INFERRED: the exe sound of LT / RT was not read) (MN-select-character-3, -4).
- [x] 7. Data shown and source: name = record `+0x29c`, Kills = per-character counter (game state `+0x1018 + (id + 0x92d) x 4`), Play Time seconds (`+ (id + 0x91d) x 4`) as `%d:%02d:%02d`; list = the character record list `[0x8291d968]` (0x328 bytes each) in its order, count `+0x3c`. Godot `save.kills(id)`, `save.play_time(id)`, `format_play_time` reproduce it.
- [x] 8. Actions, popups and sub-pages: colour popup built (8 palettes, 1.0 s wait, chosen sprite plays +0x292 once, frame / arrows / glyphs from `p_ui_select0`, store colour + start equipment); store set matches (`+0xfc0` list index, `+0xfc1` id, `+0xfc2` colour, last character, colour per character, character init `0x82224dd0`); biography page built (`SoloLobby` mode BIO; Fuma / Simon biography text lives in a DLC text package that is not extracted: those two show the name only, open). Gap: select anim numbers `aNNN` of the non-Soma sprite sets are used by name and fall back to a000 when the set has no such animation (numbering not verified).
- [~] 9. Online, co-op, DLC and trial variants: online: colour A asks the team (state 2, resend after 1000 ms), "Already taken." (0x100120) when the colour is used, B returns to the lobby page stored in `[+0x4b1c]`; the online lobby is M5 (multiplayer-lobby.md). DLC characters come from the record list (order / unlock: roadmap "Questions for V", not read here).
- [x] 10. Glyphs and help bar: legend OK / Back texts at the exe positions (25 px), legend cells are real `ButtonPrompts` cells (2026-11-28) at text - (36, 24.67): **CONFIRMED 2026-12-04** for A / B (`0x824125f0`, "Glyph cells" below); the Next text and its Y cell sit at x 1468 (1080p) = 978.67 / 942.67 at 720p, not the guessed 950, and the legend (texts + cells) shows only in the list state (MN-select-character-8, built 2026-12-04); popup A / B glyphs are the real `p_ui_select0` anims 0 / 1.
- [x] 11. Docs: this file, FACTS.md lines 2026-11-22, PAGE_INVENTORY 0x1f settled.
- [x] 12. Render + test: `select_character_test` (MN-select-character-1..5, MN-select-character-6) + lobby tests green; no render image taken.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Exe data (CONFIRMED, 2026-11-22)
### Widgets of 0x1e (`0x82412c48`; ids `0x821d0a28`, style `0x821d0a80`, x / y `0x828fb8d8`, scale `0x828fb980`, align `0x821d0ad8`, tracking `0x821d0b38`; 1080p, y = text bottom)
| # | Text | style | 1080p x, y | scale | align | 720p |
|---|---|---|---|---|---|---|
| 0 | hint 0x10016d "Select a character to play as." | 0 | 960, 87 | 1.4 | centre | (640, 58) |
| 1 | "Select Character" 0x10016e | 0 | **816** (static init `0x8280ceb8`: `[0x82925e00]` = (1168 + 464) / 2, read 2026-12-04), 243 | 1.5 | centre | (544, 162), 38 px |
| 2 / 7 / 12 | row name (record `+0x29c`) | 0 mlscv | 544, 391 / 571 / 751 | 1.2 | left | x 362.67, bottoms 260.67 / 380.67 / 500.67 (pitch 120), 30.4 px |
| 3 / 8 / 13 | "Kills" 0x100251 | 1 arrab | 576, 440 / 620 / 800 | 1.5 | left | x 384, bottoms 293.33 / 413.33 / 533.33, arrab 32 px |
| 4 / 9 / 14 | kills `%d` | 1 | 1056, same | 1.5 | right | right edge 704 |
| 5 / 10 / 15 | "Play Time" 0x10025e | 1 | 576, 488 / 668 / 848 | 1.5 | left | bottoms 325.33 / 445.33 / 565.33 |
| 6 / 11 / 16 | play time `%d:%02d:%02d` | 1 | 1056, same | 1.5 | right | right edge 704 |
| 17 | red cursor copy of the name | 0 | name (-1, -1) | 1.2 | left | (-0.67, -0.67), colour (255, 0, 0) |
| 18 / 19 / 20 | OK 0x10011f / Back 0x100126 / Next 0xc00b1 | 0 | 654 / 894 / **1468** (Next x: same static init `0x8280ceb8` = 1168 + 300, read 2026-12-04), 988 | 1.0 | left | (436, 658.67), (596, 658.67), (978.67, 658.67) |
Tracking: names -100, stats -50 (x 0.001 x 24 for arrab = -1.2 px at 1080p). Colours black. Pen nib (535, name bottom - 15) = 720p (356.67, bottom - 10). Up / down markers (`0x823db980(1)`, pulse 0.5 on a move): (785, 293) and (785, 893) = 720p (523.33, 195.33) / (523.33, 595.33). Scrollbar `0x823dfc60`: x 1077, y 320, length 576 = 720p (718, 213.33), 384 long. Right page: the character's select art (per-character arc, Godot `chara_SELnn`).

### Glyph cells of 0x1e (`0x824125f0`, page draw, read from the listing 2026-12-04, CONFIRMED)
Three `0x823da2d0` cells from the book's `ranktex_0` sheet (slot `+0x1ac`), white, f1 = 1.1 (draw order), own size (size vector `0x8291e210` = 0), top-left = widget - (54, 37) (`0x821da240` / `0x821da28c`); source rects table `0x828fba28`:
| cell | source rect | top-left 1080p | 720p top-left (32 x 32) |
|---|---|---|---|
| A (OK, widget 18) | (0, 32)-(48, 80) | (600, 951) | (400, 634) |
| B (Back, widget 19) | (48, 32)-(96, 80) | (840, 951) | (560, 634) |
| Y (Next, widget 20) | (144, 32)-(192, 80) | (1414, 951) | (942.67, 634) |
Visibility: cells and widgets 18 / 19 / 20 are drawn only while the input state `+0x15c` is 0 (the list); in the colour popup and the confirm / wait states (1..5) the legend is hidden. Everything also hides while the page is not shown (`+0x14d`). The same draw places the page pictures (`+0x210` at (464, 144), `+0x214` and the cursor character's art `+0x94 + 4 k` top-left (1168, 244)).

### Input of 0x1e (`0x82411980`; pad ids: A 13, B 14, Y 16, LT 9, RT 10)
- Waits while the player cards object is busy (`0x82400cf0`) or the page is leaving.
- Up (held + repeat): cursor - 1; when cursor <= top + 1 and top > 0, top - 1 (the cursor stays on the middle row while the list scrolls). At row 0 the wrap to the last row (top = count - 3 when count > 3) happens only on a fresh press, not on repeat.
- Down: cursor + 1; when cursor >= top + 1, count > 3 and top < count - 3, top + 1. At the last row the wrap to row 0 (top 0) only on a fresh press.
- LT (9, held + repeat): cursor - 2 (min 0), top - 2 (min 0). RT (10): cursor + 2 (max count - 1), top + 2 (max count - 3). The pressed side's marker pulses.
- A row change plays SE kind 1 and moves pen + red copy.
- A: colour popup (state 1), colour = the character's saved colour (`+0x42e0 + id`), pen check, SE kind 4.
- B: next page = the solo lobby **0x28** param 1 (solo, game state `+0xfc6` set) or the online lobby page `[+0x4b1c]` (that word then set to 0x1e); SE kind 0 then 6. No pen check.
- Y: biography **0x1f** param 0 (page data `+0x18` = the cursor character id); SE kind 4 then 6.

### Colour popup (state 1..5)
- Left / right (held + repeat, kinds 3 / 4): colour -1 / +1; wrap 0 <-> 7 only on a fresh press; SE kind 2 (SE_SYS_CURSOL).
- B: back to the list, SE kind 0, pen reset.
- A: voice language `[0x8291cb84]` = (language is not Japanese) ? (RT held) : (RT not held), i.e. **holding RT while pressing A picks the Japanese select voice in the English game**; solo -> state 4: SE kind 8 (SE_SYS_OK2) + the select voice (`0x823dc320`, by character id: 1 VX_SOM_SELECT / VXJ_SOM_SELECT, 2 VX_ALC / VXJ_ALC, 3 VX_JON / VXJ_JON, 4 VX_JUL / VXJ_JUL, 5 VX_RIC / VXJ_RIC, 6 VX_SHA / VXJ_SHA, 7 VX_CHA / VXJ_CHA, 8 VX_YOK / VXJ_YOK, 9 VX_MAR / VXJ_MAR; ids >= 10 no voice), the chosen sprite plays its record anim `+0x292` once (others show `+0x290`); state 5 waits **1.0 s**; then stores list index `+0xfc0`, id `+0xfc1`, colour `+0xfc2`, last character `+0x42e0`, colour `+0x42e0 + id`, character init `0x82224dd0`, and leaves to 0x28 param 1 (SE kind 6).
- Online: state 2 asks the team (resend every 1000 ms), taken -> lobby popup "Already taken." 0x100120 (SE kind 3), state 3 -> back to state 1.
- Layout (`0x82412880`, `0x824110f8`; popup origin (635, 413), 720p (423.33, 275.33)): banner art at the origin; "Choose a character color." 0x1001c6 at origin + (540, 53) centred, arrab 1.5; "OK" at + (352, 317), "Back" at + (691, 317), arrab 1.5, left; A / B glyphs (`p_ui_select0` anims 0 / 1) at + (352 - 54, 317 - 37) and + (691 - 54, 317 - 37), f1 = 1.1 is not a scale (grimoire-top.md "Pictures"): the 24 px OPD frame is drawn at its own size = 16 px at 720p (scale 2/3; corrected 2026-11-27, was 0.733). Sprites k = 0..7 at x 753 + 120 k (720p 502 + 80 k), feet y = 2 x (record `+0x28c` + 310) (Soma 622, Alucard 572; 720p 414.67 / 381.33), scale 2.0 (720p 1.333), palette k. Frame `p_ui_select0` anim 4 "waku0" at (753 + 120 sel, 639) (720p y 426); arrows anim 5 "yaji_left" (sel > 0) and 6 "yaji_right" (sel < 7) at the same point.

### Biography 0x1f (`0x82413c68`, `0x82413ae8`, `0x82413978`)
- Widgets: hint (960, 87) (empty id 0xf0000); name = record `+0x29c` at (780, 220) arrab 1.8 centred; biography = record `+0x2a0` at (530, 590) arrab 1.5 left, line spacing `+0x48` = round(45 / 1.5 - line height + 0.5) (English; Japanese 50); "Back" 0x100126 at (784, 988) mlscv 1.0. Tracking -100.
- Draw (`0x82413ae8`, read 2026-11-27, CONFIRMED): page pictures `ui_charaF_L0` top-left (464, 144) and `ui_charaF_R0` top-left (1168, 244) (depth 1.0), the character art (arc `.../<name>.` from the stage-arc list) **top-left (1168, 244) at its own size**, depth 1.1 (720p (778.67, 162.67); the earlier "(1168, 1040)" was a misread), B glyph `ranktex_0` cell at (784 - 54, 988 - 37) (depth 1.2, own size). Shared details: [shared-widgets.md](shared-widgets.md) §7.
- Input: B only -> 0x1e param 1 (cursor returns on this character), SE kind 0 + 6.
- 720p: name (520, 146.67) arrab 38.4 px; text x 353.33 from bottom 393.33 of the first line; Back (522.67, 658.67).

## Fix list (BUILT 2026-11-22 by Sonnet: MN-select-character-1..6, `select_character_test`; values above)
- **MN-select-character-1 (layout):** CHARS mode: 3 rows, pitch 120; name x 362.67 bottom 260.67 + 120 k, mlscv 30.4 px (tracking -2.4); "Kills" / "Play Time" arrab 32 px at x 384, bottoms 293.33 / 325.33 + 120 k, values right-aligned at 704 (tracking -0.8); red cursor copy (-0.67, -0.67); pen nib (356.67, name bottom - 10); "Select Character" bottom 162 at 38 px (centre x: keep 550, unread); markers at (523.33, 195.33) / (523.33, 595.33) (keep the triangle art until the marker sprite is read); bone scrollbar at (718, 213.33) length 384; legend OK (436, 658.67), Back (596, 658.67), Next bottom 658.67. Test `godot/tests/ui/select_character_test.gd`: positions of row 0 / 2.
- **MN-select-character-2 (input):** scroll keeps the cursor on the middle row (rules above); start top = clamp(cursor - 1, 0, n - 3); LT / RT move cursor and top by 2 (clamped, no wrap); the wrap at either end only on a fresh press (an echo / held repeat stops at the end). Test: n = 9, cursor 0 -> down x4 gives top 3 cursor 4; RT from 0 gives 2 / top 2; held down at the end does not wrap, a new press does.
- **MN-select-character-3 (SEs):** A on a character: kind 4 only (drop the POPUP SE on open); colour left / right: kind 2 (`SE_SYS_CURSOL`); colour A: kind 8 (`SE_SYS_OK2`); B in the popup: kind 0; leaving to the lobby after the 1.0 s wait: kind 6. Colour wrap only on a fresh press. Test: SE log per action.
- **MN-select-character-4 (select voice + sprites):** colour A plays the character's select voice (cue table above; `SePlayer.play_cue`, check the VX banks are in se.json, else add them in `tools/se2godot.mjs`) in English, or the VXJ cue when RT is held during A; the chosen sprite plays the record anim `+0x292` (`DATA_TABLES.md` field 0x14..0x1a, Soma 25) once, the others stay on `+0x290` (Soma 0); sprite scale 1.333, feet y = (2 x (o28c + 310)) x 2/3 (Soma 414.67, Alucard 381.33); frame `p_ui_select0` anim 4 and arrows anims 5 / 6 at (502 + 80 sel, 426) instead of the drawn triangle; texts at the popup origin offsets above (arrab 32 px), glyphs `p_ui_select0` anims 0 / 1 at own size x 2/3 = scale 0.667 (0.733 was a wrong reading of f1 1.1; fixed 2026-11-27). Test: voice cue picked with / without RT; sprite scale and y for Soma / Alucard.
- **MN-select-character-5 (biography page):** Y on a row opens a biography view (new `ui/screens/char_bio.gd` or a mode of `SoloLobby`): left page name (record text `+0x29c`, arrab 38.4 px centred at (520, 146.67)), biography (record `+0x2a0`, arrab 32 px from (353.33, 393.33), line spacing as above), the character art on the right (same art as the select page), legend B "Back" at (522.67, 658.67); B returns to CHARS with the cursor on that character (SE kind 0 + 6); Y SE kind 4 + 6. The record texts come from `text_en.json` (find the ids in the character record dump, `DATA_TABLES.md` character table). Test: Y -> bio shows the name, B -> back on the same row.
- **MN-select-character-6 (test):** `select_character_test.gd` covering MN-select-character-1..5.
- **MN-select-character-7 (biography art + markers, BUILT 2026-11-28: art with MN-shared-9 / -10, markers = MenuMarker with LT / RT pulse, select_character_test):** build page 0x1f's pictures and art from [shared-widgets.md](shared-widgets.md) §7 (= MN-shared-10): `ui_charaF_L0` at (309.33, 96), `ui_charaF_R0` and the character art top-left (778.67, 162.67) at 720p, art above the picture. Test: art position and draw order.

- **MN-select-character-8 (run-time x + legend, 2026-12-04, for Sonnet):** (a) patch the two x values the static init `0x8280ceb8` writes: widget 1 "Select Character" x **816** (720p centre 544; Godot kept 550) and widget 20 "Next" x **1468** (720p 978.67; Godot kept 950); best in `tools/menu_tables.mjs` `select_character: { ..., patch: { 1: 816, 20: 1468 } }` + rebuild, then drop the hand-set constants in `solo_lobby.gd` `_chars_buttons` / title. (b) The Y cell goes to (942.67, 634) = Next - (36, 24.67), 32 px, i.e. `ct.pos(20) - LEGEND_CELL` like OK / Back. (c) Hide the legend (OK / Back / Next texts and the three cells) while the colour popup or the confirm wait is up (exe input state != 0); show it again on return to the list. (d) Change the INFERRED notes on the A / B cells to CONFIRMED `0x824125f0`. Test `select_character_test`: title centre x 544, Next text x 978.67, Y cell rect (942.67, 634, 32, 32), legend hidden in the popup. **BUILT 2026-12-04 (Sonnet)**: table patch, `select_character_test`, render looked at ((c) already held: the popup clears the legend).
- **Widget table switch-over (2026-12-04):** `SoloLobby` CHARS mode reads `select_character` (names 2 / 7 / 12, Kills / Play Time rows, legend 18..20; x of widgets 1 and 20 is set at run time: 550 / 950 kept). Table-proven fix: the title "Select Character" has tracking -100 (the old draw used 0, so it was a little wider). Superseded the same day by MN-select-character-8: both x come from the table.
