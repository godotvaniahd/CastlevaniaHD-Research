# Dead Warrior (`halfh`)

Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`: ctor `0x823234f8`, load `0x823236c0`, Init `0x8232e910`, Think `0x82323778`, piece update `0x82324570`, OnDeath `0x82325678`, boxes `0x82325b20`, helpers) and `ppcd.py` listings where the vector lanes were lost; constants read from `default.pe`. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `halfh`). Godot: `godot/enemies/dead_warrior/enemy_dead_warrior.gd`; tests `godot/tests/enemies/dead_warrior_test.gd`, `halfh_spawn_test.gd`; render `godot/tests/tools/halfh_render.gd`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; base wall / floor response INFERRED)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02; body / lunge frames CONFIRMED; **2026-11-15 (Opus): the pieces read**: part vt+0x9c `0x8225c4c0` -> `0x823d5918` = the centre of the frame's first image part relative to the frame pivot (x negated for flip 2), vt+0xa0 = the draw offset `+0x74 / +0x76` = (-m bx, -by), so each piece's image centre sits on its part point and turns about it; the part point (vt+0x38) = the record offset rec (ctor (0, 0), moved only by the velocity) when mirrored, rec + (2 cxp, 0) when unmirrored (listing `0x82324dc4..0x82324e64`: rec.x - f28 x 2 x bx, f28 = -1, 2 = `0x821d8f38`), so the pieces burst from the object point instead of starting at their frame spots; floor probe and landing puffs at rec + (bx, by) (+5 px for the probe). Godot `_piece`, `dead_warrior_test`, render looked at)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **no projectile, nothing to break** (2026-11-02)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (all anims, both facings, lunge, death + 5 s) + effects-free-themselves test (2026-11-02; `halfh_render.gd` looked at)
- [x] 12. Tests pass (2026-11-02)
- [x] 13. Terrain and base hooks (BT-3, 2026-12-04): Init `0x82243b08(this, 0)` probes on `EnemyTerrain`, `+0x11d` = 1, base fall / landing / walls, own +5 airborne tail kept (`enemy_bt2_terrain_test`, `dead_warrior_test`, `base_terrain_render.gd dead_warrior`)|
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **11 ticked + 1 partial (step 4)**. Open lines: ENEMY_ROUTINES.md "Dead Warrior".

## Class (CONFIRMED)
- Name string `0x821e1750`, factory `0x82323670` (0xf5c0 bytes), ctor `0x823234f8`, vtable `0x821e42e8` (46 slots, 9 differ from the enemy base). EnemyParam row 39 (HP 25; name CONFIRMED, text 13). OPD `p_halfh.opd`: 30 frames, 3 anims, pivot (75, 67) on every frame (= the exe object position; the Godot position is that pivot, `origin_shift` -(75, 67)). The art **faces right**; the exe mirrors it for set.dat flag 1 (below). Frame 0 body box bottom = canvas 104, i.e. **37 px below the pivot** (the stage drop puts it on the floor).
- Anims: 0 `A_HALF0` (frames 0..4, never started by the exe), **1 `A_HALF1` gallop** (frames 5..9, 6 ticks each = 30 tick cycle), **2 `A_HALF2` skid** (frames 10..13, 4 / 4 / 4 / 8 ticks = 20 ticks). Frames 14..16 = the lunge pose, frames 17..29 = the 13 death pieces (no boxes).
- Load `0x823236c0`: base load, frame part `0x82242c88(this, 14)` (`+0xf8[0]`, hidden), then frame parts 17 .. 29 (`+0xf8[1..13]`, hidden). The body anim part is `+0x108[0]`.
- State `+0xf3a4`, sub `+0xf594`, dir `+0xf58c/90`, home `+0xf584/88`, timer `+0xf5a0`, skid speed `+0xf598`, dust counter `+0xf5a4`, footstep latches `+0xf5b9 / ba`, **armed `+0xf5bb`** (ctor 0), `+0xf5b0` (written by vt+0x84, read nowhere). Pieces: 13 records of 0x24 bytes from `+0xf3a8`.

## Spawn (step 2, CONFIRMED)
- set.dat param (vt+0x4c): not overridden (base). Facing vector `+0x78` = (-1, 0) for flag 0, (1, 0) for flag 1 (STAGES.md). **Init `0x8232e910`: `+0x78 < 0` -> both part lists unmirrored (`vt+0x70(0)`), else mirrored (`vt+0x70(2)`).** Because the art faces right, **flag 0 = faces and runs right, flag 1 = faces and runs left** (state 0 sets dir.x = -(+0x78)); the stage's usual facing (flag 1 = +1) is the opposite, so Godot `_init_state` inverts it. Init ends with `0x82243b08(this, 0)` (probe = frame 0 body box bottom - 1), no `+0x11d` write: **the generic first-frame drop**; Godot `StageObjects.EXE_DROP["halfh"] = 37` (box bottom below the pivot, ray from the pivot). Test `halfh_spawn_test` (all 3 + 2 set.dat warriors stand on the ground).
- Sound group: none (sounds by id, below). Stage 00_07 holds 3, 00_09 holds 2 (N and H).

## States (step 3, `+0xf3a4`; CONFIRMED unless tagged)
- **0 setup**: dir = (-(+0x78), 0) (= the facing), home = the part position, anim 1 (looped), state 1.
- **1 gallop**: timer += dt. Footstep **SE 0x62** at the body anim tick 10..19 (once) and at >= 20 (once), the latches `+0xf5b9 / ba` swap: two per 30 tick cycle. **vel.x = 240 x dir.x** (`0x821f8d80`; vel.y untouched). Turn (state 2) when the part x passes **home +- 70** in the direction of travel (lanes 70, the 1.5 lanes sit under an AND), or a wall cell is found at (x + 70 dir, y) (`0x823c2720 < 0`). **Lunge** (state 3, timer = 0, sub 0) when `rand(0, 20) == 0` (1 in 20 per update), **timer < 0.05 s (`0x821bfa40`) and armed (`+0xf5bb`)** and the player is in the box [0, 200] ahead x [-100, 100] about the part (`0x8224f0f8(200, -100, 100)`, same room). The timer is zeroed only when a skid finishes (state 2 sub 2), and the lunge never resets it: **he can only lunge in the first 3 updates after a turn, and never before his first turn** (armed). The flow after setting state 2 continues in the same update (no early return): a turn can be overridden by the lunge roll.
- **2 skid turn**: sub 0 clears the latches, **anim 2**, f = **240**, sub 1. Sub 1: dust roll (below) every update (`rand(2, 5)` against counter % 3, so one update in 3 with chance 1 in 3), vel = dir x f; f <= 0 -> **flip** (anim 1, both parts mirrored, dir.x = -dir.x), sub 2, counter 0; else f -= **12** per update (20 updates = the 20 tick anim). Sub 2: vel = dir x f; f >= 240 -> state 1, timer 0, sub 0, **armed**; else f += **48** per update (5 updates).
- **3 lunge**: sub 0 (latches cleared): timer += dt, vel = (dir.x x **200**, 0) (`0x821f8c40`); timer > **0.2** (`0x82103d38`) -> sub 1. Sub 1: **vel.y = -300** (`0x821d82c0`), **SE 0x61**, timer 0, sub 2. Sub 2: body anim part hidden, **frame part 0 shown**; timer += dt; frame **14** (<= 0.1 s), **15** (<= 0.2 s), **16** (> 0.2 s); on the ground (`0x82240348(this, 1, 0)` false) with vy >= 0 -> body shown, frame part hidden, dir.y = 0, state 1, sub 0 (timer not reset).
- **Think tail** (`0x82324498`): not on the ground -> **vel.y += 5 per update**, on top of the base fall (`g = +0xe8` = 1, `vy += 600 dt + pi T^2`, ENEMY_AI.md). Godot scales the 5 by dt x 60.
- **5 death** (below), **6**: invisible, `vt+0x44(this, 0)` (removed). No state 4.
- Base wall / floor response: Init `0x82243b08(this, 0)` registers the frame-0 box probes, `+0x11d` stays 1, so the base collision `0x82243ea8` does fall, landing and walls (BT-3 built 2026-12-04: `EnemyBase.exe_terrain`, `register_frame_box(0)`); the Think tail `vy += 5` per update while airborne is kept; death sets `+0x120` = 0 and vel 0.

## Draw (step 4)
- Body anim part and the frame part share the pivot (75, 67); both mirrored about it for facing left (Godot: `SpriteFlip` about 0, `art_dir = 1`). Frame 14..16 are drawn in place of the body during the lunge only. Depth: base enemy layer.
- **Pieces** (frames 17..29, `+0xf8[1..13]`): drawn where their frames sit on the canvas (each frame has its own ox / oy). The exe sets each piece's origin to `(-m x bx, -by)` (`vt+0xa0`, ints) with (bx, by) = `vt+0x9c(part, 0, flip)` and m = +1 mirrored / -1 unmirrored, so it turns about that point, and sets its position (`vt+0x38`) from the record offset. **Read 2026-11-15:** (bx, by) = the centre of the frame's image part relative to the pivot (x negated when mirrored), the draw offset centres the image on the part point, the part point = rec (mirrored) / rec + (2 cxp, 0) (unmirrored), rec = (0, 0) at the start: the pieces burst from the object point; spin angle += angvel x m x dt (m = +1 mirrored / -1 unmirrored).
- Piece colour: white, alpha 255 (never changed).

## Boxes (step 5, CONFIRMED structure)
- vt+0x9c `0x82325b20` is the base registration (generic): for every part of `+0x108` then `+0xf8` that is shown, its frame boxes with flags **0x40000009** (box 0, hurt + contact when it is the only box) and **0x40000001** (box 1, contact), power `+0xa8`. Hidden parts (the pieces, the body during the lunge) register nothing; none after removal. Godot `boxes()`: the body anim frame boxes, or frame 14 / 15 / 16 boxes during the lunge; box 0 = hurt, box 1 = contact (the generic OPD rule). Body box 0 per frame about (31 x 68), contact box 1 = the lance / hoof (20 x 5 at the front on frames 0..4, 12 x 12 low on the gallop frames 5..9, 16 x 16 .. 16 x 8 on the skid, 20 x 5 .. 21 x 10 on the lunge frames). Touching the body does not hurt (only box 1 does).
- No sensor rects other than the attack box above (a target test, not a registered box). vt+0xb0 `0x82325130` = the same target-in-box test as `0x8224f0f8` (+0xf57c / 80 = target) but unused by the Think.

## Shots and child objects (step 6, rule 9)
- **None.** No projectile, no owned object that the player could hit. Pieces and effects have no boxes. Breakable: not applicable (the lance is part of the body boxes).

## Effects (step 7, CONFIRMED values; positions INFERRED from the lane-lost vectors only where noted)
- **Skid dust** (vt+0xb4 `0x82324ef0`): p_com00 smoke `0x8222dd18` (anim 0x21, colour 0xffffff80) at (part.x + rand(-3, 3), part.y + **39** + rand(-3, 3)), life rand(0.2, 0.8), scale rand(0.1, 0.4) -> rand(0.6, 1.0), rise rand(16, 24). Godot `FxSprite.smoke`.
- **Death bursts** (OnDeath): three burst emitters `0x82228780` (`0x82325a28`, factory `0x8222e170` = p_com00 anim 6 + rand(0..3), once; same as the White Dragon) at part + (dir x 10, **+30**), (dir x 30, +15), (dir x 50, **-10**) (dir = +1 facing right), each **radius 15, 0.5 s, 20 objects**. Godot `FxBurst` + `FxSprite`.
- **Piece landing** (piece state 2): at the piece centre a burst emitter radius 3, 0.1 s, **3 sparks** (`0x82325398`: p_com00 `0x8222d4d0` type 0 = anim 0, velocity (0, -5), acceleration (0, -rand(100, 400))) and a second one radius 3, 0.1 s, **2 flame blobs** (`0x82325568` = `0x824970a0`, drift (rand(-1, 1), -rand(1, 3)) px per tick, colour 0xffcc7fcc, damping 1, fade delay 0 (ctor defaults)). Godot `FxBurst` + `FxSprite` / `FxBlob`.
- All effects are children of the stage, not of the enemy, and free themselves (`dead_warrior_test`: 5 s after the owner left nothing remains). INFERRED: the unit of the spark velocity (px per second, as for the Une).

## Hit and death (step 8)
- vt+0x30 hit received / vt+0x58 death request: base. vt+0x84 `0x82325660` (damaged but alive) only writes the byte `+0xf5b0` = 1 (read nowhere): **no hit reaction**. Godot `_on_hit_alive`.
- **OnDeath `0x82325678`**: base OnDeath (`0x82247990`), sub 0, counter 0, **state 5**, timer 0, `+0xf58c/90` = the velocity at death (kept for the pieces), the three fire bursts above; the 13 piece records start at state 0.
- **State 5**: sub 0: **SE 0xa8** and **SE 0xab** at the part; sub 1 (every update): fall timer `+0x120` = 0, **vel = 0** (the husk is frozen), body and frame part hidden, the 13 piece updates, timer += dt, > **2.0** (`0x821d8f38`) -> state 6 -> removed. Boxes only existed until the body was hidden (Godot: none once dead).
- **Piece** (`0x82324570`, record = state, offset x / y, angle, angvel, alpha, vy, factor): state 0 hide, factor = rand(5, 15) x 0.1, angvel = rand(10, 50) x 0.1; state 1 show, vy += **5** per update, angle += angvel x m x dt, x += vx x factor x dt, y += (vy_death x factor + vy) x dt; **floor probe `0x823c2d80` at the piece centre + 5 px below < 0 (inside the floor) -> state 2** (without a stage it never lands); state 2 the landing puffs, state 3 hidden for good. The drop `+0x20` byte is cleared in state 3.
- Drops, EXP, SPAWN removal: generic (`kill()` / `died`).

## Sounds (step 9, CONFIRMED ids; cue names from `tools/soundids.mjs`)
| id | cue | trigger | call site |
|---|---|---|---|
| 0x62 | SE_EN_D_TROOPER_UMAASHI (hoof) | gallop, anim ticks 10 and 20 of each cycle, at the part | Think state 1 via `0x82250ad8` |
| 0x61 | SE_EN_D_TROOPER_UMA (neigh) | lunge jump (sub 1) | `0x82599310` |
| 0xa8 | SE_EN_SKEL_SMALL_OUT | death sub 0 | Think state 5 via `0x82599310` |
| 0xab | SE_EN_FIRE_OUT | death sub 0 | `0x82599310` |

## Open (INFERRED, roadmap lines in ENEMY_ROUTINES.md)
- Piece anchor / origin / spin sign, the unmirrored position branch (step 4, partial); base wall / floor probes; spark velocity unit; the effect emitter's `vt+0x38(5)`.
- **Not seen in play.** The attack gating (lunge only right after a turn) is read as written; V should confirm it feels like the game.

## Routines (step 1)
Generated by `tools/enemy_routines.mjs halfh`: class `halfh`, factory 0x82323670, ctor 0x823234f8, vtable 0x821e42e8 (46 slots; base 0x821e1500 = enemy base). Status: FAITHFUL = read + replicated + tested, INFERRED = built, the guessed part named.

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82323618 | 0x58 | node free | FAITHFUL (children free with the node; effects are stage children and free themselves) |
| +0x8 | Load | 0x823236c0 | 0xb8 | `setup` | FAITHFUL (frame parts 14, 17..29 hidden) |
| +0x68 | Init | 0x8232e910 | 0x2bc | `_init_state` + `EXE_DROP` | FAITHFUL (mirror = inverted facing, first-frame drop) |
| +0x70 | Think | 0x82323778 | 0xdf4 | `_think` `_walk` `_turn` `_lunge` `_death` | FAITHFUL; INFERRED: base wall / floor response |
| +0x84 | Damaged but alive | 0x82325660 | 0x14 | `_on_hit_alive` | FAITHFUL |
| +0x88 | OnDeath | 0x82325678 | 0x3ac | `_on_death` | FAITHFUL |
| +0x9c | Register boxes | 0x82325b20 | 0xf00 | `boxes` `hurt_boxes` `contact_boxes` | FAITHFUL (generic rule) |
| +0xb0 | slot b0 (target in box) | 0x82325130 | 0x268 | `in_box` (same as `0x8224f0f8`) | FAITHFUL (unused by Think) |
| +0xb4 | slot b4 (skid dust) | 0x82324ef0 | 0x240 | `_dust` | FAITHFUL |

Class-private functions:

| function | Godot | status |
|---|---|---|
| 0x82323618 / 0x823236c0 / 0x8232e910 / 0x82323778 | see above | FAITHFUL |
| 0x82324570 piece update | `_piece` | FAITHFUL values; INFERRED anchor / spin sign / unmirrored position |
| 0x82324ef0 skid dust | `_dust` | FAITHFUL |
| 0x82325130 target in box | `in_box` | FAITHFUL |
| 0x82325398 spark factory | `_piece_puffs` (sparks) | FAITHFUL; INFERRED velocity unit |
| 0x82325480 / 0x82325568 blob emitter + factory | `_piece_puffs` (blobs) | FAITHFUL |
| 0x82325660 | `_on_hit_alive` | FAITHFUL |
| 0x82325678 OnDeath, 0x82325a28 burst emitter (the 3 death fires) | `_on_death` | FAITHFUL |
| 0x82325b20 boxes | `boxes` | FAITHFUL |

Child object vtables: `0x821e0810` burst emitter (`FxBurst`, EFFECTS.md), `0x821e10ac` / `0x821e10c0` hit-region classes of the box registration (generic, `HitCheck`): FAITHFUL.
