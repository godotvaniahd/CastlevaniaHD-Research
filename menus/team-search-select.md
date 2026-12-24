# Team search, Select a Team, joining and creating (pages 0x4, 0x5, 0x8, 0x9, 0xa, 0xb)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data (step 1 / 10 / 11: read and written, nothing else to build); [~] = read from the exe but not (fully) built (what is missing is written in the line); [ ] = not read. **Opus RE pass 1: 2026-12-03** (exe 0.0.2.4; values CONFIRMED unless tagged). 1080p values are the exe's; 720p = x 2/3. Shared pieces: [shared-widgets.md](shared-widgets.md) (riffle §1, lobby popup in [save-popups-notices.md](save-popups-notices.md), widget tables §11); header widgets as [online-play.md](online-play.md); reason texts `0x82442670` in [network-error.md](network-error.md).

Pages 4 / 5 / 8 / 0xa / 0xb are **riffle pages without widgets**: the book riffles (a leaf every 0.1 s) while the Xbox LIVE session work runs, with at most one lobby popup on top. Page 9 is the only one with a layout (the team list).

| Field | Value |
|---|---|
| Page id(s) | **0x4** join an accepted invite / party session, **0x5** Quick Match search, **0x8** Custom Match search, **0x9** Select a Team (result list), **0xa** join the picked team, **0xb** create the team ("Creating your team..." 16/59 is never shown: no code reference) |
| Ctor / vtable (exe) | search base `0x8240f2a8` (riffle copy, vtable `0x821e8694`) for 4 / 5 / 8 (vtable `0x821e86cc`), 0xa (`0x821e86e8`), 0xb (`0x8240f870`, vtable `0x821e86b0`), 0x10 (leave page, network-error.md); 0x9 = page base + vtable `0x821e8678`, page object 0xac (`0x8240d7b8`, setup `0x8240d890`) |
| Callers | 4: book request `0x82417900(book, 2)` (accepted invite: clears save `+0x4d40` bits 3 / 4, game mode 0); 5: Match Setup Quick Match; 8: Custom Match Begin Search; 9: page 8 with results; 0xa: page 9 Yes; 0xb: Create a Team |
| Godot today | `online_menu.gd`: `NetSession.quick_match` / `join_online`, `Page.RESULTS` (rows "Name n/max", layout ours), `busy_text` instead of the popup; no riffle pages |
| Test | `godot/godot/tests/ui/online_menu_test.gd` |
| M3 task file | M3/14 (build: MN-team-search-select-1..8); M5/32 (server), M5/33 (WebRTC) |
| Built from guesswork | none left for page 9 and the riffle pages (built 2026-12-03 from the exe); Quick Match fallback (create a team) is ours (DECISIONS) |

## Routines (step 1)
| Routine | Exe | What it does | Godot | Status |
|---|---|---|---|---|
| factory 4 / 5 / 8 | `0x82417e48` | 4: menu music group 1 (BGM_003), session `+0xe4` = 1; 4 and 5: session `+0xe5` = 1 (Quick Match flag; Custom Match's ctor clears it); all: search base (alloc 0xa4), vtable `0x821e86cc`, helper 0x1c B at `+0xa0` (`+0` state, `+4` render slot, `+8` time stamp ms, `+0xc` tries, `+0x10` "none found", `+0x11` "joined / list", `+0x12` = session `+0xe4`, `+0x14` popup, `+0x18` page); session `+0` = 8, `+0xe8` = `+0xe7` = 0; **save `+0x40` = 1** (silences the network-error trigger while the page runs; dtor `0x8240fb90` clears it) | none | NOT BUILT |
| search base | `0x8240f2a8`, timer `0x8240f508`, leaves `0x8240f640`, layout `0x8240f758`, vt+4 `0x8240f438` | a copy of the riffle base (shared-widgets.md §1): 8 leaves, `+0x3c4` slot, `+0x3c8` page time, `+0x3cc` timer, `+0x3d0` stop request, `+0x3d1` done, `+0x3d4` direction, `+0x3d8` next page, `+0x3dc` owner. Period **0.1 s** (`0x821037d8`), **SE kind 6 at every period end, always** (no SE switch: answers the batch-5 question for page 0x10), auto stop at 0.75 s only when `+0x3d8` is set (never by these pages) | `PageRiffle` | exists, not used here |
| 4 / 5 / 8 next page | vt+0xc `0x8240fc10` | when the riffle is done: `+0x11` == 0 -> page **2** if it came from an invite (`+0x12`), else **3**; `+0x11` and not `+0x10`: Custom (`+0xe5` == 0) -> **9** (card manager selection reset), Quick / invite -> **0xf** (client waiting); `+0x11` and `+0x10`: Quick -> 3, Custom -> 6 (no path sets both: unreached); back flag = riffle direction | `_on_confirm` | NOT BUILT |
| 4 / 5 / 8 states | vt+0x10 `0x8240fd18` -> `0x8240fda8` | table "Search states" below | `NetSession` | ours |
| result filter | `0x82410388` | table "Search result filter" below | server `list` | ours |
| popup helper | `0x824108e8(text, type)` | replaces the lobby popup `+0x14` (`0x823ddba0`), shown | `MenuPopup` | partly |
| 4 / 5 / 8 draw | vt+0x18 `0x8240fd60` | riffle leaves `0x823db7a0` + popup `0x823dcd28`; no widgets | none | NOT BUILT |
| 0xb ctor | `0x8240f870` | search base, `+0xa0` = 1 (busy), state `+0xa4` = 0; session reset `0x82402278`; save `+0xfb8` = 1 (Co-op) / 2 (Survival) (the play mode: 1 Co-op, 2 Survival, CONFIRMED, FACTS); session properties {Survival, Hard, country, own country, chapter} `0x82442168`; slots: private = min(`+0xdc`, 6), public = `+0xd8` lowered so public + private <= 6, public 0 -> public 1 and private - 1; create (`0x826139e8`, `0x82613a58(1)`), `0x824796c8`; session `+0` = 0xb; **player cards mode 1** (`0x82401300(1)`: the lobby cards slide in here) | `NetSession.host` | ours |
| 0xb update / next | `0x8240fa38`, `0x8240f9d8` | state 0: wait until the session call is done (`[0x82903500]` and `[0x8290351d]`), error `[0x829036a4]` -> 3 else 1; 1: once the local player id exists (`0x82441b00`): save `+0xfc4` = 0, own member record `0x82401f10(session, id, char +0xfc1, colour +0xfc2, country, unlocked mask 0x822252d0, 0, 0)`, done; 3: done on A (no popup drawn; the session task's error page normally takes over first, INFERRED order). Done and page time >= **0.56 s** (`0x821dd6a4`) -> riffle stop -> page **0xe** (host waiting) | none | NOT BUILT |
| 0x9 vtable | `0x821e8678` | dtor `0x8240d730` (frees `0x8240da88`), vt+0xc `0x8240d798` -> input `0x8240dbd8`, vt+0x10 `0x8240d7a0` -> update `0x8240dfb8`, vt+0x14 `0x8240d7a8` -> draw-prep `0x8240e298`, vt+0x18 `0x8240d7b0` -> draw `0x8240e4f8` | `Page.RESULTS` | ours |
| 0x9 object | `0x8240d7b8`, `0x8240d890` | 12 widgets `+0..+0x2c` (`0x8240e600`), two `ui_obj00` sprites `+0x30` / `+0x34` (layer 10), pen `+0x38`, slot `+0x3c`, draw key `+0x40`, Yes / No cursor `+0x44`, current `+0x48`, draw `+0x49`, leaving `+0x4a`, 7 card slots `+0x4c..+0x64` (`0x8240e850`), slide mode `+0x68` (0 in, 1 out), slide offsets `+0x6c..+0x84` (start -512), list cursor `+0x88`, top row `+0x8c`, ring head `+0x90`, records `+0x98..+0xa4` (`0x8240ee00`), mode `+0xa8` (0 browse, 1 "Join this team?", 2 leaving with B, 3 joining); session `+0` = 9 | none | NOT BUILT |
| 0x9 records | `0x8240ee00` | one 0x1d-byte record per kept result (session `+0x938` count, `+0x93c` (index, pointer) pairs): `+1` difficulty (property 0x10000005: 0 -> 1 Normal, 1 -> 2 Hard, 2 -> 3), `+3` / `+6` country (0x10008102), `+4` chapter (0x1000000b), `+8` / `+9` filled public / private, `+0xa` / `+0xb` public / private slot totals, `+0xc` signal bars = 5 - min(median RTT / 60 ms, 5), `+0xd` host gamertag (16 chars, 0x40008109); a record is dropped when context 1 is 0 and its country differs from ours; the first min(n, 6) fill the cards | none | NOT BUILT |
| 0x9 card draw | `0x82401788(x, y, card)` | table "Result card" below | none | NOT BUILT |
| 0x9 list moves | up `0x8240ea68`, down `0x8240ec28` | cursor +-1 without wrap; the list scrolls one row when the cursor would pass row top + 2 (up) / top + 3 (down) of the 6 shown; the ring of 7 card slots re-fills the slot that comes in (`0x82401718`) | none | NOT BUILT |
| 0xa states / next | `0x82410a68` -> `0x82410af8` (jump table, listing), vt+0xc `0x824109f0` | table "Join states" below; next page: joined (`+0xc`) -> **0xf** (client waiting), else **3** | `join_online` | ours |

## Search states (pages 4 / 5 / 8, `0x8240fda8`)
| State | What happens |
|---|---|
| 0 | page 4 (session `+0xe4`): popup "Searching for teams..." 16/67 **type 0** (no button), clear `+0xe4`, join the invite / party session from save `+0x48` (`0x824417d0`), presence, -> 2. Pages 5 / 8: popup 16/67 **type 3** (B cancels); search settings: Quick Match = country Unlimited, chapter any, difficulty any (session `+0x932` = 1, `+0x934` = 0, `+0x931` = 3); Custom = the session values (difficulty Normal -> 0, Hard -> 1, Any -> 2); "any" difficulty becomes Normal-only while Hard is locked; own country `0x82442568`; start the search (`0x826139e8`, `0x82613a58(0)`) -> 1 |
| 1 | popup answered (B) -> cancel (`[0x8290351d]` = 1), SE kind 8, -> 7. Search done -> the result filter (below) picks the next state |
| 2 | (join) wait until idle; error -> 8; else `+0x11` = 1, wait for the local player, send the join request (`0x82441518(5, {char, colour, country, unlocked mask}, 0xd)`), add our member record, time stamp -> 3 |
| 3 | answer (session `+0xe7`) within **1000 ms**: accepted (`+0xe8` == 0) -> save `+0xfb8` = 1 / 2 (Co-op / Survival), `+0x11` = 1, -> 0xb; refused -> leave the session, `+0x11` = 0, -> 4. No answer -> back to 2, **up to 5 tries**, then leave, popup "Unable to find any teams." 16/70 type 3, -> 5 |
| 4 | (refused) A (fresh) -> SE 8, -> 7. The "Searching for teams..." popup stays up; no refusal text |
| 5 | `+0x10` = 1; popup answered (B) or an invite accepted (save `+0x9f`) -> SE 8, -> 7 |
| 7 | wait until idle -> 0xb |
| 8 | popup = reason text `0x82442670([0x829036a4])` type 3, error cleared, save `+0x9f` = 0, -> 9 |
| 9 | popup answered -> SE 8, -> 0xa -> 0xb |
| 0xb | page time >= **0.56 s**: popup freed, riffle stop (the next page by vt+0xc) |

## Search result filter (`0x82410388`)
For each Xbox LIVE search result: kept when the QoS median RTT (`0x82441e60`, XNQOS `+0xe`, -1 when the probe is not complete) **< 500 ms**, the team has a free public slot and members, the team's difficulty is not Hard unless Hard is open to us, and (Co-op with an "any" difficulty or chapter filter) its chapter is a known stage that is open to us at its difficulty; country checks per the host's country setting. Kept results go to session `+0x938` / `+0x93c`. **Custom** (`+0xe5` == 0): any kept -> `+0x11` = 1, state 0xb (-> page 9). **Quick Match**: join the kept result with the **largest** median RTT (CONFIRMED in the listing `0x8241082c`: `cmplw best, rtt; bge` keeps the larger) -> state 2. None kept (or no results) -> popup 16/70 type 3, state 5 -> page 3 (or 2 after an invite).

## Join states (page 0xa, `0x82410af8`, listing: the decompiler drops the jump table)
| State | What happens |
|---|---|
| 0 | session reset `0x82402278`, join result session `+0x93c`[session `+0xe0`] (`0x82441710`), clear `+0xe7` / `+0xe8` -> 1 |
| 1 | wait until idle; error -> `+0xc` = 0, -> 5; else `+0xc` = 1, wait for the local player, join request + own member record, time stamp -> 2 |
| 2 | > 1000 ms without answer -> 1 (**no try limit**); refused -> `+0xc` = 0, leave, -> 3; accepted -> save `+0xfb8` = 1 / 2, `+0xc` = 1, -> 8 |
| 3 | (refused) A (fresh) -> SE 8, -> 4; **no popup is drawn** |
| 4 | wait until idle -> 8 |
| 5 | popup = reason text type 3, error cleared -> 6 |
| 6 | popup answered -> SE 8, -> 7 -> 8 |
| 8 | page time >= 0.56 s -> riffle stop |
Exe quirk (CONFIRMED read): page 9 stores its own list index in session `+0xe0`, but page 9 may have dropped records (country), while page 0xa indexes the unfiltered session list.

## Select a Team (page 0x9)

### Input (`0x8240dbd8`)
| Mode | Input | Result |
|---|---|---|
| 0 browse | Up / Down (press + repeat) | list cursor -1 / +1, no wrap; **SE kind 2** when it moved |
| 0 | A | mode 1 ("Join this team?"), SE kind 8 |
| 0 | B | mode 2: cancel the search session (`[0x8290351c]` = 0, `[0x8290351d]` = 1), SE kind 0, cards slide out; when idle -> **page 6** backward, SE 6 |
| 1 Yes / No | Left / Right (press + repeat) | Yes <-> No (wrap), pen move, SE kind 1 |
| 1 | A | SE kind 4; Yes -> mode 3, session `+0xe0` = list index, pen check, cards slide out, **page 0xa** forward when the check ends (SE 6); No -> mode 0 |
| 1 | B | SE kind 0, mode 0 |

### Widget table (12 entries, `0x8240e600`)
Ids `0x821d0d04`, style `0x821d0d34`, align `0x821d0d64`, tracking `0x821d0d94`, x / y `0x828fb780`, scale `0x828fb7e0`. Pen rows `0x821d0dc4` [6, 7], red copies [8, 9] (`0x821d0dcc`), mode-1 set `0x821d0dd8` [5, 6, 7, 8, 9], mode line `0x821d0dec`. **Static initializer `0x8280bf20`: x of widgets 1..3 = `[0x82925c50]` = 816.**

| # | Text | style / align / tracking | 1080p x, y | scale | shown |
|---|---|---|---|---|---|
| 0 | "Select a team." 16/113 (frame hint) | 0 / centre / 0 | (960, 87) | 1.4 | always |
| 1 / 2 / 3 | "Multiplayer" / mode line / "Custom Match" 16/119 | 0 / centre / -100 | (816, 240 / 318 / 600) | 2.0 / 1.7 / 1.5 | always |
| 4 | "Select a team." 16/113 | 0 / left / -100 | (1264, 517) | 1.35 x 1.5 | mode 0 |
| 5 | "Join this team?" 16/64 | 0 / left / -100 | (1264, 375) | 1.35 x 1.5 | modes 1, 3 |
| 6 / 7 | "Yes" 16/291 / "No" 16/286 | 0 / left / -100 | (1328, 730) / (1600, 730) | 1.35 x 1.5 | modes 1, 3 |
| 8 / 9 | red copies | 0 / left / -100 | (1327, 729) / (1599, 729) | 1.35 x 1.5 | modes 1, 3, cursor only |
| 10 / 11 | "OK" / "Back" | 0 / left / -100 | (1354, 985) / (1594, 985) | 1.0 | always |
Pictures: `matching_l0` (464, 144), `custom1_r0` (`+0x1f0`) at (1168, 144). Legend cells at (1300, 948) / (1540, 948). Pen (modes 1 / 3 only) at the Yes / No widget - (20, 19).

### Result cards
- 7 card slots (ring), up to 6 shown at **x 96, y 192 + 144 i** (`0x8240e850`); drawn x = 96 + slide offset + selection shift.
- Slide in (mode `+0x68` = 0): offsets start at -512; each frame card i: offset x **0.9**, but only while card i - 1 (before its own step) is past -256 (the first card always moves). Slide out (`+0x68` = 1, on B and on Yes): offset = (offset + 512) x 0.9 - 512, same stagger.
- **Stagger read exactly (2026-12-04, `0x8240dfb8`, constants -256 `0x821df6e4`, -512 `0x821d1a0c`, 512 `0x821cbb0c`, 0.9 `0x821bd4a8`; CONFIRMED):** one pass per frame over the **7** offsets `+0x6c + 4k` (k = display row 0..6; the draw `0x8240e4f8` hands offset k to the card in ring slot (`+0x90` + k) mod 7) with a gate value g: slide in starts g = 0 and moves row k only when -256 < g, then g = row k's offset **before** its step; slide out starts g = -512 and moves row k only when g < -256, then g = row k's offset before its step. So row k + 1 starts moving the frame **after** row k crossed -256 (in, rising past -256; out, falling past -256), there is no latch (a row whose predecessor did not move this frame keeps g and blocks every row after it), and nothing snaps (the 0.9 decay runs on). Godot `ResultCards.step` moves row k + 1 in the same frame row k crosses and latches it (`_started`), and walks 6 rows: MN-team-search-select-10.
- Selection (mode 0 only, the cursor's card): shift -> 40 - (40 - s) x 0.75 per frame (snaps to 40 above 39); other cards s x 0.75 (snaps to 0 below 1). Pointer: `ui_obj00` anim 0 (`karsol`) at (472, 261 + 144 (cursor - top)) in mode 0 (`0x8240e9b8`).
- In modes 1 / 3 the picked card is drawn a second time at **(1376, 496)** on the right page.
- Card draw `0x82401788` (book textures, layer 10), offsets from the card's (x, y):

| what | source | where |
|---|---|---|
| strip | `mem_card` (0, 144)-(336, 288) (record present) or (0, 0)-(336, 144) (empty crest) | (x, y) |
| country flag | `ui_flag` cell ((c - 1) mod 10 x 64, (c - 1) / 10 x 48), 64 x 48; none when c = 0 | (x + 11, y + 87) |
| signal bars | min(bars, 5) slices `mem_card` (256 + 16 k, 624)-(272 + 16 k, 656) | (x + 84 + 6 k, y + 94) |
| host gamertag | `gamertag0` bitmap font, glyph by glyph (`0x823db1d8`) | from (x + 12, y + 8) |
| filled / max | `mem_card` digit cell ((n mod 5) x 64, n < 5 ? 656 : 720), 64 x 64: filled = public + private members, max = public + private slots | (x + 128, y + 56) and (x + 256, y + 56) |
| info bubble | every **1.0 s** the card steps 0 -> 1 -> 2 (Co-op) or 0 -> 1 (Survival): 0 nothing, 1 "Normal" 16/104 / "Hard" 16/103, 2 the chapter label (`0x823dc200`, as the lobby request bubble); bubble `mem_card` (0, 576)-(208, 640) | bubble (x + 230, y + 84); text centred (x + 330, y + 128), scale 1.5 (`0x824013a0`) |

## Checklist
- [x] 1. Page and class: all six ids, base class, vtables, objects, state machines, next-page rules (tables above); 0xa settled (join the picked team), 0xb = create (no text).
- [x] 2. Layout: page 9 from `select_team.json` (`TeamSelect`), cards (`ResultCards`), pointer, `custom1_r0`; pages 4 / 5 / 8 / 0xa / 0xb = a riffling blank book + popup (`SearchOverlay`) over the page that asked (MN-team-search-select-1..3).
- [x] 3. Texts and fonts: page 9 widgets, popups 16/67 / 16/70 / reasons; card texts (gamertag font, digit sprites, bubble) (MN-team-search-select-3). **Closed 2026-12-24 (M8/06):** cards, digits, bubble and reason popups are built (MN-team-search-select-1..6, -9, -10; `team_search_test`).
- [x] 4. Cursor and input: search popup B cancels (SE 8); list up / down no wrap (SE 2), A -> Yes / No, B back to Custom Match; refused-join wait for A is not built (Q7) (MN-team-search-select-4).
- [x] 5. Transitions and timings: riffle 0.1 s / SE 6 each, stop at >= 0.56 s after the work ends; card slides x 0.9 staggered at -256, selection shift x 0.75, info bubble 1 s; join answer 1 s / 5 tries is our session's (INFERRED equal); next-page rules (MN-team-search-select-1, -5, -6). Gap: the page below shows by a backward turn when the riffle page leaves; the exe turns **forward** on every leave (read 2026-12-04: the riffle direction `+0x3d4` is set to 0 by the search base ctor `0x8240f2a8` and never written again (scan of displacement 0x3d4 in 0x82400000..0x82445000: one store, `0x8240f340`); every leave writes owner `+0x88` = next page, `+0x8c` = back = (direction != 0) = 0: `0x8240f508`, `0x8240f9d8` (0xb -> 0xe), `0x8240fa38`, `0x824109f0` (-> 3 or 0xf); so also B / notice -> Match Setup turns forward): MN-team-search-select-9.
- [x] 6. Sounds: riffle SE 6 per leaf, cancel / notice close SE 8, list move SE 2, Yes / No move SE 1, A SE 4 / 8, B SE 0; music BGM_003 (MN-shared-12).
- [x] 7. Data shown and source: search results (Xbox LIVE properties and QoS) -> records -> cards; Godot shows server rows (name, players / max, chapter, difficulty, age) (MN-team-search-select-3, Q8). **Closed 2026-12-24 (M8/06):** the exe's cards are built and fed from our server's rows; LIVE properties and QoS do not exist here.
- [x] 8. Actions, popups and sub-pages: popups type 0 / 3 per state, reason notices, join handshake, create; Godot uses `busy_text` and parchment popups (MN-team-search-select-1, -6). **Closed 2026-12-24 (M8/06):** the riffle pages, type 3 popups and notices are the exe's now, not the busy text (`team_search_test`).
- [x] 9. Online, co-op, DLC and trial variants: Survival hides the chapter in the bubble and searches Survival teams; Hard teams filtered while Hard is locked; DLC chapters only when open to us; invites (page 4) and Quick Match are Xbox LIVE services (Q5, Q6). **Closed 2026-12-24 (M8/06):** Survival and Hard filters built; invites and Quick Match services are LIVE only (DECISIONS 2026-12-04).
- [x] 10. Glyphs and help bar: page 9 hint "Select a team." and A OK / B Back cells; the riffle pages have none (only the popup's own buttons).
- [x] 11. Docs: this file (2026-12-03); FACTS.md lines; PAGE_INVENTORY 0xa / 0xb.
- [x] 12. Render + test: `tests/ui/team_search_test.gd`, `online_menu_test.gd`; render `tests/tools/online_pages_render.gd` (scratchpad render `online_05_select_team_0.png`, `online_05b_select_team_3.png`, `online_05c_select_team_8_yes_no.png`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- Built from guesswork, shipped: the whole result list page 0x9 (ours: rows "Name n/max"), busy text instead of the lobby popup, Quick Match fallback (create a team); no riffle pages in Godot
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix -- agrees: riffle pages 4 / 5 / 8 / 0xa / 0xb = the `MatchingMenu_Wait` family (`MatchingMenu_WaitSearch`, `_WaitConnect`, `_WaitCreate`, `_WaitTerm`, WaitMenu-style riffle), 0x9 Select a Team = `MatchingMenu_Select` (`MenuBase` page); 8-slot vtable per shared-widgets map (slots 0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront; Xenon slot N = PS3 N+1); net-state differences belong to M5
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why -- more from the demo: `MatchingMenu_Select::onDrawFront` names a real result-list layout (our list is ours; the exe page 0x9 table is already read); `BookMenu::Dialog` / `ScrollBar` for the popup and list scroll
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason -- INFERRED left open: the Godot result-list layout is a stand-in (no Xenon-faithful list yet); settle by comparing the `MatchingMenu_Select` draw with the exe 0x9 table, not run here

## Fix list (Sonnet; values above)
- **MN-team-search-select-1 (search pages):** Quick Match / Begin Search open a riffle page (`PageRiffle`, 0.1 s leaves, SE 6 each) with a `LobbyPopup` "Searching for teams..." type 3 (B = cancel the server query, SE 8, back to Match Setup); when the query ends, stop the riffle once page time >= 0.56 s and go on: Custom with teams -> Select a Team; Quick -> join the chosen team -> client waiting; nothing found -> "Unable to find any teams." type 3, B -> SE 8 -> Match Setup. The network-error trigger (MN-network-error-1) stays silent while these pages run. **Built 2026-12-03.**
- **MN-team-search-select-2 (Select a Team page):** replace `Page.RESULTS` with page 9: widgets from the table (via `tools/menu_tables.mjs`: ids 0x821d0d04, style 0x821d0d34, xy 0x828fb780, scale 0x828fb7e0, align 0x821d0d64, tracking 0x821d0d94, n 12; widgets 1..3 x 816), `custom1_r0` at (1168, 144), modes 0..3, inline Yes / No with the pen, the picked card again at (1376, 496). **Built 2026-12-03.**
- **MN-team-search-select-3 (result cards):** a result card widget per the "Result card" table (mem_card strip, digits filled / max, info bubble cycling 1 s, pointer `karsol` at (472, 261 + 144 row)), 6 visible, scroll at row top + 2 / top + 3, slide in / out x 0.9 staggered at -256, selection shift 40 px x 0.75. Data from our server rows: host nickname for the gamertag (bitmap font `gamertag0` when its glyphs cover the name, else the text font, Q8), players / max, difficulty, chapter; flag and signal bars per Q8. **Built 2026-12-03.** (flag and signal bars stubbed, Q8)
- **MN-team-search-select-4 (input):** list up / down without wrap (SE 2), A -> "Join this team?" (SE 8), left / right Yes / No (SE 1), A (SE 4): Yes joins (page 0xa), No back; B in the list -> Custom Match backward (SE 0, then SE 6 at the turn after the query is dropped). **Built 2026-12-03.**
- **MN-team-search-select-5 (join page 0xa):** after Yes, a riffle page without text while joining; accepted -> client waiting (0xf); error -> reason popup type 3 (MN-network-error-2 texts), B -> SE 8 -> Match Setup; refused per Q7. **Built 2026-12-03.**
- **MN-team-search-select-6 (create page 0xb):** Create Team opens a riffle page with no text (16/59 is not shown) while the team is registered; the lobby cards slide in on this page (cards mode 1); then host waiting 0xe after >= 0.56 s; an error goes to the network-error notice. **Built 2026-12-03.**
- **MN-team-search-select-7 (invite page 4, needs Q5):** the exe joins an accepted console invite / party session with a type 0 "Searching for teams..." popup and returns to Online Play on failure. Our equivalent is Join by Code (page kept, row hidden since V 2026-11-28); do not build until main answers. **Stub, waits for Q5.**
- **MN-team-search-select-8 (test + render):** `online_menu_test` / a new `team_search_test`: riffle -> popup -> next page per outcome, 0.56 s stop, cancel SE 8, list scroll rules, Yes / No, slide timings; render page 9 with 0, 3 and 8 teams and the Yes / No mode. **Built 2026-12-03.**
- [x] **MN-team-search-select-9 (riffle leave turn, read 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** `MenuFrame.leave_forward`, set by `SearchOverlay`; test in `team_search_test`. The leave page 0x10 has no riffle page in Godot yet (network-error.md), so nothing to turn there. when a search / join / create riffle page (4, 5, 8, 0xa, 0xb) or the leave page 0x10 ends, show its next page with a **forward** page turn (direction 0), whatever the target (Select a Team, waiting pages, Match Setup after B or a notice). Today `OnlineMenu` reveals the page below with a backward turn. Test: every `SearchOverlay` exit path turns forward.
- [x] **MN-team-search-select-10 (card stagger, read 2026-12-04):** **BUILT 2026-12-04 (Sonnet).** `ResultCards._slide`; test in `team_search_test` (row 1 moves on frame 8, in and out). `ResultCards.step`: per frame keep a gate g (in: 0, out: -512); for k = 0..6 (7 rows, the seventh is the hidden ring slot): move row k only when (in) -256 < g / (out) g < -256, then set g = row k's offset as it was before this frame's step; no `_started` latch, no snap to 0 (exe has none; drawing may round). Per-frame factors as now (0.9 per 1/60 s). Test: row 1 starts moving exactly one frame after row 0 passed -256, in and out.

## Questions for main (Xbox LIVE features without a direct equivalent; not decided here)
- **Q5** Page 4 (join an accepted Xbox invite / LIVE Party session): ours = Join by Code (6-character invite code, row hidden on Match Setup since 2026-11-28). Map page 4 to Join by Code, or leave unbuilt?
- **Q6** Quick Match: settled (DECISIONS 2026-11-17 and 2026-12-04): ours joins the server's best waiting team and otherwise creates a public team.
- **Q7** A refused join (team full / started between search and join): the exe shows no message and waits for A (page 0xa) or leaves "Searching for teams..." up (pages 4 / 5); ours shows a reason text. Keep our text?
- **Q8** Result-card data the server does not have: country flag (console country) and signal bars (QoS ping to the host). Draw no flag and no bars, or measure a ping through the server?

## M8/05 C.1 value pass (2026-12-13)
- Page 9 layout, cards, riffle pages and timings are read and built (MN-team-search-select-1..6, -9, -10); the "stand-in result list" note in step 13 is out of date. Save `+0xfb8` = play mode is CONFIRMED (`0x8240f870`, `0x8240fda8`). No fix.
- **M5 (held):** join answer timing against our server, the order of create-error page and "done on A" (`0x8240fa38` state 3), and the session index quirk of page 9 -> 0xa: online behaviour, not settled here.
