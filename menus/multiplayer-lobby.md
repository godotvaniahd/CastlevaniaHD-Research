# Multiplayer lobby (host / client waiting + Preparations)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0xc, 0xd, 0xe, 0xf, 0x10 |
| Ctor / vtable (exe) | 0x82407260 / 0x824073a0 (vt 0x821e85ec), 0x824057e0 / 0x82405928 (vt 0x821e85d0), 0x8240b2a0, 0x82409dd0, 0x10 vt 0x821e8704 |
| Godot today | godot/ui/screens/lobby_screen.gd, widgets/lobby_cards.gd |
| Test | tests/ui/lobby_screen_test.gd |
| M3 task file | M5/22 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [~] 1. Page and class: 0x10 INFERRED (no texts; back / leave)
- [~] 2. Layout: texts, hints, rows and greying follow the exe table (MENU_REFERENCE "Multiplayer lobby from the exe"); cards are empty crests
- [~] 3. Texts and fonts
- [ ] 4. Cursor and input
- [ ] 5. Transitions and timings
- [ ] 6. Sounds
- [ ] 7. Data shown and source
- [ ] 8. Actions, popups and sub-pages
- [ ] 9. Online, co-op, DLC and trial variants: right page shows host address / port instead of the friend list (ours)
- [~] 10. Glyphs and help bar: legend cells are real `ButtonPrompts` cells at text - (36, 24.67) INFERRED (2026-11-28, roadmap M3/14: Opus read of the position)
- [ ] 11. Docs
- [ ] 12. Render + test

## Fix list
(none yet: the Opus RE pass writes `MN-multiplayer-lobby-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
