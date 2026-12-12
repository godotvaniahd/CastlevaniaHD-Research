# Succubus (soulset row 34, local 0x13)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `Succubus`, class o0c 7, o0e 59, value o22 1 .. o24 2, cap o34 3, MP 0. Game text: "Absorb HP when attacking.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 1, 1.5, 2.
- class 7: S+0x70 (regen block[4]) += v; `0x8245b008` copies block[4] to player **+0xb6c**. Each time a player-owned attack deals damage (hit paths call `0x8245f228(attack, victim)`; it posts message **0x114** to the attack's owner when the owner has +0x930 == 1), the owner's message handler `0x82460b38` case 0x114 calls `0x8244e268(+0xb6c)` when +0xb6c > 0: the heal routine (applies only when the value is >= 1 or <= -1; HP += int(value) through vt+0x84, heal digits `0x82454000(.., 0, -int)`).
- In play: Heal **int(v) HP per damaging hit**: v = 1 / 1.5 / 2 at levels 1 / 2 / 3, so +1 / +1 / +2 HP. Any of the owner's damaging attacks (weapon, soul shots, familiars) counts; one message per damage event.
- Godot: `Player.on_dealt_damage` (called after every damaging hit in CharacterAttack / CharacterSpells / SomaGuardian) heals int(v) HP, `enchant_stats` 0x70 -> `Player.succubus_heal`; built 2026-11-21 (SO-P3). Level steps follow FACTS (cap 3: v 1 for levels 1-4, 1.5 for 5-8, 2 for 9; the fix list's 'levels 1 / 2 / 3' was shorthand).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 7 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x13 and no registry entry (0, 0x13)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x13 and no registry entry (0, 0x13)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x13 and no registry entry (0, 0x13)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x13 and no registry entry (0, 0x13)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: heal digits through `0x82454000` (shared heal popup).
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); value < 1 heals nothing (gate in `0x8244e268`); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P3): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): NO-TWIN: no PS3 shot class; enchant class 7 heals int(v) HP per damaging hit (message 0x114, +0xb6c), value Xenon-CONFIRMED; grepped vtables.tsv / all_symbols.tsv for the soul name, no class or dispatcher object (no registry entry for the local id)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: passive stat soul, no PS3 object, shader or data to read
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open and the PS3 build has no enchant-soul class to compare
