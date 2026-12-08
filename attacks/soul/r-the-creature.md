# R. The Creature (soulset DLC package 4 row 17, local 0x4d)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `R. The Creature`, class o0c 4, o0e 43, value o22 2 .. o24 4, cap o34 9, MP 0. Game text: "Gradually restore HP.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 2, 2.25, 2.5, 2.75, 3, 3.25, 3.5, 3.75, 4.
- class 4: o0e 0x2b -> S+0x60 = block[0] (HP/s x 0.2), as The Creature (DLC row).
- In play: HP regen v x 0.2 HP/s.
- Godot: DLC row (local 0x4d) resolved by `SomaSouls.key_of_item`; the regen block 0x60 (2..4, fractional) built 2026-11-21 (SO-P1 / SO-D0).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 4 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x4d and no registry entry (0, 0x4d)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x4d and no registry entry (0, 0x4d)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x4d and no registry entry (0, 0x4d)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x4d and no registry entry (0, 0x4d)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); no regen while dead (P+0x134); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P1 / SO-P5): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
