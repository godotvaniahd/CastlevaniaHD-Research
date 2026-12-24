# Online Play and Match Setup (pages 0x2, 0x3)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 10 / 11: read and written, nothing else to build); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces: [shared-widgets.md](shared-widgets.md) (book, frame hint §2, markers §3, hold repeat §7b, menu music §9, widget tables as data §11). Older summary: MENU_REFERENCE.md "Multiplayer lobby from the exe" (its row scale 1.4 and pen offset (20, 3) are corrected here).

| Field | Value |
|---|---|
| Page id(s) | **0x2** Online Play (Co-op Mode / Survival Mode / Xbox LIVE Party), **0x3** Match Setup (Quick Match / Custom Match / Create a Team) |
| Ctor / vtable (exe) | 0x2: factory case selects menu music group 1 (BGM_003), alloc 0xa0, ctor `0x82409320` (page base `0x823d9de8`, vtable `0x821e8608`, page object 0x44 B at `+0x9c`); 0x3: alloc 0xa0, ctor `0x8240cc50` (vtable `0x821e865c`, page object 0x48 B, init `0x8240cf00`) |
| Callers | 0x2: main menu Multiplayer row (main-menu.md), Match Setup B, the search pages when an invite join ends without a team (team-search-select.md); 0x3: Online Play A, Custom Match / Create a Team B, team search / join failures, client Leave This Team, client team lost (multiplayer-lobby.md) |
| Godot today | `godot/godot/ui/screens/online_menu.gd` (`Page.ONLINE`, `Page.MATCH`), rows from code, positions partly the exe's |
| Test | `godot/godot/tests/ui/online_menu_test.gd` |
| M3 task file | M3/14 (build: MN-online-play-1..7); online build tasks M5/20, M5/32, M5/33 |
| Built from guesswork | none left (built from the exe tables 2026-12-03); our Nickname row (DECISIONS) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| 0x2 ctor | `0x82409320` | page object: 11 widget pointers `+0..+0x28`, pen `+0x2c` (`0x823dc9a0`), render slot `+0x30` (`0x82470c18`), draw key `+0x34` (`0x82619bf0`), cursor `+0x38`, page current `+0x3c`, draw flag `+0x3d`, leaving `+0x3e`, page `+0x40`. Cursor = 1 (Survival Mode) when session `+4` (mode) is 0, else 0; session `+0` (last page) = 2; rich presence `0x82224210(3, 3)`; widgets; hint + pen; player cards mode 0 (`0x82401300(0)`, six empty crests) | `OnlineMenu._enter(ONLINE)` | CONFIRMED (table below) |
| 0x2 vtable | `0x821e8608` | dtor `0x82409458`, vt+4 `0x823d9f48`, vt+8 `0x823d8b20`, vt+0xc `0x82409500` -> input `0x824095f0`, vt+0x10 `0x82409508` (pen update `0x823dcb20`; `+0x3d` = page current, not leaving, no leaf between 0.2 and 0.8; `+0x3c` = page current), vt+0x14 `0x824095c8` -> draw-prep `0x82409800`, vt+0x18 `0x824095d0` (widgets `0x823da700` while `+0x3d`) | `MenuFrame` | FAITHFUL (frame), rest below |
| 0x2 widgets | `0x82409ab0` | 11 widgets from the data table below, all black; widget 0 through the frame hint style; the red row copies (255, 0, 0, 255) | `set_rows` | CONFIRMED (table below, scale 1.35 x 1.5) |
| 0x2 hint + pen | `0x82409cc0(row)` | pen to the black row widget - (17, 22) (`0x821bd490`, `0x821c20a0`) via `0x823dc940`; hint widget 0 = 16/72, 16/71, 16/584 by row, re-placed by `0x823dc8b8` | `MenuList` pen | CONFIRMED (row - (17, 22)) |
| 0x2 draw-prep | `0x82409800` | widget visible = page current; pictures (below); legend glyph cells; pen draw `0x823dcbc0`; red row i shown only when i == cursor | `_set_art`, `set_buttons` | partly (flipped picture missing) |
| 0x2 input | `0x824095f0` | table "Input" below | `MenuList`, `_on_confirm`, `_on_back` | partly |
| 0x3 init / ctor | `0x8240cf00`, `0x8240cc50` | page object: 12 widgets `+0..+0x2c`, pen `+0x30`, slot `+0x34`, draw key `+0x38`, cursor `+0x3c`, current `+0x40`, draw `+0x41`, leaving `+0x42`, page `+0x44`. Cursor from session `+0` (the page we came from): 6 -> 1, 7 -> 2, 8 -> (session `+0xe5` == 0 ? 1 : 0), else 0; then session `+0` = 3; presence `0x82224210(3, mode == Co-op ? 1 : 2)`; widgets `0x8240d3c8`; pen; hint `0x8240d620`; cards mode 0 | `_enter(MATCH)`, `_last` | CONFIRMED (Godot `OnlineState.session_last`) |
| 0x3 vtable | `0x821e865c` | dtor `0x8240cd30`, vt+0xc `0x8240cdd8` (input `0x8240cfd0` **only while save `+0x4d40` == 0**, i.e. no sign-in / link notice pending, network-error.md), vt+0x10 `0x8240ce18` (as 0x2), vt+0x14 `0x8240ced8` -> draw-prep `0x8240d1c8`, vt+0x18 `0x8240cee0` widgets | `MenuFrame` | gate NOT BUILT |
| 0x3 widgets | `0x8240d3c8` | 12 widgets; widget 2 = mode line from `0x821d0ee4` (16/133 Co-op Mode / 16/138 Survival Mode by session `+4`) | `_draw_left` | partly |
| 0x3 hint + pen | `0x8240d620(row)` | pen at the black row - (20, 19) (`0x820f8cdc`, `0x821bfb94`); hint 16/63, 16/62, 16/58 by row | `MenuList` | CONFIRMED (row - (20, 19)) |

## Input (both pages; CONFIRMED)
| Input | Online Play (0x2) | Match Setup (0x3) |
|---|---|---|
| Up (pad 1 / stick 0x11: held `0x824451b0`, then press + repeat `0x824452a0`) | row - 1, wrap 0 -> 2 | same |
| Down (`0x823dc490(2)` held, `0x823dc528(2)` press + repeat) | row + 1, wrap 2 -> 0 | same |
| Row change | hint + pen move, **SE kind 1** | same |
| A (`0x82445228(0xd)`, fresh) | rows 0 / 1: leaving, pen check `0x823dca50(-1)`, next **page 3** forward, session `+4` = 1 (row 0, Co-op) / 0 (row 1, Survival), **SE kind 4**; the page turns when the pen check ends (`pen +0x11`), **SE kind 6**. Row 2 (Xbox LIVE Party): `0x827548e0(pad, 1)` = the Xbox party UI, **no page change, no SE** | row 0 -> **page 5** (Quick Match search), 1 -> **6** (Custom Match), 2 -> **7** (Create a Team), forward; pen check, SE 4, then SE 6 at the turn |
| B (`0xe`, fresh) | next **page 0x10** (leave page) backward, SE kind 0 then kind 6 at once; page 0x10 turns back to the main menu 0x27 (network-error.md) | next **page 2** backward, SE 0 then 6 |
| Repeat | held direction: press, 0.5 s, then every 100 ms (book open, shared-widgets.md §7b) | same |
No wrap gaps, no greyed rows: every row is selectable in both pages (the trial / sign-in tests happen before page 2 is opened, main-menu.md).

## Exe data (CONFIRMED 2026-12-03)

### Page 0x2 widget table (data arrays, 11 entries, loop in `0x82409ab0`)
Text ids u32 `0x821d1188`, style u32 `0x821d11b4`, alignment u32 `0x821d11e0`, tracking s32 `0x821d120c` (x 36 for style 0, x 24 otherwise, `0x823dc5c0`), x / y f32 pairs `0x828fb308`, scale f32 pairs `0x828fb360`. Black rows = widgets `0x821d1238` [3, 4, 5]; red copies `0x821d1244` [6, 7, 8]. **x of widgets 1 and 2 are 0 in the image; the static initializer `0x8280a858` sets both to `[0x829259e0]` = (1168 + 464) / 2 = 816** (`0x8280a788`).

| # | Text | style / align / tracking | 1080p x, y | scale | colour |
|---|---|---|---|---|---|
| 0 | hint (row hint, frame hint style) | 0 / centre / 0 | (960, 87) | 1.4 | white, outline |
| 1 | "Multiplayer" 16/239 | 0 / centre / -100 | (816, 240) | 2.0 | black |
| 2 | "Select a game mode." 16/134 | 0 / centre / -100 | (816, 600) | 1.7 | black |
| 3..5 | "Co-op Mode" 16/133, "Survival Mode" 16/138, "Xbox LIVE Party" 16/511 | 0 / left / -100 | (1264, 446 / 517 / 588) | 1.35 x 1.5 | black |
| 6..8 | the same three, red copies | 0 / left / -100 | (1263, 445 / 516 / 587) | 1.35 x 1.5 | red, shown on the cursor row only |
| 9 | "OK" 16/287 | 0 / left / -100 | (1354, 985) | 1.0 | black |
| 10 | "Back" 16/294 | 0 / left / -100 | (1594, 985) | 1.0 | black |

Row hints (`0x82409cc0`): 16/72 "Join forces online and fight your way through the halls of Castlevania.", 16/71 "Fight online to be the last person standing.", 16/584 "Search for Xbox LIVE Party members' teams."

### Page 0x3 widget table (12 entries, `0x8240d3c8`)
Ids `0x821d0e24`, style `0x821d0e54`, align `0x821d0e84`, tracking `0x821d0eb4`, x / y `0x828fb688`, scale `0x828fb6e8`. Black rows `0x821d0eec` [4, 5, 6], red `0x821d0ef8` [7, 8, 9], mode line ids `0x821d0ee4` [16/133, 16/138]. **Static initializer `0x8280bb70`: x of widgets 1, 2, 3 = `[0x82925bec]` = 816** (`0x8280baa0`).

| # | Text | style / align / tracking | 1080p x, y | scale |
|---|---|---|---|---|
| 0 | hint | 0 / centre / 0 | (960, 87) | 1.4 (frame hint) |
| 1 | "Multiplayer" 16/239 | 0 / centre / -100 | (816, 240) | 2.0 |
| 2 | mode line: "Co-op Mode" 16/133 (session `+4` != 0) / "Survival Mode" 16/138 | 0 / centre / -100 | (816, 318) | 1.7 |
| 3 | "Match Setup" 16/302 | 0 / centre / -100 | (816, 600) | 1.5 |
| 4..6 | "Quick Match" 16/121, "Custom Match" 16/119, "Create a Team" 16/114 | 0 / left / -100 | (1264, 446 / 517 / 588) | 1.35 x 1.5 |
| 7..9 | red copies | 0 / left / -100 | (1263, 445 / 516 / 587) | 1.35 x 1.5 |
| 10 / 11 | "OK" / "Back" | 0 / left / -100 | (1354, 985) / (1594, 985) | 1.0 |

Row hints (`0x8240d620`): 16/63 "Join a Quick Match team.", 16/62 "Join a Custom Match team.", 16/58 "Create a team."

### Pictures and glyphs
- **0x2** (`0x82409800`, book slots shared-widgets.md §6): `matching2` (`+0x1d4`) top-left (464, 368); **`matching2` again at (464, 624) with its source rect flipped vertically** (src (0, h) - (w, 0), `0x823da2d0`); `matching2` at (1168, 726); `matching1` (`+0x1d0`) at (1168, 208). All own size (`0x823da0c8` / `0x823da2d0`, f1 = draw order, not scale).
- **0x3** (`0x8240d1c8`): `matching_l0` (`+0x1e0`) at (464, 144), `mode1_r0` (`+0x1e4`) at (1168, 144).
- Legend: `ranktex_0` A cell (0, 32)-(48, 80) and B cell (48, 32)-(96, 80), own size 48 px, top-left = the "OK" / "Back" widget position - (54, 37) = **(1300, 948)** and **(1540, 948)** on both pages.
- Pen: `p_pen2` (class `0x823dc9a0`) at the black row's position minus **(17, 22)** on 0x2 and **(20, 19)** on 0x3 (both CONFIRMED; MENU_REFERENCE's (20, 3) was a misread).

## Checklist
- [x] 1. Page and class: both pages, vtables, page objects, init, cursor start rules, callers (tables above).
- [x] 2. Layout: both pages drawn from the extracted tables (`OnlineLayout`, `assets/json/menus/online_play.json` / `match_setup.json`): row scale 1.35 x 1.5, red copies at (-1, -1) on the cursor row only, titles at x 816, pictures incl. the flipped `matching2`, legend cells; our Nickname row sits below the three exe rows (MN-online-play-1, -2).
- [x] 3. Texts and fonts: every id from the table (mlscv style 0, tracking -100); mode line from session `+4`; row hints from the text table (16/72, 71, 63, 62, 58).
- [x] 4. Cursor and input: 3 rows each, wrap, press + repeat, A / B per row; Match Setup ignores input while a notice popup is up (the modal popup = save `+0x4d40` != 0); start rows by the previous page (`OnlineMenu.session_last`, quick flag) (MN-online-play-3).
- [x] 5. Transitions and timings: A = pen check then the turn; B = backward turn at once; Online Play B -> leave page 0x10 (backward riffle >= 0.56 s, `NetworkNotice.leave_only`) -> main menu (MN-online-play-4).
- [x] 6. Sounds: move kind 1, A kind 4 + kind 6 at the turn, B kind 0 + 6; menu music group 1 (BGM_003) selected by page 2 (MN-shared-12). Xbox LIVE Party row: nothing to play (Q1).
- [x] 7. Data shown and source: session `+4` (mode line, Online Play start row = `OnlineMenu.survival`) and session `+0` (Match Setup start row = `OnlineMenu.session_last`).
- [x] 8. Actions, popups and sub-pages: no popups on these pages; A opens 3 / 5 / 6 / 7; Xbox LIVE Party opens the console party UI (not built: question Q1). **Closed 2026-12-24 (M8/06):** the open parts are Xbox LIVE only (Gamer Card, invites, Party, rich presence, Private Slots, Country, voice icon) and stay unbuilt by decision (DECISIONS 2026-12-04).
- [x] 9. Online, co-op, DLC and trial variants: Survival changes only the mode line and session `+4`; no host / client split (before a team exists); rich presence context set on both pages (Xbox, question Q2); trial / sign-in are refused on the main menu before page 2. **Closed 2026-12-24 (M8/06):** the open parts are Xbox LIVE only (Gamer Card, invites, Party, rich presence, Private Slots, Country, voice icon) and stay unbuilt by decision (DECISIONS 2026-12-04).
- [x] 10. Glyphs and help bar: hint = frame hint widget 0 with the row hint; legend A "OK" / B "Back" cells at (1300, 948) / (1540, 948) (Godot `set_buttons` row_right uses the cells).
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines; MENU_REFERENCE pointer.
- [x] 12. Render + test: `tests/ui/online_menu_test.gd` (row pitch, pen offsets, start rows, pictures, legend, SE log), render `tests/tools/online_pages_render.gd` (scratchpad `render/online_01_online_play.png`, `online_02_match_setup.png`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- INFERRED items: 0x2 widget positions (from MENU_REFERENCE) and row scale 1.4 (exe 1.35 x 1.5), pen offsets (17, 22) / (20, 19), flipped `matching2` picture missing, value SEs, our Nickname row (DECISIONS); all shipped as stated in the tables above
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix -- agrees: page class `MatchingMenu_Mode` / `MatchingMenu_Root` (0x2 Online Play and 0x3 Match Setup; role match, family name enough), both `BookMenu::MenuBase` pages with the 8-slot vtable per shared-widgets map (slots 0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront; Xenon slot N = PS3 N+1); `onSelect` / `onUpdate` / `onDrawPaper` / `onDrawFront` map to the routine table; matchmaking-state differences belong to M5 netcode
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why -- more from the demo: `MatchingMenu_Mode::onSelect/onUpdate/onDrawPaper/onDrawFront` and `MatchingMenu_Root::*` (game/ps3demo/index/vtables.tsv) can be Ghidra-read for row scale / pen offset later; 14-class `MatchingMenu_*` family names the whole online flow
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason -- INFERRED items left open: row scale, pen offsets, positions, SEs are numeric values the symbol index does not give (names only, not data); settle only by a Ghidra read of the PS3 `onDrawFront` (not run in this triage)

## Fix list (Sonnet; values above)
- **MN-online-play-1 (tables as data):** ask the builder of `tools/menu_tables.mjs` to add `online_play` (0x821d1188 / 0x821d11b4 / 0x828fb308 / 0x828fb360 / 0x821d11e0 / 0x821d120c, n 11) and `match_setup` (0x821d0e24 / 0x821d0e54 / 0x828fb688 / 0x828fb6e8 / 0x821d0e84 / 0x821d0eb4, n 12) with the static-initializer x patches (0x2: widgets 1, 2 = 816; 0x3: widgets 1, 2, 3 = 816); draw both pages through `MenuWidgetTable`: rows 1.35 x 1.5 (not 1.4), red copy on the cursor row only at (-1, -1), titles at x 816. Keep our Nickname row on Match Setup (DECISIONS 2026-11-17) below the three exe rows. **Built 2026-12-03.**
- **MN-online-play-2 (pictures):** Online Play: add the vertically flipped `matching2` at (464, 624) (720p (309.33, 416)); keep the other three. Match Setup: `matching_l0` (464, 144), `mode1_r0` (1168, 144) (already). **Built 2026-12-03.**
- **MN-online-play-3 (cursor start):** Online Play: row 1 when Survival is the stored mode, else 0 (built). Match Setup: from the page we came from: Custom Match -> 1, Create a Team -> 2, team search -> 1 after a Custom search, 0 after a Quick Match, else 0 (replaces `_last`). **Built 2026-12-03.**
- **MN-online-play-4 (input, SE, turns):** pen offsets (17, 22) / (20, 19) from the black row; A on rows 0 / 1 of Online Play and every row of Match Setup: SE kind 4, pen check, the page turns when the check ends (SE kind 6); B: SE 0 + 6 at once, backward turn; Online Play B goes through the leave page 0x10 (MN-network-error-1) to the main menu; Match Setup ignores input while a network notice is pending. **Built 2026-12-03.**
- **MN-online-play-5 (Xbox LIVE Party row, needs main's answer Q1):** the exe row opens the console party UI and stays on the page. Our build hides it (DECISIONS 2026-11-08). No direct equivalent; candidates for main: keep hidden, or a row for our invite code (Join by Code). Do not build until answered. **Not built** (Q1 answered 2026-12-04: stays hidden).
- **MN-online-play-6 (rich presence, needs Q2):** the exe sets an Xbox presence string on both pages (`0x82224210(3, 3)`, `(3, 1 / 2)`); our build has none. Nothing to build unless main decides otherwise. **Not built** (Q2 answered 2026-12-04).
- **MN-online-play-7 (test + render):** `online_menu_test`: row scale, pen offsets, start rows, SE log (1 / 4 + 6 / 0 + 6), Match Setup input gate; render both pages (`tests/tools/lobby_online_render.gd`) against captures 01 / 02 (PS3 layout, Xbox texts). **Built 2026-12-03.**

## Questions for main (Xbox LIVE features without a direct equivalent; not decided here)
- **Q1** Xbox LIVE Party row (16/511, page 2 row 2): Answered 2026-12-04: Xbox LIVE service, stays hidden (DECISIONS).
- **Q2** Rich presence contexts set by pages 2 / 3 / 4..8: Answered 2026-12-04: Xbox LIVE service, not built (DECISIONS).

## M8/05 C.1 value pass (2026-12-13)
- All layout values, pen offsets, row scale and SEs are CONFIRMED and built (MN-online-play-1..4); step 13 lists the older state. Constants re-read from the image: 17 (`0x821bd490`), 22 (`0x821c20a0`), 20 (`0x820f8cdc`), 19 (`0x821bfb94`). No PS3 body read needed. No fix.
- **M5 (held):** session / matchmaking state behind these pages (mode, last page, party, presence) belongs to M5.
