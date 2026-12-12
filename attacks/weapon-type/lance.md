# Lance (weapon type 18, 0x12)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md) only (every type-0x12 row has equip mask 1).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 124 (0x7c) | Gungner | 0x24 | 0x20480 | 150 | 8 / - | 0 | 2 | 30 | 25 | Soma | 68 / - | rooted |
| 125 (0x7d) | Longinus | 0x44 | 0x20880 | 150 | 28 / - | 0 | 4 | 30 | 52 | Soma | 47 / - | rooted |
| 126 (0x7e) | Geiborg | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 42 | Soma | 46 / - | rooted |
| 127 (0x7f) | Brionac | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 35 | Soma | 45 / - | rooted |
| 128 (0x80) | Trident | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 30 | Soma | 44 / - | rooted |
| 129 (0x81) | Lance | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 24 | Soma | 43 / - | rooted |
| 130 (0x82) | Halberd | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 18 | Soma | 12 / - | rooted |
| 131 (0x83) | Partisan | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 12 | Soma | 42 / - | rooted |
| 132 (0x84) | Spear | 0x4 | 0x20080 | 150 | 28 / - | 0 | 4 | 30 | 8 | Soma | 07 / - | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x8b: stand 0x8b -> OPD 51 (43 ticks), crouch 0x8c -> 52, air 0x8d -> 53; **no recovery**; crouch weapon y 16. No row has 0x4000 or 0x2000: rooted on landing, one-handed. No cast row.

## Alucard
- Cannot equip a lance (mask 1 only); his Enter would use the fist group.

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 0x12 | `0x830a15d8` | group 0x8b, no recovery | `SomaWeaponTable` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown.
- [x] 3. Cast state: group 0x8b (43 ticks), no recovery, rooted on landing.
- [x] 4. Spawn: weapon object at the feet + the stance offset (stand / air (0, 0), crouch (0, 16)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 28 f (Gungner 8 f).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 150.
- [x] 8. Effects and draw: `wp07`, `wp12`, `wp42..47`, `wp68`.
- [x] 9. Sounds: SE 30 at the hit-object spawn.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_lance`; cases soma_lance: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_equip_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc. Rows come from `weaponset_named.json` (CONFIRMED), Soma Enter case 0x12 `0x830a15d8`, damage `0x824519c8`; shipped in `SomaWeaponTable` (group 0x8b, no recovery).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` / `Player::ReqMainWeaponAtk` / `WeaponNormal` (see weapon-type/sword.md b). PS3 has no per-type class: the weapon type is the enum `PLAYER::WEAPON::TYPE` plus data accessors (`PLAYER::Manager::GetNormalWeaponAttack` / `GetNormalWeaponAttackParam`, `Player::GetWeaponAnimeLimit` / `GetWeaponStiffType` / `GetWeaponOffset`). No lance-specific PS3 class (Soma only, no cast row, no recovery: nothing extra to match). Data rows Xenon-CONFIRMED from `weaponset_named.json`; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only (the accessors above); no new values, the PS3 symbol index carries no data tables.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.
