# Shop (top, Buy, Sell)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3 (`0x821db770`). Price / field / cap rules: [DATA_TABLES.md](../DATA_TABLES.md) 8 (already CONFIRMED, not repeated).

| Field | Value |
|---|---|
| Page id(s) | 0x3b top (factory index 0x39), 0x3c Buy (0x3a), 0x3d Sell (0x3b); all three alloc 0xa0, base `0x823d9de8`, body at page `+0x9c` |
| Top class (0x3b) | vtable `0x821e9114`: dtor `0x824367e8`, input vt+0xc `0x824368b8` -> `0x82436c38`, update vt+0x10 `0x82436910` (-> `0x82437400`), draw-prep vt+0x14 `0x82436918` (-> `0x82437530`), draw vt+0x18 `0x82436920`; body (0xc8) ctor `0x82436990`, init `0x82436a88(body, shop state = book +0x384)`, widgets `0x82437870`, layout `0x82437a28`, icons `0x82437730` |
| Buy class (0x3c) | vtable `0x821e90f8`: dtor `0x82432518`, input `0x824325d8` -> `0x82432928`, update `0x82432630` -> `0x82433158`, draw-prep `0x82432638` -> `0x824334f8`, draw `0x82432640`; body (0x228) ctor `0x82438580` (shared with Sell), init `0x824326f0`, widgets `0x824340d8`, markers `0x82434360`, list `0x82435418`, info box `0x82434480`, rows `0x82434fe8` / `0x824351a8`, cursor `0x82434bf8`, icons `0x82434ca8`, quantity popup `0x82436690`, sort `0x82436018` / `0x824361e0` |
| Sell class (0x3d) | vtable `0x821e9130`: dtor `0x824383a8`, input `0x82438468` -> `0x82438a78`, update `0x824384c0` (-> `0x824392d8`), draw-prep `0x824384c8`, draw `0x824384d0`; init `0x824386e8`, widgets `0x8243a258` (same table as Buy except widget 2), list `0x8243b5a0` (rule `0x8243b540`), info box `0x8243a600`, quantity popup `0x8243c8f0`, sort `0x8243c278` / `0x8243c440` |
| Shared shop state | book `+0x384` object: `+0x10` = catalog category (0..7), `+0x14` = Hunter Skills buyable (`0x82437dc8`), `+0x15` = Hunter Skills sellable (`0x824380b8`), `+0x16` = something was traded this visit |
| Caller | solo lobby row Shop -> 0x3b (solo-lobby.md); 0x3b A -> 0x3c / 0x3d; their B -> 0x3b param 1 |
| Godot today | `godot/ui/menus/shop.gd` (`Shop`, one `MenuFrame` with modes MAIN / CATALOG / LIST; exe widget tables, built 2026-11-22 by MN-shop-1..8; since 2026-12-03 every widget reads `assets/json/menus/shop_top` / `shop_buy` / `shop_sell.json` (`tools/menu_tables.mjs`, 19 / 81 / 81 widgets) through `MenuWidgetTable`; the page code only sets text, colours and the catalog / description row y) |
| Test | `godot/tests/ui/shop_test.gd` (rules + exe layout / input / SE / colour checks), render `godot/tests/tools/shop_render.gd` |
| M3 task file | M3/07 |
| Built from guesswork (after the 2026-11-22 build) | quantity popup look, sort chooser look, marker art, page pictures of the frame |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| top init | `0x82436a88` | loads `p_ui_equip0.opd`; widgets; two pens (`+0x50` top rows, `+0x54` catalog); Gold widget 6 = save `+0x348c` (`%d`); shared `+0x14` / `+0x15` computed; previous page (book `+0x84`) 0x3c -> row Buy, 0x3d -> row Sell, both with the catalog open on `+0x10`; any other -> row Buy, catalog closed, `+0x10` = 0, `+0x16` = 0 | `_enter(Mode.MAIN)` | BUILT (re-entry state: modes) |
| top input | `0x82436c38` | modes `+0xac`: 0 rows, 1 catalog, 2 exit, 3 save request, 4 save wait, 5 leave (below) | `_on_confirm`, `_on_back` | INFERRED |
| top layout | `0x82437a28` | hint per row, pen positions, red copy (widget 16) of the cursor row, catalog row pitch (7 or 8 rows) | `_draw_pages` | INFERRED (by eye) |
| top draw-prep | `0x82437530` | widget visibility (Hunter Skills hidden unless enabled), A / B glyphs, page pictures, pens, catalog icons | `_draw_pages` | INFERRED |
| list init | `0x824326f0` / `0x824386e8` | loads `ui_guid00.opd` + `p_ui_equip0.opd` x 2; widgets; up / down markers; pen; gold; owner inventory (character record `+0x9cc`, else a new 0x28 inventory `0x82458fe0`); category = `+0x10` clamped 0..7; list, info box, rows | `_enter(Mode.LIST)` | INFERRED |
| list input | `0x82432928` / `0x82438a78` | states `+0x210` 0 list / 1 quantity popup; navigation, LB / RB category, LT / RT page, X sort, A buy / sell, B back (below) | `_on_confirm`, `qty_input` | INFERRED |
| list update | `0x82433158` | markers, pen, draw flag `+0x1ad`; popup total text; gold count-up and trade SEs after a trade (below) | `_trade` | BUILT 2026-11-22 (count-up, trade SEs) |
| list draw | `0x82432640` | text widgets, then `ui_guid00` frame 3 at (464, 144) and frame 4 at (1872, 144) (x = 1168 + 704, static init `0x82815110`), then the popup | `_draw_pages` | INFERRED |
| catalogue | `0x82435418` | jump table on the category (0 Item = use items from 2321; 1..6 weapons / guards per DATA_TABLES 8; **7 Hunter Skills = the skill kinds 1551 / 1651 / 1851 / 1861 / 2061 / 2161 / 2211 / 2221 / 8321**), each item: equippable (`0x823c98b0`), has a kind index, shop field 1 (or 2 with save `+0x46de`), has a name; then the sort list | `buy_ids` | FAITHFUL (tabs 0..6), BUILT tab 7 (only kind 5 priced) |
| sell list | `0x8243b5a0` | per kind of the category: every owned item (inventory list `0x8243ca28`) with **owned > equipped** (`0x8243b540`: `0x82459238` > `0x82225108`), price != 0 and a name; **no shop-field test** | `sell_ids` | FAITHFUL (CONFIRMED), BUILT tab 7 |
| quantity popup | `0x82436690` / `0x8243c8f0` | number picker `0x823de348` (start 1, step 1; look, input and SEs read 2026-11-27: [shared-widgets.md](shared-widgets.md) §5), A-button text `+0x18` = "Buy" 0xc0061 / "Sell" 0xc0064 (replaces "OK" beside the A cell), text-id line = item name at +(80, 109), literals: total `%d` (n x price; Sell price / 4) right-aligned at +(600, 109) + "G" at +(607, 109); max: Buy n = 9 - owned, decreased while gold < n x price (stops at 1), clamped 1..9; Sell owned - equipped clamped 1..9; result 0 = cancel | `_open_qty`, `buy_max`, `sellable` | FAITHFUL (ranges), look not built (MN-shop-10) |

## Checklist
- [x] 1. Page and class: the three page classes, shared state, every vtable slot, the mode / state switches and list rules read (table above).
- [~] 2. Layout: every widget of the top / Buy / Sell tables, pens, catalog icons (frames 26 / 161 / 20 / 21 / 22 / 23 / 165 / 163), resist icons from `ui_guid00`, LB / RB `ui_guid00` frames 3 / 4, legend cells built from the exe values (MN-shop-1, -3, `shop_test`); item icon (520, 795) and sort label widget 77 built 2026-12-03 (MN-shop-11); missing: up / down marker art (triangles), page pictures of the shared frame (`shop1_*` / `shop2_*` stand-in).
- [x] 3. Texts and fonts: exe hints per row, "Hunter Skills" 0x1000e2, Cost / Items / Sort, mlscv style 0 / arrab style 1 at the exe scale + tracking (MN-shop-1, -2, -3).
- [x] 4. Cursor and input: wrap at the list ends only on a fresh press, LT / RT = 11 rows with the scroll window (index >= top + 8 / <= top + 3), LB / RB over 8 categories skipping Hunter Skills while empty, per-category cursor, X = Sort chooser (Alphabetical / By Strength / By Value / By Type), A refusals (MN-shop-4); the sort chooser's look is a stand-in.
- [~] 5. Transitions and timings: Buy / Sell / top are modes of one MenuFrame (B from the list = catalog on the same category, exit saves only after a trade); missing: the book page-flip art / animation between 0x3b and 0x3c / 0x3d (SE kind 6 plays) (MN-shop-5).
- [~] 6. Sounds: move 1, A 4, refuse 3, B 0 (+ 6 when leaving a page), trade `SE_GM_SWITCH_PUSH` at once (Buy) and `SE_GM_ELEVATOR_BELL` + click at 0.1 s with the `+0x21d` toggle; the number picker `0x823de348` plays nothing in Godot (class read 2026-11-27: SE kind 2 on every value change, MN-shop-10) (MN-shop-6).
- [~] 7. Data shown and source: tabs 0..7, list colours (cursor red + black copy, equipped green, others black), Stock red at 9, Gold red when below the price, 0.2 s gold count-up, use-item HP / MP line (MN-shop-2, -7); missing: preview kind 1 ("LV. %d" / "MP %d") and the kind mapping of 2 / 3 / 4 is INFERRED from o10 / o14, Hunter Skills only prices kind 5 (subweapons: o1a / o1c / o42; other skill kinds' price / shop columns unread, so none is sold), stat arrow glyphs dropped.
- [~] 8. Actions, popups and sub-pages: buy / sell popups with the exe ranges and the total, sort chooser, Exit Shop saves only after a trade; missing: the number picker's own look / input (unread); the "Create save data now?" box is built through `SaveMessage` (2026-11-28).
- [x] 9. Online, co-op, DLC and trial variants: online exit goes to 0xc (host) / 0xd (client) with the cursor on the Shop row (built 2026-12-04: `LobbyScreen._sub_page_closed`, `lobby_screen_test`); DLC items enter through tab 7 and the DLC item ranges; nothing else differs.
- [~] 10. Glyphs and help bar: A / B `ranktex_0` cells at the exe positions with "OK" / "Back" (built 32 px = own size, MN-shop-9 built 2026-11-27); LB / RB from `ui_guid00`; X cell next to "Sort" a real `ButtonPrompts` cell at (844, 616.67) = text - (36, 24.67), CONFIRMED 2026-12-03 (`0x824334f8`: three cells A / B / X at label - (54, 37) from widgets 78 / 79 / 80 = (602, 973), (842, 973), (1266, 925); X only while `+0x1c1` = sort key count >= 2); missing: marker art.
- [x] 11. Docs: this file; FACTS.md lines 2026-11-22; DATA_TABLES 8 / M3/07 INFERRED notes superseded here (sell list rule, sell popup).
- [~] 12. Render + test: `shop_test` (rules, widget positions, colours, wrap / LT / RT / tabs, SEs, count-up, sort, Hunter Skills gate) 0 fails; `tests/tools/shop_render.gd` looked at (top, catalog, Buy Weapons); not compared with a Xenia capture.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Exe data: top page 0x3b (CONFIRMED 2026-11-22)
### Widgets (`0x82437870`; ids `0x821cb230`, style `0x821cb280`, x / y `0x828fd528`, scale `0x828fd5c0`, align `0x821cb2d0`, tracking `0x821cb320`; 1080p, y = text bottom; all black except widget 16 red (255, 0, 0, 255))
| # | Text | style | 1080p x, y | scale | align | 720p |
|---|---|---|---|---|---|---|
| 0 | hint (per row) | 0 | 960, 87 | 1.4 | centre | (640, 58) |
| 1 | "Shop" 0x10019c | 0 | 530, 248 | 1.5 | left | (353.33, 165.33) |
| 2 / 3 / 4 | Buy 0xc0061 / Sell 0xc0064 / Exit Shop 0xc0065 | 0 | 600, 368 / 453 / 538 | 1.5 | left | x 400, bottoms 245.33 / 302 / 358.67 |
| 5 | "Gold" 0x100001 | 1 | 790, 705 | 1.5 | left | (526.67, 470) |
| 6 | gold `%d` (save `+0x348c`) | 1 | 1064, 705 | 1.5 | right | right edge 709.33 |
| 7 | "Catalog" 0x1001a4 | 0 | 1250, 268 | 1.5 | left | (833.33, 178.67) |
| 8..15 | Item 0x10001d, Weapons 0xc005f, Head 0x100018, Chest 0x100023, Legs 0x100016, Back 0x100021, Accessories 0x100013, **Hunter Skills 0x1000e2** | 0 | x 1420 (946.67 at 720p), y re-laid by `0x82437a28`: **368 + 74 k** when Hunter Skills is hidden (7 rows), **368 + 63.43 k** (`0x821dfa54`) with it (8 rows) | 1.35 x 1.5 | left | bottoms 245.33 + 49.33 k / 245.33 + 42.29 k |
| 16 | red copy of the cursor row (text + position (-1, -1) in 720p widget units) | 0 | | 1.5 | left | |
| 17 / 18 | "OK" 0x10011f / "Back" 0x100126 | 1 | 656, 1010 / 896, 1010 | 1.5 | left | (437.33, 673.33) / (597.33, 673.33) |
Tracking -120 for all: style 0 = -120 x 0.001 x 36 = -4.32 px at 1080p (-2.88 at 720p), style 1 = -120 x 0.001 x 24 = -2.88 px (-1.92 at 720p). Hints (widget 0, `0x82437a28`): Buy 0x1001a1 "Purchase weapons, armor, and items.", Sell 0x1001a2 "Sell your possessions.", Exit Shop 0x1001a3 "Return to the Hunters' Camp.".

### Pens, icons, glyphs, pictures
- Pens (`0x823dc9a0`): top rows at (600 - 20, row y - 16) = 720p (386.67, bottom - 10.67); catalog at (1420 - 120, row y - 16) = (866.67, bottom - 10.67); A on Buy / Sell plays the pen's check anim (`0x823dca50(-1)`) and waits for its end before the catalog opens.
- Catalog icons (`0x82437730`): `p_ui_equip0` frame per row at (1340, row y - 46) (x - 80, y - 46) scale 1.0: Item 26, Weapons 161, Head 20, Chest 21, Legs 22, Back 23, **Accessories 165**, **Hunter Skills 163** (category codes {0xe, 0, 8, 9, 10, 0xb, 0xc, 4}: 0 / 1 -> 0xa1, 2..7 -> 0xa3, 8..0xb and 0xe -> code + 12, 0xc / 0xd -> 0xa5).
- Glyphs (`0x82437530`, book glyph texture `+0x1ac`; the 1.1 passed in f1 is the draw-packet value, not a scale: grimoire-top.md "Pictures"): A cell (0, 32)-(48, 80) at (602, 973), B cell (48, 32)-(96, 80) at (842, 973) (label - (54, 37)); 720p (401.33, 648.67) / (561.33, 648.67), 32 x 32 (corrected 2026-11-27; was read as 35.2 px).
- Page pictures: book `+0x22c` = `shop1_l0` at (464, 144) and `+0x230` = `shop1_r0` at (1168, 144) (CONFIRMED 2026-11-27, [shared-widgets.md](shared-widgets.md) §6; Godot already uses these).
- The catalog (widgets 7..15, pen, icons) shows only in mode 1 (`+0x60`).

### Input (`0x82436c38`)
| Mode | Does |
|---|---|
| 0 rows | up / down (pad 1 / stick 0x11 press + repeat `0x824452a0`, down `0x823dc490` / `0x823dc528`) wrap 0..2, SE kind 1 (`0x82437a28(0)` re-lays the catalog for the row: 7 or 8 categories from `+0x14` (Buy) / `+0x15` (Sell)); **A on Buy / Sell**: mode 1, pen check, SE kind 4; **A on Exit Shop** or **B**: mode 2, SE kind 4 / kind 0 |
| 1 catalog | up / down wrap over 3..10 (category = index - 3), index 10 (Hunter Skills) skipped while it is hidden, SE kind 1; **A**: shared `+0x10` = category, next page 0x3c (Buy) / 0x3d (Sell) param 0, SE kind 4, then (after the pen check) leave with SE kind 6; **B**: back to mode 0, catalog hidden, SE kind 0 |
| 2 exit | traded this visit (`+0x16`) -> mode 3, else mode 5 |
| 3 / 4 | save request `0x823dbc00` ("Create save data now?" when no save exists), then wait for the save job -> mode 5 |
| 5 leave | next page **0x28** param 1 (solo) / **0xc** host, **0xd** client (online) param 1; SE kind 6 |

## Exe data: Buy 0x3c / Sell 0x3d (CONFIRMED 2026-11-22)
### Widgets (`0x824340d8` Buy: ids `0x821cb4f8`, style `0x821cb640`, x / y `0x828fcfb8`, scale `0x828fd240`, align `0x821cb798`, tracking `0x821cb8e0`; Sell `0x8243a258` tables `0x821cac58` / `0x821cada0` / `0x828fd6a8` / `0x828fd930` / `0x821caef8` / `0x821cb040`, identical except widget 2; 81 widgets, scale 1.5 unless noted, black except 74 and 77 white)
| # | Text | style | 1080p x, y | align | tracking |
|---|---|---|---|---|---|
| 0 | hint "Select from the list." 0x100030 | 0 | 960, 87, x 1.4 | centre | 0 |
| 1 | "Shop" | 0 | 530, 248 | left | -100 |
| 2 | "Buy" 0xc0061 / "Sell" 0xc0064 | 0 | 655, 391 | centre | -100 |
| 3..9 | ATK, DEF, STR, CON, INT, MND, LCK (0x100008, 0x10000a, 0x100012, 0x100009, 0x10000d, 0x10000f, 0x10000e) | 1 | 808, 250 + 40 k | left | -50 |
| 10..16 / 17..23 | current / new stat values | 1 | 975 / 1078, 250 + 40 k | right | -50 |
| 24..34 | resist grid values | 1 | 620 / 764 / 908 / 1052 x 538 / 586 / 634 (11 cells) | right | -50 |
| 35 | (empty: id 0xf0000, no write in the Buy / Sell routines `0x824320e0..0x8243c8f0`; draws nothing) | 1 | 710, 670 | left | -100 |
| 36 | item name | 1 | 576, 830 | left | -100 |
| 37 | description (line gap = floor(42 / 1.5 - lines + 0.5), y shifted up by lines x 1.5 from 876; `0x824340d8` tail) | 1 | 504, 876 | left | -100 |
| 38..45 | use-item line (below) | 1 | y 960, x 536 / 806 (kind 1), 536 / 626 / 806 / 896 (kind 2), 536 / 806 (kinds 3 / 4) | left | -50 |
| 46 / 47 | "Stock:" 0xc0062 / "Gold" 0x100001 | 1 | 518, 705 / 790, 705 | left | -100 |
| 48 / 49 | stock (owned count) / gold | 1 | 710 / 1064, 705 | right | -50 |
| 50..61 | 12 visible item names | 1 | 1256, 362 + 48 k | left | -100 |
| 62..73 | prices (`%d`; Sell shows price >> 2 per DATA_TABLES) | 1 | 1766, 362 + 48 k | right | -50 |
| 74 | category title (white) from `0x821e90d4` = Item, Weapons, Head, Chest, Legs, Back, Accessories, Hunter Skills | 1 | 1230, 255 | left | -100 |
| 75 / 76 | "Items" 0x100250 / "Cost" 0x1001a0 | 1 | 1300, 314 / 1670, 314 | left | -100 |
| 77 | sort label, white (`0x8243c050`: the category's sort key at body `+(category + 0x73) x 4`: 0 Alphabetical 0x1001ab, 1 By Strength 0xc0063, 2 By Value 0x1001ac, 3..0x14 "By Type" 0x1001ad, 0x16 default = record order with an empty label; cleared while `+0x1b8` = 0) | 1 | 1580, 978 | left | -100 |
| 78 / 79 / 80 | "OK" / "Back" / "Sort" 0xc0084 | 1 | 656, 1010 / 896, 1010 / 1320, 962 | left | -100 |
720p: names x 837.33, bottoms 241.33 + 32 k; prices right edge 1177.33; stats x 538.67, values 650 / 718.67, bottoms 166.67 + 26.67 k.

### List rows, colours, cursor (`0x824351a8`, `0x82434bf8`, `0x82434fe8`)
- 12 rows visible (`0xc`); row text colour: cursor row **red** (255, 0, 0) with a black outline (`+0x54` = 8, `0x825cb2b8`) drawn at (-1, -1) 720p; an item the owner has equipped (`0x82225108` != 0) **green** (0, 255, 0) with the outline; others black (`0x828fd4c8 / cc / d0`).
- Pen at (1230, row y - 14) (`0x821dfa6c`, `0x821da734`) = 720p (820, bottom - 9.33).
- Up / down markers (`0x823db980(1)`, shared): (1500, 280) and (1500, 920) (x = (1872 + 1168) / 2 - 20, static init `0x828151b8`); a scroll pulses them (0.5). Art / pulse: [shared-widgets.md](shared-widgets.md) §3 (ui_obj00 up / down anims, palette row 2 flashes).
- Info box (`0x82434480`): name (36), description (37), stock (48, **red when >= 9**), gold (49, **red when gold < price**); use items (`0x823e4ab0` kind 1..4): 1 = "LV. %d" / "MP %d" (`%s %d`), 2 = "HP" + value and "MP" + value with the value coloured blue (0, 64, 255) when > 0, red when <= 0 (`%d` of |v|), 3 = "HP%+d" / "MP%+d", 4 = "HP%+d/TIME" / "MP%+d/TIME" (0x100262 HP, 0x100263 MP, 0x100269 LV., 0x100274 /TIME).
- Icons (`0x82434ca8`): resist grid icons = `ui_guid00` frames {15, 18, 21, 23, 16, 19, 24, 22, 17, 20, 25} (`0x821cb4e8`) at (500 + 144 (k & 3), 496 + 48 (k >> 2)); category tab strip = `p_ui_equip0` category frames (codes as the top page) at (1264 + 64 k, 160), dimmed except the current one (`0x823e0500`), tab 7 only when Hunter Skills is enabled; the item's own icon: when the list is not empty, texture `0x82595a68(id)`, cell n = `0x823c9448(id)` = 16 x 16 source at (16 (n % 16), 16 (n / 16)), drawn by `0x823da2d0` (f1 1.2 = draw-packet value) at **(520, 795)** (`0x821e0324` / `0x821e0328`), 48 x 48 = 720p (346.67, 530) 32 px (CONFIRMED 2026-12-03, listing `0x82434dd8..`; the same lane as the equipment info box and the Item Compendium).

### Input (`0x82432928` Buy / `0x82438a78` Sell)
- Up: repeat; at row 0 only a fresh press wraps to the last row (scroll = count - 12). Down: repeat; at the last row only a fresh press (`0x823dc3f8`) wraps to 0. Scroll: down when index >= top + 8 (count > 12, top < count - 12) -> top + 1; up when index <= top + 3 and top > 0 -> top - 1. SE kind 1 on any change.
- **LT (pad 9) / RT (10)**: index -11 / +11 (clamped 0..count - 1), top -11 / min(top + 11, count - 12); markers pulse; SE kind 1.
- **LB (7) / RB (8)**: category -1 / +1 wrapping 0..7, Hunter Skills (7) skipped while shared `+0x14` (Buy) / `+0x15` (Sell) is 0; list rebuilt; SE kind 1. Each category keeps its own cursor (`+0x168 + 4 c`).
- **X (0xf)**: with a non-empty list and sorting available (`+0x1c1`) opens the sort list (sort keys: 0 Alphabetical, 1 By Strength for categories 1..5 and 7, 2 By Value, 3..20 the weapon types present in Weapons; names and order shared with the equipment list, MENU_REFERENCE "Sort"), SE kind 4.
- **A**: empty list -> SE kind 3; Buy: gold < price or owned >= 9 -> SE kind 3; else pen check, quantity popup, SE kind 4. Popup result 0 -> SE kind 0; 1..9 -> Buy adds the items (`0x82459050`) and gold -= n x price, Sell removes them (`0x82459188`) and gold += n x (price >> 2), gold clamped 0..99 999 999, gold > 999 999 -> `0x82227480(10)` (achievement), traded `+0x16` = 1, list rebuilt (Sell keeps the cursor on the next row); >= 10 -> SE kind 3.
- **B**: shared `+0x10` = category, next page 0x3b param 1, SE kind 0 then kind 6.
- After a trade (`0x82433158`): the gold widget counts from the old to the new gold over **0.2 s** (f = clamp(5 t, 0, 1)); SEs (cue table `0x821091c0`): `SE_GM_SWITCH_PUSH` (cue 0xe8) on the first frame, then `SE_GM_ELEVATOR_BELL` (0x174) + `SE_GM_SWITCH_PUSH` at 0.1 s; byte `+0x21d` toggles between the two. Buy sets `+0x21d` = 1 at the trade; Sell (same update code in `0x824392d8`) does not, so a sell with `+0x21d` = 0 skips the first click and plays only bell + click at 0.1 s (the next trade then starts with the click). The popup shows the total n x price at x 600 and "G" at x 607 (`0x823de558`).

## Fix list (Sonnet; values above). BUILT 2026-11-22 (Sonnet): MN-shop-1..8, partials as in the checklist lines 2 / 5 / 6 / 7 / 8 / 10 / 12
- **MN-shop-1 (top page):** `shop.gd` MAIN / CATALOG: widgets at the 720p values of the top table (mlscv for style 0 at 38 px x scale x 2/3 with the x / y split, arrab for style 1; tracking -2.88 px for style 0, -1.92 px for style 1), red copy of the cursor row (-1, -1), hints per row = the exe texts (Sell "Sell your possessions.", Exit Shop "Return to the Hunters' Camp."), pens at (386.67, bottom - 10.67) / (866.67, bottom - 10.67), catalog icons at (893.33, bottom - 30.67) with frames 26 / 161 / 20 / 21 / 22 / 23 / **165** / 163, catalog rows 49.33 px apart (7) or 42.29 (8), legend A / B `ranktex_0` cells 35.2 px at (401.33, 648.67) / (561.33, 648.67) with "OK" / "Back". Test: positions, hints, frame 165.
- **MN-shop-2 (Hunter Skills tab):** add tab 7 "Hunter Skills" (text 0x1000e2) to Buy and Sell: Buy = skill items (kinds from ids 1551, 1651, 1851, 1861, 2061, 2161, 2211, 2221, 8321) the character can equip with shop field 1 (2 after the chapter-6 flag) and a name; Sell = owned skill items above the equipped count with a price; the tab, its catalog row and its LB / RB stop exist only when that list is non-empty (top-page check per mode). Test: no Hunter Skills tab on a fresh Soma save (if no skill item has a shop field), present when one qualifies.
- **MN-shop-3 (list layout):** LIST mode: widgets at the 720p values of the Buy table (12 rows, names x 837.33 / prices right 1177.33, bottoms 241.33 + 32 k; stats, grid values, name, description, Stock / Gold, category title white at (820, 170), "Items" / "Cost" headers, "Sort" at (880, 641.33)); pen (820, bottom - 9.33); markers (1000, 186.67) / (1000, 613.33); tab strip at (842.67 + 42.67 k, 106.67); resist icons from `ui_guid00` frames {15, 18, 21, 23, 16, 19, 24, 22, 17, 20, 25} at (333.33 + 96 (k & 3), 330.67 + 32 (k >> 2)) instead of the cut `p_ui_equip0` frame 60; `ui_guid00` frames 3 / 4 at (309.33, 96) / (1248, 96) with their OPD origins. Test: row 0 / 11 positions, grid icon frames.
- **MN-shop-4 (list input):** wrap at the list ends only on a fresh press; LT / RT = 11 rows with the scroll rule above; LB / RB skip the hidden Hunter Skills tab; per-tab cursor memory; X = Sort using the equipment list's sort (equipment-pages.md; keys Alphabetical / By Strength (categories 1..5, 7) / By Value / weapon types); A refusal SE kind 3 (empty list, gold < price, owned >= 9); quantity popup ranges unchanged. Test: wrap on press vs hold, RT from row 0 of 30 items -> row 11, top 11.
- **MN-shop-5 (page flow):** treat Buy / Sell as their own book pages: leaving the top plays the frame's page flip (SE kind 6) after the pen check; B in the list returns to the top with the catalog open on the same category; Exit Shop / B on the top -> save only after a trade, then the solo lobby (param 1 = the lobby's Shop row) or, online, the team lobby page. Test: B from Buy tab 3 -> top catalog on tab 3.
- **MN-shop-6 (SEs):** move kind 1, A kind 4, refusals kind 3, B kind 0 then leaving kind 6; after a trade `SE_GM_SWITCH_PUSH` at once and `SE_GM_ELEVATOR_BELL` + `SE_GM_SWITCH_PUSH` 0.1 s later; drop the quantity-popup SEs that the exe page does not play (the picker class `0x823de348` is unread: keep its move / OK only if the shared popup doc says so). Test: SE log for a buy.
- **MN-shop-7 (info box + colours):** list colours (cursor red with outline, equipped green, others black), Stock red at >= 9, Gold red when gold < price, use-item line formats (LV. / HP / MP, signed, /TIME, blue / red values), 0.2 s gold count-up after a trade, popup total "n x price" + "G". Test: colours per case, count-up value at 0.1 s.
- **MN-shop-8 (test):** extend `shop_test.gd` with MN-shop-1..7 (Hunter Skills gate, wrap / page rules, colours, SEs, page flow).
- **MN-shop-9 (glyph size, 2026-11-27; BUILT 2026-11-27, `Shop.GLYPH_PX`, `shop_test`):** the legend glyph cells are drawn 32 x 32 at 720p, not 35.2 (f1 of `0x823da2d0` is not a scale): `shop.gd` legend rects at (401.33, 648.67) / (561.33, 648.67) size 32. Test: glyph rect size 32.
- **MN-shop-10 (quantity popup + markers, BUILT 2026-11-28 with MN-shared-6 / -8; the marker pulses on LT / RT and on a scroll since the second pass, shop_test):** replace the quantity popup with the shared `NumberPicker` (MN-shared-8): A text "Buy" / "Sell", item name at +(80, 109), total right-aligned at +(600, 109) + "G" at +(607, 109) (offsets from (1136, 432) at 1080p), up / down +-1, Left = 1, Right = max, SE kind 2 per change, A = value, B = cancel; markers = `MenuMarker` (MN-shared-6) at (1000, 186.67) / (1000, 613.33) 720p. Test: Buy picker max, Left / Right jumps, SE kind 2 count, total text.
- [x] **MN-shop-11 (item icon, sort label) BUILT 2026-12-03 (`Shop.item_icon_rect`, widget `sort_label`, `shop_test`):** draw the cursor item's icon 32 x 32 at (346.67, 530) (cell `0x823c9448`, sheet by kind as the Item Compendium) when the list is not empty; draw widget 77 white arrab 32 px at (1053.33, 652) left, tracking -100, with the sort label of the current category ("" for the default record order, "By Type" for every weapon-type key). Test: icon rect, label text per mode.
