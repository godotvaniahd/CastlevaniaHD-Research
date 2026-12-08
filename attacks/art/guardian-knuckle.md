# Guardian Knuckle (martial art 3)

Kind: art. Used by: [Maria](../../characters/maria.md). Owner Maria per the arts table of the Jonathan doc; no Maria-specific section exists yet.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 3 | Guardian Knuckle | 10 | 175 | Maria (9) | | |

## Finding (Opus 2026-11-15)
**Not usable in the game (CONFIRMED by absence).** The martial-arts row 3 names Maria (char id 9) as its owner, but dllMaria has no way to start an art: her base ctor `0x834927a8` leaves the command table `obj+0x14c..` and the ability bits `obj+0x210` at 0 (characters/maria.md 1), so the shared command matcher (vt+0x42c `0x83495250`) never matches; her art-value slot vt+0x45c `0x83495500` is `li r3, 0`; and her state table has no art state (above 0x24 only Xuan Wu 0x25..0x27). No host path starts an art for her. The row is unused data (the guide does not mention it either). Nothing to build.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: no routine exists (above).
- [x] 2. Costs and gates: row data only (MP 10, ATK 175 %); never reachable.
- [x] 3. Cast state: none.
- [x] 4. Spawn: none.
- [x] 5. Object state machine: none.
- [x] 6. Boxes: none.
- [x] 7. Damage: none.
- [x] 8. Effects and draw: none.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: none.
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: nothing to render (no behaviour).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
