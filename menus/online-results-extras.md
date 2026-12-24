# Chapter page after Loading (0x24), stage-end wait / leaderboard upload (0x25)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST: [x] only if the Godot UI reproduces the step from exe data; [~] = read in the exe, not built (what is missing is in the line); [ ] = not read. Opus RE pass 2026-12-03 (batch 6).

| Field | Value |
|---|---|
| Page id(s) | 0x24 chapter page (after Loading), 0x25 stage-end riffle with the leaderboard / film upload and the online wait |
| Ctor / vtable (exe) | 0x24: `0x82421e78` / `0x821e8ec8`; 0x25: `0x8241f778` / `0x821e8ea8` |
| Caller | 0x24: the Loading page 0x22 / 0x23 riffle's next page ([loading.md](loading.md)); 0x25: the session task `0x8247ee40` case 5 sets the book start page 0x25 ([results.md](results.md)) |
| Godot today | `ChapterPage` (scene `chapter`), the riffle page `StageSession._open_stage_end_page`, online wait `net/stage_end_wait.gd` (`StageEndWait`) |
| Test | `tests/ui/chapter_page_test.gd`, `tests/net/stage_end_wait_test.gd` |
| M3 task file | M3/14 |
| Built from guesswork | nothing built |

## Routines
| Part | Exe | What it does | Confidence |
|---|---|---|---|
| 0x24 ctor | `0x82421e78` | plain page (`0x823d9de8`); body 0x44 B at page `+0x9c`: map object `+0xc` (vt `0x821e9e2c`), stage id `+0x28` = ctor param, `0x82470c18(stage)`, `+0x2c` = `0x82619bf0()`; widgets `0x82422420`; chapter = save `+0xfc3`, chapter record = `[[0x8291d9c8]+0xcc][chapter]`: map picture name record `+0x14` loaded with `0x824760c0` (name + ".dds"), marker offset shorts `+0x18` / `+0x1a` to body `+0x1c` / `+0x20`; `ui_guid00.opd` widget at `+0x24`, its `+0x78` = 10 | CONFIRMED |
| 0x24 widgets | `0x82422420` | table below; difficulty text from save `+0xfc4`; chapter label `0x823dc200(0x82592710(+0xfc3 clamped to the chapter count))`; title = chapter record `+0xc`, y + 20 when it has 2 lines; no write of line gap `+0x48` or anchor `+0x7c`, so gap 0, block bottom at y, line step mlscv 43 x 1.4 = 60.2 px (40.13 at 720p; decompile, 2026-12-13) | CONFIRMED |
| 0x24 input / timer | `0x824220c0` | timer `+0x34` += dt; at **2.0 s** the page leaves: page 1 with back flag 2 = the book closes and the stage starts | CONFIRMED |
| 0x24 update | `0x82422150` | widget flags; online (save `+0xfc6` == 0) with a non-empty session leave queue (`+0xa6c`): the member-left notice `0x82422730` for **1.5 s** | CONFIRMED |
| 0x24 draw-prep | `0x824222a8` | the 3 widgets' visible flag = body `+0x30`; when visible: book pictures `+0x224` map2_l at (464, 144) and `+0x228` map2_r at (1168, 144) (f1 1.0), chapter map at **(1264, 400)** (f1 1.1, as Select a Chapter), boss marker `ui_guid00` (`0x823dad28`, f1 1.2) at (1264 + marker x, 400 + marker y) | CONFIRMED |
| 0x24 vt+0x18 | `0x82422128` | draws the member-left notice: box `0x823de260` at (1216, 808), text `0x823de2e8` 16/372 "%s has left the team." (gamertag; `mesframe` box) | CONFIRMED |
| 0x25 ctor | `0x8241f778` | riffle page `0x823db4c0` with next page **0x26 Results**; texture group 1 (`0x82419f88(1)`); helper 0xc0 B at page `+0xa0` (`0x8241fcf8`); save `+0x40` (network trigger silent) = 1, except online with a player count 0 | CONFIRMED |
| 0x25 dtor | `0x8241f8b0` | clears save `+0x40`, frees the leaderboard object `0x8291d960` | CONFIRMED |
| 0x25 helper init | `0x8241fcf8` | leaderboard object `0x8291d960` (0x1490 B, `0x824444a8`) reset; **score** `+0x14` = Kill + Gold + Item + Time Bonus + No Damage Bonus (`0x82223f00` + `0x82223ff8` + `0x822240f0` + save `+0x4bc8` + `+0x4bc4`) = the Results Total; online: own status to the session record (`0x82402090(session, own id, score, ended flag)`); signed in `+0x1c` = `0x824420f0()`; upload state `+8`: **9 (nothing)** unless stage-end kind `+0xfbc` == 2 (clear / You Win) and not a replay (`+0xfc8` == 0); online: state 4 (write at once); offline: state 0 (read first) with up to 3 boards in the read list `+0x58` (0x18 B each); clear + not a replay + not signed in: popup 16/626 type 0 and the 1.0 s hold `+0x25` | CONFIRMED |
| 0x25 upload states | `0x8241ffc0` | trial (`+0x4b50`): done at once. `+0x25` hold: timer `+0x20` += dt, done at **1.0 s** (`0x82102fdc`). 0 start `0x8243f1a8`; 1 wait `0x8243f248`, when `0x8243f0a0()+0x18` is set (own XUID on the banned-players list): state 9 (no upload); 2 read own ranks `0x82444318(n, list)`; 3 wait; keep the read rows (`+0x6f8` count, rows `+0x700`); 4 write the views (`0x82420590`) and start the write (object `+0x418` vt+8); 5 wait: write error -> popup **16/630 "Failed to overwrite ranking."** type 0, state 8; offline with a recorded film (`0x82476868`): every written board whose read rank (`0x82420b10`) is 1..10 gets the film: popup **16/605 "Transmitting...\nPlease wait."** type 4 (progress bar), state 6; else 9. 6 start the film upload for board i (film data `[0x8291d9c0]+0x20` or `+0x1c`, size `+0xc` + 0x6000; object `+0x770`); 7 progress = (i + part) / n x 100 into the popup; error -> popup **16/631 "Upload failed."** type 0, state 8; next board -> 6; last -> popup closed, state 9. 8 / 9: online: send own status (`0x82420c18`); done after 1000 ms in the state | CONFIRMED (flow; 2026-12-03 batch 7: `0x8243f1a8` / `0x8243f248` / `0x8243f0a0` = the banned-players list `*BLH`, leaderboards.md "Routines") |
| 0x25 views | `0x82420590`, `0x82420700` | boards: the chapter board `0x824443e0(mode, 0, hard, chapter)` + two fixed boards per play mode `+0xfb8`: solo 0x23 / 0x24, Co-op 0x45 / 0x46, Survival 0x48 / 0x49; properties: 0x20000007 score, 0x10000008 character `+0xfc1`, 0x20000002 Time Bonus `+0x4bc8` (not Survival), 0x20000009 cumulative play time in seconds for the selected character (`+0x1018 + (char + 0x91d) x 4`), solo 0x10008011 film size (rank 1..10 and a film), Co-op 0x1000000c player count; fixed boards also 0x1000000b chapter and 0x10000005 hard | CONFIRMED (including play time, 2026-12-20) |
| 0x25 status send | `0x82420c18` | status bits = done `+0x1d` (bit 0) \| session ended `0x82441fb0()` (bit 1) into the own session member entry (`0x82402090`); every **500 ms** also as net message 8 (`0x82441518(8, session +0x130, 5 B)`: score + bits) | CONFIRMED |
| 0x25 update | `0x8241f9d0` | runs the upload states; when they report done: helper `+0x1d` = 1; offline or trial: the riffle may go on. Online: waits until the session's done count `+0x12c` == player count - 1; then while the Xbox session is still running (`0x82441fb0()` false) ends it every **1.0 s** (`0x82441a38(0)`); then waits until every member entry has bit 1 set and a score (+8 >= 0); while waiting, after **more than 30 s** the host requests removal of other players with a negative result lookup (see below); ready **and texture group 1 loaded** (`0x8241a2a8(.., 1)`: every texture of the group list (`0x821deae8[group]` -> jump table `0x8241a2f8`; group 1 list `0x821d0564`, 3 entries) has no handle or a resource state 0 / 5 / 7, `0x824197a8`) -> helper `+0x24` = 0 (the riffle may turn to 0x26) | CONFIRMED (flow and removal candidates, 2026-12-20) |
| 0x25 draw | `0x8241fca8` | riffle leaves (`0x823db7a0`) + the helper's lobby popup (`0x823dcd28`) when `+0x24` | CONFIRMED |

### Ranking and timeout checks (2026-12-20)

**Play time.** PS3 `GameMenu_WaitResult::Internal::setRankingProperty` at `0x40b298` calls `SaveData::GetTotalPlayTime` (`0x77b398`). Its load is at 0x246c + 4 × ID + 8. This equals the Xbox save-block offset 4 × (ID + 0x91d) in all three branches of `0x82420700`. Character IDs start at 1, so the first counter is at +0x2478. The [save layout](../SAVE.md) and [character page](select-character.md) agree. The stage time bonus uses a separate property.

**Host timeout.** Xbox `0x8241f9d0` uses one timestamp at helper +0x2c. When elapsed time exceeds 30,000 ms the host resets it and iterates session IDs, skipping its own. It calls player slot +0x50 only when `0x82402160` returns a signed negative value and session slot +0x7c finds the player. PS3 `GameMenu_WaitResult::isReqSelected` checks the same flag and score at `0x443a5c..80` before calling `NetworkUtility::RemovePlayerFromSession` at `0x443a88`.

| Xbox lookup in the 0x28-byte records | Return | Removal candidate |
|---|---|---|
| No matching ID | 0 (r29 initialized at `0x82402178`) | No |
| Match, byte +7 bit 1 clear | −1 at `0x824021d0` | Yes |
| Match, bit 1 set | Score at +8 | Only if negative |

Godot `StageEndWait.receive` resets a separate silence timer for each report. A peer that keeps reporting without setting ENDED can therefore avoid the Godot timeout. The Xbox test still selects that peer on the next host check. Q10 documents the transport decision.

### 0x24 widget table (`0x82422420`; n 3, no static-init patch)
ids `0x821cc820`, style `0x821cc82c`, align `0x821cc838`, tracking `0x821cc844` (.rdata), xy `0x828fc154`, scale `0x828fc16c` (.data). All black.

| # | Text | Pos | Scale | Tracking |
|---|---|---|---|---|
| 0 | difficulty 16/104 "Normal" / 16/103 "Hard" (save `+0xfc4`) | (826, 492) | 1.2 | -50 |
| 1 | "Chapter N" (`0x823dc200`) | (826, 542) | 1.2 | table |
| 2 | chapter title (record `+0xc`); y + 20 with 2 lines | (826, 645) | 1.2 x 1.4 | table |

## Checklist
- [x] 1. Page and class: 0x24 = `ChapterPage` (2.0 s then the stage, scene `chapter` after Loading); 0x25 = the riffle page between the stage and Results (`StageSession._open_stage_end_page`); online wait built 2026-12-04; upload cut (DECISIONS).
- [x] 2. Layout: 0x24 pictures, map, marker and the widget table (`chapter_page.json`) built; two-line title pitch 40.13 px, CONFIRMED and built 2026-12-13 (`eff2234`).
- [x] 3. Texts and fonts: 0x24 three black widgets, "%s has left the team." box; upload notices not built (cut, DECISIONS).
- [x] 4. Cursor and input: none on either page (0x24 timer only; 0x25 popups have no buttons, type 0 / 4). Not built. **Closed 2026-12-24 (M8/06):** the page has no input.
- [x] 5. Transitions and timings: 0x24 2.0 s then the stage; member-left notice 1.5 s each; 0x25 riffle >= 0.75 s then Results, online status every 500 ms and the 30 s drop. Not built (upload only): sign-in note 1.0 s, state 8 / 9 hold.
- [x] 6. Sounds: 0x24 none; 0x25 the riffle (SE kind 6 per leaf, riffle base). Not built. **Closed 2026-12-24 (M8/06):** the riffle is the shared one; 0x24 has no sound.
- [x] 7. Data shown and source: 0x24 difficulty `+0xfc4`, chapter `+0xfc3`, chapter record title / map / marker; 0x25 score = Results Total. Not built. **Closed 2026-12-24 (M8/06):** 0x24 built (`ChapterPage`); the 0x25 score belongs to the cut upload.
- [x] 8. Actions, popups and sub-pages: 0x25 upload states and popups above not built (leaderboards / films cut, DECISIONS 2026-12-04). **Closed 2026-12-24 (M8/06):** upload states are cut (DECISIONS 2026-12-04).
- [x] 9. Online, co-op, DLC and trial variants: online wait and drop built 2026-12-04 (`StageEndWait`, `stage_end_wait_test`); trial: no upload (no trial build). The 0x25 lobby popup draw (`+0x24`) is not drawn.
- [x] 10. Glyphs and help bar: none on either page. **Closed 2026-12-24 (M8/06):** neither page has a help bar.
- [x] 11. Docs: this file, FACTS.md lines 2026-12-03, PAGE_INVENTORY 0x24 / 0x25.
- [x] 12. Render + test: `tests/ui/chapter_page_test.gd`, `tests/net/stage_end_wait_test.gd`; render `tests/tools/online_pages_render.gd` (`online_06_chapter_page.png`).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped -- INFERRED item: two-line title pitch of the 0x24 chapter page (shipped via `chapter_page.json`); nothing else guessed
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix -- agrees: 0x24 chapter page = `GameMenu_Stage` (`MenuBase` page, 8-slot as per map) and 0x25 stage-end riffle with upload = `GameMenu_WaitResult` (`BookMenu::WaitMenu`, vtable slot 8 `isReqSelected`; `Internal::sendResult` / `setRankingData` / `getEstimateRank` = the leaderboard upload); 8-slot vtable per shared-widgets map (slots 0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront; Xenon slot N = PS3 N+1); ranking-upload net details belong to M5
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why -- more from the demo: `GameMenu_WaitResult::Internal::sendResult()` 0x00442b1c, `setRankingData()` 0x00426594, `getEstimateRank` 0x0040b1b0 and `RankingUtility::GetEstimateRank` give the PS3 upload / rank-estimate structure; `GameMenu_WaitStage` = the Loading riffle
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason -- title pitch settled later from the Xenon routine (2026-12-13, routine table above); estimate-rank formula could be read from `RankingUtility::GetEstimateRank` via Ghidra (not run)

## Fix list (for Sonnet)
- **MN-online-results-extras-1 (0x24 page):** after Loading (solo and online) show the chapter page for **2.0 s**, then close the book and start the stage: book pictures map2_l (464, 144) / map2_r (1168, 144), the chapter map at (1264, 400) and the boss marker at (1264 + marker x, 400 + marker y), the same draw code as Select a Chapter (reuse its map / boss_icon parts); widgets from the table above (difficulty, "Chapter N", title +20 px y with 2 lines), black. Test: page shows 2.0 s, texts and positions, then the stage request.
- **MN-online-results-extras-2 (0x24 member left):** online, when a member leaves during the page: the notice box at (1216, 808) with "%s has left the team." (gamertag) for 1.5 s (`0x823de260` / `0x823de2e8`, as the lobby notice). Test: a leave event shows it for 1.5 s.
- **MN-online-results-extras-3 (0x25 page):** at the stage end open page 0x25 (riffle, SE kind 6 per leaf) and riffle into Results 0x26 instead of jumping; offline it goes on as soon as the riffle base allows (no upload, DECISIONS). Test: stage end -> 0x25 -> 0x26.
- **MN-online-results-extras-4 (0x25 online wait):** online, each peer sends {score = Results Total, done bit, ended bit} every 500 ms; the page turns to Results only when every member has sent done and ended; after 30 s a peer that never reported is dropped. Our transport is WebRTC (M5/33): no Xbox session end, so the "ended" bit = our own end-of-stage message; the drop = our peer kick. See Q10.
- **MN-online-results-extras-1..3 built 2026-12-03** (`ChapterPage`, scene `chapter`, `StageSession._open_stage_end_page`). **-4 built 2026-12-04** (`net/stage_end_wait.gd`): STAGE_END = [slot, score, done / ended bits] every 500 ms and at once on a change (reliable, the host relays); ended = every other member is done; Results when every member still in the session has sent a score and ended; the host drops a member silent for 30 s with the peer kick; a lost connection ends the wait, and the network error pages open as on Results. Ours differs: the exe starts its 30 s only while waiting for the ended bits and drops members without a score; we count each member's own silence (V). `NetSession.PROTOCOL` 2.
- **MN-online-results-extras-5 (0x25 popups):** not built: leaderboards / films stay cut (Q9, DECISIONS 2026-12-04), so popups 16/626, 16/605, 16/630, 16/631 never show.

## Questions (answered 2026-12-04)
- **Q9 (leaderboards / films):** Answered 2026-12-04: Xbox LIVE service, not built; 0x25 keeps the riffle and the online wait, the 4 upload notices are never shown (DECISIONS).
- **Q10 (online stage-end sync):** Answered 2026-12-04: every peer sends its stage-end status, 30 s then drop; our end-of-stage message stands in for the Xbox "ended" bit (DECISIONS; built).

## Unread
- ~~The riffle base gate `0x8241a2a8`~~ read 2026-12-03 (batch 7, listing): it is the "texture group loaded" test, see the 0x25 update row.
- ~~`0x8243f1a8` / `0x8243f248` / `0x8243f0a0`~~ read 2026-12-03 (batch 7): banned-players list, leaderboards.md.
