# Martial Arts ("Your Equipment")
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not (fully) built, or partly built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-11-27** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared draw rules (OPD origin, f1 not a scale, fonts, tracking): [grimoire-top.md](grimoire-top.md); slot icon frames and the button map: [equipment-pages.md](equipment-pages.md).

| Field | Value |
|---|---|
| Page id(s) | 0x14; alloc 0xa0, base `0x823d9de8`, body 0xe0 at page `+0x9c` |
| Ctor / vtable (exe) | ctor `0x823ec468` (also `0x82419f88(7)` = load book texture group 7 = marshall_l0 / marshall_r0, read 2026-11-27); vtable `0x821e8404`: dtor `0x823ec570` / `0x823ec5c8`, input vt+0xc `0x823ec678` -> `0x823ec8c8`, update vt+0x10 `0x823ec680`, draw-prep vt+0x14 `0x823ec778` -> `0x823ecae0`, draw vt+0x18 `0x823ec780`; init `0x823ec7a0`, widgets `0x823ecd20` (41), right page names `0x823ed0a0`, description + MP `0x823ed1c8`, commands `0x823ed2e0`, right icons `0x823ed418`; arts list `0x823e42b0`; command glyph `0x823ec348` |
| Caller | Grimoire 0x11 row 2 (A, only with a usable art; trial refused); B -> 0x11 param 1 |
| Godot today | `godot/ui/menus/martial_arts_page.gd` (`MartialArtsPage`, a `MenuFrame` layer over the Grimoire; built 2026-10-28 from V's Jonathan capture) |
| Test | `godot/tests/ui/martial_arts_page_test.gd`; render `godot/tests/tools/martial_arts_render.gd` |
| M3 task file | M3/12 |
| Built from guesswork | every position (measured on the capture), the command icons (`fx/surface/ui_btn0` art, per-character command tables reversed), MP hidden at 0, no hint text, no wrap, the description frame cut from frame 61, 15 right icons, rules drawn as lines |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| init | `0x823ec7a0` | arts list `0x823e42b0` into `+0xc4..` (count `+0xb8`), widgets, `p_ui_equip0` OPD (`+0xa4`), pen (`+0xa8`) on row `+0xb4` (0), description | `create`, `_ready` | CONFIRMED (body read 2026-12-13, M8/05 C.1): init = `0x82470c18(render slot)`, `0x82619bf0`, arts list into `+0xc4` (count `+0xb8`), widgets `0x823ecd20`, OPD `p_ui_equip0` (`+0xa4`, `+0x78` = 10), shared pen object (`+0xa8`, page render slot), pen placed on row `+0xb4` (0) at (name x - 20 `0x820f8cdc`, name y - 13 `0x821df7ac`), then the description; the ctor then sets `+0xd8` = (char == 1 = Soma) and runs the right names + description |
| arts list | `0x823e42b0` | items 2221..2320 (0x8ad..0x910) in id order with count nibble (save byte `+0x1400 + id`, high nibble) != 0 and equippable by the character (`0x823c98b0`); **stops after 5** | `Grimoire.martial_arts` | CONFIRMED (body read 2026-12-13: returns as soon as the count reaches 5, `4 < count`; Godot `ROWS_MAX` 5 `.slice(0, 5)` matches) |
| widgets | `0x823ecd20` | 41 widgets (table below), all black (0, 0, 0, 255); red copies (255, 0, 0, 255): tables `0x821d33fc` = widgets 7..11 and `0x821d356c` = 17..21; names `0x823c8d50` of each art into rows 2..6 (table `0x821d3344`) and red copies 7..11; description line rule (below); commands `0x823ed2e0` | `set_rows`, `_draw_pages` | CONFIRMED (body read 2026-12-13: the loop runs `0x148 / 8` = 41 times; x / y / scale / style / align / tracking of all 41 rows re-read from the image and equal the table below) |
| right names | `0x823ed0a0` | the 15 equipped names (slot order {0, 1, 12, 13, 8, 9, 10, 11, 2, 3, 5, 4, 6, 7, 14}, table `0x821d3624`) into widgets 25..39; item word = `S+0x1018 + (char x 15 + slot - 5) x 4`, 0 when char >= 16 | `_draw_pages` | CONFIRMED (body read 2026-12-13: words, order and the widgets 25..39 y = 323 + 48 k, x 1328 from the image table) |
| description | `0x823ed1c8` | widget 22 = art text `0x823c90c0(id)`; widget 23 = `"%s %d"` (`0x821e8384`) of "MP" 0x100263 and the MP cost `0x823ca298(kind index by thresholds 0x821d487c, local index 0x823c8be8)` (**always shown, also MP 0**: no zero test in the body) | `_draw_pages` | CONFIRMED (body read 2026-12-13; Godot `mp_text()` always shows) |
| commands | `0x823ed2e0` | per art: 5 step codes from table `0x821d3700[art index]` (art index = `0x823c8be8(id)` < 11, one table for all characters), each turned into one `convsym` font character by `0x823ec348`, the string into widget 12 + k (table `0x821d34b4`) and its red copy 17 + k | `command_frames`, `_layout_icons` | CONFIRMED (body read 2026-12-13: the 11 code rows re-read from the image equal Godot `STEPS`; `0x823ec348` listing: codes 0..3 = '7' '3' '1' '5', 4..7 = button byte `S+0x1018 + {1, 2, 6, 4}` -> 'A' 'B' 'X' 'Y' '_' '`' ']' '^' '<' (> 8 = ' '), 8 = '!', other = ' '). There are no per-character tables and no art outside the `convsym` font (style 6): the old "ui_btn0 art" wording is obsolete |
| input | `0x823ec8c8` | below | `MenuList`, `close` | CONFIRMED (body read 2026-12-13): **wraps** at both ends (row + 1 > count - 1 -> 0; row - 1 < 0 -> count - 1), SE 1 only when the row changed, A nothing, B = `+0x88` / `+0x8c` = 0x11 / 1, leaving flag, SE 0 then 6. The old "no wrap" tag meant the description, not the cursor |
| update | `0x823ec680` | OPD + pen update, `+0xbd` draw flag, `+0xbc` draw-prep flag (as the Grimoire top) | `MenuFrame` | CONFIRMED (body read 2026-12-13): the same two flag formulas as the Grimoire top (book `+0x98` / `+0x99`, page-turn objects 0.2 / 0.8, OPD first byte) |
| draw-prep | `0x823ecae0` | widget visibility = `+0xbc`; widget 28 (Enchant name) only for Soma; pictures, `ui_chara` art, B glyph, right icons, pen (only with >= 1 art), red copies of the cursor row | `_draw_pages`, `_ready` | CONFIRMED (body read 2026-12-13): `+0x2a8` at (464, 144), `+0x2ac` at (1168, 144) both f1 = 1.0 (`0x82102fdc`), `ui_chara` `+0x30c` at (1168, 144) f1 = 1.1, B glyph cell (48, 32)-(96, 80) at (754 - 54, 1010 - 37) f1 = 1.2, right icons f1 = 1.2 at x 1168 + 80, y 288 + 48 k (k = 3 only for Soma), pen drawn when count > 0, red copies where row == i |
| draw | `0x823ec780` | the widgets while `+0xbd` | `MenuFrame` | CONFIRMED (listing `ppcd.py` 2026-12-13): `if (+0xbd) 0x823da700(widget set `+0`, `+0xb0`)`, nothing else (no popup, no save job) |

## Checklist
- [x] 1. Page and class: page id, ctor, vtable, every routine (table above).
- [x] 2. Layout: every widget, picture, icon and glyph read and built at the exe 720p values (MN-martial-arts-1, 2026-11-27); stand-ins: the 7 defensive right icons are drawn like the others (they are part of the `+0x2ac` picture `marshall_r0`, read 2026-11-27: MN-martial-arts-6), the description wrap width (390 px) and its line-gap / y rule (`832 - lines x 1.5`, drawn for one line) were INFERRED: **body read 2026-12-13 corrects both** (no wrap width exists, pitch 28 px at 720p, y 832; PS3-martial-arts-1). **Closed 2026-12-24 (M8/06):** pitch and position built (PS3-martial-arts-1).
- [x] 3. Texts and fonts: hint 0x100217 in the hint bar, title, "Your Equipment", names mlscv x 1.0 tracking -100, commands `convsym` x 1.8 tracking +100, MP line always shown (built 2026-11-27, `martial_arts_page_test`).
- [x] 4. Cursor and input: up / down wrap with hold repeat, SE 1 only on a change, A silent (`confirm_se = -1`), B back (built 2026-11-27).
- [x] 5. Transitions and timings: B -> 0x11 param 1 (SE 0 + 6, page flip); Godot closes the layer (no page flip, shared animation roadmap M3/14) (MN-martial-arts-4). **Closed 2026-12-24 (M8/06):** pages that are modes of one frame turn the book now (`MenuFrame.turn_page`: forward into a sub-page, backward out of it, as next page param 0 / 1; `page_turn_test`, a turn looked at in a render); overlay pages already did.
- [x] 6. Sounds: move kind 1 (only when the row changed), B kind 0 then kind 6 (built 2026-11-27, test logs [0, 6]).
- [x] 7. Data shown and source: arts list capped at 5 (no character owns more than 5 usable arts in the data: Jonathan / Richter 5, Julius 2, Maria 1), commands from the exe step table for all 11 arts through the save button map, equipped names (built 2026-11-27).
- [x] 8. Actions, popups and sub-pages: none (a read-only page; A does nothing and plays nothing) (built 2026-11-27).
- [x] 9. Online, co-op, DLC and trial variants: the trial cannot open it (Grimoire refusal, built), the command buttons follow the button map (test: remapped Y slot -> "37X"), the Enchant name / icon only for Soma, DLC arts use the same 11-entry table.
- [x] 10. Glyphs and help bar: one B cell 32 px at (466.67, 648.67) with "Back" at (502.67, 673.33) (built 2026-11-27).
- [x] 11. Docs: this file; FACTS.md line 480 corrected (exe values) 2026-11-27.
- [x] 12. Render + test: `martial_arts_page_test` rewritten to the exe values (widget positions, command strings, wrap, SEs); `martial_arts_render.gd` looked at 2026-11-27 (Jonathan). Not compared with a Xenia capture of the new layout.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED items: input (no wrap), draw (widgets while `+0xbd`), update, plus 'built from guesswork' (every position measured on the capture, command icons from `ui_btn0` art, MP hidden at 0, no hint text, no wrap, description frame cut from frame 61, 15 right icons, rules drawn as lines). Shipped: `martial_arts_page.gd` as a MenuFrame layer over the Grimoire.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** agrees: page class `CampMenu_Martial` (0x14), 8-slot vtable per shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon vt+0xc, 5 onUpdate = vt+0x10, 6 onDrawPaper = vt+0x14, 7 onDrawFront = vt+0x18; all inherit MenuBase SetPos/SetColor). Methods match the doc's routines: `Internal::Initialize` / `SetData(Camp::CommonData*)`, `initList` = arts list `0x823e42b0`, `setText` = widgets / right names, `setCommand` = commands `0x823ed2e0`, `setExplanation` = description `0x823ed1c8`, `setCursor` / `updateCursor` / `drawCursorPaper`, `drawIconRightPaper` = the 15 right icons, `createOpd` / `waitOpd` = the `p_ui_equip0` OPD, `Select` / `Update` / `DrawPaper` / `DrawFront`. `Camp::CommonData::GetMartialArts` = equipped-arts source. No structural difference. CLEAN.
  - [x] c. PS3 `setCommand` and `GetMartialArts` identify the command and list routines. The Xbox input body settles cursor wrapping. The independent description layout uses explicit line breaks.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** INFERRED items left open: rest left open: names-not-values, the PS3 class gives method names but no values, so each INFERRED row stays INFERRED until the Xenon routine itself is read; 'no wrap' and positions are by-eye (M3/14 / M3/12), not a PS3 mismatch. **Phase 2 (M8/05 C.1, 2026-12-13): every routine row above was read in the Xenon body and is CONFIRMED (the cursor does wrap; the "no wrap" tag was the description); one Godot fix, PS3-martial-arts-1.**

## Exe data (CONFIRMED 2026-11-27)
### Widgets (`0x823ecd20`; ids `0x821d3358`, style `0x821d3410`, x / y `0x828f91a8`, scale `0x828f92f0`, align `0x821d34c8`, tracking `0x821d3580`; y = text bottom; all black, red copies red)
| # | Text | style | 1080p x, y | scale | align | tracking | 720p |
|---|---|---|---|---|---|---|---|
| 0 | hint 0x100217 "View a list of Martial Arts you can use." | 0 | 960, 87 | 1.4 | centre | 0 | (640, 58) |
| 1 | "Martial Arts" 0x1000e5 | 0 | 530, 254 | 1.5 | left | -100 | (353.33, 169.33), 38 px |
| 2..6 | art names (rows k = 0..4) | 0 | 528, 320 + 96 k | 1.0 | left | -100 | x 352, bottoms 213.33 + 64 k, 25.33 px |
| 7..11 | red copies of 2..6 (cursor row only) | 0 | 527, 319 + 96 k | 1.0 | left | -100 | (-0.67, -0.67) |
| 12..16 | command strings (font style **6 = convsym**) | 6 | 688, 360 + 96 k | 1.8 | left | **+100** | x 458.67, bottoms 240 + 64 k, 28 x 1.2 = 33.6 px, tracking +1.6 px |
| 17..21 | red copies of 12..16 | 6 | 687, 359 + 96 k | 1.8 | left | +100 | (-0.67, -0.67) |
| 22 | description of the cursor art | 1 | 528, 832 | 1.5 | left | -100 | (352, 554.67) |
| 23 | "MP %d" | 1 | 806, 930 | 1.5 | left | -100 | (537.33, 620) |
| 24 | "Your Equipment" 0x100029 | 0 | 1237, 244 | 1.2 | left | -100 | (824.67, 162.67), 30.4 px |
| 25..39 | equipped names, slot order {X, Y, RB, Enchant, B, Up+B, Right+B, Down+B, Head, Chest, Legs, Back, Accessory 1, 2, Item} | 1 | 1328, 323 + 48 k | 1.5 | left | -100 | x 885.33, bottoms 215.33 + 32 k |
| 40 | "Back" 0x100126 | 0 | 754, 1010 | 1.0 | left | -100 | (502.67, 673.33) |
- Widget 28 (the Enchant name) is shown only for Soma (`+0xd8` = save `+0xfc1` == 1).
- Description (widget 22), CORRECTED 2026-12-13 (body `0x823ecd20`): the old "lines" is the **font line metric** `0x823717a0` (kbf byte 0x0c, arrab 38), not a line count. Line gap `+0x48` = floor(`0x821c4744` 42 / `0x828f93a4` 1.5 - 38 + `0x82103838` 0.5) = floor(-9.5) = **-10** (`0x82755180` floors), so the **line pitch = (38 - 10) x 1.5 = 42 px at 1080p = 28 px at 720p**; anchor `+0x7c` = 0; SetPos(528 x 2/3, (832 - lift x 1.5) x 2/3) with lift = `0x82371880` = arrab 15 + 15 = 30 (the generic row lift of shared-widgets.md, so a one-line text sits at the table y 832 and more lines grow downward). The text carries its own line breaks (art descriptions in `text_en.json` cat 14 have at most one `\n`, e.g. "Perform a full body tackle while\nswinging your whip."); no wrap width is set anywhere in the routine, so the stand-in 390 px is not an exe value. Placeholder text id of the widget at creation is 0xf0000 (empty), the real text is set per cursor row by `0x823ed1c8`; the position and gap are not recomputed there.
- Only rows 0..count-1 are filled; the list has no scroll (5 rows, the arts list stops at 5).

### Pen, pictures, icons, glyph (`0x823ec7a0`, `0x823ecae0`, `0x823ed418`)
- Pen (`0x823dc940`) at (row name x - 20, row name y - 13) (`0x820f8cdc`, `0x821df7ac`) = (508, 307 + 96 k) = 720p (338.67, bottom - 8.67); drawn only when the page has at least one art.
- Pictures (`0x823da0c8`, top-left, own size): book `+0x2a8` = **`data/menu/marshall_l0.dds`** at (464, 144), book `+0x2ac` = **`data/menu/marshall_r0.dds`** at (1168, 144) (CONFIRMED 2026-11-27, [shared-widgets.md](shared-widgets.md) §6; marshall_r0 carries the 7 defensive slot icons), `ui_charaNN` (book `+0x30c`) at (1168, 144), white (its transparency is in the file).
- Right page slot icons (`0x823ed418`, `p_ui_equip0`): 8 icons (X, Y, RB, Enchant, B, Up+B, Right+B, Down+B) at (1168 + 80, {288, 336, 384, 432, 480, 528, 576, 624}) = (1248, 288 + 48 k), own size 64 x 48, frames from `0x823e0410(k, 0)` (button map, equipment-pages.md); the Enchant icon (k = 3) only for Soma. The 7 defensive slots have no code-drawn icon here (CONFIRMED 2026-11-27: part of the `+0x2ac` picture). 720p (832, 192 + 32 k), 42.67 x 32.
- B glyph (`0x823da2d0`, `ranktex_0` cell (48, 32)-(96, 80)) at (754 - 54, 1010 - 37) = (700, 973) = 720p (466.67, 648.67), 32 x 32.

### Commands (`0x823ed2e0`, `0x823ec348`, step table `0x821d3700`)
Each art (martialartsset local index = item id - 2221) has 5 step codes; each code becomes one character of the `convsym` button font, appended left to right:
| Code | Character | convsym glyph |
|---|---|---|
| 0 | '7' | up arrow |
| 1 | '3' | down arrow |
| 2 | '1' | left arrow |
| 3 | '5' | right arrow |
| 4 / 5 / 6 / 7 | the button mapped to action byte 1 / 2 / 6 / 4 (save O_BUTTONS; defaults Y / RB / LB / A) | button b -> 'A' (0), 'B' (1), 'X' (2), 'Y' (3), '_' LB (4), '`' RB (5), ']' LT (6), '^' RT (7), '<' Back (8); b >= 9 -> ' ' |
| 8 | '!' | small dot |
| 9 (and > 9) | ' ' | blank |

| Art index | Art (text cat 13) | Codes | Shown (default map) |
|---|---|---|---|
| 0 | Uppercut | 1, 0, 4, 9, 9 | down, up, Y |
| 1 | Tackle | 0, 2, 1, 3, 4 | up, left, down, right, Y |
| 2 | Spin Kick | 5, 9, 9, 9, 9 | RB |
| 3 | Guardian Knuckle | 0, 2, 1, 3, 4 | up, left, down, right, Y |
| 4 | Danger Knee | 2, 1, 3, 4, 9 | left, down, right, Y |
| 5 | Sonic Strike | 0, 2, 1, 3, 4 | up, left, down, right, Y |
| 6 | Somersault | 7, 8, 6, 9, 9 | A, dot, LB |
| 7 | Omnia Vanitas | 3, 2, 1, 3, 4 | right, left, down, right, Y |
| 8 | Forward Roll | 3, 1, 2, 3, 4 | right, down, left, right, Y |
| 9 | Sliding Kick | 1, 7, 8, 7, 9 | down, A, dot, A |
| 10 | Guard | 5, 9, 9, 9, 9 | RB |
The arrows are absolute screen directions (the page does not mirror them). The Jonathan rows match V's capture (FACTS 480).

### Input (`0x823ec8c8`)
| Button | Does |
|---|---|
| leaving / a system popup open | no input |
| no arts (count `+0xb8` < 1) | no input at all (not reachable: the Grimoire refuses the row) |
| Up (press + repeat) | row - 1, wrap to count - 1 |
| Down (held + repeat) | row + 1, wrap to 0 |
| row changed | pen moves, description + MP refresh, SE kind 1 |
| A | nothing |
| B | page **0x11** param 1, SE kind 0 then kind 6 |

## PS3 fix list (M8/05 C.1 body read 2026-12-13; Godot `ui/menus/martial_arts_page.gd`)
- [x] **PS3-martial-arts-1 (description: no wrap, pitch 28, y 832, BUILT f7daee9):** `widgets()` passes `{"y": (832.0 - 1.5) * S}` for widget 22 and `_draw_pages` draws it with `draw_multiline_string(..., width 390, ..., 3 lines)`. Both come from the misread "lines": (a) y = the table y `832 x 2/3` = 554.67 (remove the `- 1.5`; one-line placement = the generic row-lift rule, INFERRED anchor meaning, 1 px at 720p); (b) draw the text split on its own `"\n"` only (no 390 px wrap, which can re-wrap "Slide forward, then propel yourself" and "Perform a full body tackle while"), line k at baseline y + k x 28.0 (720p; 42 px at 1080p = (38 - 10) x 1.5). Test in `martial_arts_page_test.gd`: Tackle shows 2 lines at y and y + 28; Uppercut 1 line; desc widget y == 554.67 within 0.01; no line is wrapped for the longest description (Sliding Kick).

## Fix list (Sonnet; values above)
- **MN-martial-arts-1 (layout, fonts, legend) BUILT 2026-11-27 (`martial_arts_page.gd` `widgets()`):** `martial_arts_page.gd`: hint 0x100217 in the frame's hint bar; "Martial Arts" mlscv 38 px at (353.33, 169.33); names mlscv 25.33 px at x 352, bottoms 213.33 + 64 k, red copy (-0.67, -0.67) on the cursor row; pen at (338.67, bottom - 8.67); description arrab 32 px from (352, 554.67) with the line rule; "MP %d" at (537.33, 620); "Your Equipment" mlscv 30.4 px at (824.67, 162.67); right names arrab at x 885.33, bottoms 215.33 + 32 k (Enchant name only for Soma); 8 right icons at (832, 192 + 32 k), 42.67 x 32 (Enchant icon only for Soma), the other 7 icons kept as a stand-in at (832, 448 + 32 k) until the `+0x2ac` picture is identified; `ui_charaNN` at (778.67, 96) at its own size x 2/3 without the extra alpha; drop the drawn rules and the frame 61 cut-out (they belong to the unread page pictures `+0x2a8` / `+0x2ac`: keep `MenuFrame` page art); legend = B cell 32 x 32 at (466.67, 648.67) + "Back" mlscv 25.33 px at (502.67, 673.33). Test: positions of row 0 name / command, MP, right name 0 / 14, icon 0, glyph.
- **MN-martial-arts-2 (commands) BUILT 2026-11-27 (`MartialArtsPage.command_string`, `STEPS`, `convsym` at 33.6 px tracking +1.6):** the exe step table by art index for every character; codes 4..7 through the button map; black, red copy on the cursor row. Tests: Uppercut "37Y", Somersault "A!_", remapped Y slot -> "37X".
- **MN-martial-arts-3 (data) BUILT 2026-11-27:** list capped at 5 (`ROWS_MAX`); "MP n" always shown ("MP 0" too). The 6-owned-arts test cannot run: the data has no character with more than 5 usable arts.
- **MN-martial-arts-4 (input) BUILT 2026-11-27:** wrap at both ends, SE kind 1 only on a change, A silent, B = kind 0 then close with kind 6 (page-flip stand-in).
- **MN-martial-arts-5 (test + render) BUILT 2026-11-27:** `martial_arts_page_test.gd` updated to the exe values; `martial_arts_render.gd` unchanged (works with the new page). Maria (1 art) not rendered separately.
- [x] **MN-martial-arts-6 (page pictures, BUILT 2026-11-28: pictures via MN-shared-9, defensive icons dropped):** draw `marshall_L0.png` top-left (309.33, 96) and `marshall_R0.png` top-left (778.67, 96) (720p, own size x 2/3) as the page pictures and drop the code-drawn icons for the 7 defensive slots (they are in marshall_R0). Test: both textures present at those corners, no code-drawn defensive icons.

- **Widget table switch-over (2026-12-04):** `MartialArtsPage` reads `martial_arts` (title, names 2..6, commands 12..16, description, MP, equipped names 25..39, Back); pen offset stays a code constant. Look unchanged.
