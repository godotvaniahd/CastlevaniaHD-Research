# Controller Settings
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0x17 |
| Ctor / vtable (exe) | 0x823e6af8 |
| Godot today | `ui/menus/controller_settings.gd` (+ ours `keyboard_settings.gd`, `input/controls.gd`), from the Grimoire row and Help & Options -> Settings (M3/17) |
| Test | `tests/ui/control_remap_test.gd` |
| M3 task file | M3/08, M3/17 |
| Built from guesswork | unchecked: the build has not been audited against exe data |

## Checklist
- [~] 1. Page and class: page 0x17, update 0x823e6eb0, assign 0x823e7c60, draw 0x823e75a8 read 2026-11-28 (Sonnet, decompile grep); ctor not read
- [ ] 2. Layout: built by eye (list on the left page, controller01 picture 2/3 scale on the right)
- [~] 3. Texts and fonts: row names from the capture; hints of rows 0-10 ours (only Done's "Accept these settings and exit." is captured); mlscv 34 px by eye
- [x] 4. Cursor and input: 12 rows wrap; rows 0-8: A, B, X, Y, LB, RB, LT, RT, Back assign (swap); Vibration left / right; Defaults A; Done A (pen check) or B; B ignored on rows 9 / 10
- [ ] 5. Transitions and timings
- [~] 6. Sounds: move 1, assign / toggle 2, Defaults 4, Done A 4 (+6), Done B 0 (+6 ours); the save popup is M3/09
- [x] 7. Data shown and source: map B+0x00..0x08 (values 0-8 = A B X Y LB RB LT RT Back), vibration B+0x09; highlight `controller01_<button>` of the cursor row's button (icons 0x3a..0x42 indexed by the map)
- [x] 8. Actions, popups and sub-pages: Defaults resets the 9 bytes only; switching Vibration on plays a test rumble (strength / length INFERRED 0.5 / 0.3 s); leaving saves when the 10 bytes changed, never in a stage. Ours: row "Keyboard Settings" opens our keyboard page (DECISIONS.md)
- [ ] 9. Online, co-op, DLC and trial variants
- [ ] 10. Glyphs and help bar
- [ ] 11. Docs
- [~] 12. Render + test: `control_remap_test` (no render yet)

## Fix list
(none yet: the Opus RE pass writes `MN-controller-settings-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
