# Buer (`buer`)

Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`: ctor `0x822c93b8`, load `0x822c96c8`, Init `0x822c97d8`, Think `0x822c9c58`, flames `0x822cb3d0`, death roll `0x822cb5f8`, puff `0x822cb910`, spark emitter `0x822cba88`, Draw `0x822cb098`, vt+0x84 `0x822cb278`, OnDeath `0x822cb2c0`) and `ppcd.py` listings where the vector lanes were lost; constants read from `default.pe`. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `buer`). Godot: `godot/enemies/buer/enemy_buer.gd` (+ `buer_spark.gd`); tests `godot/tests/enemies/buer_exe_test.gd`, `buer_spawn_test.gd`; render `godot/tests/tools/buer_render.gd`. **The exe has no cooldown** (state 1 re-checks the trigger every update) and speeds 30 / 120 px/s; nothing from the fan code was used.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02; 2026-11-15: the Init probes read from the listing: foot (0, 22), walls **(22, 0)** and (14, 14), head (0, -22) written inline)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; states 0..6, trigger, reversal read; **2026-11-15 (Opus)**: the landing / slope block `0x822ca190..0x822ca924` read from the listing and built, the base collision `0x82243ea8` through `EnemyTerrain` (wall `+0x115`, slope `+0x124`, airborne `+0x126`), mover before Think; test `buer_terrain_test`)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; frames and offsets CONFIRMED; 2026-11-15: angle sign CONFIRMED (FACTS "Sprite angle handedness", sprite matrix `0x823d69e0`), the spark part loops (Init's second `0x8225cec0` reuses r5 = 1: the leaf helper keeps r5..r7 / f1))
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **none breakable, nothing to break** (2026-11-02)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02; spawn, counts, directions, colours read; ribbon class `0x82236468` read 2026-11-09 (ctor, emission update `0x82236818`, strip spawn `0x822368e0`, strip update `0x82236be8`, vertex builder `0x82237158`, tile response `0x82237550`; Godot `RibbonSpark`, [EFFECTS.md](../EFFECTS.md) "Ribbon spark"): speed 500 +- 50 in the cone, life 0.1 +- 0.05, head step x clamp(1.5 - age / life, 0, 1), gravity 5000, 6-sample 1/60 s trail drawn as 1 px lines; the particles free themselves (`ribbon_spark_test`); open: whether a second emission 0.5 s later exists, see the "Spark emitter" line)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (all anims, both facings, accelerate / fast / brake, wall sparks, death + 5 s) + effects-free-themselves test (2026-11-02; `buer_render.gd` looked at)
- [x] 12. Tests pass (2026-11-02)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): on the shared base path (ENEMY_AI "Base terrain per class": done): Init `0x822c97d8` foot / wall / inline head probes, `EnemyTerrain` base collision `0x82243ea8`
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **13/13** (2026-11-15: step 3 closed, slope block + base collision). Earlier: 10 ticked + 2 partial (steps 3, 7). Open lines: ENEMY_ROUTINES.md "Buer".

## Class (CONFIRMED)
- Factory `0x822c9678` (0xf468 bytes), ctor `0x822c93b8`, vtable `0x821e2e70` (8 slots differ from the enemy base). EnemyParam row 29 (HP 23; name CONFIRMED, text 16: "A beast with many legs."). OPD `p_buer.opd`: 23 frames, 4 anims: **0 `fire`** (frames 4..13, 2 ticks each, 16 x 24, origin (-8, -20)), 1 `fire` (same frames from 8; unused by the exe), **2 `hibana`** (frames 14, 15, 17, 16: 1 / 2 / 2 / 1 ticks), **3 `die`** (frames 0..3: 11 / 7 / 13 / 28 ticks). Frame 0 = the ball (48 x 48, origin (-24, -24), **box (-18, -18, 36, 36)**, the only box of the OPD); frames 1..3 = `buer die`; 18..21 = `hinoko` (embers, unused by the code read). The object position = the ball centre.
- Load `0x822c96c8`: the base load is not called; **frame part `0x82242da0(this, opd, 0)`** = `+0xf8[0]` (OPD **frame 0**, the ball, the only box carrier) and three own parts in `+0xf3ac` made from OPD frames 3, 0, 2 (table `0x821dc18c`), then re-started as anims in Init: `[0]` anim 0 = the flame sprite (drawn five times), `[1]` anim 2 = the spark flare, `[2]` anim 3 = the death part.
- Fields: state `+0xf3a4`, roll flag `+0xf3c4`, wait `+0xf3b8`, direction `+0xf3bc`, angle `+0xf3c0`, speed `+0xf3cc`, timer `+0xf3d0`, fast timer `+0xf3c8`, spin `+0xf3d4`, spark timer `+0xf3d8`, flame timer `+0xf3e0`, flames out `+0xf3e4`, wreck alpha `+0xf3e8`, five flame records of 0x18 bytes from `+0xf3f0` (pos, rot, `+0xc` on flag, prev tilt, weight), stopped `+0xf3dc`, airborne latch `+0xf3ec`.

## Spawn (step 2)
- set.dat param (vt+0x4c): not overridden. **Init `0x822c97d8`**: floor probe `0x82243ac0` (0, **22**), wall probes `0x82243a78` (**(22, 0)**: the listing stores f1 = 22 again at `0x822c9818`, and (14, 14)), head probe (0, -22) (written inline at `+0x130 / +0x134`, count `+0x1a8` + 1), `+0x125` = 1 (base gravity / landing on); depth of the three own parts = body depth + 0.001; own parts hidden, part 0 shown, anim 0 (flame, looped) on `[0]` and anim 2 on `[1]`; **direction `+0xf3bc` = -1 when `+0x78` < 0, else +1** (= the stage facing: set.dat flag 0 rolls left, flag 1 right); **wait `+0xf3b8` = frand(1.0, 4.0)** (`0x82102fdc`, `0x821c070c`). No `+0x11d` write: **the generic first-frame drop** with the floor probe 22 below the ball centre (ray 100 px from the origin: no floor within 100 px = it falls under the base gravity): `StageObjects.EXE_DROP["buer"] = 22`; `buer_spawn_test` (8 balls in 00_04 / 00_07 / 00_08 stand on the ground; one 00_07 ball has no floor within 100 px and falls).
- Sound group: none. Stages: 00_04 (3), 00_07 (2), 00_08 (3). 00_07 / 00_08 may still be in `StageObjects.EMPTY_STAGES` (the test clears it).

## States (step 3, `+0xf3a4`; CONFIRMED unless tagged)
- **0 wait**: wait -= dt; < 0 -> state 1, roll flag on, speed 30, **vel.x = dir x 30**. Nothing else (no rotation).
- **1 roll**: angle += dir x dt x **-2** (`0x821c7a88`); vel.x stays +-30. **Trigger, every update while the roll flag is on in states 0 / 1:** the target point (`+0x60 / +0x64`, the player's body middle) minus the object point = d; **d.x > 0 and vel.x > 0, or d.x < 0 and vel.x < 0** (the player is on the side the ball travels to) and **|d| < 128** (`0x821c0708`) -> state 2: spark part shown (mirrored when dir > 0), timer 0, **cue `SE_EN_BUEL_KOROGARU`** at the object. No cooldown.
- **2 accelerate**: t += dt; **speed += t^2 x 90** (`0x821dab1c`, per update), **spin += t^2 x 4**; speed > **120** (`0x821c3110`) -> speed 120, spin **6** (`0x821bd5bc`), state 3, t = 0 (about 22 updates). vel.x = dir x speed; angle -= dir x spin x dt. Spark emitter every **0.1 s** (`0x821037d8`).
- **3 fast**: fast timer += dt; angle += dir x dt x **-6** (`0x821dacec`); vel.x stays +-120; timer > **3.0** (`0x821be748`) -> timer 0, state 4, spark part hidden. Spark emitter every **0.25 s** (`0x82103a2c`).
- **4 brake**: t += dt; speed -= t^2 x 90 x **0.05**, spin -= t^2 x 4 x 0.05 (`0x821bfa40`); speed < 30 -> speed 30, spin 2, state 1, t = 0. vel.x = dir x speed. Spark emitter every **0.05 s**.
- **Wall reversal (every update with the roll flag on, base flag `+0x115` = movement blocked):** dir = -dir, vel.x = -vel.x; in states 2 / 3 the spark part flips and the five flame records set prev = tilt, weight = 0 (the tilt eases in again over 1 s; in state 1 the flames flip at once); **ten spark emitters** at (new dir x -22, 0) (`0x821daf38`) with direction (-new dir, -1); cue `SE_HIT_NN`.
- **Hit, damaged but alive (vt+0x84 `0x822cb278`)**: speed x 0.5, spin x 0.5, timer 0 (`0x82103838` = 0.5). In state 1 the velocity stays 30; in states 2 / 3 / 4 the halved speed is used from the next update.
- **5 death** and **6** below. Gravity: base fall (`+0x125` = 1).
- **Terrain and slopes** (CONFIRMED 2026-11-15, listing `0x822ca190..0x822ca924` with the VMX overlay): Think order = wall reversal, trigger, this block, flames, state. `0x82240348(this, 1, 0)` returns `+0x126` (airborne; `+0x125` is set): airborne -> latch `+0xf3ec` = 1. Grounded: a set latch is cleared and, when the base collision set the slope flag `+0x124`, the tile t at (int x, int(y + 22)) (`0x823c31d8`) decides: t & 0xc0 and t & 4 and vx > 0, or t & 0xc0 without 4 and vx < 0 -> dir and vel.x negated (it lands going uphill and turns round; bit 4 = the slope rises to the right, as `EnemyTerrain._uphill`). Then in states 1 and 3 on a slope (`+0x124`): t & 0xc0 with bit 4 and vx > 0, or without bit 4 and vx <= 0 (uphill) -> vel = unit(vel) (`0x82454930`) x 30 (state 1, `0x821f8b50`) / 120 (state 3, `0x821f8eb0`) x **0.8** (`0x821f8c10`, both lanes; the 0.85 lanes `0x821f8c08` the 2026-11-02 reading named are not used): uphill 24 / 96 px/s, downhill unchanged; nothing restores it afterwards (states 1 / 3 never write vel.x). The base mover vt+0x74 runs before Think and the base collision `0x82243ea8` after it (`EnemyTerrain`, Init probes above): `+0x115` = the wall reversal flag. Godot `_slope()`, `_physics_process`; test `buer_terrain_test`.

## Draw (step 4)
- Draw `0x822cb098` (needs `+0x116` and the parts ready): body (frame 0), the spark part, the death part, then the five flame records that are on (flame part set to the record position and tilt, drawn, tilt cleared). Own parts are drawn above the body (depth + 0.001).
- **Body**: frame 0 rotated by the angle (vt+0x64) about its origin (canvas centre). Exe angle: rolling right decreases it; counter-clockwise positive (CONFIRMED: sprite matrix `0x823d69e0`, FACTS "Sprite angle handedness"), Godot rotation = -angle.
- **Flames** (`0x822cb3d0`, every update): record i position = object point + (0, -16) (`0x821f8e70`) turned by **i x 1.2566 (2 pi / 5) - angle**; tilt = **(1 - w) x prev + w x pi x clamp(vx x 22 / 400, +-0.25)**, w = weight (+= dt up to 1). Flame sprite = anim 0, origin (-8, -20): they lean back against the travel (+-45 degrees at any speed above 7 px/s).
- **Spark part** (anim 2, frames 14..17, 24 x 24, origin (0, -24)): at the object point in states 2 and 3, mirrored when dir > 0 (vt+0x70(2)), hidden otherwise. Looped (CONFIRMED 2026-11-15: the second `0x8225cec0` call in Init passes the r5 = 1 of the first; the helper is a leaf that never writes r5..r7 / f1).
- **Death part** (anim 3, once): shown at death at the object point, rotated by the angle, colour alpha `+0xf3e8`.

## Boxes (step 5, CONFIRMED structure)
- vt+0x9c is the base registration: for every shown part of `+0xf8`, frame 0 has **one box (36 x 36, flags 0x40000009)** = hurt + contact in one (the OPD rule: 1 box = body and attack), power `+0xa8`. The body part is hidden at death: no box. The flame / spark / death parts live in `+0xf3ac` and are not walked: no box. All other frames of the OPD have no boxes. Godot `boxes()` = the frame 0 box about the object point (rotation does not turn the box).

## Shots and child objects (step 6, rule 9)
- **No projectile.** The sparks are ribbon particles (class `0x82236468`, vtable `0x821e0f78`, 0xa8 bytes) with tile collision (`0x82237550`) and a strip draw; no box registration, no HP. The flames, the spark flare and the death part have no boxes. **Not breakable: nothing to break** (evidence: frames 1..21 of `p_buer.opd` have no boxes; the class registers boxes only through the base from `+0xf8`).

## Effects (step 7)
- **Spark emitter** `0x822cba88(this, pos, dir)`: builds one particle object (`0x82236468`) with the parameter block: position, direction vector (normalized), cone **0.349 rad** (`0x821dfcb4`), 500 (`0x821cbb08`), 50 (`0x821c4524`), 0.1 (`0x821037d8`), 0.05 (`0x821bfa40`), ints 2 / 2 / 4 / 5 (**5 segments**, two strips), colours **0xffff80ff -> 0xc54000ff**, type **2 when rand(0, 10) > 4 else 5**. Calls: wall (10 x), states 2 / 3 / 4 (1 x per period) at (0, 22) with direction (-dir, -1) (states 2 / 3) or (+dir, -1) (state 4). Godot `BuerSpark` (two strips per emitter call): CONFIRMED motion / draw from the ribbon class (speed 500 +- 50, life 0.1 +- 0.05, head step v x clamp(1.5 - age / life, 0, 1), v.y += 5000 dt, 6 samples at 1/60 s as 1 px lines, colour head -> tail, last 20 % of the life fades, first sample 0.6 alpha); the object holds 2 emissions per second up to 4, but its update returns "strips remain" (`0x82236be8`), so INFERRED (host frees on false): one burst per call.
- **Flame going out** (`0x822cb910`): a p_com00 effect object (anim **5**, scale 1, fade 0.1 s, `0x822338e0` mode 1) at the flame position; Godot `FxSprite.spawn(.., 5, pos)` (plays once).
- All effects are stage children and free themselves (`buer_exe_test`: 5 s after the owner left nothing remains).

## Hit and death (step 8)
- vt+0x30 / vt+0x58: base. vt+0x84: speed and spin x 0.5, timer 0 (above). **OnDeath `0x822cb2c0`**: state **5**, timer 0, body part hidden, death part shown with **anim 3 once**, flame part shown, spark part hidden, base OnDeath (drops, EXP).
- **State 5** (`0x822cb5f8`, every update): until stopped: t += dt, **spin -= t x 0.05**, **speed -= t x 15 x 0.05** (`0x821c4528`), vel.x = dir x speed, angle -= dir x spin x dt; **stopped** when |speed| < 0.1 (`0x821037d8`) or the sign changed: speed = spin = t = 0, vel = 0, fall timer 0. **Flames**: flame timer += dt; **> (k + 1) x 0.1 s** (k = flames out, the timer reset each time: 0.1, 0.3, 0.6, 1.0, 1.5 s from the death) -> flame k off, puff, cue `SE_EN_FIRE_OUT`, k + 1. Wreck alpha `+0xf3e8` (255 from the ctor) -= dt x **45** (`0x821d8028`), applied as the death part colour alpha. When all flames are out and alpha < 1e-5 -> state 6, hidden, removed (about 5.7 s after the death). The ball keeps its wall reversal while dying.

## Sounds (step 9, CONFIRMED cue names from the strings; played by name through `0x825993b0`)
| cue | trigger | site |
|---|---|---|
| `SE_EN_BUEL_KOROGARU` | state 2 entry (the trigger) | `0x822ca1f8` |
| `SE_HIT_NN` | wall reversal | Think head |
| `SE_EN_FIRE_OUT` | each flame going out (death) | `0x822cb5f8` |

No Init / hit / death voice of its own (the generic hurt / death sounds are the base's).

## Open (INFERRED, roadmap lines in ENEMY_ROUTINES.md)
- The landing / slope block and the base wall / floor response; the exe angle sign; the spark part loop. **Not seen in play.** V should check: the player-side trigger (only when the player is on the side it travels to), no cooldown, and the 3 s fast roll.

## Routines (step 1)
Generated by `tools/enemy_routines.mjs buer`: class `buer`, factory 0x822c9678, ctor 0x822c93b8, vtable 0x821e2e70 (44 slots; base 0x821e1500 = enemy base). Status: FAITHFUL = read + replicated + tested, INFERRED = built, the guessed part named.

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822c9510 | 0x54 | node free | FAITHFUL (children free with the node; sparks / puffs are stage children and free themselves) |
| +0x8 | Load | 0x822c96c8 | 0x10c | `setup` | FAITHFUL (frame 0 body + flame / spark / death parts) |
| +0x10 | Driver | 0x822c9be0 | 0x78 | `_physics_process` (petrified hides flames) | FAITHFUL |
| +0x24 | Draw | 0x822cb098 | 0x1e0 | `_apply_view` | FAITHFUL; INFERRED: angle sign, spark part loop |
| +0x68 | Init | 0x822c97d8 | 0x408 | `_init_state` + `EXE_DROP` | FAITHFUL; INFERRED: wall probe lane |
| +0x70 | Think | 0x822c9c58 | 0x1440 | `_think` `_accel` `_fast` `_brake` `_death` `_reverse` | FAITHFUL; **not built: the landing / slope block** |
| +0x84 | Damaged but alive | 0x822cb278 | 0x48 | `_on_hit_alive` | FAITHFUL |
| +0x88 | OnDeath | 0x822cb2c0 | 0x110 | `_on_death` | FAITHFUL |

Class-private functions:

| function | Godot | status |
|---|---|---|
| 0x822c9510 / 0x822c9568 destructors | node free | FAITHFUL |
| 0x822c96c8 load / 0x822c97d8 Init / 0x822c9be0 driver | see above | FAITHFUL |
| 0x822c9c58 Think | `_think` | FAITHFUL except the slope block |
| 0x822cb098 Draw | `_apply_view` | FAITHFUL / INFERRED as above |
| 0x822cb278 / 0x822cb2c0 | `_on_hit_alive` / `_on_death` | FAITHFUL |
| 0x822cb3d0 flame records | `_update_flames` | FAITHFUL |
| 0x822cb5f8 death roll | `_death` | FAITHFUL |
| 0x822cb910 flame puff | `_puff` | FAITHFUL (p_com00 anim 5) |
| 0x822cba88 spark emitter | `_spark` + `BuerSpark` | FAITHFUL (ribbon class read; single burst INFERRED) |

Child object vtables: `0x821e0f78` spark ribbon particle (`BuerSpark` on `RibbonSpark`: FAITHFUL); the p_com00 effect object `0x821e08c8` (`FxSprite`, anim 5): FAITHFUL.
