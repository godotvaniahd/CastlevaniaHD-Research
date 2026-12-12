# Imp (soulset row 26, local 0xc)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `Imp`, class o0c 3, o0e 37, value o22 1 .. o24 9, cap o34 9, MP 0. Game text: "Increase INT.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 1, 2, 3, 4, 5, 6, 7, 8, 9.
- class 3 stat up: o0e 37 -> S+0x20 (**INT**) += v.
- In play: INT +v (soul / spell damage term d/64 + 0.25 per INT).
- Godot: built (class 3; `SomaSoulAttack` reads enchant INT).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 3 branch (writer) and the reader above; FAITHFUL / NOT BUILT as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xc and no registry entry (0, 0xc)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xc and no registry entry (0, 0xc)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xc and no registry entry (0, 0xc)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0xc and no registry entry (0, 0xc)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: per-soul stat test built 2026-11-21 (SO-G13, `godot/tests/characters/soma_enchant_stats_test.gd`: every class 3 / 4 / 6 row at L1 / 5 / 9 / 12). 2026-11-21 pass: stat-only enchant, no object to render; the only test is the generic class 3 / 4 `enchant_stats` check in `soma_souls_test`, no per-soul stat test yet: left unticked.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED / INFERRED item open: the INT value (o22 1 .. o24 9, `0x8245ede8` class 3, o0e 37) is CONFIRMED from the exe and built (`SomaSoulAttack` reads enchant INT).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: NO-TWIN: no PS3 shot class; Imp is a passive enchant soul (INT +1 .. +9 by level, no dispatcher object), value Xenon-CONFIRMED; grepped `vtables.tsv` / `all_symbols.tsv`: the only `Imp` vtable class is the enemy (not this soul) and the soul data is read through the table getters `PLAYER::SoulSet::GetINTE` etc.; no `Smn*` / `Shot*` soul class for it.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: passive stat soul, no object, shader or compiled data; `PLAYER::SoulSet::GetINTE` (128 B) only names the table reader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; value already read from the Xenon soul tables.
