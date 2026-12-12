# Ectoplasm (soulset row 28, local 0xe)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `Ectoplasm`, class o0c 6, o0e 56, value o22 5 .. o24 45, cap o34 9, MP 0. Game text: "Increase resistance to curses.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 5, 10, 15, 20, 25, 30, 35, 40, 45.
- class 6 resist: o0e 0x38, k = 0x38 - 0x2f = 9 -> S+0x50 += v (the switch writes k 9 -> +0x50 and k 8 -> +0x54, swapped against the 0x30 + 4k pattern).
- In play: Curse resist +v (5..45). Slot meaning CONFIRMED: the chain was read 2026-11-21: host `0x8245ad10` hands S+0x50 / +0x54 / +0x58 to dllSoma vt+0x12c / 0x130 / 0x134 (`0x830a5060..0x830a5090`: P+0xcc / +0xd0 / +0xd4), read back by the ailment resist getters vt+0x344 / 0x348 / 0x34c (`0x830a5e10..0x830a5ec0`: P+0xcc / +0xd0 / +0xd4 plus a bonus copy); the same struct slots take the armour columns o24 / o26 / o28 = curse / poison / stone (Blessed Ring o24 25, Immunity Ring o26 25, Mirror Cuirass o28 30), so S+0x50 = curse, S+0x54 = poison, S+0x58 = stone.
- Godot: `Player.apply_equip` adds `enchant_stat[0x50]` to the curse resist (`PlayerAilments.resist_bonus`); built 2026-11-21 (SO-P2).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 6 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xe and no registry entry (0, 0xe)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xe and no registry entry (0, 0xe)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xe and no registry entry (0, 0xe)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xe and no registry entry (0, 0xe)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P2): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (NO-TWIN, 2026-12-12: passive enchant, no PS3 shot class; values Xenon-CONFIRMED)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. Ectoplasm (curse resist, S+0x50): shipped `SomaSouls.enchant_stats` (class 6), value v = o22 + (o24 - o22) x (L - 1) / (cap - 1), by level 5, 10, ..., 45 (CONFIRMED from the exe, not INFERRED / INFERRED).
    2. Open gap (not INFERRED): none beyond the generic per-soul stat test `soma_enchant_stats_test` (item 12).
  - [x] b. **NO-TWIN**: no PS3 shot class; passive enchant, applied in the Xenon enchant switch `0x8245ede8` (item kind 6); PS3 has only data accessors (`PLAYER::SoulSet::Get*`, `PlayerStatus::SetBase*` / `SetRevise*`), no behavioural class; values Xenon-CONFIRMED. Enchant value and stat target are CONFIRMED from the Xenon exe (shipped `SomaSouls.enchant_stats` / `GrimoireStats.compute`). Nothing behavioural to cross-check.
  - [x] c. none of its own: the demo gives data-getter names only (`PLAYER::SoulSet`, `PlayerStatus` setters), no shot / effect class, no shader / compiled data for a passive enchant.
  - [x] d. nothing the demo settles: the value is a compiled soul-table read already Xenon-CONFIRMED.
