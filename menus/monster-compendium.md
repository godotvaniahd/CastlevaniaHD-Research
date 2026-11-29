# Monster Compendium (list, entry, picture)
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0x19, 0x1a, 0x1b, 0x1c |
| Ctor / vtable (exe) | 0x823f93d8, 0x823f7340, 0x823fa5a8 (back +0x3dc = 0x19 / 0x1a) |
| Godot today | godot/ui/menus/monster_compendium.gd |
| Test | tests/ui/compendium_test.gd |
| M3 task file | M3/06 |
| Built from guesswork | see lines marked above (by eye / INFERRED / ours / not built) |

## Checklist
- [~] 1. Page and class: 0x1b / 0x1c INFERRED (monster picture view)
- [ ] 2. Layout
- [ ] 3. Texts and fonts
- [ ] 4. Cursor and input
- [ ] 5. Transitions and timings
- [ ] 6. Sounds
- [ ] 7. Data shown and source: sort cycle, drop-rate scale, owned / held tests, shared co-op counter open (M3/06 audit)
- [ ] 8. Actions, popups and sub-pages
- [ ] 9. Online, co-op, DLC and trial variants
- [~] 10. Glyphs and help bar: legend cells are real `ButtonPrompts` cells at text - (36, 24.67) INFERRED (2026-11-28, roadmap M3/14: Opus read of the position)
- [ ] 11. Docs
- [ ] 12. Render + test

## Fix list
(none yet: the Opus RE pass writes `MN-monster-compendium-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
