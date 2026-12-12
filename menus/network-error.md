# Network error page (0x2b riffle, 0x2c notice)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 10 / 11: read and written, nothing else to build); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces: [shared-widgets.md](shared-widgets.md); the popup is the lobby popup of [save-popups-notices.md](save-popups-notices.md) (`0x823ddba0`, built as `LobbyPopup`).

The page shows nothing of its own: a blank book spread (default page pictures) with one lobby popup carrying the reason and an OK button; OK leaves through the leave page 0x10 to the main menu.

| Field | Value |
|---|---|
| Page id(s) | **0x2b** = riffle base `0x823db4c0` (alloc 0xa0) with next page 0x2c; **0x2c** = notice page |
| Ctor / vtable (exe) | 0x2c: built inline in the factory case (`0x82417e48`): page base `0x823d9de8`, vtable `0x821e8e50`, notice object 0x24 B at `+0x9c` (`+0x1c` page, `+0x10` render slot), then `0x8241dac0` |
| Callers | book page request `0x82417900(book, 1)` from the online session task `0x8247ee40` state 3 -> 7 (the solo session task `0x8247f938` has the same state 7 case, but **nothing sets its state to 7** (read 2026-12-04: its own writes are 1 / 2 / 3 / 4 / 6 / 8 / 9 / 2, its callback `0x8247f878` writes 3 / 5 / 6 / 8; only the online callback `0x8247ec70` writes 7), so a solo game never requests page 0x2b: dead copy, nothing to build); see "Trigger" |
| Godot today | built 2026-12-03: `NetworkNotice` (scene "network_error", `ui/screens/network_notice.gd`: `RifflePage` 0x2b -> blank spread + `MenuPopup` lobby type 1 -> backward leave riffle 0x10), opened by `SceneFlow._net_lost` (Loading) and `Main._net_lost_at_results` (Results); texts `NetLobbyRules.reason_text` / `code_text` |
| Test | `tests/ui/network_error_test.gd`, render `tests/tools/ending_render.gd` (network_error_notice.png) |
| M3 task file | M3/14 (build: MN-network-error-1..3) |
| Built from guesswork | `NetSession.reason_text` keys and texts partly ours (INFERRED there) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| page request | `0x82417900(book, kind)` | kind 0 -> 0x29, 1 -> **0x2b**, 2 -> 4 (team search; clears save `+0x4d40` bits 3 / 4, game mode `0x82223e18(0)`), 3 -> 0x27 (game mode 0). Book not open (state != 5): start page `+0x398` + open flag `+0x395`. Open: ignored while the current page is 0x29 / 0x2a, or 0x2b / 0x2c (unless kind 0), or 4, or 0x27 asking for 0x27; else the current page gets `+0x99` and the factory opens the new page at once (forward, not fresh) | none | NOT BUILT |
| 0x2b | riffle base (shared-widgets.md §1 "Riffle page") | factor 0.8 (a leaf every 0.1 s, SE kind 6 each), ready at page time >= 0.75 s, then 0x2c forward | `PageRiffle` (exists) | NOT BUILT (page) |
| 0x2c vtable | `0x821e8e50` (7 slots) | dtor `0x8241d8b8`, vt+4 `0x823d9f48`, vt+8 `0x823d8b20`, vt+0xc `0x8241d960` (input), vt+0x10 `0x8241da18` (flags + popup age, listing), vt+0x14 `0x8241e020` (hides the 4 widgets, listing), vt+0x18 `0x8241e048` (draw) | none | NOT BUILT |
| 0x2c init | `0x8241dac0` | render slot `0x82470c18`, widgets `0x8241dbd0`, lobby popup `0x823ddba0` with slot, size `+0x10` / `+0x14` = 256 / 70 (`0x821d9a34`, `0x821c4510`), text (below), **type 1** (A = OK), shown | `LobbyPopup` | NOT BUILT (page) |
| widgets | `0x8241dbd0` | 4 text widgets from the data table below; widget 0 through the frame hint style `0x823dc740` | none | NOT BUILT (never visible) |
| flags | `0x8241da18` | `+0x19` = draw flag (page current, not leaving, no leaf in 0.2..0.8, as `0x8241c898`), `+0x18` = page current; popup update `0x823ddc08` (age += dt) | `LobbyPopup` | NOT BUILT (page) |
| draw-prep | `0x8241e020` | every widget's visible byte `+0xe` = 0, every frame: **the four widgets are never drawn** | none | nothing to draw |
| draw | `0x8241e048` | while `+0x19`: widgets `0x823da700` (all hidden), popup `0x823dcd28` | `LobbyPopup` | NOT BUILT (page) |
| input | `0x8241d960` | not leaving and (popup result != 0 (A after 0.3 s) or save `+0x9f` (invite accepted, below)): clear save `+0x4d40` bits 3 / 4, leave to **page 0x10, back flag 1**, **SE kind 8 (SE_SYS_OK2) then 6 (SE_SYS_PAGE)**, popup hidden (`+0x19` = 0) | none | NOT BUILT |
| leave page 0x10 | factory case 0x10: search base `0x8240f2a8` (backward riffle, `+0x3d4` = 1), vtable `0x821e8704`, helper 0x10 B with `+4` = the page it came from; save `+0x40` = 1 | update `0x82410fd8`: once no session operation is pending and page time >= **0.56 s** (`0x821dd6a4`): came from 0x2a -> menu music stop with **0.25 s** fade, wait until slot 1 is silent, stop it; else at once; then the riffle stop flag; then clears the session error `[0x829036a4]` = 0. vt+0xc `0x82410f30`: from 0x2a -> **page 1, back flag 2 (close the book, title)**; else -> **page 0x27 (main menu), back flag 1** | none | NOT BUILT |

## Trigger (online session task `0x8247ee40`, state 3, runs while the book is open, states 4..6)
- Nothing while save `+0x40` (the leave page 0x10 is running).
- Save `+0x4d40` bit 2 (sign-in changed, set with `+0x42` by `0x822236b0`) or bit 1 (never set: a scan of every `+0x4d40` access in the exe (2026-12-04) finds stores of 0 (`0x82223570`, `0x82223d34`), `| 4` (`0x82223a58`, `0x82223c1c`), `| 8` (`0x82223bac`), `| 0x10` (`0x82223b00`) and clears of 8 / 0x10 in the menu code, no `| 2`: the bit 1 test is dead) -> state 6 -> **page 0x29** (save-popups-notices.md); else
- unless book `+0x518` (always 0: a scan of the whole exe text (2026-12-04) finds one byte store at displacement 0x518, the book ctor `0x82416d10` clear at `0x82416db8`; the other `0x518` stores are words in unrelated classes; one reader `0x8247eee8`, this test; so the test always passes): bit 3 (link lost: XN_LIVE_LINK_STATE_CHANGED with "down", `0x822236b0`), bit 4 (XN_LIVE_CONNECTIONCHANGED with a code other than 0x1510f0 logon-established) or a session error code `[0x829036a4]` != 0 -> state 7 -> **page 0x2b**, then state 2.
- An accepted invite (save `+0x9f`) also closes the notice (input above).

## Checklist
- [x] 1. Page and class: both ids, vtable, init, widgets, popup, leave page, trigger and request rules (tables above). Not a "chain of error pages": 0x2b is only the riffle in front of 0x2c.
- [x] 2. Layout: blank spread (default page pictures, shared-widgets.md §10) + the lobby popup (layout built in `LobbyPopup`); the 4 widgets are hidden every frame; not built as a page (MN-network-error-1).
- [x] 3. Texts and fonts: reason table below; `NetLobbyRules.reason_text` / `code_text` now use the exe table (16/0, 16/75, 11/24 added; our own texts only for server / nocode / relay / full / started / closed / version); built 2026-12-03 (`NetworkNotice`).
- [x] 4. Cursor and input: popup type 1, A (fresh press) after 0.3 s = OK; no B; built 2026-12-03 (`NetworkNotice`).
- [x] 5. Transitions and timings: riffle 0.1 s periods until 0.75 s, forward to 0x2c; OK -> backward to the leave page 0x10 (>= 0.56 s, riffle backward) -> main menu 0x27 backward; built 2026-12-03 (`NetworkNotice`).
- [x] 6. Sounds: riffle SE 6 per period; OK = SE 8 then 6; the leave page riffle (search base `0x8240f2a8`) plays SE kind 6 at every 0.1 s period (CONFIRMED 2026-12-03, team-search-select.md); built 2026-12-03 (`NetworkNotice`).
- [x] 7. Data shown and source: reason = `0x82442670(error code)` of `[0x829036a4]` (or `[0x829034cc]` when that is 0), or 16/75 when bit 3 / 4 is set; built 2026-12-03 (`NetworkNotice`).
- [x] 8. Actions, popups and sub-pages: one popup (type 1), OK leaves; the session ends through page 0x10 (error cleared); built 2026-12-03 (`NetworkNotice`).
- [x] 9. Online, co-op, DLC and trial variants: online / co-op only (the trigger is the online session task); host and client the same; no trial branch; built 2026-12-03 (`NetworkNotice`).
- [x] 10. Glyphs and help bar: no hint (widget 0 is empty and hidden); the only glyph is the popup's A cell + "OK" (built in `LobbyPopup`).
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines; PAGE_INVENTORY 0x2b / 0x2c.
- [x] 12. Render + test: `network_error_test` (riffle to the notice, OK after 0.3 s, SE 8 + 6, leave page >= 0.56 s, second request ignored, reason table per key and HRESULT), render `network_error_notice.png` (looked at 2026-12-03).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (settled 2026-12-12; PS3 = naming aid, values stay Xenon)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- INFERRED item: `NetSession.reason_text` keys / texts for reasons the exe has no case for (server, nocode, relay, full, started, closed, version), kept ours with a code comment
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **AGREES**. The Xenon 0x2c notice page is the twin of PS3 `ErrorMenu_Menu` (a plain `BookMenu::MenuBase` page, no riffle). `ErrorMenu_Menu::Internal::Initialize` (PS3 0x40ba24) builds the lobby popup at size 256 x 70 (f32 consts 0x43800000 / 0x428c0000) **type 1** (A = OK) with the text from `GetTextIdByError` -- matching Xenon `0x8241dac0` (256 / 70, type 1). `ErrorMenu_Menu::Internal::GetTextIdByError` (PS3 0x40b928) returns 16/75 (`0x10004b`) when the save bits (3 / 4) are set, else runs the error-code -> text lookup -- matching Xenon `0x8241dac0` / `0x82442670`. `ErrorMenu_Menu::Internal::Select` (PS3 0x41f700) guards on the leaving byte `+0x99`, waits for the popup result or the invite byte (`+0xeb`; Xenon save `+0x9f`), clears the save bits (3 / 4 / 5), requests **page 0x10 back-flag 1** (stores 0x10 / 1 / 1 at `+0x88` / `+0x99` / `+0x8c`), plays **SE kind 8 then 6** and hides the popup (`+0x19` = 0) -- matching Xenon `0x8241d960` exactly. The riffle is **not dropped** on PS3: it is the separate `BookMenu::WaitMenu` / `MatchingMenu_Wait*` class family (slot `isReqSelected`, `SetSecPerPage`, `SetDone`, riffle `DrawFront`), the twin of the Xenon 0x2b riffle base `0x823db4c0`. PS3 splitting the notice into `ErrorMenu_Title` and `ErrorMenu_Menu` is a PS3 / Xenon organisation difference, **not a mismatch** in our build (METHOD.md). Our Godot `NetworkNotice` reproduces the Xenon 0x2b riffle + 0x2c notice (steps 1-12), so it agrees -- **CLEAN, no fix**.
  - [x] c. More the demo can give for this file: the real names and the structural cross-check above (done 2026-12-12). Triage answers: **(1)** PS3 did NOT drop the 0x2b riffle -- it is a distinct `BookMenu::WaitMenu` / `MatchingMenu_Wait*` class, separate from `ErrorMenu_*` just as Xenon 0x2b (riffle) is separate from 0x2c (notice). **(2)** `ErrorMenu_Menu` is the 0x2c notice page (full session error-code table + save bit 3 / 4 -> 16/75, popup 256 x 70 type 1, Select -> page 0x10); `ErrorMenu_Title` is a *different* title-screen sign-in / authorization notice (fixed 16/395 `0x10018b`, 16/393 `0x100189`; not the session-lost page). Nothing further needed.
  - [x] d. INFERRED items the demo settles: none become CONFIRMED *by the demo* -- it is only a naming aid and the Xenon 0x2c routines were already CONFIRMED in pass 1. The INFERRED reason texts (server / nocode / relay / full / started / closed / version) stay ours by design (the exe has no case for them); net-state differences belong to M5. PS3 names recorded INFERRED (PS3 demo symbol): `ErrorMenu_Menu` = Xenon 0x2c notice, `BookMenu::WaitMenu` / `MatchingMenu_Wait*` = Xenon 0x2b riffle -- the Xenon routines agree.

## Exe data (CONFIRMED 2026-12-03)

### Widget table (data arrays, 4 entries, loop in `0x8241dbd0`)
Text ids u32 `0x821ccae4`, style u32 `0x821ccaf4`, alignment u32 `0x821ccb04` (0 left, 1 centre), tracking s32 `0x821ccb14` (x 36 for style 0, x 24 otherwise, `0x823dc5c0`), x / y f32 pairs `0x828fbe68`, scale f32 pairs `0x828fbe88`, all black; **x of entries 2 and 3 are 0 in the image and set at boot by the static initializer `0x8280f0c8`** (entry 2 x = 1168 + 64 = 1232, entry 3 x = [`0x829261bc`] = (1168 + 464) / 2 = 816, `0x8280eff8`).

| # | Text | style / scale / align / tracking | 1080p x, y |
|---|---|---|---|
| 0 | `0xf0000` (cat 15 index 0 = "") through the frame hint style | 0 / 1.4 / centre / 0 | (960, 87) |
| 1 | "" | 0 / 1.5 / left / -100 | (528, 176) |
| 2 | "" | 0 / 1.5 / left / -100 | (1232, 176) |
| 3 | "Back" 0x100126 | 0 / 1.0 / left / -100 | (816, 960) |

All four are hidden every frame (`0x8241e020`): nothing of the table is ever on screen. A copy of this table is page 0x2a's (save-popups-notices.md).

### Popup text (`0x8241dac0`)
- Save `+0x4d40` bit 3 or bit 4 -> 16/75 (`0x10004b`) "You have been disconnected\nfrom Xbox LIVE."
- Else `0x82442670(code)`, code = `[0x829036a4]`, or `[0x829034cc]` when the first is 0:

| code (HRESULT) | text |
|---|---|
| 0x800705b4 | 16/0 "Timed out." |
| 0x800704ca | 16/556 "The team has been disbanded." |
| 0x800704cd | 16/75 "You have been disconnected\nfrom Xbox LIVE." |
| 0x800704d0 | 16/582 "Unable to join the team." |
| 0x800704d3 | 16/0 "Timed out." |
| 0x800704dd | 11/24 "You cannot select this mode because\nyou are not signed in." |
| 0x80070555 | 16/75 |
| 0x80070651 | 16/553 "You have been kicked off the team." |
| 0x800710e0 | 16/582 |
| 0x80155201 | 16/399 "You cannot choose this mode\nbecause you are not authorized\nfor multiplayer." |
| 0x80155202 | 16/582 |
| 0x80155209 | 16/75 |
| anything else | 16/394 "Network error." |

The lobby pages' own client popups (`0x824061e0`, `0x8240a758`, MENU_REFERENCE "Losing the team") use the same function.

## Fix list (Sonnet; values above)
- [x] **MN-network-error-1 (pages):** BUILT 2026-12-03. when the online session is lost while a book page other than the lobby pages is open (Loading, Results, between-stage pages; the lobby pages keep their own Match Setup notice), open a forward `PageRiffle` (factor 0.8, SE 6 per period, ready at 0.75 s) and then a blank page (default page pictures) with a `LobbyPopup` type 1 (OK) carrying the reason; A after 0.3 s -> SE kind 8 then 6, backward turn to a leave page that waits >= 0.56 s (backward riffle), drops the session and turns backward to the main menu. A second error while the notice is up is ignored. Keep the in-stage handling (`main.gd` `_team_left`) as is: the exe task only acts while the book is open.
- [x] **MN-network-error-2 (reason texts):** BUILT 2026-12-03. move `NetSession.reason_text` onto the exe table above: our reasons map to the exe texts (disbanded 16/556, kicked 16/553, unreachable 16/582, timeout 16/0, disconnected 16/75, not signed in 11/24 (unused on PC), not authorised 16/399 (unused), else 16/394); keep our own texts only for reasons the exe has no case for (server, nocode, relay, full, started, closed, version: INFERRED, ours) and say so in the code comment.
- [x] **MN-network-error-3 (test + render):** BUILT 2026-12-03. `godot/godot/tests/ui/network_error_test.gd`: riffle to notice after 0.8 s, OK only after 0.3 s, SE 8 + 6, leave page >= 0.56 s, ends on the main menu, a second request ignored; reason table per key. Render the notice page.
