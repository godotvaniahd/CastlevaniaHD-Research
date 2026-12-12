# R. Dragon Cannon (soulset DLC package 4 row 3, local 0x3f)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `R. Dragon Cannon`, class o0c 3, o0e 38, value o22 2 .. o24 18, cap o34 9, MP 0. Game text: "Increase CON.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 2, 4, 6, 8, 10, 12, 14, 16, 18.
- class 3 stat up: o0e 38 -> S+0x24 (**CON**) += v (DLC row read by the same accessor; no registry entry (0, 0x3f), no object).
- In play: CON +v.
- Godot: `SomaSouls` resolves DLC rows under the key `DLC_KEY + local` (`key_of_item`); CON +2..18 built 2026-11-21 (SO-D0 / SO-P5).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 3 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x3f and no registry entry (0, 0x3f)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x3f and no registry entry (0, 0x3f)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x3f and no registry entry (0, 0x3f)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x3f and no registry entry (0, 0x3f)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P5): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): NO-TWIN: no PS3 shot class; passive enchant soul (soulset type 22, slot word 13, no dispatcher object, no registry entry (0, 0x3f)) adds a stat bonus by level, value Xenon-CONFIRMED; grepped vtables.tsv / all_symbols.tsv for Shot_Dll_ / SoulFC classes and found no Dragon Cannon twin (`Shot_Dll_SoulFC*` list has no matching class)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: no PS3 class to name, nothing compiled to read; the value tables are Xenon-only
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; value already CONFIRMED from the Xenon enchant reader `0x8245ede8`
