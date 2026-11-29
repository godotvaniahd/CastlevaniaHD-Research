# Help & Options
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Opus RE pass 1: 2026-11-28 (page 0x34; Settings list 0x38 in settings-list.md).

| Field | Value |
|---|---|
| Page id(s) | 0x34 |
| Ctor / vtable (exe) | 0x82426c78 |
| Godot today | `godot/godot/ui/menus/help_options.gd` (`HelpOptions`): exe layout, from the main menu and the pause menu (in-stage book); Controls = `ControlsOverlay`, How to Play = `HowToPlay` |
| Test | tests/ui/help_options_test.gd, tests/ui/pause_menu_test.gd (in-stage), tests/tools/help_options_render.gd |
| M3 task file | M3/08 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [x] 1. Page and class: ctor 0x82426c78 (vt 0x821e8f84), data 0x60 B: +0x38 pen, +0x3c player, +0x44 cursor, +0x48 shown, +0x4a leaving, +0x4c controls overlay handle, +0x54 sub-state, +0x5c lobby popup; setup 0x82426ff8, layout 0x82427790, input 0x82427100, draw-prep 0x82427590, cursor 0x824279e0
- [x] 2. Layout: widget table below, built (render looked at against menus_help_01.jpg); title x MEASURED (see Layout)
- [x] 3. Texts and fonts: ids below, all mlscv (style 0)
- [x] 4. Cursor and input: up / down with repeat, wrap 0 <-> 4; A / B below
- [x] 5. Transitions and timings: A = pen check then page turn (shared book); in a stage the pause panel shrinks / grows at 24 / s around the book
- [x] 6. Sounds: move kind 1, A kind 4 then kind 6 after the turn, B kind 0 + 6, trial refusal kind 3 (trial out of scope)
- [x] 7. Data shown and source: static texts only
- [x] 8. Actions, popups and sub-pages: Settings (own page 0x38, settings-list.md), Monster / Item Compendium, Controls overlay (controls.md) and How to Play (how-to-play.md) built; B -> main menu row 2, or in a stage the book closes and the pause panel returns
- [x] 9. Online, co-op, DLC and trial variants: trial only (S+0x4b50): compendium rows grey (128, 128, 128) and refused with 16/290 type 3 (out of scope, DECISIONS); nothing online-specific
- [x] 10. Glyphs and help bar: A / B cells + OK / Back (below); frame hint per row
- [x] 11. Docs: this file, FACTS
- [x] 12. Render + test: help_options_test, pause_menu_test, help_options_render.gd (looked at 2026-11-28)

## Layout and input (Opus read 2026-11-28; CONFIRMED unless tagged)
Widget table (`0x821cc364` text ids, `0x821cc39c` style, `0x828fc598` positions, `0x828fc608` scales, `0x821cc3d4` alignment, `0x821cc40c` tracking; 1080p, x 2/3 in Godot):

| # | text | position | scale | align | tracking |
|---|---|---|---|---|---|
| 0 | frame hint (set per row by `0x824279e0`): 16/537 "View instructions on how to play.", 16/193 "View the game's controls.", 16/538 "Change various game options.", 16/573, 16/574 (the compendium hints) | (960, 87) | 1.4 | centre | 0 |
| 1 | "Help & Options" 16/273 | (0, 575), `+0x7c` = 1: placed by a routine not in the decompile; drawn centred on play_L0 (x 816, MEASURED on menus_help_01.jpg) | 1.5 | centre | -100 (-3.6 px) |
| 2..6 | How to Play 16/434, Controls 16/237, Settings 16/236, Monster Compendium 16/52, Item Compendium 16/7 (black) | (1300, 470 + 64 k) | 1.2 x 1.4 | left | 0 |
| 7..11 | red copies of 2..6, visible only on the cursor row (`0x82427590`) | (1299, 469 + 64 k) | 1.2 x 1.4 | left | 0 |
| 12 / 13 | OK 16/287 / Back 16/294 | (1354, 840) / (1594, 840) | 1.0 | left | 0 |

- Page pictures `play_L0` / `play_R0` (book +0x1c4 / +0x1c8) at (464, 144) / (1168, 144), scale 1.1 passed to `0x823da0c8`. Legend cells: ranktex_0 (0, 32)-(48, 80) and (48, 32)-(96, 80) drawn at (1300, 803) and (1540, 803).
- Pen nib at the cursor row widget - (20, 20) (`0x824279e0`, `0x820f8cdc`).
- Start row from the previous page (`0x82426ff8`): 0x35 -> 0, 0x37 -> 1, 0x38 -> 2, 0x19 -> 3, 0x1d -> 4, else 0.
- Input `0x82427100` (nothing while a lobby popup is up): up (buttons 1 / 0x11, repeat) -1 wrapping to 4, down +1 wrapping to 0, SE kind 1 on a change. A (button 0xd): row 1 -> SE kind 4 and the controls overlay object `0x825a8570` (sub-state 1 until it ends; B closes it through its `+0x28c`); rows 3 / 4 in the trial -> "Not available in the trial." 16/290 type 3 popup at (256, 70), SE kind 3; else SE kind 4, page turn (`0x823dca50(-1)`) to [0x35, 0x37, 0x38, 0x19, 0x1d][row], SE kind 6 when the turn ends. B (0xe): SE kind 0 + 6, next page 0x27 (main menu), or page 1 (the book closes) when `0x8291d9c8` flag bit 6 is set (in a stage), then texture group 8 is released.
- In a stage (pause row 1, pause.md): the pause panel shrinks at 24 / s, the book opens on this page; when it closes the panel grows back at 24 / s.
