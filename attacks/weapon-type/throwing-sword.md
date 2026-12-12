# Throwing Sword (weapon type 1)

Kind: weapon-type. Used by: [Alucard](../../characters/alucard.md) only (the one row, Heaven's Sword 0x78, has equip mask 2).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 120 (0x78) | Heaven's Sword | 0x1 | 0x20020 | 100 | 16 / - | 0 | 20 | 29 | 30 | Alucard | - / 01 | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Cannot equip it. Type 1 would fall into Soma's default (type-10) group.

## Alucard
- Type 1 is in Alucard's **fist group** (0xa3 / 0xa7, air 0xa5 only: types 0, 1, 9, >= 0x10). Row **0x78 Heaven's Sword** is a cast row (`0x83012070`: cooldown **1.0 s**, push category 1 -> host `0x82581eb8`; body 0x7d / crouch 0x84, in-place cast while moving, no body anim in the air): the boomerang object is [cast-object/heavens-sword.md](../cast-object/heavens-sword.md) (11/12, built `AlucardHeavensSword`). Alucard vt+0x41c = 0 for 0x78 (the cast plays its own SE). Art o2a 20 (weapon skill row 19, Alucard art range 6..0x18).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Alucard cast row 0x78 | `0x83012070` -> `0x8301cc38` -> host `0x82581eb8` | 1.0 s cooldown, cast | `AlucardAttack`, `AlucardHeavensSword` | FAITHFUL |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; cast cooldown 1.0 s (`obj+0x1f8[kind]`).
- [x] 3. Cast state: Alucard cast row: in place while moving, body 0x7d / 0x84 standing still, none in the air.
- [x] 4. Spawn: weapon object at the feet + the stance offset (no weapon swing object of its own beyond the cast; the boomerang at the body-rect middle (heavens-sword.md)).
- [x] 5. Object state machine: Heaven's Sword boomerang (its doc).
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table). The thrown sword's boxes: heavens-sword.md.
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 100.
- [x] 8. Effects and draw: `ar` 1 + the boomerang (its doc).
- [x] 9. Sounds: no host SE (vt+0x41c 0); the cast's own SE (its doc).
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_throwing_sword`; cases soma_throwing_sword: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/weapon_thrown_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc. Row 0x78 Heaven's Sword cast row (`0x83012070`, cooldown 1.0 s, host `0x82581eb8`) read from the exe; the boomerang itself is in [cast-object/heavens-sword.md](../cast-object/heavens-sword.md).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Weapon host = `Wp_HeavensSword` (`Initialize`, `AddBlur`, `OnHitObject`, `OnShieldHitCallback`, `SetAttackCollision`) = our host `0x82581eb8`; the flying blade = `Shot_WpHeavensSword` (`Initialize`, `Rotate`, `KillAllChildren`, `Dead`, `ShotFlash`, `OnHitObject`, shield / non-shield callbacks, `Draw`) with `Shot_WpHeavensSwordFlash` as its child effect, all covered by the heavens-sword cast-object doc (its own audit). The one row is in Alucard's fist group = `AlucardAction_AttackStand` / `AttackSit` / `AttackAir` via `Player::ReqMainWeaponAtk`; the 1.0 s cooldown and in-place cast are DLL data Xenon-CONFIRMED. No mismatch. `Wp_Boomerang` / `CShot_Boomerang` is a different PS3 class (not this row).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `Rotate` / `AddBlur` / `ShotFlash` name the spin, trail and flash children we already read. No data tables on PS3, so no new values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; FACTS.md unchanged.
