# Final Guard (`final`)

Enemy class from the exe's spawner table (factory `0x8230e6e0`, ctor `0x8230e258`, vtable `0x821e3fb0`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`, read by range `0x8230e500..0x82314a00`) of Load `0x8230e730`, driver `0x8230e920`, tick `0x8230e9b8`, Aux `0x8230ea20`, net receive `0x8230ebe0`, Think `0x8230ee50`, draw `0x8230f128`, death request `0x8230f198`, hit `0x8230f268`, damaged `0x8230f358`, boxes `0x8230f498`, the helpers `0x82310530` / `0x823106a0` / `0x823137c0` / `0x823138b0` / `0x82313a50` / `0x82313b98` / `0x82313c60` / `0x82313d20` / `0x82313ec0` / `0x82314060` / `0x82314140`, the picker `0x823133b0`, all 14 state functions `0x82310ae0..0x82312fe8`, the death piece class `0x823142c8` / `0x823145d0`; constants and tables from the PE (2026-11-07, Opus). Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (jnt2). Godot: `godot/enemies/final_guard/enemy_final_guard.gd` (`EnemyFinalGuard`), flame pillar shot `final_guard_shot.gd`; test `tests/enemies/final_guard_exe_test.gd`; render `tests/tools/final_render.gd`. Not seen in play.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-07 coverage table below)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02; 2026-11-07: the facing from the set.dat flag is kept for life: no state turns it)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-07: all 14 states + the picker read and built; the old idle -> walk -> attack loop was INFERRED and is replaced; net receive not built (offline)) (net receive = M5)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; jnt2 through JntPlayer, 51 joints, 16 anims)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-07: the region layout read and built; 2026-11-09: the halberd lane mapping and the +-2 px facing shift read from the listing `0x8230f540..0x8230fadc` (the decompile's lanes were mixed): see Boxes; the mace / body blocks re-read from the listing (mace symmetric about its centre, body boxes not turned))
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-07: the spawn read; 2026-11-09: the shot class `0x824c99b0` read = a **flame pillar** that chains along the floor (type 0 left, type 2 right), sprite p_com00 frames 217 + 188..191, grow / shrink, region, chain rule; **not breakable** (the 2026-11-02 "breakable, from the base shot" was wrong); see Shots)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-07: death pieces, footstep dust, smoke; 2026-11-09: the afterimage `0x823137c0` / `0x823138b0` / `0x82313a50` (frame class `0x821e1a5c`) read and built on the blade (joint 34) in the swing / throw and the spiked pole (joint 36) in the thrusts; the piece spin sign table `0x821df6e8` read (sign from the sprite angle +0x38 = -Godot rotation); see Effects)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-07: hit `0x8230f268` = guard regions take no damage (the old "weak point" name was wrong); vt+0x84 `0x8230f358` = a once-only call `0x82453960(player, 0x46)` for character 6 at <= 50 % HP (not built: offline voice / unlock, unread target); death anim 11 -> pieces -> removed) (roadmap ENEMY_ROUTINES.md "Final Guard" [RE])
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-07: table below; 0xa0 is the footstep, not the attack)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-07)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-07: `final_render.gd`: 16 anims both facings, throw with shots, thrust, guard, death pieces, nothing left after; looked at by the author; test "smoke / dust free themselves")
- [x] 12. Tests pass (2026-11-07: `final_guard_exe_test`, `all_enemy_sprites_test`, `chapter2_spawn_drop_test`, `enemy_first_frame_place_test`, `enemy_flip_test`)
- [x] 13. Terrain and base hooks (2026-12-04): **RE done and BUILT 2026-12-04 (BT-6f, godot f1eea6f, `enemy_bt6f_final_test`; `BodyProbe.exe_place` for the 256 px ray; aim point = skeleton origin)**: post-think `0x82310530` feet (anchor contact - 1, x 0 / +16 / -16, every Think), 6 walls (56, 48) (56, 0) (56, -48) (-16, 48) (-16, 0) (-24, -48) while |vel.x| > 1e-5, no `+0x11d` / `+0xe8` write (base gravity always on, g 1.0), spawn by the own 256 px ray with joint 18 on the floor; section Terrain; ENEMY_AI BT-6f
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/c/d done 2026-12-11, Sonnet; b done: PS3-final-1 (the Shanoa voice) built 2026-12-12)
  - [x] a. INFERRED / unread items and what we ship: (1) anchor start 12 px below the floor, lifted by the first base resolve (INFERRED from pose data + resolve; the placement `0x8230e920` is CONFIRMED): built as `BodyProbe.exe_place` + base push-out; (2) vt+0x84 `0x8230f358` char-6 call (unread target, "not traced"): **not built** (now named, see fix PS3-final-1); (3) net receive `0x8230ebe0` / sync `0x82310920`: not built (offline); (4) `0x823106a0` region query, result not kept: nothing built; (5) INFERRED `Enemy_FinalGuard.cs` / `FinalGuard_Range.cs`: nothing taken (no values; the exe pillar has no time cap, the fan has 8 s).
  - [x] b. Cross-checked against the PS3 classes `Final` and `ShotFinal` (vtable map + ELF call lists, `tools/ppcdis.mjs`, Xenon decompile): **the form agrees; one provable gap: FIX `PS3-final-1`**. `Final` own overrides vs Xenon vtable `0x821e3fb0` (N -> N+1): 3 `Initialize` (536: `MagicJoint` ctor / `SetAnime`) = Load `0x8230e730`; 5 `PreUpdate` (220: `CorrectFloor`, `MagicJoint::Update`) / 8 `PostUpdate` = driver + tick `0x8230e920` / `0x8230e9b8`; 28 `Update` (596: `DispatchMessage`, `ShotFinal` ctor, `Shot::SetAttackPower`) = aux `0x8230ea20` (the throw's two shots); 29 `UpdateParallel` (720: `MagicJoint::MovePos`, `CheckCollision`, `UpdateBGCol` = `SetBGColPointFootData` / `SetBGColPointSideData`) = Think `0x8230ee50` + post-think probes `0x82310530` (3 feet + 6 walls); 13 `OnHitCallback` (284: `OnHitCallbackSetInvinTime` + base) = vt+0x30 `0x8230f268`; 23 `Dead` (260: effect remove = the afterimage release) = vt+0x58 `0x8230f198`; 35 `OnDead` = `0x8235fdf8`; 40 `SetHitRect` (8176) = boxes `0x8230f498`; 36 `OnHitShield` (empty), 34 `OnDamage` (4 B, empty) = vt+0x84 `0x8230f358`'s base part. The 14 `MainTask*` vs the 14 Xenon states, one to one by their calls: `Init` (`AddBlurInitialize`, `GetRoomNo`) = `0x82310ae0`; `Wait` (`GetTargetPosition`, `GetRoomNo`) = room wait `0x82310bf8`; `Ready` (anim) = enter `0x82310d48`; `Stand` (`RandFloatRange`, `ChoiceNextAttack`) = wait `0x82310e58`; `Walk` / `Back` (`CheckWall`, `CheckCliff`, `AddSmallSmoke` dust, `ChoiceNextAttack`) = `0x823110f0` / `0x823113e8`; `Slash` (`AddBlurBegin`, smoke) = swing; `Thrust` (no blur, no smoke) = swing 2; `ThrustGround` (`AddBlurBegin`, `SmallSmoke`) = throw (its two flame shots are made in `Update`); `ShieldAttackLower` / `Upper` (blur only) = thrust / thrust 2; `Guard`; `Dead`; `Disjoint` (`StartFreeParts`, `GetPartsNum`, `DisjointPart` x n, `RandFloatRange`) = the 26 pieces; `DisjointPart::Update` (`Hit::GetKind` floor test + `SmallSmoke`) = piece floor contact + smoke; blur users (`AddBlurBegin`) are exactly swing / throw / thrust / thrust 2 as the Xenon doc has them; `ChoiceNextAttack` (`CheckWall`, `CheckCliff`, `RandRange`) = picker `0x823133b0` + blocked tests. `ShotFinal` (own: Initialize, PostInitLoading, Update, SetAttackCollision, tasks `Init` / `Burn`; `Burn` calls `CheckWall` + `CheckCliff` = go-on test `0x824ca438`; `Update` makes the next pillar `Shot::Shot` = the chain): **no `OnHitCallback` / `OnDamage`** = not breakable (rule 9 agrees with the Xenon read and `FinalGuardShot`). Godot effects read: dust (`_step_dust`: two `FxSprite.smoke`, scale 0.8 -> 0.5, life 1, vel +-30), smoke (`_smoke`: 2.5 s, 1 -> 1.5, rise 20), pieces, afterimage, pillar all match the doc values. **Mismatch: the Shanoa voice (`Final::ShanoaTalk`).** Not checked: PS3 float constants of the pillar / pieces, `ChoiceNextAttack` thresholds (the Xenon values are CONFIRMED in the doc), `MainTask*` SE ids.
  - [x] c. more from the demo: names `Final::MainTask*`, `ChoiceNextAttack`, `AddBlurBegin` / `AddBlurUpdate` / `AddBlurEnd` (the afterimage, `Effect::BlurBase`), `UpdateBGCol`, `DisjointPart`, `FinalEffect::AddSmallSmoke` / `AddBigSmoke` / `AddSmallExplosion` / `AddBigExplosion`, `ShotFinal::MainTaskBurn`; **`Final::ShanoaTalk` names the open vt+0x84 call: `0x82453960(player, 0x46)` = `Player::PlayVoice(0x46)`** (PS3 `0xd4014`: `Enemy::GetHitPlayerHandle`, `Player::GetPlayerChara() == 6`, a `Rand` test, an HP float compare, a once-byte, `li r4,70` before `Player::PlayVoice`): the roadmap line "[RE] vt+0x84 ... its target not read" (`docs/roadmap/M4/ENEMY_ROUTINES.md`) is answered.
  - [x] d. INFERRED items the demo cannot settle: the 12 px anchor start (a data / resolve fact), the net paths, the fan comparisons. Settled: the vt+0x84 target is a player voice (names only; the voice cue behind id 0x46 and the HP / random gate are the Xenon `0x8230f358` values already in "Hit and death", CONFIRMED there). No FACTS.md change.

Result: **12/12** (2026-11-09; 2026-11-07: 9 + 3). Open lines: ENEMY_ROUTINES.md "Final Guard".

## PS3 audit fix list (2026-12-11, Sonnet)
**PS3-final-1 Shanoa voice (BUILT 2026-12-12: `_on_hit_alive` in `enemy_final_guard.gd`, attacker = `hit_attacker`, cue VX_SHA_ETC1 from SePlayer.VOICE_SUFFIX 0x46, test in `final_guard_exe_test.gd`; FIX, small).** Xenon vt+0x84 `0x8230f358` (damaged, alive): once per Final, at <= 50 % HP, when the attacker is a weapon object of a player whose character id is 6 (Shanoa) and `(rand >> 3) % 16 == 0`: `0x82453960(player, 0x46)` = **`Player::PlayVoice(0x46)`** (PS3 `Final::ShanoaTalk`, `li r4,70`). We ship nothing (doc "Hit and death": "not built"). Build: in `enemy_final_guard.gd` `receive_hit` / the alive-hit hook, a once flag, the HP <= 50 % and Shanoa-attacker gate, then play Shanoa's voice id 0x46 through the player's voice table (pros.md "Suction" voices, vt+0x478; the cue behind 0x46 is not looked up here). Test: not before 50 % HP, once, only for Shanoa, rand gate forced.

## Class (CONFIRMED)
- EnemyParam row 44: HP **20**, ATK **20** (`o0e`), name "Final Guard". jnt2 skeleton `j_final`: 51 joints, 16 anims, 88 poses, 26 drawn (no OPD anims; JntPlayer). The ground anchor is joint 10 (most poses), anchorY 12.
- Fields: jnt object `+0xf3e8`, state pointer `+0xf448`, enter flag `+0xf44c`, timer `+0xf3fc`, next state `+0xf450`, wait time `+0xf454`, room id `+0xf3f8`, last attacker `+0xf440`, halberd-hurts flag `+0xf408`, box parity `+0xf40c`, 7 attacker slots `+0xf410..+0xf428`, shot made `+0xf458`, shot request `+0xf459`, guard `+0xf45a` (+ base `+0x221`), anchor joint `+0xf404`, afterimage handle `+0xf5a0` / joint `+0xf5a4`, piece list `+0xf59c`.

## Spawn (step 2)
- No set.dat param. **Load `0x8230e730`**: the jnt object at (int x, int y), facing jnt `+0x28` = 1 (right) when the set.dat x `+0x78` >= 0, depth id x 0.001, anim 0 flags **0x62** (loop + root motion); first state `0x82310ae0`. No base first-frame drop; the driver `0x8230e920` places it once with its own 256 px ray `0x8224ecc8`: joint 18 (the pose 1 anchor joint) on the floor below the set.dat point (traced 2026-12-04, section Terrain; Godot places it the same way since BT-6f). **It never turns**: no state writes `+0x28`. Stages: 00_03 (1), 00_04 (2), 00_08 (3). Sound group: none.

## Terrain (post-think `0x82310530`, base hooks; RE 2026-12-04, Opus; CONFIRMED unless tagged)
Read: decompile + `ppcd.py` / `vmx128.mjs` listing of `0x82310530` (the decompile loses the probe lanes), Think `0x8230ee50`, driver `0x8230e920` + `0x8224ecc8`, the table `0x821da498`, a `scan.py` of every store to `+0x11d` / `+0x125` / `+0xe8` / `+0x117` in the class (`0x8230e258..0x82314f00`), the pose anchors of `final00/skeleton.json`.
- **Exe point vs Godot position:** Think moves the jnt to the object (`0x823cef60(pos - jnt.pos)`), runs the state and the jnt tick, then copies the jnt origin (`jnt+0x3c / +0x40`) to `+0x58 / +0x5c` unless the pose anchor joint changed (`+0xf404`; then the jnt is moved back onto the object instead), then calls `0x82310530`. So the exe object point (P, also the aim point) is the **skeleton origin**. Godot (`JntPlayer.ground_anchor`, `jp.position` = 0, no `pin_x`) keeps the node position on the anchor ground contact: exe point = `position + jp.anchor_off`, and exe offsets relative to the object point become `+ jp.anchor_off.y` relative to the Godot position (as for the Treant / Dullahan). Pose anchors: joint 18 / anchorY 12 in 52 poses, joint 10 / 12 in 33, joint 10 / 11 in 3; every pose has one.
- **Feet (every Think, no state gate):** `0x823cf748(jnt +0xf3e8, &ax, &ay)` (ints: ax = int(anchor joint x + jnt x), ay = int(joint y + anchorY x scale + jnt y)); **on success** `+0x125` = 0, counts `+0x1a8 / +0x1ac / +0x1b0` = 0, then 3 feet via `0x82243ac0`: (ax - int x, ay - 1 - int y), (+16, same y), (-16, same y) (`0x821bdd38` = 16; listing `0x8231057c..0x82310638`). Relative to the Godot position: (int(world anchor x) - int(x) + {0, 16, -16}, -1). It fails only while the jnt is not loaded (`+8` != 3): then nothing is cleared. (The Godot stand-in uses x 0 / +8 / -8 from the position, copied from the Gurkha Master: wrong on both counts.)
- **Walls (every Think while |vel.x `+0x80`| > 1e-5, `0x8210378c`; no state gate, no clear of their own):** 6 walls via `0x82243a78` from the table `0x821da498` (pairs stored {y, x}; loop `0x82310660..0x82310680`): **(56, 48), (56, 0), (56, -48), (-16, 48), (-16, 0), (-24, -48)** relative to the object point (Godot (x, y + `anchor_off.y`)), x raw: the base collision mirrors each as (x + 1) x s by the velocity sign, so the first three test 57 px ahead in the walk direction and the last three 15 / 15 / 23 px behind it (the base side probe is (x + 1) x s for every wall, negative x included: `0x82243ea8` as ported in `EnemyTerrain.resolve`).
- **Velocity `+0x80`:** (facing, 0) in walk forward, (-facing, 0) in walk back, (0, 0) in every other state entry (state table above); the base mover vt+0x74 (`0x82241f10`, 8 px cap) drifts the body 1 px/s while walking, as for the Treant / Gurkha Master.
- **Gravity and flags:** the class writes **no** `+0x11d`, `+0x125` (other than the post-think clear), `+0x117` or `+0xe8` (scan: none in `0x8230e258..0x82314f00`): base gravity always on (`+0x11d` = 1 from the base ctor), `+0xe8` = 1.0 (base ctor `0x8223fbb0`). So it falls off a ledge under the base gravity (600 + 0.4 T^2 per update) and lands by the base collision; walls stop the walk by the base push-out (`+0x115` is not read by the class). The probes stay through death and pieces (Think keeps calling the post-think) until the object is removed.
- **Spawn placement (driver `0x8230e920`):** base update first (no drop: probe count 0), then on the first frame with a loaded jnt (`+8` == 3) and `+0xf444` == 0: `0x8224ecc8(d, &pos)` with d = **joint 18's y** relative to the jnt origin (`*(jnt+0xcc)[18] + 8`): ray mode 3 from (int x, int y) to (int x, int y + **256**); hit -> pos = (hit x, hit y + floor offset `0x823c2d80` - d), i.e. joint 18 itself on the floor; no hit -> unchanged. `+0xf444` = 1 (once). Anim 0 shows pose 1 (anchor joint 18, anchorY 12), so the anchor contact starts 12 px below the floor surface and the first base resolve lifts it (push-out up to 16 px) (INFERRED from the pose data and the resolve; the placement code is CONFIRMED). (The 2026-11-02 "joint 18's sprite value: not traced" is this.)
- **No own terrain response:** besides the decision probe `0x82313d20` / `0x82313ec0` (blocked: wall within 112 px or no floor ahead, picker only) the class has no wall or floor test; the root motion is pushed out only by the base collision `0x82243ea8` (tick `0x8230e9b8` -> base `0x822417e0`).
- **Godot now (stand-ins; fix list BT-6f in ENEMY_AI.md "Base terrain per class"):** `_floor` (feet at position x 0 / +8 / -8, own fall `fall_step` / `fall_y`), no walls (the walk never stops at a wall except through the picker's `blocked`), spawn on the set.dat point, `aim_point()` = `position` although the exe aim is P = the skeleton origin (`position + jp.anchor_off`).

## State machine (step 3, CONFIRMED)
Think `0x8230ee50`: dying -> vt+0x58; the jnt moved to the position; `0x823106a0` (a region query whose result is not kept); the state function; jnt tick; position = jnt point unless the pose's anchor joint changed (`+0xf404`, the jnt is re-placed instead); `0x82310530` probes (3 floor probes at the anchor foot - 1, 6 wall probes while moving). Base `vel` is +-1 or 0 px/s; the motion is the jnt root motion (flags 0x60 / 0x62). "Step n" = jnt `+0x48` bit 3 with step `+0x58` == n.

| exe state | Godot | what |
|---|---|---|
| `0x82310ae0` | `S_INIT` | room id at the jnt point -> `+0xf3f8`; afterimage object made (`0x823137c0`); -> room wait, run at once |
| `0x82310bf8` | `S_ROOM` | anim 0 loop, v 0; waits until the room id at the target point (base `+0x60`) equals `+0xf3f8` |
| `0x82310d48` | `S_ENTER` | anim 1 once (0x60), v 0; finished -> wait |
| `0x82310e58` | `S_WAIT` | entry: v 0, wait = frand(**1, 2**), picker; anim 15 loop once the current anim ends; t > wait -> the picked state; room id 0: never leaves (timer clamped) |
| `0x823110f0` | `S_FWD` | entry: forward blocked -> anim 15 + re-pick; else anim 2 loop, v (+-1, 0). Loop wrap: pause + re-pick. Steps 2 / 9: **SE 0xa0** + footstep dust at the anchor foot |
| `0x823113e8` | `S_BACK` | entry: back blocked -> anim 15 + re-pick; else anim 3 once, v opposite. Finished -> anim 15 + re-pick. Steps 3 / 10: SE 0xa0 + dust |
| `0x82311708` | `S_SWING` | anim 6 once, v 0, **SE 0xa1**. Steps 3 / 9: smoke at joint 10 + (0, 10), SE 0xa0; step 7: **SE 0xa2** + afterimage on joint 34; step 11: **SE 0xa3** + 0xa0, afterimage off; step 14: SE 0xa0; finished -> wait |
| `0x82311bc8` | `S_SWING2` | anim 10 once, v 0; steps 2 / 12 SE 0xa0, step 6 **SE 0xa6**; finished -> wait |
| `0x82311e40` | `S_THROW` | anim 9 once, afterimage (colour 0xffff00ff), SE 0xa1; anim 9: past step 7 once -> **two shots** (Aux `+0xf459`); step 8: smoke at joint 10 + (0, 10); steps 2 / 6 / 8: SE 0xa0 / 0xa6 / **0xa4**; finished -> anim 12 loop; after **3 s** anim 13 once (step 7 SE 0xa0); finished -> wait |
| `0x82312348` | `S_THRUST` | anim 4 once, v 0; step 6: afterimage on joint 36 (until step 9); step 3 / 15 SE 0xa0; step 7: **halberd hurts** (`+0xf408`), **SE 0x106** + 0xa6; step 9: **SE 0xa5**, halberd harmless; finished -> wait |
| `0x82312740` | `S_THRUST2` | anim 5, the same events, and the anim **pauses at step 6 for 0.7 s** (`0x82103bc8`) |
| `0x82312bc8` | `S_GUARD` | anim 7 once (step 2 SE 0xa5); finished -> anim 14 loop, guard flags on; after **3 s** anim 8 once, guard off (step 2 SE 0xa0); finished -> wait |
| `0x82312e70` | `S_DEATH` | anim 11 once; step 2 SE 0xa3; finished -> paused, pieces |
| `0x82312fe8` | `S_PIECES` | see Effects |

- **Picker `0x823133b0`** (offline; rand = `0x825c08c8` = a + r % (b - a)): d = target point - position. Room at the target != `+0xf3f8` -> wait again. Player behind (jnt facing 1 and dx <= 0, or 0 and dx > 0; `0x82313c60`): back blocked -> throw; else rand(0, 1100) % 11 != 0 -> walk back, else throw. Player in front: forward blocked -> walk back; |dx| < **112** (`0x821c01e8`): r = rand(0, 3100) % 31: < 10 swing, < 20 swing 2, < 25 throw, 25 thrust, 26 thrust 2, 27..28 guard, else walk back; |dx| >= **208** (`0x821da73c`): 1 in 11 throw, else walk forward; between: r = rand(0, 3000) % 30: 0 swing, 1 swing 2, 2..6 throw, 7..16 thrust, 17..26 thrust 2, 27 guard, 28..29 walk forward.
- **Blocked** `0x82313d20` / `0x82313ec0`: from (anchor foot x, floor - 2) along the facing (negated for back): a solid within **112** px (`0x8224eaf8`) or no floor within 14 px below the point 112 px out (`0x8224e7c0` mode 0xe).
- Net receive `0x8230ebe0` / `0x823109b0` / `0x82310920` (clients get the state index 0..8 and a jnt point) not built (offline).

## Draw (step 4)
- jnt2 draw through JntPlayer (`ground_anchor`, `use_pivot`); draw `0x8230f128` skips the jnt while dying-hidden or not shown.

## Boxes (step 5, `0x8230f498`)
- Every update (jnt ready, not dying): **halberd** from joint 36's frame-4 box (`0x823d34e0`: pivot subtracted, the sprite flip applied) as ints x0 / x1, y0 + **3** / y1 - 3 (`0x821be748`), flags **0x40000010** (a guard region: hits there do no damage) or **0x40020091** while `+0xf408` (the thrust: it hurts, power ATK). Read from the listing `0x8230f540..0x8230fadc` (2026-11-09; the decompile mixes the lanes): with the sprite angle a (`0x822aa6e0`, sin `0x822d2870`, cos = sin(a + pi/2)), **A** = (x0 cos - y0' sin, x0 sin + y0' cos) and B_y = x1 sin + y1' cos; **dy = (B_y - A_y) / 3 x 0.5** (`0x828f6a94`, `0x82103838`), **dx = -dy / cos x sin** (the step follows the joint's own y axis; B_x is never used). For k = 0..2, t = 2k + 1 (`0x821d8f38` = 2, `0x82102fdc` = 1): corner x = A_x + **2** when jnt `+0x28` == 1 (right) else **-2** (`0x821d8f38` / `0x821c7a88`) + t dx, centre y = A_y + t dy; the region (shape `0x821e10c0` type 1, two corners) runs x **[corner, corner + 24]** (the vector `0x821f8a00` = 12 is added, taken off and added again: not centred) and y **[centre - dy, centre + dy]**, plus the jnt point `+0x3c` and the sprite point (`+4` / `+8`). Over all 16 anims the halberd sprite turns at most 16 degrees (cos >= 0.959), so dy stays positive. Then the pair table `0x821da4d4` (joint, frame): (0, 14) (2, 15) (4, 13) (8, 11) (10, 10) (16, 7) (18, 6) (32, 17) (34, 16), even pairs one update and odd the next (`+0xf40c`), each only while that joint shows that frame (`0x8225b9f0`): frame 4 -> the same halberd block (never reached: no pair holds frame 4); frame **16** (joint 34, the mace) -> 3 squares centred on the object point `+0x58` + the sprite point + **96 / 72 / 40** x (sin a, -cos a), half **8 / 12 / 16** (`0x821da650` / `0x821da65c`), **0x40020021** (contact, not hittable); any other -> the frame box (flip applied, not turned) scaled **x 0.6, y 0.8** (`0x821c5144` / `0x821c497c`) + the sprite point + the jnt point, **0x40020009** (hurt + contact, power ATK). Godot `_halberd` / `_mace` / `_body`; test "halberd squares".

## Shots (step 6, rule 9)
- Aux `0x8230ea20` on `+0xf459` (the throw, past step 7, once): point = the anchor foot (`0x823cf748`) + (**+-74** by the facing, **3**); two `0x824c99b0` shots, **type 0** and **type 2**, facing byte 0, depths jnt + 0.001 / + 0.002 (overwritten by the shot's own part depths), damage `+0x110` = ATK x **1.25** (`0x821c866c`).
- **Shot class** (ctor `0x824c99b0`, vtable `0x821ebcf0`, 0x188 bytes, object base `0x82481d60`; read 2026-11-09 from the decompile of the ctor, load `0x824c9ab0`, init vt+0x60 `0x824c9b18`, aux vt+0x64 `0x824c9d40`, start state `0x824c9e70`, region vt+0x78 `0x824ca218`, and the listings of the grow state `0x824c9f08` and the go-on test `0x824ca438`, which have no .pdata entry): a **flame pillar** that makes the next one along the floor.
  - Sprite: two parts of p_com00 (part vtable `0x821e1330`, its draw `0x823d2648` takes the part `+8` id as a **frame** number, not an anim): part 0 = frame **217** "fire" (palette shift **3**, draw offset (0, 1), blend 1 additive, colour 0xffffffff, scale 0 at first), part 1 = frames **188..191** (additive, alpha **0x50**, hidden at first); layer 3, depth **25000** + index x 0.001 (`0x8292aa64`, static init chain 5000 + 4 x 5000); flip flags = the type (part vt+0x70 -> `+0x30`, passed to the draw): **type 2 is drawn x-flipped**.
  - Start `0x824c9e70`: t = 0, **SE 0x36** (`SE_UNI_BOMB_M`) at the point (`0x82250ad8`), then the grow state at once. Grow `0x824c9f08` (t += dt): t < **0.3**: sx = t x 2.5 x 1.6667 (= 4.1667 t), sy = **3.5** t / 0.3; t < **0.6**: sx the same, k = (t - 0.3) / 0.3, sy = 3.5 (1 - k), part 0 alpha 255 (1 - k); t >= 0.6: removed (state `0x8249c280` sets `+0x17`). Part 1 shown while **0.18 < t < 0.42** (static init `0x828367a8` / `0x828367c8` = 0.3 x 0.6 / 0.3 x 1.4): u = (t - 0.18) / 0.24, part point (0, -(**50** u + **53.6**)) (`0x821c4524`; `0x8292aa8c` = 0.18 x 3.5 x 53.333 + 20), scale (sx, 2u), frame 188 + c with c = 0..3 stepped every update.
  - **Chain**: once, at the first update with t > **0.12** (`0x828ff8c0`) where the go-on test passes, the aux slot makes the next pillar of the same class at (x **+ 16**, y) for type 2 and (x **- 16**, y) for type 0 (`0x821f89f0`, picked by part 0's stored type), with the same type and facing, `+0x110` / `+0x114` copied. Go-on `0x824ca438`: d = (+1, 0) for type 2, (-1, 0) for type 0; **false** when the 16 px ray from (x, y - **10**) along d hits a solid (`0x8224eaf8`, `0x828ff8c4`, `0x821f8a60`) or no floor lies within **11** px below (x + 16 d, y - 10) (`0x8224e7c0` mode 0, `0x828ff8c8`). So the flame runs both ways from the throw point at 16 px per 0.12 s (about 133 px/s) until a wall or a ledge; each pillar lives 0.6 s.
  - Region (vt+0x78, every update): x **[x - 7.5 sx, x + 7.5 sx]** (`0x821c7f00`), y **[y - 30 sy, y]** (`0x821bfa84`), flags `+0xb0` = **0x40020102** (base ctor: 0x40000002 for an enemy owner; ctor `| 0x20100`: **fire** 0x100 + 0x20000), power int(`+0x110`), re-hit `+0x114` = **1.0 s** (base ctor, enemy owner).
- **Rule 9: NOT breakable** (CONFIRMED 2026-11-09): the only region has no bit 3 (8), the class's vt+0x5c (hit response) is the empty stub `0x825f4170`, no HP. (The 2026-11-02 "breakable, base shot hit response" was an assumption from other shot classes.)
- Godot `FinalGuardShot` (`make(at, type, atk)`, `step`, `can_go_on`, `hit_rects`); test "pillar ..." in `final_guard_exe_test`.

## Effects (step 7)
- **Footstep dust** `0x82314140` (walk steps): two p_com00 smokes (`0x8222dd18` block {0.8, 0.5, 1.0, 0xffffff80, 0, 0}: start scale 0.8, end 0.5, life 1.0 s, as the Dullahan's mapping of the same block) at the anchor foot with velocities (**+30, 0**) and (**-30, 0**). **Smoke** `0x82314060` ({1.0, 1.5, 2.5, 0xffffff80, 20, 2}: life 2.5, scale 1.0 -> 1.5, rise 20) at joint 10 + (0, 10) in the swing / throw and at each piece's first floor contact. Godot `FxSprite.smoke` (frees itself).
- **Death pieces** `0x82312fe8`: every joint detached; 26 pieces from table `0x821da518` (joint, frame, delay byte): (50,0,3) (48,0,3) (46,0,3) (44,0,3) (42,0,3) (40,0,3) (38,0,3) (22,2,5) (26,1,3) (24,3,4) (36,4,3) (6,9,8) (8,11,9) (10,10,10) (12,8,10) (4,13,1) (14,5,8) (16,7,9) (18,6,10) (20,12,10) (2,15,6) (0,14,7) (28,18,5) (34,16,2) (32,17,2) (30,19,4); **SE 0xa7**. Piece `0x823142c8` / `0x823145d0`: waits delay x **0.2 s**, then v = (frand(**-50, 50**), frand(**-30, -10**)), gravity **400**, spin frand(pi/12, pi/4) x sign; floor test at the lowest rotated corner of the frame's box (`0x823d34e0`): first contact -> smoke + landed timer; bounce vy = -vy x **0.5**, vx x **0.9**; speed < **20** -> stopped; landed: alpha (1 - 2 t), done at **0.5 s**; all done -> removed. (The 2026-11-02 text "(frand(-30, 50), frand(-50, -10))" had the lanes swapped; the 14-joint subset is replaced by the table.)
- **Piece spin sign** (`0x823142c8`, 2026-11-09): index = (sprite angle `+0x38` < 0) into the 2-entry table `0x821df6e8` = (1, -1); spin = frand(pi/12, pi/4) x that sign, added to `+0x38` each update (`0x823145d0`). The jnt draw `0x823d01a0` stores `+0x38` = -`0x822aa6e0`(u16 joint angle), a value in (-pi, pi], and Godot's rotation = -`+0x38` (FACTS "Sprite angle handedness"), not wrapped: Godot wraps it to (-pi, pi] and turns the piece by +|spin| when it is > 0, by -|spin| when it is <= 0 (`spin_sign`; the 2026-11-07 code took the unwrapped rotation's sign, wrong for angles past pi and at 0).
- **Afterimage** (2026-11-09, decompile `0x823137c0` / `0x823138b0` / `0x82313a50`, `0x822509c0`, `0x82234830`, `0x82234670`, `0x82233de8`, `0x822341c8`, `0x8222ff60`): the init state makes one 0x74-byte **frame afterimage object** (class `0x821e1a5c`, ctor `0x822509c0` with depth 65535, sprite = joint 0's OPD sprite, layer 3 via vt+0x38; handle `+0xf5a0`). Start `0x823138b0(joint, frame, colour)`: joint `+0xf5a4`, point = jnt `+0x3c` + the joint sprite point (`+4` / `+8`), angle = that sprite's `+0x38`, frame `+0x70`, colour `+0x68`, depth = jnt depth - 0.001 (behind the body), flip byte `+0x6c` = the sprite's `+0x28`, then the trail start `0x82233d28(life 0.1, scale0 1.0, interval 0.02)` (`0x821037d8` / `0x82102fdc` / `0x821c2cb4`; a no-op while recording). Follow `0x82313a50`: point and angle again. Stop: `+0x54` / `+0x55` = 0 (no more samples; the recorded ghosts are still drawn by `0x82234830` until they expire). Every frame the draw records {clock, point, colour, angle, frame, flip} (`0x822341c8`) and draws the ghosts (`0x82233de8`): position interpolated, the older sample's frame / angle / flip, scale 1, colour x (tint + (255 - tint) f) / 255 with the component tint `+0x14` = **0xffffff00** (`0x8222ff60`): **rgb kept, alpha x f**, blend `+0x1a` = 0 (normal).
  - Uses (decompile of the states): swing `0x82311708`: start on joint **34** (the blade) frame **16**, colour **0xffffffff** at step 7, follow while 6 < step < 11, stop at step 11. Throw `0x82311e40`: start on joint 34 frame 16, colour **0xffff00ff** (yellow) at the state entry, follow every update of anim 9, stop when anim 9 ends. Thrust / thrust 2 (`0x82312348` / `0x82312740`): start on joint **36** (the spiked pole) frame **4**, white, at step 6, follow while 6 <= step <= 8, stop at step 9. Death (vt+0x58): the object is released.
  - Godot: `AfterimageTrail` frame source (`set_frame_source`, `record_frame`, `stop`; the shared draw now keeps rgb and fades alpha only, also fixed for the anim users and the Aliorumnas triangle trail), `_after_start` / `_after_follow` / `_after_stop` in `EnemyFinalGuard`; test "afterimage ..."; render `swing_after_*`, `thrust_after_*`, `throw*`.
- Frame pivots (ENEMY_ROUTINES "Findings for other enemies", `JntPlayer.use_pivot`): every p_final00 frame has pivot (0, 0) (opdinfo), so `use_pivot` changes nothing here; the same holds for the other jnt2 sets without it (ent00 Treant, boss_fafni_00 Gergoth, dula00, last / boss_last Menace); only frdm00, sedm00, thdm00 and troop have non-zero pivots, and they set it.
- Naming: joint 34 frame 16 (the "mace" of the boxes) is the big blade, joint 36 frame 4 (the "halberd") the spiked pole / shield.

## Hit and death (step 8)
- vt+0x30 `0x8230f268`: stores the attacker (`+0xf440`); a hit on one of its regions with flag **0x10** (the halberd guard squares) never reaches the base hit, so **no damage** (the 7-slot attacker list `+0xf410..` only marks the attacker's hit record as blocked); any other region -> base hit `0x82246df0`. Godot: `hit_part` < the guard count -> 0 damage.
- vt+0x84 `0x8230f358`: once, at <= 50 % HP, if the attacker is a weapon object of a player whose character id (dll vt+0x240) is 6 and (r >> 3) % 16 == 0: `0x82453960(player, 0x46)` = Player::PlayVoice(0x46) (built 2026-12-12, PS3-final-1).
- vt+0x58 `0x8230f198`: unless dying: afterimage released, state `0x82312e70`. OnDeath: the shared `0x8235fdf8`.

## Sounds (step 9)
| id | trigger |
|---|---|
| 0xa0 | footstep (walk steps 2 / 9, back 3 / 10, and the swing / throw / thrust / guard steps listed above) |
| 0xa1 | swing / throw start |
| 0xa2 | swing step 7 (swish) |
| 0xa3 | swing step 11; death step 2 |
| 0xa4 | throw step 8 |
| 0xa5 | thrust step 9; guard-up step 2 |
| 0xa6 | swing 2 step 6, throw step 6, thrust step 7 |
| 0x106 | thrust step 7 |
| 0xa7 | death pieces start |

## Routines (coverage, 2026-11-07)
| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8230e500` / `0x8230e558` | destructor | node freed | FAITHFUL |
| +0x08 `0x8230e730` | load | `setup`, `_init_state` | FAITHFUL |
| +0x10 `0x8230e920` | driver (+ `0x8224ecc8` once) | EnemyBase | FAITHFUL (`0x8224ecc8` not traced) |
| +0x1c `0x8230e9b8` | tick + attacker slots | EnemyBase | FAITHFUL (slots: blocked marks only) |
| +0x24 `0x8230f128` | draw | JntPlayer | FAITHFUL |
| +0x30 `0x8230f268` | hit (guard regions) | `receive_hit` | FAITHFUL |
| +0x58 `0x8230f198` | death request | `_on_death` | FAITHFUL |
| +0x6c `0x8230ea20` / `0x8230ebe0` | aux (shots) / net receive | `_shots` / - | FAITHFUL / NOT BUILT (offline) |
| +0x70 `0x8230ee50` | Think | `_think` | FAITHFUL |
| +0x80 `0x82310920` | net sync | - | NOT BUILT (offline) |
| +0x84 `0x8230f358` | damaged: char-6 call | `_on_hit_alive` | BUILT (Shanoa voice 0x46, PS3-final-1) |
| +0x88 `0x8235fdf8` | OnDeath | `_on_death` | FAITHFUL |
| +0x9c `0x8230f498` | boxes | `_register` | FAITHFUL (listing 2026-11-09) |
| `0x82310530` / `0x823106a0` | probes: 3 anchor feet (0 / +-16) every Think, 6 walls while moving / region query | `_register_probes` (feet + walls; the base step answers; also in death / pieces) / - | CONFIRMED, built 2026-12-04 (BT-6f) / no kept result |
| `0x8230e920` + `0x8224ecc8` | driver: base update, then once the 256 px placement ray (joint 18 y on the floor) | `_init_state` via `_place()` = `BodyProbe.exe_place(hit, spawn_pos, 256)` with joint 18 on the floor | CONFIRMED, built 2026-12-04 (BT-6f) |
| `0x82310ae0 .. 0x82312fe8` (14 states) | states | `_think_state` | FAITHFUL |
| `0x823133b0` / `0x82313c60` / `0x82313d20` / `0x82313ec0` | picker / front / blocked | `pick` / `blocked` | FAITHFUL |
| `0x82314140` / `0x82314060` | dust / smoke | `_step_dust` / `_smoke` | FAITHFUL |
| `0x823142c8` / `0x823145d0` | death piece | `_start_pieces` / `_pieces_think` | FAITHFUL |
| `0x823137c0` / `0x823138b0` / `0x82313a50` | afterimage make / start / follow | `trail`, `_after_start` / `_after_follow` / `_after_stop` | FAITHFUL (2026-11-09) |
| `0x824c99b0` / `0x824c9ab0` / `0x824c9b18` / `0x824c9d40` / `0x824c9e70` / `0x824c9f08` / `0x824ca218` / `0x824ca438` | flame pillar shot | `FinalGuardShot` | FAITHFUL (2026-11-09) |

Generated by `tools/enemy_routines.mjs final`: class `final`, factory 0x8230e6e0, ctor 0x8230e258, vtable 0x821e3fb0 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8230e500 | 0x54 |  | |
| +0x8 | Load (sprites, sound groups) | 0x8230e730 | 0x1f0 |  | |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x8230e920 | 0x94 |  | |
| +0x1c | Tick (ailments, Think, gravity) | 0x8230e9b8 | 0x64 |  | |
| +0x24 | Draw | 0x8230f128 | 0x70 |  | |
| +0x30 | Hit received | 0x8230f268 | 0xe8 |  | |
| +0x58 | Death request | 0x8230f198 | 0xd0 |  | |
| +0x6c | Aux update (shots, parts) | 0x8230ea20 | 0x1c0 |  | |
| +0x70 | Think | 0x8230ee50 | 0x2d8 |  | |
| +0x80 | Net sync | 0x82310920 | 0x90 |  | |
| +0x84 | Damaged but alive | 0x8230f350 | jump to 0x8230f358 |  | |
| +0x88 | OnDeath | 0x8235fdf8 | 0x40 |  | |
| +0x9c | Register boxes | 0x8230f498 | 0x1094 |  | |

Class-private functions reached from the slots (25; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8230e500 | 0x54 | +0x0 | 0x8230e558 |  |
| 0x8230e558 | 0x184 | +0x0 |  |  |
| 0x8230e730 | 0x1f0 | +0x8 | 0x82310ae0 |  |
| 0x8230e920 | 0x94 | +0x10 |  |  |
| 0x8230e9b8 | 0x64 | +0x1c |  |  |
| 0x8230ea20 | 0x1c0 | +0x6c | 0x8230ebe0 |  |
| 0x8230ebe0 | 0x270 | +0x6c | 0x82310e58 0x823110f0 0x823113e8 |  |
| 0x8230ee50 | 0x2d8 | +0x70 | 0x823106a0 0x82310530 0x823cef60 |  |
| 0x8230f128 | 0x70 | +0x24 |  |  |
| 0x8230f198 | 0xd0 | +0x58 | 0x823133b0 0x82311708 |  |
| 0x8230f268 | 0xe8 | +0x30 |  |  |
| 0x8230f350 | jump to 0x8230f358 | +0x84 |  |  |
| 0x8230f498 | 0x1094 | +0x9c |  |  |
| 0x82310530 | 0x16c | +0x70 |  |  |
| 0x823106a0 | 0x280 | +0x70 |  |  |
| 0x82310ae0 | 0x114 | +0x8 | 0x82310bf8 |  |
| 0x82310bf8 | 0x150 | +0x70 |  |  |
| 0x82310d48 | 0x110 | +0x70 |  |  |
| 0x82310e58 | 0x298 | +0x70 | 0x823133b0 |  |
| 0x823110f0 | 0x2f4 | +0x70 | 0x82314140 0x823133b0 |  |
| 0x823113e8 | 0x320 | +0x70 | 0x82314140 0x823133b0 |  |
| 0x82311708 | 0x4bc | +0x70 |  |  |
| 0x82310920 | 0x90 | +0x80 |  |  |
| 0x8235fdf8 | 0x40 | +0x88 |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|

Shared helpers called (not walked; most-used first):

0x822400e0(8) 0x8243f6d0(6) 0x82441b00(5) 0x82441f48(5) 0x8224f358(5) 0x82232ba0(4) 0x82440f20(4) 0x82441518(3) 0x82440ec0(3) 0x82440e68(2) 0x82441b70(2) 0x8245cd58(2) 0x8245cce8(2) 0x82872dfc(2) 0x82872dec(2) 0x825fc6d0(1) 0x82241df0(1) 0x825fc588(1) 0x82240b88(1) 0x82242c88(1) 0x825c08c8(1) 0x82240cb0(1) 0x82243b08(1) 0x8250c098(1) 0x8225cec0(1) 0x823c3150(1) 0x82247f68(1) 0x82247990(1) 0x82599310(1) 0x825c0958(1) 0x82454930(1) 0x8222ada8(1) 0x82247d00(1) 0x825c09a8(1) 0x82230150(1) 0x822328e8(1) 0x82448730(1)

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- = P (the jnt point): Load `0x8230e730` makes only the skeleton, no sprite parts in `+0x108` / `+0xf8`, so the rect stays 0 (CONFIRMED); built AIM-4 (`enemy_aim_box_test`); **but** Godot's `aim_point()` returns `position + jp.position` = the anchor ground contact, while P is the skeleton origin `position + jp.anchor_off` (found 2026-12-04, section Terrain; fix BT-6f item 5). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

Read against the original side by side 2026-12-27 (M8/06): all state functions `0x82310ae0..0x82312fe8` and the pick `0x823133b0` in the raw code: same as ours.
