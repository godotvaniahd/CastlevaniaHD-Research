# Axe (weapon type 9)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md) only (every type-9 row has equip mask 1).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 (0x0) | Death Scythe | 0x2201 (2H) | 0x22020 | 200 | 45 / - | 0 | 3 | 31 | 80 | Soma | 67 / - | rooted |
| 1 (0x1) | Golden Axe | 0x2001 (2H) | 0x20020 | 200 | 45 / - | 0 | 5 | 31 | 55 | Soma | 54 / - | rooted |
| 2 (0x2) | Great Axe | 0x2001 (2H) | 0x20020 | 200 | 45 / - | 0 | 5 | 31 | 35 | Soma | 53 / - | rooted |
| 3 (0x3) | Bhuj | 0x2001 (2H) | 0x20020 | 200 | 45 / - | 0 | 5 | 31 | 27 | Soma | 52 / - | rooted |
| 4 (0x4) | Battle Axe | 0x2001 (2H) | 0x20020 | 200 | 45 / - | 0 | 5 | 31 | 16 | Soma | 49 / - | rooted |
| 5 (0x5) | Axe | 0x2001 (2H) | 0x20020 | 200 | 45 / - | 13 | 5 | 31 | 8 | Soma | 08 / - | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x91: stand 0x91 -> p_soma OPD 54 `yoko` (68 ticks), crouch 0x92 -> 55, air 0x93 -> 56; **no recovery** (Enter `0x830a15d8` case 9 leaves the recovery id 0). Crouch weapon y offset **8** (class 5 / 9 / 0xb). Every row is two-handed (0x2000): voice class 5 (`0x830ac3d8(5)`). No row has 0x4000: an air swing that lands roots Soma until the swing ends (V-observed 2026-10-18, rule decoded 2026-10-23). No cast row. Weapon frame boxes of `p_wp08` (the Axe): ATTACK_AND_CANDLES.md 1c "Axe swing data" (13 steps, 59 ticks; behind the head, overhead, in front at floor level).

## Alucard
- Cannot equip an axe (no row has mask bit 2). His Enter would put type 9 in the fist group (0xa3 / 0xa7; air 0xa5 only).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 9 | `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` | group 0x91, no recovery, crouch y 8, voice 5 (2H) | `SomaWeaponTable` (GROUPS, CROUCH_LOW_TYPES) | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; two-handed (both hands), no cooldown.
- [x] 3. Cast state: group 0x91 (68 ticks), no recovery, rooted on landing (no 0x4000).
- [x] 4. Spawn: weapon object at the feet + the stance offset (stand / air (0, 0), crouch (0, 8)).
- [x] 5. Object state machine: weapon anim of the row's `wp` OPD (Axe 59 ticks under the 68-tick body anim: the weapon is gone for the last 9 ticks); re-hit 45 f = 0.751 s.
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 200 (strong knock-back on a player in Survival).
- [x] 8. Effects and draw: `wp08` / `wp49` / `wp52` / `wp53` / `wp54` / `wp67` by row, depth body + 0.1 (Soma).
- [x] 9. Sounds: SE 31 (rec+0x2e) at the hit-object spawn (vt+0x41c = 1); attack voice 1..4 roll + class 5.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_axe`; cases soma_axe: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Axe has no type-specific PS3 class (Soma group 0x91, no recovery; the axe body anims are shared with the cudgel).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
