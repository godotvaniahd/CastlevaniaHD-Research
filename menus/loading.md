# Loading page
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. **Opus RE pass 1: 2026-11-22** (exe 0.0.2.4; values CONFIRMED unless tagged).

| Field | Value |
|---|---|
| Page id(s) | 0x22 = stage start (solo lobby Start the Game, online start); **0x23 = replay start (CONFIRMED 2026-11-22: the session task sets game state `+0xfc8` = 1 and takes the character from the replay data)** |
| Class (exe) | ctor `0x82422a10`, vtable `0x821e8ee4`, base = the page-riffle page `0x823db4c0` (vtable `0x821e82e0`, next page **0x24**), body 0x18 bytes at page `+0xa0` |
| Godot today | `godot/ui/screens/loading_page.gd`, `main/scene_flow.gd` ("loading") |
| Test | `godot/tests/ui/loading_page_test.gd` |
| M3 task file | M3/02 |
| Built from guesswork | text position / colour, book picture, the difficulty line (belongs to page 0x24), no page riffle / SE |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| factory case | `0x82417e48` case 0x22 / 0x23 | menu object `+0x520` = 2, `+0x538` = 1000, `+0x524` = {5, 0x1683} (meaning not read: probably a sound command, 0x1683 = one past the last sound id), then the ctor | none | NOT READ (meaning) |
| ctor | `0x82422a10` | base riffle page with next page 0x24; body; player cards `+0x34` = 0; text `0x824227e8`; riffle period factor `+0x3dc` = 1.2 (`0x821c0710`, base default 0.8) | `_ready` | INFERRED |
| text | `0x824227e8` | "Loading..." 16/411 (0x10019b), font style 3 (mlscv), centred horizontally and vertically on (816, 592) (static init `0x8280ffe8`: ((1168 + 464) / 2, (1040 + 144) / 2) = the left page's middle), scale 1.5, tracking -100, black | label at (950, 650), light | INFERRED (wrong) |
| riffle (vt+0x0c) | `0x823db268` (via `0x82422b88`) | timer += dt; every **1.2 x 0.125 = 0.15 s** a new page flip starts in one of 8 slots (flip direction `+0x3d0`), with **SE kind 6 (SE_SYS_PAGE)** each time (`+0x3d8` = 1); once the page reports done, at the next period end it requests page 0x24 | none | NOT BUILT |
| update (vt+0x10) | `0x82422b90` | base flip update `0x823db6a0` (done flag = vt+0x1c); online: member window refresh (`0x82422958`, `0x823de260` at (1216, 808), closed after 1.5 s) when the lobby's `+0xa6c` changes | none | NOT BUILT (online M5) |
| done (vt+0x1c) | `0x82422cd8` | true when the page has been open >= **30.0 s** (page `+0x90` = time since the page opened, `0x823d9fb0`) | none | NOT BUILT (fallback only) |
| text visibility (vt+0x14) | `0x82422c70` | the text shows only while the page is not turning in (body `+4` = page visible) | none | NOT BUILT |
| draw (vt+0x18) | `0x82422c90` | flip slots `0x823db7a0`, member window | none | NOT BUILT |
| stage start | session task `0x8247f938` state 3 | when the current page is 0x22 / 0x23: game mode 1, `+0xfb8` = 0, `+0xfc8` = (page == 0x23), creates the stage task `0x824793c8` at once (no minimum time on this side) | `SceneFlow.go("loading")` -> two frames -> "stage" | FAITHFUL (no minimum) |

## Checklist
- [x] 1. Page and class: class, base, all routines, 0x22 / 0x23 difference read (table above).
- [x] 2. Layout: "Loading..." centred on (544, 394.67) at 720p, mlscv 38 px, black, on the menu frame's book; the difficulty line removed (MN-loading-1; text bottom = baseline + 0.35 x 38 as in `MenuList`).
- [x] 3. Texts and fonts: "Loading..." mlscv 38 px, tracking -2.4, black (MN-loading-1).
- [x] 4. Cursor and input: no input on this page (no input routine in the vtable; read).
- [~] 5. Transitions and timings: riffle every 0.15 s built (stand-in sweep art, INFERRED; MN-loading-2), 30 s fallback reported by `timed_out()` / signal `fallback` (page 0x24 is not built, the switcher ignores it); stage start without a minimum time; no threaded load (DECISIONS 2026-11-22), so the riffle shows only what two frames draw.
- [x] 6. Sounds: SE kind 6 (SE_SYS_PAGE) at t = 0 and every 0.15 s flip (MN-loading-2).
- [~] 7. Data shown and source: none in solo (no difficulty / chapter on this page; those lines in `0x82422420` belong to page 0x24's ctor `0x82421e78`, called from `0x82421f40`). Online: member window (M5).
- [x] 8. Actions, popups and sub-pages: none (read).
- [~] 9. Online, co-op, DLC and trial variants: 0x23 replay start read (replays are cut, DECISIONS); online member window read, not built (M5).
- [x] 10. Glyphs and help bar: none (no legend widget; read).
- [x] 11. Docs: this file; FACTS.md line 2026-11-22; HARD_MODE.md's "stage loading screen" for `0x82422420` is wrong (it is page 0x24): reported to the main session (other account's file).
- [x] 12. Render + test: `loading_page_test` (MN-loading-1 / -2 / -3); `game_text_test` updated (no difficulty label on the loading page); no render image taken.
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason

## Fix list (BUILT 2026-11-22 by Sonnet: MN-loading-1..3, `loading_page_test`; values above)
- **MN-loading-1 (text):** `loading_page.gd`: draw the menu frame's book (wall, cards and pages as `MenuFrame` draws them) and "Loading..." centred (horizontally and vertically) on (544, 394.67), mlscv at 38 px (scale 1.5 x 2/3 of the 38 px font), tracking -2.4 px, black (0, 0, 0). Remove the difficulty label (it is page 0x24's data; HARD_MODE H9 note to be fixed by its owner). Test `godot/tests/ui/loading_page_test.gd`: label text, centre, colour; no difficulty label.
- **MN-loading-2 (riffle):** while the page is shown, start a page-flip animation every 0.15 s (the frame's page-flip art; until the shared book flip is read, a simple right-to-left page sweep of 0.3 s is acceptable, note INFERRED in the file) and play `SE_SYS_PAGE` (menu kind 6) each time; the text is hidden while the book is turning in. If the stage is built in one blocking call, load it with `ResourceLoader.load_threaded_request` so the riffle runs (or keep two frames and accept no riffle: write the choice into DECISIONS.md). Test: at t = 0.0 / 0.15 / 0.30 the flip count is 1 / 2 / 3 and the SE log has kind 6 each time.
- **MN-loading-3 (test):** `loading_page_test.gd` covering MN-loading-1 / -2.
- **MN-loading-4 (real riffle, built 2026-11-27 with MN-shared-4; test: loading_page_test):** replace the sweep stand-in with the shared riffle (MN-shared-4, [shared-widgets.md](shared-widgets.md) §1 "Riffle page"): 8 leaves of the page's own picture turning right to left in perspective (each 0.8 s, points easing 0.4 per frame), a new leaf every 0.15 s (factor 1.2) with SE kind 6; the page's own ready rule stays (30 s fallback). Test: leaf count after 0.5 s = 3, SE count = period ends.

- **Widget table switch-over (2026-12-04):** No flat widget table: the one "Loading..." widget is placed by the static init `0x8280ffe8` (the left page middle), so `LoadingPage.TEXT_AT` stays a constant (checked 2026-12-04, equals the doc value).
