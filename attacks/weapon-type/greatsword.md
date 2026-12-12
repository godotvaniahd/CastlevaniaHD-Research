# Greatsword (weapon type 5)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 78 (0x4e) | Claimh Solais | 0x2041 (2H) | 0x20820 | 200 | 36 / - | 0 | 1 | 172 | 70 | Soma | 02 / - | rooted |
| 79 (0x4f) | Final Sword | 0x2001 (2H) | 0x20020 | 200 | 16 / - | 0 | 4 | 172 | 38 | Soma | 29 / - | rooted |
| 80 (0x50) | Balmung | 0x2001 (2H) | 0x20020 | 200 | 36 / - | 0 | 4 | 172 | 48 | Soma | 28 / - | rooted |
| 81 (0x51) | Ascalon | 0x2001 (2H) | 0x20020 | 200 | 36 / - | 0 | 4 | 172 | 42 | Soma | 27 / - | rooted |
| 82 (0x52) | Dainslef | 0x2001 (2H) | 0x20020 | 200 | 36 / 12 | 15 | 18 | 172 | 31 | Soma + Alucard | 26 / 1a | rooted |
| 83 (0x53) | Durandal | 0x2001 (2H) | 0x20020 | 200 | 36 / - | 0 | 4 | 172 | 35 | Soma | 25 / - | rooted |
| 84 (0x54) | Great Sword | 0x2001 (2H) | 0x20020 | 200 | 36 / 12 | 18 | 14 | 172 | 27 | Soma + Alucard | 01 / 12 | rooted |
| 85 (0x55) | Daybreak | 0x2001 (2H) | 0x20020 | 200 | 12 / - | 13 | 10 | 172 | 44 | Alucard | - / 08 | rooted |
| 86 (0x56) | Obsidian Sword | 0x2001 (2H) | 0x20020 | 200 | 12 / - | 13 | 14 | 172 | 22 | Alucard | - / 13 | rooted |
| 87 (0x57) | Terror Bear | 0x2002 (2H) | 0x20040 | 200 | 8 / - | 0 | 4 | 172 | 6 | Soma | 70 / - | rooted |
| 88 (0x58) | Zweihander | 0x2001 (2H) | 0x20020 | 200 | 12 / - | 15 | 14 | 172 | 16 | Alucard | - / 14 | rooted |
| 89 (0x59) | Flamberge | 0x2001 (2H) | 0x20020 | 200 | 12 / - | 15 | 14 | 172 | 12 | Alucard | - / 15 | rooted |
| 90 (0x5a) | Claymore | 0x2001 (2H) | 0x20020 | 200 | 36 / 12 | 15 | 14 | 172 | 20 | Soma + Alucard | 23 / 12 | rooted |
| 91 (0x5b) | Falchion | 0x2001 (2H) | 0x20020 | 200 | 36 / 12 | 16 | 4 | 172 | 6 | Soma + Alucard | 24 / 00 | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x85: stand 0x85 -> OPD 27 `yoko` (55 ticks), crouch 0x86 -> 29, air 0x87 -> 28; **no recovery**; crouch weapon y **8**. Every row is two-handed (0x2000, voice class 5) and lacks 0x4000 (rooted on landing). No cast row.

## Alucard
- Sword group: body 0x79 / recovery 0x7d; stroke set by rec+0x40 (Falchion 6 = SS01, others 0). Busy byte 13..18 (table).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 5 | `0x830a15d8` | group 0x85, no recovery, crouch y 8, voice 5 | `SomaWeaponTable` | FAITHFUL |
| Alucard sword group | `0x83011ab8` | body 0x79 / 0x7d | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; two-handed, no cooldown.
- [x] 3. Cast state: Soma group 0x85 (55 ticks), no recovery, rooted on landing; Alucard sword group.
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 8)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 36 f (Alucard 12 f where b1 is set), Daybreak / Obsidian / Zweihander / Flamberge 12 f, Terror Bear 8 f.
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 200.
- [x] 8. Effects and draw: Soma `wp01`, `wp23..29`, `wp70`, `wp02`; Alucard `ar` 1a, 12..15, 8.
- [x] 9. Sounds: SE 172 at the hit-object spawn; voice class 5 (two-handed).
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_greatsword`; cases soma_greatsword: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Greatsword shares the swing through the same path (two-handed flag is a data column); no type-specific PS3 class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
