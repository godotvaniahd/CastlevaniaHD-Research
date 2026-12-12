# Grimoire top (Main Menu page)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 11: read and written); [~] = read from the exe but not (fully) built, or partly built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-11-27** (exe 0.0.2.4; values CONFIRMED from the decompile and the PE image unless tagged). 1080p values are the exe's; 720p = x 2/3 (`0x821db770`). Equipment math (stats, grid totals, sort) is in [equipment-pages.md](equipment-pages.md) and MENU_REFERENCE "Equipment pages by data".

| Field | Value |
|---|---|
| Page id(s) | 0x11 (the factory's default case: any id the factory has no case for builds this page); alloc 0xa0, base `0x823d9de8`, body 0x138 at page `+0x9c` |
| Ctor / vtable (exe) | ctor `0x823ed5a8(page, shared state = book +0x384, ...)`; vtable `0x821e8460`: dtor `0x823ed6b0` / `0x823ed708`, vt+0xc input `0x823ed800` -> `0x823edaa8`, vt+0x10 update `0x823ed808` -> `0x823edfc0`, vt+0x14 draw-prep `0x823ed810` -> `0x823ee0e0`, vt+0x18 draw `0x823ed818` |
| Callers | solo lobby row Main Menu (page 0x28 A, row 2) and the online lobby pages 0xc / 0xd (`0x82405ad0`, `0x824077b8`): request 0x11 param 0; the factory cases 0xc / 0xd / 0x28 store their own id in shared state `+8` and 1 in `+0xc` (= where B returns). In a stage the book starts on 0x11 directly: **the book fountain** (class `0x82399550`, its prompt state at `0x82399944..0x82399968`, only while the stage result `[[0x8291d9c8]+0x4c]` == 0) writes book `+0x395` = 1 and start page `+0x398` = 0x11 itself and calls the cards setter `0x82401300(2)`, i.e. an inlined copy of the `0x82419dc0` default case (CONFIRMED 2026-12-04; `0x82419dc0` has only the two pause callers `0x825ab850` (5 -> 0x30) and `0x825ab8d4` (4 -> 0x34), so its default case is never called; every `stw 0x398` site was scanned) with `+8` = -1. Sub-pages 0x12 / 0x13 / 0x14 return with 0x11 param 1 |
| Godot today | `godot/ui/menus/grimoire.gd` (`Grimoire`, a `MenuFrame`; top page = mode TOP; Offensive / Defensive / list = modes; compendiums, Martial Arts = child layers) |
| Test | `godot/tests/ui/grimoire_test.gd` |
| M3 task file | M3/05 |
| Built from guesswork | the whole top-page layout (positions, frame box drawn as a rectangle, grid icons cut from `p_ui_equip0` frame 60, portrait size), the empty row hints, HP / MP shown as max / max, status colour |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x823ed5a8` | page base, body 0x138, `+0x110` pad / player (param 4), `+0x120` shared state (param 2), widgets `0x823ee488`, OPDs `p_ui_equip0` (`+0x104`) and `ui_guid00` (`+0x108`, table `0x821d2e84`), pen `0x823dc9a0` (`+0x10c`), init `0x823ed898` | `_ready`, `_enter(Mode.TOP)` | INFERRED (no OPD frames, no pen object of its own) |
| init | `0x823ed898` | start row from the previous page (book `+0x84`): 0x12 -> 0, 0x13 -> 1, 0x14 -> 2, 0x19 -> 3, 0x1d -> 4, 0x17 -> 5, 0x15 -> 6, 0x16 -> 7, 0x39 -> 8, 0x3a -> 9; any other -> row 0 and `+0x130` = 1 = take the equipment snapshot `0x823ef520`; `+0x11f` = owns a usable martial art | `_enter(Mode.TOP, _return_row)` | FAITHFUL for 0x12 / 0x13 (modes); compendium / arts / settings overlays keep the row by being overlays |
| snapshot | `0x823ef520` | copies the character's 15 equip words (B `+0x28 + (char-1) x 0x3c`), 15 sort bytes (B `+0x2538 + (char-1) x 15`) and the carried count (B `+0x32b8 + char - 1`) into shared state `+0x1c` / `+0x58` / `+0x67` | `before = model.snapshot()` | INFERRED (sort bytes missing) |
| changed test | `0x823ef5d0` | any of the 31 values differs from the snapshot | `close()` compare | INFERRED (sort bytes missing) |
| widgets | `0x823ee488` | 65 text widgets from the tables below, all black; red copies 22..31 red (trial: 25 / 26 grey 0x808080); widget 14 grey 0x606060 when `+0x11f` = 0 | `set_rows`, `_left_info`, `_right_stats` | INFERRED (by eye) |
| texts / values | `0x823ee6e0` | name, Gold / Kills / Damage, stats, grid totals, status, HP / MP (formats below) | `_left_info`, `_right_stats` | INFERRED (formats, HP, colour) |
| hint + pen | `0x823ef1a0(row)` | hint widget 0 = the row's hint text; pen at (row x - 24, row y - 13) | `TOP_PAGES[].hint`, `MenuList` pen | INFERRED (6 hints empty, pen by eye) |
| input | `0x823edaa8` | modes `+0x128`: 0 rows, 1 refuse popup, 2..4 save, leave (below) | `_on_confirm`, `_on_back`, `close` | INFERRED (no trial popup, no page turn) |
| update | `0x823edfc0` | OPD + pen update, save job update, `+0x11d` = draw (book open, not leaving, no page flip running), `+0x11c` = draw-prep (OPD loaded, book open), popup update | `MenuFrame` | INFERRED |
| draw-prep | `0x823ee0e0` | widget visibility = `+0x11c`; portrait, A / B glyphs, page pictures, grid icons `0x823ef3c0`, pen draw, values `0x823ee6e0`, Play Time / Time Left every frame, red copy of the cursor row only | `_draw_pages` | INFERRED |
| draw | `0x823ed818` | while `+0x11d`: the 65 widgets (`0x823da700`), then the refuse popup (`+0x124`), then the save job (`+0x12c`, when its state > 1) | `MenuFrame` / `NoticeBox` | NOT BUILT (popup, save box) |
| refuse popup | `0x823ef2f0` | lobby popup `0x823ddba0`: text 0x100122 "Not available in the trial.", pos (`0x821d9a34`, `0x821c4510`), kind 3; SE kind 3; mode 1 | none | NOT BUILT |

## Checklist
- [x] 1. Page and class: page id, ctor, vtable, callers, the return-page words, every routine (table above).
- [x] 2. Layout: every widget, picture, icon and glyph read and built (2026-11-27): widgets at the exe 720p values (`top_widgets`), `waku_menu` / `waku1_soma` frames, portrait, `ui_guid00` grid icons, A / B cells 32 px (MN-grimoire-top-1).
- [x] 3. Texts and fonts: text ids, styles, scales, tracking, alignments and colours read and built; all 10 row hints, purple / blue status colour, Martial Arts row grey 96 (MN-grimoire-top-1, -2, built 2026-11-27).
- [x] 4. Cursor and input: rows wrap 0 <-> 9 with hold repeat, Martial Arts skipped without arts, trial refusal (`Grimoire.trial`, rows 2..4 refuse, kind 3 + popup), A pen check then the page (MN-grimoire-top-3, built 2026-11-27).
- [~] 5. Transitions and timings: page graph read (below); Godot opens Offensive / Defensive as modes and the rest as overlays, no page flip (shared book animation, roadmap M3/14) (MN-grimoire-top-3).
- [x] 6. Sounds: move kind 1, A kind 4 then kind 6 after the pen check, refuse kind 3, B kind 0 then kind 6 (none when the book closes in a stage) read and built (MN-grimoire-top-3, `grimoire_test`).
- [x] 7. Data shown and source: formats and clamps built (`% 8d`, `%3d:%02d:%02d`, Time Left `%2d:%02d.%02d` clamp 599 999, HP / MP current / max of the live player in a stage, `%+d` grid); the lobby current HP / MP = full, CONFIRMED 2026-12-04 (`0x8245d9a0` with a character id ends with current = max: out `[0]` = `[2]`, `[1]` = `[3]`) (MN-grimoire-top-2, built 2026-11-27; comment MN-grimoire-top-6).
- [~] 8. Actions, popups and sub-pages: page ids per row, save on change of all 31 values (sort bytes added, MN-grimoire-top-4 built), trial popup built; missing: the "Create save data now?" / Saving box (save-popups-notices.md).
- [x] 9. Online, co-op, DLC and trial variants: trial built (rows 3 / 4 grey red copies, rows 2..4 refused with the popup); online lobby return 0xc / 0xd with the cursor on the Main Menu row (built 2026-12-04: `LobbyScreen._sub_page_closed`, `lobby_screen_test`).
- [x] 10. Glyphs and help bar: A / B `ranktex_0` cells 32 px at (400, 651.33) / (560, 651.33) with "OK" / "Back" mlscv 25.33 px (MN-grimoire-top-1, built 2026-11-27).
- [x] 11. Docs: this file; FACTS.md lines 2026-11-27; the raw notes of the partial pass are folded in.
- [~] 12. Render + test: `grimoire_test` (layout / format / trial / pen-check / sort-save asserts) and `grimoire_render.gd` (top page, lobby / stage, any character) done and looked at 2026-11-27; not compared with a Xenia capture (V captures).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED items: ctor, snapshot, changed test (31 values vs snapshot), widgets, texts / values, hint + pen, input, update, draw-prep, MN-grimoire-top-6 comments, plus 'built from guesswork' (whole top-page layout positions, frame box drawn as rectangle, grid icons from `p_ui_equip0` frame 60, portrait size, empty row hints, HP / MP shown as max / max, status colour). Shipped: `grimoire.gd` mode TOP.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** agrees: page class `CampMenu_Root` (0x11, factory default case; ctor takes `Camp::CommonData*`, `BookMenu::MENU`, uint, two `PaperGrid*`), 8-slot vtable per shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon vt+0xc, 5 onUpdate = vt+0x10, 6 onDrawPaper = vt+0x14, 7 onDrawFront = vt+0x18; all inherit MenuBase SetPos/SetColor). Methods match: `Internal::Initialize` / `SetData`, `initSaveNeeded` / `isSaveNeeded() const` = snapshot + changed test, `createDialog(uint)` = the refuse / save popups (modes 1..4), `drawAttr` = grid totals / attribute icons, `setText` = widgets + texts / values, `setCursor` / `updateCursor` / `drawCursorPaper` = hint + pen, `createOpd` / `waitOpd`, `Select` / `Update` / `DrawPaper` / `DrawFront`. `Camp::CommonData::Get*` (HP, MP, STR..LCK, Gold, Kills, Damage, TotalTime, `ConvertTime` / `ConvertNum`) = the status values. No structural difference. CLEAN.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: `drawAttr` names the grid-total drawing (the 11 grid values), `isSaveNeeded` / `initSaveNeeded` name the snapshot compare; `Camp::GetDefaultWindowColor` / `CampMenu_Window` (window colour / gauge / balloon page, `getWindowColor`, `setWindowColor`) is the Help & Options Window-colour screen, a sibling not covered by this doc.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** INFERRED items left open: rest left open: names-not-values, the PS3 class gives method names but no values, so each INFERRED row stays INFERRED until the Xenon routine itself is read; layout positions by eye = M3/14, not a PS3 mismatch.

## Exe data (CONFIRMED 2026-11-27)
### Widgets (`0x823ee488`; ids `0x821d2e90`, style `0x821d2f98`, x / y `0x828f9488`, scale `0x828f9690`, align `0x821d30a0` (0 left, 1 centre, 2 right), tracking `0x821d31a8`; y = text bottom; all black unless noted)
| # | Text | style | 1080p x, y | scale | align | tracking | 720p |
|---|---|---|---|---|---|---|---|
| 0 | hint, replaced per row by `0x823ef1a0` (init text 0x100036 "Main Menu") | 0 | 960, 87 | 1.4 | centre | 0 | (640, 58) |
| 1 | character name (record list `0x8291d968`, entry = save `+0xfc0` x 0x328, Pascal string at `+0x244`) | 0 | 512, 240 | 1.5 | left | -100 | (341.33, 160) |
| 2..6 | Gold 0x100001, Kills 0x100003, Damage Dealt 0x100005, Play Time 0x100006, Time Left 0x100004 | 1 | 544, 308 + 44 k | 1.5 | left | -100 | x 362.67, bottoms 205.33 + 29.33 k |
| 7..11 | their values | 1 | 1040, 308 + 44 k | 1.5 | right | -50 | right edge 693.33 |
| 12..21 | rows: Offensive Gear 0x10002a, Defensive Gear 0x10002f, Martial Arts 0x1000e5, Monster Compendium 0x100034, Item Compendium 0x100007, Controller Settings 0x1001b3, Sound Settings 0x1000a2, Window Settings 0xc0024, Screen Settings 0x1001b5, Camera Settings 0x10014c | 1 | 544, 548 + 44 k | 1.5 | left | -100 | x 362.67, bottoms 365.33 + 29.33 k |
| 22..31 | red copies of 12..21 (255, 0, 0); trial (`[0x82223348()+0x4b50]`): 25 / 26 grey (128, 128, 128); only the cursor row's copy is visible (table `0x821d32d4`) | 1 | 543, 547 + 44 k | 1.5 | left | -100 | (-0.67, -0.67) from the row |
| 32..38 | ATK 0x100008, DEF 0x10000a, STR 0x100012, CON 0x100009, INT 0x10000d, MND 0x10000f, LCK 0x10000e | 1 | **1560**, 266 + 40 k | 1.5 | left | -50 | x 1040, bottoms 177.33 + 26.67 k |
| 39..45 | stat values `%d`, 0..999 (`0x823e4348(-1)`, `0x823e43d0`, `0x823e4428`, `0x823e4480`, `0x823e44d8`, `0x823e4530`, `0x823e4588`) | 1 | **1727**, 266 + 40 k | 1.5 | right | -50 | right edge 1151.33 |
| 46..56 | grid totals `%+d`, -999..999; widget 46 + 4 r + c (rows r 0..2, columns c 0..3; row 2 has 3 cells) | 1 | **1372 / 1516 / 1660 / 1804**, 554 / 602 / 650 | 1.5 | right | -50 | right edges 914.67 / 1010.67 / 1106.67 / 1202.67, bottoms 369.33 / 401.33 / 433.33 |
| 57 | Status 0x100011 | 1 | 1248, 772 | 1.5 | left | -100 | (832, 514.67) |
| 58 | status text (below) | 1 | 1790, 772 | 1.5 | right | -50 | right edge 1193.33 |
| 59 / 60 | "HP / Max" 0x10000b / "MP / Max" 0x100010 | 1 | 1248, 852 / 896 | 1.5 | left | -50 | (832, 568) / (832, 597.33) |
| 61 / 62 | HP / MP values `% 4d/% 4d` | 1 | 1644, 852 / 896 | 1.5 | **left** | -50 | x 1096 |
| 63 / 64 | OK 0x10011f / Back 0x100126 | 0 | 654 / 894, 1014 | 1.0 | left | -100 | (436, 676) / (596, 676) |
- The x of widgets 32..56 is 0 in the table and set by the static init `0x828041c8`: x = 752 (`0x828f9484`) + {808 labels, 975 values, 620 / 764 / 908 / 1052 grid columns} (constants at `0x821df630` + 3492 / 3496 / 1796 / 3500 / 2704 / 3504); Ghidra hides part of this (the draw-prep reads `0x828f9488` at `0x823ee1b8`, listing only).
- Fonts: style 0 = mlscv (native 38 px), style 1 = arrab (native 32 px); size = native x scale x 2/3 (style 0 x 1.5 = 38 px, x 1.4 = 35.47 px, x 1.0 = 25.33 px; style 1 x 1.5 = 32 px). Tracking = `0x823dc5c0(t)` x 36 (style 0) or x 24 (others) = t x 0.001 x 36 / 24 px at 1080p: -100 -> -3.6 / -2.4 px, -50 -> -1.2 px (style 1); 720p x 2/3.
- Widget 14 (Martial Arts) is grey (96, 96, 96) when the character owns no usable art (`+0x11f` = 0).

### Hints (`0x823ef1a0`)
Row 0 0xc002b "Change your weapons and magic.", 1 0xc002c "Change your armor and equipped item.", 2 0x100217 "View a list of Martial Arts you can use.", 3 0x10023d "View a list of monsters you have encountered in the game.", 4 0x10023e "View a list of items you have obtained.", 5 0xc002d "Change your button settings.", 6 0xc002a "Change sound settings.", 7 0x100149 "Change window color and transparency.", 8 0x100162 "Change screen settings.", 9 0x10014d "Customize zoom and transition time.". Pen (`0x823dc940`) at (row widget x - 24 (`0x821cba90`), row widget y - 13 (`0x821df7ac`)) of widgets 12..21 (`0x821d32ac`) = 720p (346.67, bottom - 8.67).

### Values (`0x823ee6e0`, `0x823ee0e0`)
| Widget | Value | Format / clamp |
|---|---|---|
| 7 Gold | save `+0x348c` (B `+0x2474`) | `% 8d`, 0..99 999 999 |
| 8 Kills | S `+0x1018 + (char + 0x92d) x 4` = B `+0x24b8 + (char - 1) x 4` | `% 8d`, 0..99 999 999 |
| 9 Damage Dealt | S `+0x1018 + (char + 0x93d) x 4` = B `+0x24f8 + (char - 1) x 4` (`SaveData.O_DAMAGE`, now CONFIRMED by this read) | `% 8d`, 0..99 999 999 |
| 10 Play Time | seconds at B `+0x2478 + (char - 1) x 4`, rewritten every draw-prep | `%3d:%02d:%02d`, clamp 3 599 999 |
| 11 Time Left | in a stage (S `+0xfc7`): `0x82592938(1)` x 100 (`0x821c4464`); else -1 | `%2d:%02d.%02d`, clamp 599 999; < 0 -> `--:--.--` |
| 39..45 | stats of the character (in a stage the live player) | `%d` 0..999 |
| 46..56 | grid totals `0x823e45e0 .. 0x823e4950` (as the equipment list) | `%+d` -999..999 |
| 58 Status | player vt+0x148(ailment) tested for 2, 1, 0 in that order: STONE 0x1001cf, CURSED 0x1001ce, POISONED 0x1001cd, colour (65, 0, 126) purple `0x41007eff`; none: GOOD 0x1001cc colour (0, 72, 160) `0x0048a0ff` (tables `0x821d32fc` / `0x821d330c`) | text |
| 61 / 62 | HP / MP of `0x8245d9a0(char, or 0 in a stage)` (char = S `+0xfc1`, 0 while S `+0xfc7` = in a stage): current = out `[0]` / `[1]` clamped 0..max, max = out `[2]` / `[3]` clamped 0..9999, floats rounded (`0x823ee6e0`, decompile at the `0x821e8454` format). In a stage (char 0) current = the live player's DLL vt+0x294 / vt+0x298; with a character id (lobby) the routine ends with `[0]` = `[2]`, `[1]` = `[3]`: **current = max = full** (CONFIRMED 2026-12-04) | `% 4d/% 4d` (current / max) |

### Pictures, icons, glyphs (`0x823ee0e0`, `0x823ef3c0`)
- **f1 of the draw helpers is not a scale**: `0x823da0c8`, `0x823da2d0` and `0x823dae00` pass f1 untouched into the draw packet (`0x82471558` stores it at packet `+0x19c`) = **the draw-order key** (CONFIRMED 2026-12-04): the helpers queue the packet on their layer of the offscreen / scene render lists (`0x824714e0` -> `0x824712a8`); each list's draw `0x8261ae30` sorts its packets by `+0x19c` ascending with std::sort `<` (`0x8261b770`, heap step `0x8261bda0`; not stable, equal keys in any order) unless the list's flag bit 0 is set, and every list clears that bit at setup (`0x82470e80`: the 4 offscreen lists `VIEWPORT_OFFSCREEN0..3`; `0x82471b10`: the 11 scene layers), then draws in that order (`0x8261b508` per packet): **a larger f1 is drawn later = on top**, whatever the call order. Builders: where two menu items overlap, order the Godot nodes by f1 (MN-shared-14). The drawn size is the texture / OPD frame / glyph cell size (the size vector `r10` = `0x8291e210` has no writer in the decompile = 0 = "use the cell size"). Earlier docs that read f1 as a scale (shop, results, select-character) are corrected or listed in roadmap M3/14.
- Portrait: book `+0x310` = `data/menu/ui_face%02d.dds` (character record string `+0x105`, kind 1 of `0x8245cdd8`; loaded per character by the book into handle `+0x304`) drawn by `0x823da0c8` with **top-left (1232, 248), the texture's own size** (f4 / f5 = -1 -> width / height of the texture; 320 x 240) = 720p (821.33, 165.33), 213.33 x 160.
- Page pictures (`0x823dae00`, OPD `p_ui_equip0`, drawn at point + the frame's OPD origin): frame 0 "waku_menu" at (464, 144) -> top-left (501, 496), 555 x 469 (the box round the rows) = 720p (334, 330.67), 370 x 312.67; frame 1 "waku1_soma" at (1168, 144) -> (1230, 710), 579 x 89 (the Status / HP / MP box) = 720p (820, 473.33), 386 x 59.33.
- Grid icons (`0x823ef3c0`, OPD `ui_guid00` `+0x108`): k = 0..10 at (1248 + 144 (k / 3), 512 + 48 (k % 3)), 48 x 48, frames {15 hummer, 16 sword, 17 javelin, 18 fire, 19 ice, 20 thunder, 21 stone, 24 light, 25 dark, 23 curse, 22 poison} (column-wise; icon k pairs with number widget 46 + 4 (k % 3) + k / 3) = 720p (832 + 96 (k / 3), 341.33 + 32 (k % 3)), 32 x 32. The same icons and order as the shop list (shop.md).
- Glyphs (`0x823da2d0`, book glyph texture `+0x1ac` = the `ranktex_0` sheet): A cell (0, 32)-(48, 80) at (654 - 54, 1014 - 37) = (600, 977), B cell (48, 32)-(96, 80) at (840, 977), colour white; 720p (400, 651.33) / (560, 651.33), 32 x 32.
- No `ui_chara` art on this page (only the portrait).

### Input (`0x823edaa8`)
| Mode / button | Does |
|---|---|
| leaving (`+0x11e`) | waits for the pen check to end (pen `+0x11`), then the page leaves (book `+0x99` = 1) with SE kind 6 |
| a system popup open (`0x8291d950`, `0x82400cf0`) | no input |
| Up (pad 1 / stick 0x11, press then repeat `0x824452a0`) | row - 1, wrap to 9; lands on 2 without arts -> 1 |
| Down (`0x823dc490(2)` / `0x823dc528(2)`, held with repeat) | row + 1, wrap to 0; lands on 2 without arts -> 3 |
| any row change | hint / pen `0x823ef1a0`, SE kind 1 |
| A (button 0xd) | trial and row 2..4 -> refuse popup (0x100122, SE kind 3, mode 1); row 2 without arts -> SE kind 3; else `+0x11e` = 1, pen check `0x823dca50(-1)`, next page from {0x12, 0x13, 0x14, 0x19, 0x1d, 0x17, 0x15, 0x16, 0x39, 0x3a}[row] param 0, SE kind 4; shared state `+4` = 0 (row 0) / 8 (row 1) = the gear page's start slot index |
| B (button 0xe) | SE kind 0; changed (`0x823ef5d0`) -> mode 2: save job (0x14 object, pad `+0x110`) -> mode 3: save request `0x823dbc00` (the shared save prompt / "Create save data now?", save-popups-notices.md) -> mode 4: wait for the job -> leave; unchanged -> leave at once. Leave: state `+8` = -1 -> next page **1** param 2 = the book closes (`0x82417a60` returns 0 for page 1; no SE 6); else page = state `+8`, param = state `+0xc`, both set to -1, SE kind 6 |
| mode 1 (refuse popup) | waits for `0x823ddc70`, closes it, back to mode 0 |
- In a stage the save request does nothing (S `+0xfc7` blocks the saver, FACTS "Save points"), so the in-stage changes wait for the Results save (Godot does the same).
- The trial greys only rows 3 / 4 (red copies 25 / 26) but refuses rows 2..4: row 2 is already grey and skipped for a character without arts (the trial character, Soma, owns none), so both rules agree in play.

### Page graph
| From | To | Param |
|---|---|---|
| solo lobby 0x28 row 2, online lobby 0xc / 0xd | 0x11 | 0 (factory stores the lobby id in state `+8`, 1 in `+0xc`) |
| book fountain (in a stage) | book start page 0x11 | state `+8` = -1 |
| 0x11 rows 0..9 | 0x12, 0x13, 0x14, 0x19, 0x1d, 0x17, 0x15, 0x16, 0x39, 0x3a | 0 |
| 0x11 B | state `+8` / `+0xc` (0x28 / 0xc / 0xd, param 1), or page 1 = close the book | |
| 0x12 / 0x13 / 0x14 B | 0x11 | 1 |

## Fix list (Sonnet; values above)
- **MN-grimoire-top-1 (layout, fonts, glyphs) BUILT 2026-11-27 (`grimoire.gd` `top_widgets` / `_draw_top`, `grimoire_test`):** TOP mode of `grimoire.gd`: widgets at the 720p values of the widget table (mlscv for style 0, arrab for style 1, sizes = native x scale x 2/3, tracking per the font line, alignments as listed; values right-aligned except HP / MP left at x 1096); red copy of the cursor row at (-0.67, -0.67); pen at (346.67, row bottom - 8.67); `p_ui_equip0` frame 0 at (334, 330.67) and frame 1 at (820, 473.33); portrait `ui_faceNN` at (821.33, 165.33) 213.33 x 160; grid icons `ui_guid00` frames {15, 16, 17, 18, 19, 20, 21, 24, 25, 23, 22} at (832 + 96 (k / 3), 341.33 + 32 (k % 3)), 32 x 32; legend `ranktex_0` A / B cells 32 x 32 with "OK" / "Back". Note: the text y of every grimoire page is now the baseline (`_bl` no longer subtracts the font descent), as Results / Shop.
- **MN-grimoire-top-2 (texts, data) BUILT 2026-11-27:** hints for all 10 rows; Martial Arts row grey (96, 96, 96); `% 8d` / `%3d:%02d:%02d` / Time Left `%2d:%02d.%02d` formats and clamps; HP / MP current / max (live player in a stage; lobby = full, CONFIRMED 2026-12-04); status colour purple / blue. Tests: Time Left 700 s = "11:40.00", clamp 6000 s = "99:59.99", HP current < max in a stage, status colours.
- **MN-grimoire-top-3 (input, page flow, trial) BUILT 2026-11-27:** `Grimoire.trial` static flag (default off, no trial build exists; shared with the main menu once that has one), rows 2..4 refused with kind 3 and the lobby popup "Not available in the trial." (`MenuList.refused`, `MenuPopup.open_se = -1`); A: kind 4, pen check, kind 6 when the page opens; B: kind 0 then kind 6, none when the book closes in a stage. Offensive / Defensive stay modes and the rest overlays until the shared page flip exists (roadmap M3/14).
- **MN-grimoire-top-4 (save rule) BUILT 2026-11-27:** `Grimoire._snap()` = 15 equip words + carried count + 15 sort bytes; test: changing only the sort choice and pressing B saves.
- [x] **MN-grimoire-top-6 (comments only, read 2026-12-04; BUILT 2026-12-04):** `ui/menus/grimoire.gd` `hp_mp` comment (line ~836): replace "the lobby value of 0x8245d9a0(char) is INFERRED = full" by "outside a stage 0x8245d9a0(char) returns current = max (CONFIRMED)". No behaviour change. The book fountain already opens the Grimoire on 0x11 (nothing to build).
- **MN-grimoire-top-5 (test + render) BUILT 2026-11-27:** `grimoire_test.gd` extended with MN-grimoire-top-1..4; `grimoire_render.gd` already existed (action spacing now 45 ticks so a pen check finishes between presses).

- **Widget table switch-over (2026-12-04):** `Grimoire` TOP mode reads `grimoire_top` (65 widgets; x of 32..56 patched from the static init `0x828041c8` in `tools/menu_tables.mjs`), also the row list x / pitch / tracking (widgets 12..21). Look unchanged (render compared).
