# Weapon art row 2: Death Scythe flying scissor blades

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) with Death Scythe (weaponset 0). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 2) | `0x830a33f0` | anim **0x91** (OPD 54, 18 t), rooted; phase slot 0 and mode **1**: the hand's weapon hit object is shown with no damage (`+0x168` = 1 part byte); push (2, 9, 0, 0) at the Enter | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| ctor | `0x825607e8` (468 B) | base(category 4, row 2); f; position = cast point + (0, **-24**) (`0x821f8ee0`); **vx `+0x44` = 32 x 6.667 x f = 213.3 f px/s**, ax `+0x178` = vx x **-3.333** (stops after 0.3 s); angular accel `+0x180` = (0 - -pi/4) x **200** = 157.08 rad/s^2; does not follow the owner | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 load | `0x82560aa0` | `wp/p_wp67.opd` static **frames 0** and **1** (`0x82483918(path, n)` = the static-frame loader into list `+0xc8`; corrected 2026-12-26, was read as "anims"): the upper and the lower half of a **giant skull**, 64 x 40 and 47 x 37; failure -> removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 start | `0x82560b10` | both parts layer 5, flip 2 when f < 0; rotation part 0 = **f pi/4**, part 1 = **-f pi/4** (open scissors); per part an afterimage trail (`0x82233d28(0.2, 1.0, 0.05)`, tint 0x9999ffff, frame offsets 0 / 1 from `0x821c094c`); **SE 0x144** (`SE_BS_GEGOS_BITE`) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x82560eb8` | phase 0: alpha t x 10 x 255 below 0.1 s, then 255; from **t >= 0.2**: angular velocity += 157.08 dt, part 0 rotation -= f angvel dt, part 1 += f angvel dt, both clamped at 0 (blades close); x += vx dt, vx += ax dt (clamped at 0); **t >= 0.3**: vx 0, rotations 0, phase 1, t 0. Phase 1: trails released, **t >= 0.2** removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 boxes | `0x82561430` | phase 0: k = clamp(rot0 x f / (pi/4), 0, 1) (1 open, 0 closed), j = 1 - k; room checked; **box A** x [x - 26 f, x + (48 j + 40 k) f], y [y - 38 k - 32 j, y]; **box B** x [x - 26 f, x + (22 k + 32 j) f], y [y, y + 44 k + 32 j] (constants `0x821c0990` -26, `0x821c0324` 48, `0x821d8f34` 40, `0x821c0970` -38, `0x821bf808` 32, `0x821c20a0` 22, `0x821c0978` 44) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

So the open blades glide forward 32 px in 0.3 s (decelerating from 213 px/s), snap shut between 0.2 and ~0.3 s, the boxes shrink from two 38 / 44 px tall wedges to a 32 px square pair, then the skull vanishes in 0.2 s.

## Player attack checklist
- [x] 1. Routines table: above.
- [x] 2. Costs and gates: Death Scythe in the pressed hand (o2a 3), Soma gate; **20 MP**.
- [x] 3. Cast state: Soma 0x25, anim 0x91 (18 t) with the scythe shown (mode 1, no damage), anim end -> idle.
- [x] 4. Spawn: body-rect middle + (0, -24), facing from the owner; independent of the owner afterwards.
- [x] 5. Object state machine: 0.3 s glide + close, 0.2 s fade; no wall test.
- [x] 6. Boxes: A / B above for 0.3 s; flags 0x80000002 | o0c 641 (bits 0, 7, 9 -> 0x20 | 0x1000 | 0x2000 curse) | 0x20000 (o08 -300); knock 300; re-hit o26 30 f (0.5 s, once per cast).
- [x] 7. Damage: weapon power x **200 %**.
- [x] 8. Effects and draw (corrected and built 2026-12-26; until then the art showed the scythe's own swing anim and no second part): the two skull halves turn about the art point like jaws and bite shut (SE `GEGOS_BITE`), trails tinted 0x9999ffff, fade in 0.1 s. **End phase, draw `0x82561820`** (`+0x1d0` != 0): each half is a 1 x 2 vertex grid (vt+0x14) with k = clamp(5 t): x narrows by k x width / 2 on both sides; upper half: top edge moves up by k x height, seam at top + k x height, both with v = k, bottom kept (v 1); lower half the same downwards (v = 1 - k); seam alpha 1 - k, all other vertices white. So the picture is eaten away into a vertical streak that ends as a line. Godot `DeathScytheArt.vanish_mesh` / `Vanish`, test `death_scythe_art_look_test`; rendered and looked at (`weapon_arts_render.gd`).
- [x] 9. Sounds: SE 0x144 at the start.
- [x] 10. Edge cases: the object keeps flying if Soma is hit.
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SomaAction_WeaponSkill` (Soma; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object = `Shot_WpDeathScythe` (EBOOT: `Create`, `Initialize`, `PostInitLoading` (2.4 KB: the two-blade load), `UpdateParallel`, `SetAttackCollision`, `Draw`) = our art object `0x825607e8` (two p_wp67 blades, ctor / load / update / boxes / draw slots). Name mapping INFERRED-by-name (no PS3 body read); values stay Xenon-CONFIRMED. Not the Charlotte spell (that is `Shot_Dll_LearningFCdeath`, see spell/r-deathscythe.md).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Object-class name `Shot_WpDeathScythe` for `0x825607e8`; cast-object cross-ref: spell/r-deathscythe.md is a different object (Charlotte spell).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list
1. **WA-02** `DeathScytheArt`: as above (normalise box corners: the y ranges are written top -> bottom); Soma 0x25 row 2 shows the scythe swing sprite without a hit box (mode 1).

**BUILT 2026-11-18 (Sonnet, WA-02):** DeathScytheArt (`death_scythe_art.gd`): blades, trails tint 0x9999ffff, A / B boxes, SE 0x144; mode-1 scythe swing shown without damage via `CharacterAttack.art_start`.
