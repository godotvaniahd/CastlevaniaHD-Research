# The Creature (soulset row 53, local 0x26)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `The Creature`, class o0c 4, o0e 43, value o22 1 .. o24 3, cap o34 3, MP 0. Game text: "Restore HP gradually.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 1, 2, 3.
- class 4: o0e 0x2b -> S+0x60 = regen block[0] += v; `0x8245b008` scales block[0] by **0.2** and hands it to the DLL (vt+0x74) = **HP per second**, the same slot as equipment effect t 7 (EQUIPMENT_EFFECTS.md 4; P::Update `0x830a8228` adds it every frame while alive).
- In play: HP regen v x 0.2 HP/s (0.2 / 0.4 / 0.6 at levels 1 / 2 / 3); none while dead (FACTS dead line).
- Godot: `Player.apply_equip` adds `enchant_stat[0x60]` to `hp_regen_equip` (x 0.2 HP/s); built 2026-11-21 (SO-P1).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 4 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x26 and no registry entry (0, 0x26)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x26 and no registry entry (0, 0x26)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x26 and no registry entry (0, 0x26)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x26 and no registry entry (0, 0x26)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: n/a: passive (no draw).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); no regen while dead (P+0x134); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P1): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): NO-TWIN: no PS3 shot class; enchant class 4 adds 0.2 x v HP/s regen (S+0x60), value Xenon-CONFIRMED; grepped vtables.tsv / all_symbols.tsv for the soul name, no class or dispatcher object (no registry entry for the local id)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: passive stat soul, no PS3 object, shader or data to read
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open and the PS3 build has no enchant-soul class to compare
