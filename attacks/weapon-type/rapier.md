# Rapier (weapon type 6)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 114 (0x72) | Kris Naga | 0x4004 | 0x20080 | 100 | 30 / - | 0 | - | 29 | 45 | Soma | 36 / - | cut |
| 115 (0x73) | Estoc | 0x4004 | 0x20080 | 100 | 30 / - | 18 | - | 29 | 38 | Soma + Alucard | 33 / 12 | cut |
| 116 (0x74) | Small Sword | 0x4004 | 0x20080 | 100 | 30 / - | 0 | - | 29 | 29 | Soma | 32 / - | cut |
| 117 (0x75) | Main Gauche | 0x4004 | 0x20080 | 100 | 30 / - | 0 | - | 29 | 19 | Soma | 31 / - | cut |
| 118 (0x76) | Fleuret | 0x4004 | 0x20080 | 100 | 30 / - | 0 | - | 29 | 10 | Soma | 30 / - | cut |
| 119 (0x77) | Rapier | 0x4004 | 0x20080 | 100 | 30 / 10 | 13 | 24 | 29 | 5 | Soma + Alucard | 03 / 10 | cut |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x6d: stand 0x6d -> OPD 44 `tuki` (33 ticks), crouch 0x6e -> 46, air 0x6f -> 45; recovery 0x71 -> OPD 47 (39) / crouch 0x72 -> 17 (25). Crouch weapon y 16. All rows 0x4004 (element 2 = 0x80, cut at landing). No cast row; **no lunge for Soma** (dllSoma has no 0x73 compare).

## Alucard
- Sword group: body 0x79 / 0x7d. **Estoc 0x73**: own thrust lunge (anim 0xdf, 200 px/s, brake 400, thrust frame held by the weapon clock cap): [estoc.md](estoc.md). Rapier 0x77: busy window opens at tick 25 (sword-alucard.md).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 6 | `0x830a15d8` | group 0x6d, recovery 0x71 | `SomaWeaponTable` | FAITHFUL |
| Alucard sword group / Estoc | `0x83011ab8`, `0x83011ec0`, `0x83012c50` | sword anims; Estoc lunge (estoc.md) | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown.
- [x] 3. Cast state: Soma group 0x6d (33 ticks) + recovery 0x71; Alucard sword group / Estoc lunge; cut at landing.
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 16)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 30 f (Rapier 30 / 10).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 100.
- [x] 8. Effects and draw: Soma `wp03`, `wp30..36`; Alucard `ar` 0x10 / 0x12.
- [x] 9. Sounds: SE 29 at the hit-object spawn.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_rapier`; cases soma_rapier: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc. Rows `weaponset_named.json` (CONFIRMED), Soma Enter case 6 `0x830a15d8`, Alucard sword group `0x83011ab8` / `0x83011ec0` / `0x83012c50`; shipped in `SomaWeaponTable`, `AlucardAttack`. Estoc's lunge is its own cast doc ([estoc.md](estoc.md)).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_AttackStand` / `AttackSit` / `AttackAir` started by `Player::ReqMainWeaponAtk`, hit object `WeaponNormal` (see weapon-type/sword.md b). PS3 has no per-type class: the weapon type is the enum `PLAYER::WEAPON::TYPE` plus data accessors (`PLAYER::Manager::GetNormalWeaponAttack` / `GetNormalWeaponAttackParam`, `Player::GetWeaponAnimeLimit` / `GetWeaponStiffType` / `GetWeaponOffset`). No rapier-specific PS3 class; the Estoc thrust lunge is an Alucard action detail covered in estoc.md, not a weapon-type class. Data rows Xenon-CONFIRMED from `weaponset_named.json`; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (the accessors above); no new values, the PS3 symbol index carries no data tables.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
