# Main menu
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | 0x27 (first page after the title: title state 16 writes lobby `+0x398` = 0x27) |
| Class (exe) | ctor `0x8243d938` (alloc 0xa0, base `0x823d9de8`), vtable `0x821e9168`; page body object (0x90 bytes) at page `+0x9c` |
| Godot today | `godot/ui/screens/main_menu.gd` (on `MenuFrame`) |
| Test | `godot/tests/ui/main_menu_test.gd`, `title_flow_test.gd` (main menu part) |
| M3 task file | M3/02 |
| Built from guesswork | row / hint / legend positions (by eye), Help & Options hint text, B action, start row |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor | `0x8243d938` | body object; body `+0x84` = (region == 0, Japan); `+0x58` = pad; calls init | `_ready` | FAITHFUL (structure) |
| init | `0x8243dd10` | widgets `0x8243ead0`; pen cursor `0x823dc9a0`; start row from the previous page (below); hint `0x8243ee30`; player cards `0x82401300(0)`; save `+0xfc8` = 0; return-to-title helper (0x14 bytes) at `+0x74` | `_ready`, `set_rows` | INFERRED (start row missing) |
| widgets | `0x8243ead0` | 21 text widgets from the tables below; rows 10..18 red copies; trial: Download Content rows read "Unlock Full Game", Multiplayer / Replays / Storage Device red copies grey | `set_rows` | INFERRED (positions by eye) |
| hint + pen | `0x8243ee30(row)` | pen to (row x - 20, row y - 20); hint widget = per-row text (table below) | `_on_moved`, `MenuList._place_pen` | INFERRED |
| update (vt+0x10) | `0x8243db98` | pen update `0x823dcb20`; draw flag while the book is not turning (page flip progress < 0.2 or > 0.8, `0x82103d38` / `0x821c497c`); popup + helper update | `MenuList._process` | FAITHFUL (no draw during flips not built) |
| draw (vt+0x18) | `0x8243dc90` | text widgets `0x823da700`, popup, helper | `MenuList._draw` | INFERRED |
| input / state | `0x8243dee8` | states 0 list, 1 trial upsell, 2 storage pick, 3 popup wait, 4 system box wait, 5 return-to-title, 6 content-installed notice; row switch at `0x8243e4a0` (decompile drops it: read from the listing) | `_on_confirm`, `back` | INFERRED (B wrong) |
| popup | `0x8243efc8(text, type, next)` | lobby popup class `0x823ddba0`, popup fields `+0x10` / `+0x14` = 256 / 70 (`0x821d9a34` / `0x821c4510`; meaning not read: save-popups batch); SE kind 7 POPUP when next = 5 (the B popup), else kind 3 NG | `MenuPopup` | NOT BUILT (B popup) |

## Checklist
- [x] 1. Page and class: ctor, vtable, body object, every routine read (table above).
- [x] 2. Layout: rows, hint, legend read (below); built 2026-11-22 (MN-main-menu-1: x 842.67, bottoms 155.33 + 47.33 k, four rows closed up; text bottom treated as the `MenuList` baseline).
- [x] 3. Texts and fonts: all ids read; Help & Options hint fixed (MN-main-menu-2), glyph scale 0.9 x 1.0 + tracking applied (`MenuList.text_scale` / `tracking`).
- [x] 4. Cursor and input: read (below); start row from the previous page (`SceneFlow` arg `from`) and B popup built (MN-main-menu-3, -4).
- [x] 5. Transitions and timings: page graph read (below); Single Player -> 0x28, Multiplayer -> Online Play, B + Yes -> title built.
- [x] 6. Sounds: move kind 1, A kind 4 then kind 6 when the pen check ends (`MenuList`); popup open kind 7 (`MenuPopup`), No / B kind 0; refused-row kind 3 does not occur (cut rows).
- [x] 7. Data shown and source: none (no numbers on this page); player cards are the shared frame (`0x82401300`).
- [x] 8. Actions, popups and sub-pages: B "Return to the title screen?" popup and Exit Game confirm built (`MenuPopup`; ours draws the system box in-game, DECISIONS) (MN-main-menu-4, -5).
- [~] 9. Online, co-op, DLC and trial variants: read (LIVE / privilege / trial gates below); out of scope by DECISIONS (cut rows, no trial, own online); nothing to build beyond the cut list.
- [~] 10. Glyphs and help bar: legend texts / positions built (x 885.33, bottoms 624.67 / 656.67, 25 px); legend A / B are the real `ranktex_0` cells via `ButtonPrompts` (2026-11-28) at text position - (36, 24.67), 32 px (the Results rule, INFERRED for this page).
- [x] 11. Docs: this file; FACTS.md lines added 2026-11-22; MENU_REFERENCE "Flow from the code" note added.
- [x] 12. Render + test: `main_menu_test` (MN-main-menu-1..5) + `title_flow_test` updated (MN-main-menu-6); no render image taken.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Exe data (CONFIRMED, 2026-11-22)
### Widgets (`0x8243ead0`; tables: ids `0x821ca7f0`, style `0x821ca868`, x / y `0x828fdd58`, scale x / y `0x828fde00`, align `0x821ca8c0`, tracking `0x821ca918`; 1080p units, x 2/3 for 720p, y = bottom of the text line)
| # | Text | id | 1080p x, y | scale | align | tracking |
|---|---|---|---|---|---|---|
| 0 | hint (set per row) | 0xf0000 (empty) | 960, 87 | 1.4 x 1.4 | centre | 0 |
| 1..9 | Single Player, Multiplayer, Leaderboards, Replays, Achievements, Help & Options, Storage Device, Download Content, Exit Game | 0x1000ee, 0x1000ef, 0x100117, 0x100118, 0x100116, 0x100111, 0x1001be, 0x1001b0, 0x100113 | 1264, 233 + 71 k | 1.35 x 1.5 | left | -120 (x 0.001 x 36 = -4.32 px) |
| 10..18 | the same 9 texts (red copies, shown on the cursor row) | same | 1263, 232 + 71 k | 1.35 x 1.5 | left | -120 |
| 19 | OK (legend, A) | 0x10011f | 1328, 937 | 1.0 | left | -100 |
| 20 | Exit Game (legend, B) | 0x1001cb | 1328, 985 | 1.0 | left | -100 |
All style 0 (mlscv). Colours: every widget black (0, 0, 0, 255), the red copies (255, 0, 0, 255); trial: the Multiplayer, Replays and Storage Device red copies grey (128, 128, 128). Trial with a non-Japanese language moves the rows 24 px left and uses scale 1.2 x 1.4 (`0x821c0710` / `0x821c4a98`), tracking +60. The hint is drawn in the top bar (Xenia `menus_main_01.jpg`: light text). **Read 2026-11-27 ([shared-widgets.md](shared-widgets.md) §2):** the frame hint routine `0x823dc740` (called on every page's hint widget after the table) overrides the table: white with a black outline, scale **1.25 x 1.4** (engine fields 0.8333 x 0.9333; 720p glyphs 31.67 wide x 35.47 tall, not 35.47 x 35.47), centre x 640, bottom y 58 (68 with two or more lines). Build: MN-shared-5.
720p: rows x 842.67, y (bottom) 155.33 + 47.33 k; red copies 1 px (1080p) up-left = (-0.67, -0.67); hint centre x 640, bottom y 58; legend text x 885.33, bottoms 624.67 / 656.67. Font px (mlscv native 38): rows 34.2 wide x 38 tall (scale 0.9 x 1.0 at 720p), hint 35.47, legend 25.33.
Left page picture: `title_m_e` (picture id 1 of the page art loader `0x8241add8`; Japan `title_m_j`). Pen nib at (row x - 20, row y - 20) (`0x820f8cdc` = 20) = 720p (829.33, row bottom - 13.33).

### Hints per row (`0x8243ee30`)
Single Player 0x1001a6 "Play solo."; Multiplayer 0x1001c5 "Play with other people."; Leaderboards 0x1001b6 "View the leaderboards."; Replays 0x1001b7 "View saved films."; Achievements 0x1001b8 "Check achievements."; **Help & Options 0x1001ba "Change settings or learn how to play the game."**; Storage Device 0x1001bf "Select a storage device."; Download Content 0x1001b9 "Download additional content for this game." (trial 0x10023b "Unlock the full game."); Exit Game 0x10023c "Exit game.".

### Cursor and input (`0x8243dee8` state 0)
- Start row from the previous page id (`0x8243dd10`, owner `+0x84`): 0x02 (Online Play) -> 1, 0x28 (solo lobby) -> 0, 0x2d (Replays) -> 3, 0x30 (Leaderboards) -> 2, 0x34 (Help & Options) -> 5, anything else -> 0.
- Up (button 1 or 0x11, held + repeat `0x824451b0` / `0x824452a0`) -1, wraps 0 -> 8; down (`0x823dc490(2)` / `0x823dc528(2)`) +1, wraps 8 -> 0. Every row is selectable (no greyed rows outside the trial). A row change plays SE kind 1 and moves pen + hint.
- A (button 13), by row: 0 Single Player -> pen check (`0x823dca50(-1)`), next page **0x28** param 0, SE kind 4, game mode 1 = solo (`0x82223e18(1)`), save `+0xfb8` = 0; page turn when the check ends (SE kind 6). 1 Multiplayer -> signed in to LIVE (`0x824420f0`) and multiplayer privilege (`0x82655e78(0xfe)`): page **0x02** param 0, mode 0 = online, clears save `+0x4d40` bits 2 and 3; not signed in: popup 0x10018d "You must sign in to Xbox LIVE to choose this mode."; no privilege: 0x10018f; trial: 0x100122 "Not available in the trial.". 2 Leaderboards -> LIVE: page **0x30**, else 0x10018d. 3 Replays -> page **0x2d** (trial 0x100122). 4 Achievements -> Xbox achievements UI. 5 Help & Options -> page **0x34**. 6 Storage Device -> storage device picker (trial 0x100122). 7 Download Content -> marketplace (trial: offer 0x58410a7a00000001 = unlock); not signed in 0x10018d. 8 Exit Game -> system message box (`0x822290b8`) 0x100191 "Any unsaved data will be lost.\nAre you sure?" Yes -> launch the dashboard; trial: the upsell screen first.
- Popups for refused rows use SE kind 3 (NG); the popup class is the lobby parchment popup `0x823ddba0` (not the system box).
- **B (button 14) on any row -> lobby popup 0x100261 "Return to the title screen?" (type 2 = Yes / No, SE kind 7); Yes -> page request {1, 2} = back to the title scene ("PRESS START"); No / B -> SE kind 0, back to the list.** B does **not** exit the game (the legend still reads "Exit Game", text 0x1001cb).
- Background notices: save `+0x4b51` set -> leave to the title at once; `+0x4b4f` (new content installed) -> system box 0x100214, then the return-to-title state.

## Fix list (BUILT 2026-11-22 by Sonnet: MN-main-menu-1..6, `main_menu_test`; Sonnet; values from the sections above; keep DECISIONS: only Single Player, Multiplayer, Help & Options, Exit Game; Multiplayer opens our Online Play; Exit Game quits to the desktop)
- **MN-main-menu-1 (layout):** `main_menu.gd`: rows at x 842.67 with text bottoms 155.33 + 47.33 k (k = 0..3 consecutive: the cut rows are ours, so the four rows close up; add this to the DECISIONS.md cut-rows line); mlscv scaled 0.9 x 1.0 at 38 px, tracking -4.32 x 2/3 = -2.88 px; red cursor copy offset (-0.67, -0.67); pen nib at (829.33, bottom - 13.33). Hint label centred at x 640, text bottom 58, 35.47 px. Legend texts at x 885.33, bottoms 624.67 / 656.67, 25.33 px (circles left of the text, glyph art later). Probably needs `MenuList` options for row pitch / x / scale (keep defaults for other screens). Test `godot/tests/ui/main_menu_test.gd`: row 0 / 3 label position and font scale, hint position.
- **MN-main-menu-2 (hint text):** Help & Options hint = "Change settings or learn how to play the game." (0x1001ba). Test: hint after moving to Help & Options.
- **MN-main-menu-3 (start row):** `SceneFlow.go("main_menu", {"from": page})`: from the solo lobby -> Single Player, from Online Play -> Multiplayer, from Help & Options -> Help & Options, else row 0. Test: each case.
- **MN-main-menu-4 (B):** B opens a Yes / No `MenuPopup` "Return to the title screen?" (SE kind 7 on open, cursor on Yes); Yes -> `SceneFlow.go("title")`; No / B -> SE kind 0, popup closes, list active again. Remove the `back -> exit_game` link. Test: B -> popup text, Yes -> title, No -> still main menu.
- **MN-main-menu-5 (Exit Game confirm):** Exit Game row -> Yes / No popup "Any unsaved data will be lost.\nAre you sure?" (ours draws the system box in-game, DECISIONS) -> Yes quits. Test: confirm row -> popup, Yes -> `exit_game`.
- **MN-main-menu-6 (test):** update `title_flow_test.gd` main menu asserts (B no longer exits) and add `main_menu_test.gd` with MN-main-menu-1..5.

- **Widget table switch-over (2026-12-04):** `MainMenu` reads the widget table `main_menu` (assets/json/menus, `MenuWidgetTable`): row x / pitch / scale / tracking / red copy / legend cells from widgets 1, 2, 10, 19, 20; the pen offset (20) stays a code constant. Look unchanged (render compared).
