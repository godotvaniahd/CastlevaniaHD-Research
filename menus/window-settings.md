# Window Settings
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Opus RE pass 1: 2026-11-29 (ctor, layout tables, input, value / bar / preview draw, pen, hint, and the game's window class that uses the colours); everything on the page is read; fix list MN-window-settings-1..7 below. **Built** (Sonnet build 2026-11-29 (godot `f12fd77`); tests + renders, not seen in play).

| Field | Value |
|---|---|
| Page id(s) | 0x16 |
| Ctor / vtable (exe) | ctor `0x823f4c50` (page data 0x1e4 B at page +0x9c), vtable `0x821e84e4`: dtor `0x823f4e58` / `0x823f4eb0` (frees `0x823f4fa0`), input vt+0xc `0x823f5108`, update vt+0x10 `0x823f5988`, draw vt+0x14 `0x823f5b00`, draw 2 vt+0x18 `0x823f4f30` (frame hint + save message popup) |
| Godot today | `ui/menus/window_settings.gd` (`WindowSettings`), from the Settings list and the Grimoire; `ActionPrompt` (selection words, re-read on each show) and `PhraseBubble` (display words) take the colours; `MenuPopup` uses the display colours; the 50 ms edit repeat is `MenuInput.rate_override` |
| Test | `tests/ui/window_settings_test.gd`; render `tests/tools/window_settings_render.gd` (compared with `menus_window_01.jpg`) |
| M3 task file | M3/08 |
| Built from guesswork | bar track / head sprites as Sound Settings (INFERRED there); the game windows' shapes stay by eye (M3/14 window assembly line) |

## Checklist
- [x] 1. Page and class: read (table above, Routines below); built 2026-11-29
- [x] 2. Layout: widget table, page pictures `p_ui_equip0` 153 / 154, 14 bars, 14 marker pairs, two preview windows from `p_ui_win0`, pen, A / B cells read (MN-window-settings-1, -2); built 2026-11-29
- [x] 3. Texts and fonts: ids below (mlscv title / hint / OK / Back, arrab rows); built 2026-11-29
- [x] 4. Cursor and input: 17-row cursor in two columns, colour edit with the 50 ms repeat, Defaults per column, Done / B (MN-window-settings-3); built 2026-11-29
- [x] 5. Transitions and timings: marker pulse 0.5 s, pen check, leave through the save message; built 2026-11-29
- [x] 6. Sounds: kinds 1 move, 2 value change, 4 A, 0 B, 6 leave; built 2026-11-29
- [x] 7. Data shown and source: the four colour words B+0x0c..0x18 (SAVE.md), values 0..100 = byte x 100 / 255, written back with a ceil table (MN-window-settings-4); built 2026-11-29
- [x] 8. Actions, popups and sub-pages: Defaults per column (written to the options at once), the save message on leaving when a word changed; no sub-page; built 2026-11-29
- [x] 9. Online, co-op, DLC and trial variants: no branch on the page; opened from the Settings list 0x38 (main menu and pause) and the Grimoire settings row, as the other settings pages; how the colours reach the game's windows read (MN-window-settings-6); built 2026-11-29
- [x] 10. Glyphs and help bar: frame hint per row, OK / Back legend with A / B cells read; built 2026-11-29
- [x] 11. Docs: this file (2026-11-29), FACTS lines, SAVE.md 0x0c line
- [x] 12. Render + test: `window_settings_test` (2026-11-29, OK), render looked at against `menus_window_01.jpg` (pictures 153 / 154 drawn at their OPD origin (16, 128) / (48, 128))

## Fix list
Sonnet builds these from this doc alone. Positions are 1080p (the tables are absolute 1080p values; the exe multiplies by 2/3 into its 720p widget space; Godot draws 1080p x 2/3 as the other pages). CONFIRMED unless tagged.
- [x] **MN-window-settings-1 (layout):** new page `WindowSettings` (same frame as `SoundSettings` / `CameraSettings`: book page, frame hint, legend). Pictures: `p_ui_equip0` frame 153 at (464, 144) and frame 154 at (1168, 144), draw order 1.2 (`0x823dae00` f1 is the order, not a scale), as Sound Settings draws its frames 155 / 156. Widgets (`0x823f5d78`: ids `0x821d2120`, style `0x821d2248` (0 mlscv, 1 arrab), align `0x821d2370` (0 left, 1 centre, 2 right), tracking `0x821d2498`, positions `0x828f9f08`, scales `0x828fa158`; all black at creation, the red copies (255, 0, 0)):

| # | text | style / scale | position | align | tracking |
|---|---|---|---|---|---|
| 0 | frame hint (set per row) | 0 / 1.4 | (960, 87) | centre | 0 |
| 1 | "Window Settings" 12/36 | 0 / 1.4 | (816, 202) | centre | -100 |
| 2 | "Selection Windows" 16/327 | 1 / 1.5 | (496, 254) | left | -100 |
| 3 | "Window Frame Color" 12/8 | 1 / 1.5 | (496, 318) | left | -100 |
| 4 / 5 / 6 | "R" 12/1, "G" 12/2, "B" 12/0 | 1 / 1.5 | (540, 366 / 414 / 462) | left | -100 |
| 7 / 8 / 9 | red copies of 4 / 5 / 6 | 1 / 1.5 | (539, 365 / 413 / 461) | left | -100 |
| 10 / 11 / 12 | frame R / G / B values ("%d") | 1 / 1.5 | (1080, 366 / 414 / 462) | right | -50 |
| 13 / 14 / 15 | red copies of 10..12 | 1 / 1.5 | (1079, 365 / 413 / 461) | right | -50 |
| 16 | "Window BG Color" 12/6 | 1 / 1.5 | (496, 599) | left | -100 |
| 17..19 / 20..22 | R G B / red copies | 1 / 1.5 | (540, 647 / 695 / 743) / (539, 646 / 694 / 742) | left | -100 |
| 23..25 / 26..28 | BG values / red copies | 1 / 1.5 | (1080, 647 / 695 / 743) / (1079, ...-1) | right | -50 |
| 29 / 30 | "Window Transparency" 12/5 / red copy | 1 / 1.5 | (496, 806) / (495, 805) | left | -100 |
| 31 | blank (15/0; the pen anchor of the transparency row) | 1 / 1.5 | (540, 854) | left | -100 |
| 32 / 33 | transparency value / red copy | 1 / 1.5 | (1080, 854) / (1079, 853) | right | -50 |
| 34 / 36 | "Defaults" 12/17 / red copy | 1 / 1.5 | (640, 919) / (639, 918) | left | -100 |
| 35 / 37 | "Done" 16/425 / red copy | 1 / 1.5 | (640, 1000) / (639, 999) | left | -100 |
| 38 | "Display Windows" 16/328 | 1 / 1.5 | (1232, 254) | left | -100 |
| 39..69 | the right column: same rows as 3..33 with x 496 -> 1232, 540 -> 1276, 1080 -> 1810 (red copies -1, -1) | 1 / 1.5 | | | |
| 70 / 71 | "Defaults" 12/17 / red copy (no Done on the right) | 1 / 1.5 | (1376, 919) / (1375, 918) | left | -100 |
| 72 / 73 | "OK" 16/287, "Back" 16/294 | 0 / 1.0 | (1354, 1010) / (1594, 1010) | left | -100 |

Red copies per cursor row (`0x821d25d0`, two widgets each; both shown only for the cursor row, in both modes; `0x823f5b00` tail): rows 0..2 (7, 13) (8, 14) (9, 15); rows 3..5 (20, 26) (21, 27) (22, 28); row 6 (30, 33); row 7 (36); row 8 (37); rows 9..11 (43, 49) (44, 50) (45, 51); rows 12..14 (56, 62) (57, 63) (58, 64); row 15 (66, 69); row 16 (71). All 74 widgets hide while the page is not shown (+0x1c1, book turn).
Legend glyph cells (`0x823da2d0` x 2, ranktex_0 book slot +0x1ac, order 1.1): A cell (0, 32)-(48, 80) at OK - (54, 37) = (1300, 973); B cell (48, 32)-(96, 80) at Back - (54, 37) = (1540, 973) (read from the listing: the cell positions are stack values computed from widgets 72 / 73).
- [x] **MN-window-settings-2 (bars, markers, preview windows, pen):**
  - Bars (`0x823f5f58`, the bar of Sound Settings: two `ui_guid00` sprites, draw `0x823dfdd0`): 7 per column, x 606 (selection) / 1342 (display), y = row text y - 13 (row y table `0x82925154` = widget y - 29, static init `0x82805988`, + 16) = 353, 401, 449, 634, 682, 730, 841; length 354; colours by row R 0xff6900ff (orange), G 0x8ab53eff (green), B 0x91b7d1ff (light blue), R / G / B again for the BG rows, transparency 0xbf85deff (purple); fill = value x 0.01 (`0x823f6528`).
  - Marker pairs (`0x823f6160`, shared left / right pair `0x823db980(dst, 0)`, shared-widgets.md 3): one pair per colour row, left marker at (575, row y - 29) and right at (981, row y - 29) for the selection column, (1310, ..) / (1716, ..) for the display column (y 337, 385, 433, 618, 666, 714, 825), always drawn; `+0x19` animated (bobbing) only on the row being edited, static otherwise; a value change pulses the marker of its direction for 0.5 s (`+0x14` = `0x82103838`): an increase the right marker, a decrease the left one (a fresh-press wrap 100 -> 0 counts as a decrease; read from the listing at `0x823f547c`, the decompile shows it inverted).
  - Preview windows (`0x823f6788`, from `p_ui_win0.opd` = Godot `assets/fx/surface/ui_win0`, frames 16 x 16 with the origin at the centre): a 13 x 4 grid of tiles, tile centres at origin + (16 c, 16 r); selection window origin (687, 472), display window origin (1423, 472). Each tile draws a BG piece at order 1.2 tinted with the column's **BG word** (its alpha = the transparency) and, unless the second id is 0xff, a frame piece at order 1.3 tinted with the **frame word** (the tint is the colour argument of `0x823dae00`, from the page's working values, so the preview follows every edit at once). Tile ids (BG, frame) per row, left to right:
    - selection: row 0 (31, 21), 11 x (35, 25), (32, 22); rows 1 and 2 (36, 26), 11 x (41, -), (37, 27); row 3 (33, 23), 11 x (38, 28), (34, 24) (frames w2_*).
    - display: row 0 (10, 0), 11 x (14, 4), (11, 1); rows 1 and 2 (15, 5), 11 x (20, -), (16, 6); row 3 (12, 2), 5 x (17, 7), (19, 9) (the speech-bubble tail, frames w1_18_R / w1_08_R, 16 x 32), 5 x (17, 7), (13, 3) (frames w1_*).
  - Pen (`0x823dc9a0`, moved by `0x823f62b8`): pen = anchor widget + offset; anchors by cursor row 0..16: widgets 4, 5, 6, 17, 18, 19, 31, 34, 35, 40, 41, 42, 53, 54, 55, 67, 70; offset (-16, -13), except rows 6 and 15 (0, -13) and row 8 Done (-16, -18). So (524, 353), (524, 401), (524, 449), (524, 634), (524, 682), (524, 730), (540, 841), (624, 906), (624, 982), (1260, 353) ... (1276, 841), (1360, 906).
- [x] **MN-window-settings-3 (input, `0x823f5108`):** cursor +0x1bc 0..16: rows 0..6 = selection R, G, B (frame), R, G, B (BG), transparency; 7 = selection Defaults; 8 = Done; 9..15 = display R .. transparency; 16 = display Defaults. Nothing while a system message is up (`0x82400cf0`), while leaving (+0x1c3) or while the save flow runs (+0x1c8 != 0).
  - Browse mode (+0x1c0 = 0): up (`0x824451b0(1 or 0x11)` held + `0x824452a0` repeat) -1, down (`0x823dc490(2)` + `0x823dc528(2)`) +1, wrapping inside the column (0 <-> 8 on the left, 9 <-> 16 on the right); left or right (`0x823dc528(3 / 4)`) switch column at the same row (row + 9 / row - 9; Done (8) -> 16 Defaults). Each move: pen + hint (`0x823f62b8`), pen move `0x823dc940`, SE kind 1 (only when the row changed).
  - A on a colour row: edit mode (+0x1c0 = 1), menu repeat 500 ms then **50 ms** (repeat object +0x18 = 500, +0x1c = 50; FACTS), both markers of the row animated (+0x19 = 1), pen check `0x823dca50(-1)`, SE kind 4. A on Defaults (7 / 16): that column's two words := defaults (selection frame 0xffb300ff, BG 0x0033ff99; display frame 0x0066ffff, BG 0xffffffff) in the page **and written into the options at once** (the game's windows use them from the next open), pen check `0x823dca50(2.0)`, SE kind 4, stays. A on Done (8) or B: if any of the four option words differs from the copy taken at page open (+0x1d0) -> the save flow (+0x1c8 = 1), else leave; next page = the previous page (+0x84); Done: SE kind 4, pen check `0x823dca50(-1)`, the page leaves when the check ends (+0x1c3, pen +0x11) with SE kind 6; B: SE kind 0, then SE kind 6 at once when nothing changed.
  - Edit mode: left / right with hold repeat (`0x823dc490` held + `0x823dc528` repeat) change the row's value 0..100 by 1 (`0x823f6ca0` read, `0x823f6d60` write); past 100 -> 0 and below 0 -> 100 only on a fresh press (`0x823dc3f8`), a held repeat stops at the end. A change: marker pulse (MN-window-settings-2), SE kind 2. A: the four page words are written into the options (B+0x0c..0x18), edit mode off, repeat back to 500 / 100 ms, markers static, pen move, SE kind 4. B: the four page words := the options (the edits since the last A / Defaults are undone), edit mode off, repeat 500 / 100, markers static, pen move, SE kind 0. The hint and the pen stay on the row.
  - Save flow (+0x1c8): 1 make the save message object (0x14 B) -> 2 wait until `0x823dbc00` accepts -> 3 wait for its busy byte (+0x10) -> leave (owner +0x99 = 1, SE kind 6). The save message returns at once in a stage (save-popups-notices.md), as on the other settings pages.
- [x] **MN-window-settings-4 (values and colour words):** the page keeps four RGBA words (byte 0 R, 1 G, 2 B, 3 A): +0x1ac selection frame (B+0x0c), +0x1b4 selection BG (B+0x10), +0x1b0 display frame (B+0x14), +0x1b8 display BG (B+0x18). Rows R / G / B edit bytes 0 / 1 / 2 of the frame word (rows 0..2, 9..11) or the BG word (rows 3..5, 12..14); the transparency row (6, 15) edits byte 3 (alpha) of the **BG word only**; the frame alpha stays 0xff. Shown value = byte x 100 / 255 (integer division); written byte = ceil(value x 2.55) = (value x 255 + 99) / 100 (the table in `0x823f6d60`: 0, 3, 6, 8, 11, ... 253, 255), so the defaults show 100 / 70 / 0, 0 / 20 / 100, 60 and 0 / 40 / 100, 100 / 100 / 100, 100 (capture `menus_window_01.jpg`). Value widgets: "%d" into the widget and its red copy (`0x823f6528`: pairs (10, 13) (11, 14) (12, 15) (23, 26) (24, 27) (25, 28) (32, 33) and (46, 49) (47, 50) (48, 51) (59, 62) (60, 63) (61, 64) (68, 69)), every frame.
- [x] **MN-window-settings-5 (hint text, `0x823f62b8`):** rows 0..2 and 9..11 "Adjust the window frame color." 12/4; rows 3..5 and 12..14 "Adjust the window background color." 12/3; rows 6 and 15 "Adjust window transparency." 12/7; rows 7 and 16 "Restore the default settings." 12/181; row 8 "Accept these settings and exit." 12/180. Set at open (row 0) and on each cursor move.
- [x] **MN-window-settings-6 (the game's windows use the colours):** the exe's window class `0x8259ef68` (base `0x8259fec0(type)`, 25 parts of `p_ui_win0`; draw `0x8259f290` -> `0x8259f790`) draws **parts 0..12 tinted with its BG word and parts 13..24 with its frame word**; type 1 (selection) takes B+0x10 / B+0x0c, any other type (display) B+0x18 / B+0x14; the words are read when the window is made and **again each time it opens** (`0x8259f058`, state 0 on an open request), so a change applies to the next window that opens. Users (callers of `0x8259fec0`): selection = the RT action prompts (`0x825a0e88`: chest "Open chest", lever "Move lever", book "Open book", doors / mirrors / paintings; built by `0x824617a8`, `0x82461d68` ...) and `0x825a1210` (from the quick-use routine `0x82448f08`); display = the player's speech bubble (player +0xb9c, made in `0x82445d78`: phrases `0x82461410` and the stage-clear loot bubble). Build: `ActionPrompt` fill = `SaveData.window_color(1)` (with its alpha) and border = `window_color(0)`; `PhraseBubble` fill = `window_color(3)` and border = `window_color(2)`; read when the prompt / bubble is shown. Their current shapes stay by eye until the 25-part assembly is read (M3/14 line: part frame table +0x170, sizes +0x158 / +0x15a, the 0.2 s open / close).
- [x] **MN-window-settings-7 (entry, test):** the Settings list row "Window Settings" (page 0x38 -> 0x16; enable the greyed row, settings-list.md; start row 2 when coming back) from the main menu and the pause; B / Done returns to 0x38. Test `tests/ui/window_settings_test.gd`: column switch, wrap, value <-> byte round trip (1 -> 3 -> 1, 60 -> 153 -> 60), transparency edits only the BG alpha, fresh-press wrap vs held stop, edit B restores, Defaults written at once, save only when a word changed, hint per row; render `tests/tools/window_settings_render.gd` (both previews, an edit row).

## Routines (Opus read 2026-11-29)
| Routine | What it does |
|---|---|
| `0x823f4c50` ctor | page data 0x1e4 B: 74 widgets (+0..+0x124), sprites `p_ui_equip0` (+0x128) and `p_ui_win0` (+0x12c), bars +0x130 (2 x 7), marker pairs +0x168 (2 x 7), pen +0x1a0, cursor +0x1bc, edit +0x1c0, shown +0x1c1 / +0x1c2, leaving +0x1c3, save flow +0x1c8, save message +0x1cc, open copy +0x1d0..+0x1dc, colour words +0x1ac..+0x1b8 from options +0x1024..+0x1030 |
| `0x823f5d78` | widgets (tables above), frame hint widget 0, red copies |
| `0x823f5f58` / `0x823f6160` | bars / marker pairs (row y table `0x82925154`, static init `0x82805988`) |
| `0x823f5108` input | browse / edit / Defaults / Done / B / save flow (MN-window-settings-3) |
| `0x823f5988` update | sprite, bar, marker, pen and save message updates; shown flags |
| `0x823f5b00` draw | widget visibility, A / B cells, pictures 153 / 154, values (`0x823f6528`), pen, bars, preview windows (`0x823f6788`), markers, red copies of the cursor row |
| `0x823f62b8` | pen position + hint text per row |
| `0x823f6528` | value texts ("%d") + bar fills |
| `0x823f6788` | the two preview windows (tile table on the stack) |
| `0x823f6ca0` / `0x823f6d60` | read / write the value of the cursor row (byte x 100 / 255; ceil table back) |
| `0x8259ef68` / `0x8259f058` / `0x8259f290` | the game's window class: colour words by type, re-read on open, BG / frame part tints |
