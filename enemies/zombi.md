# Zombie (`zombi`)

Chapter 1 enemy, built in M1 before the per-enemy docs existed; its notes were in [ENEMY_AI.md](../ENEMY_AI.md) "Zombie". This doc is the checklist audit (2026-11-02): the exe was re-read and the existing Godot code (`godot/enemies/zombie/`) checked against it. Source: patched `default.xex` 0.0.2.4 decompile (`re/xe_decompiled.c`: ctor `0x8236e5f0`, Init `0x8236e790`, Think `0x8236e9e0`, OnDeath `0x8236f458`, reset `0x8236ff88`, boxes `0x823700f0`), constants from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; states 0..6)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; one body part, pivot (0, 0))
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **no shots** (contact only)
- [x] 7. Effects (2026-11-15, Opus): the death parts are now the exe's (the 2026-11-02 build was a generic guessed scatter: random angle -150..-30 deg, 60..140 px/s, gravity 600, 1 s fade, random part flips); see "Hit and death". `0x8222ada8` / `0x8236e4f8` = the rotation of the hit direction (no start offset); every part frees itself (`zombi_exe_test`, render looked at)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02; OnDeath parts and Think state 5 re-read and rebuilt 2026-11-15, see "Hit and death")
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (all anims, both facings, death + 5 s) + effects-free-themselves test (2026-11-02; `zombi_render.gd` ran clean, `zombi_exe_test`; the visual look is deferred — this session's model cannot view images)
- [x] 12. Tests pass (2026-11-02; `zombi_exe_test`, `zombie_test`, `zombie_wall_test`, enemy_flip, enemy_first_frame_place, all_enemy_sprites, chapter2_spawn_drop)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-2 built 2026-12-04 (Init `0x8236e790` probes on `exe_terrain`); PH-3b built 2026-12-04: the vt+0xa4 `0x823700a0` p_com00 puff (godot `20191e3`)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED items and what we ship: (1) `+0x115` / `+0x114` / `+0x124` (sink conditions; settled 2026-12-26): `exe_terrain.wall_hit` / `edge` / `slope` (`enemy_zombie.gd` S_WALK); (2) the zone walk rect `+0xf388..+0xf390` / flag `+0xf384` (`has_zone`, `zone_rect`, margin 16, the VMX compare not decoded; `ZONE_MARGIN`); (3) the hit contact point weights: Godot uses the midpoint of attacker and hurt-box centres (`receive_hit`); (4) the part-contact puff position = the part sprite position (`_on_part_contact`); (5) the rise-voice still-playing test (`+0xf3bc`) not tracked (`_on_death`: plain 50 %); (6) the random 2 x 2 start offset `0x8222ada8` -> `0x8236e4f8` of each death part not built (parts start at the art centre, shared with the Skeleton). No INFERRED value.
  - [x] b. Cross-checked against the PS3 class `Zombi` (vtable map): **agrees; no fix**. Own overrides vs Xenon vtable `0x821e55f0` (read from `default.pe`; Xenon N = PS3 N+1; seven slots): 3 `Initialize` = +0x08 Load `0x8236e758`; 27 `PostInitLoading` = +0x68 Init `0x8236e790` (PS3 572 B vs 0x24c = 588); 29 `UpdateParallel` = +0x70 Think `0x8236e9e0` (2656 vs 0xa74 = 2676); 31 `OnRebirth` = +0x78 Reset `0x8236ff88` (292 vs 0x118 = 280); 35 `OnDead` = +0x88 `0x8236f458` (3148 vs 0xb2c = 2860; size gap not examined); 40 `SetHitRect` = +0x9c boxes `0x823700f0` (968 vs 0x3a0 = 928); 42 `OnTexHitMap(Enemy::DivTex*, uint)` = +0xa4 part-contact hook `0x823700a0` (96 vs ~80). Private `createDeadFire(Point2 const&, uint)` (476 B) = the spawner `0x82370490` (point + part index) = the p_com00 contact puff, which `FxSprite.contact_puff` (`fx_sprite.gd:64`) already builds additive (anim 8, palette row 5, layer 5, 0.417 s) as read from the Xenon effect `0x82233840`; the puff is a different ctor from `0x8222d4d0`, so the PS3-ent-1 additive finding is already satisfied here. No `OnDamage` override on PS3 or Xenon (+0x84 = base stub, no flinch). States are inlined in `UpdateParallel` (no per-state methods). No shot / child class on PS3 (`Zombi` has no `CShot_*`; `CreateObj` 152 B was not examined, the Xenon class has no child object either), so **rule 9 stays: nothing to break** (contact only; the +0x84 slot is the stub). Godot `enemy_zombie.gd` read against the doc: states 4 / 0 / 1 / 2 / 3 / 5, rise voice 50 %, speed 30 (Hard 45, anim x 1.5), sink conditions, death parts (two modes by the contact point, fade steps, part 3 wait `die_wait` 1.0), part hook (parts 3 / 5 / 6 do nothing, others vanish at first contact): matches the doc's Xenon reading.
  - [x] c. More from the demo: names only (`OnTexHitMap` = the part-contact hook slot +0xa4, `createDeadFire` = `0x82370490`, `OnRebirth` = Reset). No data / shader to read.
  - [x] d. INFERRED items the demo cannot settle: items 1-6 of (a) are host / base-collision code or VMX lanes (the zone rect compare, the contact-point weights, `+0x115`'s writer `0x82243ea8`), and the PS3 symbols give no field layout; `createDeadFire` only confirms the puff's name and its (point, part index) arguments. Nothing newly CONFIRMED.

Result: **12/13 (2026-11-15)**; was 11 ticked + 1 partial (step 7). Open line: ENEMY_ROUTINES.md (shared death-scatter matrix). Not seen in play by V since the audit.

## Class (CONFIRMED)
- EnemyParam row 0: HP **8**, ATK 8 (`o0e`), name CONFIRMED ("Zombie", "An animated corpse."). `p_zombi.opd`: 16 frames, 3 anims: **0 `deru`** (rise, frames 0..7), **1 `aruki`** (walk, 8..15), **2 `kaeru`** (sink, 7..0 reversed). Frame pivot (0, 0) on every frame: the object point is the feet; the body box (one per frame) grows as it rises (11 x 11 at frame 4 -> 11 x 40 at frame 8..15), at x -6..-8, y -11..-42. The art faces LEFT, flip 2 = faces right, mirror axis x = 0.
- Fields: state `+0xf3a4`, wait `+0xf3a8`, counter `+0xf3ac`, facing `+0xf3b4`, walk timer `+0xf3b0`, rise room `+0xe4` (byte), zone flag `+0xf384` + rect `+0xf388..+0xf390`, blocked flag `+0x115`, sink flags `+0x114` / `+0x124`.

## Spawn (step 2)
- No set.dat param override (a zone enemy, no vt+0x4c). **Init `0x8236e790`**: clears the body / part sprites, the first-frame drop `0x82243b08(this, 8)` (the body box bottom -> the generic drop), state 4 (hidden), wait = **rand(1, 20) x 0.1 s** (0.1..2.0 s). Stages: zones in 00_00 / 00_09 (`StageObjects.CLASSES`, `_place_in_zone` drops it to the floor, `ground_follow` = true).
- Facing: picked in the rise state toward the target (not from set.dat). Sound group: generic (`0x82240b88`).

## State machine (step 3)
- **Think `0x8236e9e0`** (states 0..6):
  - **4 hidden**: counter `+0xf3ac` += dt; at the wait `+0xf3a8` -> HP = max (`+0x98` = `+0x9c`), visible, state 0.
  - **0 rise**: remember the room at (x, y - 16) (`0x823c3150`) in `+0xe4`; anim 0 `deru` (once); face the target player (`+0xf3b4` = ±1); **SE `SE_EN_ZOMBI_COME`** and, at 50 % (`rand(0, 10) < 5`), voice **`VX_ZONBIE_COME`**; state 1.
  - **1 rising**: when the anim ends -> anim 1 `aruki` (loop), **vx = 30 x facing** (`0x821bfa84`); **Hard (save `0xfc4`): vx = 45 (`0x821d8028`) and anim speed x 1.5** (`vt+0xec(1.5)`); walk timer 0; state 2.
  - **Part speed persists (2026-12-11, ENEMY_AI.md "Part anim speed")**: Think writes `vt+0xec(1.5)` only here (`0x8236e9e0`); the sink anim 2 and the next rise anim 0 start without a write, so on Hard they run at 1.5 too (first rise after spawn at 1.0). Built: `EnemyBase.play` keeps the speed; test `part_speed_test.gd`.
  - **2 walk** (straight, never turns): `+0xf3b0` += dt; sinks (state 3, anim 2 `kaeru`, vel 0) when any of: walked > **10 s** (`0x82103b00`); the room at its position differs from the rise room; a flag of the base collision `0x82243ea8` is set (CONFIRMED and built 2026-12-26, test `zombie_sink_test`; the older text said "no writer"): `+0x114` = ground only under a side foot, `+0x124` = a slope under the foot or within 16 px ahead, `+0x115` = the step in x was cut; outside the zone rect when `+0xf384` is set (spawned by a zone): he stays while x0 < x < x1 and y0 - 16 < y < y1 + 16 (`0x8224fb40`, strict; the margin is in y, not x); no floor on the 16 px below the point P + f x (16, 16) (`0x8224e7c0`): the exe adds f x 16 to both axes (listing `0x8236ef2c..0x8236ef98`), so walking right it looks 16..32 px under the feet (on a one-tile platform he sinks at once), walking left from 16 px above down to the feet row.
  - **3 sink**: anim 2 `kaeru`; when it ends -> hide, move back to the spawn `+0x50`, wait = **rand(1, 10) x 0.1 s**, state 4.
  - **5 death** / **6 done**: see Hit and death.
- Godot: `_think`, `_init_state`, `_on_death`, `_reset` (the S_* constants). Test `zombi_exe_test`.

## Draw and boxes (steps 4, 5)
- Base draw (single body sprite). Boxes `0x823700f0`: states 2 / 3 -> the base `0x82245af8` rule (one box = hurt AND contact); every other state -> the current frame's box registered as one `0x40000008` region (`0x821e10c0`). The walk frames have one box (~11 x 40 at x -7, y -40): hurt + contact, power = ATK (8). Built 2026-12-25 (BOX-1): a rising Zombie can be hit and does no harm (before, touching him hurt from his first frame).

## Shots (step 6, rule 9)
- **No child objects / shots**: the zombie damages only on contact (the OPD attack box). Rule 9: nothing to break. (The class's only child-object row in the routines table is the shared `0x821e10c0` box region.)

## Effects (step 7)
- Death: no particles, only the body-part scatter — the shared `0x82247d00` flings each of frame 16 `sini`'s 7 parts at a random angle / speed (50 % mirrored) with the base gravity and per-part fade (Godot `EnemyBase.scatter`). Open: the exe adds a random 2 x 2 matrix `0x8222ada8` -> `0x8236e4f8` to each part's start position; Godot starts the parts at the art centre (shared with the Skeleton, ENEMY_ROUTINES.md).

- **Part-contact puff** (hook vt+0xa4 `0x823700a0` -> spawner `0x82370490`, listing read 2026-12-04, CONFIRMED): parts 3 / 5 / 6 do nothing; any other part, only while its contact count (slot `+0x30`) < 2: slot alpha `+0x34` = 0, `+0xf3c0 + 4 x index` = 0, then one effect `0x82233840` (0x8c B, vtable `0x821e08c8`, sprite `0x821e0b7c` = p_com00):
  - depth = index x 0.01 (`0x821c8af0`) + `[0x82921440]` (ctor f1 -> effect `+0x4`, sprite `+0x60`);
  - vt+0x38(5) `0x822337c0` = **render layer 5** (effect `+0x30`, sprite `+0x78`);
  - `+0x58` = 5 (u16, mirrored to sprite `+0x54`) = **palette row 5** of p_com00 (the same field as DRA3's circle "kind", FACTS "Sprite palette row");
  - `+0x66` = 8 = **anim 8 `ani_fire08`** (frames 73, 75 x 4 ticks, 77..85 x 2 ticks = 26 ticks, length `0x823d3460` = 25 ticks = 0.417 s); play mode `+0x60` = 1 (advance, class ctor), keep flag `+0x68` = 1 (not removed when the anim ends);
  - `+0x5b` = 1 -> sprite `+0x8c` = 1 = **additive** blend;
  - colour `+0x54` = 0xffffffff (white, alpha 255);
  - `0x822338e0(0.1, mode 1, delay 1)`: life `+0x80` = 0.1, elapsed `+0x84` = 0, alpha factor `+0x6c` = 1, delay flag `+0x6a` = 1. The update `0x822339d8` holds the fade while `+0x6a` is set and clears it once anim length (`0x823d3460`) - anim time (sprite `+0x68`) < 0.1 (mode 1 branch); then elapsed += dt, alpha = (0.1 - elapsed) / 0.1, removed at elapsed >= 0.1. So: **full alpha for 0.317 s, linear fade over the last 0.1 s, gone at 0.417 s**;
  - vt+0x28(1.0) `0x82233720` = scale (1, 1); vt+0x18 = position = the contact slot point (`slot + 0x18`); no velocity; registered (`0x822328e8`), deleted at once when the register is full (handle -1).
  - Godot: built 2026-12-04 (PH-3b, `FxSprite.contact_puff`, godot `20191e3`; the slot point = the part sprite position, INFERRED).

## Hit and death (step 8)
- vt+0x84 not overridden (no flinch). **OnDeath `0x8236f458`** (decompile + listing, 2026-11-15): state 5, base OnDeath / rewards `0x82247990`, vel 0, `+0x120` = 0, body part hidden, frame part 16 "sini" (7 parts) shown; `+0xf354` = 400 (part gravity), `+0x24c` = 1, `+0xf410` = 1.0; **SE `SE_EN_ZOMBI_OUT`**; voice **`VX_ZONBIE_OUT`** when rand(0, 10) > 4 (50 %) unless the rise voice handle `+0xf3bc` still plays (Godot: the 50 % only). Every part: alpha 255, registered by `0x82247d00` with restitution **0.1** and the body's flip. Inputs from the hit routine `0x82246df0`: `+0x1b4` = unit hit direction u, `+0x1cc` = the attack's knock speed, **`+0x1bc / +0x1c0` = the hit contact point** (`0x823c70a8`). **Mode: LOW when position.y - 20 < contact y** (4-lane compare with `0x821f8b00` = -20), else HIGH. Velocity v(lo) = u turned by frand(0.26, 0.52) x k (negated when u.x > 0, k 0.5 when u.y > 0) times `+0x1cc` x frand(lo, 1.2); with `+0x1cc` == 0: turn frand(0.26, 0.52) / frand(-0.52, 0.26) (u.x > 0, no k), speed frand(25, 50). Flung spin = frand(0.314, 4 pi), negative (exe) when v.x > 0; flung fade step rand(2, 5) = 2..4. **LOW**: parts 0, 1, 2, 4 flung with v(0.5); parts 3, 5, 6 spin +-pi (sign rand(0, 10) < 5 -> -), no velocity, integrator delay `+0x298` = 1.0 s, fade step 2. **HIGH**: parts 3, 5, 6 (and the others when u.y < 0) flung with v(0.8); parts 0, 1, 2, 4 with u.y >= 0 spin +-frand(pi / 2, 3 pi / 2), no velocity (they fall in place), fade step 2. **Think state 5** (`0x8236e9e0`): the part integrator (`0x82247fd0`, gravity 400, bounce 0.1) moves the parts; part 3 waits while `+0xf410` runs down (decremented only on part 3's own turn, so 1.0 s), parts 5 / 6 and the others fade at once: alpha -= step per update; an update where no part faded -> state 6 (removed). Godot: `receive_hit` (inputs; contact point = the midpoint of the attacker and hurt-box centres, the exe weights it by the two regions' half diagonals), `_on_death`, `_fling_v`, `_integrate_parts`, `_dying`.

## Sounds (step 9)
- `SE_EN_ZOMBI_COME` (rise), `VX_ZONBIE_COME` (rise, 50 %), `SE_EN_ZOMBI_OUT` (death), `VX_ZONBIE_OUT` (death). No walk sounds.

## Routines (checked 2026-11-02)
Status of every row (the generated lists keep their addresses): **FAITHFUL** (read, built, tested): dtor `0x8236e6b0`, Load `0x8236e758` (frame 16 part), Init `0x8236e790`, Think `0x8236e9e0` (states 0..6), OnDeath `0x8236f458`, reset `0x8236ff88`, boxes `0x823700f0`, slot a4 `0x823700a0`. **Read 2026-11-15**: OnDeath parts (two modes by the contact point), Think state 5 fade, the hit inputs `+0x1b4` / `+0x1cc` / `+0x1bc` (`HitCheck.mark_attack`); `0x8222ada8` / `0x8236e4f8` = the hit direction's turn. **Open**: `+0x115` = "wall" (no writer of `+0x114` / `+0x124` found); the contact point weights (Godot midpoint); the rise-voice still-playing test.

Generated by `tools/enemy_routines.mjs zombi`: class `zombi`, factory 0x8236e708, ctor 0x8236e5f0, vtable 0x821e55f0 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8236e6b0 | 0x58 |  | |
| +0x8 | Load (sprites, sound groups) | 0x8236e758 | 0x38 |  | |
| +0x68 | Init | 0x8236e790 | 0x24c |  | |
| +0x70 | Think | 0x8236e9e0 | 0xa74 |  | |
| +0x78 | Reset / respawn | 0x8236ff88 | 0x118 |  | |
| +0x88 | OnDeath | 0x8236f458 | 0xb2c |  | |
| +0x9c | Register boxes | 0x823700f0 | 0x3a0 |  | |
| +0xa4 | part-contact hook | 0x823700a0 | ~0x50 |  | built 2026-12-04 (PH-3, `EnemyZombie._on_part_contact`): parts other than 3 / 5 / 6 vanish at their first contact; the additive p_com00 puff (anim 8, palette row 5, layer 5, 0.417 s, read 2026-12-04, Effects) built 2026-12-04 (PH-3b, `FxSprite.contact_puff`) |

Class-private functions reached from the slots (8; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8236e6b0 | 0x58 | +0x0 |  |  |
| 0x8236e758 | 0x38 | +0x8 |  |  |
| 0x8236e790 | 0x24c | +0x68 |  |  |
| 0x8236e9e0 | 0xa74 | +0x70 |  |  |
| 0x8236f458 | 0xb2c | +0x88 |  |  |
| 0x8236ff88 | 0x118 | +0x78 |  |  |
| 0x823700a0 | ~0x50 | +0xa4 |  | built 2026-12-04 (part-contact hook, PH-3; puff built 2026-12-04, PH-3b) |
| 0x823700f0 | 0x3a0 | +0x9c |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x823700f0 |  | |

Shared helpers called (not walked; most-used first):

0x825c08c8(3) 0x8224ecc8(2) 0x82247f68(2) 0x823c3150(2) 0x82454930(2) 0x825993b0(2) 0x82241df0(1) 0x825fc588(1) 0x82240b88(1) 0x82242c88(1) 0x82243b08(1) 0x82242798(1) 0x82242a88(1) 0x822400e0(1) 0x8225cec0(1) 0x8224fb40(1) 0x8224e7c0(1) 0x82223348(1) 0x82247990(1) 0x825c0958(1) 0x8222ada8(1) 0x8236e4f8(1) 0x82247d00(1) 0x82591bf0(1) 0x823d4098(1) 0x823c4c40(1) 0x82245af8(1)
