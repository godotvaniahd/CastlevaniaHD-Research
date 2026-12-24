# Custom Match and Create a Team (pages 0x6, 0x7)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 10 / 11: read and written, nothing else to build); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces: [shared-widgets.md](shared-widgets.md) (markers §3, hold repeat §7b, widget tables as data §11); page header widgets (title, mode line, legend, pen) as [online-play.md](online-play.md).

| Field | Value |
|---|---|
| Page id(s) | **0x6** Custom Match (search filters: Country / Difficulty / Chapter / Begin Search), **0x7** Create a Team (Player Max / Private Slots / Country / Difficulty / Chapter / Create Team) |
| Ctor / vtable (exe) | 0x6: alloc 0xa0, ctor `0x82404480` (vtable `0x821e85b4`, page object 0x7c B, init `0x82404698`); 0x7: alloc 0xa0, ctor `0x824031d8` (vtable `0x821e8594`, page object 0xa8 B, init `0x824033c8`) |
| Callers | Match Setup A (row 1 -> 0x6, row 2 -> 0x7); 0x6 again from Select a Team B (a search with no team returns to Match Setup instead, team-search-select.md); 0x7 when the host disbands or loses the team (multiplayer-lobby.md, session last page 11 / 12 puts the cursor on Create Team) |
| Godot today | `godot/godot/ui/screens/online_menu.gd` (`Page.CREATE`, `Page.CUSTOM`): rows from code; Private Slots and Country hidden, Team Type and Port rows ours (DECISIONS 2026-11-08 / 11-17) |
| Test | `godot/godot/tests/ui/online_menu_test.gd` |
| M3 task file | M3/14 (build: MN-custom-match-create-team-1..8); online build tasks M5/20, M5/32 |
| Built from guesswork | none left (SE kind 2, arrow markers, row layout, `create0_r0` and hint 16/577 built from the exe 2026-12-03); our Team Type / Port rows (DECISIONS) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| 0x7 init | `0x824033c8` | page object: 24 widgets `+0..+0x5c`, pen `+0x60`, 5 arrow pairs `+0x64..+0x74`, slot `+0x78`, draw key `+0x7c`, **row `+0x80`**, current `+0x84`, draw `+0x85`, leaving `+0x86`, values `+0x88` Player Max - 2, `+0x8c` private slots, `+0x90` country, `+0x94` Hard (0 / 1), `+0x98` chapter list index, `+0x9c` (row 5, unused), page `+0xa0`, `+0xa4` Hard unlocked (`0x822251e0(save, 6, 0, 0)` = chapter 6 cleared on Normal), `+0xa5` stage-list count (`[0x8291d9c8]` (`+0xd0` - `+0xcc`) / 4). Row = 5 when session `+0` (last page) is 11 or 12, else 0; session `+0` = 7. Values from the session record: max `+0xd4`, private `+0xdc`, country `+0x932`, difficulty `+0x931` (2 = Hard falls back to 1 when Hard is locked), chapter `+0x934` (0 or not open at that difficulty, `0x82225238(save, ch, hard, 0)`, -> 1; index = `0x825926b0(ch)`, < 0 -> 0) | `_enter(CREATE)`, `static_max`, `SaveData.sel_*` | partly |
| 0x7 ctor | `0x824031d8` | slot `0x82470c18`, widgets `0x82403d68`, pen, arrows `0x82404110`, hint + pen `0x82403fe0`, cards mode 0 | `_enter` | partly |
| 0x7 vtable | `0x821e8594` | dtor `0x824032c0`, vt+0xc `0x82403390` -> input `0x82403560`, vt+0x10 `0x82403398` -> update `0x824039e0` (pen, arrow pulses `0x823dba88`, arrows animated only on the cursor row, draw flags), vt+0x14 `0x824033a0` -> draw-prep `0x82403af8`, vt+0x18 `0x824033a8` widgets while `+0x85` | `MenuFrame` | partly |
| 0x7 value text | `0x82404280(row)` | row 0 "%d" (`0x821e8360`) of index + 2; 1 "%d"; 2 country text `0x821d1930`[v]; 3 difficulty text `0x821d1938`[v]; 4 "%d" of `0x82592710(index)` (stage id); 5 none; into value widget `0x821d1918`[row]. Row 2 also moves widget 13 to y 534 + 20 when its text has more than one line (`0x820f8cdc` = 20) | `_value`, `_draw_values` | partly (no Country / Private) |
| 0x7 chapter walk | `0x824043d8(dir)` | from index `+0x98`: while chapter `0x82592710(i)` is not open (`0x82225238(save, ch, Hard, 0)`), i += dir; out of range -> 0; index 0 is always taken; returns 1 when the index changed | `_fix_chapter`, `chapters()` | equivalent (list of open chapters) |
| 0x6 init | `0x82404698` | page object: 17 widgets `+0..+0x40`, pen `+0x44`, 3 arrow pairs `+0x48..+0x50`, slot `+0x54`, draw key `+0x58`, row `+0x5c`, current `+0x60`, draw `+0x61`, leaving `+0x62`, values `+0x64` country (0 Your Country Only, 1 Unlimited), `+0x68` difficulty (0 Any, 1 Normal, 2 Hard), `+0x6c` chapter (0 Any, else list index + 1), `+0x70` (row 3), page `+0x74`, `+0x78` Hard unlocked, `+0x79` stage count. Values from save singleton bytes `+0x4d48` / `+0x4d49` / `+0x4d4a`; row = 3 (Begin Search) when session `+0` is 8, 9 or 13, else 0; session `+0` = 6. Ctor clears session `+0xe5` (Quick Match flag) | `_enter(CUSTOM)`, `f_hard`, `f_chapter` | partly |
| 0x6 vtable | `0x821e85b4` | dtor `0x82404570` (**writes the three filter values back to save `+0x4d48..+0x4d4a`**), vt+0xc `0x82404660` -> input `0x824047a0`, vt+0x10 `0x82404668` -> update `0x82404be8` (as 0x7), vt+0x14 `0x82404670` -> draw-prep `0x82404d00`, vt+0x18 `0x82404678` widgets | `MenuFrame` | partly |
| 0x6 value text | `0x82405460(row)` | row 0 country `0x821d171c`[v]; 1 difficulty `0x821d15ac`[v] (Any / Normal / Hard); 2 v == 0 -> "Any" 16/102, else "%d" of `0x82592710(v - 1)`; 3 none. Row 0 moves widget 8 to y 410 + 20 when two lines | `_filter_value` | partly |
| 0x6 chapter walk | `0x824055b8(dir)` | as 0x7 over values 0..count (0 = Any always taken), open test at Hard = (difficulty == 2), else Normal | `_change_filter` | equivalent |
| arrows | `0x82404110` (0x7), `0x82405300` (0x6) | one left / right marker pair per value row (`0x823db980(0)`, ui_obj00 left / right; static `_0`, `+0x19` animated set each frame to row == cursor); positions below | none (drawn triangles, ours) | NOT BUILT |

## Input (CONFIRMED; `0x82403560` page 0x7, `0x824047a0` page 0x6)
| Input | Create a Team (0x7) | Custom Match (0x6) |
|---|---|---|
| Up / Down (press + repeat as Online Play) | rows 0..5, wrap; **in Survival (session `+4` == 0) row 4 (Chapter) is skipped** both ways | rows 0..3, wrap; Survival skips row 2 (Chapter) |
| Row change | hint + pen move, SE kind 1 | same |
| Left / Right (`0x823dc528(3 / 4)`, press + repeat) on a value row | value -1 / +1 with wrap over the row's count: row 0 count 5 (Player Max 2..6), row 1 count = Player Max (private 0..max - 1), row 2 count 2, row 3 count 2 (**1 while Hard is locked**: the value stays Normal), row 4 count = stage-list count. After the step: row 0 -> private >= max becomes max - 1 (row 1 text refresh); row 3 -> chapter walk -1, row 4 refresh if it moved; row 4 -> chapter walk in the pressed direction. Value text refresh; the pressed side's marker pulses 0.5 s (`+0x14` = 0.5, `0x82103838`); **SE kind 2 on every press, also when the value cannot change** | row 0 count 2, row 1 count 3 (2 while Hard is locked: Any / Normal), row 2 count stage count + 1; row 1 -> chapter walk -1 (row 2 refresh), row 2 -> walk in the pressed direction; pulse, SE kind 2. Left / right do nothing on row 3 |
| A (fresh) | **only on row 5 (Create Team)**: leaving, pen check, next **page 0xb** forward, session: `+0xd4` = max, `+0xd8` = max - private (public slots), `+0xdc` = private, `+0x930` = Survival, `+0x931` = 2 if Hard else 1, `+0x934` = Co-op ? stage id `0x82592710(index)` : 0, `+0x932` = country; SE kind 4, SE 6 at the turn. A on rows 0..4: nothing, no SE | **only on row 3 (Begin Search)**: pen check, next **page 8** (Custom Match search) forward, session `+0x930` = Survival, `+0x931` = Any -> 3 / Normal -> 1 / Hard -> 2, `+0x934` = Co-op and chapter != Any ? stage id : 0, `+0x932` = country; SE 4, SE 6 at the turn |
| B (fresh) | page 3 backward, SE 0 + 6 | page 3 backward, SE 0 + 6 |

## Row order (CONFIRMED, re-checked 2026-12-07)
Create a Team rows, the same in Co-op and Survival: **0 Player Max, 1 Private Slots, 2 Country, 3 Difficulty, 4 Chapter, 5 Create Team**; Survival only skips (input) and hides (widgets 17..19) row 4. Evidence: value text `0x82404280` (row 2 -> country table `0x821d1930`, row 3 -> difficulty table `0x821d1938`, row 4 -> stage id `0x82592710`, row 5 none); input `0x82403560` (row 3 count `0x821d190c`, minus 1 while Hard is locked, then the chapter walk `0x824043d8(-1)` and a row-4 refresh; row 4 count = stage-list count `+0xa5`); widget table `0x82403d68` label y 253 / 375 / 497 / 619 / 741 / 924 in that order. So Country is above Difficulty, and our Port row (in the hidden Country slot, MN-custom-match-create-team-1) is correctly **above** Difficulty: Godot rows Player Max / Team Type / Port / Difficulty / [Chapter] / Create Team (`online_menu.gd:100-111`, slots 0..5). `tests/survival/survival_mode_test.gd:31` and `:40` still expected Port below Difficulty (written before the 2026-12-03 rebuild): the test is wrong, not the menu; `tests/ui/online_menu_test.gd:119` already checks the right order.

## Exe data (CONFIRMED 2026-12-03)

### Page 0x7 widget table (24 entries, `0x82403d68`)
Ids `0x821d1748`, style `0x821d17a8`, align `0x821d1808`, tracking `0x821d1868`, x / y `0x828facb0`, scale `0x828fad70`. Black label rows `0x821d18d0` [5, 8, 11, 14, 17, 20], red copies `0x821d18e8` [6, 9, 12, 15, 18, 21], mode line ids `0x821d18c8` [16/133, 16/138] -> widget 2, value widgets `0x821d1918` [7, 10, 13, 16, 19, 20], row counts `0x821d1900` [5, -, 2, 2]. **Static initializer `0x82809060`: x of widgets 1..4 = `[0x82925750]` = 816; x of widgets 7, 10, 13, 16, 19 = `[0x82925754]` = (1872 + 1168) / 2 = 1520** (`0x82808fa0`, `0x82808fc0`; `[0x82925744]` = 1168 + 704 = 1872 by `0x82808f24`). **Arrow y table `0x82925760` (s32, `0x828090a0`) = value y - 28 = 258, 382, 506, 630, 754.**

| # | Text | style / align / tracking | 1080p x, y | scale |
|---|---|---|---|---|
| 0 | hint (initial 16/112 "Create your team.", replaced at once by the row hint: never seen) | 0 / centre / 0 | (960, 87) | 1.4 (frame hint) |
| 1 | "Multiplayer" 16/239 | 0 / centre / -100 | (816, 240) | 2.0 |
| 2 | mode line (16/133 / 16/138) | 0 / centre / -100 | (816, 318) | 1.7 |
| 3 | "" (never set) | 0 / centre / -100 | (816, 366) | 1.7 |
| 4 | "Create a Team" 16/114 | 0 / centre / -100 | (816, 600) | 1.5 |
| 5 / 6 | "Player Max" 16/109 / red copy | 0 / left / -100 | (1264, 253) / (1263, 252) | 1.17 x 1.44 |
| 7 | value: Player Max | 1 (arrab) / centre / -50 | (1520, 286) | 1.5 |
| 8 / 9 | "Private Slots" 16/116 | 0 / left / -100 | (1264, 375) / (1263, 374) | 1.17 x 1.44 |
| 10 | value: private slots | 1 / centre / -50 | (1520, 410) | 1.5 |
| 11 / 12 | "Country" 16/130 | 0 / left / -100 | (1264, 497) / (1263, 496) | 1.17 x 1.44 |
| 13 | value: 16/89 "Your Country Only" / 16/306 "Unlimited" | 1 / centre / -100 | (1520, 534; +20 when 2 lines) | 1.5 |
| 14 / 15 | "Difficulty" 16/262 | 0 / left / -100 | (1264, 619) / (1263, 618) | 1.17 x 1.44 |
| 16 | value: 16/104 "Normal" / 16/103 "Hard" | 1 / centre / -100 | (1520, 658) | 1.5 |
| 17 / 18 | "Chapter" 12/179 | 0 / left / -100 | (1264, 741) / (1263, 740) | 1.17 x 1.44 |
| 19 | value: chapter "%d" | 1 / centre / -100 | (1520, 782) | 1.5 |
| 20 / 21 | "Create Team" 16/100 | 0 / left / -100 | (1264, 924) / (1263, 923) | 1.17 x 1.44 |
| 22 / 23 | "OK" / "Back" | 0 / left / -100 | **(654, 985) / (894, 985)** (legend on the left page) | 1.0 |

Row hints (`0x82403fe0`): 16/580 "Set a maximum number of players for the team.", 16/581 (Private Slots), 16/578 "Set which countries you want to play with.", 16/577 "Set the game difficulty.", 16/519 "Select a chapter to play.", 16/638 "Make a team with these settings." Pen at the black row - (20, 19). Colours: all black, red copies (255, 0, 0); red copy shown on the cursor row. **Survival hides widgets 17..19** (Chapter label, red copy, value) and the row-4 arrows.

### Page 0x6 widget table (17 entries, `0x82404f70`)
Ids `0x821d15b8`, style `0x821d1600`, align `0x821d1648`, tracking `0x821d1690`, x / y `0x828fae68`, scale `0x828faef0`. Black rows `0x821d16dc` [4, 9, 12, 5], red `0x821d16ec` [6, 10, 13, 7], mode line `0x821d16d4`, value widgets `0x821d170c` [8, 11, 14, 5], counts `0x821d16fc` [2, 3, -, 1]. **Static initializer `0x828094c8`: x of 1..3 = 816 (`[0x829257c8]`), x of 8, 11, 14 = 1520 (`[0x829257cc]`); arrow y s32 `0x829257d8` = 382, 506, 630 (`0x82809500`).**

| # | Text | style / align / tracking | 1080p x, y | scale |
|---|---|---|---|---|
| 0 | hint | 0 / centre / 0 | (960, 87) | 1.4 |
| 1 / 2 / 3 | "Multiplayer" / mode line / "Custom Match" 16/119 | 0 / centre / -100 | (816, 240 / 318 / 600) | 2.0 / 1.7 / 1.5 |
| 4 / 6 | "Country" 16/130 / red | 0 / left / -100 | (1264, 375) / (1263, 374) | 1.17 x 1.44 |
| 5 / 7 | "Begin Search" 16/123 / red | 0 / left / -100 | (1264, 802) / (1263, 801) | 1.17 x 1.44 |
| 8 | value: country | 1 / centre / -100 | (1520, 410; +20 when 2 lines) | 1.5 |
| 9 / 10 | "Difficulty" 16/262 | 0 / left / -100 | (1264, 497) / (1263, 496) | 1.17 x 1.44 |
| 11 | value: 16/102 "Any" / 16/104 "Normal" / 16/103 "Hard" | 1 / centre / -100 | (1520, 534) | 1.5 |
| 12 / 13 | "Chapter" 12/179 | 0 / left / -100 | (1264, 619) / (1263, 618) | 1.17 x 1.44 |
| 14 | value: "Any" or "%d" | 1 / centre / -100 | (1520, 658) | 1.5 |
| 15 / 16 | "OK" / "Back" | 0 / left / -100 | (1354, 985) / (1594, 985) | 1.0 |

Row hints (`0x824051e8`): 16/578, 16/577, 16/519, 16/579 "Search with the criteria you specified." Survival hides widgets 12..14 and the row-2 arrows.

### Pictures, arrows, glyphs
- Both: `matching_l0` (`+0x1e0`) at (464, 144); **`create0_r0` (`+0x1e8`) at (1168, 290) on 0x7 and at (1168, 174) on 0x6** (own size; Godot draws it at the page origin (1168, 144) on both).
- Arrow markers (ui_obj00 left / right, shared-widgets.md §3), top-left: 0x7 rows 0, 1: x **1430 / 1578**; rows 2..4: x **1336 / 1672**; y 258 / 382 / 506 / 630 / 754. 0x6: x 1336 / 1672 on all three rows, y 382 / 506 / 630. Left x = 1520 - w, right x = 1520 + w - 32, w = 90 (`0x821dab1c`) or 184 (`0x821e00d4`). Bobbing only on the cursor row; a press pulses that side 0.5 s.
- Legend: A / B `ranktex_0` cells at the "OK" / "Back" widget - (54, 37): 0x7 **(600, 948) / (840, 948)**, 0x6 (1300, 948) / (1540, 948).

## Checklist
- [x] 1. Page and class: both pages, vtables, page objects, init, value tables, walks (tables above).
- [x] 2. Layout: both pages drawn from `create_team.json` / `custom_match.json` (`OnlineLayout`): rows at the exe y (Create a Team 253 / 375 / 497 / 619 / 741 / 924, Custom 497 / 619 / 802), `create0_r0` at (1168, 290) / (1168, 174), `MenuMarker` pairs at the exe positions; our Team Type / Port rows take the hidden Private Slots / Country slots (MN-custom-match-create-team-1, -2, -3).
- [x] 3. Texts and fonts: labels mlscv 1.17 x 1.44, values arrab 1.5 centred at x 1520, hints by row from the text table (16/580, 577, 519, 638, 579).
- [x] 4. Cursor and input: rows, wraps, Survival skip, left / right with repeat and wrap over the counts, A only on the last row (silent, no pen check on the value rows) (MN-custom-match-create-team-4).
- [x] 5. Transitions and timings: A = pen check + forward turn (Create Team opens the blank page 0xb); B = backward to 3; row 5 start after a disband (`OnlineMenu.session_last` 11 / 12), row 3 start after a search (8 / 9 / 13).
- [x] 6. Sounds: row SE 1, value SE 2 on every left / right (also unchanged, no NG when Hard is locked), A SE 4 + 6 (Create Team / Begin Search only), B SE 0 + 6.
- [x] 7. Data shown and source: Create a Team values persist (`OnlineMenu.static_max`, `SaveData.sel_*`); Custom filters persist as statics (`f_hard`, `f_chapter`; runtime only, CONFIRMED); chapters = open chapters, Hard needs chapter 6 cleared.
- [x] 8. Actions, popups and sub-pages: no popups; Create Team opens the create page 0xb (`SearchOverlay`); Begin Search opens the search page 8 (team-search-select.md).
- [x] 9. Online, co-op, DLC and trial variants: Survival hides the Chapter row and sends chapter 0; DLC chapters are in the stage list count (open test per save); Private Slots / Country are Xbox LIVE session settings (questions Q3, Q4). **Closed 2026-12-24 (M8/06):** the open parts are Xbox LIVE only (Gamer Card, invites, Party, rich presence, Private Slots, Country, voice icon) and stay unbuilt by decision (DECISIONS 2026-12-04).
- [x] 10. Glyphs and help bar: hint per row (frame hint), legend A / B cells (0x7 on the left page at (600, 948) / (840, 948)); Godot `set_buttons(.., "row_left")` for arrow pages.
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines.
- [x] 12. Render + test: `tests/ui/online_menu_test.gd`, render `tests/tools/online_pages_render.gd` (scratchpad `render/online_03_create_team.png`, `online_03b_create_team_survival.png`, `online_04_custom_match.png`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- Built from guesswork, shipped: value-change SE (kind 1, exe 2), Hard-locked NG sound (SE 2), arrow markers, row layout pitch, `create0_r0` y, Difficulty hint text (ours "Select a difficulty.", exe 16/577); `f_hard` / `f_chapter` persist as statics (session only, confirmed by M8/05 C.1 below)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix -- agrees: 0x6 Custom Match = `MatchingMenu_Custom`, 0x7 Create a Team = `MatchingMenu_Create`; both `BookMenu::MenuBase` pages with the 8-slot vtable per shared-widgets map (slots 0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront; Xenon slot N = PS3 N+1); net-state differences belong to M5
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why -- more from the demo: names `MatchingMenu_Custom` / `MatchingMenu_Create` and their `Internal` helpers; arrow markers = `BookMenu::Arrow` / `ArrowDouble`, value SE = `BookMenu::PlaySe` (shared-widgets map); Xenon save boundaries settle filter persistence independently of PS3
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason -- The PS3 symbol index alone did not establish filter persistence, SE kinds, row pitch or hint text. M8/05 C.1 below records the Xenon confirmations.

## Fix list (Sonnet; values above)
- **MN-custom-match-create-team-1 (tables as data):** add `create_team` (0x821d1748 / 0x821d17a8 / 0x828facb0 / 0x828fad70 / 0x821d1808 / 0x821d1868, n 24; patches: 1..4 x 816, 7 / 10 / 13 / 16 / 19 x 1520) and `custom_match` (0x821d15b8 / 0x821d1600 / 0x828fae68 / 0x828faef0 / 0x821d1648 / 0x821d1690, n 17; patches: 1..3 x 816, 8 / 11 / 14 x 1520) to `tools/menu_tables.mjs` (builder) and draw both pages from `MenuWidgetTable`: labels at the exe y (Create a Team 253 / 375 / 497 / 619 / 741 / 924, Custom 375 / 497 / 619 / 802), values arrab 1.5 centred at x 1520, red copy on the cursor row, the country value 20 px lower when it wraps; hint texts 16/577 etc. Our extra rows (Team Type, Port: DECISIONS) go into the hidden rows' slots: Team Type in the Private Slots slot (y 375), Port in the Country slot (y 497), so the exe y of Difficulty / Chapter / Create Team stay. **Built 2026-12-03.**
- **MN-custom-match-create-team-2 (pictures):** `create0_r0` top-left (1168, 290) on Create a Team, (1168, 174) on Custom Match (720p (778.67, 193.33) / (778.67, 116)). **Built 2026-12-03.**
- **MN-custom-match-create-team-3 (arrow markers):** `MenuMarker` left / right pairs at the positions above (720p = x 2/3), bobbing only on the cursor row, the pressed side pulses 0.5 s; no markers for hidden rows (Survival Chapter). **Built 2026-12-03.**
- **MN-custom-match-create-team-4 (input and SE):** left / right with press + repeat, wrap over the counts; SE kind 2 on every press (also Hard locked: the value stays Normal, no NG); private clamp on Player Max; chapter walk after a difficulty change (downward) and on the Chapter row (pressed direction, Any / first chapter always taken); A only on Create Team / Begin Search (SE 4, pen check, turn SE 6); B to Match Setup (SE 0 + 6); start row Create Team after a disband / lost team, Begin Search after a search or list. **Built 2026-12-03.**
- **MN-custom-match-create-team-5 (Private Slots, needs Q3):** the exe stores public = max - private and Xbox LIVE reserves the private slots for invited friends. Our teams have Public / Invite Only (Team Type) instead; no slot split exists in our server. Do not build until main answers. **Not built** (Q3 answered 2026-12-04: stays hidden).
- **MN-custom-match-create-team-6 (Country, needs Q4):** the exe row filters by the console country (Your Country Only / Unlimited, XUser country property 0x10040005, `0x82442568`). Our server has no country; keep hidden until main answers. **Not built** (Q4 answered 2026-12-04: stays hidden).
- **MN-custom-match-create-team-7 (persist):** Custom Match filters keep their values between visits (the exe keeps them in the save singleton for the session, not in the save file: CONFIRMED): keep `f_hard` / `f_chapter` as statics, not reset on `_enter`. **Built 2026-12-03.**
- **MN-custom-match-create-team-8 (test + render):** `online_menu_test`: counts / wraps per row, private clamp, chapter walk skips locked chapters, Hard locked keeps Normal with SE 2, Survival skips Chapter, A only on the last row, session values written; render both pages (all rows, Survival) vs captures 03 / 04. **Built 2026-12-03.**

## Questions for main (Xbox LIVE features without a direct equivalent; not decided here)
- **Q3** Private Slots (16/116): Answered 2026-12-04: Xbox LIVE service, stays hidden; Team Type Public / Invite Only is ours (DECISIONS).
- **Q4** Country row and filter (16/130): Answered 2026-12-04: Xbox LIVE service, stays hidden (DECISIONS).

## M8/05 C.1 value pass (2026-12-13)
- Custom Match filters are session-only, CONFIRMED: the dtor `0x82404570` writes singleton `+0x4d48..+0x4d4a`, the singleton ctor zeroes them, and the saved block is only `+0x1018..+0x4b18` ([SAVE.md](../SAVE.md)). Godot's statics match. No fix.
- SE kinds, row layout, `create0_r0` y and hint text: CONFIRMED and built (MN-custom-match-create-team-1..4); step 13 lists the older state.
- **M5 (held):** the session record values and the search / create properties sent from these pages.
