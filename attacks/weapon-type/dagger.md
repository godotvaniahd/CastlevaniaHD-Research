# Dagger (weapon type 2)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 105 (0x69) | Cinquedea | 0x4004 | 0x20080 | 50 | 18 / - | 0 | - | 29 | 31 | Soma | 41 / - | cut |
| 106 (0x6a) | Shotel | 0x4001 | 0x20020 | 50 | 16 / - | 13 | 16 | 29 | 35 | Alucard | - / 0c | cut |
| 107 (0x6b) | Were Bane | 0x4004 | 0x20080 | 50 | 10 / - | 13 | - | 29 | 21 | Alucard | - / 11 | cut |
| 108 (0x6c) | Cutall | 0x4004 | 0x20080 | 50 | 10 / - | 0 | - | 29 | 9 | Soma | 40 / - | cut |
| 109 (0x6d) | Combat Knife | 0x4001 | 0x20020 | 50 | 18 / 6 | 4 | - | 29 | 8 | Soma + Alucard | 38 / 0a | cut |
| 110 (0x6e) | Holbein Dagger | 0x4001 | 0x20020 | 50 | 10 / - | 0 | - | 29 | 8 | Alucard | - / 01 | cut |
| 111 (0x6f) | Baselard | 0x4001 | 0x20020 | 50 | 18 / 6 | 4 | - | 29 | 5 | Soma + Alucard | 39 / 09 | cut |
| 112 (0x70) | Knife | 0x4001 | 0x20020 | 50 | 18 / - | 0 | - | 29 | 3 | Soma | 06 / - | cut |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x61: stand 0x61 -> OPD 48 `tannken` (18 ticks), crouch 0x62 -> 50, air 0x63 -> 49; recovery 0x65 -> OPD 47 (39 ticks) / crouch 0x66 -> 17 (25). Crouch weapon y 16. All rows 0x4001 / 0x4004 (cut at landing). No cast row.

## Alucard
- **Fist group** (type 2 is not in the sword list): 0xa3 / recovery 0xa7, crouch 0xa4 / 0xa8, air **0xa5 falling, 0xa6 only with down held** (the type-2 air rule). Except rows **0x6a Shotel / 0x6b Were Bane**, which Alucard counts as sword (0x79 / 0x7d). **Combat Knife 0x6d / Baselard 0x6f** use the knife stroke set (`0x83011788`: stand 0 / 1 with down, crouch 2 / 3, air 4 / 5). **Holbein Dagger 0x6e** is a cast row (0.1 s, voice 6 roll, body 0xd7 / 0xd8): [cast-object/holbein-dagger.md](../cast-object/holbein-dagger.md). Busy window opens early for Were Bane (tick 25).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 2 | `0x830a15d8` | group 0x61, recovery 0x65 | `SomaWeaponTable` | FAITHFUL |
| Alucard fist group / knife strokes | `0x83011ab8`, `0x83011788` | fist anims, rows 0x6a / 0x6b sword, knife stroke set | `AlucardAttack` | FAITHFUL |
| Holbein Dagger cast | `0x83012070` -> `0x82580f70` | cast row 0x6e | `AlucardHolbeinDagger` | see its doc |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown (Holbein 0.1 s, its doc).
- [x] 3. Cast state: Soma group 0x61 (18 ticks) + recovery 0x65; Alucard fist group / knife strokes; cut at landing.
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 16)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 10..18 f (Combat Knife / Baselard 18 / 6 for Alucard).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 50.
- [x] 8. Effects and draw: Soma `wp38..41`, `wp06`; Alucard `ar` 9..12, 0x11.
- [x] 9. Sounds: SE 29 at the hit-object spawn (Alucard: not for 0x6e).
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_dagger`; cases soma_dagger: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Fist group for Alucard = shared swing; cast object cross-ref only. The Holbein Dagger cast row 0x6e (`AlucardHolbeinDagger`) is a cast object covered in [cast-object/holbein-dagger.md](../cast-object/holbein-dagger.md), not by a weapon-type class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
