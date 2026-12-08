# Peeping Eye (`eye`)

Chapter 1 enemy. Source: patched `default.xex` 0.0.2.4, decompile + listings with the VMX overlay (checklist run 2026-11-02, Sonnet; constants read from `_scratch/rebuild/default.pe`). Tags as in ENEMY_AI.md; this doc replaces the old "Peeping Eye" section there (kept as a pointer). Godot: `godot/enemies/eye/enemy_eye.gd`, test `godot/tests/enemies/eye_test.gd`, render `godot/tests/tools/eye_render.gd`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (param 0 / 1 / other -> 0 / 1 / 2; Load = frame parts 14, 13, 12, 12, 11, 11, 15, 16; Init: probe only when param != 2 -> generic first-frame drop (EXE_DROP `eye` 7); no sound group)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-07: states 0..5 read; wander steering `0x822ce5b0` from the listing, the blink (part play mode), the param-1 wake = floor probe 1 px below (`0x82240348`); state 4 and the dizzy flag have no writer in the class: built, unreachable)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-07: parts and frames from Load; tail chain `0x822cddf8` from the listing (section Draw / tail); tip angle 1.9625 a + 2.29452, counter-clockwise positive on screen (view y-up `0x823d69e0`, roll matrix `0x8228e158`): Godot rotation = -angle; per-instance depth only orders eyes among themselves)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power, sensor rects (2026-11-07: vt+0x9c `0x822cf418` registers ONE box, body part 0 point +-5, flags 0x40000009, power ATK, while `+0xf431` is clear; `0x82271ed0` is the part placement, so the tail has no box (the old 6 x 6 joint boxes are gone))
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): none (no shot, no object except the death effects)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (death burst per update: p_com00 anim 0 with vel (0, -10) accel (0, -300) + flame blob emitter; positions of the bursts INFERRED; `eye_test` frees check)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (state 5: body, ball, pupil hidden at once, parts vanish base -> tip every 5 updates with a burst + SE 0x38 per update, hidden at t / 5 > 7)
- [x] 9. Sounds: every SE / voice id and its trigger
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (`eye_render.gd`: dormant / wake / chase / death; `eye_test`)
- [x] 12. Tests pass (`eye_test`, `enemy_sounds_test`, shared enemy tests)
- [x] 13. Terrain and base hooks (BT-5, 2026-12-04): Init rect (-7, -7, 7, 7) -> `EnemyTerrain.register_rect` unless param 2 (`+0x11d` stays 1: a dormant param 0 eye falls to its floor and keeps its probes while it chases: only the param 1 dormant sub 0 and state 2 sub 0 clear); the param 1 dormant sub 0 clears `+0x125`, `+0x11d` and the counts (`enemy_bt5_terrain_test`, `base_terrain_render.gd eye`)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **12 ticked** (2026-11-07). Behaviour changes 2026-11-07: tail drawn by the exe chain (hangs down, swings +-60 degrees, tip flicks), no tail boxes (the tail no longer takes hits or does contact damage), the blink plays once per roll instead of looping, wander steering from the listing (weaker pull-back, sin speed term), the param-1 eye wakes when its floor is gone (was: never, without a stage hook).
## Class and data (CONFIRMED)
- Factory `0x822cbeb8` (0xf470 bytes), ctor `0x822cbc18`, vtable `0x821e2f20` (49 slots). Slots: +0x08 Load `0x822cbf08`, +0x4c param `0x822cc418`, +0x68 Init `0x822cc198`, +0x6c target point `0x822cc448`, +0x70 Think `0x822cc4a8`, +0x84 damaged `0x822cf5e8`, +0x88 OnDeath `0x822cf600`, +0x9c boxes `0x822cf418`, +0xb0 pupil `0x822cd778`, +0xb4 tail `0x822cddf8`, +0xb8 chase `0x822ce178`, +0xbc dizzy `0x822cdbd0`, +0xc0 death burst `0x822cefb0`; private wander `0x822ce5b0`, `0x822cd6d8`.
- EnemyParam row 5: HP 8, ATK 9, DEF 0, EXP 100, item 605 (Monocle, rate 50), rare 585 (Gambler Glasses, rate 5), soul 1686 (rate 5), resists [-10, 0, -50, 0, 0, 0, 0, 0, 0, 0, 0].
- OPD `p_eye.opd`: 18 frames, 5 anims, **no OPD boxes**, every pivot (0, 0): body frames 0..10 (16 x 16 yellow eye, 0..2 open ring, 3..10 lids / closed), 11..14 tail (11: 16 x 16 big bead, 12 / 13: 8 x 8 beads, 14: 16 x 16 tip with the flagella, offset (-1, -8)), 15 white eye ball, 16 red pupil (8 x 8, offset (-4, -3)), 17 = the 8-part pose. Anims: 0 (frame 3, 200 ticks) closed, 1 blink, 2 `3:..` lunge look, 3, **4 = open (frames 0, 1, 2, 3, 2, 1: 50 ticks)**.
- Fields: state `+0xf3a4`, sub `+0xf420`, param `+0xf42c`, param-1 flag `+0xf430`, aggro `+0xf432`, dizzy `+0xf428`, timer `+0xf434`, dir vector `+0xf404/+0xf408`, centre `+0xf410/+0xf414`, target point `+0xf418/+0xf41c`, tail phase `+0xf43c`, amplitude `+0xf440`, steer accel `+0xf444/+0xf448`, speed `+0xf44c`, speed delta `+0xf450`, phase rate `+0xf45c`, pupil angle `+0xf460`, dizzy timer `+0xf464`, target id `+0xf46c`, joint table `+0xf3ac` (12 bytes per joint).

## Spawn (steps 2)
- Param (vt+0x4c): set.dat param 0 -> 0, 1 -> 1, else 2. Chapter 1: 3 x param 0, 2 x param 2 (x 3232 / 3408, y 1500).
- Load: frame parts (`0x82242c88`) 0xe, 0xd, 0xc, 0xc, 0xb, 0xb (tail, tip -> base), 0xf (ball), 0x10 (pupil); all hidden; body box region (centre `+0xf410` +-5, `0x821f8a10`) registered as box 0; `+0x15 = 1`, state 0.
- Init: parts depth `i x step + id x 0.001`, layer 5; the body list in front of the last part; the floor probe `0x82243b90(this, rect (-7, -7, 7, 7))` only when param != 2 (no `+0x11d` write -> the generic first-frame drop, probe = box bottom 7 (since BT-5 the probes are on `EnemyTerrain`, so a spawn above a floor keeps falling under the base gravity); no ground within 100 px: y += 93). Param 2 (wandering) keeps the set.dat point and shows all parts at once.
- State 0 (`0x822cd528`): tail phase `+0xf43c = frand(0, pi)`, rate `+0xf45c = frand(1.5, 3.5)` deg per update, dir = (cos, sin)(frand(0, pi)) (0x82755460 = cos, 0x82755380 = sin; component order now CONFIRMED by the Harpy note), centre = part 0; param 0 -> state 1; param 1 -> state 1 + flag `+0xf430`; param 2 -> state 2 + body anim 4.

## State machine (Think `0x822cc4a8`)
- **1 dormant**: sub 0: when `+0xf430`: collision flags `+0x11d / +0x125` and the probe counts cleared; body anim 0; vel 0; sub 1. Sub 1 (each update `+0xf46c = +0x2c`, pupil `0x822cd6d8`): wakes when aggro (`+0xf432`, set by a hit), or param 0 and the target point inside **[-150, 150] x [-150, 150] of part 0 AND the same room id** (`0x8224eeb8` with r9 = 1, edges inclusive; the old port had no room test), or param 1 and `0x82240348(this, 1, 0)` is true: with `+0x125` cleared (sub 0 cleared it for param 1) that runs the floor probe `0x823c2d80` at the point + (0, 1) and returns 1 when it finds **no floor** (CONFIRMED 2026-11-07): a param-1 eye lies on its floor and wakes only on a hit or when that floor is gone (Godot `_no_floor_below`: no solid row in y + 1 .. y + 16, the probe's 16 px scan). 00_02 has the only param-1 eye ((1488, 960)). Wake: parts layered (mode 5), sub 2, body anim 4. Sub 2: waits for the open anim to finish (`+0x49` clear), sub 3: all parts shown, sub 0, **state 3**, timer 0.
- **2 wander** (param 2): sub 0: probes cleared, start dir = (cos, sin)(pi / n), n = int((x + y) x 0.1) % 55 + 1, normalised; sub 1 (`0x822ccccc`): blink (below), steering `0x822ce5b0`, tail, dizzy; leaves to state 3 on aggro or the wake box.
- **Wander steering `0x822ce5b0`** (listing 2026-11-07, CONFIRMED; Ghidra has no function there): j = (frand(0, 0.02), frand(0, 0.02)) (`0x821c2cb4`); n = normalize(vel); if the point part 0 + 10 n (`0x821f89d0`) has the spawn room id (`+0xe4`, room map `0x823c3150`): a = j toward home per axis (part > home -> -j, else +j); else a = (j + 0.02) x dt x 60 toward home (`0x821ec8d8` = -60); dir `+0xf404` += a x dt x 60 (the second dt x 60 also on the other-room branch), dir = normalize(dir); `+0xf450` = 1.5 sin(0.01 t) (`0x82755380` = sin; was read as cos), speed = 30 + `+0xf450` x dt x 60 (`0x821bfa84`); vel = dir x speed; |home - part 0|^2 > 22500 (150 px, `0x821dfeb8`) -> vel += normalize(home - part) x 0.5 x speed x dt x 60 (`0x821f88c0`); t `+0xf434` += dt x 60; amplitude += 18 dt while < 12. The pull-back is weak (15 px/s against 30), so a wandering eye can stray about 200 px from home.
- **Blink** (states 2 sub 1 and 3, CONFIRMED 2026-11-07): rand(0, 200) == 0 toggles `+0xf469`; flag clear and the body anim reached its end on the last advance (part `+0x4a` == 0) -> the body part's play mode `+0x4c` = 0 (hold; the draw `0x823d6ed0` hands `+0x4c` to the advance `0x823d3330`: 1 advances, 0 holds, 2 runs backwards); flag set -> mode 1 and the flag cleared. Anim 4 (frames 0 1 2 3 2 1: open, shut, open) therefore plays once per roll (about every 3.3 s) and rests on frame 0. Godot `_blink` (was: anim 4 looping nonstop).
- **3 chase**: sub 0: `+0xf448 = dt x -300`, `+0xf408 -= 1000`, dir = normalise(dir) x speed (speed starts 0), sub 1. Per update (vt+0xb8 `0x822ce178`): the target point `+0xf418/+0xf41c` (vt+0x6c `0x8224f358`: the target's **body middle**, same as `+0x60`; the old port used the feet): accel x = -0.8 when the eye is right of the target, +0.8 when left, **unchanged when level** (same for y); speed band: speed >= 60 -> delta = -90 dt, speed <= 40 -> delta = +90 dt (kept in between); dir += accel x dt x 60, speed += delta x dt x 60, dir = normalise(dir) x speed; amplitude += 18 dt up to 12; vel = dir. Face along `0x82242960`. Timer += dt (seconds in this state).
- **4 lunge** (`0x822cc824`): body anim 2, speed 200, then -5 per update to 20 (dir = the hit position `+0x1b4/+0x1b8` x speed), then delta +2 and state 3. **No writer of state 4 in the class** (byte scan of `0x822cbc18..0x822cf700` for `0xf3a4` stores): built, unreachable. **Dizzy** (`+0xf428`, vt+0xbc): pupil spins `+0xf464 x 0.25` for 50 updates; no writer of 1 found: built, unreachable.
- **5 death**: below.
- Godot: `_think`, `_chase`, `_wander`, `_aim`, `_in_wake_box`.

## Draw / tail (step 4)
Parts in list order (`+0xf8`), all behind the body sprite (`+0x108`, depth = last part + step): tail tip (frame 14) ... tail base (frame 11), ball (15), pupil (16); the open-eye anims 0..2 are hollow, so the ball and pupil show through; the lids (3..10) cover them. Pupil: direction to the target point normalised, angle `0x825c0408`, steps 0.05 rad per update toward it, snaps inside 0.05; drawn at centre + 2 (cos, sin) (frame 16, offset (-4, -3)). Tail (vt+0xb4 `0x822cddf8`, called every update of states 2, 3, 5; listing read 2026-11-07, CONFIRMED): `0x82271ed0(this, point, idx, list)` sets part idx of the list (1 = `+0xf8`) to the point (part vt+0x38); it is not a box. Part 7 (pupil) goes to the centre `+0xf410` first; the pupil routine `0x822cd6d8` runs after the tail and moves it to centre + 2 (cos, sin). Table `+0xf3ac` (12 B per entry, s16 x / y; the ctor `0x822cbc18` zeroes entries 0..6, entries 0 and 1 are never written: (0, 0)). With phi = `+0xf43c`, for r = 1..7: a = pi / 3 x sin(phi + pi / 2) (`0x821df9f8`, `0x822d2870` = sin); for r >= 2 e[r] = e[r - 1] + (sin a, cos a) x amp x L[r] / 16, each lane truncated to an integer, L = 16, 12, 12, 10, 9, 4 (stack table from `0x821bdd38` 16, `0x821bf80c` 12, `0x82103b00` 10, `0x821bd820` 9, `0x821c070c` 4; the 1 / (16 dt 60) and dt x 60 factors cancel); part 7 - r at centre + e[r] (r = 1: the ball at the centre; r = 7: the tip, part 0); r < 7: phi += 0.872665 - 0.434783 cos(a) (`0x821dfa00` / `0x821df9fc`); r = 7: part 0 angle (vt+0x64) = 1.9625 a + 2.29452 (`0x821dfa08` / `0x821dfa10`, doubles) when awake, not petrified and with parts. Then `+0xf43c` = phi0 + rate x pi / 180, wrapped (per update, no dt). y is down, so a = 0 hangs the tail straight down; a swings within +-60 degrees. **Angle handedness (CONFIRMED 2026-11-07)**: the sprite matrix `0x823d69e0` flips y (y_up = screen half height - y) and builds an XNA-style roll matrix (`0x823d6bc8` -> `0x8228e288` / `0x8228e158`), so a positive exe angle turns counter-clockwise on screen: Godot rotation = -angle (the convention of buer.md / syoku.md, now from code).

## Boxes (step 5)
One box (CONFIRMED 2026-11-07): vt+0x9c `0x822cf418` registers body part 0's point +-5 (`0x821f8a10` lanes) with flags 0x40000009, power ATK `+0xa8` (`0x823c4c40`, region class `0x821e10c0`) while `+0xf431` is clear. The earlier "7 joint boxes" were the tail part placements (`0x82271ed0` = part position); the tail cannot be hit and does no contact damage. Godot `boxes()` (was: + 6 x 6 per visible joint).

## Death (step 8)
OnDeath `0x822cf600`: base rewards (`0x82247990`), state 5, sub 0, timer 0, dizzy 0. State 5: sub 0 body anim 4, `+0xf450 = 0`, sub 1; sub 1 (every update): body list, part 6 (ball) and part 7 (pupil) hidden at once; tail (vt+0xb4) and dizzy (vt+0xbc) keep running; i = int(timer) / 5 (timer += dt x 60): **while i < 8 the burst vt+0xc0 runs EVERY update** at the table entry i of `+0xf3ac` and part (7 - i) is hidden (so base -> tip: the first bursts are at the body, then parts 5, 4, ..., 0); when timer x 0.2 > 7 (t > 35): sub 2, `+0x15 = 0`, `vt+0x44(0)` (removed). Godot `_think` S_DEATH, `_burst`.
- Burst `0x822cefb0`: SE id 0x38 (`SE_EN_ZAKO_OUT_SMALL`) at part 0; a p_com00 object (`0x8222d4d0` type 0 = anim 0, `FxSprite`) with velocity (0, -10) (`0x821c123c`) and acceleration (0, -300) (`0x821d82c0`); then `0x822cf1c0`: a burst emitter `0x82228780` at the point + (0, 2), radius 5 (`0x821d8700`), 0.2 s (`0x82103d38`), 1 object, factory `0x822cf2f8` = a flame blob `0x824970a0`: drift (0, -frand(0.2, 0.5)), damping frand(0.85, 0.95) per axis, colour 0xFFCC7F99, fade after 0.4 s (`0x821c06c4`). All free themselves (`FxSprite`, `FxBurst`, `FxBlob`; `eye_test`).
- Burst point (CONFIRMED 2026-11-07): centre `+0xf410` + table entry i (`+0xf3ac + 12 i`: e[0] = e[1] = 0 = the centre, e[2..7] the tail joints), so burst i sits on the part 7 - i that is hidden right after it. The sound plays on every update of the burst (40 times in 0.67 s); whether XACT merges those is not known (V to listen).

## Sounds (step 9)
| action | id | cue | call site |
|---|---|---|---|
| death burst (every update of state 5 sub 1 while i < 8) | 0x38 | SE_EN_ZAKO_OUT_SMALL | vt+0xc0 `0x822cefb0` |
No sound at the wake, the chase or the hit. (The old port played 0x38 once at the kill.)

## Routines (checklist step 1)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe eye --doc docs/ENEMY_AI.md --godot godot/enemies/eye` (2026-10-31); statuses 2026-11-02.

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | `0x822cbe60` | 0x58 | - | FAITHFUL (host) |
| +0x8 | Load | `0x822cbf08` | 0x290 | `setup` (parts), `boxes` | FAITHFUL |
| +0x4c | Set.dat param | `0x822cc418` | ~0x30 | `param` | FAITHFUL |
| +0x68 | Init | `0x822cc198` | 0x280 | `StageObjects.EXE_DROP` / `EXE_NO_DROP_PARAM` | FAITHFUL (depth not replicated) |
| +0x6c | Target point | `0x822cc448` | 0x5c | `_tp()` | FAITHFUL (body middle) |
| +0x70 | Think | `0x822cc4a8` | 0x1230 | `_think`, `_in_wake_box`, `_init_state`, `_blink`, `_no_floor_below` | FAITHFUL since 2026-11-07 (param-1 floor wake, blink) |
| private | wander | `0x822ce5b0` | 0x9fc | `_wander` | FAITHFUL since 2026-11-07 (listing) |
| private | pupil caller | `0x822cd6d8` | 0xa0 | `_aim` | FAITHFUL |
| +0x84 | Damaged but alive | `0x822cf5e8` | ~0x14 | `_on_hit_alive` | FAITHFUL |
| +0x88 | OnDeath | `0x822cf600` | 0x6c | `_on_death` | FAITHFUL |
| +0x9c | Register boxes | `0x822cf418` | 0x1d0 | `boxes()` | FAITHFUL since 2026-11-07 (one body box; no tail boxes) |
| +0xb0 | pupil | `0x822cd778` | 0x458 | `_aim`, `_tail` | FAITHFUL |
| +0xb4 | tail | `0x822cddf8` | 0x380 | `_tail`, `_entry` | FAITHFUL since 2026-11-07 (listing: chain, lengths, tip angle) |
| +0xb8 | chase | `0x822ce178` | 0x438 | `_chase` | FAITHFUL |
| +0xbc | dizzy | `0x822cdbd0` | 0x224 | `_aim` | FAITHFUL (no writer of the flag) |
| +0xc0 | death burst | `0x822cefb0` -> `0x822cf1c0` -> `0x822cf2f8` | 0x210 | `_burst` | FAITHFUL (burst point = table entry i, 2026-11-07) |

Child objects: box region `0x821e10c0` (host), p_com00 `0x8222d4d0`, burst emitter `0x82228780`, flame blob `0x824970a0` (shared effect classes).

## Open
Read 2026-11-07: tail kinematics, the box (body only), wander steering, blink, burst points, param 1 wake test. Still: state 4 / dizzy have no writer in the class (built, unreachable); per-instance draw depth (orders eyes only). Roadmap lines in ENEMY_ROUTINES.md. Not seen in play by V.
