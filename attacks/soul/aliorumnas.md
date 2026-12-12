# Aliorumnas (soulset row 24, local 0xa)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `Aliorumnas`, class o0c 3, o0e 39, value o22 1 .. o24 9, cap o34 9, MP 0. Game text: "Increase MND.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 1, 2, 3, 4, 5, 6, 7, 8, 9.
- class 3 stat up: o0e 39 -> stat block S+0x28 (**MND**) += v.
- In play: MND +v; read wherever MND is read (shared stat getters, COMBAT.md).
- Godot: built (`SomaSouls.enchant_stats` class 3, `GrimoireStats.compute`).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 3 branch (writer) and the reader above; FAITHFUL / NOT BUILT as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xa and no registry entry (0, 0xa)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xa and no registry entry (0, 0xa)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xa and no registry entry (0, 0xa)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xa and no registry entry (0, 0xa)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: per-soul stat test built 2026-11-21 (SO-G13, `godot/tests/characters/soma_enchant_stats_test.gd`: every class 3 / 4 / 6 row at L1 / 5 / 9 / 12). 2026-11-21 pass: stat-only enchant, no object to render; the only test is the generic class 3 / 4 `enchant_stats` check in `soma_souls_test`, no per-soul stat test yet: left unticked.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (NO-TWIN, 2026-12-12: passive enchant, no PS3 shot class; value Xenon-CONFIRMED. This is the souls-area format-check doc.)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. Enchant value v (class 3, MND): o22 1 .. o24 9, cap o34 9, linear by soul level L = 1..9 (1, 2, ..., 9); shipped `SomaSouls.enchant_stats` (CONFIRMED from exe, not INFERRED / INFERRED).
    2. Stat target: MND block S+0x28 += v; read by the shared stat getters (shipped `GrimoireStats.compute`; CONFIRMED from exe).
    3. Open gap (not INFERRED): per-soul stat test not ticked in item 12 (only the generic class 3 check in `soma_souls_test`).
  - [x] b. **NO-TWIN**: no PS3 shot / behaviour class. It is a passive MND enchant applied in the Xenon enchant switch `0x8245ede8` (class 3, item kind 6). The PS3 side carries only data getters (`PLAYER::SoulSet::GetMIND` etc., EBOOT) and stat writers (`PlayerStatus::SetBaseMIND` / `SetReviseMIND`, `dllsoma.ppu.sprx`) — data accessors, not a shot class (`PlayerStatus` has 0 vtable rows in the demo). The enchant value and the MND target are CONFIRMED from the Xenon exe (shipped `SomaSouls.enchant_stats` / `GrimoireStats.compute`). Nothing behavioural to cross-check.
  - [x] c. none of its own: the demo gives the data-getter names (`PLAYER::SoulSet`, `PlayerStatus` MIND setters) but no shot / effect class and no shader / compiled data for a passive enchant.
  - [x] d. nothing the demo settles: the enchant value is a compiled soul-table read already Xenon-CONFIRMED; item a.3 (per-soul stat test) is a test-coverage gap, not a PS3 matter.
