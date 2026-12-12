# Screen Settings + save prompts
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Opus RE pass 1: 2026-11-29 (ctor, layout, input, draw, value text; the save prompts traced to their owner): everything on the page is read; fix list MN-screen-settings-1..4 below. **Built** (Sonnet build 2026-11-29 (godot `f12fd77`); tests + renders, not seen in play).

**The save prompts are not part of this page.** "Create save data now?" (16/404), "Overwrite data?" (16/591), "Unable to save because there is not enough free space." (16/389), "No storage device is selected." (16/391), "Unable to save because no storage device is selected. Are you sure?" (16/601) and "Any unsaved data will be lost. Are you sure?" (16/401, after No on 16/591) all belong to the save message object `0x823dbcc0` (request `0x823dbc00`), read 2026-11-28 in [save-popups-notices.md](save-popups-notices.md) and **built** as `SaveMessage` (MN-save-popups-notices-1, PC has no storage-device step, so only "Create save data now?" and the write failure 16/389 can show). The old inventory line put them under 0x39 because their text ids sit next to 16/358. Callers of the request (`0x823dbc00`, CONFIRMED by `blx.py` 2026-11-29), each with its own save message object: Controller Settings `0x823e6eb0`, Grimoire `0x823edaa8`, Sound Settings `0x823f0158`, Window Settings `0x823f5108`, Results `0x8241e600`, Camera Settings `0x82424a08`, Screen Settings `0x82427ea0`, Shop top `0x82436c38` (Exit Shop after a trade), main menu `0x8243dee8` (after the Storage Device pick, console only). In Godot every one of these that exists goes through `SaveMessage` (results_screen, shop, grimoire, controller / sound / camera settings), so the "no Create save data now? box" partials of Results and Shop are done.

| Field | Value |
|---|---|
| Page id(s) | 0x39 |
| Ctor / vtable (exe) | ctor `0x82427bd8` (also `0x82419f88(5)` = book texture group 5 = screen_l0 / screen_r0), vtable `0x821e8fa0`: dtor `0x82427ca8` (`0x8241a118(5)`), input `0x82427ea0`, update `0x82427db8`, draw `0x824284e0`, draw 2 `0x82428740` (frame hint + save message popup) |
| Godot today | `ui/menus/screen_settings.gd` (`ScreenSettings`), from the Settings list and the Grimoire; `SaveData.member_windows()`; the HUD comrade markers read the byte every update (`Hud.markers_enabled()`) |
| Test | `tests/ui/screen_settings_test.gd`; render `tests/tools/screen_settings_render.gd` (compared with `menus_screen_01.jpg`) |
| M3 task file | M3/08, M3/09 |
| Built from guesswork | nothing |

## Checklist
- [x] 1. Page and class: read (table above, Routines below); built 2026-11-29
- [x] 2. Layout: 7 widgets, pictures screen_l0 / screen_r0, two arrows, pen, A / B cells (MN-screen-settings-1); built 2026-11-29
- [x] 3. Texts and fonts: ids below (mlscv rows, arrab OK / Back); built 2026-11-29
- [x] 4. Cursor and input: states 0..6, rows Member Windows / Defaults / Done, the On / Off toggle (MN-screen-settings-2); built 2026-11-29
- [x] 5. Transitions and timings: arrow anim 0.15 s, pen check, leave through the save message; built 2026-11-29
- [x] 6. Sounds: kinds 1 move, 2 toggle, 4 A, 0 B, 6 leave; built 2026-11-29
- [x] 7. Data shown and source: Member Windows = save B+0x25 (options +0x103d), On / Off; it enables the HUD comrade markers (FACTS, HUD.md) (MN-screen-settings-3); built 2026-11-29
- [x] 8. Actions, popups and sub-pages: Defaults (On), the save message on leaving when changed; the save prompts belong to the save message (above, built); no sub-page
- [x] 9. Online, co-op, DLC and trial variants: no branch on the page; opened from the Settings list 0x38 (main menu and pause); built 2026-11-29
- [x] 10. Glyphs and help bar: frame hint per row, OK / Back legend with A / B cells read; built 2026-11-29
- [x] 11. Docs: this file (2026-11-29), FACTS lines, PAGE_INVENTORY corrected
- [x] 12. Render + test: `screen_settings_test` (2026-11-29, OK), render looked at
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** none: 'Built from guesswork' says nothing; no INFERRED / INFERRED items in the doc. The save prompts are a separate object, not on this page.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page class `OptionMenu_ScreenSetting`, 8-slot vtable per the shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon input, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront); methods match direct `CreateCursor`, `CreateMessage`, `UpdateMessage`, `CreateOpd`, `WaitOpd`, `DrawOpd`, `onSelect` `0x004e8430`, `onUpdate` `0x0047fd08`, `onDrawPaper` `0x00479fa4`, `onDrawFront` `0x0043d9d0` = Xenon ctor `0x82427bd8` + texture group 5 (`screen_l0` / `screen_r0`), input `0x82427ea0`, update `0x82427db8`, draw `0x824284e0`, draw 2 `0x82428740`; no gauge on the PS3 class (matches: this page has choices, not a slider). CLEAN. The PS3 page exists, so it is not PC-only.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names only (`CreateMessage` / `UpdateMessage` = the description line). The save prompts (16/404 etc.) have no class here: they are not `OptionMenu_*`; `BookMenu::AutoSave` is the save indicator only, `BookMenu::Dialog` the popup. No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** no INFERRED item here; nothing to settle.

## Fix list
Sonnet builds these from this doc alone. Positions are 1080p (tables `0x828fc6c4..` copied by the static inits `0x82812560` / `0x828125b0`, multiplied by 2/3 at creation as on the other pages). CONFIRMED unless tagged.
- [x] **MN-screen-settings-1 (layout):** new page `ScreenSettings` (same frame as `CameraSettings`). Pictures: book textures screen_l0 at (464, 144) and screen_r0 at (1168, 144), top-left, own size, order 1.0 (`0x823da0c8` with book slots +0x29c / +0x2a0; assets `assets/ui/menu/screen_L0.png` / `screen_R0.png`). Widgets (`0x82428850`; ids `0x821cc318`; all black (0, 0, 0)):

| widget | text | style / scale | position | align |
|---|---|---|---|---|
| 0 | "Screen Settings" 16/437 | 0 mlscv / 1.2 | (784, 229) | centre |
| 1 | "Member Windows" 16/341 | 0 / 1.2 | (528, 440) | left |
| 2 | "Defaults" 12/17 | 0 / 1.2 | (640, 638) | left |
| 3 | "Done" 12/19 | 0 / 1.2 | (640, 734) | left |
| 4 | value: "On" 12/183 when the value is not 0, else "Off" 12/182 (`0x82428468`) | 0 / 1.2 | (824, 522) | centre |
| 5 / 6 | "OK" 11/4, "Back" 11/5 | 1 arrab / 1.5 | (680, 948) / (936, 948) | left |
| hint | frame hint widget (+0xe0), starts as 16/358 | as the other pages | | |

  No red copies on this page. Arrows (`0x824284e0` tail, `ui_obj00.opd`, as Camera Settings): frame 10 at (669, 490) and frame 12 at (947, 490), order 2.0 (`0x823dad28`), drawn once both sprites are loaded; an arrow's timer (+0xec left, +0xf0 right) set to 0.15 s plays its anim (+0x54 = 2) while >= 0, else +0x54 = 0; timers count down by dt to -1. Pen (`0x823dc9a0`): at the row anchor - (16, 16): row 0 (512, 424), row 1 (624, 622), row 2 (624, 718) (anchors `0x82926874` = the widget 1 / 2 / 3 positions); drawn once made (+0xa8 bit 2). Legend glyph cells (`0x823da2d0` x 2, ranktex_0, order 1.0; read from the listing): A cell (0, 32)-(48, 80) at (624, 912), B cell (48, 32)-(96, 80) at (880, 912) (= label - (56, 36)). Widgets hide while the page is not shown (+0xa4).
- [x] **MN-screen-settings-2 (input, `0x82427ea0`):** states +0xac: 0 build (widgets, arrow sprites, pen; pen to row 0) -> 1 wait for the arrow sprites, set their frames 10 / 12, make the save message object (0x14 B) -> 2 rows, 3 value, 4 commit, 5 wait for the save message, 6 leave. Every frame first: nothing while a system message is up (`0x82400cf0`).
  - State 2 (rows +0xbc: 0 Member Windows, 1 Defaults, 2 Done): up (`0x824452a0(1 or 0x11)`) / down (`0x823dc528(2)`) with repeat, wrap 0 <-> 2, SE kind 1, pen moves. A: row 0 -> state 3, pen check `0x823dca50(-1)`, SE kind 4; row 1 Defaults -> value := 1 (On; text refresh only if it was Off), pen check `0x823dca50(2.0)`, SE kind 4, stays; row 2 Done -> pen check `0x823dca50(-1)`, SE kind 4, state 4. B -> SE kind 0, state 4.
  - State 3 (value): left or right (`0x823dc528(3 / 4)`) flips the value (+0xb8 ^= 1), both arrow timers := -1 and the pressed side's := 0.15, value text refresh, SE kind 2. A -> pen move, state 2, SE kind 4; B -> pen move, state 2, SE kind 0 (B does not undo: the value is kept and committed on leaving).
  - State 4: value == the copy taken at open (+0xb9) -> state 6; else wait until `0x823dbc00` accepts, write B+0x25 (options +0x103d) = value, state 5 -> wait for the save message busy byte (+0x10) -> state 6.
  - State 6: leave to the previous page (+0x84; owner +0x99 = 1), SE kind 6.
- [x] **MN-screen-settings-3 (hint, data, HUD):** hint per row (set when the row changes; state 3 keeps row 0's): row 0 "Choose whether to show or hide member windows while playing." 16/358, row 1 "Restore the default settings." 12/181, row 2 "Accept these settings and exit." 12/180. The value is B+0x25 (default 1, save loader as SAVE.md); `SaveData.member_windows()` getter / setter. The HUD comrade markers read it (exe: the marker update `0x825ada70` copies options +0x103d into marker +0x35, so a change from the pause applies once the page commits); Godot already does this (`Hud.markers_enabled()` each update): only the page's write is needed.
- [x] **MN-screen-settings-4 (entry, test):** the Settings list row "Screen Settings" (page 0x38 -> 0x39; enable the greyed row; start row 3 when coming back) from the main menu and the pause; B / Done returns to 0x38. Test `tests/ui/screen_settings_test.gd` (wrap, toggle by left / right, Defaults = On, B keeps the value, commit only when changed, hint per row, HUD markers off when Off) + render `tests/tools/screen_settings_render.gd` (compare `docs/ref/menus/menus_screen_01.jpg`).

## Routines (Opus read 2026-11-29)
| Routine | What it does |
|---|---|
| `0x82427bd8` ctor | group 5 load; page fields: +0x9c target slot, +0xa4 / +0xa5 shown, +0xa8 build flags (1 widgets, 2 pen, 4 arrows, 8 arrow frames set), +0xac state, +0xb0 / +0xb4 arrow sprites, +0xb8 value, +0xb9 copy at open (options +0x103d), +0xbc row, +0xc0 pen, +0xc4..+0xdc widgets 0..6, +0xe0 hint widget, +0xe4 last row, +0xe8 save message, +0xec / +0xf0 arrow timers (-1) |
| `0x82428850` | widgets + frame hint (16/358) |
| `0x82428a78` / `0x824287b8` | arrow sprites `ui_obj00` / pen |
| `0x82427ea0` input | states above |
| `0x82427db8` update | shown flags, pen update, save message update |
| `0x824284e0` draw | widget visibility, pictures, A / B cells, pen, arrows |
| `0x82428740` | frame hint + save message popup draw |
| `0x82428468` | value text On / Off (not in the decompile: read from the listing) |
