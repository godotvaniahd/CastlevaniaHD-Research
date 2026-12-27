# Camera Settings
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Opus RE pass 1: 2026-11-29 (ctor, layout, draw, update, the input from the listing: everything on the page is read); fix list MN-camera-settings-1..5 below. Built 2026-11-29 (Sonnet).

| Field | Value |
|---|---|
| Page id(s) | 0x3a |
| Ctor / vtable (exe) | ctor `0x824244f0` (also `0x82419f88(4)` = book texture group 4 = camera_L0 / camera_R0), vtable `0x821e8f4c`: dtor `0x82424670` / `0x824246c8` (`0x8241a118(4)`), input vt+0xc `0x82424a08`, update vt+0x10 `0x824248f8`, draw vt+0x14 `0x824257a0`, draw 2 vt+0x18 `0x82425b38` (frame hint + save message) |
| Godot today | `godot/godot/ui/menus/camera_settings.gd` (`CameraSettings`); `PlayerCamera.load_save` (`godot/godot/stage/player_camera.gd`, called at stage start in `stage_loader.gd` and on the page's commit); `SaveData.camera_slot` / `camera_transition` |
| Test | tests/ui/camera_settings_test.gd, tests/tools/camera_settings_render.gd |
| M3 task file | M3/08 |
| PS3 cross-check | [Arrow animation](#transition-arrows) and [Camera legend](#camera-legend) confirmed. |

## Checklist
- [x] 1. Page and class: read (table above, Routines below); built 2026-11-29 (`CameraSettings`, states 2..5 + commit)
- [x] 2. Layout: widget table, pictures camera_L0 / camera_R0, bar, arrows, pens built 2026-11-29 (MN-camera-settings-1)
- [x] 3. Texts and fonts: mlscv 1.2 for body text, arrab 1.0 at 720p for the legend (PS3-camera-settings-2).
- [x] 4. Cursor and input: states 2..5 from the listing built 2026-11-29 (MN-camera-settings-2)
- [x] 5. Transitions and timings: arrow palette change 0.15 s, pen check `0x823dca50(-1)`, leave through the save message; built
- [x] 6. Sounds: kinds 1 move, 2 transition step, 4 A, 0 B, 6 leave; built
- [x] 7. Data shown and source: slots 1..3 = save B+0x21..0x23 (signed: 0 Actual Size, 1 2x, 2 3x, -1 Off), transition = B+0x24 (1..10, page keeps it - 1), slot 0 "Full Screen" fixed; `PlayerCamera` reads them at stage start and on commit (MN-camera-settings-3, -4); built
- [x] 8. Actions, popups and sub-pages: Defaults, the save message when changed (not in a stage, as the other options pages), no sub-page; built
- [x] 9. Online, co-op, DLC and trial variants: no branch on the page; opened from the Settings list (main menu and pause) and the Grimoire's settings row; built
- [x] 10. Glyphs and help bar: frame hint per row / choice built. See PS3-camera-settings-2 for the confirmed A / B cells.
- [x] 11. Docs: this file (2026-11-29), FACTS lines, CAMERA.md pointer
- [x] 12. Render + test: camera_settings_test, camera_settings_render.gd (rows + zoom list, looked at 2026-11-29; the zoom pen nib touches the choice text, as the table puts the pen at the text x)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. The original `camera_settings.gd` used the shared legend offset and 25 px mlscv. It uses `MenuMarker` animations for the two transition arrows.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page class `OptionMenu_Camera`, 8-slot vtable per the shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon input, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront); methods match direct (no pimpl) `CreateCursor`, `CreateGauge`, `CreateMessage`, `UpdateMessage`, `CreateOpd`, `WaitOpd`, `DrawOpd`, `onSelect` `0x004eeda4`, `onUpdate`, `onDrawPaper`, `onDrawFront` = Xenon ctor + book texture group 4 (`camera_L0` / `camera_R0` = `CreateOpd` / `WaitOpd`) + input / update / draw; the slider = `BookMenu::Gauge` (`CreateGauge`) per the shared map. The legend mismatch is recorded below.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names `UpdateMessage` / `CreateMessage` = the per-choice description (our frame hint), `DrawOpd` = the camera picture draw. The `onDrawPaper` and `CreateMessage` bodies give the legend placement and font style.
  - [x] d. **CONFIRMED** [Camera legend](#camera-legend). The separate [DrawOpd read](#transition-arrows) confirms both animation IDs and the palette timer.

## Fix list

- [x] **PS3-camera-settings-2** (built and tested 2026-12-13, Godot `8842ae4`) Use the [Camera legend](#camera-legend) positions and font. At 720p the A / B cells start at (864, 608) and (1056, 608). Draw the labels at their existing anchors with native arrab 32 px in black. Test the cells and labels independently.

- [x] **PS3-camera-settings-1** Built in Godot `4f4221f`. PS3 `OptionMenu_Camera::CreateGauge` (`0x0042bbe0`) and Xenon `0x82425bb0` set up the [shared gauge](sound-settings.md#shared-gauge-drawing) at page +0x160. Width 368 gives 364 px travel at rate (transition - 1) / 9. The fill begins at (649, 371.5), track at (647, 382), head centre y 377. Verified with `camera_settings_test.gd` and the shared geometry checks in `sound_settings_test.gd`.

Sonnet builds these from this doc alone. Positions are 1080p (the exe adds (464, 144) for the left page or (1168, 144) for the right page to its tables and then multiplies by 2/3 into its 720p widget space; Godot draws 1080p x 2/3 as the other pages). CONFIRMED unless tagged.
- [x] **MN-camera-settings-1 (layout):** new page `CameraSettings` (same frame as `SoundSettings`: book page, frame hint, legend). Pictures: book textures camera_L0 at (464, 144) and camera_R0 at (1168, 144), top-left, own size (`0x823da0c8` with menu manager +0x294 / +0x298; slot order read 2026-12-27: name table `0x821d04f4` = camera_L0, camera_R0). Widgets (`0x82425d90`; widget scale is in the exe's 720p widget space: 0.8 = 1.2 in the 1080p-table convention of sound-settings.md; style = the second argument of `0x82370628`; all left aligned except the title):

| widget | text | style / scale | position (1080p) | colour |
|---|---|---|---|---|
| title | "Camera Settings" 16/332 | 0 / 0.8, centred | (784, 232) | black |
| row 0 | "Transition Time" 16/334 | 0 / 0.8 | (528, 315) | black |
| row 1 | "Customize Zoom" 16/343 | 0 / 0.8 | (528, 488) | black |
| slot labels | "1." "2." "3." "4." | 0 / 0.8 | (624, 552 / 616 / 680 / 744) | "1." grey (64, 64, 64), others black |
| slot 0 value | "Full Screen" 16/345 | 0 / 0.8 | (676, 552) | grey (64, 64, 64) |
| slot 1..3 values | by value: 0 "Actual Size" 16/347, 1 "2x" 15/3, 2 "3x" 15/4, -1 "(Off)" 16/348 | 0 / 0.8 | (676, 616 / 680 / 744) | black |
| slot 1..3 red copies | same text | 0 / 0.8 | (675, 615 / 679 / 743) | red, shown only for the slot under the cursor in state 3 |
| row 2 | "Defaults" 12/17 | 0 / 0.8 | (640, 856) | black |
| row 3 | "Done" 12/19 | 0 / 0.8 | (640, 952) | black |
| zoom list title | "Zoom Level" 16/344 | 0 / 0.8 | (1376, 424) | black |
| zoom choices | "Actual Size", "2x", "3x", "(Off)" | 0 / 0.8 | (1376, 507 / 571 / 635 / 699) | black |
| zoom red copies | same texts | 0 / 0.8 | (1375, 506 / 570 / 634 / 698) | red, only the choice under the cursor in state 5 |
| OK / Back | 11/4, 11/5 | 1 / 1.0 | (1344, 952) / (1632, 952) | black |

Transition bar (`0x82425bb0`, the same bar class `0x823dfd08` as Sound Settings): x 647, y 376.5, length 368, colour 0xff6900ff (orange), fill = (transition - 1) / 9 (page value 0..9 x 0.1111). [Transition arrows](#transition-arrows) sit at (617, 361) and (1020, 361), draw order 2.0. Pens (`0x823dc9a0`, `0x82425ce8`): row pen at (512, 299), (512, 472), (624, 840), (624, 936) for rows 0..3 (table + (464, 144) - (16, 16)); slot pen at (600, 600 / 664 / 728) for slots 1..3 ((160, y) + (464, 144) - (24, 16)); zoom pen at (1376, 491 / 555 / 619 / 683); row pen always drawn, slot pen in states 3 and 5, zoom pen in state 5. Legend glyph cells are confirmed in [Camera legend](#camera-legend).
- [x] **MN-camera-settings-2 (input, `0x82424a08`, from the listing):** states +0xac: 0 build widgets, 1 wait for the arrow sprites, make the save message object, 2 rows, 3 slot list, 4 transition, 5 zoom list, 6 commit, 7 wait for the save message, 8 leave. Every frame first: nothing while a system message is up (`0x82400cf0`).
  - State 2 (rows +0xb0: 0 Transition Time, 1 Customize Zoom, 2 Defaults, 3 Done): up / down with repeat (`0x824452a0(1 or 0x11)` / `0x823dc528(2)`), wrap 0 <-> 3, SE kind 1, row pen moves. A: row 0 -> state 4, row 1 -> state 3 (both: SE kind 4, row pen effect `0x823dca50(-1)`); row 2 Defaults -> slot values {0 Actual Size, 2 3x, -1 Off}, transition page value 2 (= saved 3 = 0.3 s), changed texts + bar refresh, SE kind 4, stays in state 2; row 3 Done -> SE kind 4, pen effect, state 6. B -> SE kind 0, state 6.
  - State 3 (slot cursor +0xb4 0..2 = slots 1..3): up / down wrap 0 <-> 2, SE kind 1, slot pen moves; A -> state 5, SE kind 4, slot pen effect; B -> state 2, SE kind 0. The cursor is kept between visits (0 at open).
  - State 4 (transition, page value +0x134 0..9): left (`0x823dc528(3)`) when > 0 -> -1, right (`0x823dc528(4)`) when < 9 -> +1; both arrow timers := -1, the pressed side's := 0.15; bar fill; SE kind 2; no wrap. A -> state 2, SE kind 4; B -> state 2, SE kind 0 (B does not undo: the value changes at once and is committed on leaving).
  - State 5 (zoom cursor +0xb8 0..3 = Actual Size, 2x, 3x, (Off); kept between visits, 0 at open): up / down wrap 0 <-> 3, SE kind 1, zoom pen moves; A -> value = {0, 1, 2, -1}[cursor] (`0x821cc544`); any **other** slot already holding that value (not -1) becomes -1 (Off), the chosen slot gets it (`0x82425650`: the zoom levels in slots 1..3 are unique), texts refresh, SE kind 4, state 3; B -> state 3, SE kind 0, no change.
  - State 6 (commit): when slots 1..3 and the transition equal the copies taken at page open -> state 8; else wait for the save message object (`0x823dbc00`), then write B+0x21..0x23 = the slot values (outside -1..3 -> -1) and B+0x24 = page value + 1 (only if 1..10) and run the save message (state 7, waits for its done byte +0x10) -> state 8.
  - State 8: leave to the previous page (+0x84), SE kind 6.
- [x] **MN-camera-settings-3 (hint text, `0x82424a08` tail):** the frame hint (+0x12c, `0x823dc740`) changes when +0x130 changes: 0 (state 2 row 0 and at open) "Set the amount of time it takes to switch cameras." 16/335; 1 (row 1 and the whole of state 3) "Set the type and order of camera switching." 16/336; 2 (row 2) "Restore the default settings." 12/181; 3 (row 3) "Accept these settings and exit." 12/180; state 5 = 4 + zoom cursor: 4 "Display the game at native resolution." 16/352, 5 "Display the game at 2 times native resolution." 15/5, 6 "Display the game at 3 times native resolution." 15/6, 7 "Choose this if not registering a camera." 16/353. State 4 keeps hint 0.
- [x] **MN-camera-settings-4 (camera reads the save):** `PlayerCamera.slots` = [FULL, B+0x21, B+0x22, B+0x23] (signed bytes; FULL = 3 is B+0x20 and never edited) and `PlayerCamera.transition` = B+0x24 (seconds = x 0.1, CAMERA.md), read from `SaveData.current()` at stage start and again when the page commits (the exe camera reads the options block itself at each switch, so a change made from the pause is used by the next R3 switch). The exe save loader (`0x82476de0`) accepts only slots -1..3 and transition 1..10 (CAMERA.md; its handling of other values was not re-read here: keep the defaults then, INFERRED). Add `SaveData.camera_slot(i)` / `camera_transition()` and drop the "INFERRED split" note on `O_CAMERA` (CONFIRMED by this page: 0x20 fixed 3, 0x21..0x23 slots 1..3, 0x24 transition).
- [x] **MN-camera-settings-5 (entry):** the Settings list row "Camera Settings" (page 0x38 -> 0x3a, settings-list.md) opens it, from the main menu and from the pause; B / Done returns to 0x38. Test `tests/ui/camera_settings_test.gd` (rows, unique zoom swap, transition clamp, Defaults, commit only when changed, hint per state) + `tests/tools/camera_settings_render.gd`.

## Camera legend

**CONFIRMED (2026-12-13).** PS3 `OptionMenu_Camera::onDrawPaper` calls `BookMenu::DrawAccept_Paper` and `DrawCancel_Paper` at `0x004a4900` and `0x004a4914`. Their coordinates are (1296, 912) and (1584, 912). Xenon `0x824257a0` calls `0x823da2d0` at `0x824259ec` and `0x82425a30`. Register r6 points first to stack +0x70 and then +0x60. Both use right page x 1168 plus 128 or 416 and y 912 (`0x828fc388`, `0x821c0708`, `0x821cbb04`, `0x821e038c`). The source rectangles are (0, 32) to (48, 80) and (48, 32) to (96, 80). The cells start 48 px left and 40 px above their labels in 1080p coordinates.

PS3 `CreateMessage` selects font style 1 for indices 5 and 6 at `0x003fa008` and calls `BmpString::SetScale` at `0x003fac28` with both axes effectively 1. Xenon `0x82425d90` uses the last two IDs in `0x821cc578` (11/4 and 11/5), passes style 1 to `0x82370628` and writes 1.0 (`0x82102fdc`) to both scale fields. These English labels use native arrab 32 px at 720p. Their black text anchors stay at (1344, 952) and (1632, 952) times 2/3.

## Routines (Opus read 2026-11-29)
| Routine | What it does |
|---|---|
| `0x824244f0` ctor | group 4 load, page fields: +0x134 transition - 1, +0x138..+0x140 slots 1..3 from B+0x21..0x23, copies at +0x144..+0x150; calls layout + pens |
| `0x82425d90` | widgets (tables `0x82926558` / `0x82926570` / `0x829265a0` / `0x829265d8` / `0x829265f0`, filled by the static inits `0x82810ef8`..`0x82811258` from `0x828fc394`..; text ids `0x821cc554` / `0x821cc578` / `0x821cc594`), frame hint |
| `0x82425ce8` / `0x82425bb0` / `0x82426600` | three pens / transition bar / two arrow sprites `ui_obj00` |
| `0x82424a08` input | state machine above (Ghidra drops states 4 / 6 / 7 / 8: the `mtctr` + `bdzf` chain at `0x82424a90`; read from the listing) |
| `0x824248f8` update | page shown flags +0xa4 / +0xa5, pen updates, bar, save message |
| `0x824257a0` draw | widget visibility (red copies by state), pictures, A / B cells, pens, bar, arrows |
| `0x82425b38` | frame hint + save message draw |
| `0x82425650` | zoom choice apply (unique values) |

## Transition arrows

Godot `9be8216` implements these rules. `camera_settings_test.gd` covers idle, both endpoints, the middle, zero timer and expiry.

**CONFIRMED 2026-12-13.** Xenon `0x82426600` allocates two ui_obj00 sprites. `0x82424c24` through `0x82424c64` select looping animation IDs 10 and 12. The left loop uses frames 8, 9, 10, 11, 10, 9 and the right uses 12, 13, 14, 15, 14, 13. Each frame lasts four ticks.

PS3 `OptionMenu_Camera::DrawOpd` (`0x0044c658`, `0x0044c7c8`) and Xenon `0x82425aa4` through `0x82425b30` draw both arrows. Outside state 4 both freeze. In state 4 the left advances above 0 and the right advances below 9. The direction argument passes through `0x823dad28`, `0x823d7078` and `0x823d3330` to the time increment at `0x823d3404` (PS3 `MagicOPD::GetAnimationTexture`, `0x001b8e54`). A frozen arrow retains its phase.

A successful step resets both timers to −1 and sets the pressed side to 0.15 s (`0x82425318` through `0x82425334`). After subtracting elapsed time, `0x82425528` through `0x82425568` write 2 for a nonnegative timer and 0 otherwise. The low byte of the halfword at `+0x54` selects the palette row at `+0x55` (`0x823d71ac`, `0x82471744`).
