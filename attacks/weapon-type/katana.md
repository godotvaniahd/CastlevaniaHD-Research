# Katana (weapon type 8)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md), [Alucard](../../characters/alucard.md).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6 (0x6) | Muramasa | 0x4201 | 0x22020 | 100 | 17 / - | 13 | 19 | 63 | 52 | Soma + Alucard | 60 / 00 | cut |
| 7 (0x7) | Yasutsuna | 0x4001 | 0x20020 | 100 | 17 / 32 | 0 | 19 | 63 | 36 | Soma + Alucard | 69 / - | cut |
| 8 (0x8) | Osafune | 0x4001 | 0x20020 | 100 | 10 / 17 | 13 | 19 | 63 | 30 | Soma + Alucard | 58 / 00 | cut |
| 9 (0x9) | Kunitsuna | 0x4001 | 0x20020 | 100 | 10 / - | 0 | 19 | 63 | 25 | Soma | 59 / - | cut |
| 10 (0xa) | Masamune | 0x4001 | 0x20020 | 100 | 17 / - | 13 | 19 | 63 | 20 | Soma + Alucard | 57 / 00 | cut |
| 11 (0xb) | Kotetsu | 0x4001 | 0x20020 | 100 | 10 / - | 0 | 6 | 63 | 15 | Soma | 56 / - | cut |
| 12 (0xc) | Katana | 0x4001 | 0x20020 | 100 | 10 / 12 | 13 | 6 | 63 | 10 | Soma + Alucard | 10 / 00 | cut |
| 13 (0xd) | Blunt Sword | 0x4001 | 0x20020 | 100 | 10 / 12 | 15 | - | 29 | 5 | Soma + Alucard | 55 / 00 | cut |
| 14 (0xe) | Takemitsu | 0x4002 | 0x20040 | 100 | 12 / - | 11 | - | 29 | 3 | Alucard | - / 0e | cut |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0x9d: stand 0x9d -> OPD 62 `katana` (36 ticks), crouch 0x9e -> 64, air 0x9f -> 63; recovery 0xa1 -> OPD 65 (44 ticks) / crouch 0xa2 -> 66 (57). Crouch weapon y 16. All rows 0x4001 / 0x4002 / 0x4201 (cut at landing; Muramasa adds curse 0x2000).
- **Cast on top of the swing (CONFIRMED, all three Enters)**: rows **6 Muramasa, 7 Yasutsuna, 10 Masamune** (and DLC 0x8d / 0x8e) call `0x830ab720(row, mode 1, 0, 0, 0, 0, 6)` in the stand, crouch and air Enters (condition `5 < row < 8 || row == 10 || 0x8c < row < 0x8f`), so Soma's swing also launches the katana wave `0x82584110` (host factory `0x8248a0e0` cases 6 / 7 / 10 / 0x8d / 0x8e): the same object as Alucard's, [cast-object/katana-wave.md](../cast-object/katana-wave.md). Soma's swing is not cancelled (unlike Alucard's cast row 7 / 0x8d, which casts instead of swinging while he moves). **Built for Soma 2026-11-17** (KA-1).

## Alucard
- Sword group: body 0x79 / 0x7d. **Takemitsu 0xe**: own 4-anim stroke set SS11 (posture 0..3), no NANAME / J_SHITA crouch-down variants. Rows 7 / 0x8d are Alucard cast rows (0.1 s cooldown, in-place cast while moving, `0x83012070`); rows 6 / 10 / 0x8e push the wave on top of the swing (beam rows). Built: `AlucardKatanaWave`.

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 8 | `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` | group 0x9d, recovery 0xa1; rows 6 / 7 / 10 / 0x8d / 0x8e push the wave | `SomaWeaponTable` (group); push built (`SomaAttack._on_swing_start`) | FAITHFUL |
| Katana wave | exe `0x82584110` (row param) | wave object (katana-wave.md) | `AlucardKatanaWave` (Alucard only) | FAITHFUL for Alucard |
| Alucard sword group / Takemitsu strokes / cast rows | `0x83011ab8`, `0x830115a0`, `0x83012070` | sword anims, SS11 set, 7 / 0x8d cast rows | `AlucardAttack` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown for Soma (the wave rides on every swing); Alucard rows 7 / 0x8d 0.1 s.
- [x] 3. Cast state: Soma group 0x9d (36 ticks) + recovery 0xa1 (44); Alucard sword group / SS11; cut at landing.
- [x] 4. Spawn: weapon object at the feet + the stance offset (Soma stand / air (0, 0), crouch (0, 16); the wave at the body-rect middle (katana-wave.md)); Soma's katana wave built (`SomaAttack._on_swing_start`, KA-1).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 10 / 17 f (Alucard 12 / 17 / 32 f); the wave per katana-wave.md; Soma spawns the same class (KA-1).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 100; Muramasa curse flag 0x2000.
- [x] 8. Effects and draw: Soma `wp55..60`, `wp69`, `wp10`; Alucard `ar` 0 / 0xe.
- [x] 9. Sounds: SE 63 (katanas; Blunt Sword / Takemitsu 29) at the hit-object spawn.
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_katana_muramasa`; cases soma_katana_muramasa / alucard_katana_wave: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/soma_katana_laevatain_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Takemitsu SS11 strokes and cast-on-swing rows are data / cast objects on the shared swing; cast object cross-ref only. The Muramasa / Yasutsuna / Masamune cast rows (and the wave) are cast objects covered in [cast-object/katana-wave.md](../cast-object/katana-wave.md), not by a weapon-type class.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

## Sonnet fix list (katana, 2026-11-16)
- [x] **KA-1** `SomaAttack`: on the stand, crouch and air swing start of rows 6 / 7 / 10 / 0x8d / 0x8e, spawn `AlucardKatanaWave.setup_wave(row, facing, ...)` at the body-rect middle with Soma as the owner (power = the hand's weapon ATK, re-hit / key of the hand), the swing goes on. Test: one wave per swing in each stance, freed with the owner.
