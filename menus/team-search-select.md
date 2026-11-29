# Team search and Select a Team
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0x4, 0x5, 0x8, 0x9, 0xa, 0xb |
| Ctor / vtable (exe) | 0x8240f2a8 (vt 0x821e86cc / 0x821e86e8), 0x8240f870, 0x8240d7b8, 0x8240d890 (vt 0x821e8678) |
| Godot today | godot/ui/screens/online_menu.gd (result list, layout ours) |
| Test | tests/ui/online_menu_test.gd |
| M3 task file | M5/20 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [ ] 1. Page and class: 0xa unread (only Yes / No / OK / Back texts)
- [ ] 2. Layout: result list layout is ours
- [ ] 3. Texts and fonts
- [ ] 4. Cursor and input
- [ ] 5. Transitions and timings
- [ ] 6. Sounds
- [ ] 7. Data shown and source
- [ ] 8. Actions, popups and sub-pages
- [ ] 9. Online, co-op, DLC and trial variants
- [ ] 10. Glyphs and help bar
- [ ] 11. Docs
- [ ] 12. Render + test

## Fix list
(none yet: the Opus RE pass writes `MN-team-search-select-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
