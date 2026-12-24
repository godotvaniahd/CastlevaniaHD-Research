# Estoc (row 0x73, rapier lunge; built 2026-11-16)

Kind: weapon-type. Used by: [Alucard](../../characters/alucard.md).
Migrated 2026-11-01 from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Estoc 0x73** (BUILT 2026-11-16, ES-B1 / ES-W1): stand / air Enter anim 0xdf SSWORD_ESTOCK, vx = 200 x facing, obj+0x1f4 = 0.0834 s; the update brakes with accel -+400 until vx = 0 (`0x8301c840`) and clears the lunge flag at 0.5088 s (`0x83040cd0` / `0x83040cd8`); crouch Estoc becomes the stand lunge 0x17 when obj+0x254 (on ground) is set, else idle 8.

## Routines (Opus 2026-11-16, dllAlucard)
No object: the Estoc is a body lunge inside the sword swing states; the hit boxes are the weapon sprite's OPD frame boxes (sword group, [sword-alucard.md](sword-alucard.md)).
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| stand Enter 0x17 | `0x83011ab8` (branch at `0x83011bd4`) | row 0x73: body anim **0xdf** SSWORD_ESTOCK, recovery anim id `obj+0x1c` = **0x7d** (the same recovery as the sword swing: the 0x17 Exit returns to idle 1 playing it, sword-alucard.md "Swing timing"; 2026-11-17: it is not a weapon stroke), **vx = 200 x facing** (`0x83002140`; facing +1 when host `+0x250` == 0), `obj+0x1f4` = **0.0834 s** (`0x83040ccc`, the weapon anim clock cap, see step 6), lunge flag `obj+0x20` = 1, overlay `0x8301cb90(.., 0xc, 1, 0, 6)` | FAITHFUL (built 2026-11-16, ES-B1 / ES-W1) | `AlucardAttack` (ESTOC_*) |
| air Enter 0x19 | `0x83012740` (branch at `0x83012854`) | the same with `0x83040cd4` (0.0834 s): vx is **set** to 200 x facing, and the flag `+0x20` switches the fall core's air control off (`0x8301ecd0`), so held directions and the speed before the swing do not count | FAITHFUL (built 2026-11-16; ES-A1 2026-12-24: before that the lunge was added to the air speed, 97 px with forward held, 7 px with back held instead of 50) | `AlucardAttack` (ESTOC_*), `Player.air_mvx` / `air_ax` |
| crouch Enter 0x18 | `0x830122c8` (branch at `0x830123d4`) | on ground (`host+0x254`): the stand lunge; else leaves to idle 8 | FAITHFUL (built 2026-11-16, ES-B1 / ES-W1) | `AlucardAttack` (ESTOC_*) |
| swing update | `0x83011ec0` | while the row is 0x73 and the host is in mode 1: if vx != 0: accel `host+0x158` = **-400 x facing** (`0x83002d88` / `0x83002144`) and `0x8301c840` stops it at 0 (vx 200 -> 0 in 0.5 s = **50 px**); at host anim time `+0x238` >= **0.5088 s** (`0x83040cd0`): `obj+0x1f4` = -1 (cap off), lunge flag cleared | FAITHFUL (built 2026-11-16, ES-B1 / ES-W1) | `AlucardAttack` (ESTOC_*) |
| air update | `0x83012c50` region (`0x83040cd8`) | the same brake; timer `obj+0x30` += host dt `+0x234`, clears at 0.5088 s | FAITHFUL (built 2026-11-16, ES-B1 / ES-W1) | `AlucardAttack` (ESTOC_*) |
| brake stop | `0x8301c840` | vx * (-1 unless param) past 0 in the facing direction (vt+0x288) -> vx = 0, accel = 0 | FAITHFUL (built 2026-11-16, ES-B1 / ES-W1) | `AlucardAttack` (ESTOC_*) |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: normal weapon swing (no MP); crouch on ground = stand lunge, crouch in the air = idle.
- [x] 3. Cast state: states 0x17 / 0x18 / 0x19, anim 0xdf, 200 px/s lunge braked at 400 px/s^2 (50 px), lunge flag until 0.5088 s.
- [x] 4. Spawn: no object.
- [x] 5. Object state machine: n/a (body motion above).
- [x] 6. Boxes: the weapon OPD frame boxes of the stroke (sword group). `obj+0x1f4` (DLL getter vt+0x39c `0x830181d8`) is copied every update into the weapon object `+0x180` (`0x8246feb0`), and the weapon draw `0x8246de50` caps each weapon sprite's anim clock (`+0x68`) at it while it is >= 0: **the weapon stroke freezes on the frame at 0.0834 s (the thrust) until 0.5088 s**, then (-1) runs on. The boxes are the current frame's, so the thrust box stays out for the whole lunge (CONFIRMED 2026-11-16).
- [x] 7. Damage: weapon ATK (normal swing).
- [x] 8. Effects and draw: body anim 0xdf, then the recovery anim 0x7d (obj+0x1c); no own effect.
- [x] 9. Sounds: the weapon swing sound (rec+0x2e) from the host; no own SE.
- [x] 10. Edge cases: the lunge ends at vx 0 or with the state; hurt leaves the swing state.
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Test: `alucard_attack_fix_test` (lunge vx 200 braked to 0, about 50 px, flag ends at 0.5088 s, weapon clock capped at 0.0834 s then runs on, crouch = stand lunge, cancel). Render open.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc (grep checked). Rows come from `weaponset_named.json` (CONFIRMED) and the Xenon routines named above; shipped = the shared swing (`SomaAttack` / `AlucardAttack`, `SomaWeaponTable`).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: shared swing twin = `SomaAction_AttackStand` / `AttackSit` / `AttackAir` and `AlucardAction_Attack*` with `Player::ReqMainWeaponAtk(bool)` creating `WeaponNormal` / `PlayerWeapon` (see [weapon-type/sword.md](sword.md) b and [shared/weapon-swing.md](../shared/weapon-swing.md)); per-type values Xenon-CONFIRMED from `weaponset_named.json`; the type is the enum `PLAYER::WEAPON::TYPE`. Lunge = swing-state movement, no type-specific PS3 class. The estoc lunge (row 0x73) is Alucard swing-state movement inside the shared `AlucardAction_Attack*` path; the cast / beam rows listed in this doc are cast objects covered in their own cast-object docs.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class / accessor names in sword.md b (no new values; the PS3 symbol index carries no data tables).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item here; all values already Xenon-CONFIRMED, FACTS.md unchanged.

## Sonnet fix list
1. [x] (2026-11-16) **ES-B1** in `AlucardAttack`: row 0x73 stand / air swing plays body 0xdf with recovery anim 0x7d (obj+0x1c, CONFIRMED 2026-11-17), sets vx = 200 x facing and accel -400 x facing until vx reaches 0; crouch on ground uses the stand lunge, crouch in the air goes to idle; keep the lunge flag until 0.5088 s of the anim.
2. [x] (2026-11-16) **ES-W1** hold the weapon stroke anim (sprite and boxes) at its 0.0834 s frame until 0.5088 s, then let it run on (weapon object anim clock cap `+0x180`).

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [x] Estoc 0x73 lunge BUILT 2026-11-16; the cast objects of rows 7, 0x22, 0x6e, 0x78, 0x8d and the beam rows 6, 10, 0x10, 0x19, 0x1d, 0x20, 0x87, 0x8e mostly built later (see the cast-object docs and weapon-art-alucard.md); the shield (type 0xe) guard was traced and built (weapon-type/shield.md)

