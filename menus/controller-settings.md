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
| Godot differences | Keyboard Settings adds a row and changes the bottom three baselines (Q17). Non-Xbox pad layouts keep their own glyphs. See [Cursor and widget cross-check](#cursor-and-widget-cross-check) for pen placement. |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x823e6af8` | page base, vtable, texture group 3, object (cursor 11), init | `create`, `_ready` | FAITHFUL (Done) |
| init | `0x823e6d90` | render slot; widgets `0x823e77c0`; OPD set `menu_p_ui_equip0.opd` (`+0x6c`, depth 10) for the button icons; markers `0x823e79f8`; pen `+0x74` placed on the cursor row with its hint (`0x823e7b28(11)`); vibration text `0x823e7980`; snapshot of the 9 map bytes (save `+0x1018`) and vibration (save `+0x1021`) into `+0x94` / `+0x9d`; cards mode 0 (old mode kept in `+0x88`) | `snapshot` | FAITHFUL (snapshot) |
| dtor | `0x823e6c18` | save message, pen, markers, OPD set, 27 widgets; texture group 3 released | `queue_free` | FAITHFUL |
| vtable | `0x821e83b8` | dtor `0x823e6bc0`, vt+0xc `0x823e6d08` -> input `0x823e6eb0`, vt+0x10 `0x823e6d10` -> update `0x823e7490`, vt+0x14 `0x823e6d18` -> draw-prep `0x823e75a8`, vt+0x18 `0x823e6d20` (widgets `0x823da700` while drawn; save message popup `0x823dcd28` while its state > 1) | `MenuFrame` | FAITHFUL (frame) |
| input | `0x823e6eb0` | table "Input" | `RemapList.handle`, `raw_input` | partly |
| assign | `0x823e7c60` | fresh press of A 0, B 1, X 2, Y 3, LB 4, RB 5, LT 6, RT 7, Back 8 (input codes 0xd, 0xe, 0xf, 0x10, 7, 8, 9, 10, 6); on rows 0..8 the row takes that value and the row that had it takes the old value (swap); SE 2 when any of these was pressed | `assign`, `Controls.assign_pad` | FAITHFUL |
| update | `0x823e7490` | OPD set update, markers, pen, save message; draw flag `+0x85` (page drawn, not leaving, no leaf between 0.2 and 0.8); widgets flag `+0x84` (page drawn and the OPD set ready) | `MenuFrame` | FAITHFUL (frame) |
| draw-prep | `0x823e75a8` | widget visibility; highlight + picture; pen; markers; 9 button icons; red copy only on the cursor row | `_draw_pages`, `_update_hilite` | partly |
| widgets | `0x823e77c0` | 27 widgets from the data table; tracking -100 x 36 for all; all black, red copies 14..25 red | `MenuWidgetTable`, `_draw_pages` | CONFIRMED layout with Q17 overrides |
| pen + hint | `0x823e7b28(row)` | pen at the black row (`0x821d3e3c`) - (20, 13); hint widget 0: rows 0..9 **12/45 "Change your button settings."**, Defaults **12/181 "Restore the default settings."**, Done **12/180 "Accept these settings and exit."** | `build_rows`, `MenuFrame`, `MenuList._place_pen` | CONFIRMED hints, see PS3-controller-settings-1 |
| vibration text | `0x823e7980` | widget 26 = 12/182 "Off" / 12/183 "On" by save `+0x1021` | `_draw_pages` | FAITHFUL |
| markers | `0x823e79f8` | `0x823db980(0)` pair around widget 26: left (976 - 96 - 32, 840 - 31) = (848, 809), right (976 + 96, 809) = (1072, 809); shown only while the cursor is on Vibration; pulse 0.5 s on a toggle | `MenuMarker.make`, `_on_moved`, `toggle_vibration` | FAITHFUL |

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

### Cursor and widget cross-check

**CONFIRMED (2026-12-13).** Page 0x17 maps to `CampMenu_Config` in both [factories](shared-widgets.md). PS3 ctor `0x0049b478` writes 11 to `+0x80` at `0x0049b5e8`, as does Xenon `0x823e6af8`. Godot opens on Done, index 12 after adding Keyboard Settings.

PS3 `Internal::createText` at `0x003fca1c` uses the 27 text IDs, styles and alignments at `0x00ccb08c`, `0x00ccb0f8` and `0x00ccb164`. All 81 words match the Xenon arrays used by `0x823e77c0`. The PS3 startup stores at `0x004194dc..0x00419730` populate XY at `0x00f0fed8` and scale at `0x00f0ffb0`. All 108 components agree with the extracted `controller_settings.json` at its precision, including title x 816 (PS3 store `0x004194fc`, Xenon static init above). Godot draws from that table and applies the Q17 bottom row changes.

PS3 `Internal::setCursor(int)` at `0x00455adc` reads row map `0x00cce294` and hint IDs `0x00cce2c4`. Xenon `0x823e7b28` reads the same map at `0x821d3e3c` and builds the same 12 IDs on the stack. Rows 0..11 select black widgets 2..13. Subtract (20, 13) from that widget's XY, giving x 524 through Vibration and x 620 on Defaults and Done. Hint widget 0 uses the [shared frame hint](shared-widgets.md) after the text changes.

### Pictures, icons, pens
- Right page: `controller01` (book `+0x26c`) at top-left **(1264, 448)**, own size, f1 1.1; on rows 0..8 first the highlight `controller01_<button>` of the row's mapped button (book `+0x270 + 4 v`, v = map value: a, b, x, y, lb, rb, lt, rt, bk) at the same (1264, 448), f1 1.0. (f1 is the draw-order key, not a scale: lists are sorted ascending, so the highlight lies **under** the picture; FACTS "Menu draw helpers", MN-controller-settings-11.) The default left / right page pictures of the book stay (shared-widgets.md).
- Button icons: for rows 0..8 the OPD frame of the mapped button (`0x823e00f8(map value)`, set `menu_p_ui_equip0.opd`, the equipment pages' slot icons) at (944, row y - 40).
- Pen: black row - (20, 13); pen check on Defaults (arg 2) and on Done.
- No legend cells on this page.

## Data shown and rules (step 7)
Save `+0x1018` .. `+0x1020` = map (row -> button value 0..8), `+0x1021` = vibration (0 off). Our `SaveData.O_BUTTONS` / `O_VIBRATION` are these bytes (SAVE.md 2). Changed = any of the 10 bytes differs from the snapshot taken at open.

## Checklist
- [x] 1. Page and class: ctor, vtable, object, start row Done, texture group 3, callers (tables above).
- [x] 2. Layout: widget table (`controller_settings.json`), picture (1264, 448) own size, icons (944, y - 40), Vibration markers (848, 809) / (1072, 809), pen - (20, 13) (MN-controller-settings-1, -3, -4, bottom pen x tracked in PS3-controller-settings-1). Our Keyboard Settings row sits between Defaults and Done: Defaults y 912, Keyboard Settings 960, Done 1008, x 640, same scale and red copy (Q17, DECISIONS 2026-12-04; the exe has Defaults 928, Done 992).
- [x] 3. Texts and fonts: every id from the table (arrab 1.5, tracking -100 x 36 via `track_unit`); hints 12/45 / 181 / 180 from the text table (MN-controller-settings-2).
- [x] 4. Cursor and input: input table; the cursor starts on Done (MN-controller-settings-5).
- [x] 5. Transitions and timings: Done A pen check, save if changed, then SE 6 and close; Done B unchanged closes at once (MN-controller-settings-6). The backward turn is the frame's own leave.
- [x] 6. Sounds: 1 move, 2 assign / toggle, 4 Defaults / Done A, 0 Done B, 6 on the turn (after the save).
- [x] 7. Data shown and source: map + vibration bytes, defaults table, snapshot compare (Godot `Controls`, `changed()`).
- [x] 8. Actions, popups and sub-pages: Defaults, Done save message, test rumble (right motor 1.0, 0.25 s, MN-controller-settings-9 built); ours: Keyboard Settings row (DECISIONS).
- [x] 9. Online, co-op, DLC and trial variants: none in the code (the save request idles in a stage, as built).
- [x] 10. Glyphs and help bar: no legend; button icons = the equipment slot OPD frames (Xbox / keyboard layouts), other pads keep their glyph art.
- [x] 11. Docs: this file; FACTS.md lines.
- [x] 12. Render + test: `tests/ui/control_remap_test.gd`; render `tests/tools/controller_render.gd` (scratchpad `render/controller_row0.png`, `controller_row9.png`, `controller_row11.png`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. The old by-eye list, guessed hints and row 0 start were superseded by `MenuWidgetTable`, `build_rows` and `ROW_DONE`. Xbox and keyboard layouts use the mapped equipment icons when available. The [rumble queue](#rumble-queue-read-2026-12-04-opus-confirmed) establishes motor 1 for 0.25 s.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page class `CampMenu_Config`, 8-slot vtable per the shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon input, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront); methods match `Internal::Initialize / createText / redrawText / createCursor / setCursor / updateCursor / createArrow / setArrow / updateArrow / clickArrow / drawArrowPaper / drawCursorPaper / drawIconPaper / checkButton / toggleRumble / isSaveNeeded / initSaveNeeded / createOpd / waitOpd` = Xenon pen + hint + widget rows + vibration toggle (`toggleRumble` = our Vibration row; `checkButton` = the duplicate / conflict check; `drawIconPaper` = per-button icon cells; `isSaveNeeded` = commit on leave). `Camp::SetRumbleEnable` / `IsRumbleEnable` = the stored flag. The factory and layout reads below identify one pen mismatch (PS3-controller-settings-1).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names `CampMenu_Config::onSelect` / `onUpdate` / `onDrawPaper` / `onDrawFront`, helper `BookMenu::ToString_Controller(char*, uint, uint)`, `GetButtonFromFunc` / `SetButton` / `GetDefaultButtonFromFunc` (Defaults row). Our `keyboard_settings.gd` has no PS3 twin (PC-only, see DECISIONS).
  - [x] d. **CONFIRMED** layout, hints, start row and pen offsets in [Cursor and widget cross-check](#cursor-and-widget-cross-check). Xbox icon frames come from the mapped button via `0x823e75a8` and `0x823e00f8`. Keyboard Settings and alternate pad art are project choices.

## Fix list (Sonnet; values above)
- [x] **PS3-controller-settings-1** Godot `075723b` sets each row’s `dx` relative to widget 2. The pen moved 96 px right at 1080p on Defaults, Keyboard Settings and Done. The Q17 baselines stay intact. `control_remap_test.gd` checks both axes on Attack 1, Vibration and all three bottom rows.
- **MN-controller-settings-1 (layout from the table):** ask the `tools/menu_tables.mjs` owner for `controller_settings` (addresses above, n 27, tracking -100 x 36, widget 1 x = 816); draw through `MenuWidgetTable`: hint (960, 87) 1.4, title (816, 231) 1.5, rows at x 544, y 336 + 56 k, Vibration (544, 840), Defaults (640, 928), Done (640, 992), all 1.5 left, red copies at - (1, 1) only on the cursor row; Off / On centred at (976, 840) 1.5. Our Keyboard Settings row and the bottom row y: Q17. **Built 2026-12-03, rows 2026-12-04.**
- **MN-controller-settings-2 (hints):** rows 0..9 "Change your button settings." (12/45), Defaults "Restore the default settings." (12/181), Done "Accept these settings and exit." (12/180); drop the INFERRED texts (our Keyboard Settings row keeps its own hint). **Built 2026-12-03.**
- **MN-controller-settings-3 (button icons):** replace the convsym glyph column by the equipment slot icon of the mapped button (`0x823e00f8` frame table, the same code as the equipment pages' slot icons) at (944, row y - 40) for rows 0..8; other pad layouts keep `ButtonPrompts` glyphs at that spot. **Built 2026-12-03.**
- **MN-controller-settings-4 (picture + markers):** `controller01` at top-left (1264, 448) at its own size (not 2/3), highlight at the same point on rows 0..8 only; Vibration arrows: the `0x823db980(0)` marker pair at (848, 809) / (1072, 809), shown only on the Vibration row, pulse 0.5 s on a toggle (replace "< On >"). **Built 2026-12-03.**
- **MN-controller-settings-5 (start row):** open with the cursor on Done. **Built 2026-12-03.**
- **MN-controller-settings-6 (Done flow):** A: SE 4 + pen check, then save if changed, then SE 6 and close; B: SE 0, save if changed, then SE 6 and close; unchanged B closes at once with SE 6. **Built 2026-12-03.**
- **MN-controller-settings-7 (test rumble):** switching Vibration on queues (1.0, 0.25) for the pad (`0x82444f20` -> `0x825c4490`); use `start_joy_vibration(d, 0.25, 1.0, 0.25)` (left motor 1.0, right 0.25, 0.25 s) tagged INFERRED until the queue consumer is read (roadmap line). **Built 2026-12-03.** (INFERRED motor / length; superseded 2026-12-04: the consumer is read, the values were wrong, see MN-controller-settings-9)
- **MN-controller-settings-8 (test + render):** `control_remap_test`: start row Done, Done B unchanged (no save, SE 6), defaults table, Vibration A / B ignored; render the page with rows 0 / 9 / 11 selected (`tests/tools/` render script). **Built 2026-12-03.**
- [x] **MN-controller-settings-10 (heavy-landing rumble, read 2026-12-04; BUILT 2026-12-04, `Player._land`, `landing_test`):** `characters/common/player.gd` `_land`: when the chosen state is 0x13 and the landing is not the knock-back hop (`knock` false), the player is not in water (`water` false) and is the local player (same test as `PlayerDamage._local()`), call `Rumble.hit(2)` (constant 0.4, both motors, 0.15 s, queue cleared first; `Rumble.HIT[2]`). No rumble for 0x11 / 0x12 / 0x14 and for the hop landing. Make the dive-kick landing pick 0x14 by "angled kick" (kick started with vx != 0, exe anim 0x2e) instead of |vx| <= 135, so it stays right if the stick scaling is built later. Test: hard fall landing in 0x13 queues one (0, 0.4, 0.15) entry per motor; 0x14, the hop landing and a landing in water queue none; a remote player queues none.
- [x] **MN-controller-settings-11 (picture draw order, read 2026-12-04; BUILT 2026-12-04, `control_remap_test`):** the highlight `controller01_<button>` is drawn with draw-order key 1.0 and the picture `controller01` with 1.1 (`0x823e75a8`, constants `0x82102fdc` = 1.0, `0x821c4a90` = 1.1); every render list is sorted by that key ascending before drawing (FACTS "Menu draw helpers"), so **the highlight lies under the picture** (the picture is transparent at 513 of the 1188 opaque highlight pixels of `controller01_x`, so the glow shows through and around the button art). `ui/menus/controller_settings.gd`: add `hilite` to `root` before `pic` (today `pic` is added first, so the highlight covers the button art). Test: `hilite.get_index() < pic.get_index()`; render row 0 and compare.
- [x] **MN-controller-settings-9 (test rumble values, read 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** Now through the shared queue (`input/rumble.gd`), test in `tests/input/rumble_test`. `Controls.test_rumble` (`godot/godot/input/controls.gd`): `Input.start_joy_vibration(d, 1.0, 0.0, 0.25)` (Godot weak = the right / high-frequency motor = exe motor 1; strong 0; 0.25 s), only when the save byte Vibration is on (the exe gate is inside `0x82444f20`); replace the INFERRED comment with the queue rule below. Test: the call values (a seam or a recorded call).

### Rumble queue (read 2026-12-04, Opus; CONFIRMED)
- **Push** `0x82444f20(amp f1, duration f2, motor r3, shape r4, ..)`: returns unless save `+0x1021` (Vibration) is set; `0x825c4490` appends a 16-byte entry {u16 motor, u16 shape, f32 amplitude, f32 duration (s), f32 elapsed = 0} to the pad's queue (pad manager `[0x8291da20]`, slot = `[mgr + (pad + 0xb8) x 4]`, vector at slot x 16 + `0x534`, under the manager lock `+0x5b4`).
- **Reader** `0x825c4a98` (every frame, all 4 pads): motor m of pad p starts from the base level `mgr[0x15d + 2p + m]` (0 while the lock word `+0x530` is set); each entry adds its envelope to motor `entry.motor` (`0x825c4c88`, u = elapsed / duration): shape 0 constant `a`; 1 fade out `(1 - u) a`; 2 fade in `u a`; 3 triangle `(1 - |2u - 1|) a`; 4 half sine `a sin(pi u)`; other shapes 0. Then elapsed += the frame time (`[0x8291cba4]` when `[0x8291cba8]` is set, else `[0x8291cc50]`); an entry with duration < elapsed is removed. Each motor is clamped to 0..1 into `mgr + 0x594 + 8p + 4m`.
- **Output** `0x825c46e8` -> device vt+0x28 `0x8260ff88(dev, motors, 2)`: motor 0 x 65535 -> XInput `wLeftMotorSpeed` (low-frequency, heavy), motor 1 x 65535 -> `wRightMotorSpeed` (high-frequency, light), clamped 0..0xffff (`0x82765828` -> `XamInputSetState`).
- Godot: `godot/godot/input/rumble.gd` (same entries, envelopes, sum and clamp, Vibration gate; output to every connected pad with the local player's events only). Built 2026-12-04.

### Gameplay callers (all `bl 0x82444f20` sites, `blx.py`, 2026-12-04; CONFIRMED)
Values as (amplitude, duration s, motor 0 left / 1 right, shape).

| Site | Trigger | Values | Built |
|---|---|---|---|
| `0x823e73a8`, `0x823e7428` | Vibration switched on (left / right) | (1.0, 0.25, 1, 0) | yes |
| `0x8229c360` = helper `0x8229c2b0` (10 callers) | Gergoth; amplitude x max(0, 1 - dist/1000), dist = local player (`+0xf410`, written from `0x824486b8` of `0x8245cce8`) to the object point | walk / step back / turn steps (0.4, 0.2, 0, 1); floor-break run, steps 2 and 5 (0.6, 0.2, 0, 1); jump and floor-break leap landing (0.75, 0.5, 1, 1); stomp, floor crack, fall landing (1.0, 0.5, 1, 1); slide start (0.75, 0.2, 1, 1); death thud (0.75, 0.2, 1, 1), death end (1.0, 1.0, 1, 1) | yes |
| `0x822a2c7c`, `0x822a3c10`, `0x822a4600`, `0x822a5958`, `0x822a5fe8`, `0x822a6460` | Menace: wake, both jump smashes, both knock-backs, death (right after each camera shake) | (1.0, 1.0, 0, 1) | yes |
| `0x822b040c`, `0x822b0a8c` | Puppet Master entrance, with each camera shake | (1.0, 0.5, 1, 1), then (1.0, 1.0, 0, 1) | yes |
| `0x823b27cc` | elevator, local player's body centre in the moving car | table `0x821d5218` (elevator.md) | yes |
| `0x82454230` = `0x824541c0(strength)` | local player; clears the pad's queue first (`0x825c4928`); table `0x821ca748` {shape, amp, duration} for both motors: 0 = (1, 0.2, 0.3), 1 = (1, 0.6, 0.4), 2 = (0, 0.4, 0.15) | see below | 0 and 1 (2: MN-controller-settings-10) |

`0x824541c0` callers: hit resolver `0x8244c684` (hit type 5, 6, 9, 10 -> 1; 1..4, 7, 8, 13+ -> 0; 0, 11, 12 -> none; built); direct damage `0x82452188` in `0x82452010` (strength 1 when damage > 0; built in `PlayerDamage.drain`); host update `0x824480dc` in `0x82447d40` (strength 2) = **the heavy landing** (read 2026-12-04, CONFIRMED, below).

#### Strength 2 = heavy landing 0x13 (read 2026-12-04, Opus; CONFIRMED)
- The test sits at the end of the host update `0x82447d40`, after the DLL update (`vt+0xc`) and the move step `0x82457b80`: DLL `vt+0x3c4` == 0x13 and `vt+0x3c0` != 0x1c and `vt+0x364` == 0 and host `+0x930` == 1.
- The DLL getters (same slots in every character DLL; read in dllSoma `0x83092e50`, dllJonathan `0x83122e18`, dllRichter `0x83362da8`): **`vt+0x3c0` = `lwz +0x23c` = current state**, **`vt+0x3c4` = `lwz +0x244` = requested state** (the setter `vt+0x158` = `0x830a69b0` stores the request there, 1..0x35 only; the next DLL update applies it and clears it: `0x830a42e8`), `vt+0x3c8` = `lwz +0x240` = previous state, **`vt+0x364` = `lbz +0x2d4` = in water**: set every frame by the host through `vt+0x1b4` (setter `stb +0x2d4`) with the water test `0x823c2340` at the body centre (`0x82448730`, host `+0x8ec` / `+0x8f0`) in the player update `0x82446ad8`. Host `+0x930` == 1 = the local player.
- Who requests 0x13 (dllSoma, the shared core of every DLL): the fall touch-down `0x830ad320` (vy at touch-down >= the hard threshold and |vx| <= the fast limit, else 0x14; FACTS "Landing"), the dive-kick touch-down `0x830ae1a8` (kick time >= 0.15 s: 0x13 unless the anim is 0x2e = the angled kick (vx != 0, Enter `0x830adf90`), which lands in 0x14), and the knock-back hop landing in state 0x1c (its Update `0x830a8e18`) -> excluded by `vt+0x3c0` != 0x1c. Godot's dive-kick landing picks 0x13 / 0x14 by |vx| <= 135 instead of by the anim; the angled kick's vx (260) is above 135 and the straight kick's is 0, so the result is the same while the kick speed is digital (the exe scales it by the stick, `0x830adf90`, not built: then a slow angled kick would land in 0x14 in the exe and 0x13 in Godot; part of MN-controller-settings-10).
- So: **the local player's heavy landing 0x13 (a long fall or a straight-down dive kick, not the fast 0x14 landing, not the hop after a hit, not in water) rumbles once with strength 2 = constant 0.4 on both motors for 0.15 s, queue cleared first.** The request is pending for exactly one host update, so it fires once per landing.

## Questions (answered)
- **Q17** Place of our Keyboard Settings row (the exe has no slot): answered 2026-12-04 (V: "you decide"): Defaults 912, Keyboard Settings 960, Done 1008 (pitch 48); cursor order Defaults, Keyboard Settings, Done. Built.
