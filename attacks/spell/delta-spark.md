# Delta Spark (Charlotte spell 17)

Kind: spell. Used by: [Charlotte](../../characters/charlotte.md).
Migrated 2026-11-01 from `docs/CHARLOTTE.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Local | Spell | MP | ATK o1c/o1e | Re-hit f | Wrapper -> object | Godot |
|---|---|---|---|---|---|---|
| 17 | Delta Spark | 15 | 9/54 | 15 | `0x8248d008` -> `0x82501960` (0x194) | **built** (3c) |

| Local | Spell | Object vtable(s) to log | Class facts (CONFIRMED from ctors) |
|---|---|---|---|
| 17 | Delta Spark | `821edab0` (spawner), `821edb40` (bolt) | **built**, section 3c |

| attack | exe routines | Godot | status |
|---|---|---|---|
| 17 Delta Spark | `0x82501b48`, bolt `0x82501f40` / `0x82502a10` | `CharlotteDeltaSpark` | F; part facing I |

## Facts (verbatim)
- **Delta Spark** (`CharlotteDeltaSpark`): pierces enemies (vt+0x80 / +0x84 are stubs); a tile or guard contact (vt+0x6c / +0x7c `0x825026e0`) turns the hit off and fades it at once. wrapper `0x8248d008`: spawner at cast point + (25 dir, -4), heading (dir, 0), damage (8, 0x11) = its row. Spawner `0x82501b48`: bolts by type from `0x821c4ff0` = 1 2 2 2 3 3 3 3 5; bolt i heads normalize((dir, t_i)) with t = 0, -1, 1, -1, 1 (`0x821c5014`) and x = 0 for i = 3, 4 (right, up-right, down-right, up, down) and waits 0 / 0.05 / 0.05 / 0.1 / 0.1 s (`0x821c5028`). Bolt `0x82501f40` (vtable `0x821edb40`, `p_asyu.opd` anim 1 "triangle" on two parts, the Astarte boss triangle): fly `0x82502a10`: v0 = 333.33 px/s (`0x82900594`), decelerated by 1111.1 px/s^2 (static init `0x828428f0` = 333.33 x -3.333) for 0.3 s (`0x821c1240`) = 50 px, scale 0 -> 1.5 (`0x821c67c8`), cue 0x132; hold `0x82503058` 0.05 s (cue 0x133); fade `0x82503238` 0.3 s (alpha 64 / 128 -> 0); the parts spin at pi and -2 pi rad/s (static inits) from a random angle. Hit region `0x82502720`: square, half 15 x scale (`0x821c4528`), every state; re-hit o28 15 f. Part facing sign: CONFIRMED 2026-11-19, see below (DSP-F1).

- **Spin / angle sign** (Opus 2026-11-18): FACTS "Sprite angle handedness" (CONFIRMED 2026-11-07, sprite matrix `0x823d69e0` / `0x823d6bc8`): a positive part angle (vt+0x64) turns **counter-clockwise** on screen, so **Godot rotation = -exe angle**. The Godot build copies the exe's angle / spin values with their own sign (the INFERRED "both y-down" assumption), so its spin runs the wrong way: ROT-1 (charlotte.md fix list).

## Exe read 2026-11-19 (Opus): part facing and start look (CONFIRMED code)
- Bolt start (class vt+0x60 `0x82502290`): both p_asyu parts layer 5, hidden, scale 0; part 0 colour white alpha **0x40** (64), part 1 alpha **0x80** (128), depth part 1 = part 0 + 1.0; each part a random start angle frand(-pi, pi) (`0x821df74c` / `0x82103530`). **Facing**: heading x (`+0x184`) >= 0 -> sign `+0x16c` = +1 and **both parts flip 2 (mirrored)**; heading x < 0 -> sign -1, flip 0. So the right-going bolts (and the straight up / down bolts 3 and 4, whose heading x is 0, also when cast to the left) draw mirrored; the left-going ones unmirrored (the p_asyu triangle art faces left). CONFIRMED (was INFERRED).

Fix item **DSP-F1** (`godot/characters/charlotte/attacks/charlotte_delta_spark.gd`): flip both parts when the bolt's heading x >= 0 (including the vertical bolts), none when < 0; part alphas 64 / 128; random start angle in (-pi, pi).

## Tick-box notes (source copy)

## Hit flags (Opus 2026-11-17)
Builder `0x82533088` for category 8 row 17 (FACTS "Attack-info builder"): o0c 32, o08 300 -> **0x80000402**, knock |o08| = 300. Godot sets no `hit_flags` / `knock_speed` meta on Charlotte objects yet: [charlotte.md](../../characters/charlotte.md) CH-F1. Rule 9: the shared host already runs every Charlotte region against breakable enemy shots (`CharacterSpells.hit_bones`); the exe gives a breakable shot the same contact reaction as an enemy (vt+0x80 / 0x84), Godot calls it only for Yoko / Shanoa: CH-R9.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821edb40`: `vt+0x80` blr). Godot: CC-CH-4; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function.
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active).
- [x] 3. Cast state: DLL state and animation ids, timings, movement during the cast, cancel and end rules.
- [x] 4. Spawn: object class, spawn point (offset from feet), facing flag, count, params.
- [x] 5. Object state machine: speed, accel, steering / homing, life, bounce, wall / slope / floor behaviour, re-hit timing.
- [x] 6. Boxes (2026-11-21 audit): square half 15 x scale every state until a tile / guard contact turns it off (`0x82502720`, `charlotte_delta_spark.gd` HALF), pierces enemies; flags 0x80000402 knock 300 (CH-F1), power category 8 row 17, re-hit 15 f; breakable enemy shots are hit through `CharacterSpells.hit_bones` and end the spell like an enemy contact (CH-R9); the spell object is a player shot (not breakable).
- [x] 7. Damage: formula inputs (ATK, soul level, equipment, element), per-target multiplier, enchant / passive side effects.
- [x] 8. Effects and draw: every particle / trail / palette effect with exe values, both facings; each frees itself. (built 2026-11-19) part facing (DSP-F1); **trail** (missed until 2026-12-25, built, `shot_trail_test`): the launch `0x82502a10` makes the afterimage object `0x82250a78` of part 0 (anim 1, its colour alpha 0x40, layer 5, depth - 1), `0x82233d28(0.2, 1.0, 0.05)`; point and angle follow part 0 in every state, removed at once at the end of the fade
- [x] 9. Sounds (2026-11-21 audit): SE 0x132 at the launch, 0x133 at the hold (`charlotte_delta_spark.gd`); cast voice `VX_CHA_WAZA28` (variant 0x1e + local, CH-V1, `charlotte_test` "CH-V1").
- [x] 10. Edge cases (2026-11-21 audit): hurt / knock / death, floor loss and landing end the cast (`CharacterSpells._cast_step`); petrify ends it (`Player.begin_stone` -> `soul.cancel()`, state 0x1e Enter `0x830a8ea8`: no swing / cast; test ST-T1); MP stays paid when the shot is lost; after the push the object does not depend on the caster and is freed with it (`charlotte_spells_free_test`); co-op: each player's `CharacterSpells` keeps its own per-target re-hit list (= the victim list under that attacker's key, FACTS "Victim re-hit list"), her spells query enemy hurt boxes only (never partners).
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: (`godot/tests/tools/charlotte_spells_render.gd`, every spell both facings, 7 snapshots 0.1..3 s, leftover count after 8 s; looked at 2026-11-19) and `charlotte_spells_free_test` (cast at level 1 / 9, both facings, caster removed mid-flight, nothing left).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    - spin / angle sign (INFERRED "both y-down"): shipped Godot spin copies the exe sign, so it runs the wrong way; Godot rotation should be -exe angle. Open: ROT-1 (charlotte.md)
    - part facing (was I, DSP-F1): shipped both parts flipped when heading x >= 0, none when < 0; alphas 64 / 128; random start angle (built 2026-11-19)
    - bolt headings and waits (untagged, from the FACTS verbatim copy): shipped as written; not re-read in a 2026-11 pass
    - INFERRED: none
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (2026-12-11, vtable map + PS3 EBOOT bodies read with capstone (`tools_ext/py/python.exe -I`, PPC64, TOC-resolved constants, no Ghidra)): PS3 `ShotTriangle` = the spawner (Initialize / PostInitLoading stubs, Update 2228 B builds the child shots, UpdateParallel, TaskInit / TaskShot / TaskDead / Fire) and `ShotTriangleChild` = the bolt (states TaskInit -> TaskWait -> TaskShot 2440 B -> TaskStop -> TaskDead; OnHitObject / OnHitShild 128 / 132 B, SetAttackCollision 452 B, Initialize = 2 AddAnimation = the 2 parts, PostInitLoading), i.e. our spawner `0x82501b48` + bolt `0x82501f40` (start / wait / fly `0x82502a10` / hold `0x82503058` / fade `0x82503238`, region `0x82502720`); the Wait / Shot / Stop / Dead split matches the Xenon wait 0 / 0.05 / 0.1, fly, hold, fade. Constants read in the PS3 bodies: TaskShot fly 0.3 s with pi x sign (`+0x16c`) spin, the second part from a runtime global (= Xenon static-init -2 pi); TaskStop hold 0.05 s + `StgSound::PlayPos` (cue 0x133); TaskDead fade 0.3 s (3.333 / s), alphas 64 / 128; PostInitLoading random start angle in (-pi, pi) and depths 25000 / 25001 (part 1 = part 0 + 1); SetAttackCollision half 15; OnHitObject / OnHitShild = our tile / guard slots vt+0x6c / +0x7c; a constant 5 in UpdateParallel (scale 0 -> 1.5 over 0.3 s). Shipped `charlotte_delta_spark.gd` agrees on all of these. The spin sign (ROT-1) is already built there (`-= spin * PI * dt`, lines 77-78: the "Open: ROT-1" in the step-a line is stale text). Dracula variant `ShotDraTriangle` / `ShotDraTriangleChild` is a different boss class (own Draw, PostUpdate, SetTriColor), not this spell. Name pairing INFERRED, bodies and constants agree. Not read: the spawner's per-type count / heading / wait tables (built inside Update, not float tables). No mismatch, no fix.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names + compiled constants only: the class pair `ShotTriangle` / `ShotTriangleChild` (task names TaskInit / TaskWait / TaskShot / TaskStop / TaskDead name the five Xenon states), `ShotTriangleChild::Fire` / `Dead` / `ChangeTask`. No shader or compiled data (the two p_asyu parts are the same art as Xenon). Possible follow-up (Ghidra, not run): the spawner Update body for the per-type bolt counts / headings / waits (FACTS verbatim, untagged), a cross-check only.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled, none needed: the part facing, alphas, random start angle, depths and timings were already CONFIRMED from the Xenon exe and the PS3 body only repeats them (no CONFIRMED [PS3]: those are not directly-read compiled data tables). The spin sign stays settled by the Xenon sprite matrix (FACTS "Sprite angle handedness"); handedness is not a name / constant question, so the PS3 cannot add to it, and the build already negates it (ROT-1). Left open: bolt headings and waits (untagged, spawner body not read here), a roadmap-level cross-check only.
