# Mimic (soulset row 61, local 0x2e)

Kind: soul (enchant, passive). Used by: [Soma](../../characters/soma.md). Data row: `Mimic`, class o0c 8, o0e 58, value o22 1 .. o24 9, cap o34 9, MP 0. Game text: "Gain money when taking damage.". **Opus soul triage 2026-11-21** (characters/soma.md "Soul triage 2026-11-21").

## Effect (CONFIRMED from the exe unless tagged)
- Applied in `0x8245ede8` (enchant switch; called for every equipped soul item, item kind 6, by the per-item accumulator, decompile line ~353634); v = o22 + (o24 - o22) x (L - 1) / (cap - 1) with L = the soul level capped at o34 (FACTS "Soul stat value"). Values by level: 1, 2, 3, 4, 5, 6, 7, 8, 9.
- class 8: int S+0x74 (block[5]) += v; `0x8245b008` copies block[5] to player **+0xb70**, the coin count of the hurt gold drop `0x82452df0` (+0xb70 coins, item id 1, flags 2, around the player on every hurt; skipped in Survival; FACTS hurt gold line, whose "equipment source" is this block slot).
- In play: +1..9 coins dropped around Soma each time he is hurt (v = 1..9 by level).
- Godot: `enchant_stats` 0x74 -> `Player.hurt_coins`, `Pickup.spawn_hurt_coins` from `PlayerDamage.take_hit` (0x82452df0 spread, none in Survival); built 2026-11-21 (SO-P4). The y offset is rand -8..7 as compiled (`0x825c08c8(-8, 8)`); the point is player `+0x8ec / +0x8f0` = the body-rect middle (written every update from `0x82448730`; read 2026-11-22, CONFIRMED; the build's `body_rect().get_center()` is right); x = int(px) + (2 L i) / (n - 1) - L (integer division, L = 4 below 4 coins else 8; n = 1 -> px), as built.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: `0x8245ede8` class 8 branch (writer) and the reader above; FAITHFUL / built as in "Godot".
- [x] 2. Costs and gates: MP 0, enchant slot (equip word 13, slot class 0xd for o0c 3, 4, 6, 7, 8, 11, 12; FACTS); level by soul count capped at o34; active while equipped, no button.
- [x] 3. Cast state: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x2e and no registry entry (0, 0x2e)).
- [x] 4. Spawn: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x2e and no registry entry (0, 0x2e)).
- [x] 5. Object state machine: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x2e and no registry entry (0, 0x2e)).
- [x] 6. Boxes: n/a: passive enchant soul (soulset type 22, o2a 0, slot word 13; no dispatcher object: no case for local 0x2e and no registry entry (0, 0x2e)).
- [x] 7. Damage: no damage; the value above (formula, offsets, reader).
- [x] 8. Effects and draw: coins = the shared hurt gold drop objects.
- [x] 9. Sounds: n/a: passive (`0x8245ede8` and its reader push no SE).
- [x] 10. Edge cases: one enchant slot (one enchant soul at a time); skipped in Survival (FACTS hurt gold line); co-op: per player (each player's own block).
- [x] 11. Docs: values in FACTS ("Enchant classes 4 / 6 / 7 / 8" line, 2026-11-21).
- [x] 12. Render + test: passive enchant, no object to render. Built 2026-11-21 (SO-P4): test `godot/tests/characters/soma_souls_1121_test.gd`.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (values CONFIRMED from the exe)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): NO-TWIN: no PS3 shot class; passive enchant soul (class o0c 8: +n coins dropped when hurt, `0x8245ede8` -> player +0xb70 -> hurt gold drop `0x82452df0`), value Xenon-CONFIRMED. Grepped `all_symbols.tsv` for HurtCoin / HurtGold / Soul Mimic (no hit); the only `Mimic` class in `vtables.tsv` is the chest enemy (`Mimic::Initialize / IsWalk / OnDead`), unrelated to the soul.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: no player enchant code reachable by name; the enemy Mimic is a different object.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item.
