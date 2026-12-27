# Lapiste (Shanoa weapon glyph, 0x85)

Kind: glyph. Used by: [Shanoa](../../characters/shanoa.md).
Migrated 2026-11-01 from `docs/SHANOA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Lapiste (0x85)**: ctor `0x8253a900` (0x1b4 bytes, vtable `0x821efa78`, base `0x82534a18(.., category 10, id 0x85, ..)`, flag `|= 0x20`). One sprite child from `p_ram0a.opd`, **frame 11 (right) / 12
  (left): 72 x 32 art with the damage box (-30, -14, 68 x 26)** from the object origin (`0x8253aa20` init, `0x8253b5c0` boxes through `0x824844b8`, live **only while the sprite alpha >= 127**). Timeline (`0x8253aec8`):
  state 0 picks the frame by facing **and** hand (CONFIRMED 2026-10-29: frame 11 when the facing flag `+0x19c` (0 = right) equals the hand flag `+0x1b0` (0 = X, 1 = Y), else 12; both frames carry the same box), plays sound `0x102`; state 1: alpha ramps **+1500 /s** to 255 (box live after 0.085 s), holds until **0.3 s**, then falls **700 /s** (box ends about 0.48 s after the
  press), then state 2 = removed (about 0.66 s). No after-hit response (pierces). The object tracks the owner every tick (`0x8253abc0`: body centre `0x82448730`, or `0x82448998` for the posture ids 7 / 8 / 10 /
  0x13 / 0x18 / 0x1b) plus an offset (CONFIRMED 2026-10-29 from the instructions: the VMX128 ops at `0x8253ac9c..0x8253ad80` are plain `lvx128` / `stvx128` copies of 16-byte aligned constants, lane 0 read back with `lfs`, and the sum is `vaddfp128` only): **x = -10 (`0x821f8a60`) facing right, +10 (`0x821f89d0`) facing left, i.e. 10 px behind the body centre; y = -12 (`0x821f9070`) when facing flag == hand flag, else -7 (`0x821f9080`)**; the result goes to `+0x174`. A runtime vector at `0x82931ac0` (the "small vertical float", value not read) is added on top, not modelled (**read 2026-11-20**: `0x82931ac0` is the engine's zero vector (0, 0): 0 in the image, no writer in the decompile, used 605 times as "none" (e.g. Fulgur's no-target test) and as a zero base (Pneuma `feet + 0x82931ac0`); nothing to model). Re-hit from the weapon row `o28`.

**Thrust (2026-12-27, CONFIRMED from the raw code `0x8253b0c8..0x8253b2d0`)**: the fist does not stand still on the follow point. State 0 sets the speed `+0x1ac` = **300 px/s**; in state 1, once `+0x1a4` > **0.09 s** (`0x821efa68`), it loses **2000 px/s^2** (`0x82103664`) down to 0; every update the offset `+0x18c` grows by speed x facing x dt and x = follow x + offset: 45 px at 60 updates per second, over by 0.24 s. The earlier note missed it, ours stood still. **Anchor** (`0x8253abc0`): in the low postures (7 / 8 / 10 / 0x13 / 0x18 / 0x1b) `0x82448998` = the **feet point**, else the body centre. The y easing there is 100 px per update without dt, so a snap (Nitesco's is 100 px/s).

## Routines table (checklist step 1, Opus 2026-11-15)
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor / init | `0x8253a900` / `0x8253aa20` | category 10 id 0x85, ram0a frame 11 / 12 | FAITHFUL | `ShanoaWeaponShot` |
| owner tracking | `0x8253abc0` | body centre (or 0x82448998 for postures 7 / 8 / 10 / 0x13 / 0x18 / 0x1b) + (-10 dir, -12 or -7) | FAITHFUL | same |
| timeline / boxes | `0x8253aec8` / `0x8253b5c0` | alpha +1500 / s, hold to 0.3 s, -700 / s; box while alpha >= 127; SE 0x102 | FAITHFUL | same |

Hit flags (category 10, weapon row 133): element `rec+8` = 2 -> 0x40, knock `rec+0x0c` = +150: **0x80000042**; re-hit o28 byte 0 = **10 f**.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x8253b620` needs the toucher's owner entity). Godot: CC-SH-2; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: weapon swing, MP 0, both hands; built.
- [x] 3. Cast state: anims 0x49 / 0x4a / 0x4b (X) and 0x4f / 0x50 / 0x51 (Y), 38 t, push at the Enter; built.
- [x] 4. Spawn: tracking offset above; built.
- [x] 5. Object state machine: alpha timeline; built.
- [x] 6. Boxes: (-30, -14, 68 x 26) while alpha >= 127, pierces, breaks bit-8 shots; flags 0x80000042; SH-F1 and the shared walk built 2026-11-16.
- [x] 7. Damage: weapon ATK (category 10, glyph mastery), re-hit 10 f; built.
- [x] 8. Effects and draw: one sprite, alpha ramp; built.
- [x] 9. Sounds: SE 0x102; built.
- [x] 10. Edge cases: tracks the owner; co-op per owner.
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: **done 2026-11-20 (SH-R1)**: `godot/tests/tools/shanoa_glyph_render.gd -- <prefix> lapiste` (Lapiste slash, X and Y hand, both facings at 0.1 / 0.3 / 0.5 s) looked at (both facings, two variants); `godot/tests/characters/shanoa_glyph_free_test.gd` casts at level 1 and 9, removes the owner 0.15 s in and checks that no node of the cast is left within its exe life (and none after 11 s).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. None open. The shipped owner tracking, alpha ramp and attack window use the Xenon routines above.
  - [x] b. PS3 `ShotRockPunch` slots 26, 27 and 31 (`vtables.tsv` rows 196895, 196896, 196900) are `Update`, `UpdateParallel` and `SetAttackCollision`. Xenon vtable `0x821efa78` slots 25, 26 and 30 give `0x8253abc0` (owner tracking), `0x8253aec8` (timeline) and `0x8253b5c0` (alpha gate). These match `ShanoaWeaponShot._lapiste` and `hit_rects`. The [weapon glyph audit](../weapon-type/glyphs.md) covers the shared cast.
  - [x] c. The index names `ShotRockPunch::Create` at `0x006a7a7c` and `OnHitCallback` at `0x0058aa8c` (slot 13, Xenon slot 12 at `0x8253b620`). There is no `OnDamage` override. The shot pierces.
  - [x] d. CONFIRMED (2026-12-12). PS3 EBOOT `ShotRockPunch` ctor `0x006a7924` calls `CShot_PlayerShot` with a null path, category 10, id `0x85`, path kind 5 and final byte 0. Xenon `0x8253a900` passes the same arguments to `0x82534a18`. No gameplay value changed.
