# Bare Knuckles (row 0x79, fist group)

Kind: weapon-type. Used by: [Alucard](../../characters/alucard.md).
Migrated 2026-11-01 from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Bare Knuckles 0x79** (hand 2 start gear): fist anims, action lock vt+0x1f4 = obj+0x1e4 >= 0.0834 s (5 frames), SE 0x1d (`0x8301dac8`), voice 6. Built.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: fist group of the swing Enters (sword-alucard.md); SE `0x8301dac8`; built.
- [x] 2. Costs and gates: normal weapon swing.
- [x] 3. Cast state: fist anims 0xa3 / 0xa7, crouch 0xa4 / 0xa8, air 0xa5 / 0xa6; action lock 0.0834 s.
- [x] 4. Spawn: no object.
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: weapon OPD frame boxes.
- [x] 7. Damage: weapon ATK.
- [x] 8. Effects and draw: fist anims.
- [x] 9. Sounds: SE 0x1d, voice 6.
- [x] 10. Edge cases: as the sword group.
- [x] 11. Docs: FACTS rows.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Rendered: fist swing (row 0x79).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Fist / knuckle anims are the same shared swing (our groups 0xa3 / 0xa7); no type-specific PS3 class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
