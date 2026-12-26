# Skeleton (`ya_skl`)

Chapter 1 enemy. Source: patched `default.xex` 0.0.2.4, decompile + listings (checklist run 2026-11-02, Sonnet; constants read from `_scratch/rebuild/default.pe`). Tags as in ENEMY_AI.md; this doc replaces the old "Skeleton" section there (kept as a pointer); the bone shot keeps its section "Bone shot" in ENEMY_AI.md (re-checked below). Godot: `godot/enemies/skeleton/enemy_skeleton.gd`, `enemy_bone.gd`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (no param; Load sets `+0x11d` -> generic first-frame drop from the pivot (EXE_DROP `ya_skl`, ray from 19 px above the feet); position = frame pivot (69, 77), feet 19 px lower; throw distance 96 + frand(-16, 16))
- [x] 3. State machine: every state, timings, speeds, triggers, picks (wake / give-up on the 2D distance, throw only nearer than T - 2 or after 2 s (was: farther), stop 2 s with the velocity kept, retreat window after every throw, bone from part 0 + (0, -22), fall pose, hit-while-idle)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (pivot (69, 77) of every body frame, mirrored about it (was the body-box centre, 1 px off); fall pose = frame 22; death frame 31; z depth not replicated)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (base `0x82245af8`: one box per body frame = body + contact, ATK `+0xa8`; no vt+0x9c override)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (bone: breakable / deflectable CONFIRMED; 2026-11-14 (Opus): slot +0x30 deflect velocity unit(d) x 27 with d = hit direction averaged with the region vector, player-side flags / power x 2 / re-hit 0.25 s / knock 200 and the enemy hits it then makes, the break effect, the quad boxes turned with the sprite (vt+0x78) and the spin unit (rad/s) read and built; only the Survival re-break (play mode 2) waits for Survival)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (death parts via the part integrator; skull burst = p_com00 `0x8222d4d0` type 0 (`ani_fire00`) at the skull; both free themselves, `skeleton_exe_test`)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (death from the exe: 6 parts, skull = part 4 straight up, restitution 0.5 / 0.75, 1 s delay, fade steps rand(4, 8), burst by the 3rd skull contact + frand(0.1, 0.5) s or the 5 s clock; CORRECTED 2026-11-09: `0x8222ada8` is not a start offset, it builds the 2 x 2 rotation matrix of the turn angle (sincos `0x8222acc0`, the angle is the `k x frand(0.26, 0.52)` pick) that turns the launch direction, already built as `u.rotated(turn)` (read in the Nova Skeleton OnDeath listing `0x822eb8cc`); 2026-11-14 (Opus): the hit inputs are the real ones (`+0x1b4` = unit(region vector) or unit(victim centre - attacker centre), `+0x1cc` = the attack's knock speed, via `HitCheck.mark_attack`), the `+0x1cc` == 0 branch (frand(25, 50), turn frand(-0.52, 0.26) when x > 0) built, skull spin sign fixed)
- [x] 9. Sounds: every SE / voice id and its trigger
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (`skeleton_render.gd`, `skeleton_exe_test`)
- [x] 12. Tests pass (`skeleton_exe_test`, `bone_test`, shared enemy tests)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-2 + PH hook, built 2026-12-04: Init `0x8236ce48` probes (`0x82243b08(0)`) on `EnemyBase.exe_terrain`, `+0x11d` = 1 at load; vt+0xa4 `0x8236d9a0` (skull contact) built; `enemy_bt2_terrain_test`
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/c/d done 2026-12-11, Sonnet; b built 2026-12-11: PS3-ya_skl-1 / PS3-ya_skl-2, see "PS3 audit fix list")
  - [x] a. INFERRED / INFERRED items and what we ship: (1) draw depth `id x 0.001` not replicated (Godot tree order); (2) the Survival re-break of a player-side bone (play mode 2) not built, `EnemyBone.survival` = false; (3) not seen in play by V (apart from his 2026-10-18 skull observation: two bounces then the burst, which the shipped contact count reproduces); Everything else is exe-read (steps 2..13 CONFIRMED); no INFERRED value is left in the doc body except the two above.
  - [x] b. Cross-checked against the PS3 classes `Skelton` and `SkeltonBone` (vtable map + ELF): **2 mismatches, fixes `PS3-ya_skl-1` / `-2`** (both p_com00 bursts are additive). `Skelton` own overrides vs Xenon vtable `0x821e54f8` (Xenon N = PS3 N+1): 3 `Initialize` = +0x08 Load `0x8236cdb8` (172 B vs 140); 10 `Draw` = +0x24 `0x82316718`; 27 `PostInitLoading` = +0x68 Init `0x8236ce48` (588 vs 484); 28 `Update(float)` = +0x6c bone spawner `0x8236d030` (568 vs 584); 29 `UpdateParallel` = +0x70 Think `0x8236d278` (2560 vs 1828); 34 `OnDamage` = +0x84 `0x8236da48` (36 vs 52); 35 `OnDead` = +0x88 `0x8236da80` (2804 vs 1728); 42 `OnTexHitMap(Enemy::DivTex*, uint)` = +0xa4 part-bounce callback `0x8236d9a0` (196 vs 168). Private: `thinkUpdate(float)` (1388 B) = the walk `0x8236e140` (952), `setAttackPosition` (88) = the bone origin, `CreateObj`. `SkeltonBone` vs Xenon vtable `0x821ea5f0` (shot slots N+1): 5 `PreUpdate` = +0x10 `0x8249dfb8`; 27 `UpdateParallel` = +0x68 spin / gravity `0x8249dfd0`; 28 `OnHitObject(uchar)` = +0x6c bounce `0x8249e228`; 13 `OnHitCallback` (1620 B) = +0x30 hit by a player `0x8249e568`; 31 `SetAttackCollision` (3964) = +0x78 quad boxes `0x8249ea50`; 32 `OnHitShild` = +0x7c `0x8249f028`. No `OnDamage` on the bone (Xenon +0x84 is the stub `0x825f4170`), so the only player-hit path is `OnHitCallback` = +0x30: **rule 9 stays YES** (breakable / deflectable), agrees with `EnemyBone.struck`. Godot read: the skull burst (`enemy_skeleton.gd:302`) and the bone break (`enemy_bone.gd:145`) draw the `0x8222d4d0` effect with `FxSprite.spawn` = normal blend: **mismatch**; death parts, 5 s clock, 3rd-contact burst, throw anim wait (`enemy_skeleton.gd:179`, `play(1, false)` entered from the walk, A_SKEL_1 non-looping: ok) as the doc. Not checked: the PS3 bodies (sizes and names only).
  - [x] c. more from the demo: `OnTexHitMap(Enemy::DivTex*, ...)` names the part-bounce callback (parts bounce against the texture hit map: terrain via `StageHit`), `thinkUpdate` / `setAttackPosition` / `OnHitShild`, and the confirmation that the bone has no damaged-slot reaction. No shader / data.
  - [x] d. INFERRED items the demo cannot settle: the draw depth (host value) and the Survival re-break (a play-mode test; PS3 demo has no Survival path we can map). Nothing newly CONFIRMED; no FACTS.md change.

## Class and data (CONFIRMED)
- Factory `0x8236cd68`, ctor `0x8236cbc0`, vtable `0x821e54f8` (44 slots). Slots: +0x08 Load `0x8236cdb8`, +0x24 shared draw, +0x68 Init `0x8236ce48`, +0x6c bone `0x8236d030`, +0x70 Think `0x8236d278`, +0x84 damaged `0x8236da48`, +0x88 OnDeath `0x8236da80`, +0xa4 part-bounce callback `0x8236d9a0`; private walk `0x8236e140`, matrix helper `0x8236e4f8`. No +0x4c slot (set.dat param unused).
- EnemyParam row 2: HP 12, ATK 10, DEF 0, EXP 100, item none (rate 50), rare none (rate 20), soul 1674 (rate 25), resists [0, -50, 25, -25, 50, 0, -25, 50, 0, 0, 0].
- OPD `p_ya_skl.opd`: 32 frames. Frames 0..13, 21, 22, 23..29, 31: pivot (69, 77); body box (64, 59, 8, 37) (frames 23..28: (64, 62, 8, 34)), so the box ends at canvas y 96 = **19 px below the pivot (the exe position `+0x58`)**. Anims: `A_SKEL_0` walk (6 steps, 29 ticks), `A_SKEL_1` throw (11 steps, 79 ticks), `A_SKEL_2` idle, `A_SKEL_3`, `A_SKEL_4` (frames 23..28, unused by the Think), `throw`. Frame 22 = the fall pose (frame part 0x16), frame 31 `skl_dead` = the 6 death parts (frame part 0x1f).
- Fields: state `+0xf3a4`, away timer `+0xf3a8` / length `+0xf3ac`, walk time `+0xf3b0`, throw distance `+0xf3b4`, away flag `+0xf3b8`, bone thrown `+0xf3b9`, halted `+0xf3ba`, stop flag `+0xf40d` / timer `+0xf410`, skull flag `+0xf414` / delay `+0xf418`, death clock `+0xf41c`, part fade steps `+0xf3e8 + 4 i`, death delay `+0xf400`, gravity `+0xf354` = 400.

## Spawn (Load `0x8236cdb8`, Init `0x8236ce48`)
- Load: base load, `+0x11d = 1` (the generic first-frame drop), frame parts 0x1f (death) and 0x16 (fall) created; throw distance `+0xf3b4 = 96 + frand(-16, 16)`.
- Init: frame parts hidden, `0x82243b08(this, 0)` (floor probe at body box 0 bottom - 1), body anim 2 (idle), mirrored by the facing (`vt+0x70(2)` when `+0x78` > 0).
- **Drop**: the set.dat point is the exe position = the pivot; the 100 px ray starts there (19 px above the Godot feet), the probe is 1 px above the feet. A skeleton whose floor is farther than 100 px below falls the rest by the base gravity (state 4; 1 of 11 in stage00_00 at (1223, 1768)). Godot `StageObjects` `EXE_DROP` / `EXE_RAY_DY` `ya_skl`, `position.y += FEET_BELOW`. (Before: a 512 px drop, set.dat y treated as the feet.)

## State machine (Think `0x8236d278`)
- Every update: `+0xf404 += 1.0` (a frame counter nothing in the class reads). Falling: not on the ground (`0x82240348(this, 1, 0)`) in any state but 5 / 6 -> state 4, body hidden, frame part 0x16 shown with the body's flip, base fall gravity (`T += dt; vy += 600 dt + pi T^2`); landing: body shown, anim 2, vel 0, state 0, `+0x120 = 0`, `+0xf3b0 = 0`.
- **0 idle**: 2D distance (`0x824f19d0`) between the target point `+0x60` (body middle) and the position `+0x58` < **160** -> state 1. (Was |dx| < 160.) Hit while idle (vt+0x84 `0x8236da48`): state 1 (it also writes `+0xf410 = 2.0`, overwritten later).
- **1 turn**: state 2, vel = (sign(dx), 0) x 45, anim 0, face along it.
- **2 walk** (`0x8236e140`; skipped while the stop flag `+0xf40d` runs `+0xf410` down from 2.0): `+0xf3b0 += dt`; the away window (flag `+0xf3b8`): `+0xf3a8 += dt`, flag off when `+0xf3a8 > +0xf3ac`; **2D distance > 256: anim 2, state 0, vel 0, `+0xf3b0 = 0`**. Else, with dx = target.x - pos.x and dir = +1:
  - |dx| > 128: dir +1.
  - |dx| <= 64: no window -> window armed (`+0xf3a8 = 0`, `+0xf3ac = frand(2, 3)`), stop flag on (2.0 s), **the velocity of this update stays toward the target (+45) through the stop** (only the walk call is suspended); window running -> dir -1 (retreat).
  - 64 < |dx| <= 128: window running -> dir -1; else **throw when |dx| < T - 2 (T = `+0xf3b4`), or `+0xf3b0` > 2.0 s (hard 1.0)**: face the target, anim 1, `+0xf3b0 = 0`, state 3; otherwise dir +1. (The old text had `>=`: the listing branches to the timer test when |dx| >= T + 2 or T - 2, and throws below.)
  - move: vel = (sign(dx) x dir x 45, 0), face the target (`0x82242a88`, also while retreating).
- **3 throw**: anim tick > 18 (once): `+0xf3ba`, vel 0 (`+0x120 = 0`); tick > 30 (vt+0x6c `0x8236d030`, once): bone. Anim end: anim 0, flags cleared, **away window armed with `frand(0.5, 1.5)` s** (`+0xf3a8 = 0`), throw distance `96 + frand(-32, 32)`, state 2. (The old port kept walking toward the player under a 0.5..1.5 s "cooldown"; the exe backs away for that long.)
- **Bone** (`0x8236d030`, state 3, tick > 30, flag `+0xf3b9`): created from the pool (0x194 bytes, `0x8249dc40(owner id, flip, 0)`), velocity `((|target.x - pos.x| - 20) x f, -179.6)` with f = +1 when the body sprite is mirrored (facing right) else -1; gravity flag `+0x106 = 1`; spawn flags `+0xb0 = 0x40000009`, then load `0x8249dd88` replaces them with soul 23 plus the target bit and clears strong (0x4000004a, Godot 0x40000049); position = part 0 + **(0, -22)** (`0x821f92f0`; the x offset `0x821f8ad0` is 0) = 41 px above the feet. (INFERRED (8, -44) before.)
- **5 death / 6 gone**: below.
- Godot: `_think`, `_walk`, `_throw`, `_throw_bone`, `_on_hit_alive`.

## Draw (step 4)
Pivot (69, 77) is the position (all body frames; frame 30 (67, 80) and frames 14..20 unused by the anims). Godot: `origin_shift = (-69, -96)` (feet-based), `_pivot_x() = 0` (mirror about the pivot; was the body box centre = 1 px left). The fall pose is frame 22 (shown as OPD frame `f022` while state 4). Not replicated: draw depth `id x 0.001`.

## Boxes (step 5)
No vt+0x9c override: base `0x82245af8`, one OPD box per frame -> body + contact (flags `0x40000009`), power ATK. Hurt boxes follow the visible list (fall frame 22 has the same box). The dying body registers nothing (state 5: only frame part 31, no boxes).

## Shots (step 6): bone
Class `0x8249dc40`, vtable `0x821ea5f0`; slots +0x08 init `0x8249dd88`, +0x30 hit by a player `0x8249e568`, +0x68 gravity `0x8249dfd0`, +0x6c bounce `0x8249e228`, +0x78 draw `0x8249ea50`, +0x7c `0x8249f028`; boxes: regions `0x821e10ac` / `0x821e1948` (host). Values (ENEMY_AI.md "Bone shot", audit S7..S10, listing re-checked 2026-11-02 for the launch): gravity `vy += (9.8 + 10) T`, bounce 0.3 / 0.33 per count (count >= 3: both axes x 0.33 / count, vx keeps its wall sign; ends when either axis <= 1e-5; corrected 2026-11-22, ENEMY_AI.md "Bounce", fix AL-P3-3), harmless after the first bounce, fade 2 per frame, life 10 s. **Breakable: YES** (rule 9). Godot `EnemyBone.struck`, `shapes`, `_hit_enemies`.
- **Hit by a player** (vt+0x30 `0x8249e568`, read 2026-11-14 from the decompile + listing): runs when the bone's own region has flag bit 3 and the attacking region has an attack type (flags & 7), so every player weapon, spell and shot region; anything else goes to the base `0x82484918`. `+0xb8` = the attacking region's `+0x20` vector; d = unit(bone region centre - attacker region centre) (`0x823c7010`); when that vector is not (0, 0), d = (d + vector) x 0.5 (`0x821f88c0` = 0.5 splat); stored at `+0xb8`.
  - Enemy-side bone (flags bit 30): **vy (`+0x48`) <= 16** (`0x821bdd38`; rising or at the top) -> **deflected**: `+0x08` = 8, `+0x18` = 200 (the knock speed its own hits give), velocity `+0x44` = normalize(d) x **400** (`0x821f8ea0`, corrected 2026-12-26: the decompile text had named the neighbour constant, GHIDRA.md), flags `(f | 0x80420000) ^ 0x40000008` (= 0x80420042, Godot 0x80420042, a player-side region retaining blunt), `+0xa4` = the attacker's owner (the attacker entity itself when its flags bit 1, its `+0xa4` when bit 5 or 3), `+0x184` = 1, power `+0x110` x **2** (`0x821d8f38`), re-hit `+0x114` = **0.25 s** (`0x82103a2c`). Nothing else changes: gravity, bounce, fade and the harmless-after-the-first-bounce rule go on, so it hits enemies (power 2 x the skeleton ATK, knock speed 200, region vector = its velocity) until it bounces. With a swing (region vector (+-1, 0)) from the bone's side d is the mean of the two unit vectors (a swing away from the bone cancels it to 0: the bone then just drops).
  - Faster falling -> **breaks**: effect object `0x8222d4d0(1.0, type 0)` (p_com00 `ani_fire00`) at the bone position `+0x2c`, then `+0x17c` = `+0xc0` = 0, hidden (`+0x15` = 0, vt+0x44(0)), state `+0x18c` = 2 (removed).
  - Player-side bone (flags bit 31): breaks the same way only when the play mode (`[0x82223348()] + 0xfb8`) is 2 = Survival (PvP); otherwise nothing. Godot: `EnemyBone.survival` (Survival mode is not built yet, so false).
- **Boxes** (vt+0x78 `0x8249ea50`): for every OPD box of the part's current frame, its four corners (x0, y0) (x1, y0) (x1, y1) (x0, y1) turned by the part's drawn angle (part vt+0x68, negated into the matrix: the boxes turn with the sprite) about the part position, registered as a **quad region** (class `0x821e1948`, type 3, test `0x823c4410`) with flags `+0xb0`, power `+0x110`, re-hit `+0x114`, region vector = the velocity `+0x44`. Godot: `shapes()` (`HitQuad`), `hit_rects()` (enemy side only), `rect()` = their bounds.
- **Spin** (vt+0x68 `0x8249dfd0`): `+0x170` = frand(3, 12) (`0x821be748`, `0x821bf80c`), negated when the facing flag `+0x164` == 2 (the part is mirrored = thrown right); each update `+0x16c += spin x dt` and the angle goes to the part (vt+0x64): **rad/s** (the part angle is in radians; exe angle = -Godot rotation, so the Godot spin is positive (clockwise) for a right throw). Life `+0x168` > 10 s -> state 2; after a bounce the alpha `+0x180` drops 2 per update. CONFIRMED.

## Effects / death (steps 7, 8)
- OnDeath `0x8236da80`: base `0x82247990` (rewards), body list hidden, frame part 0 (frame 31, 6 parts) shown, `+0x15 = 1`, `vt+0x44(1)`, `+0xf3c0` = the flip, gravity `+0xf354 = 400`, state 5, SE `SE_EN_SKEL_SMALL_OUT` (name `0x821e3bb8`). Every part is registered with `0x82247d00(spin, restitution, this, i, flip, vel, ..., list 0)`: alpha 255, fade step `+0xf3e8 + 4 i = rand(4, 8)`.
  - parts 0..3 and 5: spin +-frand(0.314, 6.283) (negative when the hit direction x > 0), restitution **0.5**, velocity = the hit direction `+0x1b4` turned by frand(0.26, 0.52) (negative when x > 0, x 0.5 when y > 0) times `+0x1cc` x frand(0.5, 1.2) (no hit value: frand(25, 50)).
  - **part 4 = the skull**: velocity (0, frand(-300, -240)) (straight up), spin as above, restitution **0.75**.
  - delay `+0xf400 = 1.0` s.
- State 5: `+0xf41c += dt`; past **5 s** the skull flag is armed with delay 0. While the delay runs the update returns at part 0 (so even the skull is not looked at). Afterwards each part 0..3, 5 loses its fade step per update (alpha byte, `0x82247f68`); at part 4 an armed skull counts its delay down and at < 0: skull alpha 0, effect object `0x8222d4d0` type 0 (p_com00 `ani_fire00`) at the skull part's position (`+0x368`), SE `SE_EN_ZAKO_OUT_SMALL` (name `0x821e54c8`) at the body, delay = 1.0, state 6. State 6: `+0x15 = 0`, `vt+0x44(0)` (removed).
- **Skull contacts** (callback vt+0xa4 `0x8236d9a0`, part index 4, after the contact count `+0x290` was incremented by the integrator): count > 2 and not armed -> armed, delay = frand(0.1, 0.5); else not armed -> `SE_EN_SOCCERBOY_BOUND` (name `0x821e54e0`) at the body. So two bounce sounds, the third contact arms the burst (V saw two bounces then the burst, 2026-10-18; the old Godot values were INFERRED stand-ins).
- Part integrator `0x82247fd0` (docs/enemies/boosk.md): pos += v dt; a part inside terrain is pushed out along one axis, that component reflected, v and spin x restitution (v = 0 when restitution |v| < 1), else v.y += 400 dt; angle += spin dt. Godot `_integrate` (shared shape with Spittle Bone; terrain probes `StageHit`).
- **Hit inputs** (2026-11-14): `+0x1b4` / `+0x1cc` are written per hit by the enemy hit routine `0x82246df0` (FACTS "Hit region knock vector"): `+0x1b4` = unit(the attacking region's `+0x20` vector) or, when that is (0, 0), unit(victim region centre - attacker region centre) (`0x823c7010`); `+0x1cc` = the attacking object's `+0x18` (knock speed: weapon record `+0x0c`, skill / subweapon |o08|), floor 0. Godot: `hit_from` / `hit_knock` / `hit_vec` (`HitCheck.mark_attack`), read in `receive_hit`; a hit with no attacker record uses the target as the attacker and knock 0.
- **Branch on `+0x1cc`** (listing `0x8236dc64..0x8236ddc4`): when `+0x1cc` == 0 the part turn is frand(0.26, 0.52), or **frand(-0.52, 0.26)** when the direction's x > 0 (registers f30 / f27: the exe's own bounds, no y halving), and the speed frand(25, 50) (`0x821bd494`, `0x821c4524`); otherwise as above. `0x8222ada8` is the rotation matrix of the turn (`0x8236e4f8` = matrix x vector), not a start offset: the parts start at their frame positions.
- Spin signs: exe spin negative when the part's x velocity > 0 (skull: when the hit direction's x > 0); exe angle = -Godot rotation, so the Godot spin is positive then (the skull's sign was the other way round before 2026-11-14).

## Sounds (step 9)
| action | cue | call site |
|---|---|---|
| bone thrown | `SE_EN_SKELTON_NAGE` | bone class `0x8249e214` |
| bone / skull bounce | `SE_EN_SOCCERBOY_BOUND` | bone `0x8249e474`; skull contacts 1, 2 (`0x8236da30`) |
| death (body breaks) | `SE_EN_SKEL_SMALL_OUT` | OnDeath `0x8236e12c` |
| skull burst | `SE_EN_ZAKO_OUT_SMALL` | Think `0x8236d654` |
No voice, no footsteps, no wake sound.

## PS3 audit fix list (2026-12-11, Sonnet; for a Sonnet builder; Xenon code is the value source)
**BUILT 2026-12-11 (PS3-ya_skl-1 / PS3-ya_skl-2):** godot `f1d0d39`, test `fx_spark_test` (material / anim table / source scan) + `skeleton_exe_test`.

Both burst objects are the p_com00 effect of ctor `0x8222d4d0` (anim table {0, 1, 2, 3, 4, 5, 10, 11}; `+0x5b` = 1 and the sprite `+0x8c` = 1 = **additive blend**, the field PS3-ent-1 in ent.md read; the `0x8222d5f8` / `0x8222de38` / `0x8222dd18` ctors do not set it). Godot builds both through `FxSprite.spawn` (normal blend). Build both with `FxSprite.spark(parent, 0, at)` (`fx_sprite.gd:68`, added for PS3-ent-1, uncommitted at audit time); no layer call and no velocity in either Xenon site. Test: the spawned burst's material is additive (`skeleton_exe_test`, `bone_test`); look at `skeleton_render.gd` death + 5 s.
- **PS3-ya_skl-1 skull burst**: Xenon Think `0x8236d278` state 5 (`0x8222d4d0(v, mem, type 0)`, then vt+0x18 position = the skull part `+0x368`, then SE `0x821e54c8`). Godot now `enemy_skeleton.gd:302` `FxSprite.spawn(get_parent(), 0, skull position)`.
- **PS3-ya_skl-2 bone break**: Xenon bone hit `0x8249e568` (two call sites, both `0x8222d4d0(1.0, mem, type 0)` + vt+0x18 at the bone `+0x2c`, the fast-fall and the Survival branch). Godot now `enemy_bone.gd:145` `FxSprite.spawn(get_parent(), 0, position)` in `_burst()`.

## Routines (checklist step 1)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe ya_skl --doc docs/ENEMY_AI.md --godot godot/enemies/skeleton` (2026-10-31), all rows read 2026-11-02.

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | `0x8236cd10` | 0x58 | `_exit_tree` (parts) | FAITHFUL |
| +0x8 | Load (parts, throw distance) | `0x8236cdb8` | 0x8c | `_init_state` | FAITHFUL |
| +0x24 | Draw | `0x82316718` -> `0x82241ba0` | jump | shared sprite draw | FAITHFUL (depth not replicated) |
| +0x68 | Init | `0x8236ce48` | 0x1e4 | `_init_state`, `StageObjects` | FAITHFUL |
| +0x6c | Aux update (bone) | `0x8236d030` | 0x248 | `_throw_bone`, `_throw` | FAITHFUL |
| +0x70 | Think | `0x8236d278` | 0x724 | `_think` | FAITHFUL |
| +0x84 | Damaged but alive | `0x8236da48` | ~0x34 | `_on_hit_alive` | FAITHFUL |
| +0x88 | OnDeath | `0x8236da80` | 0x6c0 | `_on_death`, `_fling`, `_dying`, `receive_hit` (hit inputs) | FAITHFUL (2026-11-14) |
| +0xa4 | part bounce callback | `0x8236d9a0` | 0xa8 | `_integrate` | FAITHFUL |
| private | walk | `0x8236e140` | 0x3b8 | `_walk` | FAITHFUL |
| private | 2 x 2 matrix x vector (turns the hit direction) | `0x8236e4f8` | 0xf4 | `Vector2.rotated` in `_fling` | FAITHFUL |

Child objects: the bone (above), the p_com00 burst `0x8222d4d0` (FxSprite), box regions (host).

## Open
- Draw depth `id x 0.001` (not replicated, as every enemy); the Survival re-break of a player-side bone (Survival not built). Not seen in play by V.

Read against the original side by side 2026-12-26 (M8/06): main routine `0x8236d278` and walk helper `0x8236e140`: same as ours.
