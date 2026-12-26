# Disc Armor (`disk00`)

Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`: factory `0x822dab78`, ctor `0x822da850`, set.dat param `0x822da830`, Init `0x822dabc8`, Think `0x822dae38`, state entry `0x822daef0`, states `0x822db180` / `0x822db318` / `0x822db568` / `0x822db7f8`, sensor `0x822dc150`, wall / ledge probe `0x822dc6a8`, Draw `0x822dbcf8`, OnDeath `0x822dbea8`; disc ctor `0x824ae210`, update `0x824ae808`, mode 0 `0x824aed88`, mode 3 `0x824af748`, mode set `0x824b0028`, sparks `0x824b0438`, draw `0x824b05e0`), constants read from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md). Godot: `godot/enemies/disc_armor/` (`enemy_disc_armor.gd`, `disc_armor_disc.gd`, `disc_armor_spark.gd`).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; states 0..3, 6, 7 read; states 4 / 5 have an entry but no writer)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; frames and part centres CONFIRMED)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **the disc is NOT breakable** (corrected 2026-11-15, Opus: its region message slot vt+0x28 `0x82484788` -> vt+0x2c `0x82534b38` / vt+0x30 `0x82534be0` -> vt+0x90 / vt+0x94 are the empty stub `0x825f4170`, no HP slot; `+0x16d` is only the armour's release `0x82487e28`); 2026-11-15 also read and built: the base terrain test `0x824823a0` + contact check `0x82482ac0`, the chain quad `0x824b05e0` (0.6 px white), a knocked disc hurts until it settles (box registered while `+0xc0`); death / stone / destructor release the disc (it falls in mode 3) instead of freeing it
- M8/05 C.5 cross-check. The grind emitter registers at `0x824b057c..0x824b059c` with the [LineSpark](../EFFECTS.md) constructor defaults of zero acceleration, layer 3 and priority 65535. Later calls at `0x824af098` and `0x824af15c` stop the emitter through `+0x90`.
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02; landing sparks CONFIRMED; 2026-11-09: ribbon class `0x82236468` read 2026-11-09 (ctor, emission update `0x82236818`, strip spawn `0x822368e0`, strip update `0x82236be8`, vertex builder `0x82237158`, tile response `0x82237550`; Godot `RibbonSpark`, [EFFECTS.md](../EFFECTS.md) "Ribbon spark"): the grind emitter makes **4 strips every 1/30 s with no maximum** while the disc sits (the old "30 particles at 1/60 s" read the ints wrongly), each strip speed 500 +- 100, life 0.08 +- 0.02)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (idle, walk, throw cycle, disc, death + 5 s) + effects-free-themselves test (2026-11-02; `disk00_render.gd` throw / disc / death frames looked at)
- [x] 12. Tests pass (2026-11-02; `disk00_exe_test`, `disk00_spawn_test`, chapter2_spawn_drop, enemy_flip, enemy_first_frame_place, all_enemy_sprites)
- [x] 13. Terrain and base hooks (BT-3, 2026-12-04): Init head (0, -59) / foot (0, 0) probes on `EnemyTerrain`, `+0x11d` = 1 (state entry), base fall / landing, own wall / ledge probe `0x822dc6a8` kept (`enemy_bt2_terrain_test`, `base_terrain_render.gd disc_armor`)|
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED items and what we ship: (1) the base terrain sweep of the disc `0x824823a0`: Godot tests the tile at the probe point and `StageHit.mover_solid` as a stand-in for the room-box test `0x823c3f30`; (2) mode 3 roll spin scale (the listing reading, table `0x821f4974`[5] = 1 and `0x8291cc3c` 59.94, kept INFERRED in the routines paragraph); (3) the stale "INFERRED look" of the chain strip and the grind sparks in the routines paragraph and the "1 px line, INFERRED" in Shots: both are CONFIRMED (chain 2026-11-15 = a 0.6 px white band, Godot `_draw` polygon; ribbon sparks 2026-11-09, `DiscArmorSpark`), corrected below; (4) the part-record death (80..120 px/s, no spin) is CONFIRMED, not INFERRED. Not built by design: disc mode 1 `0x824ae928` (nothing calls the mode set with 1).
  - [x] b. Cross-checked against the PS3 classes `StdEnemy_DiscArmer` and `CShot_DiscArmerDisc` (vtable map): **agrees; no fix**. `StdEnemy_DiscArmer` own overrides vs Xenon vtable `0x821e3338` (rule Xenon N = PS3 N+1, eight slots checked): 3 `Initialize` = +0x08 Load (jump `0x82347750` -> `0x82240b88`, shared with `evil`); 5 `PreUpdate` = +0x10 driver `0x822dad18` (stoned -> disc freed); 10 `Draw` = +0x24 `0x822dbcf8` (dying part records); 20 `SetInitParameter` = +0x4c `0x822da830` (param & 1); 27 `PostInitLoading` = +0x68 Init `0x822dabc8`; 28 `Update` = +0x6c Aux `0x822dad70` (disc spawn request); 29 `UpdateParallel` = +0x70 Think `0x822dae38` (PS3 264 B vs 0xb4); 35 `OnDead` = +0x88 `0x822dbea8` (PS3 72 B = 0x48). No `OnDamage` override on PS3 and none on Xenon (+0x84 = base stub `0x825f4170`, "no flinch"). PS3 states as methods: `StepInitialize` = state entry `0x822daef0`, `StepMain_Wait` = idle `0x822db180`, `StepMain_Move` = walk / retreat `0x822db318`, `StepMain_Attack` = throw `0x822db568`, `StepMain_Dead` = death `0x822db7f8` (PS3 3432 B vs 0x500, the biggest size gap here, probably the inlined part-record vector code; not disassembled), `UpdateTarget` = sensor `0x822dc150`, `WallCliffCheck` = probe `0x822dc6a8`, `GetLength` = `_dist` `0x822dbef0`, `SetTargetDirectionFlip` = face target `0x822dc058`. The disc `CShot_DiscArmerDisc` (Xenon vtable `0x821eaef8`; slots by N + 1): 3 `Initialize` = +0x08 `0x824ae678` (chain mesh made at load); 6 `UpdateSerial` = +0x14 `0x824ae7a8` (tick: release -> mode 3 / removal); 10 `Draw` = +0x24 chain strip `0x824b05e0`; 25 `PostInitLoading` = +0x60 `0x824ae730`; 27 `UpdateParallel` = +0x68 `0x824ae808`; 28 `OnHitObject(uchar)` = +0x6c `0x824af628` (the tile-contact call with a kind byte, ignoring kinds 1 and 8). Methods `Step_AttackThrow` = mode 0, `Step_Freedom` = mode 3 (knocked), `StepSet` = mode set `0x824b0028`, `CreateSpark` / `DestroySpark` = sparks `0x824b0438`, `Catch()` (8 B stub). **Rule 9 re-check: not breakable stays**: the PS3 disc has no `OnDamage`, `OnHitCallback`, `OnHitShild` or `OnHitVictim` override (only `OnHitObject`, the terrain hit), and Xenon reads `+0x90` / `+0x94` of vtable `0x821eaef8` = the stub `0x825f4170`. `CShot_DiscArmer` (a different class with its own `Create(owner, Point2, DIR, int type, ...)` and `SetAttackCollision`) is the Disc Armor **soul** shot (docs/attacks/soul/disc-armor.md, own class `0x825219f8`), not this enemy's disc: this armour only makes `CShot_DiscArmerDisc::Create(uint owner, Point2, DIR, uint)`. Godot `enemy_disc_armor.gd` / `disc_armor_disc.gd` constants re-read against the doc (WALK 28, POLL 0.4, NEAR 64 / FAR 128, SEE 256, disc 400 px/s, ARRIVE 48 / 8, hop -0.7, sit 1.0 + frand(0, 0.5), grind 0.15 s SE 0xc6, whirr 0.2 s SE 0xc7, LIFE 20 s, knock cap 400): matches.
  - [x] c. More from the demo: names (above) and the split `CShot_DiscArmer` (soul) vs `CShot_DiscArmerDisc` (enemy). Nothing else (no data / shader).
  - [x] d. INFERRED items the demo cannot settle: the base terrain sweep `0x824823a0` room-box stand-in and the mode 3 roll spin scale are host / numeric code with no distinct PS3 function in the disc class (`Step_Freedom` 2428 B is the PS3 body of mode 3 but its layout differs and no float table is read here). Nothing newly CONFIRMED; two stale INFERRED tags (chain, sparks) fixed to the CONFIRMED the doc already records.

Result: **12/12** (2026-11-15: step 6 closed; the disc is not breakable). Earlier: 10 ticked + 2 partial (steps 6, 7). Open lines: ENEMY_ROUTINES.md "Disc Armor". Not seen in play.

## Class (CONFIRMED)
- EnemyParam row 36: HP 35, name CONFIRMED ("An armor-clad soldier that is an expert at throwing giant circular blades."). `p_disk00.opd`: 28 frames, 7 anims: **0** idle (frames 1..5), **1** walk (6..15), **2** throw (16..22, 69 ticks), **3** catch (21..16), 4 frame 23 (the disc, 48 x 48, box (-19, -20, 40, 40)), 5 / 6 effect frames 24..27 (unused by the class). Every body frame 0..22 has 16 parts (the held disc is part 0 of frames 0..20; frames 21 / 22 have 18 parts and no disc). Frame pivot (0, 0): the object point is the canvas origin = the feet; body box y -60..+1; the art faces LEFT, flip 2 = faces right, mirror axis x = 0.
- Fields: state `+0xf3a4`, next `+0xf3a8` (-1 none), sub `+0xf3ac`, seen `+0xf3b0`, param `+0xf3b1`, anim `+0xf3b4`, target point `+0xf3b8 / +0xf3bc`, disc handle `+0xf3c0`, spawn request `+0xf3c4`, timers = a float vector at `+0xf3cc`, death part records (x, y, vy, landed) in a vector at `+0xf3dc`.

## Spawn (step 2)
- set.dat param (vt+0x4c `0x822da830`): `+0xf3b1 = (param & 1) != 0` (a stationary thrower: never walks, first poll after 1.2 s). The set.dat flag is not read.
- **Init `0x822dabc8`**: anim `+0xf3b4` (0) looped, **facing = rand(-10, 10) <= 0 -> flip 2 (right)** (`0x825c08c8`, range -10..9: 11 of 20 right), probes: top (0, box top + 1 = -59), floor (0, box bottom - 1 = **0**) via `0x82243ac0`, gravity `+0x125` = 1. No `+0x11d` write: the generic first-frame drop -> `StageObjects.EXE_DROP["disk00"] = 0`. The ctor sets state 0 / next 0 / sub -1.
- Sound group: generic (`0x82347750` -> `0x82240b88`). Stages: 00_03 (2), 00_07 (2), 00_08 (3), Hard 00_01 (1). 00_03 / 00_07 / 00_08 are still in `StageObjects.EMPTY_STAGES` (`disk00_spawn_test` clears it).

## State machine (step 3)
- **Think `0x822dae38`**: next != -1 -> state entry `0x822daef0`; sensor `0x822dc150`; then the state function. **Entry**: velocity (`+0x80`) = 0; a dead armour (`+0x1d2`) forces next = 6 after entering any other state; the anim restarts only when it differs from `+0xf3b4` (`0x8225cec0(0, sprite, anim, loop, 1, rate)`, last argument = part `+0x4c` = the PLAY MODE (FACTS: 1 forward, 0 hold, 2 backwards; corrected 2026-12-11, was read as an anim speed)).
  - 0 idle: timers [4.0 (1.2 with the param), 2.0, 0], anim 0 loop. 1 walk: [0.4, 4.0], anim 1 loop. 2 retreat: [0.4, 2.0], anim 1 loop **in play mode 2 = BACKWARDS at normal speed** (listing `0x822db07c`: r23 = 2 is the last argument of `0x8225cec0`; the clock `0x823d3330` mode 2 runs t down and wraps a loop by +length; built 2026-12-11, godot 16266c5, `disk00_exe_test`; the mode is only written on a restart, so walk -> retreat, both anim 1, keeps the old mode), face the target. 3 throw: sub 0, anim 2 once, face the target. 6 death: sub 3, disc freed. 7: removed. (4 / 5 have entries, nothing writes them.)
- **Sensor `0x822dc150`** (every update): target point = `+0x60 / +0x64` (the player body middle), valid when x or y > 1e-5; the room id at the target must equal the room id at (x, y - 16) (`0x823c3150`); a 1 px step line from (x, y - 16) to the target for |object - target| px, any tile (`0x823c31d8` != 0, one-way included) stops it; seen = unobstructed and distance <= **256**.
- **0 idle `0x822db180`**: [0], [1] -= dt; at [0] < 0 reset to **0.4** and poll: not seen -> [2] += 0.4, (param: stay), [2] > **4.0** -> turn round (flip toggle), next 1. Seen: (no param) d < **64** -> next 2; d > **128** -> face the target, next 1; otherwise (and always with the param, after facing the target) next 3. d = |object - target point|.
- **1 / 2 walk `0x822db318`**: timers -= dt. [1] >= 0: speed = (facing right ? +1 : -1) x **28** (x -1 in state 2), **0 on frames 7, 8, 11, 12, 13 of anim 1** (`0x823d4098(player, 1)`); wall / ledge probe blocked -> turn round, vx negated, [1] = 4.0; [0] < 0 -> [0] = 0.4 and, if seen and 64 < d < 128, next 3. [1] < 0 -> next 0.
- **Probe `0x822dc6a8`**: the body box 0 edge ahead (left edge when moving left: facing left in state 1, facing right in state 2), `0x823c2468` / `0x823c2720` at (x + edge, y - 40) != 0 -> blocked; else the tile at the object x, y + 7 / 14 / 21 (`0x823c31d8`): none solid -> blocked (a ledge only counts when it is already under the armour).
- **3 throw `0x822db568`**: sub 0 waits for the frame of anim 2 to be **21** (tick 43 of 69) -> sub 1, spawn; sub 1 waits until the disc is gone or its `+0x194` (returned) is set, frees it, SE **0xc5**, anim 3 once, sub 2; sub 2 at the end of anim 3: (no param) next 2 when rand(-10, 10) <= 0 (11 of 20), else 0; param: 0. A disc knocked away (mode 3) never sets `returned`: the armour keeps the throw pose until the disc object ends (20 s after the throw).
- **6 death**: see Hit and death. Driver `0x822dad18`: a stoned armour frees the disc.
- Godot: `_think`, `_enter`, `_sense`, `_idle`, `_walk`, `_blocked`, `_throw`, `_dying`; the body fall / landing is the base terrain step (BT-3 built 2026-12-04: `EnemyBase.exe_terrain`, head (0, -59) + foot (0, 0), `+0x11d` = 1; the class has no wall response of its own beyond the `_blocked` edge probes). Test `disk00_exe_test`, `enemy_bt2_terrain_test`.

## Draw and boxes (steps 4, 5)
- Alive: base sprite draw. Draw `0x822dbcf8`: state 7 nothing, state 6 each part record that has not landed (`0x823d5008`: the part of the frame at the record position, int), else base. Part centres `0x823d5918` = ((ox + w/2) - pivotX, (oy + h/2) - pivotY), x negated for flip 2 (Godot: baked `frames/NNN_pK.png`, `tools/enemies2godot.mjs` PART_PNGS).
- Boxes: base `0x82245af8` rule (2+ boxes: box 0 hurt, box 1 contact = 40 x 40 in front of the chest; frames 21 / 22 one box = both), power ATK; no boxes in the death states (Godot).

## Shots (step 6, rule 9): the disc
- **Child object `0x824ae210`** (vtable `0x821eaef8`, base weapon object `0x82534a18`, category 0 / row 0x1d, power = owner ATK `0x82533878`, flags 0x40020022 = soul row 29, no bit 8; read 2026-12-26): sprite frame 23 spinning, box (-19, -20, 40, 40) hurt + contact via the base `0x824844b8`. Made at the throw frame at P = (x +-15, y - 32), anchor A = (x +-17, y - 54), goal X = (P.x +-110, P.y - 40) (+ = armour faces right); ctor flag `+0x180` = faces left. A strip (`0x824b05e0`, white vertices) joins A and the disc (mode < 3; a 0.6 px white band, CONFIRMED 2026-11-15, see Chain below; the old "1 px line, INFERRED" was stale).
- **Mode 0** (the only mode the armour makes; mode 1 `0x824ae928` is dead code): sub 0 flies at **400** px/s to X until |x - X.x| <= **48**; sub 1: phase += 2 pi dt, vel = v0 cos(phase), spin += pi/2 dt, until phase pi/2; sub 2: vel (0, **200**), gravity **588** px/s^2; contact flag and vy > 0: floor probe at (x, y + 16) lifts it, vy x **-0.7**, bounce count; third bounce -> sub 4, else sub 3 (hop speed saved); the disc **sits** (velocity 0) frand(0, 0.5) + **1.0** s, grind SE **0xc6** every 0.15 s, spark emitter; sub 3 hops again with the saved speed; sub 4 sits the same, then sub 5 flies to A at **400** px/s (vx x (1 + dt) per update) until |x - A.x| <= **8** -> mode 2 (at A, `returned`). Whirr SE **0xc7** every 0.2 s outside the sits. Terrain probe = the tile at (x, y + 16) -> vt+0x6c: contact flag unless tile type 1 or 8 (the outbound flight passes through walls).
- **Rule 9: NOT breakable** (CONFIRMED 2026-11-15; the 2026-11-02 "breakable" read `+0x16d` as a hit response). Region messages reach vt+0x28 `0x82484788` (the non-HP handler: team checks, then vt+0x2c `0x82534b38` = hit bookkeeping for player-owned shots only, and vt+0x30 `0x82534be0`: other region flag 0x10 -> vt+0x90, flag 8 with own bits 0..2 -> vt+0x94(2)); for the disc vt+0x90 and vt+0x94 are the empty stub `0x825f4170`, so a player attack does nothing to it. **`+0x16d` = the owner's release**: `0x82487e28(handle)` calls vt+0x5c `0x8249c260` (`+0x16d = 1`); the armour calls it at its death entry (`0x822db0bc`, state 6), at the catch (`0x822db6a4`, the returned disc), in the driver while stoned (`0x822dad18`) and in its destructor (`0x822daa60`), clearing its handle each time. The tick `0x824ae7a8` then removes a mode 2 disc and sends mode 0 / 1 to **mode 3** (knocked: vel = unit(+-1 along the armour's facing, -0.5) x (|v| if 2|v| <= 400 else 400), spin -6 pi, rolling spin = vx / 20 x dt x 59.94 rad/s (listing `0x824af814..0x824af930`: 2 pi / 125.664 x `0x8291cc3c` 59.94 / table `0x821f4974`[5] = 1), gravity 588, bounces vy x -0.5 / vx x 0.7, walls vx x -0.7, slopes vx x -0.7 / vy x 1.3, SE 0xa3, settles after 3 contacts or |vy| < 5, vx x -0.7 per update until < 5, then harmless (`+0xc0` = 0), fades 1 s, invisible until the 20 s life ends). **Its box is registered only while `+0xc0`** (tail of `0x824823a0`: region `+0xac` != -1 and `+0xc0`; query mask 3 for flags with 0x40000000), so a knocked disc hurts until it settles. Godot: `DiscArmorDisc.release()`, `EnemyDiscArmor._release_disc()`; no `hurt_rect` / `take_player_hit`; test `disk00_exe_test`.
- **Terrain test** (base update `0x824823a0` with `+0xb4` = 0, re-read 2026-11-15): P = pos + probe (`+0x34 / +0x38`), t = tile `0x823c31d8`(P). t == 0: contact only when the floor probe `0x823c2d80` or the right-edge probe `0x823c2720` at P (range 0) is non-zero, i.e. a room box there (Godot: `StageHit.mover_solid`, INFERRED stand-in for the room-box test `0x823c3f30`); t != 0: none on a water tile (`0x823c2340`) without bits 3; else the contact check `0x82482ac0` (`+0x15e` = 0: no back sweep) passes it to vt+0x6c `0x824af628` only when t has slope bits 0xc0 or no half-cell bits 0x30 (`+0x160` = 0); vt+0x6c ignores tile types 1 and 8. `+0x15b` = 0 (ctor), so no push-out `0x82482d38`.
- **Chain `0x824b05e0`** (CONFIRMED 2026-11-15): mesh packet `0x826151c0(0x1b0)` made at load (`0x824ae678`, prim 0xd = quad list, 4 vertices, shader `dchd_notex` `+0x1d4`); every update `0x824ae808` stores `+0x1d8` = atan2 of (disc - anchor) and `+0x1dc` = its length; the draw (mode < 3) writes local corners (0, -0.3), (0, 0.3), (length, 0.3), (length, -0.3) (`0x821d5934` / `0x821c1240`), colour 0xffffffff, turned by `+0x1d8` and placed at the anchor through the screen matrix (`0x8291cfac` / `0x8291cfb8` x 0.5 / -0.5 and 1 / camera zoom only centre the view), normal alpha `0x82931b4c`, 2D flags 0x1c0, depth from the owner sprite: a **0.6 px white band** from the anchor to the disc centre. Godot `_draw` polygon.
- Life: removed 20 s after the throw (`0x820f8cdc`) in any mode.

## Effects (step 7)
- Landing sparks of a dying part: one p_com00 type 0 object (`0x8222d4d0`, anim 0 fire) at (x + frand(-24, 24), y), velocity (0, -5), acceleration (0, -frand(100, 400)) (`FxSprite`, frees itself). CONFIRMED.
- Disc grind sparks (`0x824b0438`): ribbon class `0x82236468` at (x, y + 16), direction (+-1, -0.5), cone pi/2 x 0.25, speed 500 / 100, 0.08 / 0.02, ints 4 / 30 / 0 / 5, 1/60, colours 0xffff80ff -> 0xc54000ff. `DiscArmorSpark` (4 strips per emission, an emission every 1/30 s from the first update until the disc leaves the sit): CONFIRMED from the ribbon class (ints 4 = strips, 30 = emissions per second, 0 = no maximum, 5 = segments).

## Hit and death (step 8)
- vt+0x84 not overridden (no flinch). OnDeath `0x822dbea8`: base OnDeath, next = 6 when none pending. State 6: sub 3 makes one record per part of the shown frame (object + part centre, vy = frand(**80**, **120**) px/s, landed = 0), SE **0x55**, sub 4: each update y += vy dt; floor probe `0x823c2d80` at (x, y) != 0 -> landed (the part vanishes, one spark); all landed (counted one update late) -> state 7 -> removed. No x motion, no spin, no gravity. The disc is freed on entry.

## Sounds (step 9)
- 0xc5 catch (anim 3 start), 0x55 death, 0xc7 disc whirr (0.2 s), 0xc6 disc grind (0.15 s), 0xa3 knocked disc contact. No walk / voice sounds in the class.

## Routines (checked 2026-11-02)
Status of every row below (the generated lists keep their addresses): **FAITHFUL** (read, built, tested): dtor `0x822daa08` / `0x822daa60` (`_exit_tree` frees the disc), Load (generic), driver `0x822dad18` (stoned -> disc freed), Draw `0x822dbcf8` (`_dying`, part pieces), set.dat param `0x822da830` (`param & 1`), Init `0x822dabc8`, Aux `0x822dad70` (`_spawn_disc`), Think `0x822dae38` and its state functions `0x822daef0` (`_enter`), `0x822db180` (`_idle`), `0x822db318` (`_walk`), `0x822db568` (`_throw`), `0x822db7f8` (`_dying`), `0x822dbef0` (`_dist`), `0x822dc058` (`_face_target`), `0x822dc150` (`_sense`), `0x822dc6a8` (`_blocked`), `0x822dc9c8` (vector push), OnDeath `0x822dbea8` (`_on_death`). Disc `0x824ae210` family: ctor, `0x824ae7a8`, `0x824ae808`, `0x824aed88` (mode 0), `0x824af628`, `0x824af748` (mode 3), `0x824b0028` (`DiscArmorDisc` functions): **FAITHFUL** except the base terrain sweep (`0x824823a0`, tile at the probe point only) and mode 3's roll spin scale (INFERRED). `0x824b0438` sparks (`DiscArmorSpark`) and `0x824b05e0` chain strip (`_draw` polygon): **FAITHFUL** since 2026-11-09 / 2026-11-15 (the old "INFERRED look" was stale, corrected by the PS3 audit 2026-12-11). `0x824ae928` / mode 1: NOT BUILT (never entered: nothing calls the mode set with 1).

Generated by `tools/enemy_routines.mjs disk00`: class `disk00`, factory 0x822dab78, ctor 0x822da850, vtable 0x821e3338 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822daa08 | 0x54 |  | |
| +0x8 | Load (sprites, sound groups) | 0x82347750 | jump to 0x82240b88 |  | |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x822dad18 | 0x58 |  | |
| +0x24 | Draw | 0x822dbcf8 | 0x1ac |  | |
| +0x4c | Set.dat param | 0x822da830 | ~0x20 |  | |
| +0x68 | Init | 0x822dabc8 | 0x150 |  | |
| +0x6c | Aux update (shots, parts) | 0x822dad70 | 0xc8 |  | |
| +0x70 | Think | 0x822dae38 | 0xb4 |  | |
| +0x88 | OnDeath | 0x822dbea8 | 0x48 |  | |

Class-private functions reached from the slots (21; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x822da830 | ~0x20 | +0x4c |  |  |
| 0x822daa08 | 0x54 | +0x0 | 0x822daa60 |  |
| 0x822daa60 | 0x114 | +0x0 |  |  |
| 0x822dabc8 | 0x150 | +0x68 |  |  |
| 0x822dad18 | 0x58 | +0x10 |  |  |
| 0x822dad70 | 0xc8 | +0x6c | 0x824ae210 |  |
| 0x822dae38 | 0xb4 | +0x70 | 0x822daef0 0x822dc150 0x822db7f8 0x822db568 0x822db318 0x822db180 |  |
| 0x822daef0 | 0x28c | +0x70 | 0x822dc9c8 0x822dc058 |  |
| 0x822db180 | 0x198 | +0x70 | 0x822dc058 0x822dbef0 |  |
| 0x822db318 | 0x24c | +0x70 | 0x822dc6a8 0x822dbef0 |  |
| 0x822db568 | 0x28c | +0x70 |  |  |
| 0x822db7f8 | 0x500 | +0x70 |  |  |
| 0x822dbcf8 | 0x1ac | +0x24 |  |  |
| 0x822dbea8 | 0x48 | +0x88 |  |  |
| 0x822dbef0 | 0x168 | +0x70 |  |  |
| 0x822dc058 | 0xf4 | +0x70 |  |  |
| 0x822dc150 | 0x558 | +0x70 |  |  |
| 0x822dc6a8 | 0x31c | +0x70 |  |  |
| 0x822dc9c8 | ~0x54 | +0x70 |  |  |
| 0x82347750 | jump to 0x82240b88 | +0x8 |  |  |
| 0x824ae210 | 0x374 | +0x6c |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821eaef8 | ctor | 0x824ae210 0x824ae5e0 | +0 0x824ae588, +8 0x824ae678, +14 0x824ae7a8, +24 0x824b05e0, +60 0x824ae730, +68 0x824ae808, +6c 0x824af628 | 0x824ae210 | ;  | |

Shared helpers called (not walked; most-used first):

0x822400e0(7) 0x823d4098(5) 0x82487e28(4) 0x8225cec0(3) 0x825c08c8(3) 0x825fc588(2) 0x823d5918(2) 0x82755080(2) 0x823c31d8(2) 0x82250ad8(2) 0x823c2d80(2) 0x82240cb0(1) 0x823d5008(1) 0x82241ba0(1) 0x82243ac0(1) 0x82247990(1) 0x82241df0(1) 0x82534a18(1) 0x825c0558(1) 0x825c07c8(1) 0x824b0028(1) 0x823c3150(1) 0x82454930(1) 0x823d2df8(1) 0x823d1660(1) 0x825c0958(1) 0x82549eb8(1) 0x8222d4d0(1) 0x822328e8(1) 0x823c2468(1) 0x823c2720(1)

Read against the original side by side 2026-12-26 (M8/06): `0x822dae38`, entry `0x822daef0`, idle, walk (after a turn at a wall the update ends, raw code `0x822db4e0`), throw, wall test: same as ours.
