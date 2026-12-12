# Pause menu + phrase wheel
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (`0x821db770`).

| Field | Value |
|---|---|
| Page id(s) | none: two stage-owned task classes, not pages |
| Pause class (exe) | ctor `0x825ab0b0` (alloc 0x8c, base `0x825a83c8`), vtable `0x821f4470` (dtor `0x825ab1d8`, update `0x825ab338`, draw `0x825ab540`); created once by the stage loader `0x82592b18` (handle in stage task `+0xb8`) |
| Phrase wheel class (exe) | one per player, created in the player init `0x82445d78` (vtable `0x821f44e0`, handle player `+0xba4`); update `0x825ad908`, input `0x825ad218`, send / close `0x825ad338`, draw `0x825acb70`, card text `0x825ad490`; opened by the player update `0x8244f2d8`; receiver (bubble + voice) `0x82461410` |
| Godot today | `godot/ui/menus/pause_menu.gd` (`PauseMenu`), `stage_menu.gd` (`StageMenu`), `godot/ui/hud/phrase_wheel.gd` (`PhraseWheel`), `phrase_bubble.gd` |
| Test | `godot/tests/ui/pause_menu_test.gd`, `godot/tests/ui/pause_phrases_test.gd` |
| M3 task file | M3/04 |
| Built from guesswork | none left (read 2026-12-04: selected-text colour (255, 0, 0, 255) = as built; ornament + pointer gate = fully open, MN-pause-6; legend garricob size, MN-pause-7) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x825ab0b0` | rows `+0x7c` = 6, online-list byte `+0x80` = 0, mode F byte `+0x88` (`0x8243f6d0`), pen anim `+0x84` = 4; text widgets `0x825ac4c0`, three `p_ui_menu0` sprites `0x825ac890`, glyph texture `data/menu/ranktex_0.dds` (`0x824760c0`) | `PauseMenu._ready` | INFERRED (look) |
| texts | `0x825ac4c0` | 6 white rows (table `0x82103864`; trial: "Download Content" -> "Unlock Full Game" 0x100112), 6 red copies (alpha 0 except the cursor row), legend "OK" / "Back" (`0x82103884` = 0xb0004 / 0xb0005, font style 2); all scale 0.8 (`0x821dff1c`) | `set_rows`, `_draw_legend` | INFERRED (fonts / sizes) |
| update | `0x825ab338` | state switch `+0xc` (listing; the decompile drops the jump table): 0 / 1 load, **2 closed** (Start -> open, not during a replay: save `+0xfc8`), **3 open** (input `0x825ab6a8`), **4 open / close slide** (`0x825abb20`), **5 sub-menu slide** (`0x825abbe0`), **6 sub-menu open** (waits while the book menu byte `[[0x8291d954]]+0x394` is 4..6, then state 5 re-opens), **7 popup** (`0x825ab918`) | `StageMenu._unhandled_input`, `PauseMenu` | INFERRED (no slide, no sub-menu) |
| open | `0x825ac310` | solo: local player exists and its menu mode `+0x94c` == 0 -> mode 1 (`0x82448160`), film recorder note `0x82476b60(0, 1)`; state 4 opening, SE kind 7 | `StageMenu.open_pause` | FAITHFUL (no slide) |
| close | `0x825ac420` | menu mode 0 at once, recorder note `(0, 0)`, state 4 closing, SE kind 0 | `PauseMenu.close` | INFERRED (no SE, no slide) |
| cursor | `0x825aca38` | up (pad 1 / stick 0x11) / down (2 / 0x12), held + repeat (`0x824452a0`), wraps, SE kind 1; pen anim rule (below) | `MenuList` | INFERRED (pen anim) |
| input | `0x825ab6a8` | closes itself when the stage leaves the play phase (stage flags `[0x8291d9c8]+8` bit 0x40, set by the stage task `0x82479998` state 10); A per row; B or Start -> close | `PauseMenu._on_confirm` | INFERRED (rows 1..4, Start) |
| popup | `0x825ab918` | system message box `0x822290b8`: row 5 "Any unsaved data will be lost.\nAre you sure?" (Yes / No); rows 3 / 4 "You must sign in to Xbox LIVE\nto choose this mode." (OK); Yes on row 5 -> stage `+0x98` = 1 (result -3); every other answer -> state 3 | `MenuPopup.ask`, `exit_game` | FAITHFUL (row 5); rows 3 / 4 NOT BUILT |
| draw | `0x825ab540`, `0x825abca0`, `0x825abe70`, `0x825ac0f8` | dark panel, corners, pen, texts, legend glyphs (below) | `_ready` / `_draw_legend` | INFERRED |
| wheel open | `0x8244f2d8` | player menu mode < 1, local player (`+0x930` == 1), wheel closed (vt+0x18), the "Display phrases" button pressed (save `+0x1020` -> button table `0x821d4740` = A B X Y LB RB LT RT Back): request `+0x4c`, saves the player handle `+0x44` and the old menu mode `+0x48`, mode = max(mode, 1); SE 0xe0 `SE_SYS_POPUP` once the stage has started (stage flags bit 0x1000) | `StageMenu.open_phrases` | FAITHFUL (open), SE kind 7 ok |
| wheel update | `0x825ad908` | clock `+0x40` (< 0 = closed): open request -> clock 0, index 4, corner anims 0 / 2; open: clock += dt (max 0.5), input every frame; after a send the corners play anims 1 / 3 and the wheel closes when they end (`+0x4e`), after a close at once (clock -1) | `PhraseWheel` | INFERRED |
| wheel input | `0x825ad218` | index = **held direction**: 4 + (up -3 / down +3) + (left -1 / right +1), up over down, left over right; A -> send, B or the phrase button -> close | `PhraseWheel.move` | INFERRED (nearest-plate navigation) |
| wheel send / close | `0x825ad338` | send (index 0..8): net message 0x11 {index, `0x82441b00()`} when not recording a film (save `+0xfc6`), event 0x113 (player handle, index) `0x825becc0`; both: menu mode restored to the saved value | `PhraseWheel.handle`, `StageMenu.say` | INFERRED (SEs) |
| wheel draw | `0x825acb70`, `0x825ad490` | panel, corners, 9 cards + texts, centre ornament, direction pointer (below) | `_draw_wheel` | INFERRED |
| receiver | `0x82461410` | text into the player's bubble object `+0xb9c` (3-line ring, each line 2.2 s `0x821dfc28`), voice `0x82453960(player, id)` | `PhraseBubble.show_for`, `SePlayer.play_cue` | FAITHFUL (voice), INFERRED (bubble look, one line) |

## Checklist
- [x] 1. Page and class: both classes, every routine and the state switch read (table above).
- [~] 2. Layout: pause panel / corners / rows / pen / legend and the wheel panel / corners / cards / ornament / pointer built at the exe values (MN-pause-1, -4). Read 2026-12-04: the ornament **and** the pointer are drawn only while the wheel is fully open (task vt+0x10 `0x825ada20` = clock >= 0.5 s); Godot draws both always (MN-pause-6); the selected card text is (255, 0, 0, 255) as built.
- [~] 3. Texts and fonts: rows mlscv 20.27 px white + red copy (-0.67, -0.67) on the cursor row only, wheel texts mlscv 30.4 px black in the exe slot order (MN-pause-1, -4). Legend: garricob at scale 0.8 of its **native 26 px** cell = 13.87 px at 720p; Godot draws it at 20.27 px (38-based, read 2026-12-04: MN-pause-7).
- [x] 4. Cursor and input: wrap + move SE, pen anim 4 / 5 / 6, Start or B closes, input only when fully open, closes itself when the stage result is set; wheel index = held direction (MN-pause-2, -4). Keyboard: Enter is both Start and menu OK, so on the keyboard the list takes it first (pad Start closes).
- [~] 5. Transitions and timings: pause slide p at 12 / s (5 frames at 60 fps), wheel 0.5 s ease-out and the 15-tick corner flicker built; the Help & Options slide (24 / s) to the in-stage book and back is built (2026-11-28); Leaderboards has no page (signed out).
- [~] 6. Sounds: open kind 7, move kind 1, close kind 0 (Resume / B / Start), Achievements kind 3, Leaderboards none, Download Content kind 3, wheel none but the open SE (MN-pause-2..4). Help & Options kind 4 (2026-11-28).
- [x] 7. Data shown and source: phrase texts + voice ids in exe index order (`0x82103814`, `0x82461410`), Soma cue `VX_SOM_CHAT_nn` = id - 0x61 (CONFIRMED, dllSoma `0x83092b48`; the host inserts the slot, same wave).
- [~] 8. Actions, popups and sub-pages: Resume, Exit Game (box, result -3), Achievements (kind 3), Leaderboards / Download Content (sign-in box) built; Help & Options opens the in-stage book on page 0x34 (`HelpOptions`, 2026-11-28).
- [~] 9. Online, co-op, DLC and trial variants: read: the 2-row online list (`0x8210387c` Resume Game / Exit Game, Exit -> "Return to the title screen?") is dead code (`+0x80` is written only by the ctor, 0); mode F keeps the pen anim at 4; wheel net message 0x11 and receiver event 0x113 (M5); trial and film recorder paths noted (cut). Nothing to build now.
- [x] 10. Glyphs and help bar: legend glyphs are the `ranktex_0` cells A / B drawn 32 x 32 at the exe points, scaling with p (MN-pause-1).
- [x] 11. Docs: this file; FACTS.md lines 2026-11-22; MENU_REFERENCE "Godot pause menu and phrase wheel" corrected.
- [x] 12. Render + test: `pause_menu_test` (MN-pause-1..3), `pause_phrases_test` (MN-pause-4); no render image taken.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Exe data: pause (CONFIRMED 2026-11-22)
### Open / close (`0x825abb20`, `0x825abbe0`)
- Progress p = `+0x6c`: opening p += 12 dt to 1 (`0x821bf80c`, 1/12 s = 0.0833 s) -> state 3; closing p -= 12 dt to 0 -> state 2. Help & Options / Leaderboards: p -= 24 dt (`0x821cba90`, 1/24 s) -> state 6 (book menu open), then p += 24 dt back to state 3.
- Input only in state 3. Closing resets the menu mode at its first frame (input returns to the player while the panel still shrinks).

### Layout (all positions follow p; 1080p -> 720p)
| Element | Exe (1080p) | 720p at p = 1 |
|---|---|---|
| panel | rect (576, 540 + 224 p) - (1344, 540 - 224 p), colour 0x000000c0 (black, alpha 192), depth 2000, layer 7 (`0x8223cfe8`) | (384, 210.67) - (896, 509.33), 512 x 298.67 |
| top-left corner | `p_ui_menu0` anim 0 "left_up_0" at (576, 540 - 224 p), alpha `+0x2c` = p, depth 2100 | (384, 210.67) |
| bottom-right corner | `p_ui_menu0` anim 2 "right_down_0" at (1344, 540 + 224 p) | (896, 509.33) |
| rows r = 0..5 (white) | x 640, y = (3 r - 8) x 16 x p + 540 (= 412 + 48 r), style 0 mlscv, scale 0.8, colour (255, 255, 255, 255) | x 426.67, y 274.67 + 32 r (38 x 0.8 = 30.4 px at 1080p -> 20.27 px) |
| red copy | (x - 1, y - 1), colour (255, 0, 0, 255) on the cursor row, alpha 0 on the others | (-0.67, -0.67) |
| pen | `p_ui_menu0` anim `+0x84` at x 640, y = (3 r - 9) x 16 x p + 540 (= 396 + 48 r), only while 224 p > 32 | x 426.67, y 264 + 32 r (frame origin is its right end: ox -112, oy -63) |
| glyph A / B | `ranktex_0.dds` quads 48 x (48 p): centre x 760 / 1016, y 704 ± 24 p (y centre = 164 p + 540); UV A (0, 32) - (48, 80), B (48, 32) - (96, 80) of 256 x 384 | centres (506.67, 469.33) / (677.33, 469.33), 32 x 32 |
| "OK" / "Back" | x 784 / 1040, y = 176 p + 540, style 2 garricob, scale 0.8, white; glyph size = garricob's native 26 px cell x 0.8 = 20.8 px (2026-12-04, see Select a Chapter / FACTS "garricob") | (522.67, 477.33) / (693.33, 477.33), 13.87 px |
Online-list values (dead code, for reference): rows y = (3 r - 2) x 28 p + 540, x + 48.

### Cursor and pen (`0x825aca38`)
- Pen anim: 4 `pen1` on rows 0..1, 5 `pen2` on rows 2..5 (switched only when the cursor crosses between the two groups); 6 `pen3` once any of rows 2..5 has been chosen (`+0x89`, set by those rows; it marks the film recording as broken via `0x824768e8`); mode F (online co-op) never changes it from 4. Each anim = two frames, 8 ticks each.

### Rows (`0x825ab6a8`, A)
| Row | Text | A does |
|---|---|---|
| 0 | Resume Game 0x10024d | close (SE kind 0) |
| 1 | Help & Options 0x100111 | SE kind 4; book menu request `0x82419dc0(4)` = page **0x34** (card mode 2) + state `0x82419f88(8)`; panel slides away (state 5 -> 6), re-opens when the book closes |
| 2 | Achievements 0x100116 | signed in and pad valid (`save+4` != 0xfe, `save+0x42` == 0): SE 4 + system achievements UI; else **SE kind 3**, nothing else |
| 3 | Leaderboards 0x100117 | signed in to LIVE (`0x824420f0`): SE 4, book page **0x30** (`0x82419dc0(5)`, state 2), slide as row 1; else popup 0x10018d (OK), no SE |
| 4 | Download Content 0x1001b0 | signed in: SE 4 + marketplace (trial: unlock offer); else popup 0x10018d (OK) + **SE kind 3** |
| 5 | Exit Game 0x1001cb | popup 0x100191 "Any unsaved data will be lost.\nAre you sure?" (Yes / No, cursor Yes); Yes -> stage `+0x98` = 1 = result -3 (COOP.md); No / B -> list |
B (pad 0xe) or Start (5) on any row -> close. Trial (save `+0x4b50`): state 7 skips the box and sets `+0x98` at once (cut).

## Exe data: phrase wheel (CONFIRMED 2026-11-22)
### Index, texts, voices (`0x825ad218`, `0x82103814`, `0x82461410`)
| Index (held direction) | 0 up-left | 1 up | 2 up-right | 3 left | 4 none | 5 right | 6 down-left | 7 down | 8 down-right |
|---|---|---|---|---|---|---|---|---|---|
| Text (id) | Hello (0xc00ab) | Thanks (0xc00a4) | Oops (0xc00a8) | Good work (0xc00aa) | Got it (0xc00ac) | Sorry (0xc00a6) | All yours (0xc00a9) | Here (0xc00a5) | Good-bye (0xc00a7) |
| Voice id -> Soma cue | 0x64 CHAT_03 | 0x65 CHAT_04 | 0x67 CHAT_06 | 0x68 CHAT_07 | 0x6a CHAT_09 | 0x66 CHAT_05 | 0x63 CHAT_02 | 0x62 CHAT_01 | 0x69 CHAT_08 |
Cue = DLL vt+0x450 name (`VX_SOM_CHAT_nn`, dllSoma `0x83092b48`) with the player slot + 1 (`player+0x914`, ctor `0x824457b8` param 3) inserted at the second `_`: `VX_SOM1_CHAT_03` for slot 0; every slot cue uses the same wave and gain as `VX_SOM_CHAT_nn` (se.json), so the plain name sounds the same. The voice is positional at the player (`+0x8ec`, `+0x8f0`).

### Layout (open scale s = 1 - (1 - min(2 t, 1))^2, t = `+0x40`, 0.5 s; 1080p -> 720p)
| Element | Exe (1080p) | 720p at s = 1 |
|---|---|---|
| panel | rect (296, 540 - 264 s) - (1624, 540 + 264 s), colour 0x000000c0, depth base + 2100, layer 7 | (197.33, 184) - (1082.67, 536) |
| corners | `p_ui_menu0` anim 0 at (296, 540 - 264 s), anim 2 at (1624, 540 + 264 s), alpha s, depth + 2101; after a send anims 1 / 3 (15 ticks of flicker), then closed | (197.33, 184), (1082.67, 536) |
| card i | `teikei_card0.dds` (336 x 80) top-left ((px + 184) s + 776, (py + 40) s + 500), depth + 2103 + i; p table (-568, -184), (-184, -248), (200, -184), (-632, -40), (-184, -40), (264, -40), (-568, 104), (-184, 168), (200, 104) | top-lefts i0 (261.33, 237.33), i1 (517.33, 194.67), i2 (773.33, 237.33), i3 (218.67, 333.33), i4 (517.33, 333.33), i5 (816, 333.33), i6 (261.33, 429.33), i7 (517.33, 472), i8 (773.33, 429.33); card 224 x 53.33 |
| card text | style 0 mlscv, scale **1.2 in x and y** (read 2026-12-04: `0x82370bf0(depth, 1.2, 1.0, ..)` = measure scale 1.2 for the width / height, mesh scale 1.0; the world matrix then scales the mesh by (1.2, 1.2, 1.0): `lvlx128` of 1.0 `0x82102fdc` and 1.2 `0x821c0710`, `vrlimi128` into the rows (1.2, 0, 0, 0), (0, 1.2, 0, 0), (0, 0, 1, 0), times RotX(pi) `0x823ddd48`, times the translation; so there is no x / y split), centred on card x + 164 (x = floor(card x + 164 - w x 0.5)), top y = floor(card y + 48 - 34 x 1.2) with 34 = `0x823717f8(0)` = mlscv kbf bytes 0x10 + 0x11 = the font's baseline depth (mlscv.fnt base 34), so the **baseline sits on card y + 48** as built; colour r7 = 0x000000ff (black); the current index drawn a second time at (-1, -1), depth + `0x821c5144`, colour r7 = **0xff0000ff = (255, 0, 0, 255)** (listing `0x825aced8` / `0x825acefc`, read 2026-12-04) | x centre card + 109.33 |
| centre ornament | `teikei_card1.dds` (560 x 352, the faint ring of 8 arrows; centre (944, 548) = the wheel centre) at (664, 372), fixed (no s), depth + 2102, drawn only while the wheel is **fully open**: the gate is the wheel task's vt+0x10 (task vtable `0x821f44e0`, slot `0x825ada20` = content `+0x40` clock >= 0.5 s; read 2026-12-04); the pointer below sits inside the same gate. After a send the clock stops (it stays >= 0.5 if it got there) until the close sets it to -1. Corrected 2026-11-28: the two textures were swapped (karsol drawn whole put all 8 bright arrows in the middle) | (442.67, 248), 373.33 x 234.67 |
| direction pointer | `teikei_karsol.dds` (320 x 272, the 8 bright arrows; the cells only fit this texture) cell per index (u, v, w, h): 0 (0, 0, 96, 96), 1 (224, 0, 96, 96), 2 (112, 0, 112, 96), 3 (0, 96, 112, 92), 5 (112, 96, 112, 92), 6 (0, 192, 112, 84), 7 (224, 96, 96, 96), 8 (112, 192, 112, 84); at (tx + 296, ty + 276) with t = 0 (448, 128), 1 (600, 108), 2 (744, 124), 3 (368, 208), 5 (824, 204), 6 (432, 320), 7 (592, 320), 8 (760, 316); none for index 4; depth + 2113 | e.g. 1 at (597.33, 256), 64 x 64 |

## Fix list (BUILT 2026-11-22 by Sonnet: MN-pause-1, -2, -4, -5 and -3 except the Help & Options page; values above)
- **MN-pause-1 (pause layout):** `pause_menu.gd`: panel `ColorRect` black alpha 192/255 at (384, 210.67) size 512 x 298.67; corners from `res://assets/ui/opd_menu/p_ui_menu0` frames 0 (anim 0) at (384, 210.67) and 2 (anim 2) at (896, 509.33) with the frame origins of `object.json`; rows mlscv (style 0) at 38 x 0.8 = 30.4 px 1080p -> 20.27 px, white, text bottom at y 274.67 + 32 r, x 426.67; red copy only on the cursor row at (-0.67, -0.67); pen = `p_ui_menu0` anim 4/5/6 frames at (426.67, 264 + 32 r); legend: `ranktex_0.png` cells A (0, 32, 48, 48) / B (48, 32, 48, 48) drawn 32 x 32 centred (506.67, 469.33) / (677.33, 469.33), "OK" / "Back" garricob (style 2) 20.27 px white at (522.67, 477.33) / (693.33, 477.33). Drop `MenuList`'s own pen for this list (or give it the `p_ui_menu0` pen). Test: positions of row 0 / 5, legend, panel rect.
- **MN-pause-2 (open / close / cursor):** progress p 0 -> 1 at 12 / s on open (SE kind 7, `MenuList.SE_POPUP`), 1 -> 0 on close; panel half-height 149.33 p and every element's y offset from 360 scaled by p (formulas above, 720p: row y = 360 + (32 r - 85.33) p, pen y = 360 + (32 r - 96) p, legend y = 360 + 117.33 p, glyph y half-size 16 p); pen hidden while 149.33 p <= 21.33; input only when fully open; close = Resume row A, B **or Start**, SE kind 0, `GameInput.menu_mode = 0` at the start of the close; pen anim 4 on rows 0..1, 5 on 2..5, 6 after rows 2..5 have been chosen once (per pause object, i.e. per stage); the pause closes itself when the stage result is set (`StageMenu` on stage end). Test: open takes 5 frames at 60 fps (p >= 1 after 0.0833 s), Start closes, menu mode 0 on the close frame, pen anim per row.
- **MN-pause-3 (rows):** Help & Options -> SE kind 4, panel shrinks at 24 / s, opens the in-stage book on the Help & Options page if `godot/ui` has one (help-options.md is batch Options; until then keep SE kind 3 and a TODO line in help-options.md), re-opens at 24 / s when that page closes; Achievements -> SE kind 3 only (signed-out behaviour; DECISIONS: no Xbox services, so we are always signed out); Leaderboards -> OK popup "You must sign in to Xbox LIVE\nto choose this mode." (no SE); Download Content -> the same popup + SE kind 3; after the popup the list is active again. Keep all 6 rows (the exe shows them offline; unlike the main menu there is no row cut for the pause, so its look stays 1:1). Test: each row's SE / popup text.
- **MN-pause-4 (phrase wheel):** `phrase_wheel.gd`: TEXTS in exe index order `["Hello", "Thanks", "Oops", "Good work", "Got it", "Sorry", "All yours", "Here", "Good-bye"]` with VOICE_IDS `[0x64, 0x65, 0x67, 0x68, 0x6a, 0x66, 0x63, 0x62, 0x69]` (cue `VX_SOM_CHAT_%02d` % (id - 0x61) stays, now CONFIRMED); index each frame = 4 + (up ? -3 : down ? 3 : 0) + (left ? -1 : right ? 1 : 0) from the held D-pad / stick (no move SE, no nearest-plate search); A sends the current index (no SE), corners play anims 1 / 3 (15 ticks) and then the wheel closes; B or the phrase key closes at once (no SE); `GameInput.menu_mode` restored to the value saved at open; open SE kind 7 stays. Layout: panel, corners, cards (`teikei_card0.png`), texts (mlscv 38 x 1.2 x 2/3 = 30.4 px, black; current index again at (-0.67, -0.67) in red), ornament (`teikei_card1.png`) and pointer cells (`teikei_karsol.png`; swapped until 2026-11-28) at the 720p values above; open scale s over 0.5 s (cards and panel only). Test: held up-right -> index 2 "Oops", voice 0x67 -> `VX_SOM_CHAT_06`; no SE on move; A frame restores the menu mode; card 4 top-left (517.33, 333.33) at s = 1.
- **MN-pause-5 (test):** `godot/tests/ui/pause_menu_test.gd` for MN-pause-1..3 and update `pause_phrases_test.gd` for MN-pause-4 (it asserts the old order / navigation).
- [x] **BUILT 2026-12-04 (`PhraseWheel.shows_ornament`, `pause_phrases_test`) MN-pause-6 (wheel ornament + pointer gate, 2026-12-04, for Sonnet):** `phrase_wheel.gd` `_draw_wheel`: draw the ornament (`teikei_card1`) and the direction pointer (`teikei_karsol`) only when the open clock `t` >= `OPEN_TIME` (0.5 s); they appear at once on the frame the clock reaches 0.5 (no fade) and stay through the post-send corner flicker. Cards, texts, panel and corners are unchanged. Test (`pause_phrases_test`): at t = 0.25 no ornament / pointer draw, at t = 0.5 both drawn (expose a `shows_ornament()` helper).
- [x] **BUILT 2026-12-04 (`PauseMenu.legend_scale`, `pause_menu_test`) MN-pause-7 (legend size, 2026-12-04, for Sonnet):** `pause_menu.gd` `_draw_legend`: "OK" / "Back" are garricob at scale 0.8 of its native 26 px: `sc = Vector2(0.8 * K, 0.8 * K)` with the font drawn at 26 (= 13.87 px at 720p), not `ROW_PX / 26` (= 38-based 20.27 px). Positions unchanged. Test: legend scale 0.8 x 2/3.
