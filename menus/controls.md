# Controls ("Current Button Settings")
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Opus RE pass 1: 2026-11-28.

| Field | Value |
|---|---|
| Page id(s) | 0x37 (page id listed by Help & Options; the row itself spawns the overlay object below) |
| Ctor / vtable (exe) | overlay object 0x825a8570 (vt 0x821f4414: init 0x825a8738, release 0x825a8850, update 0x825a8938, draw 0x825a9348, button lookup 0x825a9260); separate [book page 0x37](#controls-book-page-0x37) vt 0x821e8f68, text builder 0x824269c0 |
| Godot today | `godot/godot/ui/menus/controls_overlay.gd` (`ControlsOverlay`), from Help & Options row 1 |
| Test | tests/ui/help_options_test.gd (Controls part), tests/tools/controls_overlay_render.gd |
| M3 task file | M3/08 |
| Back prompt | [Xbox quad and texture coordinates](#back-prompt) confirmed |

## Checklist
- [x] 1. Page and class: overlay object, not a book page (Help & Options 0x82427100 row 1 builds it, size 0x350, handle +0x4c)
- [x] 2. Layout: see [Back prompt](#back-prompt) for the B cell's vertical placement
- [x] 3. Texts and fonts: 15 texts below, font 1 (arrab) scale 1.5, title 2.25
- [x] 4. Cursor and input: no cursor; B (the page sets +0x28c) starts the fade out
- [x] 5. Transitions and timings: alpha 0 -> 255 at 1328.125 / s (0.19 s), the same back on B
- [x] 6. Sounds: SE kind 4 on open (the Help & Options row), none on close
- [x] 7. Data shown and source: the save button map S+0x1018..0x1020 (Controller Settings) decides which action text each button label shows
- [x] 8. Actions, popups and sub-pages: none
- [x] 9. Online, co-op, DLC and trial variants: none
- [x] 10. Glyphs and help bar: B cell of err_card0 + Back; the frame hint stays "View the game's controls."
- [x] 11. Docs: this file, FACTS
- [x] 12. Render + test: help_options_test, controls_overlay_render.gd (looked at against menus_help_controls_01.jpg 2026-11-28)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** The original build centred B on the Back line. The [quad read](#back-prompt) resolves the position.
  - [x] b. The PS3 class `OptionMenu_Control` matches the separate Xbox book page. The Help & Options action creates a different overlay object. The two paths have distinct Back prompt positions.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names, `OptionMenu_Control::onSelect` `0x0042bf34`, `onUpdate` `0x00420eb0`, `onDrawPaper` `0x004243a4`, `onDrawFront` `0x0043e214`; `redrawText` = the per-button text refresh. The B cell quad y is a value, not in symbols.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** Updated 2026-12-13. Xenon quad and PS3 layout checked separately in [Back prompt](#back-prompt).

## Layout and behaviour (Opus read 2026-11-28; CONFIRMED unless tagged)
- Picture `data/menu/controller00.dds` (976 x 656: parchment panel, pad drawing and the leader lines in one picture), scale 1.5 about its centre at (1180, 610) (`0x821f96a0`) = top-left (448, 118), size 1464 x 984 (1080p). Picture and texts share the alpha `+0x244`.
- Labels (`0x825a8938`): screen = picture pixel x 1.5 + (448, 118) (`0x821c67c8`, `0x82103894`, `0x821dfd94`), the y is the text bottom; font 1, scale 1.5 (title 2.25, `0x821da874`); alignment 0 left, 1 centred (x - w / 2), 2 right (x - w).

| # | picture (x, y) | align | text |
|---|---|---|---|
| 0 | (236, 332) | right | Move 16/206 |
| 1 | (376, 459) | right | Open menu 16/232 |
| 2 | (461, 492) | centre | Adjust camera 12/23 |
| 3 | (662, 347) | left | action on B |
| 4 | (640, 283) | left | action on X |
| 5 | (641, 238) | left | action on Y |
| 6 | (349, 126) | right | action on Back |
| 7 | (461, 536) | centre | Press to change screen size 16/363 |
| 8 | (326, 169) | right | action on LT |
| 9 | (310, 217) | right | action on LB |
| 10 | (658, 435) | left | action on A |
| 11 | (459, 54) | centre, scale 2.25 | Controls 16/237 |
| 12 | (604, 170) | left | action on RB |
| 13 | (596, 123) | left | action on RT |
| 14 | (675, 590) | left | Back 16/294 |

- "Action on button n" (`0x825a9260`): the save byte S+0x1018 + row that holds n names the text: rows Attack 1 16/28, Attack 2 16/40, Personal Skill 16/224, Hunter Skills 16/226, Jump 16/215, Use item 16/360, Back-dash 16/225, Confirm action 16/361, Phrases 16/362 (no match: "Move"). With the default map the labels read as the capture.
- B cell at (1410.5, 957), including transparent padding. See [Back prompt](#back-prompt).
- States `+0x1c`: 0 wait for the textures, 1 alpha += 1328.125 dt (`0x821039ec`) to 255 (`0x821ddf30`), 2 shown until `+0x28c` (Help & Options sets it on B), 3 alpha back to 0, then `+0x28b` / `+0x28a` end the object and the page list takes input again.

## Back prompt

**CONFIRMED 2026-12-13.** Godot `cac062a` uses the Xbox card for B. `help_options_test.gd` covers the source, destination and alternate prompt centre. Xbox `0x825a8774` loads err_card0 into the handle at `+0x3c`. The draw at `0x825a97c4` uses that 1120 × 448 texture.

- `0x825a9890` through `0x825a991c` pass x = −560 to −512 and y = 224 − 400 = −176 with second y = −248. The quad helper at `0x82473aa0` / `0x82473ba4` reflects the second y about the first, giving −104.
- `0x825a99a4` calls `0x823ddd48` with π. The X rotation negates y, then `0x825a9bd4` adds (1970.5, 853) from `0x821f9690`. The resulting rectangle spans x 1410.5 to 1458.5 and y 957 to 1029 in 1080p coordinates. The VMX128 listing confirms the same transform as the controller picture.
- `0x825a9924` through `0x825a998c` overwrite UVs. U spans 48/1120 to 96/1120 and V spans 5/6 to 1. The bottom 48 texture rows contain the button. The transparent rows above explain why centring a square on the text put it too high.

PS3 `OptionMenu_Control::onDrawPaper` at `0x0042448c` calls `BookMenu::DrawCancel_Paper` (`0x001bf234`) with Back minus (54, 37). Its label is at (820, 985) in a different page layout. Use the Xbox quad for the Xbox B prompt and retain dynamic prompts for other bindings.

## Controls book page 0x37

**CONFIRMED 2026-12-20.** Xbox Help & Options intercepts row 1 in `0x82427100` and creates the overlay. The book factory can also build a separate Controls page. At `0x82419104..20` it stores the offscreen slot at body +0x44, looks up the texture at +0x48 and calls `0x824269c0`. The latter builds 17 widgets from IDs at `0x821cc498`, positions at `0x828fc438` and scales at `0x828fc4c0`. It applies the frame hint and calls `0x82426b40`. That routine reads nine binding bytes starting at save +0x1018. Each byte selects the destination widget through the array [6, 7, 8, 9, 4, 5, 2, 3, 10].

| Vtable 0x821e8f68 | Xbox target | Behaviour |
|---|---|---|
| +0x00 | `0x824266c8` | Destructor |
| +0x04, +0x08 | `0x823d9f48`, `0x823d8b20` | Shared page methods |
| +0x0c | `0x82426768` | B requests the previous page from +0x84 with argument 1 and plays sound kinds 0 and 6. PS3 Select reads +0x84 at `0x4053e0` and writes the pair at `0x4053e8..ec`. |
| +0x10 | `0x82426818` | Copies the open flag to +0x4c. The front flag +0x4d also checks leaving and page progress at 0.2 and 0.8. |
| +0x14 | `0x824268b0` | Paper pass sets widget visibility and draws Back at (820 − 54, 985 − 37), matching PS3 `0x42448c`. |
| +0x18 | `0x824269a0` | Front pass uses the texture at +0x48 when +0x4d is set. |

## Label height (2026-12-28, order 37)
- Image matching of 15 labels against `docs/ref/menus/menus_help_controls_01.jpg`, with the pad drawing as zero: all labels 11 px (720p) lower than the label points, the title 12 px. Built: 16 px (1080p) + 1 font px (`TEXT_DROP`). **INFERRED (measured):** the code gives only the 1 font px (line top = y - (0x10 + 0x11 byte = 30) x scale); where the 16 px come from is open. "Back" stands level with its button this way.
