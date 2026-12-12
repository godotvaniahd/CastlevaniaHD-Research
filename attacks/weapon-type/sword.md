# Sword (weapon type 4)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 16 (0x10) | Alucard Sword | 0x4001 | 0x20020 | 100 | 10 / - | 10 | 7 | 29 | 40 | Alucard | - / 00 | cut |
| 17 (0x11) | Valmanway | 0x1 | 0x20020 | 100 | 5 / - | 0 | - | 29 | 10 | Soma + Alucard | 05 / 01 | rooted |
| 18 (0x12) | Kaladbolg | 0x4001 | 0x20020 | 100 | 15 / - | 0 | - | 29 | 39 | Soma | 22 / - | cut |
| 19 (0x13) | Badelaire | 0xc001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 30 | Alucard | - / 00 | cut |
| 20 (0x14) | Burtgang | 0x4001 | 0x20020 | 100 | 15 / - | 0 | - | 29 | 30 | Soma | 21 / - | cut |
| 21 (0x15) | Mystletain | 0x4041 | 0x20820 | 100 | 15 / - | 0 | - | 29 | 33 | Soma | 20 / - | cut |
| 22 (0x16) | Fragarach | 0x4001 | 0x20020 | 100 | 15 / - | 0 | - | 29 | 25 | Soma | 00 / - | cut |
| 23 (0x17) | Gram | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 22 | Alucard | - / 00 | cut |
| 24 (0x18) | Ice Brand | 0x4011 | 0x20220 | 100 | 20 / - | 0 | - | 29 | 21 | Soma | 18 / - | cut |
| 25 (0x19) | Laevatain | 0x4009 | 0x20120 | 100 | 20 / - | 13 | 25 | 29 | 15 | Soma + Alucard | 19 / 00 | cut |
| 26 (0x1a) | Joyeuse | 0x4001 | 0x20020 | 100 | 20 / - | 0 | - | 29 | 20 | Soma | 15 / - | cut |
| 27 (0x1b) | Hrunting | 0x4401 | 0x24020 | 100 | 20 / 10 | 13 | - | 29 | 18 | Soma + Alucard | 16 / 00 | cut |
| 28 (0x1c) | Agni's Flame | 0x4009 | 0x20120 | 100 | 15 / - | 0 | 9 | 29 | 15 | Alucard | - / 00 | cut |
| 29 (0x1d) | Indra's Light | 0x4021 | 0x20420 | 100 | 11 / - | 13 | 11 | 29 | 5 | Alucard | - / 00 | cut |
| 30 (0x1e) | Holy Sword | 0x4041 | 0x20820 | 100 | 10 / - | 13 | 21 | 29 | 18 | Alucard | - / 00 | cut |
| 31 (0x1f) | Mormegil | 0x4081 | 0x21020 | 100 | 10 / - | 13 | - | 29 | 18 | Alucard | - / 00 | cut |
| 32 (0x20) | Rahab's Frost | 0x4011 | 0x20220 | 100 | 12 / - | 13 | 23 | 29 | 7 | Alucard | - / 00 | cut |
| 33 (0x21) | Harper | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 18 | Alucard | - / 00 | cut |
| 34 (0x22) | Vorpal Blade | 0x1 | 0x20020 | 100 | 5 / - | 0 | - | 29 | 10 | Alucard | - / 01 | rooted |
| 35 (0x23) | Sword of Hador | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 17 | Alucard | - / 00 | cut |
| 36 (0x24) | Talwar | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 14 | Alucard | - / 00 | cut |
| 37 (0x25) | Jagdplaute | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 11 | Alucard | - / 00 | cut |
| 38 (0x26) | Bastard Sword | 0x4001 | 0x20020 | 100 | 14 / 10 | 13 | - | 29 | 12 | Soma + Alucard | 14 / 00 | cut |
| 39 (0x27) | Damascus Sword | 0x4001 | 0x20020 | 100 | 14 / 10 | 13 | - | 29 | 13 | Soma + Alucard | 14 / 00 | cut |
| 40 (0x28) | Bekatowa | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 8 | Alucard | - / 00 | cut |
| 41 (0x29) | Broadsword | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 9 | Alucard | - / 00 | cut |
| 42 (0x2a) | Saber | 0x4001 | 0x20020 | 100 | 10 / - | 13 | - | 29 | 6 | Soma + Alucard | 14 / 00 | cut |
| 43 (0x2b) | Cutlass | 0x4001 | 0x20020 | 100 | 15 / 10 | 13 | - | 29 | 10 | Soma + Alucard | 14 / 00 | cut |
| 44 (0x2c) | Scimitar | 0x4001 | 0x20020 | 100 | 10 / - | 0 | - | 29 | 7 | Alucard | - / 00 | cut |
| 45 (0x2d) | Gladius | 0x4001 | 0x20020 | 100 | 14 / 10 | 13 | - | 29 | 16 | Soma + Alucard | 04 / 00 | cut |
| 46 (0x2e) | Long Sword | 0x4001 | 0x20020 | 100 | 15 / - | 0 | - | 29 | 5 | Soma | 04 / - | cut |
| 47 (0x2f) | Alucart Sword | 0x4001 | 0x20020 | 100 | 10 / - | 12 | - | 29 | 3 | Alucard | - / 00 | cut |
| 48 (0x30) | Milican's Sword | 0x4801 | 0x28020 | 100 | 15 / 10 | 8 | - | 29 | 10 | Soma + Alucard | 17 / 0f | cut |
| 49 (0x31) | Short Sword | 0x4001 | 0x20020 | 50 | 15 / 10 | 8 | - | 29 | 4 | Soma + Alucard | 13 / 0f | cut |
| 50 (0x32) | Tyrfing | 0x201 | 0x22020 | 50 | 10 / - | 18 | - | 29 | 6 | Alucard | - / 00 | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x79: stand 0x79 -> OPD 14 `tatikougek` (29 ticks), crouch 0x7a -> 16 `shagamkogki`, air 0x7b -> 18; recovery 0x7d -> OPD 15 `modori` (21) / crouch 0x7e -> 17 (25). Crouch weapon y 16; **rows 0x10 / 0x87 (Alucard Sword) y -20, crouch -4** (Soma cannot equip row 0x10). Most rows 0x4001 (cut at landing); Valmanway 0x11 and Tyrfing 0x32 lack 0x4000.
- **Valmanway 0x11 / 0x8b**: no swing, slash chain cast (0.2 s), built (`WeaponSlash`, ATTACK_AND_CANDLES.md "Still open").
- **Laevatain 0x19 (Soma can equip it, mask 3)**: case 4 jumps to the katana push: `0x830ab720(0x19, mode 1, 0, 0, 0, 0, 6)` in the stand, crouch and air Enters, on top of the swing -> host `0x82584c58` = the flame stream, [cast-object/laevatain.md](../cast-object/laevatain.md). **Built for Soma 2026-11-17** (SW-1). Soma's DLL vt+0x3e0 (`0x830a6318`) returns (held x, or the facing when none; **0**): its second value is always 0, so the stream's angled variant (the class tests the vt+0x3e0 pair against zero, laevatain.md ctor) never happens for Soma: his Laevatain stream is always straight.

## Alucard
- Sword group (sword-alucard.md, 10/12): anims, stroke sets (rec+0x40 0 / 6), in-place cast rows 0x11 / 0x22 Vorpal / 0x8b, beam rows 0x10 (sparkle) / 0x19 Laevatain / 0x1d Indra / 0x20 Rahab / 0x87 on top of the swing; busy window per row (Alucard Sword tick 19). All built; cast-object docs.

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 4 | `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` | group 0x79, recovery 0x7d; 0x11 / 0x8b no swing; 0x19 Laevatain push | `SomaWeaponTable`; 0x19 flame stream built (SW-1, `soma_katana_laevatain_test`) | partial |
| Valmanway chain | exe `0x8258eec8` | four slashes | `WeaponSlash` | FAITHFUL |
| Laevatain stream | exe `0x82584c58` | flame stream (laevatain.md) | `AlucardStream` (Alucard only) | FAITHFUL for Alucard |
| Soma vt+0x3e0 | dllSoma `0x830a6318` | (held x or facing, 0) | n/a | CONFIRMED |
| Alucard sword group and cast / beam rows | sword-alucard.md | | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown (Valmanway 0.2 s; Alucard cast rows, sword-alucard.md).
- [x] 3. Cast state: Soma group 0x79 (29 ticks) + recovery 0x7d (21); Alucard sword group; landing per row.
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0) (rows 0x10 / 0x87: -20), crouch (0, 16) (-4)); Soma's Laevatain stream built (`SomaAttack._on_swing_start`, SW-1).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 5..20 f (table); cast objects in their docs; Soma's Laevatain stream (straight only) built (SW-1).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 100 (Short Sword / Tyrfing 50).
- [x] 8. Effects and draw: Soma `wp04`, `wp05`, `wp13..22`; Alucard `ar` 0, 1, 0xf.
- [x] 9. Sounds: SE 29 at the hit-object spawn (not for 0x11 / 0x8b on Soma, not for the Alucard cast rows).
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_sword`; cases soma_sword / soma_laevatain / alucard_sword / alucard_laevatain: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/soma_katana_laevatain_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc. Rows come from `weaponset_named.json` (CONFIRMED), Soma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0`, Soma vt+0x3e0 `0x830a6318`, damage `0x824519c8`, chain `0x8258eec8`, stream `0x82584c58` all read from the exe. Shipped: `SomaWeaponTable`, `WeaponSlash`, `AlucardAttack` / `AlucardStream`, `SomaAttack._on_swing_start` (SW-1). The one partial (Soma Enter case 4 row) is the weapon-art side (roadmap M2/22), not an inferred value.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. PS3 has no sword-specific class: the weapon type is the enum `PLAYER::WEAPON::TYPE` plus data accessors. Swing state machine = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_AttackStand` / `AttackSit` / `AttackAir` (our Soma groups 0x79 / 0x7a / 0x7b, Alucard sword group) with `Player::ReqMainWeaponAtk(bool)` starting it; the hit object is `WeaponNormal` (vtable: `Weapon` / `Shot` base, `Initialize`, `Update`, `OnHitCallback`, `Weapon::SetAttackCollision`, `SetAnimeID`, `SetDelay`, `SetStartTime`, `SetNoDamage`, `SetAnimeLimit`) = our weapon object with per-row re-hit and anim length; `PlayerWeapon` carries `SetAttackType`, `SetAttackPower`, `SetHitAttribute`, `SetBlow`, `SetInvincibleTime`, `SetStiffenTime` / `UpdateStiffenCount` (re-hit / stiffen). Per-weapon data accessors: `PLAYER::Manager::GetNormalWeaponAttack` / `GetNormalWeaponAttackParam`, `Player::GetNormalWeaponAttack` / `GetNormalWeaponInvincibleTime`, `GetWeaponAnimeSpeed` / `GetWeaponAnimeLimit` / `GetWeaponStiffType` / `GetEquipWeaponAnimeID` / `IsUseEquipWeaponData` / `GetWeaponOffset`, `Item::Manager::GetWeaponType` / `WeaponTypeToItemType` (our rec+8 / rec+0x0c / re-hit / busy / SE / ATK columns and stance offsets); weapon arts are `PLAYER::WeaponSkillSet` + `SomaAction_WeaponSkill` / `AlucardAction_WeaponSkill` (art o2a column; out of scope here, M2/22). The swing is ONE shared PS3 path reused by every type, so it is audited once in [shared/weapon-swing.md](../shared/weapon-swing.md); this doc cross-refs it. Data rows Xenon-CONFIRMED from `weaponset_named.json`; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names above (no new values; the PS3 symbol index carries no data tables). Valmanway's slash chain and the Laevatain stream are cast / shot objects covered in their own docs (cast-object/laevatain.md), not by a weapon-type class.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

## Sonnet fix list (sword, 2026-11-16)
- [x] **SW-1** `SomaAttack`: on the stand, crouch and air swing start of row 0x19, spawn `AlucardStream.setup_stream(0x19, facing, ...)` with Soma as owner and the angled variant off (Soma's vt+0x3e0 second value is always 0), power / re-hit of the hand; the swing goes on. Test: one stream per swing, straight, freed with the owner.
