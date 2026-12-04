# Controller Settings (page 0x17)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03 (batch 7)** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (the widget init multiplies by `0x821db770` = 0.6667). Shared pieces: [shared-widgets.md](shared-widgets.md) (book, frame hint §2, widget tables as data §11), save message: [save-popups-notices.md](save-popups-notices.md), slot icon frames: [equipment-pages.md](equipment-pages.md) (`0x823e00f8`), save bytes: [SAVE.md](../SAVE.md) 2.

| Field | Value |
|---|---|
| Page id(s) | 0x17 |
| Ctor / vtable (exe) | `0x823e6af8`: page base `0x823d9de8`, vtable `0x821e83b8`, texture group 3 (`0x82419f88(3)`, released in the dtor), page object 0xa4 B (cursor `+0x80` = **11 (Done)**), init `0x823e6d90` |
| Callers | Grimoire / Help & Options -> Settings row Controller Settings (settings-list.md); leaves **backward** to the page it came from (page base `+0x84`) |
| Godot today | `godot/godot/ui/menus/controller_settings.gd` (+ ours `keyboard_settings.gd`, `input/controls.gd`) |
| Test | `godot/godot/tests/ui/control_remap_test.gd` |
| M3 task file | M3/14 (MN-controller-settings-1..7), M3/08, M3/17 |
| Built from guesswork | every position and size (list at (318, 104) 720p by eye, picture 2/3 scale by eye), hints of rows 0..10, the button glyphs (ours: convsym characters; exe: equipment slot icons), start row (ours row 0; exe Done), test rumble (read 2026-12-04: right motor 1.0 for 0.25 s, MN-controller-settings-9) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x823e6af8` | page base, vtable, texture group 3, object (cursor 11), init | `create`, `_ready` | partly (start row) |
| init | `0x823e6d90` | render slot; widgets `0x823e77c0`; OPD set `menu_p_ui_equip0.opd` (`+0x6c`, depth 10) for the button icons; markers `0x823e79f8`; pen `+0x74` placed on the cursor row with its hint (`0x823e7b28(11)`); vibration text `0x823e7980`; snapshot of the 9 map bytes (save `+0x1018`) and vibration (save `+0x1021`) into `+0x94` / `+0x9d`; cards mode 0 (old mode kept in `+0x88`) | `snapshot` | FAITHFUL (snapshot) |
| dtor | `0x823e6c18` | save message, pen, markers, OPD set, 27 widgets; texture group 3 released | `queue_free` | FAITHFUL |
| vtable | `0x821e83b8` | dtor `0x823e6bc0`, vt+0xc `0x823e6d08` -> input `0x823e6eb0`, vt+0x10 `0x823e6d10` -> update `0x823e7490`, vt+0x14 `0x823e6d18` -> draw-prep `0x823e75a8`, vt+0x18 `0x823e6d20` (widgets `0x823da700` while drawn; save message popup `0x823dcd28` while its state > 1) | `MenuFrame` | FAITHFUL (frame) |
| input | `0x823e6eb0` | table "Input" | `RemapList.handle`, `raw_input` | partly |
| assign | `0x823e7c60` | fresh press of A 0, B 1, X 2, Y 3, LB 4, RB 5, LT 6, RT 7, Back 8 (input codes 0xd, 0xe, 0xf, 0x10, 7, 8, 9, 10, 6); on rows 0..8 the row takes that value and the row that had it takes the old value (swap); SE 2 when any of these was pressed | `assign`, `Controls.assign_pad` | FAITHFUL |
| update | `0x823e7490` | OPD set update, markers, pen, save message; draw flag `+0x85` (page drawn, not leaving, no leaf between 0.2 and 0.8); widgets flag `+0x84` (page drawn and the OPD set ready) | `MenuFrame` | FAITHFUL (frame) |
| draw-prep | `0x823e75a8` | widget visibility; highlight + picture; pen; markers; 9 button icons; red copy only on the cursor row | `_draw_pages`, `_update_hilite` | partly |
| widgets | `0x823e77c0` | 27 widgets from the data table; tracking -100 x 36 for all; all black, red copies 14..25 red | `MenuList` rows | INFERRED positions |
| pen + hint | `0x823e7b28(row)` | pen at the black row (`0x821d3e3c`) - (20, 13); hint widget 0: rows 0..9 **12/45 "Change your button settings."**, Defaults **12/181 "Restore the default settings."**, Done **12/180 "Accept these settings and exit."** | `HINT_*` | hints INFERRED |
| vibration text | `0x823e7980` | widget 26 = 12/182 "Off" / 12/183 "On" by save `+0x1021` | `_draw_pages` | partly |
| markers | `0x823e79f8` | `0x823db980(0)` pair around widget 26: left (976 - 96 - 32, 840 - 31) = (848, 809), right (976 + 96, 809) = (1072, 809); shown only while the cursor is on Vibration; pulse 0.5 s on a toggle | "< On >" text | not built |

## Input (CONFIRMED; SE kinds: 0 cancel, 1 move, 2 cursor, 4 OK, 6 page)
| Row | Input | Effect |
|---|---|---|
| any | up / down (press + hold repeat) | rows 0..11 wrap, SE 1; markers shown only on row 9; pen + hint moved |
| 0..8 (actions) | A, B, X, Y, LB, RB, LT, RT, Back (fresh) | assign + swap, SE 2 (A and B too) |
| 0..8 | left / right | nothing |
| 9 Vibration | left / right (press + repeat) | toggle save `+0x1021`; switched on: test rumble `0x82444f20(1.0, 0.25, 1, 0)` = **motor 1 (right, high-frequency) at 1.0, constant, for 0.25 s** (queue below; CONFIRMED 2026-12-04); marker pulse 0.5 s; SE 2 |
| 9 | A, B | nothing |
| 10 Defaults | A | map = defaults `0x821d471c` {2, 3, 5, 1, 0, 6, 4, 7, 8} (Attack 1 X, Attack 2 Y, Personal Skill RB, Hunter Skills B, Jump A, Use item LT, Back-dash LB, Confirm action RT, Display phrases Back); vibration kept; pen check (`0x823dca50(2)`), the page stays; SE 4 |
| 10 | B | nothing |
| 11 Done | A | SE 4, pen check; changed (9 bytes or vibration differ from the snapshot): save request (`0x823dbc00`, "Saving..." message; idles in a stage), after it SE 6 and the page turns; unchanged: SE 6 and the turn when the pen check ends; target = previous page **backward** |
| 11 | B | SE 0; changed: save request, then SE 6 and the turn; unchanged: **at once** SE 6 and the turn (no pen check); backward |
Save states `+0x8c`: 1 create the save message (0x14 B), 2 request until accepted, 3 wait until it is no longer busy, then leave.

## Exe data (CONFIRMED 2026-12-03)
### Widget table (data arrays; shared-widgets.md §11)
ids `0x821d3d60`, style `0x821d3cf0`, xy `0x828f8a78`, scale `0x828f8b50`, align `0x821d3dd0`, n 27; tracking -100 x 36 (code); static init: widget 1 x = (1168 + 464) / 2 = **816** (`[0x82924c1c]`), icon y list `0x82924c2c` = the y of widgets 2..10.

| # | Widget | Position | Scale | style / align |
|---|---|---|---|---|
| 0 | hint (per row, above) | (960, 87) | 1.4 | 0 / centre |
| 1 | 16/435 "Controller Settings" | (816, 231) | 1.5 | 0 / centre |
| 2..10 | 16/28 Attack 1, 16/40 Attack 2, 16/224 Personal Skill, 16/226 Hunter Skills, 16/215 Jump, 16/216 Use item, 16/225 Back-dash, 16/361 Confirm action, 16/222 Display phrases | x 544, y 336 + 56 k | 1.5 | 1 / left |
| 11 | 12/18 "Vibration" | (544, 840) | 1.5 | 1 / left |
| 12 | 12/17 "Defaults" | (640, 928) | 1.5 | 1 / left |
| 13 | 16/425 "Done" | (640, 992) | 1.5 | 1 / left |
| 14..25 | red copies of 2..13 | - (1, 1) | 1.5 | 1 / left |
| 26 | "Off" / "On" | (976, 840) | 1.5 | 1 / centre |

### Pictures, icons, pens
- Right page: `controller01` (book `+0x26c`) at top-left **(1264, 448)**, own size, f1 1.1; on rows 0..8 first the highlight `controller01_<button>` of the row's mapped button (book `+0x270 + 4 v`, v = map value: a, b, x, y, lb, rb, lt, rt, bk) at the same (1264, 448), f1 1.0. (f1 is the draw-order value, not a scale; FACTS "Menu draw helpers".) The default left / right page pictures of the book stay (shared-widgets.md).
- Button icons: for rows 0..8 the OPD frame of the mapped button (`0x823e00f8(map value)`, set `menu_p_ui_equip0.opd`, the equipment pages' slot icons) at (944, row y - 40).
- Pen: black row - (20, 13); pen check on Defaults (arg 2) and on Done.
- No legend cells on this page.

## Data shown and rules (step 7)
Save `+0x1018` .. `+0x1020` = map (row -> button value 0..8), `+0x1021` = vibration (0 off). Our `SaveData.O_BUTTONS` / `O_VIBRATION` are these bytes (SAVE.md 2). Changed = any of the 10 bytes differs from the snapshot taken at open.

## Checklist
- [x] 1. Page and class: ctor, vtable, object, start row Done, texture group 3, callers (tables above).
- [x] 2. Layout: widget table (`controller_settings.json`), picture (1264, 448) own size, icons (944, y - 40), Vibration markers (848, 809) / (1072, 809), pen - (20, 13) (MN-controller-settings-1, -3, -4). Our Keyboard Settings row sits provisionally below Done at (640, 1028) (stub, Q17).
- [x] 3. Texts and fonts: every id from the table (arrab 1.5, tracking -100 x 36 via `track_unit`); hints 12/45 / 181 / 180 from the text table (MN-controller-settings-2).
- [x] 4. Cursor and input: input table; the cursor starts on Done (MN-controller-settings-5).
- [x] 5. Transitions and timings: Done A pen check, save if changed, then SE 6 and close; Done B unchanged closes at once (MN-controller-settings-6). The backward turn is the frame's own leave.
- [x] 6. Sounds: 1 move, 2 assign / toggle, 4 Defaults / Done A, 0 Done B, 6 on the turn (after the save).
- [x] 7. Data shown and source: map + vibration bytes, defaults table, snapshot compare (Godot `Controls`, `changed()`).
- [~] 8. Actions, popups and sub-pages: Defaults, Done save message, test rumble (read 2026-12-04: right motor 1.0, 0.25 s; Godot drives weak 1.0 + strong 0.25: MN-controller-settings-9); ours: Keyboard Settings row (DECISIONS; place waits for Q17).
- [x] 9. Online, co-op, DLC and trial variants: none in the code (the save request idles in a stage, as built).
- [x] 10. Glyphs and help bar: no legend; button icons = the equipment slot OPD frames (Xbox / keyboard layouts), other pads keep their glyph art.
- [x] 11. Docs: this file; FACTS.md lines.
- [x] 12. Render + test: `tests/ui/control_remap_test.gd`; render `tests/tools/controller_render.gd` (scratchpad `render/controller_row0.png`, `controller_row9.png`, `controller_row11.png`).

## Fix list (Sonnet; values above)
- **MN-controller-settings-1 (layout from the table):** ask the `tools/menu_tables.mjs` owner for `controller_settings` (addresses above, n 27, tracking -100 x 36, widget 1 x = 816); draw through `MenuWidgetTable`: hint (960, 87) 1.4, title (816, 231) 1.5, rows at x 544, y 336 + 56 k, Vibration (544, 840), Defaults (640, 928), Done (640, 992), all 1.5 left, red copies at - (1, 1) only on the cursor row; Off / On centred at (976, 840) 1.5. Our Keyboard Settings row: per Q17. **Built 2026-12-03.**
- **MN-controller-settings-2 (hints):** rows 0..9 "Change your button settings." (12/45), Defaults "Restore the default settings." (12/181), Done "Accept these settings and exit." (12/180); drop the INFERRED texts (our Keyboard Settings row keeps its own hint). **Built 2026-12-03.**
- **MN-controller-settings-3 (button icons):** replace the convsym glyph column by the equipment slot icon of the mapped button (`0x823e00f8` frame table, the same code as the equipment pages' slot icons) at (944, row y - 40) for rows 0..8; other pad layouts keep `ButtonPrompts` glyphs at that spot. **Built 2026-12-03.**
- **MN-controller-settings-4 (picture + markers):** `controller01` at top-left (1264, 448) at its own size (not 2/3), highlight at the same point on rows 0..8 only; Vibration arrows: the `0x823db980(0)` marker pair at (848, 809) / (1072, 809), shown only on the Vibration row, pulse 0.5 s on a toggle (replace "< On >"). **Built 2026-12-03.**
- **MN-controller-settings-5 (start row):** open with the cursor on Done. **Built 2026-12-03.**
- **MN-controller-settings-6 (Done flow):** A: SE 4 + pen check, then save if changed, then SE 6 and close; B: SE 0, save if changed, then SE 6 and close; unchanged B closes at once with SE 6. **Built 2026-12-03.**
- **MN-controller-settings-7 (test rumble):** switching Vibration on queues (1.0, 0.25) for the pad (`0x82444f20` -> `0x825c4490`); use `start_joy_vibration(d, 0.25, 1.0, 0.25)` (left motor 1.0, right 0.25, 0.25 s) tagged INFERRED until the queue consumer is read (roadmap line). **Built 2026-12-03.** (INFERRED motor / length; superseded 2026-12-04: the consumer is read, the values were wrong, see MN-controller-settings-9)
- **MN-controller-settings-8 (test + render):** `control_remap_test`: start row Done, Done B unchanged (no save, SE 6), defaults table, Vibration A / B ignored; render the page with rows 0 / 9 / 11 selected (`tests/tools/` render script). **Built 2026-12-03.**
- [x] **MN-controller-settings-9 (test rumble values, read 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** `Controls.RUMBLE_WEAK / STRONG / SECONDS`, test in `control_remap_test`. `Controls.test_rumble` (`godot/godot/input/controls.gd`): `Input.start_joy_vibration(d, 1.0, 0.0, 0.25)` (Godot weak = the right / high-frequency motor = exe motor 1; strong 0; 0.25 s), only when the save byte Vibration is on (the exe gate is inside `0x82444f20`); replace the INFERRED comment with the queue rule below. Test: the call values (a seam or a recorded call).

### Rumble queue (read 2026-12-04, Opus; CONFIRMED)
- **Push** `0x82444f20(amp f1, duration f2, motor r3, shape r4, ..)`: returns unless save `+0x1021` (Vibration) is set; `0x825c4490` appends a 16-byte entry {u16 motor, u16 shape, f32 amplitude, f32 duration (s), f32 elapsed = 0} to the pad's queue (pad manager `[0x8291da20]`, slot = `[mgr + (pad + 0xb8) x 4]`, vector at slot x 16 + `0x534`, under the manager lock `+0x5b4`).
- **Reader** `0x825c4a98` (every frame, all 4 pads): motor m of pad p starts from the base level `mgr[0x15d + 2p + m]` (0 while the lock word `+0x530` is set); each entry adds its envelope to motor `entry.motor` (`0x825c4c88`, u = elapsed / duration): shape 0 constant `a`; 1 fade out `(1 - u) a`; 2 fade in `u a`; 3 triangle `(1 - |2u - 1|) a`; 4 half sine `a sin(pi u)`; other shapes 0. Then elapsed += the frame time (`[0x8291cba4]` when `[0x8291cba8]` is set, else `[0x8291cc50]`); an entry with duration < elapsed is removed. Each motor is clamped to 0..1 into `mgr + 0x594 + 8p + 4m`.
- **Output** `0x825c46e8` -> device vt+0x28 `0x8260ff88(dev, motors, 2)`: motor 0 x 65535 -> XInput `wLeftMotorSpeed` (low-frequency, heavy), motor 1 x 65535 -> `wRightMotorSpeed` (high-frequency, light), clamped 0..0xffff (`0x82765828` -> `XamInputSetState`).
- Gameplay callers (Gergoth steps (0.4, 0.2), elevator arrival, FACTS) use the same queue; a shared Godot rumble queue for them is not built (roadmap M3/14 line).

## Questions for main (numbering continues Q11..Q16)
- **Q17** Our Keyboard Settings row (DECISIONS) has no exe slot: the exe puts Defaults at y 928 and Done at 992 (pitch 64). Proposal: Defaults 912, Keyboard Settings 960, Done 1008 (pitch 48, still above the page bottom), or keep the exe rows and open Keyboard Settings from a legend button. Which?
