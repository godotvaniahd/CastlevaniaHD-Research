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
- [x] 2. Layout: widget table below, built (render looked at against menus_help_01.jpg); title x 816 CONFIRMED 2026-12-03 (static init, see Layout)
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
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED / by eye: lines marked in the doc ('by eye / INFERRED / ours / not built'); shipped the exe layout in `HelpOptions` with ours rows where marked.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page class `OptionMenu_Root`, 8-slot vtable per the shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon input, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront); methods match `Internal::Initialize / createText / createCursor / setCursor / updateCursor / Select / Update / DrawPaper / DrawFront / drawCursorPaper / createDialog / destroy*` = Xenon page 0x34 (ctor `0x82426c78`): list with pen cursor, plus a popup (`createDialog`, `BookMenu::Dialog`) which the doc should compare with any confirm popup on this page (INFERRED; the Xenon dialog branch is not named in this doc). CLEAN (role match, `setNewMenu` id table unread).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names `OptionMenu_Root::onSelect` `0x0046b150`, `onUpdate` `0x0049de6c`, `onDrawPaper` `0x00481d44`, `onDrawFront` `0x00446f78`; `createDialog` hints at a popup on Root worth reading in Xenon (roadmap candidate, not a mismatch).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** the by-eye / INFERRED lines stay open (names, no values); the `createDialog` popup question goes to the Xenon side, not a demo question. Left open.

## Widget table as data (read 2026-12-04, Opus; CONFIRMED)
- Layout `0x82427790` walks **14** widgets (loop end 0x70 / 8): ids `0x821cc364`, style `0x821cc39c`, xy `0x828fc598`, scale `0x828fc608`, align `0x821cc3d4`, tracking `0x821cc40c`. Record layout as every page table (shared-widgets.md section 11): six parallel arrays indexed by widget k: text id u32 (cat << 16 | index) at ids + 4k, font style u32 (0 mlscv, 1 arrab) at style + 4k, alignment u32 (0 left, 1 centre, 2 right) at align + 4k, tracking s32 at tracking + 4k (x the font unit: style 0 `0x821cba8c`, else `0x821cba90`, through `0x823dc5c0`), position f32 x, y at xy + 8k, scale f32 x, y at scale + 8k (1080p; the loop multiplies by 2/3 `0x821db770`).
- Static-init patch: **widget 1 x = 816**: the image holds 0; init `0x82811db0` copies `[0x82926758]` into xy + 8, and init `0x82811ce0` sets `[0x82926758]` = (1168 (`0x828fc588`) + 464 (`0x821dd55c`)) x 0.5. No other code outside the page writes into the arrays (scan of every lis + D-form reference into the xy / scale ranges: only the page code and these inits). The PE values equal the table below.

## Layout and input (Opus read 2026-11-28; CONFIRMED unless tagged)
Widget table (`0x821cc364` text ids, `0x821cc39c` style, `0x828fc598` positions, `0x828fc608` scales, `0x821cc3d4` alignment, `0x821cc40c` tracking; 1080p, x 2/3 in Godot):

| # | text | position | scale | align | tracking |
|---|---|---|---|---|---|
| 0 | frame hint (set per row by `0x824279e0`): 16/537 "View instructions on how to play.", 16/193 "View the game's controls.", 16/538 "Change various game options.", 16/573, 16/574 (the compendium hints) | (960, 87) | 1.4 | centre | 0 |
| 1 | "Help & Options" 16/273 | (816, 575), `+0x7c` = 1: x is 0 in the PE table and set at boot by the static initializer `0x82811db0` = [`0x82926758`] = (1168 + 464) / 2 = 816 (CONFIRMED 2026-12-03; matches the earlier measurement on menus_help_01.jpg) | 1.5 | centre | -100 (-3.6 px) |
| 2..6 | How to Play 16/434, Controls 16/237, Settings 16/236, Monster Compendium 16/52, Item Compendium 16/7 (black) | (1300, 470 + 64 k) | 1.2 x 1.4 | left | 0 |
| 7..11 | red copies of 2..6, visible only on the cursor row (`0x82427590`) | (1299, 469 + 64 k) | 1.2 x 1.4 | left | 0 |
| 12 / 13 | OK 16/287 / Back 16/294 | (1354, 840) / (1594, 840) | 1.0 | left | 0 |

- Page pictures `play_L0` / `play_R0` (book +0x1c4 / +0x1c8) at (464, 144) / (1168, 144), scale 1.1 passed to `0x823da0c8`. Legend cells: ranktex_0 (0, 32)-(48, 80) and (48, 32)-(96, 80) drawn at (1300, 803) and (1540, 803).
- Pen nib at the cursor row widget - (20, 20) (`0x824279e0`, `0x820f8cdc`).
- Start row from the previous page (`0x82426ff8`): 0x35 -> 0, 0x37 -> 1, 0x38 -> 2, 0x19 -> 3, 0x1d -> 4, else 0.
- Input `0x82427100` (nothing while a lobby popup is up): up (buttons 1 / 0x11, repeat) -1 wrapping to 4, down +1 wrapping to 0, SE kind 1 on a change. A (button 0xd): row 1 -> SE kind 4 and the controls overlay object `0x825a8570` (sub-state 1 until it ends; B closes it through its `+0x28c`); rows 3 / 4 in the trial -> "Not available in the trial." 16/290 type 3 popup at (256, 70), SE kind 3; else SE kind 4, page turn (`0x823dca50(-1)`) to [0x35, 0x37, 0x38, 0x19, 0x1d][row], SE kind 6 when the turn ends. B (0xe): SE kind 0 + 6, next page 0x27 (main menu), or page 1 (the book closes) when `0x8291d9c8` flag bit 6 is set (in a stage), then texture group 8 is released.
- In a stage (pause row 1, pause.md): the pause panel shrinks at 24 / s, the book opens on this page; when it closes the panel grows back at 24 / s.

## Fix list
- [x] **MN-help-options-1 (table as data, 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** Test: `help_options_test` (table title / scale / tracking), render unchanged. add to `tools/menu_tables.mjs` PAGES `help_options: { ids: 0x821cc364, style: 0x821cc39c, xy: 0x828fc598, scale: 0x828fc608, align: 0x821cc3d4, tracking: 0x821cc40c, n: 14, patch: { 1: 816 } }` (page 0x34, widgets `0x82427790`, init `0x82811db0`), rebuild `assets/json/menus/help_options.json`, and let `help_options.gd` read widgets 0..13 through `MenuWidgetTable` for page 0x34 (title, rows 2..6, red copies 7..11, OK / Back 12 / 13) instead of the hand constants; its header comment "x MEASURED / routine unread" becomes "static init `0x82811db0`". The Settings list page 0x38 keeps its own table (settings-list.md). Test: `help_options_test` + the render unchanged.
