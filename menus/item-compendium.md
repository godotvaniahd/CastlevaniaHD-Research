# Item Compendium (page 0x1d)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces (book, pen, markers, scroll bar, glyph cells, fonts, tracking rule): [shared-widgets.md](shared-widgets.md), [grimoire-top.md](grimoire-top.md); the sort routine is the equipment list's ([equipment-pages.md](equipment-pages.md)).

| Field | Value |
|---|---|
| Page id(s) | 0x1d (factory `0x82417e48`: `0x823fadf0` then init `0x823fb078(page, item state = book +0x38c)`) |
| Ctor / vtable (exe) | ctor `0x823fadf0` (body 0x140 via `0x823fb200`), vtable `0x821e856c`: dtor `0x823faf10`, input vt+0xc `0x823fb130` -> `0x823fb310`, update vt+0x10 `0x823fb138` -> `0x823fb960`, draw-prep vt+0x14 `0x823fb140` -> `0x823fbaa0`, draw vt+0x18 `0x823fb148` |
| PS3 demo factory | 0x1d constructs `DicItem_Root` (`0x004bbce8`). [Page factory cross-check](shared-widgets.md#page-factory-cross-check) |
| Callers | Grimoire 0x11 row 4 / Help & Options 0x34 row 4 -> 0x1d param 0; item state `[0]` = caller id, `[1]` = 1 (`0x824194c4`); init {-1, -1} |
| Godot today | `ui/menus/item_compendium.gd` (page) + `item_compendium_data.gd` (tabs, sort, stats), widgets from `assets/json/menus/item_compendium.json` via `ui/widgets/menu_widget_table.gd`; built 2026-12-03 |
| Test | `godot/godot/tests/ui/compendium_test.gd` |
| M3 task file | M3/06 |
| Built from guesswork | DLC rows by the shared tables (settled 2026-12-04, read in the sections below: soul stat-block trigger and level-1 value `o22`, sort mode 1 vs 5, chooser in the right page, per-tab cursor) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| init | `0x823fb078` | tab 0, list build `0x823fc8a0`, description `0x823fc4d8`, rows `0x823fc7f8`, scroll bar (x 1756, y 336, length 589, 12 visible), pen `0x823fc5e8`; sprites `+0xb4` `ui_guid00`, `+0xb8` `p_ui_equip0` | `_ready` / `set_tab` | CONFIRMED 2026-12-13 (`0x823fb078`: state `+0x110` = param, tab `+0xd0` = 0, scroll bar `+0x10` = 0xc visible, count / top `+0xc` / `+0x14` from `+0xf4` / `+0xf8` (chooser values when `+0x118`); x 1756 `0x821dffc4` / y 336 `0x821d19c8` / length 589 `0x821dffc8` are written by the body ctor `0x823fb200`, not the 1728 / 256 / 670 defaults) |
| body | `0x823fb200` | `+0xbc` markers, `+0xc0` pen, `+0xc8` slot, `+0xcc` batch, `+0xd0` tab, cursor per tab `+0xd4 + 4 tab`, `+0xf4` count, `+0xf8` top, `+0xfc` list vector, `+0x10c` visible, `+0x10d` draw, `+0x110` state, `+0x114` scroll bar, `+0x118` chooser open, `+0x119` sort allowed (key count >= 2: always), `+0x11c` / `+0x120` chooser cursor / top, `+0x124` sort key (default 0x16), `+0x128` key count, `+0x12c` key vector | | |
| list build | `0x823fc8a0` | per tab (below); a row needs the held bit (S `+0x1400 + id` bit 0x1) and a name; then the sort keys | `tab_ids` | CONFIRMED 2026-12-13 (`0x823fc8a0`: ids are appended in ASCENDING id order per range, ranges 0x60f 0x673 0x73b 0x745 0x80d 0x871 0x8a3 0x8ad = 1551 1651 1851 1861 2061 2161 2211 2221 (counts from the tables), weapons from 0x33, guards from 0x227 with class 1 / 2 / 4 / 3 / 5, use items from 0x911; filter name != "" and S `+0x1400 + id` bit 0x1 (id < 0x208b); the vector is NOT sorted there; `0x823fcf38` then applies key 0x16 = sort mode 5 on tab 1 else 0 (record order field, V's Xenia order) so the shown order is the sort result, not the id order) |
| sort apply | `0x823fcf38` | key -> mode, label, sort `0x823e0788`, cursor / top | `set_tab` | NOT BUILT |
| stat block | `0x823fd200` | 7 values + 11 grid values per kind (below) | `stat_block` | CONFIRMED 2026-12-13 (`0x823fd200` 7 values, `0x823fe0d0` 11 grid values: every kind row and offset of the table below re-read, no difference) |
| chooser | open `0x823fe580`, input `0x823fe698`, rows `0x823fea98` (names `0x823e0b50`) | the sort chooser in the right page | none | NOT BUILT |
| update | `0x823fb960` | `+0x10d` draw / `+0x10c` visible as the other book pages | `MenuFrame` | CONFIRMED 2026-12-13 (`0x823fb960`: same flag rule as the monster list with 0.3 `0x821c1240` / 0.7 `0x82103bc8`, sprite `+0xb4`, book `+0x13c`; scroll bar visible = 0xc, count / top from the list or the chooser) |
| draw-prep | `0x823fbaa0` | pictures, glyphs, tab icons `0x823fc6c8`, stars, item icon, pen, scroll bar, markers | `_draw_pages` | CONFIRMED 2026-12-13 (`0x823fbaa0`: pictures frames 13 / 14 at 464 / 1168 x 144, stars from x 0x42e = 1070 step 26 y 924 `0x821e032c` with rarity clamped 1..5 (0 -> 1), item icon at (520 `0x821e0324`, 795 `0x821e0328`), pen when chooser or count > 0, markers up = top > 0 / down = count >= 13 && top < count - 12, values clamped -999..999 `%d` / `%+d`) |
| draw | `0x823fb148` | widgets, LB `ui_guid00` frame 3 at (1168, 144), RB frame 4 at (1872, 144) | none | NOT BUILT |
| input | `0x823fb310` | below | `MenuList` | CONFIRMED 2026-12-13 (`0x823fb310`: A pad 0xd nothing, B 0xe, X 0xf (count >= 1 && `+0x119` -> chooser, kind 4), up / down wrap on fresh press only, margins top + 3 / top + 8, LT / RT +-0xb = 11, LB 7 / RB 8 fresh press wrap 0..7 + rebuild `0x823fc8a0`, SE 2 on a tab change else SE 1 when only the cursor moved) |

## Checklist
- [x] 1. Page and class: ctor, every vtable slot, body fields, callers, return words (table above).
- [x] 2. Layout: all 45 widgets from the exe table, pictures `item_guid0` / `item_guid1`, tab icons (Accessory frame 165 / 166), stars, item icon, pen, markers, scroll bar built 2026-12-03 (MN-item-compendium-1).
- [x] 3. Texts and fonts: ids, styles, scales, tracking, colours (red copy, white sort label) from the table data; built 2026-12-03 (MN-item-compendium-1).
- [x] 4. Cursor and input: 12-row list (fresh-press wrap, margins 3 / 8, LT / RT +-11), LB / RB tabs wrapping 0..7, X chooser, A nothing, B back built 2026-12-03 (MN-item-compendium-4).
- [x] 5. Transitions and timings: one page; B returns to the caller page (param state `[1]`) or closes the book; no timers on the page (the generic page turn only).
- [x] 6. Sounds: move 1 / tab 2 only on a change, X 4, chooser A 4 / B 0 / move 1, B 0 + 6 built 2026-12-03 (MN-item-compendium-4).
- [x] 7. Data shown and source: tab contents, stat block per kind, resist grid, rarity stars, icon cell, sort keys / modes, default order = record order field built 2026-12-03 (MN-item-compendium-2, -3).
- [x] 8. Actions, popups and sub-pages: sort chooser (key list per tab) built 2026-12-03 (MN-item-compendium-3).
- [x] 9. Online, co-op, DLC and trial variants: no online / trial branch; DLC items show through the held bit and their tables like base items (same list builder). Nothing to build beyond the list rule.
- [x] 10. Glyphs and help bar: B cell (400, 651.33), X cell (560, 651.33) with "Sort", 32 px; LB / RB `ui_guid00` frames 3 / 4; built 2026-12-03 (MN-item-compendium-1).
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines 2026-12-03; MENU_REFERENCE "Godot compendiums" INFERRED notes superseded here.
- [x] 12. Render + test: `tests/ui/compendium_test.gd` (default order, key list per tab, chooser, stat block, star clamp) and `tests/tools/compendium_render.gd` (weapons, head, accessory tabs, chooser; 2026-12-03).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED items: init, list build (held bit + name), stat block (7 + 11 values per kind), update, draw-prep, input, MENU_REFERENCE note, plus 'built from guesswork' (DLC rows by shared tables: soul stat-block trigger and level-1 value, sort mode 1 vs 5, chooser in right page, per-tab cursor; settled 2026-12-04). Shipped: `item_compendium.gd` + `item_compendium_data.gd`.
  - [x] b. **Audit 2026-12-12.** The PS3 factory and vtable agree with the Xenon page structure. The `DicItem_Root` vtable inherits position and colour from `BookMenu::MenuBase` and overrides `onSelect`, `onUpdate`, `onDrawPaper` and `onDrawFront`, corresponding to the input, update, draw-prep and draw slots of Xenon `0x821e856c`.
  - [x] c. `DicItem_Root::Internal` supplies named comparison points for the screen, including `Initialize` (`0x004938f0`), `sortSel` (`0x004b3490`), `redrawItemName` (`0x003ffaec`) and `setUpScrollBar` (`0x003e9154`).
  - [x] d. The PS3 dispatch is confirmed from the factory. `DicItem_Root` is the inferred class name for the stripped Xenon page. The factory and vtable establish the structure. Behaviour-level INFERRED tags require checking the corresponding routine bodies.
  - [x] e. **Body read 2026-12-13 (M8/05 C.1):** init, list build, stat block, update, draw-prep and input of `DicItem_Root` read against the Xenon bodies: all CONFIRMED, no Godot mismatch (Godot `ROWS` 12, `BONE_AT` (1170.67, 224) / `BONE_LEN` 392.67 = 1756 / 336 / 589 x 2/3, margins 3 / 8, +-11). The RB arrow x `0x8292541c` = 1168 + 704 = 1872 (static init `0x82807288`). Still open: the sort comparator `0x823e0788` body (shared with the equipment list, covered there) was not re-read here.

## Exe data (CONFIRMED 2026-12-03)

### Widgets (ids `0x821d1a60`, style `0x821d1b18`, x / y `0x828fa7d8`, scale `0x828fa940`, align `0x821d1bd0`, tracking `0x821d1c88`; y = text bottom; 45 widgets, black except 43 red and 44 white)
| # | Text | style / scale / align / tracking | 1080p x, y | 720p |
|---|---|---|---|---|
| 0 | hint "Item Compendium" 0x100007 | shared | (960, 87) | (640, 58) |
| 1 | title, always "Item Compendium" 0x100007 (corrected 2026-12-28; not the item name) | 0 / 1.8 x 2.0 / centre / -100 | (816, 352) | (544, 234.67) |
| 2..8 | ATK 0x100008, DEF 0x10000a, STR 0x100012, CON 0x100009, INT 0x10000d, MND 0x10000f, LCK 0x10000e | 1 / 1.5 / left / -50 | x 576 / 832 alternating, y 461 / 501 / 541 / 581 | x 384 / 554.67, bottoms 307.33 / 334 / 360.67 / 387.33 |
| 9..15 | values `%d` clamped -999..999 (9 ATK, 10 DEF, 11 STR, 12 CON, 13 INT, 14 MND, 15 LCK) | right / -50 | x 768 / 1024, same y | 512 / 682.67 |
| 16..26 | resist grid `%+d` | right / -50 | x 620 / 764 / 908 / 1052, y 650 / 698 / 746 | 413.33 / 509.33 / 605.33 / 701.33, 433.33 / 465.33 / 497.33 |
| 27 | item name | left / -100 | (576, 830) | (384, 553.33) |
| 28 | description; line pitch 42 (`0x821c4744` / 1.5) | left / -100 | x 504, first line bottom 876 | 336, 584, pitch 28 |
| 29 | "Back" | 0 / 1.0 / left / -100 | (654, 1014) | (436, 676) |
| 30 | "Sort" 0xc0084 | 0 / 1.0 / left / -100 | (894, 1014) | (596, 676) |
| 31..42 | 12 rows (item names) | 1 / 1.5 / left / -100 | x 1300, y 364 + 48 k | 866.67, 242.67 + 32 k |
| 43 | red copy of the cursor row | | row - (1, 1) | row - (0.67, 0.67) |
| 44 | sort label, white | | (1570, 985) | (1046.67, 656.67) |

- Pictures (always): `ui_guid00` frame 13 `item_guid0` at (464, 144), frame 14 `item_guid1` at (1168, 144) (720p (309.33, 96) / (778.67, 96)); the grid icons are part of the frame 13 picture.
- Glyphs: B cell at (600, 977), X cell at (840, 977) + widget 30 only while `+0x119` (720p (400, 651.33) / (560, 651.33), 32 px).
- Tab icons (`0x823fc6c8`): `p_ui_equip0` at x 1168 + {96, 160, 224, 288, 352, 416, 480, 544}, y 176 (720p 778.67 + {64, 106.67, 149.33, 192, 234.67, 277.33, 320, 362.67}, 117.33) via `0x823e0500` with category keys {0, 4, 8, 9, 10, 11, 12, 14}: frames 161, 163, 20, 21, 22, 23, **165**, 26 for the current tab, dimmed 162, 164, 71, 72, 73, 74, 166, 77 for the others.
- Rarity stars: rarity `0x823c9ed8` (weapon `o90`, guard `o48`, subweapon `o40`, soul `o3a`, kinds 7..11 `o38`, martial art `o36`, use item `o34`) clamped 1..5 (0 -> 1); `ui_guid00` frame 2 at x 1070 - 26 k, y 924 (720p 713.33 - 17.33 k, 616).
- Item icon: sheet by kind (`0x8291d9c8 + 0xe4`: weapons -> 2, guards -> 1, kinds 5..12 -> 3, else 0), cell n = `0x823c9448(id)`, source 16 x 16 at (16 (n % 16), 16 (n / 16)), drawn at (520, 795), 48 x 48, depth 1.2 (720p (346.67, 530), 32 px). Same lane as the shop and the equipment info box.
- Pen: (1280, row bottom - 14) (720p (853.33, bottom - 9.33)), drawn when the chooser is open or count > 0.
- Markers: up (1500, 280), down (1500, 920) (720p (1000, 186.67) / (1000, 613.33)); up when top > 0, down when count >= 13 && top < count - 12 (the chooser's values while it is open).
- Scroll bar (1756, 336), length 589, 12 visible (720p (1170.67, 224), length 392.67).

### Tabs and list (`0x823fc8a0`)
- Tab 0 weapons (ids 51..); tab 1 the 8 ranges from 1551, 1651, 1851, 1861, 2061, 2161, 2211, 2221 (counts from their tables); tabs 2..6 guards (551..) of class {2: 1, 3: 2, 4: 4, 5: 3, 6: 5}; tab 7 use items (2321..). A row needs the held bit and a name.
- Sort keys per tab: 0 always; 1 when tab < 6; 2 always; 0x15 on tab 1; 3..0x14 on tab 0, one per weapon type present (`0x823e0d30`). Then `+0x124` = 0x16 (default).
- Apply (`0x823fcf38`): key -> sort mode and label: 0 -> 2 Alphabetical 0x1001ab; 1 -> 3 By Strength 0xc0063; 2 -> 4 By Value 0x1001ac; 3..0x14 -> 1, label "By Type" 0x1001ad, cursor on the first weapon of that type; 0x15 -> 5 "By Type"; 0x16 (default) -> tab 1: 5 "By Type", other tabs: 0 with an empty label. An empty list shows an empty label.
- Sort `0x823e0788` (the equipment list's): always first the base sort ascending by the record order field `0x823caa58` (weapon `o94`, guard `o4c`, subweapon `o44`, ..., use item `o38`); mode 0 = that order only (V's Xenia order Alucart Sword, Axe, Book of Binding, Vampire Killer, Confodere = order values 1, 64, 133, 134, 135: CONFIRMED). Mode 5 = `0x823e0fd0` + `0x823e1558` (by type). Modes 2..4 as the equipment list (FACTS "Equipment list sort").
- After a sort the tab's cursor = 0 (or the first weapon of the type), top = clamp(cursor - 1, 0, count - 12).

### Stat block (`0x823fd200`; values 9..15 = ATK, DEF, STR, CON, INT, MND, LCK)
| Kind | ATK | DEF | STR / CON / INT / MND / LCK |
|---|---|---|---|
| weapon | abs(`0x8246c840`) | `0x8246c8a8` | `+0xe` / `+0x12` / `+0x10` / `+0x14` / `+0x16` |
| guard | - | `0x8246e658` | `+0x2e` / `+0x32` / `+0x30` / `+0x34` / `+0x36`; effect types 0x18 / 0x19 (Sunstone / Moonstone): all five = `+0x2c` |
| subweapon | abs(`0x8246bc80`) | - | - |
| soul | type 2 sub-type 3: effect 0x24..0x28 -> STR / INT / CON / MND / LCK = `0x8246eb20`; else ATK abs(`0x8246eb20`), DEF `+0x26`, STR `+0x14`, CON `+0x18`, INT `+0x16`, MND `+0x1a`, LCK `+0x1c` | | |
| kinds 7..11 | abs(`+0x1c` or its function) | `+0x20` | `+0xe` / `+0x12` / `+0x10` / `+0x14` / `+0x16` |
| 12 martial art | - | - | - |
| 13 use item | - | - | `+0x1e` / `+0x22` / `+0x20` / `+0x24` / `+0x26` |

- **All 7 stats and 11 resistances are always printed**, 0 / +0 where the item has none and on an empty list (draw-prep `0x823fbaa0`, loops `< 0x1c` and `< 0x2c` without a kind test; seen in `docs/ref/menus/menus_items_01.jpg`). Built 2026-12-28 (`ItemCompendium.left_texts`, `ui/compendium_test`); before, the item name stood in the title and weapons had no numbers beside the icons.
- Resist grid values (guards only, else 0): w16 `+0x16` hammer, w17 `+0x1a` fire, w18 `+0x28` stone, w19 `+0x24` curse, w20 `+0x14` sword, w21 `+0x1c` ice, w22 `+0x20` light, w23 `+0x26` poison, w24 `+0x18` spear, w25 `+0x1e` thunder, w26 `+0x22` dark. Souls of type 6: stat id - 0x2f -> grid index {0 -> 4, 1 -> 0, 2 -> 8, 3 -> 1, 4 -> 5, 5 -> 9, 6 -> 6, 7 -> 10, 8 -> 7, 9 -> 3, 10 -> 2}, value `0x8246eb20`.

### Input (`0x823fb310`)
- A: nothing.
- B: SE 0; state `[0]` == -1 -> close the book; else page state `[0]` param state `[1]`, both reset, SE 6.
- X: count >= 1 && `+0x119` -> chooser `0x823fe580` (cursor on the current key, top = clamp(c - 6, 0, n - 12)), SE 4.
- Up / Down (count >= 1): wrap only on a fresh press; window 12, scroll when cursor <= top + 3 / >= top + 8.
- LT / RT: cursor -+ 11; top - 11 / min(top + 11, count - 12).
- LB / RB: tab - 1 / + 1 wrapping 0..7, list rebuilt.
- After the input: tab or cursor changed -> description refresh, SE 2 (tab) or 1 (cursor); no SE without a change.
- Chooser (`0x823fe698`): A = take the key, apply, SE 4; B = close and re-apply the old key (the cursor resets too), SE 0; navigation as the list, SE 1. Rows (`0x823fea98`): key names from `0x823e0b50` (keys 3..0x14 = "Type:" 0x1001ae + the type name, type 0x14 = Miscellaneous 0x1001af; 0x15 "By Type"; 0 / 1 / 2 the mode names).

## Fix list (Sonnet; values above)
- [x] **MN-item-compendium-1 (layout) BUILT 2026-12-03:** widgets at the 720p table values (title mlscv x 1.8 / 2.0 centred, labels / values / grid arrab 32 px tracking -50, rows tracking -100, "Back" / "Sort" mlscv 25.33 px), red cursor copy, white sort label; `item_guid0` / `item_guid1` pictures at (309.33, 96) / (778.67, 96); tab icons at 778.67 + 42.67 k (k = 1..8), y 117.33 with dimmed frames for the other tabs (Accessory = frame 165 / 166, not 24); LB / RB `ui_guid00` frames 3 / 4 at (778.67, 96) / (1248, 96); B / X glyphs 32 px at (400, 651.33) / (560, 651.33); pen, markers, bone scroll bar as listed.
- [x] **MN-item-compendium-2 (data) BUILT 2026-12-03:** stat block per kind and the guard / soul resist grid as the table (`%d` clamp +-999, grid `%+d`); rarity stars 1..5; item icon 32 px at (346.67, 530) from the sheet by kind.
- [x] **MN-item-compendium-3 (sort) BUILT 2026-12-03:** keys per tab, default key 0x16 (record order field ascending; tab 1 by type with the "By Type" label, others an empty label), modes 2 / 3 / 4 / 1 / 5 through the equipment sort, chooser in the right page (A apply, B re-apply the old key); cursor reset after a sort, top = clamp(cursor - 1, 0, count - 12).
- [x] **MN-item-compendium-4 (input, sounds) BUILT 2026-12-03:** A does nothing, B kind 0 (+ 6), X kind 4, 12-row window with margins 3 / 8, fresh-press wrap, LT / RT +-11, LB / RB tabs wrapping (kind 2), kind 1 only when the cursor moved.
- [x] **MN-item-compendium-5 (tests + render) BUILT 2026-12-03:** `compendium_test.gd`: default order by the record order field (Alucart Sword, Axe, Book of Binding, Vampire Killer, Confodere first), key list per tab, stat block of a weapon / guard / soul / use item, star clamp; a render of tab 0, a guard tab and the chooser.
