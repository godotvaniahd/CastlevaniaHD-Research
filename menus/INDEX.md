# Menu screens: checklist index
One doc per screen, each with the 12-step Menu checklist (METHOD.md "Menu checklist"). Page ids come from the exe page factory 0x82417e48 ([PAGE_INVENTORY.md](PAGE_INVENTORY.md)). Ticked = steps read from the exe and reproduced; the partial count is in the brackets. Priority: 1 = needed to play, 2 = Grimoire compendiums, 3 = online / save notices / ending, 4 = leaderboards / replays, 5 = Options (last, V 2026-10-26). Dashboard: `docs/checklists.html` group "Menus". Open work: roadmap/M3/14-Menu-RE.md.

Shared pieces used by many pages (book page flip and riffle, frame hint, markers, scroll bar, number picker, page pictures): [shared-widgets.md](shared-widgets.md).

| Screen | Page ids | Ticked | Priority |
|---|---|---|---|
| [Title flow (logos, PRESS START)](title-flow.md) | none (separate class) | 8/12 (+4 partial; RE pass 1 + Sonnet build 2026-11-22, MN-title-flow-2..7 built, -1 deferred by V) | 1 |
| [Main menu](main-menu.md) | 0x27 | 10/12 (+2 partial; RE pass 1 + Sonnet build 2026-11-22, MN-main-menu-1..6 built) | 1 |
| [Solo lobby (Single Player)](solo-lobby.md) | 0x28 | 8/12 (+4 partial; RE pass 1 + Sonnet build 2026-11-22, MN-solo-lobby-1..5 built) | 1 |
| [Select Character (+ biography)](select-character.md) | 0x1e, 0x1f | 10/12 (+2 partial; RE pass 1 + Sonnet build 2026-11-22, MN-select-character-1..6 built) | 1 |
| [Select a Chapter](select-chapter.md) | 0x20, 0x21 | 8/12 (+4 partial; RE pass 1 + Sonnet build 2026-11-22, MN-select-chapter-1..4 built) | 1 |
| [Loading page](loading.md) | 0x22, 0x23 (0x23 = replay start) | 9/12 (+3 partial; RE pass 1 + Sonnet build 2026-11-22, MN-loading-1..3 built) | 1 |
| [Pause menu + phrase wheel](pause.md) | none (separate classes 0x825ab0b0, wheel per player) | 7/12 (+5 partial; RE pass 1 + Sonnet build 2026-11-22, MN-pause-1..5 built except the Help & Options page) | 1 |
| [Game Over / Failed splash (stage end)](game-over.md) | none (splash class 0x825a2a60) | 10/12 (+2 partial; built 2026-11-22: MN-game-over-1..5, `result_splash_test`) | 1 |
| [Grimoire top (Main Menu page)](grimoire-top.md) | 0x11 (default case of the factory) | 8/12 (+4 partial; RE pass 1 + Sonnet build 2026-11-27, MN-grimoire-top-1..5 built; open: page flip, save box, online lobby return) | 1 |
| [Offensive Gear, Defensive Gear, equipment list](equipment-pages.md) | 0x12, 0x13, 0x18 | 3/12 (+9 partial; RE pass 1 + Sonnet build 2026-11-27, all built incl. MN-equipment-pages-2; open: Item picker, Bare Knuckles, tracking, marker art) | 1 |
| [Martial Arts ("Your Equipment")](martial-arts.md) | 0x14 | 10/12 (+2 partial; RE pass 1 + Sonnet build 2026-11-27, MN-martial-arts-1..5 built, `martial_arts_page_test`) | 1 |
| [Shop (top, Buy, Sell)](shop.md) | 0x3b, 0x3c, 0x3d | 4/12 (+8 partial; RE pass 1 + Sonnet build 2026-11-22, MN-shop-1..8 built, `shop_test`; MN-shop-9 built) | 1 |
| [Results](results.md) | 0x26 | 7/12 (+5 partial; built 2026-11-22: MN-results-1..6, `results_page_test`; MN-results-7 built 2026-11-27 (solo art, glyph 32 px)) | 1 |
| [Monster Compendium (list, entry, picture)](monster-compendium.md) | 0x19, 0x1a, 0x1b, 0x1c | 0/12 (+1 partial) | 2 |
| [Item Compendium](item-compendium.md) | 0x1d | 0/12 (+1 partial) | 2 |
| [Between-stage wait, leaderboard upload](online-results-extras.md) | 0x24, 0x25 | 0/12 | 3 |
| [Ending / staff roll (after chapter 6 clear)](ending.md) | 0x3e, 0x3f | 0/12 | 3 |
| [Saving popup, system message box, storage notice](save-popups-notices.md) | 0x2a, 0x29 (generic base, unread); popup classes: system message box 0x822290b8, lobby popup 0x823ddba0 | 0/12 | 3 |
| [Network error page](network-error.md) | 0x2b, 0x2c | 0/12 | 3 |
| [Online Play and Match Setup](online-play.md) | 0x2, 0x3 | 0/12 (+3 partial) | 3 |
| [Custom Match and Create a Team](custom-match-create-team.md) | 0x6, 0x7 | 0/12 (+3 partial) | 3 |
| [Team search and Select a Team](team-search-select.md) | 0x4, 0x5, 0x8, 0x9, 0xa, 0xb | 0/12 | 3 |
| [Multiplayer lobby (host / client waiting + Preparations)](multiplayer-lobby.md) | 0xc, 0xd, 0xe, 0xf, 0x10 | 0/12 (+3 partial) | 3 |
| [Leaderboards (mode, filter, table)](leaderboards.md) | 0x30, 0x31, 0x32, 0x33 | 0/12 | 4 |
| [Replays (My Saved Films)](replays.md) | 0x2d, 0x2e, 0x2f | 0/12 | 4 |
| [Help & Options](help-options.md) | 0x34 | 12/12 (Opus read + build 2026-11-28) | 5 |
| [How to Play (topic list + text pages)](how-to-play.md) | 0x35, 0x36 | 12/12 (Opus read + build 2026-11-28) | 5 |
| [Controls ("Current Button Settings")](controls.md) | 0x37 | 12/12 (Opus read + build 2026-11-28) | 5 |
| [Settings list](settings-list.md) | 0x38 | 12/12 (Opus read + build 2026-11-28; Window / Screen pages open, M3/08) | 5 |
| [Sound Settings (+ Music Settings)](sound-settings.md) | 0x15 | 10/12 (Opus read + Sonnet build 2026-11-29 incl. the jukebox MN-sound-settings-1..7; open: the leave music call, Play All SFX game effect) | 5 |
| [Window Settings](window-settings.md) | 0x16 | 12/12 (Opus read + Sonnet build 2026-11-29, MN-window-settings-1..7; not seen in play) | 5 |
| [Controller Settings](controller-settings.md) | 0x17 | 0/12 | 5 |
| [Screen Settings + save prompts](screen-settings.md) | 0x39 | 12/12 (Opus read + Sonnet build 2026-11-29, MN-screen-settings-1..4; the save prompts are the built save message; not seen in play) | 5 |
| [Camera Settings](camera-settings.md) | 0x3a | 11/12 (Opus read + Sonnet build 2026-11-29, MN-camera-settings-1..5; A / B cells INFERRED) | 5 |
