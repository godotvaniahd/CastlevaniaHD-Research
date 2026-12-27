# Menu page inventory from the exe

Source: menus session 2026-11-22 (copied from the side-session note unchanged below this line; tags CONFIRMED / INFERRED / unread as in the note). Feeds the per-screen docs in this folder ([INDEX.md](INDEX.md)).

Nothing was committed and nothing in the repo was changed. This note is the only output. Next session: turn it into docs/menus/*.md + the METHOD.md "Menu checklist" + the dashboard group (brief Part 1).

## Method (reusable)
- Page factory `0x82417e48(owner, page id, dir, flag)`: `switch(page id)` builds each page (alloc 0xa0..0x39c), and the default case is `0x823ed5a8` = Grimoire (0x11).
- Text widgets: `0x823dc188(buf, 0x100, text id)`; text id = cat << 16 | index into `assets/json/text_en.json` (`categories[cat].first + index`). Table blocks per page in .rdata (e.g. solo lobby `0x821ca998` ids, `0x821ca9f0` font style, `0x828fdbf8` x / y, `0x821caa48` colour, `0x821caa90` tracking).
- PE memory image: `_scratch/rebuild/default.pe` (address - 0x82000000 = file offset).
- Scripts (scratchpad, may be cleared): split re/xe_decompiled.c into funcs.json, walk the call tree from ctor + vtable to depth 2 in 0x823d0000..0x82445000, collect 823dc188 text ids (DAT_ tables dumped from the PE) -> strings. Easy to redo: about 40 lines of node.

## Page id -> class -> identity (CONFIRMED from texts, unless marked)
| id | ctor / vtable / init | screen |
|---|---|---|
| 2 | 0x82409320 | Online Play: Co-op Mode / Survival Mode / Xbox LIVE Party |
| 3 | 0x8240cc50 | Match Setup: Quick Match / Custom Match / Create a Team |
| 4, 5, 8 | 0x8240f2a8, vt 0x821e86cc | riffle pages (CONFIRMED 2026-12-03, team-search-select.md): 4 = join an accepted invite / party session, 5 = Quick Match search, 8 = Custom Match search; lobby popup "Searching for teams..." / "Unable to find any teams." |
| 6 | 0x82404480 | Custom Match: Country / Difficulty / Chapter / Begin Search ("Any") |
| 7 | 0x824031d8 | Create a Team: Player Max / Private Slots / Country / Difficulty / Chapter / Create Team |
| 9 | vt 0x821e8678, 0x8240d7b8, 0x8240d890 | Select a Team ("Join this team?") |
| 0xa | 0x8240f2a8, vt 0x821e86e8 (0x82410978..) | join the team picked on page 9 (CONFIRMED 2026-12-03, team-search-select.md): riffle page, no widgets, reason popup on error; -> 0xf joined / 3 |
| 0xb | 0x8240f870 | create the team (CONFIRMED 2026-12-03, team-search-select.md): riffle page, no text (16/59 "Creating your team..." has no code reference), lobby cards slide in, -> 0xe |
| 0xc | vt 0x821e85ec, 0x82407260, 0x824073a0 | host Preparations (CONFIRMED 2026-12-03 batch 7, multiplayer-lobby.md): Preparations / Ready / Start the Game / Disband; X Search for more members -> 0xe backward |
| 0xd | vt 0x821e85d0, 0x824057e0, 0x82405928 | client Preparations (CONFIRMED 2026-12-03 batch 7): Preparations / Ready / Redo Preparations / Leave This Team, Request a Chapter, "Seeking additional members…" blinking 0.5 s |
| 0xe | 0x8240b2a0, vt 0x821e8640 | host waiting (CONFIRMED 2026-12-03 batch 7): Looking for members... / Invite to Team / Finalize Team / Disband |
| 0xf | 0x82409dd0, vt 0x821e8624 | client waiting (CONFIRMED 2026-12-03 batch 7): Invite to Team / Leave This Team; follows the host to 0xd on Finalize |
| 0x10 | vt 0x821e8704 (0x82410ec8), search base `0x8240f2a8` | leave page (CONFIRMED 2026-12-03, network-error.md): backward riffle, >= 0.56 s, clears the session error; from 0x2a -> menu music stop 0.25 s -> page 1 (title), else -> main menu 0x27 |
| 0x11 | 0x823ed5a8 (default case) | Grimoire top (Gold, Kills, Damage Dealt, Play Time, Time Left, 10 rows, stat block, Status, HP / MP) |
| 0x12 | 0x823f3010 | Offensive Gear |
| 0x13 | 0x823e5260 | Defensive Gear |
| 0x14 | 0x823ec468 | Martial Arts ("Your Equipment") |
| 0x15 | vt 0x821e848c, 0x823ef7f0, 0x823ef8f0 | Sound Settings (Music / SFX / Voices / Play All SFX / Music Settings: Stage Music, Boss Music 1 / 2) |
| 0x16 | 0x823f4c50 | Window Settings |
| 0x17 | 0x823e6af8, vt 0x821e83b8 | Controller Settings (CONFIRMED 2026-12-03 batch 7, controller-settings.md) |
| 0x18 | vt 0x821e83e8, 0x823e7fc8, 0x823e8100 | equipment list ("Select from the list.") |
| 0x19 | 0x823f93d8 | Monster Compendium list |
| 0x1a | 0x823f7340 | Monster Compendium entry (No., Score, Kills, Soul, Items) |
| 0x1b, 0x1c | 0x823fa5a8 | riffle pages of the Monster Compendium (CONFIRMED 2026-12-03, monster-compendium.md): 0x1c = forward list -> entry 0x1a, 0x1b = back entry -> list 0x19 (`+0x3dc`); a copy of the generic riffle that draws blank vine pages; no texts. The old "picture view" guess was wrong |
| 0x1d | 0x823fadf0, 0x823fb078 | Item Compendium (default = record order; Sort chooser: Alphabetical / By Strength / By Value / weapon types / By Type; item-compendium.md) |
| 0x1e | vt 0x821e8750, 0x824115a8, 0x82411668 | Select Character (Kills, Play Time, Y Next) |
| 0x1f | 0x824137a0 | character biography (CONFIRMED 2026-11-22, select-character.md: Y Next from 0x1e; B back) |
| 0x20 | vt 0x821e8798, 0x824142b0, 0x82414380 | Select a Chapter (Difficulty, High Score, Best Time) |
| 0x21 | 0x824163f8 | chapter map confirm page (CONFIRMED 2026-11-22, select-chapter.md: A confirm, B back to 0x20; caller unread) |
| 0x22, 0x23 | 0x82422a10 | Loading page; 0x23 = replay start (CONFIRMED 2026-11-22, loading.md); base = riffle page `0x823db4c0` with next page 0x24 |
| 0x24 | 0x82421e78, vt 0x821e8ec8 | chapter page after Loading (CONFIRMED 2026-12-03, online-results-extras.md): map2_l / map2_r, chapter map + boss marker as Select a Chapter, Normal / Hard, "Chapter N", title; leaves after 2.0 s (book closes, stage starts); online "%s has left the team." 1.5 s |
| 0x25 | 0x8241f778, vt 0x821e8ea8 | stage-end riffle into Results 0x26 (CONFIRMED 2026-12-03, online-results-extras.md): on a clear writes 3 LIVE leaderboards and uploads the film for top-10 ranks ("You must sign in to Xbox LIVE to count...", "Transmitting...", "Failed to overwrite ranking.", "Upload failed."); online waits for every member's status, drops silent players after 30 s |
| 0x26 | vt 0x821e8e8c, 0x8241e538, 0x8241ef18 | Results (Kill / Gold / Item Score, Time Bonus, No Damage Bonus, Total, Clear Time, Team Ranking, Next, Save Film) |
| 0x27 | 0x8243d938 | main menu (hints incl. trial "Unlock Full Game") |
| 0x28 | vt 0x821e914c, 0x8243d358 widgets | solo lobby (Single Player); cursor start from the previous page: 0x11 -> row 2, 0x20..0x21 -> 1, 0x3b -> 3, else 0; cards `0x82401300(1)` |
| 0x29 | riffle `0x823db4c0(page, 0x2a)` | riffle in front of the sign-in / storage notice 0x2a (CONFIRMED 2026-12-03, save-popups-notices.md); requested by `0x82417900(book, 0)` |
| 0x2a | 0x8241dd60, vt 0x821e8e6c | sign-in changed (16/395) / DLC storage removed (16/393) notice: lobby popup type 1, OK -> page 0x10 -> title (console only) |
| 0x2b | riffle `0x823db4c0(page, 0x2c)` | riffle in front of the network error notice (requested by `0x82417900(book, 1)`) |
| 0x2c | vt 0x821e8e50, 0x8241dac0 | network error notice: lobby popup type 1 with the reason (`0x82442670` table, network-error.md), OK -> page 0x10 -> main menu |
| 0x2d, 0x2e, 0x2f | 0x82432310(0 / 1 / 2), vt 0x821e90b8 | Replays (CONFIRMED 2026-12-03 batch 7, replays.md): 0x2d My Saved Films (tabs My / Download Saved Films; play, delete), 0x2e save the own film (Results X), 0x2f save a downloaded film (leaderboard Get Film) |
| 0x30 | vt 0x821e9000, 0x8242cdb0, 0x8242ce88 | Leaderboards mode pick (Single Player / Co-op / Survival) (CONFIRMED 2026-12-03 batch 7, leaderboards.md) |
| 0x31 | vt 0x821e901c, 0x8242da68, 0x8242dbb8 | Leaderboards filter (By Chapter Normal / Hard + chapter list, This Month / This Week) (CONFIRMED 2026-12-03 batch 7) |
| 0x32 | 0x8242efc0, vt 0x821e9038 | Leaderboards Survival filter (Overall / This Month / This Week) (CONFIRMED 2026-12-03 batch 7) |
| 0x33 | 0x824297d0, vt 0x821e8fe4 | Leaderboard table (Gamertag, Character Used, Score; views Friends / My Score / Overall; Get Film -> 0x2f, Gamer Card) (CONFIRMED 2026-12-03 batch 7) |
| 0x34 | 0x82426c78 | Help & Options (How to Play / Controls / Settings / Monster / Item Compendium) |
| 0x35 | 0x82423868 | How to Play topic list |
| 0x36 | 0x82422d00 | How to Play text pages (all 13 topics' texts are in cat 16, 0x1000a9..0x100146) |
| 0x37 | vt 0x821e8f68, text builder 0x824269c0 | [Controls book page](controls.md#controls-book-page-0x37). Help & Options row 1 opens the separate overlay |
| 0x38 | 0x82428b20 | Settings list (5 settings pages) |
| 0x39 | 0x82427bd8 | Screen Settings (Member Windows); the save prompts (Create save data now? / Overwrite data? / no space / no device) are the save message `0x823dbcc0`, not this page (screen-settings.md) |
| 0x3a | 0x824244f0 | Camera Settings (transition time, zoom slots) |
| 0x3b | vt 0x821e9114, 0x82436990, 0x82436a88 | Shop top (Buy / Sell / Exit Shop, Gold, Catalog) |
| 0x3c | 0x82438580 init, 0x824326f0 | Shop Buy list (Stock:, Cost) |
| 0x3d | vt 0x821e9130, 0x824386e8 | Shop Sell list |
| 0x3e | vt 0x821e8e30, riffle + state object 0x8241d208 / 0x8241d310 | staff roll start / end (CONFIRMED 2026-12-03, ending.md): loads the credit list, starts BGM_007; at the end fades out to the title or the solo lobby |
| 0x3f | 0x8241c560, vt 0x821e8e14 | one staff roll entry per spread (picture, role, names), 239 s / count each, Start skips (CONFIRMED 2026-12-03, ending.md) |

Not pages (separate classes): title logo `0x8247ddb8`, PRESS START `0x824802f8`, scene switcher `0x8247f3d8` / factory `0x8247f528`, pause `0x825ab0b0`, phrase wheel, stage-end splash, Saving popup, the system message box `0x822290b8`, lobby popup `0x823ddba0`, player cards `0x823fffe0`. Storage Device, Achievements and Download Content open Xbox system UI (MENU_REFERENCE), no page of their own.

## Unread page ids to settle next
Settled 2026-12-03 batch 7: 0x2d..0x2f (replays.md). Settled 2026-12-03: 0xa / 0xb (join / create, batch 6), 0x24 / 0x25 (chapter page, stage-end upload, batch 6), 0x10 (leave page), 0x29 / 0x2b (riffles), 0x3e / 0x3f (staff roll).

## Drawing, timing and sounds compared page by page (2026-12-27)
Raw code of all 772 routines `0x823d8000..0x8242a000` (and `0x8242a000..0x82470000`, `0x82592000..0x825b0000`):
- **Drawing**: every routine that draws is named in our code or in a page doc, except helpers of built widgets (`0x823dec10` / `0x823def00` number picker, `0x823fed60` lobby icons), the unreachable page 0x21 (`0x824169e0`) and the trial version's sales screen (`0x825aeee0`, `livesell1.dds`). Offline pages: read. Online ones (leaderboards `0x8242b360` / `0x8242b600`, lobby grid `0x823ffbf0`) are M5.
- **Positions and times**: every float constant of these routines is in our page file (at 2/3 scale) or in the page doc; nothing left over.
- **Sounds**: the 69 routines that call the shared sound function `0x823dc270(kind)` play the same kinds as ours, page by page. Table (`0x823dc294`): 0 = 0xd8, 1 = 0x202, 2 = 0xd9, 3 = 0xdc, 4 = 0xde (and kind 1), 5 = 0xdd, 6 = 0xdf, 7 = 0xe0, 8 = 0xde, 9 = 0xdb. Item compendium: kind 2 when the tab changed, else 1 (`0x823fb934`).
No change in play. Not covered by this: pictures as they come out on the screen (Xenia captures, V) and other languages.
