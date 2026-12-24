# Solo lobby (Single Player)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | 0x28 (opened by main menu A on Single Player; factory case also sets frame `+0x384` fields 8 = 0x28, 0xc = 1) |
| Class (exe) | ctor `0x8243cad0` (alloc 0xa0, base `0x823d9de8`), vtable `0x821e914c`; body object (100 bytes) at page `+0x9c` |
| Godot today | `godot/ui/screens/solo_lobby.gd` (mode LOBBY; `_enter_lobby`, `_draw_lobby_left`), `widgets/lobby_cards.gd` |
| Test | `godot/tests/ui/solo_lobby_layout_test.gd`, `lobby_unlock_test.gd`, `lobby_screen_test.gd` |
| M3 task file | M3/03 |
| Built from guesswork | none left (positions, sizes, hint, start row and SE come from the exe since 2026-11-22); banner title line step matches the exe since 2026-12-13 (PS3-solo-lobby-1, `4c7f5a7`) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| ctor + init | `0x8243cad0` | body object, widgets `0x8243d358`, pen `0x823dc9a0`, start row from the previous page, hint `0x8243d740`, player cards `0x82401300(1)` | `_enter(Mode.LOBBY)` | CONFIRMED (`0x8243cad0`) |
| widgets | `0x8243d358` | 17 text widgets (tables below); difficulty / chapter label / chapter title filled from the game state; trial greys 3 red copies | `_enter_lobby`, `_draw_lobby_left` | CONFIRMED (table below) |
| hint + pen | `0x8243d740(row)` | pen to (row x - 20, row y - 17); hint per row | `MenuFrame._on_moved`, `MenuList._place_pen` | CONFIRMED (row - (20, 17); hint fixed) |
| update (vt+0x10) | `0x8243cd00` | pen update; draw flag while no page turn (as main menu); popup update | `MenuList._process` | FAITHFUL |
| draw (vt+0x18) | `0x8243cde8` | text widgets `0x823da700` + popup | `MenuList._draw`, `left.draw` | CONFIRMED (`0x8243d108`) |
| input | `0x8243ce40` | waits while the player cards are busy (`0x82400cf0`); popup state 1; list (below) | `_on_confirm`, `_on_back` | CONFIRMED (list below; card gate held, M5) |
| trial notice | `0x8243d868` | lobby popup 0x100122 "Not available in the trial." (type 3), SE kind 3 | none | OUT OF SCOPE (no trial, DECISIONS) |

## Checklist
- [x] 1. Page and class: ctor, vtable, body, all routines read (table above).
- [x] 2. Layout: read (below); built 2026-11-22 (MN-solo-lobby-1: rows x 842.67, bottoms 297.33..439.33 + 534, left page centred 550.67; text bottom treated as the baseline; two-line title line step 40.13, bottom-anchored, built 2026-12-13: PS3-solo-lobby-1); page pictures read 2026-12-04 (`matching0` / `matching1` x 2 / `matching3`, Draw-prep below; Godot draws these four since 2026-12-04, MN-solo-lobby-6).
- [x] 3. Texts and fonts: ids read; Select a Chapter hint fixed (MN-solo-lobby-2); glyph scales + tracking applied (every text at 38 px x scale).
- [x] 4. Cursor and input: 5 rows, wrap 0..4, every row enabled; start row per previous page built (MN-solo-lobby-3; the 'input waits while the player cards are busy' rule is not built, our cards do not animate).
- [x] 5. Transitions and timings: page graph read (below). Godot opens Select Character / Select a Chapter as modes of one frame and Grimoire / Shop as overlays (no book page turn; page-turn animation = shared frame, later batch); targets match. **Closed 2026-12-24 (M8/06):** pages that are modes of one frame turn the book now (`MenuFrame.turn_page`: forward into a sub-page, backward out of it, as next page param 0 / 1; `page_turn_test`, a turn looked at in a render); overlay pages already did.
- [x] 6. Sounds: move kind 1, A kind 4 + kind 6 after the check, B kind 0 + 6, Start the Game kind 5 (`MenuList` row key `confirm_se`, MN-solo-lobby-4).
- [x] 7. Data shown and source: difficulty = game state `+0xfc4` (0 Normal 0x100068 / 1 Hard 0x100067); chapter = game state `+0xfc3` (list index, clamped to the chapter count - 1), label = the chapter record's first field, title = record `+0xc` (chapter list `[0x8291d9c8]+0xcc`). Godot: `SaveData.sel_hard`, `sel_chapter`, `LevelRegistry.title_of` (same data).
- [x] 8. Actions, popups and sub-pages: A targets read and built; our extra "This chapter is not available yet." popup on Start the Game is ours (only chapter 1 playable; remove when chapters 2..6 exist); trial popup out of scope. **Closed 2026-12-24 (M8/06):** the "not available" box is only a fallback for a missing stage; all chapters exist.
- [x] 9. Online, co-op, DLC and trial variants: solo page only (the online lobby is a different class, multiplayer-lobby.md); trial greys Change Characters / Select a Chapter / Shop and refuses them (out of scope). **Closed 2026-12-24 (M8/06):** solo page only, trial out of scope.
- [x] 10. Glyphs and help bar: legend "OK" / "Back" texts at (902.67 / 1062.67, 656.67), 25 px built; legend cells are real `ButtonPrompts` cells at text - (36, 24.67) = widgets 15 / 16 - (54, 37): **CONFIRMED 2026-12-04** (`0x8243d108`, "Draw-prep" below); the exe-read p_ui_select0 sprites of the lobby are separate.
- [x] 11. Docs: this file, FACTS.md lines 2026-11-22.
- [x] 12. Render + test: `solo_lobby_layout_test` (MN-solo-lobby-1..4, MN-solo-lobby-5) + `lobby_unlock_test` / `lobby_screen_test` green; no render image taken.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (2026-12-12: CLEAN)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) ctor + init `0x8243cad0` "start row partly" INFERRED; shipped: start row from the previous page (MN-solo-lobby-3). (2) widgets `0x8243d358` (17 text widgets) INFERRED positions by eye; shipped: rows x 842.67, bottoms 297.33..439.33 + 534, left page centred 550.67 (MN-solo-lobby-1), two-line title line step 35.47 INFERRED. (3) hint + pen `0x8243d740` "one hint wrong"; shipped: Select a Chapter hint text fixed (MN-solo-lobby-2). (4) draw `0x8243cde8` and input `0x8243ce40` INFERRED; shipped: `MenuList` rows, popup, the "waits while player cards are busy" rule NOT built (our cards do not animate). (5) "Built from guesswork": row / left-page / legend positions and font sizes (by eye), Select a Chapter hint, start row after Select a Chapter, Start the Game SE (all since replaced from the exe except by-eye sizes).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **CLEAN.** Twin = `SingleMenu_Root` (ctor `0x001e5004`; vtable `onSelect` `0x001e4da8`, `onUpdate` `0x001e3ef8`, `onDrawPaper` `0x001e3e70`, `onDrawFront` `0x001e3e78`; 8-slot vtable per shared-widgets map; named INFERRED by role = the Single Player page after the main menu). Methods match the routine table: `Internal::Initialize` `0x001e4db0` = ctor + init; `createText` `0x001e2e90` (1888 B) = 17 text widgets `0x8243d358`; `createCursor` / `setCursor` `0x001e2b44` / `updateCursor` / `drawCursorPaper` = pen + hint `0x8243d740(row)`; `Select(float)` `0x001e45f8` (1968 B) = input `0x8243ce40`; `createDialog` `0x001e2a50` = the trial notice popup `0x8243d868` ("Not available in the trial.", out of scope here); `Update` / `DrawPaper` `0x001e3ad0` (928 B, the page pictures) / `DrawFront` = update / draw. No `Internal::` method is missing from the doc. The online lobby is a separate PS3 family (`MatchingMenu_LobbyP` / `_LobbyC`), consistent with step 9. Shared widgets (player cards = no PS3 name, shared-widgets.md) as mapped.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: More from the demo: class + method names for the 7 routine rows (in b); `SingleMenu_Root::Internal::createDialog` `0x001e2a50` as the PS3 body of the trial notice. Optional Ghidra cross-check (M8/03): `Select` `0x001e45f8` for the row -> target page ids via `setNewMenu` `0x001d5a30`. No shader / compiled data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: INFERRED items left open (names only from the demo): by-eye positions and sizes (M3/14 Xenon-ctor reads); start-row rule and the player-cards-busy wait (Xenon read); page `0x28` <-> `SingleMenu_Root` needs the `setNewMenu` switch read (M8/03). No FACTS.md change.

## Exe data (CONFIRMED, 2026-11-22)
### Widgets (`0x8243d358`; ids `0x821ca998`, style `0x821ca9f0` (all 0 = mlscv), x / y `0x828fdbf8`, scale `0x828fdc80`, align `0x821caa48`, tracking `0x821caa90`; 1080p, y = text bottom; x 2/3 for 720p)
| # | Text | 1080p x, y | scale | align | tracking | 720p |
|---|---|---|---|---|---|---|
| 0 | hint (per row) | 960, 87 | 1.4 | centre | 0 | (640, 58) |
| 1 | "Single Player" 0x1000ee | 826, 244 | 2.0 | centre | -100 | (550.67, 162.67), 50.67 px |
| 2 | difficulty: Normal 0x100068 / Hard 0x100067 | 826, 492 | 1.2 | centre | -50 | (550.67, 328), 30.4 px |
| 3 | chapter label (record field 0) | 826, 542 | 1.2 | centre | -100 | (550.67, 361.33) |
| 4 | chapter title (record +0xc); y + 20 when it has more than one line | 826, 645 (665) | 1.2 x 1.4 | centre | -100 | (550.67, 430 / 443.33), 30.4 x 35.47 px |
| 5..9 | Change Characters 0x100057, Select a Chapter 0x100200, Main Menu 0x100036, Shop 0x10019c, Start the Game 0x100114 | 1264; y 446, 517, 588, 659, **801** | 1.35 x 1.5 | left | -100 | x 842.67; y 297.33, 344.67, 392, 439.33, 534 |
| 10..14 | red copies of 5..9 | (-1, -1) | same | | | (-0.67, -0.67) |
| 15 | OK 0x10011f (legend A) | 1354, 985 | 1.0 | left | -100 | (902.67, 656.67) |
| 16 | Back 0x100126 (legend B) | 1594, 985 | 1.0 | left | -100 | (1062.67, 656.67) |
Colours: all black, red copies (255, 0, 0); trial: Change Characters / Select a Chapter / Shop copies grey (128, 128, 128). The line between Shop and Start the Game is page art (not a widget). Tracking px = v x 0.001 x 36 (1080p): -100 = -3.6, -50 = -1.8. Pen nib at (row x - 20, row y - 17) (`0x820f8cdc` 20, `0x821bd490` 17) = 720p (829.33, bottom - 11.33).

### Draw-prep (`0x8243d108`, read from the listing 2026-12-04, CONFIRMED)
Runs while the page is shown (`+0x54`; all 17 widgets follow that flag).
- Page pictures (`0x823da0c8`, own size, top-left, f1 = 1.0 = draw order), book slots of shared-widgets.md §6: `matching0` (`+0x1cc`) at (464, 368); `matching1` (`+0x1d0`) at (464, 800) **and** at (1168, 208); `matching3` (`+0x1d8`) at (1168, 688). 720p: (309.33, 245.33), (309.33, 533.33), (778.67, 138.67), (778.67, 458.67). The `single_L0` / `single_R0` overlays Godot drew before MN-solo-lobby-6 are not drawn by this page (no book slot of that name in the slot table `0x821d03e8`, indices 0..80 checked); they look like full-page composites of the same pieces (`single_L0` = the `matching0` scroll at page y 224 + an ornament near page y 656, where the exe puts `matching1`), so the look barely changed with MN-solo-lobby-6.
- Legend cells (`0x823da2d0`, `ranktex_0` slot `+0x1ac`, white, f1 = 1.1 draw order, own size): A (0, 32)-(48, 80) at widget 15 - (54, 37) = (1300, 948); B (48, 32)-(96, 80) at widget 16 - (54, 37) = (1540, 948) (source rects on the stack). 720p (866.67, 632) / (1026.67, 632), 32 x 32.
- Then the pen draw (`0x823dcbc0`) and the red copies: widget 10 + k shown only for k == cursor (row map `0x821caa34`).

### Hints (`0x8243d740`)
Change Characters 0x100206 "Select a character to play as."; **Select a Chapter 0x100207 "Select a chapter to play."**; Main Menu 0x100209 "Change equipment and game options."; Shop 0x1001a1 "Purchase weapons, armor, and items."; Start the Game 0x10020e "Begin playing the selected chapter.".

### Cursor, input, page graph (`0x8243ce40`)
- Start row from the previous page id: 0x11 (Grimoire) -> 2; any other id below 0x20 (e.g. 0x1e / 0x1f Select Character) -> 0; 0x20 / 0x21 (chapter pages) -> 1; 0x3b (Shop) -> 3; anything else (0x27 main menu, 0x22 / 0x26 after a stage, ...) -> 0.
- Up / down as the main menu (held + repeat), wrap 0 <-> 4; change -> SE kind 1 + hint / pen.
- A: pen check (`0x823dca50(-1)`), then the next page: row 0 -> **0x1e** (Select Character), 1 -> **0x20** (Select a Chapter), 2 -> **0x11** (Grimoire), 3 -> **0x3b** (Shop), 4 -> **0x22** (Loading page, stage start); param 0. SE kind 4, **row 4 kind 5** (`SE_SYS_OK1`); kind 6 when the page turns.
- B: at once (no pen check) next page **0x27** (main menu) param 1; SE kind 0 then kind 6.
- Input waits while the player cards object is busy (`0x82400cf0`, e.g. a card animating in).

## Fix list (BUILT 2026-11-22 by Sonnet: MN-solo-lobby-1..5, `solo_lobby_layout_test`; values above)
- **MN-solo-lobby-1 (layout):** `solo_lobby.gd` `_enter_lobby` / `_draw_lobby_left`: rows x 842.67, text bottoms 297.33 / 344.67 / 392 / 439.33 / 534 (Start the Game, i.e. the "gap" row sits at 534), mlscv 0.9 x 1.0 of 38 px, tracking -2.4 px (720p), red cursor copy (-0.67, -0.67), pen nib (829.33, bottom - 11.33); left page centred at x 550.67: "Single Player" bottom 162.67 at 50.67 px (tracking -2.4), difficulty bottom 328 at 30.4 px (tracking -1.2), chapter label bottom 361.33 at 30.4 px, title bottom 430 (443.33 when two lines) at 30.4 x 35.47 px; legend texts OK at (902.67, 656.67), Back at (1062.67, 656.67), 25.33 px. Test `godot/tests/ui/solo_lobby_layout_test.gd`: label / row positions.
- **MN-solo-lobby-2 (hint):** Select a Chapter row hint = "Select a chapter to play." (0x100207). Test: hint after one move down.
- **MN-solo-lobby-3 (start row):** after returning from Select a Chapter (CHAPTERS mode, A or B) the cursor is on row 1; from Change Characters row 0; from Grimoire row 2, Shop row 3 (overlays already keep it: assert it); from the main menu row 0. Test: each return.
- **MN-solo-lobby-4 (Start the Game SE):** A on Start the Game plays menu kind 5 (`SE_SYS_OK1` only) instead of kind 4 (`MenuList.sfx`: add a per-row `confirm_se` or a lobby override). Test: SE log for row 4 = [SE_SYS_OK1].
- **MN-solo-lobby-5 (test):** extend `lobby_unlock_test.gd` or the new layout test with MN-solo-lobby-1..4.

- **MN-solo-lobby-6 (page pictures + legend note, 2026-12-04, for Sonnet, low priority):** in `solo_lobby.gd` LOBBY mode replace `_set_art(["single_L0", "single_R0"])` with the exe's four pictures (already in `assets/ui/menu/`): `matching0` top-left (309.33, 245.33), `matching1` at (309.33, 533.33) and again at (778.67, 138.67), `matching3` at (778.67, 458.67), each at its own size x 2/3, under the texts. Render before / after; the composites may already be pixel-equal (then the change only makes the source exe-true). Change the legend cell comment to CONFIRMED `0x8243d108` (positions already right). Test `solo_lobby_layout_test`: the four picture rects. **BUILT 2026-12-04 (Sonnet)**, `solo_lobby_layout_test`, render before / after looked at: the pictures sit a few px lower than the composites did and the divider is darker.
- **Widget table switch-over (2026-12-04):** `SoloLobby` lobby mode reads `solo_lobby` (rows 5..9, left page 1..4, legend 15 / 16); the hand-typed constants are gone. Look unchanged (render compared).

## M8/05 C.1 value pass (2026-12-13)
- Pen, start row, SE kinds, widget positions and scales: CONFIRMED (the INFERRED / by-eye notes in step 13 are the older audit text). Pen constants re-read from the image: 20 (`0x820f8cdc`), 17 (`0x821bd490`).
- Two-line banner title (widget 4), CONFIRMED: `0x8243d358` writes neither the line gap `+0x48` nor the anchor `+0x7c`. Gap default 0 (text record ctor `0x82637810`), anchor default 3 = block bottom at y (`0x82370628`), block height `0x82637198`. Line step = mlscv line metric 43 x 1.4 = 60.2 px at 1080p = **40.13 at 720p**. The last line sits on y (+20 with 2+ lines) and earlier lines go above it.
- **M5 (held):** the input gate on the player-card object (`0x82400cf0`) is card-interaction state for a team (pad ids 5 / 0x10, the button path read needs 2+ members); not forced here.

### Fix list
- [x] **PS3-solo-lobby-1** (BUILT 2026-12-13, `4c7f5a7`): `ui/screens/solo_lobby.gd` `lobby_left_items` draws the title lines upward from `ty` with pitch 40.13 (`LobbyLayout.TITLE_LINE_PITCH` x `K`). Test `solo_lobby_layout_test`; a two-line title rendered (no real chapter title has two lines).

## 2026-12-14 (V, Xenia)

- Real chapter titles do have two lines: chapters 1, 2, 5 and 6 (text_en.json). The level files had lost the breaks; restored. This supersedes "no real chapter title has two lines" above.
