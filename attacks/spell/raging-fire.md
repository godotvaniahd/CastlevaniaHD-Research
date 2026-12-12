# Raging Fire (Charlotte spell 4)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 4 | **Raging Fire** | 15 | 6/48 | 22 | `0x8248cd30` -> spray emitter `0x8249a4c8` (the Spittle Bone's) | **built** |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 4 Raging Fire | `0x8248cd30` -> spray `0x8249a4c8` | `CharlotteRagingFire` | F; lifetime 0.5 s + offset (30 dir, -5) CONFIRMED 2026-11-18 (RF-L1) |

## Facts (verbatim)
- **Raging Fire** (`CharlotteRagingFire`): the Spittle Bone emitter with spread 30 deg, range 80 (their 0 and 48), interval 2 frames, level byte; for a player owner it follows the caster (body centre + **(30 dir, -5)**, CONFIRMED 2026-11-18, "Offset" below; the old (30 dir, 0) guess was wrong, RF-L1).
  Particles = `EnemySpray.SprayParticle` (damage (8, 4)). Sound 0x6c. **Lifetime 0.5 s** (CORRECTED 2026-11-18, "Exe read" below: the init slot 24 writes `+0x1ac` = 0.5; the old "0 / 1.0 s INFERRED" reading missed it).

## Exe read (Opus 2026-11-18; CONFIRMED)
- **Lifetime 0.5 s**: the emitter's init (vtable `0x821ea3a0` slot 24 = `0x8249a680`) writes the end time `+0x1ac` = **0.5** (`0x82103838`) after the ctor's 0; the update `0x8249a9f8` removes a player-owned emitter once frames `+0x184` / 60 > `+0x1ac` (the test runs before the frame count step, so it ends on the update after 0.5 s), an enemy-owned one never by time. The earlier "wrapper leaves 0 / 1.0 s from the Spittle Bone" reading is corrected (boosk.md too).
- **Offset (30 dir, -5)**: the wrapper `0x8248cd30` passes the ctor's 10th argument = (30 d, -5) (`0x821bfa84`, `0x821f9130`) to `+0x168`; the pre-update (slot 5 `0x8249a690`) re-places a player-owned emitter every frame at **body centre (`0x82448730`) + (30 d, -5)** (follows Charlotte). Direction (d, 0), spread 30 deg (`0x821d7a9c` = 0.5236 rad), range 80 (`0x821d64d0`), kind 0 (spray particles), interval 2 frames.
- **Emission**: the pre-update spawns a spray particle (`0x8249ada0`) when frames `+0x188` >= 2 (then resets it): about 14 particles in the 0.5 s; each gets anim (rand(0, 2) x 2 + 7) = 7 or 9 (vt+0x90), the scale pair (0.5, 1.2) (vt+0x94), byte `+0x1b6` = 1 (vt+0x98; the 2026-11-18 text said `+0x172`) and the emitter's type `+0x9e`.
- **Particle anim pick (pass 2, CONFIRMED)**: the particle vtable `0x821ea438` slot 0x90 = `0x8249ad80` `stw r4, 0x1b0(r3)`, and the particle load `0x8249af70` builds its sprite with `0x824836d0(this, +0x1b0)` = a **p_com00 animated part with that anim index** (the Spittle Bone leaves the ctor's 0 = `ani_fire00`). So a Raging Fire particle plays **p_com00 anim 7 `ani_fire07`** (frames 58..69, 2 ticks each, 24 t) or **anim 9 `ani_fire09`** (the same frames at 4 ticks each, 48 t), 50 / 50. Slot 0x94 = `0x8249ad88`: scale start `+0x19c` = **0.5** (the init `0x8249bb98` copies it to the current scale `+0x194`) and cap `+0x1a0` = 1.2, which the init multiplies by randint(90, 110) x 0.01 (`0x8249bd20`): cap **1.08..1.32** (the Spittle Bone: start 0, cap 0.9..1.1). Slot 0x98 = `0x8249ad98` `stb r4, 0x1b6(r3)`: the fade-from-spawn flag (ctor value 1 already).
- [x] **Fix RF-A1** (built 2026-11-18: `SprayParticle.anim`, `CharlotteRagingFire._emit`, test in `charlotte_test.gd`; the first-update SE 0x6c was already so): Raging Fire particles = `SprayParticle` with anim 7 or 9 (randi() % 2), scale from 0.5 growing to cap 1.2 x randf_range(0.9, 1.1); the Spittle Bone keeps anim 0, scale 0 -> 0.9..1.1. **SE 0x6c** on the first update only (its 100-frame repeat cannot come within 0.5 s).
- Build: RF-L1 (charlotte.md).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 4 (FACTS "Attack-info builder"): o0c 8, o08 -200 -> **0x80020102**, knock |o08| = 200 (0x20000: negative o08). Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (spray `0x8249bfb0`: filter p4 1). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): each spray particle is a square half 10 x scale while alpha >= 127.5 (`EnemySpray.SprayParticle`, boosk.md, CONFIRMED), the emitter reports them under one re-hit key; flags 0x80020102 knock 200 (CH-F1), power category 8 row 4, re-hit 22 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw (2026-11-21 audit): the particles are the whole look: p_com00 anim 7 / 9 at random, scale 0.5 -> 1.08..1.32, alpha fade (RF-A1, built); emitter follows body centre + (30 d, -5) for 0.5 s (RF-L1); nothing else is drawn by the emitter.
- [x] 9. Sounds (2026-11-21 audit): SE 0x6c on the first update only (`charlotte_raging_fire.gd` SOUND); cast voice `VX_CHA_WAZA15` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners); the emitter follows the caster for its 0.5 s and is freed with her.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Particle lifetime 0.5 s (was INFERRED 0 / 1.0 s; corrected and CONFIRMED 2026-11-18)
    - Spray offset (30 dir, -5) from body centre (was the guess (30 dir, 0); CONFIRMED 2026-11-18)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (2026-12-11, vtable map + symbol sizes only, no Ghidra; name-level, INFERRED until bodies are read): `ShotCreate::Learning::CreateRagingFire` (376 B) has no class of its own; the pair that fits is `CShot_SpittleBone` (emitter, `CShot_PlayerShot` family; own Initialize, UpdateSerial 856 B = pre-update emission every 2 frames, UpdateParallel 240 B, PostInitLoading 280 B; ctor (owner, Point2, DIR, int, uint) + `Create`) + `CShot_SpittleBoneFire` (spray particle; ctor (owner, Point2, Vector2 direction, int, uint), Initialize, UpdateSerial 52 B, UpdateParallel 156 B, SetAttackCollision 452 B = the square box, `OnShieldHitCallback` 24 B) = 2 classes, as the Xenon emitter `0x821ea3a0` + particle `0x821ea438`; no further child / effect class (the particle is the whole look). No mismatch found. Caveat: Raging Fire's p_com00 anim 7 / 9, scale 0.5 -> 1.2 and 0.5 s life differ from the Spittle Bone's (anim 0, scale 0 -> 0.9..1.1, no time limit) through the Xenon setters `vt+0x90 / 0x94 / 0x98`; the PS3 classes show no such virtual setters (slot map is the shared `Shot` one), so how `CreateRagingFire` differs from `CShot_SpittleBone::Create` (160 B) is a body question, not a mismatch
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `CShot_SpittleBone` / `CShot_SpittleBoneFire` for the Xenon emitter `0x8249a4c8` family and spray particle (the doc's "Spittle Bone's emitter" is confirmed by name); `CreateRagingFire` / `CreateSummonSkeleton` etc. name the factory cases. No shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled, none can be: both step-a items (0.5 s life, (30 dir, -5) offset) are already CONFIRMED from the Xenon decompile (`0x8249a680`, `0x8248cd30`); the PS3 demo names the classes but a number check would need `CreateRagingFire` / `CShot_SpittleBone::UpdateSerial` bodies (Ghidra, not run). Nothing is INFERRED and open beyond that
