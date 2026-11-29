# Online Play and Match Setup
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0x2, 0x3 |
| Ctor / vtable (exe) | 0x82409320, 0x8240cc50 |
| Godot today | godot/ui/screens/online_menu.gd |
| Test | tests/ui/online_menu_test.gd |
| M3 task file | M5/20 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [~] 1. Page and class
- [~] 2. Layout: online_menu header: texts, hints and positions are the exe's (1080p x 2/3); Xbox LIVE Party row not built
- [~] 3. Texts and fonts
- [ ] 4. Cursor and input
- [ ] 5. Transitions and timings
- [ ] 6. Sounds
- [ ] 7. Data shown and source
- [ ] 8. Actions, popups and sub-pages
- [ ] 9. Online, co-op, DLC and trial variants: Join by Code / Join by IP are ours
- [~] 10. Glyphs and help bar: legend cells are real `ButtonPrompts` cells at text - (36, 24.67) INFERRED (2026-11-28, roadmap M3/14: Opus read of the position)
- [ ] 11. Docs
- [ ] 12. Render + test

## Fix list
(none yet: the Opus RE pass writes `MN-online-play-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
