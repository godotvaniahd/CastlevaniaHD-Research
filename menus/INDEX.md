# Menu screens: checklist index
One doc per screen, each with the 12-step Menu checklist (METHOD.md "Menu checklist"). Page ids come from the exe page factory 0x82417e48 ([PAGE_INVENTORY.md](PAGE_INVENTORY.md)). Ticked = steps read from the exe and reproduced; the partial count is in the brackets. Priority: 1 = needed to play, 2 = Grimoire compendiums, 3 = online / save notices / ending, 4 = leaderboards / replays, 5 = Options (last, V 2026-10-26). Dashboard: `docs/checklists.html` group "Menus". Open work: roadmap/M3/14-Menu-RE.md.

Shared pieces used by many pages (book page flip and riffle, frame hint, markers, scroll bar, number picker, page pictures, menu music, default page pictures, widget tables as data): [shared-widgets.md](shared-widgets.md).

| Screen | Page ids | Ticked | Priority |
|---|---|---|---|
| [Title flow (logos, PRESS START)](title-flow.md) | none (separate class) | 7/12 (+5 partial; RE pass 1 + Sonnet build 2026-11-22, MN-title-flow-2..7 built, -1 deferred by V) | 1 |
| [Main menu](main-menu.md) | 0x27 | 11/12 (+1 partial; RE pass 1 + Sonnet build 2026-11-22, MN-main-menu-1..6 built; layout from the exe widget table 2026-12-04) | 1 |
| [Solo lobby (Single Player)](solo-lobby.md) | 0x28 | 9/12 (+3 partial; RE pass 1 + Sonnet build 2026-11-22, MN-solo-lobby-1..6 built; layout from the exe widget table 2026-12-04) | 1 |
| [Select Character (+ biography)](select-character.md) | 0x1e, 0x1f | 11/12 (+1 partial; RE pass 1 + Sonnet build 2026-11-22, MN-select-character-1..8 built; layout from the exe widget table 2026-12-04) | 1 |
| [Select a Chapter](select-chapter.md) | 0x20, 0x21 | 10/12 (+2 partial; RE pass 1 + Sonnet build 2026-11-22, MN-select-chapter-1..6 built; layout from the exe widget table 2026-12-04) | 1 |
| [Loading page](loading.md) | 0x22, 0x23 (0x23 = replay start) | 9/12 (+3 partial; RE pass 1 + Sonnet build 2026-11-22, MN-loading-1..3 built) | 1 |
| [Pause menu + phrase wheel](pause.md) | none (separate classes 0x825ab0b0, wheel per player) | 6/12 (+6 partial; RE pass 1 + Sonnet build 2026-11-22, MN-pause-1..5 built except the Help & Options page) | 1 |
| [Game Over / Failed splash (stage end)](game-over.md) | none (splash class 0x825a2a60) | 10/12 (+2 partial; built 2026-11-22: MN-game-over-1..5, `result_splash_test`) | 1 |
| [Grimoire top (Main Menu page)](grimoire-top.md) | 0x11 (default case of the factory) | 9/12 (+3 partial; RE pass 1 + Sonnet build 2026-11-27, MN-grimoire-top-1..5 built; online lobby return 2026-12-04; open: page flip, save box; layout from the exe widget table 2026-12-04) | 1 |
| [Offensive Gear, Defensive Gear, equipment list](equipment-pages.md) | 0x12, 0x13, 0x18 | 3/12 (+9 partial; RE pass 1 + Sonnet build 2026-11-27, all built incl. MN-equipment-pages-2; picker, Bare Knuckles, markers, header strip, pen reset built; tracking built 2026-12-03, MN-equipment-pages-9) | 1 |
| [Martial Arts ("Your Equipment")](martial-arts.md) | 0x14 | 10/12 (+2 partial; RE pass 1 + Sonnet build 2026-11-27, MN-martial-arts-1..5 built, `martial_arts_page_test`; layout from the exe widget table 2026-12-04) | 1 |
| [Shop (top, Buy, Sell)](shop.md) | 0x3b, 0x3c, 0x3d | 6/12 (+6 partial; RE pass 1 + Sonnet build 2026-11-22, MN-shop-1..8 built, `shop_test`; MN-shop-9 built; online exit 2026-12-04) | 1 |
| [Results](results.md) | 0x26 | 7/12 (+5 partial; built 2026-11-22: MN-results-1..6, `results_page_test`; MN-results-7 built 2026-11-27 (solo art, glyph 32 px); layout from the exe widget table 2026-12-04) | 1 |
| [Monster Compendium (list, entry spread, riffles)](monster-compendium.md) | 0x19, 0x1a, 0x1b, 0x1c | 12/12 (list / spread / riffle built 2026-12-03 from the exe table data, MN-monster-compendium-1..6; vine mirroring, soul colour, DLC text bank read 2026-12-04; DLC rows built 2026-12-04, MN-monster-compendium-7) | 2 |
| [Item Compendium](item-compendium.md) | 0x1d | 12/12 (built 2026-12-03 from the exe table data, MN-item-compendium-1..5; soul stat-block trigger and sort modes checked 2026-12-04) | 2 |
| [Chapter page after Loading, stage-end upload / wait](online-results-extras.md) | 0x24, 0x25 | 7/12 (+5 partial; built 2026-12-03, online stage-end wait 2026-12-04; upload cut (DECISIONS); not seen in play) | 3 |
| [Ending / staff roll (after chapter 6 clear)](ending.md) | 0x3e, 0x3f | 11/12 (+1 partial; staff roll built 2026-12-03, MN-ending-1..6: `CreditList`, `CreditPage`, `EndingRoll`, BGM_007; text-block centring verified 2026-12-20) | 3 |
| [Saving popup, system message box, storage notice](save-popups-notices.md) | 0x29 (riffle), 0x2a; popup classes: system message box 0x822290b8, lobby popup 0x823ddba0 | 10/12 (+2 partial; save message + lobby popup built 2026-11-28, system box and 0x29 / 0x2a read 2026-12-03 (console only), MN-save-popups-notices-2 done 2026-12-03) | 3 |
| [Network error page](network-error.md) | 0x2b (riffle), 0x2c | 12/12 (built 2026-12-03, MN-network-error-1..3: `NetworkNotice`, exe reason table) | 3 |
| [Online Play and Match Setup](online-play.md) | 0x2, 0x3 | 10/12 (+2 partial: Party row and rich presence not built, Q1 / Q2 answered; built 2026-12-03 batch 6 build, not seen in play) | 3 |
| [Custom Match and Create a Team](custom-match-create-team.md) | 0x6, 0x7 | 11/12 (+1 partial: Private Slots and Country hidden, Q3 / Q4 answered; built 2026-12-03 batch 6 build, not seen in play) | 3 |
| [Team search and Select a Team](team-search-select.md) | 0x4, 0x5, 0x8, 0x9, 0xa, 0xb | 8/12 (+4 partial: flag / bars Q8, refused join Q7, invite page Q5; Quick Match Q6 settled; built 2026-12-03, not seen in play) | 3 |
| [Multiplayer lobby (host / client waiting + Preparations)](multiplayer-lobby.md) | 0xc, 0xd, 0xe, 0xf, 0x10 | 9/12 (+3 partial; Opus read + Sonnet build 2026-12-03 batch 7, MN-multiplayer-lobby-1..7 and -9 built; open: -8 right page of the waiting pages, Q11 for V; Q12 / Q13 not built) | 3 |
| [Leaderboards (mode, filter, table)](leaderboards.md) | 0x30, 0x31, 0x32, 0x33 | 2/12 (+9 partial; Opus read 2026-12-03 batch 7, MN-leaderboards-1..3; cut in our build, DECISIONS, Q14 answered) | 4 |
| [Replays (My Saved Films)](replays.md) | 0x2d, 0x2e, 0x2f | 2/12 (+9 partial; Opus read 2026-12-03 batch 7, MN-replays-1..2; cut in our build, DECISIONS, Q16 answered) | 4 |
| [Help & Options](help-options.md) | 0x34 | 12/12 (Opus read + build 2026-11-28; exe table as data 2026-12-04, MN-help-options-1) | 5 |
| [How to Play (topic list + text pages)](how-to-play.md) | 0x35, 0x36 | 12/12 (Opus read + build 2026-11-28) | 5 |
| [Controls ("Current Button Settings")](controls.md) | 0x37 | 12/12 (Opus read + build 2026-11-28) | 5 |
| [Settings list](settings-list.md) | 0x38 | 12/12 (Opus read + build 2026-11-28; Window / Screen pages open, M3/08) | 5 |
| [Sound Settings (+ Music Settings)](sound-settings.md) | 0x15 | 11/12 (+1 partial; Opus read + Sonnet build 2026-11-29 incl. the jukebox MN-sound-settings-1..7; leave re-apply built 2026-12-03, MN-sound-settings-8; exe table as data 2026-12-04, MN-sound-settings-9) | 5 |
| [Window Settings](window-settings.md) | 0x16 | 12/12 (Opus read + Sonnet build 2026-11-29, MN-window-settings-1..7; 2026-12-04 table read built: table as data, title scale 1.5, MN-window-settings-8; game window / action prompt / speech bubble built 2026-12-04, MN-window-settings-9, -10, -11 partial; not seen in play) | 5 |
| [Controller Settings](controller-settings.md) | 0x17 | 12/12 (Keyboard Settings row place Q17 built 2026-12-04, test rumble = right motor 1.0 / 0.25 s built 2026-12-04, MN-controller-settings-9; built 2026-12-03, not seen in play) | 5 |
| [Screen Settings + save prompts](screen-settings.md) | 0x39 | 12/12 (Opus read + Sonnet build 2026-11-29, MN-screen-settings-1..4; the save prompts are the built save message; not seen in play) | 5 |
| [Camera Settings](camera-settings.md) | 0x3a | 12/12 (Opus read + Sonnet build 2026-11-29, MN-camera-settings-1..5; A / B cells verified 2026-12-13) | 5 |
