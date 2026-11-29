# Between-stage wait, leaderboard upload
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet.

| Field | Value |
|---|---|
| Page id(s) | 0x24, 0x25 |
| Ctor / vtable (exe) | 0x82421e78, 0x8241f778 |
| Godot today | none (not built) |
| Test | none |
| M3 task file | M3/09 |
| Built from guesswork | unchecked: the build has not been audited against exe data |

## Checklist
- [ ] 1. Page and class: 0x24 purpose unread (online between-stage wait?)
- [ ] 2. Layout
- [ ] 3. Texts and fonts
- [ ] 4. Cursor and input
- [ ] 5. Transitions and timings
- [ ] 6. Sounds
- [ ] 7. Data shown and source
- [ ] 8. Actions, popups and sub-pages: leaderboard upload texts known ("Transmitting...", "Upload failed.", "Failed to overwrite ranking."); no leaderboards online
- [ ] 9. Online, co-op, DLC and trial variants
- [ ] 10. Glyphs and help bar
- [ ] 11. Docs
- [ ] 12. Render + test

## Fix list
(none yet: the Opus RE pass writes `MN-online-results-extras-n` lines here for Sonnet; see roadmap/M3/14-Menu-RE.md)
