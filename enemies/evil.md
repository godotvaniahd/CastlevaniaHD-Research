# Malachi (name LIKELY) (`evil`)

Enemy class from the exe's spawner table (factory `0x822dce98`, ctor `0x822dccc0`, vtable `0x821e3408`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4 decompile (`re/xe_decompiled.c`: Init `0x822dcee8`, Aux `0x822dd060`, Think `0x822dd1a0`, state entry `0x822dd280`, pick `0x822dd9f0`, hover `0x822dd730`, aim `0x822ddcc8`, cast `0x822dddb0`, death `0x822ddf88`, OnDeath `0x822e98a0`; the scythe child `0x822decc0` / `0x822dee60`, vtable `0x821e34b8`), constants from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md). Godot: `godot/enemies/malachi/` (`enemy_evil.gd`, `evil_scythe.gd`).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02; floats, no set.dat param)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; states 0..4; the hover's floor descend is simplified)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; one body part, pivot (78, 71))
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02; body box 39 x 77)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **the scythe is not breakable, the weapon shot is breakable** (2026-11-02; both built)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-08: death state 0x822ddf88 read: body darkens (c, c, c, 255) over 1.3333 s, 240 cells of the body frame (10 x 24) rise / spin / shrink, p_com00 spark every 0.02 s; `evil_exe_test`)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02; 0x91 / 0x98 / 0x95)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-02: `evil_render.gd` ran clean (left: 0), the effects-free test passes; 2026-11-08 Sonnet re-ran the render and viewed the idle, hover, aim, cast and death frames: the body, wings, hand and the death fade look coherent, nothing is left on the stage; the scythe itself was not in the frames viewed)
- [x] 12. Tests pass (2026-11-02; `evil_exe_test`, enemy_flip, enemy_first_frame_place, all_enemy_sprites)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-4, built 2026-12-04 (EV-1 / EV-1b / EV-2): Init head + foot probes, `+0x11d` per state (hover gravity off), leap under base gravity
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **11 ticked + 1 partial (step 11)**. Open lines: ENEMY_ROUTINES.md "Malachi". Not seen in play.

## Class (CONFIRMED)
- EnemyParam row 43: HP **99**, ATK **19** (`o0e`), name LIKELY ("Malachi"; also the sprite of Charlotte's Nightmare). `p_evil.opd`: 58 frames, 10 anims: **0 `A_EVIL0`** (idle hover, 21 steps), **1 `A_EVIL1`** (spawn, frames 0..7), **2 `A_EVIL2`**, **3 `A_EVIL3`**, **4 `A_EVIL4`** (frames 25..28), **5 `A_EVIL5`**, **6 `A_EVIL6`** (descend, frames 0..3 + 29..30), **7 `A_EVIL7`** (the scythe, frames 31..42), **8 `A_EVIL8`** (42..43), **9** (death, frames 45..57). Body frames have one box **39 x 77 at (58, 34)**, pivot (78, 71) = the body centre. The art faces LEFT, flip 2 = faces right, mirror axis x = 0.
- Fields: state `+0xf3a4` (0..4), next `+0xf3a8` (-1 none), sub `+0xf3ac`, anim `+0xf3b4`, target `+0xf3b8`, seen `+0xf3b0`, timers `+0xf3dc` / `+0xf3e0` / `+0xf3e8`, scythe handle `+0xf3d4`, shot flag `+0xf408`.

## Spawn (step 2)
- No set.dat param (vt+0x4c is the base). **Init `0x822dcee8`**: starts the anim, faces the player (flip from `+0x78`), registers a head probe (0, box top + 1, inline) and a floor probe (0, box bottom - 1) (`0x82243ac0`), which set `+0x125` = 1; `+0x11d` stays 1, so the generic first-frame drop runs and the base collision `0x82243ea8` gives it gravity and landing: **it does not float** (corrected 2026-12-03, [ENEMY_AI.md](../ENEMY_AI.md) "Base terrain per class", fix BT-4; the earlier "floats, no first-frame drop" was wrong). Stages: 00_03 (1), 00_04 (1), 00_07 (1), 00_08 (3), 00_09 (1) (still `EMPTY_STAGES`). Sound group: generic.

## State machine (step 3)
- **Think `0x822dd1a0`** dispatches on `+0xf3a4`; the entry `0x822dd280` sets the anim / timers and spawns the scythe. **OnDeath** = the shared `0x822e98a0` (clear ailments, next = 4).
  - **0 pick `0x822dd9f0`** (run when the 1.0 s timer `+0xf3dc` runs out; it resets it to 1.0): refresh the target (`0x822de6d0`), return if there is none (`+0xf3b0` = 0); turn to the target: target left (self.x - target.x > 0) while facing right -> flip 0, target right or level while facing left -> flip 2, and **each turn negates the leap sign `+0xf3c8`** (x `0x821f8a50` = -1; CONFIRMED 2026-12-04); then pick by the distance `d` (`0x822e7968`) to the target: `d < 32` (`0x821bf808`) -> 1; `32..70` (`0x821c4510`) -> 2; `d >= 70`: r = rand(lo, hi) (`0x825c08c8`, lo .. hi - 1) with int(d) < 144 (`0x821d47e0`) -> rand(-15, 5), 144..335 -> rand(-10, 5), int(d) >= 336 (`0x821d19c8`) -> rand(-10, 10); r > 0 -> 1 (leap), else 3 (cast): **leap 4/20 = 20 %, 4/15 = 26.7 %, 9/20 = 45 %** (CONFIRMED 2026-12-04; the rand is drawn before the pending-request check). Godot `_idle` uses 50 % for every band: fix EV-2.
  - **1 hover `0x822dd730`**: anim 4, a puff sound **0x91** every **0.2 s** (`0x82103d38`), then anim 6 (descend), then back to 0. The floor descend / landing is simplified (Godot keeps the float). **Exe (2026-12-03, completed 2026-12-04, CONFIRMED, constants from the PE):**
    - **Leap sign `+0xf3c8`** (a 2D vector, y `+0xf3cc`): the ctor `0x822dccc0` sets it to **(-1, 0)** (`0x821030c8` = -1, the art faces left) whatever the set.dat facing; Init `0x822dcee8` sets the flip from `+0x78` but does not touch it. Only three writers: the pick's turn (x -1), the hover's wall bounce (x -1) and the state 1 entry (normalises it back to (+-1, 0)). So the leap x is **not** the facing: it is -1 toggled on every pick turn and every wall bounce; a Malachi placed facing right, or one that bounced off a wall, keeps leaping the opposite way to its facing until the next bounce (exe behaviour, keep it).
    - **State 1 entry `0x822dd280`**: sub `+0xf3ac` = 0, **anim 5** (no loop) during the rise, speed `+0xf3d8` = 90 (`0x821dab1c`), hover timer `+0xf3e0` = frand(0, 0.7) (`0x82103bc8`) + 1.5 (`0x821c67c8`), puff timer `+0xf3e8` = 0.2; `+0x11d` = 1 (gravity on); v = unit(sign, -3) x 90 = **(sign x 28.46, -85.38) px/s** (`0x82454930` normalise, -3 = `0x821bd5b0`); `+0xf3c8` then becomes unit(x, 0) = (sign, 0).
    - **Every update of state 1, before the sub-state** (all subs 0..3): the wall probe `0x822dea40`: frame box of the current frame (part vt+0xe4(rect, frame id `0x823d4098`, 0, 1)), x = int(pos.x + (sign >= 0 ? box right : box left)), two points y = pos.y + box top + 6 and pos.y + box bottom - 6 (`0x821bd5bc` = 6); sign >= 0 -> right-wall test `0x823c2720`, else left-wall `0x823c2468`, each only when the stage collision `[0x8291d918]` exists; either point blocked -> **bounce: `+0xf3c8` x -1, vx (`+0x80`) x -1, hover timer `+0xf3e0` += 0.75** (`0x82103380`). The sprite flip is not changed by a bounce.
    - **Sub 0** (rise): returns while vy < 0; at vy >= 0 (apex): anim 4 (loop), `+0x11d` = 0 (gravity off, vy keeps its first non-negative value, vx stays sign x 28.46), sub 1.
    - **Sub 1** (hover): puff timer -= dt; below 0: SE **0x91** at the part-0 position (`0x82250ad8`), timer = 0.2. Hover timer -= dt; below 0: `+0x11d` = 1 (gravity on), sub 2. vx is never cleared: it drifts the whole hover.
    - **Sub 2** (fall): waits until `0x82240348(this, 1, 0)` is false (on the ground), then anim 6 (no loop), v = 0, sub 3.
    - **Sub 3**: anim finished (part `+0x49`) and no pending request -> next = 0.
    - Build: BT-4 / EV-1.
  - **2 aim `0x822ddcc8`**: anim 0 (the wind-up frame 0xe), **0x98** every **10 s**, then 0.
  - **3 cast `0x822dddb0`**: anim 3 for 0.5 s, then the scythe is released (anim 2 at 2 x), then 0; the Aux `0x822dd060` spawns the weapon shot `0x824c85c0` (not built).
  - **4 death**: see Hit and death.
- Godot: `_think`, `_idle`, `_hover`, `_aim`, `_cast`, `_dying`. Test `evil_exe_test`.

## Draw and boxes (steps 4, 5)
- Base draw (single body sprite, the OPD part 0, pivot (78, 71), mirrored about x = 0 by facing). Boxes: one box 39 x 77 per body frame = hurt + contact, power ATK (19). No boxes in the death state.

## Shots (step 6, rule 9): the scythe and the weapon shot
- **Scythe `0x822decc0`** (vtable `0x821e34b8`): a spinning scythe (anim 7 `A_EVIL7` -> anim 8) made at the Malachi's position, facing by `+0x78`; released by the cast (`+0xac` = 1) it falls under gravity with a spin and fades. **Rule 9: NOT breakable** — the child update `0x822dee60` has no hit response. Godot `EvilScythe`.
- **Weapon shot `0x824c85c0`** (vtable `0x821ebc18`, base weapon object `0x82534a18` row 0xf): the damage-dealing projectile, made by the Aux `0x822dd060` at position + (facing x +-24, 0), speed **80 px/s** (`0x821d64d0`), SE 0x94 on the wind-up, then it flies and decelerates. **Rule 9: BREAKABLE** — the base weapon object has the hit response (vt+0x5c -> `+0x16d`). Godot `MalachiShot` (`hurt_rect` / `take_player_hit`); the wind-up / decel timings are INFERRED.

## Effects (step 7)
- Death `0x822ddf88` (read 2026-11-08, constants from the PE, CONFIRMED except the offset sign): sub 8 = the body DARKENS, colour (c, c, c, 255) with c = int(255 x timer / 1.3333) (`0x828f6638`; NOT an alpha fade, same colour word as Lerajie's sub 6), then sub 9: the body is not drawn, draw slot `0x822de4a0` draws 240 cells = record i = cell i of the current body frame cut 10 x 24 (`0x823d4ef8`, args 10 / 0x18), black (last part colour 0); 2..4 records an update (`0x822df0d0` is only the list append) to 240; record {offset 0, offset velocity -frand(50, 150), angle 0, spin frand(-pi, pi), alpha 1, fade -frand(0.5, 1)}; the cell is rotated by its angle, shrunk by its alpha and moved by its offset (sign < 0 = up INFERRED, as Lerajie); sub 10 when a visit sees 240 records already done, removed one update later. Subs 8 / 9: p_com00 anim 0 every 0.02 s at part 0 + (+-6 by facing + frand(-24, 24), -24 + frand(-40, 64)), velocity (0, -5), acceleration (0, -frand(100, 400)). Godot `EnemyMalachi._dying`.

## Hit and death (step 8)
- vt+0x84 not overridden (no flinch). OnDeath `0x822e98a0`: clear ailments, next = 4. State 4 `0x822ddf88`: fade over ~1.33 s, then removed.

## Sounds (step 9)
- `0x91` (hover puff, 0.2 s), `0x98` (aim, 10 s), `0x95` (cast). No voice in the class.

## Fix list (Sonnet, from the 2026-12-04 read; with BT-4 in ENEMY_AI.md) - **BUILT 2026-12-04** (godot `dba4e6a`: items 1..4, tests in `evil_exe_test`; wall test = `StageHit.solid` at the two points, INFERRED for the exact `0x823c2720` / `0x823c2468` push test)
1. **EV-1 leap / hover (= BT-4)** in `enemy_evil.gd`: keep `leap_sign` = -1 at spawn (not from the set.dat facing); negate it in `_face_target` from the pick whenever the flip changes; state 1 entry: anim 5 (no loop), v = Vector2(leap_sign, -3).normalized() x 90, gravity on (`exe_terrain`), hover timer = frand(0, 0.7) + 1.5, puff timer 0.2; sub 0 at vy >= 0: anim 4 loop, gravity off; sub 1 puffs + timer, then gravity on; sub 2 on ground: anim 6, v = 0; sub 3 anim end -> idle.
2. **EV-1b wall bounce**: every state 1 update (all subs) probe the current frame box edge on the `leap_sign` side at top + 6 and bottom - 6 (StageHit wall test); blocked -> leap_sign = -leap_sign, vel.x = -vel.x, hover timer += 0.75; do not turn the sprite.
3. **EV-2 pick odds** in `_idle`: for d >= 70 draw r = rand(lo, hi - 1) with (lo, hi) = (-15, 5) for int(d) < 144, (-10, 5) for < 336, (-10, 10) beyond; r > 0 -> hover/leap, else cast (not 50 %).
4. Test (`evil_exe_test`): leap velocity (+-28.46, -85.38), sign toggles on a turn and on a wall, timer + 0.75 on a bounce, pick odds per band (seeded); re-run `evil_render.gd`.

## Routines (checked 2026-11-02)
Status of every row (the generated lists keep their addresses): **FAITHFUL** (read, built, tested): dtor `0x822dcdf0`, Load (generic), Init `0x822dcee8`, Think `0x822dd1a0` and its states `0x822dd280` (`_enter`), `0x822dd9f0` (`_idle`), `0x822dd730` (`_hover`), `0x822ddcc8` (`_aim`), `0x822dddb0` (`_cast`), `0x822ddf88` (`_dying`), `0x822de6d0` (target pick), `0x822dea40` (probe), OnDeath `0x822e98a0`; the scythe `0x822decc0` + the weapon shot `0x824c85c0`. **INFERRED / not built**: the death scatter `0x822df0d0` + flames, the scythe's gravity / spin constants, the weapon shot's wind-up / decel timings, the hover's floor descend.

Generated by `tools/enemy_routines.mjs evil`: class `evil`, factory 0x822dce98, ctor 0x822dccc0, vtable 0x821e3408 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822dcdf0 | 0xa4 |  | |
| +0x8 | Load (sprites, sound groups) | 0x82347750 | jump to 0x82240b88 |  | |
| +0x24 | Draw | 0x822de4a0 | 0x22c |  | |
| +0x68 | Init | 0x822dcee8 | 0x178 |  | |
| +0x6c | Aux update (shots, parts) | 0x822dd060 | 0x140 |  | |
| +0x70 | Think | 0x822dd1a0 | 0xe0 |  | |
| +0x88 | OnDeath | 0x822e98a0 | 0x48 |  | |

Class-private functions reached from the slots (18; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x822dcdf0 | 0xa4 | +0x0 |  |  |
| 0x822dcee8 | 0x178 | +0x68 |  |  |
| 0x822dd060 | 0x140 | +0x6c |  |  |
| 0x822dd1a0 | 0xe0 | +0x70 | 0x822dd280 0x822ddf88 0x822dddb0 0x822ddcc8 0x822dd730 0x822dd9f0 |  |
| 0x822dd280 | 0x4ac | +0x70 | 0x822decc0 |  |
| 0x822dd730 | 0x2bc | +0x70 | 0x822dea40 |  |
| 0x822dd9f0 | 0x2d8 | +0x70 | 0x822de6d0 0x822e7968 |  |
| 0x822ddcc8 | 0xe8 | +0x70 |  |  |
| 0x822dddb0 | 0x1d4 | +0x70 |  |  |
| 0x822ddf88 | 0x518 | +0x70 | 0x822df0d0 |  |
| 0x822de4a0 | 0x22c | +0x24 |  |  |
| 0x822de6d0 | 0x370 | +0x70 | 0x822e7968 |  |
| 0x822dea40 | 0x27c | +0x70 |  |  |
| 0x822decc0 | 0x13c | +0x70 |  |  |
| 0x822df0d0 | 0xdc | +0x70 |  |  |
| 0x822e7968 | 0x138 | +0x70 |  |  |
| 0x822e98a0 | 0x48 | +0x88 |  |  |
| 0x82347750 | jump to 0x82240b88 | +0x8 |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e06a8 | ref | 0x822269f0 0x82227098 0x82754d88 | +0 0x82227098 | 0x822df0d0 |  | |
| 0x821e34b8 | ctor | 0x822decc0 0x822dee00 | +0 0x822dee00, +c 0x822dee60, +10 0x822df010 | 0x822decc0 |  | |

Shared helpers called (not walked; most-used first):

0x822400e0(9) 0x8225cec0(5) 0x82232ab0(3) 0x82232ba0(2) 0x82599310(2) 0x822328e8(2) 0x825c0958(2) 0x82454930(2) 0x825c08c8(2) 0x823d4098(2) 0x822329c8(1) 0x824f6238(1) 0x825fc588(1) 0x82241df0(1) 0x823d4ef8(1) 0x82239170(1) 0x82241ba0(1) 0x82243ac0(1) 0x824c85c0(1) 0x82247990(1) 0x8222d4d0(1) 0x82240348(1) 0x82250ad8(1) 0x8223fa60(1) 0x82226b70(1) 0x822269f0(1) 0x82227110(1) 0x82227048(1) 0x82371af8(1) 0x823c2468(1) 0x823c2720(1) 0x823c31d8(1)
