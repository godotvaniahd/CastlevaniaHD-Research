# Monster Compendium (list 0x19, entry 0x1a, riffles 0x1b / 0x1c)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces (book, pen, markers, scroll bar, riffle, glyph cells, fonts, tracking rule): [shared-widgets.md](shared-widgets.md), [grimoire-top.md](grimoire-top.md) "Pictures" / font line.

| Field | Value |
|---|---|
| Page id(s) | **0x19** list, **0x1a** entry (two monsters per spread), **0x1b** riffle back to 0x19, **0x1c** riffle forward to 0x1a. Factory `0x82417e48`: 0x19 alloc 0xa0 + `0x823f93d8(page, monster state = book +0x388)`; 0x1a `0x823f7340(page, book +0x388)`; 0x1b / 0x1c `0x823fa5a8` (riffle; the factory sets every leaf dir = (back == 0), t 1.0 / 0.0 snapped, `+0x3d8` = back param, `+0x3dc` = 0x19 for 0x1b / 0x1a for 0x1c) |
| Ctor / vtable (exe) | list `0x823f93d8`, vtable `0x821e8534`; entry `0x823f7340`, vtable `0x821e8518`; riffle `0x823fa5a8`, vtable `0x821e8550` (routines below) |
| Callers | Grimoire 0x11 row 3 and Help & Options 0x34 row 3 -> 0x19 param 0. The factory's default case (0x11) and case 0x34 both run `0x824194c4`: monster state `[1]` = own page id, `[2]` = 1 (item state `[0]` / `[1]` the same). State init (book ctor, ~`0x8241...`): monster state = {`[0]` cursor 0, `[1]` -1, `[2]` -1, list vector `+0x10..+0x18`} |
| Godot today | `ui/menus/monster_compendium.gd` (list 0x19 + page graph), `monster_entry_page.gd` (spread 0x1a), `compendium_riffle.gd` (0x1b / 0x1c), `monster_entry.gd` (data), widgets from `assets/json/menus/monster_list.json` / `monster_entry.json` via `ui/widgets/menu_widget_table.gd`; built 2026-12-03 |
| Test | `godot/godot/tests/ui/compendium_test.gd` |
| M3 task file | M3/06 |
| Built from guesswork | ~~x mirroring of the flipped vines~~ and ~~the DLC text bank~~ (both read 2026-12-04, see "Vines" / step 9; DLC rows not listed in Godot: MN-monster-compendium-7), soul colour of the count icons (settled 2026-12-04: `0x8246ec70` = soul kind bullet 0 / RB 1 / enchant 2 -> frames 36 / 37 / 38, SOULS.md), page-flip turn on LB / RB (a backward / forward turn of a re-created page) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| list vtable | `0x821e8534` | dtor `0x823f94c0`, input vt+0xc `0x823f95a8` -> `0x823f9790`, update vt+0x10 `0x823f95b0` -> `0x823f9c58`, draw-prep vt+0x14 `0x823f95b8` -> `0x823f9d80`, draw vt+0x18 `0x823f95c0` (widgets `0x823da700` while `+0x69`); body 0x78 | `MonsterCompendium` | INFERRED (by eye) |
| list init | `0x823f95e0` | previous page (book `+0x84`) != 0x1b -> rebuild the list `0x823f7178` (else keep it); count; cursor = clamp(state `[0]`, 0, count - 1); top = clamp(cursor - 5, 0, max(count - 11, 0)); widgets `0x823fa0e0`, 3 `ui_guid00` sprites (layer 10), markers `0x823fa2b0`, pen `0x823dc9a0`, rows `0x823fa4b8`, scroll bar (x 1728, y 256, length 670, 11 visible), cursor `0x823fa3d0` | `create` / `_ready` | INFERRED |
| list build / free | `0x823f7178` / `0x823f72b0` | EnemyParam index i = 0 .. mgr `+0x290` inclusive with rec `+0x4c` != 0, in **index order**; entry {rec ptr, byte index, byte `+5` = (kill counter B `+0x3700 + 4 i` == 0)} | `bestiary()` (sorted by No.) | INFERRED (order) |
| list update | `0x823f9c58` | draw flag `+0x69` = sprite loaded && current && !leaving && !(left leaf dir 0 && t >= 0.3) && !(right leaf dir 1 && t <= 0.7) | `MenuFrame` | INFERRED |
| list draw-prep | `0x823f9d80` | widget visibility = `+0x68`; corner vines; title / index frames (empty); B glyph; pen, scroll bar, markers | `_draw_pages` | INFERRED |
| list input | `0x823f9790` | below | `MenuList` | INFERRED |
| entry vtable | `0x821e8518` | dtor `0x823f7448`, input `0x823f7540` -> `0x823f7978`, update `0x823f7548`, draw-prep `0x823f7638` -> `0x823f7c40`, draw `0x823f7640`; body 0xcc | `_draw_pages` | INFERRED |
| entry init | `0x823f7700` | cursor = clamp(state `[0]`); left = cursor - (cursor & 1); `+0xc0` = right entry exists (left + 1 < count); `+0xb6` = a known entry below left; `+0xb7` = a known entry at >= left + 2; `+0xc1` = star mode (character stat `+0xa0` = GetStat t 5 Gambler Glasses == 0, see 7); texts `0x823f82a0`; pictures `+0x78` / `+0x88` (`0x8224b980(index)` via enemy manager map `+0x6c` = `enemy_%03d`); 5 `ui_guid00` sprites `+0x98..+0xa8` | none | NOT BUILT |
| entry texts | `0x823f82a0` | widget texts and formats (section 7) | `fields()` | INFERRED (rates) |
| entry update | `0x823f7548` | `+0xb5` draw flag as the list; `+0xb4` = sprite `+0x98` loaded && current | `MenuFrame` | INFERRED |
| entry draw-prep | `0x823f7c40` | widget visibility, `mado` frames, pictures, stars `0x823f8d18`, resist icons `0x823f9048`, soul icons `0x823f9208`, B glyph | `_draw_pages` | NOT BUILT |
| entry draw | `0x823f7640` | while `+0xb5`: widgets, LB / RB arrows (`0x823d2648`) | none | NOT BUILT |
| entry input | `0x823f7978` | LB / RB spread turn, B back (below) | none | NOT BUILT |
| riffle | `0x823fa5a8`, vtable `0x821e8550` | dtor `0x823fa6b0`, vt+4 `0x823fa780` (pos / scale of the 8 leaf halves), vt+8 `0x823fa840` (colour), vt+0xc `0x823fa870` -> timer `0x823fa8e8`, vt+0x10 `0x823fa878` -> `0x823faa10`, vt+0x14 `0x823fa880` -> draw-prep `0x823fab20`, vt+0x18 `0x823fa888` (draw active leaves); body 0x3e4 (+0 `ui_guid00`, 8 leaf slots of 0x78 at +8, `+0x3c8` next slot, `+0x3cc` page time, `+0x3d0` timer, `+0x3d4` stop, `+0x3d5` done, `+0x3d8` direction, `+0x3dc` next page, `+0x3e0` owner); leaves init `0x823facd8` | `PageRiffle` (exists, unused here) | NOT BUILT |

## Checklist
- [x] 1. Page and class: four page ids, every vtable slot, callers, state words, riffle body (table above). 0x1b / 0x1c are riffle pages, not a picture view (the old INFERRED guess is wrong).
- [x] 2. Layout: list, entry, pictures, stars, icons, markers, scroll bar, vines built 2026-12-03 from the exe tables (MN-monster-compendium-1..4).
- [x] 3. Texts and fonts: ids, styles, scales, tracking, alignments from the exe table data (`MenuWidgetTable`), all black, list red copy (255, 0, 0); built 2026-12-03 (MN-monster-compendium-2, -3).
- [x] 4. Cursor and input: list (11 rows, wrap on a fresh press, margins 3 / 7, LT / RT +-10, A refuses unknown), entry (LB / RB by known spread, 0.15 s guard, B) built 2026-12-03 (MN-monster-compendium-5).
- [x] 5. Transitions and timings: page graph and riffle (`CompendiumRiffle`: PageRiffle 0.1 s period, stop at page time >= 0.75 s) built 2026-12-03; the list is kept while the spread is open (MN-monster-compendium-1, -5).
- [x] 6. Sounds: list move 1 (LT / RT always 1), A 4 / refuse 3, B 0 + 6, entry LB / RB 6, B 0 + 6, riffle 6 per period built 2026-12-03 (MN-monster-compendium-5).
- [x] 7. Data shown and source: known / held tests, rate formulas (live LCK + ring loops, `MonsterEntry`), Gambler Glasses star mode, resist icon rows, soul count icons built 2026-12-03 (MN-monster-compendium-4).
- [x] 8. Actions, popups and sub-pages: no popup; the entry spread is the only sub-page, built (MN-monster-compendium-1).
- [x] 9. Online, co-op, DLC and trial variants: no online / trial branch in these routines; DLC enemies are listed when their EnemyParam rec `+0x4c` != 0 (index order, so they follow the base set); row text index carries the DLC text bank `0x8224ba18(index) & 0x3f` << 26. **Read 2026-12-04 (CONFIRMED):** `0x8224ba18(i)` hashes the record's name (rec `+0x50`, FNV-1 `0x825bff28`) and looks it up in the enemy manager map `+0x5c`, which the EnemyParam loader `0x8224d090` fills only for DLC records with the content's EnemyParam number NN (content `+0x20`, file `%s:\data\enemy\EnemyParam%02d.dat` `0x821e1820`); base records give 0. A text id is bank << 26 | sub-table << 22 | cat << 16 | index (`0x823dc188` -> `0x825b3890`: slot = id >> 26, sub-table = (id >> 22) & 0xf), and slot n holds `textres%02d` = n (`0x825b36a8` / `0x825b3350`, slot 0 = `textres`). So a DLC monster's name (cat 9) and description (cat 10, entry `0x823f82a0`) come from **its own package's `textresNN_<lang>`**, index rec `+0x28`. DLC records sit at index (NN - 1) x 10 + k + 0x38 (k = record number in the file; `0x8224d090`, mgr `+0x290` = the highest index), so they follow the 56 base indices; the list shows them when rec `+0x4c` != 0. Godot lists the base set only: MN-monster-compendium-7.
- [x] 10. Glyphs and help bar: list B cell and entry B cell at the exe positions, LB / RB `ui_guid00` frames 3 / 4 when a known spread lies that way; built 2026-12-03 (MN-monster-compendium-2, -3).
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines 2026-12-03; PAGE_INVENTORY 0x1b / 0x1c settled; MENU_REFERENCE "Godot compendiums" INFERRED notes superseded here.
- [x] 12. Render + test: `tests/ui/compendium_test.gd` (index order, rate formulas, stars, page graph A / B / LB / RB, `???` refusal, list kept after the riffle) and `tests/tools/compendium_render.gd` (list, spread with stars / numbers, unknown spread; 2026-12-03).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. Shipped: `monster_compendium.gd`, `monster_entry_page.gd`, `compendium_riffle.gd`, `monster_entry.gd`.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** no PS3 twin to cross-check against (see c); only the `BookMenu::MenuBase` page vtable and `BookMenu::WaitMenu` (riffle pages 0x1b / 0x1c, mapped in shared-widgets) apply.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** none, no PS3 class: searched `all_symbols.tsv` / `vtables.tsv` for Compendium / Bestiary / Collection / Zukan / Library / Album / Gallery / Monster / EnemyList -> no screen class (only `ENEMY::Manager::updateEnemyList(bool, bool)`, the live enemy list, unrelated) (NO-TWIN).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** INFERRED / INFERRED items left open: all of them, no twin;

## Exe data (CONFIRMED 2026-12-03)

### Page graph
| From | Key | To (param) | SE |
|---|---|---|---|
| 0x11 row 3 / 0x34 row 3 | A | 0x19 (0) | (caller's) |
| 0x19 | A on a known row | 0x1c (0) -> riffle -> 0x1a; state `[0]` = cursor; pen check `0x823dca50(-1)` first, `+0x6a` leaving, the page waits for the pen (`+0x11`) then sets `+0x99`, SE 6 | 4 |
| 0x19 | A on a `???` row | nothing | 3 |
| 0x19 | B | state `[1]` (0x11 / 0x34) param state `[2]`, both reset to -1; state `[1]` == -1 -> page 1 param 2 (close the book). The list is freed (`0x823f72b0`) | 0 then 6 (only 0 when the book closes) |
| 0x1a | LB (held + repeat) | 0x1a (1) when a known entry lies below the spread and page time >= 0.15 s; state `[0]` = even index of the previous known entry | 6 |
| 0x1a | RB | 0x1a (0) when a known entry lies at >= left + 2 and page time >= 0.15 s; state `[0]` = even index of the next known entry | 6 |
| 0x1a | B (fresh) | 0x1b (1) -> riffle -> 0x19 (list kept, not rebuilt); if entry `[state[0]]` is unknown, state `[0]` += 1 | 0 then 6 |

### List page 0x19 (widgets `0x823fa0e0`: ids `0x821d1dc0`, style `0x821d1dfc`, x / y `0x828fa668`, scale `0x828fa6e0`, align `0x821d1e38`, tracking `0x821d1e74`; y = text bottom; all black)
| # | Text | style / scale / align / tracking | 1080p x, y | 720p |
|---|---|---|---|---|
| 0 | hint "Monster Compendium" 0x100034 (book hint line `0x823dc740`) | shared | (960, 87) | (640, 58) |
| 1 | title "Monster Compendium" (`+0x7c` = 1) | 0 / 1.5 / centre / -100 | (816, 592) | (544, 394.67) |
| 2..12 | 11 rows: known = cat 9 index rec `+0x28` (with the DLC bank bits), unknown = "???" (`0x821e8500`); row k visible when k < min(count, 11) | 1 / 1.5 / left / -150 | x 1360, y 284 + 64 k | x 906.67, bottoms 189.33 + 42.67 k |
| 13 | red copy (255, 0, 0) of the cursor row | as the row | row - (1, 1) | row - (0.67, 0.67) |
| 14 | "Back" 0x100126 | 0 / 1.0 / centre / -100 | (843, 965) | (562, 643.33) |

- Pen (`0x823dc940`): (1330, row bottom - 12) = 720p (886.67, bottom - 8).
- Markers (`0x823fa2b0`, animated pair): up (1500, 200), down (1500, 950) = 720p (1000, 133.33) / (1000, 633.33); up enabled when top > 0, down when count > 11 and top < count - 11; pulse 0.5 on a scroll.
- Scroll bar: (1728, 256), length 670, 11 visible = 720p (1152, 170.67), length 446.67.
- Corner vines (`ui_guid00` frame 0 "waku2", 288 x 344, depth 1.0) on both pages, flip bit 1 = vertical, bit 2 = horizontal (both CONFIRMED `0x823da9f8`, listing `0x823dab4c..0x823dabb8`, 2026-12-04: bit 2 swaps the u pair and puts the quad at x = -ox - w .. -ox, bit 1 swaps the v pair and puts it at y = -oy - h .. -oy, ox / oy = frame offset; i.e. each bit mirrors the frame about the anchor point, as `0x823d46c8` does for sprites): (464, 144) flip 0, (1168, 144) flip 2, (1168, 1040) flip 3, (464, 1040) flip 1; (1168, 144) flip 0, (1872, 144) flip 2, (1872, 1040) flip 3, (1168, 1040) flip 1.
- Vine vs text (checked 2026-12-03, V saw the left page vine over "Items" and the description on the entry spread): the vines are queued by the draw-prep (list `0x823f9d80`, entry `0x823f7c40`), the widgets by the later draw (`0x823f7640`), so the text is drawn after the vines and ours does the same (`art` below `pages`). The overlap itself is the exe geometry: the widgets start at x 512 (1080p) and the bottom-left vine (464, 1040) flip 1 covers x 464..752 up to y 696; both are black ink, so the glyph start merges with the branch. The depth of the text object (UI text class `0x825caf50`) was not read.
- Frames 5 "title" at (560, 500) and 6 "index" at (1168, 144) are drawn while visible but have 0 parts (`0x823d1660` checks `+0x29`): nothing shows (the files `title_0510` / `index_0510` are unused).
- B glyph cell (`ranktex_0` (48, 32)-(96, 80)) at (843 - half width of "Back" at 1080p - 54, 928), depth 1.1; 32 px at 720p.

### List input (`0x823f9790`; nothing while a popup is open)
- Leaving (`+0x6a`): wait for the pen (`+0x11`), then `+0x99` = 1, SE 6.
- Up (held + repeat `0x824452a0`): cursor != 0 -> top - 1 when cursor <= top + 3 and top > 0, cursor - 1, up marker pulse; cursor 0 -> only on a fresh press: cursor = count - 1, top = count - 11 if count > 11. SE 1.
- Down: last row -> only on a fresh press: cursor 0, top 0; else top + 1 when cursor >= top + 7 && count > 11 && top < count - 11, cursor + 1, down pulse. SE 1.
- LT (9): cursor - 10 clamped 0, top = max(top - 10, 0), up pulse. RT (10): cursor + 10 clamped count - 1, top = min(top + 10, max(count - 11, 0)), down pulse. Both play SE 1 even when nothing moves.
- A / B: page graph above.

### Entry page 0x1a (`0x823f82a0`; ids `0x821d1ef8`, style `0x821d1f70`, x / y `0x828fa440`, scale `0x828fa530`, align `0x821d1ff0`, tracking `0x821d2068`; all black; left monster = widgets 1..14, right = 15..28 (x + 736))
| # (left / right) | Text | style / scale / align / tracking | 1080p x (left / right), y | 720p |
|---|---|---|---|---|
| 0 | hint | shared | (960, 87) | (640, 58) |
| 1 / 15 | "%s %d" = "No." 0x10011d + rec `+0x4e` | 1 / 1.5 / centre / -50 | 800 / 1536, 208 | 533.33 / 1024, 138.67 |
| 2 / 16 | name (cat 9 index rec `+0x28`), unknown "???" | 0 / 1.5 / centre / -150 | 800 / 1536, 256 | 533.33 / 1024, 170.67 |
| 3 / 17 | "Score" 0x100252 | 1 / 1.5 / left / -50 | 512 / 1248, 644 | 341.33 / 832, 429.33 |
| 4 / 18 | score `%d` rec `+0x18` | right | 736 / 1472, 644 | 490.67 / 981.33 |
| 5 / 19 | "Kills" 0x100251 | left | 780 / 1516, 644 | 520 / 1010.67 |
| 6 / 20 | kills `%d` B `+0x3700 + 4 index` | right | 1072 / 1808, 644 | 714.67 / 1205.33 |
| 7 / 21 | "Soul" 0x100254 | left | 512 / 1248, 694 | 341.33 / 832, 462.67 |
| 8 / 22 | soul rate | right | 1072 / 1808, 694 | 714.67 / 1205.33 |
| 9 / 23 | "Items" 0x100253 | left | 512 / 1248, 744 | 341.33 / 832, 496 |
| 10, 11 / 24, 25 | common / rare drop name | left / -100 | 544 / 1280, 784 / 824 | 362.67 / 853.33, 522.67 / 549.33 |
| 12, 13 / 26, 27 | common / rare rate | right | 1072 / 1808, 784 / 824 | 714.67 / 1205.33 |
| 14 / 28 | description cat 10 index rec `+0x28` | 1 / 1.5 / left / -100; line gap `+0x48` = floor(40 / 1.5 - h + 0.5) | 512 / 1248, first line bottom 875, pitch 40 | 341.33 / 832, 583.33, pitch 26.67 |
| 29 | "Back" | 0 / 1.0 / centre / -100 | (827, 1013) | (551.33, 675.33) |

Unlisted style / scale / tracking = 1 / 1.5 / -50. Widget visibility = `+0xb4`; the right monster's widgets also need `+0xc0`.

### Entry data (section 7)
- Unknown (kill counter 0) -> "???" in every text field (`0x821e8500`), no picture, no icons.
- Soul: soul ref rec `+0x24` resolves to id 0 -> "" (empty). Known && soul count `0x823ca6d8(1, 6, local)` > 0 -> `%6.2f%%` of `0x823fec10(rec +0x2c)` x 0.01 (`0x823fecf0`, value 0 -> ""). Else "???.??%" (`0x821e8504`).
- Drops (common rec `+0x1c`, rare rec `+0x20`): no item -> name "--------" (`0x821e850c`), rate "". Unknown or the item never held (`0x823f9370`: S `+0x1400 + id` bit 0x1) -> "???" / "???.??%". Else the item name and rate. Common rate = (LCK + rec `+0x46`) x 10; rare rate = `0x823feb30(rec +0x48)`.
- Rate helpers (`0x823feb30` rare, `0x823fec10` soul; stats = `0x8245d9a0(character byte S +0xfc1)`, the menu stat builder): f = LCK (stat struct `+0x2c`) + rate; repeat N times: f = (u16(f) + 5) x 1.5; result int(f x 10). N = Thief Ring count (stat `+0xc4` = GetStat t 0x0e) for the rare drop, Soul Eater Ring count (`+0xb4` = t 0x0a) for the soul. The shown value is result x 0.01 % (rate units 0.1 %).
- Star mode (`+0xc1` = no Gambler Glasses, stat `+0xa0` = GetStat t 5 == 0): rate widgets 8 / 12 / 13 (22 / 26 / 27) hidden, stars drawn instead. With Gambler Glasses the numbers show (rate widgets visible = !star && known).
- Stars (`0x823f8d18(page, x, y, n)`): `ui_guid00` frame 2 "star", n copies from x leftward in 26 px steps (sprite `+0xa0`); x 1062 left / 1798 right; y 664 soul (only when owned), 755 common (when held), 794 rare (when held). n = 0 when value < 1; else 5 - first k with value <= {100, 300, 1000, 3000}[k] (<= 1 % -> 5, <= 3 % -> 4, <= 10 % -> 3, <= 30 % -> 2, else 1). 720p: x 708 / 1198.67, step 17.33, y 442.67 / 503.33 / 529.33.
- Resist icons (`0x823f9048(x 544 / 1280)`, known only): 11 `ui_guid00` icons at x + 48 k, y 544, depth 1.0, frames and EnemyParam fields: 15 hammer `+0x32`, 16 sword `+0x30`, 17 javelin `+0x34`, 18 fire `+0x36`, 19 ice `+0x38`, 20 thunder `+0x3a`, 21 stone `+0x42`, 24 light `+0x3c`, 25 dark `+0x3e`, 23 curse `+0x40`, 22 poison `+0x44`; palette row (`+0x54`) 6 when the value > 0 (resists), 5 when < 0 (weak), 0 when 0. So EnemyParam `+0x30..+0x44` = element 0 slash, 1 strike, 2 pierce, 3 fire, 4 ice, 5 thunder, 6 light, 7 dark, 8 curse, 9 stone, 10 poison. 720p x 362.67 / 853.33 + 32 k, y 362.67.
- Soul icons (`0x823f9208(x 640 / 1376, known, rec +0x24)`): only when the ref kind == 6 and known: n = soul count (0..9) icons in the soul type colour (`0x8246ec70`: type 0 -> frame 36 soul_R, 1 -> 37 soul_B, 2 -> 38 soul_Y, else 35), then grey soul_0 (frame 35) up to 9 slots; x + 34 k, y 661 (720p 426.67 / 917.33 + 22.67 k, 440.67).
- Picture frame: `ui_guid00` frame 1 "mado" (384 x 272) at (608, 272) left / (1344, 272) right, depth 1.0; the monster picture (known and loaded) `0x823da0c8(2.0, x, 272, 384, 272)` in it. 720p (405.33, 181.33) / (896, 181.33), 256 x 181.33.
- LB arrow `ui_guid00` frame 3 (origin 0) at (464, 144) when a previous known spread exists; RB frame 4 (origin -90) at (1872, 144) when a next one exists (720p (309.33, 96) / (1248, 96)).
- B glyph at (827 - half width - 54, 976); 720p y 650.67.

### Riffle 0x1b / 0x1c (`0x823fa5a8`)
- A copy of the generic riffle (shared-widgets.md section 1: factor 0.8 -> period 0.1 s `0x821037d8`, SE 6 at every period end, a stop request at page time >= 0.75 s `0x82103380` ends it at the next period end: owner `+0x99`, next = `+0x3dc`, back = direction != 0) with its own draw-prep: the 8 corner vines (frame 0, flips as the list) drawn into the page target, so the turning leaves show blank vine pages. `PageRiffle` (factor 0.8) is the Godot match.

## Fix list (Sonnet; values above)
- [x] **MN-monster-compendium-1 (structure) BUILT 2026-12-03:** split `monster_compendium.gd` into the list page and the two-monster entry spread with the exe page graph (A -> forward `PageRiffle` (direction 0, factor 0.8) -> spread; B on the spread -> backward riffle -> list, list kept with its cursor / top; LB / RB -> next / previous known spread, page time guard 0.15 s, SE 6); riffle leaves show the corner vines only. Return to the caller (Grimoire / Help & Options) or close the book per state `[1]`.
- [x] **MN-monster-compendium-2 (list layout) BUILT 2026-12-03:** list widgets at the 720p values (title mlscv 38 px centred at (544, 394.67); rows arrab 32 px, tracking -150 (-2.4 px at 720p), x 906.67, bottoms 189.33 + 42.67 k, 11 rows; red copy - (0.67, 0.67); "Back" mlscv 25.33 px centred at (562, 643.33)); pen (886.67, bottom - 8); `MenuMarker` pair at (1000, 133.33) / (1000, 633.33); bone scroll bar (1152, 170.67) length 446.67, 11 visible; corner vines `ui_guid00` frame 0 at the 8 positions with flips; B glyph 32 px at (562 - half width - 36, 618.67). List order = EnemyParam index order (not No.).
- [x] **MN-monster-compendium-3 (entry layout) BUILT 2026-12-03:** both monsters' widgets at the table values (left / right +490.67 at 720p), `mado` frame + picture 256 x 181.33, description 26.67 px line pitch, "Back" centred at (551.33, 675.33), B glyph at y 650.67, LB / RB `ui_guid00` frames 3 / 4 only when a spread exists that way. Right monster hidden when the spread has one entry.
- [x] **MN-monster-compendium-4 (data) BUILT 2026-12-03:** LCK = the character's LCK stat total (Grimoire stat builder, not a constant 5); common = (LCK + o46) x 10; rare and soul = (LCK + rate) then N passes of f = (floor(f) + 5) x 1.5 (N = Thief Ring / Soul Eater Ring count), x 10; shown `%6.2f%%` of x 0.01; soul "" when the enemy has no soul, `???.??%` until owned; star mode without Gambler Glasses (stars 1..5 by the {1, 3, 10, 30} % thresholds, x 708 - 17.33 k); 11 resist icons with palette rows 6 / 5 / 0; soul count icons (type colour, grey to 9).
- [x] **MN-monster-compendium-5 (input, sounds) BUILT 2026-12-03:** list wrap on a fresh press only, scroll margins (top + 3 / top + 7), LT / RT +-10 with SE 1 even without a move, A on `???` refuses (kind 3), A known: pen check then kind 4 and the forward riffle; B kind 0 (+ 6 when not closing the book); entry B kind 0 + 6, LB / RB kind 6, riffle kind 6 per period.
- [x] **MN-monster-compendium-6 (tests + render) BUILT 2026-12-03:** `compendium_test.gd`: index order, rate formulas (LCK + rings, star thresholds), page graph (A / B / LB / RB, `???` refusal, the list kept after 0x1b); a render of the list and a spread (known / unknown, with and without Gambler Glasses).
- [x] **MN-monster-compendium-7 (DLC monsters, read 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** `tools/dlc_enemyparam.mjs` now writes `display_name` / `desc` from the package textresNN (rebuilt for the 5 EnemyParam packages), `MonsterEntry.dlc_records()` appends them at (NN - 1) x 10 + k + 0x38; the entry picture comes from the record's o00 / o02 as for the base set (DLC bestiary pictures: not checked). Test: `compendium_test` (Mummy, index 57, "Mummy"). append the DLC EnemyParam records to `MonsterEntry.bestiary()`: for each installed package with enemies, file `EnemyParamNN.dat` record k -> index (NN - 1) x 10 + k + 0x38, listed when `o4c` != 0, sorted by index after the base set; name = textresNN cat 9 index rec `+0x28` (low 16 bits), description = textresNN cat 10 same index; the kill counter is B + 0x3700 + 4 x index as for the base set. Vines: no code change (`GuidFrame.rect` already puts a flipped frame at at - o - w / at - o - h = the exe rule); only its header comment "bit 2 = horizontal (INFERRED)" becomes CONFIRMED `0x823da9f8`. Test: a DLC record (e.g. the Mummy, EnemyParam01) is listed after the base rows with its textres01 name.

## Built 2026-12-03 (Sonnet)
- The exe keeps the widget tables as **data** (six parallel .rdata arrays per page: ids, style, align, tracking, x / y, scale; table x / y 0 = set by the page code, listed above): `tools/menu_tables.mjs` (called by `tools/rebuild_assets.mjs`) writes `assets/json/menus/monster_list.json`, `monster_entry.json`, `item_compendium.json` (also copied to `godot/godot/assets/json/menus`); `MenuWidgetTable` loads a page and draws a widget at the exe values (style 0 mlscv / 1 arrab, align, tracking t x 0.001 x 36 / 24 x 2/3). Shop / equipment / the other tables switch over later (M3/14).
- Page graph: the list frame stays alive under the riffle and the spread (MenuFrame stack linking), so B returns to the same cursor / top; LB / RB re-create the spread page with a backward / forward turn.
- Vine x mirroring and the DLC bank bits read 2026-12-04 (above); soul colour mapping settled 2026-12-04. Open: MN-monster-compendium-7 (DLC rows).
