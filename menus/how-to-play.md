# How to Play (topic list + text pages)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet. Opus RE pass 1: 2026-11-28.

| Field | Value |
|---|---|
| Page id(s) | 0x35, 0x36 |
| Ctor / vtable (exe) | 0x82423868, 0x82422d00 |
| Godot today | `godot/godot/ui/menus/how_to_play.gd` (`HowToPlay`, 0x35), `how_to_play_topic.gd` (`HowToPlayTopic`, 0x36), from Help & Options row 0 |
| Test | tests/ui/help_options_test.gd (How to Play part), tests/tools/how_to_play_render.gd |
| M3 task file | M3/08 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [x] 1. Page and class: 0x35 ctor 0x82423868 (data 0x70: +0x4c pen, +0x5c cursor, +0x60 count 13, +0x64 top, +0x6a leaving), setup 0x82423ae0, layout 0x824240b8, input 0x82423c10, draw-prep 0x82423ef8, cursor 0x82424340, rows 0x82424438; 0x36 ctor 0x82422d00 (data 0x2c: +0x14 topic, +0x18 state, +0x1e / +0x1f prev / next exist, +0x20 / +0x24 LB / RB sprites), layout 0x82423500, input 0x824230b0, draw-prep 0x82423370, arrows 0x82422ff0
- [x] 2. Layout: below, built; titles' x MEASURED (left page centre 816), topic body line pitch CONFIRMED 2026-12-13 (= (38 - 6) x scale, `0x82423500`)
- [x] 3. Texts and fonts: names / bodies 16/170..16/326 (tables below); rows and bodies arrab, titles mlscv
- [x] 4. Cursor and input: 0x35: up / down with repeat, the wrap only on a fresh press; A / B. 0x36: LB / RB topic flip after 0.15 s open, B back
- [x] 5. Transitions and timings: page turns (forward on A / RB, backward on B / LB); the 0.15 s flip guard
- [x] 6. Sounds: 0x35: move kind 1, A kind 4 (+ 6 after the turn), B kind 0 + 6; 0x36: flip kind 6, B kind 0 + 6
- [x] 7. Data shown and source: static texts; the cursor S+0xfca is kept while going 0x35 <-> 0x36 (reset when 0x35 is entered from elsewhere)
- [x] 8. Actions, popups and sub-pages: 0x35 -> 0x36 per topic, 0x36 -> neighbours / back
- [x] 9. Online, co-op, DLC and trial variants: none (13 fixed topics; the scroll window of 13 never moves)
- [x] 10. Glyphs and help bar: 0x35 legend A OK / B Back cells; 0x36 B Back cell + LB / RB tabs (ui_guid00 frames 3 / 4); 0x36 shows no frame hint
- [x] 11. Docs: this file, FACTS
- [x] 12. Render + test: help_options_test, how_to_play_render.gd (list looked at against menus_howtoplay_01.jpg 2026-11-28; no capture of 0x36)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED: topic body line pitch 48 (line spacing -6 only when `0x82931b84` is set, unread; we use the font default). Titles' x MEASURED (816). Other lines by eye / ours / not built per the doc.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page classes `ManualMenu_Root` (0x35 topic list: `Internal::Initialize / createText / redrawName / createCursor / setCursor / updateCursor / getNewCursor / Select / Update / DrawPaper / DrawFront / drawCursorPaper`) and `ManualMenu_Manual` (0x36 text page: `Internal::Initialize / createText / Select / Update / DrawPaper / DrawFront`, no cursor), both with the 8-slot vtable per the shared-widgets map; Root has cursor + name redraw, Manual has text only = our `HowToPlay` / `HowToPlayTopic` split. CLEAN. (`ManualMenu_Root::onSelect` `0x00468740`, `onUpdate` `0x00492218`; Manual `onSelect` / `onUpdate` named in all_symbols.)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names only for the two pages; `redrawName` = the per-topic title refresh. The line pitch (-6 when `0x82931b84`) is a value, not in symbols.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** line pitch stays INFERRED (no demo value; `0x82931b84` is a Xenon runtime flag the demo cannot name). Left open. **Body read 2026-12-13 (M8/05 C.1):** settled from the Xenon body: `0x82931b84` = UI language (`0x825b3a80`), the -6 gap applies to every non-Japanese language, pitch (38 - 6) x 1.5 = 48 CONFIRMED; the only mismatch found is the body tracking (PS3-how-to-play-1).

## Fix list
(none: read and built in one pass 2026-11-28)

## PS3 fix list
- [x] **PS3-how-to-play-1 (body tracking, `how_to_play_topic.gd` line 111):** the exe sets the body widget's tracking `+0x44` = -1 (integer, `0x82423500`); every other page converts exe tracking px at 1080p x 2/3 for 720p (PS3-results-1), so the `draw_text(..., -1.0)` track becomes -0.6667. Test: `help_options_test` (How to Play part) checks the track constant. Unit caveat: the gap -6 / pitch 48 reading above treats the gap in 720p-texel units x scale 1.0 and agrees with the shipped 32 px pitch; if V's capture shows -1.0 is right for the tracking, drop this item and fix the shared unit note in FACTS (results.md "Tracking"). **BUILT 2026-12-24** (`menu_tracking_test`).

## Layout (Opus read 2026-11-28; CONFIRMED unless tagged; 1080p)
Text widget anchor `+0x7c` (read here): 0 = top of the text at y, 1 = text centred on y, 3 (default) = text bottom at y.

**Page 0x35** (widget table `0x821cc5d8` ids, `0x821cc628` style, `0x821cc6a8` align, `0x828fc218` positions, `0x828fc2b0` scales; tracking -100 for all = -3.6 px style 0 / -2.4 px style 1):
- 0 hint 16/190 "Select an item to see more info."; 1 "How to Play" 16/434 style 0 scale 1.5 centred, x 0 / y 240 (drawn at the left page centre x 816, MEASURED on menus_howtoplay_01.jpg); 2..14 the topic rows (style 1 arrab, scale 1.5, x 560, bottoms 340 + 48 k; texts from `0x821cc6f4`); 15 the red (255, 0, 0) copy of the cursor row at (-1, -1); 16 the intro 16/169 (style 1, scale 1.5, x 1232, top-anchored so its first line ends at 292; line pitch 48 MEASURED); 17 / 18 OK / Back scale 1.0 at (654, 985) / (894, 985), cells at (600, 948) / (840, 948).
- Pen at the cursor row - (20, 14) (`0x820f8cdc`, `0x821da734`). Pictures play2_L0 / play2_R0 (book +0x2b8 / +0x2bc).
- Topics in order (list name, page name / body, left picture): The Grimoire 16/170 / 16/171, play3_L0; Double Jump 16/325 / 16/326, play15_L0; Treasure Chests 16/320 / 16/321, play13_L0; Skeleton Form 16/186 / 16/187, play11_L0; Reviving 16/188 / 16/189, play12_L0; Mastery 16/322 / 16/323, play14_L0; Soul 16/172 / 16/173, play4_L0; Dark Magic 16/174 / 16/175, play5_L0; Martial Arts 16/176 / 16/177, play6_L0; Bound Spells (list 16/621, page 16/178) / 16/179, play7_L0; Glyph 16/180 / 16/181, play8_L0; Magnes 16/182 / 16/183, play9_L0; Dual Crush 16/184 / 16/185, play10_L0.
- Input `0x82423c10`: down at the last row wraps to 0 only on a fresh press (`0x823dc3f8`), up at row 0 to the last only on a fresh press; A: cursor -> S+0xfca, SE kind 4, page turn to 0x36; B: next page 0x34, SE kind 0 + 6. Setup: S+0xfca is reset to 0 unless the previous page was 0x36; top = clamp(cursor - 6, 0, count - 13).

**Page 0x36** (`0x82423500`):
- topic name (`0x821cc750`[t]): mlscv, scale 1.0 at 720p, centred, top-anchored at (352 + 464, 80 + 144) = (816, 224).
- body (`0x821cc754`[t]): arrab, scale 1.0 at 720p, left, centred vertically on (1168 + 64, 448 + 144) = (1232, 592), tracking -1; line gap `+0x48` = **-6** (0xfffffffa) only when `0x82931b84` != 0, tracking `+0x44` = -1 (raw, CONFIRMED 2026-12-13, `0x82423500`). `0x82931b84` is the **UI language**, written by `0x825b3a80` from `XGetLanguage`: English 1, Japanese 0, German 2, French 3, Spanish 4, Italian 5, the rest -1 (`0x823dc5c0` and the font choice `0x82370628` test it the same way; game-over.md uses it for the texture suffix). So every non-Japanese language (ours: English) has the -6 gap: pitch = (arrab line metric 38 - 6) x scale 1.5 = **48 px at 1080p** (CONFIRMED, was INFERRED; Japanese would be 38 x 1.5 = 57, not built). Godot `PITCH` 32 at 720p already equals it.
- "Back" 11/5 (arrab, left, centred on (784, 976)), B cell ranktex_0 (48, 32)-(96, 80) at (736, 952).
- pictures: left per topic (`0x821cc7b8`, list above), right play3_R0 (book +0x2c4) at (1168, 144).
- LB / RB tabs: ui_guid00 frame 3 at (464, 144) while topic > 0, frame 4 at (1872, 144) (`0x829263b8`, the static init that gives the equipment pages 1872) while topic < 12; created when the page loads (state 2).
- Input `0x824230b0` (state 2, nothing while a lobby popup is up): B -> page 0x35 (backward), SE kind 0 + 6; LB (button 7) / RB (8) fresh press, only when a neighbour exists and the page has been open 0.15 s (`0x821c448c`, page +0x90): topic -+ 1 -> S+0xfca, page 0x36 again (LB backward, RB forward), SE kind 6.
