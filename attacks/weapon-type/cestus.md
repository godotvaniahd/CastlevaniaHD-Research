# Cestus (weapon type 10)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 51 (0x33) | Mach Punch | 0x4002 | 0x20040 | 50 | 5 / - | 0 | - | 29 | 10 | Soma | 64 / - | cut |
| 52 (0x34) | Fist of Tulkas | 0x4002 | 0x20040 | 50 | 10 / - | 4 | 13 | 29 | 40 | Alucard | - / 18 | cut |
| 53 (0x35) | Whip Knuckle | 0x4002 | 0x20040 | 50 | 10 / - | 0 | - | 29 | 30 | Soma | 62 / - | cut |
| 54 (0x36) | Kaiser Knuckle | 0x4002 | 0x20040 | 50 | 10 / - | 4 | 12 | 29 | 25 | Soma + Alucard | 63 / 19 | cut |
| 55 (0x37) | Jewel Knuckles | 0x4002 | 0x20040 | 50 | 10 / - | 4 | - | 29 | 14 | Alucard | - / 17 | cut |
| 56 (0x38) | Cestus | 0x4002 | 0x20040 | 50 | 10 / - | 0 | - | 29 | 11 | Soma | 61 / - | cut |
| 57 (0x39) | Blue Knuckles | 0x4002 | 0x20040 | 50 | 15 / - | 0 | - | 29 | 11 | Alucard | - / - | cut |
| 58 (0x3a) | Brass Knuckles | 0x4002 | 0x20040 | 50 | 10 / - | 0 | - | 29 | 7 | Soma | 61 / - | cut |
| 59 (0x3b) | Knuckle Dusters | 0x4002 | 0x20040 | 50 | 10 / - | 4 | - | 29 | 3 | Alucard | - / 16 | cut |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0xa3: stand 0xa3 -> OPD 57 `tatikougek` (12 ticks), crouch 0xa4 -> 59, air 0xa5 -> 58; recovery 0xa7 -> OPD 60 (69 ticks) / crouch 0xa8 -> 61 (60). Voice class 6 (`0x830ac3d8(6)`, the knuckle / default group). **Every type that is not listed in the Enter switch falls into this group** (the `default:` label sits above `case 10`: types 0, 1, 3, 13..16, 19, 20 such as Bare Knuckles and the Tonfa); row 0x4c Nunchakus (type 20) leaves through that default to the no-swing cast (0.5 s). Crouch weapon y 16. All rows 0x4002 (element 1 = 0x40, cut at landing).

## Alucard
- Knuckle group (type 10): own anims (sword-alucard.md: fist / knuckles 0xa3 / 0xa7, crouch 0xa4 / 0xa8, air 0xa5 rising / 0xa6 falling); stroke pick type 10 = the 4-anim set (posture 0..3); **weapon depth stays in front of the body during the swing** (type 10 is the exception to the -0.1 rule, `0x8246feb0`). Busy window: Knuckle_TACHI repeats frame 0 (4 steps), fist body 6 ticks. **Blue Knuckles (0x39)** is a cast row (0.5 s, `0x8257f258`): [cast-object/blue-knuckles.md](../cast-object/blue-knuckles.md); Bare Knuckles (row 0x79, type 0): [bare-knuckles.md](bare-knuckles.md).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 10 / default | `0x830a15d8` | group 0xa3, recovery 0xa7, voice 6; default types land here; row 0x4c -> `0x830a19f8` | `SomaWeaponTable.DEFAULT_GROUP`, `is_no_swing` | FAITHFUL |
| Alucard knuckle group | `0x83011ab8`, stroke `0x830115a0` | own anims and 4-anim stroke set | `AlucardAttack` | FAITHFUL |
| Blue Knuckles cast | `0x83012070` -> `0x8257f258` | cast row 0x39 | `AlucardBlueKnuckles` | see its doc |
| Weapon depth | exe `0x8246feb0` | type 10 keeps +0.1 for Alucard | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown (Blue Knuckles 0.5 s, its doc).
- [x] 3. Cast state: Soma group 0xa3 (12 ticks) + recovery 0xa7 (69); Alucard knuckle anims; cut at landing (0x4000).
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 16)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 5 f (Mach Punch) / 10 f / 15 f (Blue Knuckles).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 50.
- [x] 8. Effects and draw: Soma `wp61..64`, Alucard `ar` 16..19; Alucard's knuckles drawn in front (type 10).
- [x] 9. Sounds: SE 29 at the hit-object spawn; voice class 6 on Soma.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_cestus`; cases soma_cestus: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Knuckle group = shared swing; cast object cross-ref only. The Blue Knuckles cast row 0x39 (`AlucardBlueKnuckles`) is a cast object covered in [cast-object/blue-knuckles.md](../cast-object/blue-knuckles.md), not by a weapon-type class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
