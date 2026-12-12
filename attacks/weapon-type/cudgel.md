# Cudgel (weapon type 11)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 60 (0x3c) | Mjollnjr | 0x22 | 0x20440 | 200 | 12 / - | 0 | - | 29 | 28 | Soma | 51 / - | rooted |
| 61 (0x3d) | Morning Star | 0x2 | 0x20040 | 200 | 45 / 16 | 11 | - | 29 | 15 | Soma + Alucard | 50 / 06 | rooted |
| 62 (0x3e) | Moon Rod | 0x2 | 0x20040 | 200 | 16 / - | 11 | 8 | 29 | 40 | Alucard | - / 07 | rooted |
| 63 (0x3f) | Holy Rod | 0x42 | 0x20840 | 200 | 16 / - | 11 | 22 | 29 | 25 | Alucard | - / 03 | rooted |
| 64 (0x40) | Star Flail | 0x2 | 0x20040 | 200 | 16 / - | 11 | 17 | 29 | 19 | Alucard | - / 05 | rooted |
| 65 (0x41) | Mace | 0x2 | 0x20040 | 200 | 45 / 16 | 11 | - | 29 | 5 | Soma + Alucard | 48 / 04 | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x97: stand 0x97 -> OPD 54 `yoko`, crouch 0x98 -> 55, air 0x99 -> 56 (**the axe body anims**, 68 ticks); **no recovery**; crouch weapon y **8**. No row has 0x4000 or 0x2000: rooted on landing, one-handed, no voice class. No cast row.

## Alucard
- Sword group (types 3..8, 0xb, 0xf): body 0x79 / recovery 0x7d (OPD 47 / 48). **Maces** play their weapon strokes (SS03_TACHI 13 steps 37 ticks for Morning Star / Mace / Moon Rod, SS04 17 steps 37 ticks for Holy Rod / Star Flail) under body OPD 47 (27 ticks): strike frame 4 over body frames 212 / 213, weapon hidden at tick 27 (sword-alucard.md "Swing timing", built, `alucard_mace_render`). Busy window opens early only for Holy Rod / Star Flail (tick 16). Mjollnjr has no Alucard set (mask 1).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 0xb | `0x830a15d8` | group 0x97 (axe anims), no recovery, crouch y 8 | `SomaWeaponTable` | FAITHFUL |
| Alucard sword group | `0x83011ab8` | body 0x79 / 0x7d, mace stroke sets | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown.
- [x] 3. Cast state: Soma group 0x97 (68 ticks), no recovery; Alucard sword group with the mace timing; rooted on landing (Soma).
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 8)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 45 / 16 f (Morning Star, Mace), 12 / 16 f.
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 200.
- [x] 8. Effects and draw: Soma `wp48 / 50 / 51`, Alucard `ar` 3..7.
- [x] 9. Sounds: SE 29 at the hit-object spawn.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_cudgel`; cases soma_cudgel: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Cudgel shares the axe body anims through the same shared swing; no type-specific PS3 class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
