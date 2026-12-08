# Nova Skeleton (`YA_SK7`)

Enemy class from the exe's spawner table (factory `0x822ea428`, ctor `0x822ea160`, vtable `0x821e3998`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4 (`re/xe_decompiled.c`: Load `0x822ea478`, Init `0x822ea548`, Driver `0x822ea628`, Aux `0x822ea730`, Think `0x822ea9c0`, OnDeath `0x822eb650`, helpers `0x822ebb20..0x822ecbf0`, spell cast `0x822ec610`; the Think itself is read from the `ppcd.py` + `vmx128.mjs` listing, because the decompile drops its `bdz` state chain and shows only states 0 / 8), constants from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md). Godot: `godot/enemies/nova_skeleton/enemy_nova_skeleton.gd` (rebuilt 2026-11-09), test `tests/enemies/nova_skeleton_exe_test.gd`.

> **Naming check (2026-10-31):** `godot/enemies/skeleton_gunman/` is **not** this class; it is `fu_sg` (Skeleton Gunman). YA_SK7 = Nova Skeleton (EnemyParam row 40, HP 36, `godot/assets/enemies/ya_sk7`). Stages: 00_03 9 / 10, 00_04 14 / 14, 00_07 2 / 2, 00_08 6 / 6, 00_09 5 / 8.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-09)
- [x] 2. Spawn: set.dat param (none), Load (walk direction rand(0, 100) < 50 -> +1), Init (facing from the set.dat flip, frame part 0x17 hidden, drop `0x82243b08(this, 0)`), placed in 00_03 / 00_04 / 00_07 / 00_08 / 00_09. **Terrain step built 2026-11-22 (V play report: standing in the air; Sonnet, fix list SK7-1..6):** the drop call also registers the terrain probes and turns on the per-update base collision with gravity (section "Terrain"); `EnemyTerrain` wired like the Cave Troll (`_physics_process` mover -> Think -> resolve, `staged` set by StageObjects, air time reset at the cast entry / `_go_idle` / OnDeath); `nova_skeleton_terrain_test` (00_04: all 14 placements on the floor after 2 updates, walks off the (3280, 879) platform and lands, stops at a wall). Render (`nova_skeleton_render.gd`, no hit map there) looked at: standing on its floor, death pieces fall from the body
- [x] 3. State machine: all ten states read from the listing (2026-11-09): idle / wake / walk / cast / beam / hop / pause / die, every constant (the earlier "attack / hop states 2..7 are VMX-truncated" was the decompile losing a `bdz` chain, not VMX); co-op / online branches (`0x8243f6d0`, net messages) not built
- [x] 4. Draw: one body part, pivot (69, 77) (the Godot position is the feet, 19 px lower), mirror about the pivot, five-piece frame 23 for the death; 2026-11-14 (Opus): the base draw `0x82241ba0` read: no alpha / colour change; while `+0x94` (base ctor 1, the class never clears it) each part of the lists `+0xf8` then `+0x108` draws at its own depth + id (`+6`) x 0.001 + i x 0.001 and gets it back after; with `+0x24c` set (dying) only vt+0xa8 draws the piece list. Godot: one sprite, instance order = tree order (as every enemy)
- [x] 5. Boxes: body box 8 x 37 per frame = hurt + contact, power ATK (base registration, no override), none while dying
- [x] 6. Shots and child objects: the spell glyph `0x82230150` kind 3 (`EnemyMazeSpell`, the maze's object; kind 3 = Nitesco row, rarity 3) and the Nitesco beam `0x8250c130` (`EnemyGlyphShot`, length 100 for a non-player owner); **rule 9: the beam is NOT breakable** (Init `0x8250c350` stores `0x82533088(3, 3, ...)` without bit 8; the earlier "breakable" claim was wrong); the glyph has no hit region
- [x] 7. Effects: the death pieces (frame 23, five parts, shared scatter `0x82247d00` with the Skeleton's maths: turn `k x frand(0.26, 0.52)`, speed `+0x1cc x frand(0.5, 1.2)`, spin `frand(2 pi, 3 pi)`, restitution 0.5, gravity 400, linear fade over 2 s) built; 2026-11-14 (Opus): `0x8222ada8` is the turn's rotation matrix (no start offset, built as `u.rotated`), the hit inputs are the attack's (`+0x1b4` = unit(region vector) or unit(victim - attacker), `+0x1cc` = knock speed; `HitCheck.mark_attack`), no zero-knock branch here (unlike the Skeleton: `+0x1cc` 0 leaves the pieces in place, listing `0x822eb9bc`), spin sign fixed to the Godot convention (exe negative when vx > 0)
- [x] 8. Hit and death: damaged slot `0x822eb638` sets the awake latch, OnDeath `0x822eb650` read, state 8 fade, nothing frees the object (the state 9 does nothing; `+0x1d2` is set at the kill: `EnemyBase.killed`, zone wait from the kill)
- [x] 9. Sounds: the Think / Aux / helpers call no sound function (CONFIRMED by the call list of the listing); only OnDeath plays SE 0xa8 (`SE_EN_SKEL_SMALL_OUT`, `0x82599310(0xa8, part point)`); the glyph (SE 0x181 / 0x180) and the beam (SE 0xcf at its start) bring their own
- [x] 10. Docs: values tagged here, FACTS.md, every INFERRED has a roadmap line (ENEMY_ROUTINES.md "Nova Skeleton")
- [x] 11. Render looked at (`nova_skeleton_render.gd` 2026-11-09: both facings asleep, wake, the cast with the kind-3 glyph, the Nitesco beam left and right, death with 60 damage (pieces on the floor) and 5 s later: nothing left) + effects-free test (owner removal frees the pieces; the glyph and beam free themselves)
- [x] 12. Tests pass (`nova_skeleton_exe_test`)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): on the shared base path (ENEMY_AI table: done; SK7-1..6 built 2026-11-22): Init `0x82243b08(0)`, `EnemyTerrain`; vt+0xa4 is the base stub (pieces only bounce)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Class (CONFIRMED)
- EnemyParam row 40: HP **36**, ATK **17** (`o0e`), name "Nova Skeleton". `p_ya_sk7.opd`: 5 anims: **0 `A_SK7_WALK`** (frames 0..5, 30 ticks), **1 `A_SK7_AT1`** (the cast, 93 ticks), **2 `A_SK7_AT2`** (after the beam, 84), **3 `A_SK7_JUMP`** (74), **4 `A_SK7_TAIKI`** (the idle, 36: frames 0, 26, 27, 26, 0; not an appear / vanish). Body frames have one box **8 x 37 at (64, 59)**, pivot (69, 77) = 19 px above the feet. Art faces LEFT, mode 0 = left / 2 = right. Frame 23 `SKEL7_17` (5 parts) is the death frame (Load `0x82242c88(this, 0x17)`).
- Fields: state `+0xf444`, direction `+0xf448` (x, y = 0), speed `+0xf450` = 60 (ctor `0x821c3000`), timer `+0xf454`, glyph handle `+0xf45c`, target handle `+0xf490` (Driver: `+0x2c`), flags `+0xf458` (turn forced, written only online), `+0xf459` (cast armed), `+0xf460` (awake latch), `+0xf461` (absorber valid, Aux), `+0xf467` (glyph was absorbed), `+0xf484` / `+0xf485` / `+0xf487` (online sync), `+0xf48c` (cooldown, 0 offline), `+0xf494` (beam flag), room `+0xe4`.

## Spawn (step 2)
- No set.dat param. **Load `0x822ea478`**: the frame part 0x17 (death pieces), `+0xf448` = +1 when `rand(0, 100) < 50` else -1 (the world walk direction before the first distance test, not the facing). **Init `0x822ea548`**: drop `0x82243b08(this, 0)` (body box bottom, like the Skeleton: `EXE_DROP`), part mode = 2 (right) when the flip scalar `+0x78` >= 0 else 0, the pieces part hidden. Driver `0x822ea628`: offline `+0xf490 = +0x2c` (the nearest player).

## Terrain (V play report 2026-11-22 "standing in the air", Opus; CONFIRMED)
- **The probes:** Init's `0x82243b08(this, 0)` (decompile `0x82243b08`) takes box 0 of OPD frame 0 from the body part through vt+0xe4 `0x8225d078` -> `0x823d34e0` with the part's mode at that moment as the flip (`param_1[0xc] & 0xff`); Init writes the mode only after the call, so the box is the unflipped one: canvas (64, 59, w 8, h 37) - pivot (69, 77) = **rect (-5, -18, 3, 19)** (left, top, right, bottom; `0x823d34e0` returns x0, y0, x0 + w, y0 + h) about the exe point. `0x82243b90` turns it into the probe lists (EnemyTerrain.register_rect): head (-1, -17); feet (-1, 18), (-4, 18), (4, 18); walls (4, 15), (4, -1), (4, -17) (n = int((37 - 4) / 16) = 2); and it sets **`+0x125` = 1**. The feet are 1 px above the Godot feet (19 px below the pivot).
- **Base collision every update:** the base Tick `0x822417e0` calls Think (vt+0x70) and then `0x82243ea8` whenever `+0x125` is set. The class never writes `+0x11d`, `+0x125`, `+0x126` or `+0xe8` (listing of `0x822ea160..0x822ecc94`: no store to those offsets), so the base ctor `0x8223fbb0` values stay: **gravity on (`+0x11d` = 1)**, g = 1. In `0x82243ea8` the feet probes test `0x823c2d80` at (x + fx, y + fy + 1); none on the floor -> airborne (`+0x126` = 1) and, with `+0x11d`, vy += g (600 dt + 0.4 T^2), T = `+0x120` += dt (the listing constant, ENEMY_ROUTINES "Base fall"); on the floor: snap to the surface, vy = 0 and T = 0 on the landing update; the wall probes push it out sideways (sets `+0x115`, which this class never reads: it keeps walking into the wall); the head probe pushes it down.
- **Order per update (base update `0x82241300`, its tail):** target `0x822438f0`, Move vt+0x74 `0x82241f10` (pos += v dt, step capped at 8 px per 1/60 s), Aux vt+0x6c; then Tick: Think, then `0x82243ea8`. Same order as the Cave Troll (`enemy_cave_troll.gd` `_physics_process` / `_terrain_step`).
- **The class resets the air time with every stop:** the stores `stfs 0, 0x120(r31)` next to the zero-velocity store at `0x822eae18` (walk -> cast), `0x822eaf0c` (go idle `0x822eaf10`), `0x822eb434` (state 7 without a target -> go idle) and `0x822eb6a4` (OnDeath). The walk / wake velocity writes (`0x822eabd4`, `0x822eafdc`) set vy = 0 without touching T.
- **So in the exe** it walks off a ledge (no edge stop: keep-distance can walk it backwards off a platform), falls under gravity and lands on the floor below; a spawn whose 100 px drop ray misses (`y += 100 - P`) keeps falling on the next updates; it cannot walk through a wall.
- **Godot before the fix (repro 2026-11-22, scratch script):** `EnemyNovaSkeleton` has no `on_ground` / `ground_follow` / `land_sweep` / terrain, so EnemyBase does `position += vel * dt` with vy always 0. 00_04: the skeletons at set.dat (3280, 879), (4164, 2559) and (3632, 2975) stand on short platforms (65 / 129 / 67 px of floor); walking away from a near player they leave the floor and stay at the same y, 32..160 px above the next floor (V's screenshot). Same at 00_03 / 00_07 / 00_08 / 00_09, and three 00_08 placements ((2112, 1615), (3620, 1839), (1984, 639)) already hang 21..298 px in the air after the spawn drop (ray miss). The walk also passes through walls.

### Fix list SK7 (Sonnet; from this section only)
- **SK7-1 terrain object.** In `enemy_nova_skeleton.gd` add `var terrain := EnemyTerrain.new()`, `const BODY_RECT := [-5, -18, 3, 19]`, `var grav := true`, `var grounded := false`, `var _prev_pt := Vector2.INF`, `var staged := false`. In `_init_state()`: if not staged `_snap_floor()`; `terrain.g = 1.0`; `terrain.register_rect(-5, -18, 3, 19)`; `fall_t = 0.0`; `_prev_pt = Vector2.INF`. Copy the Cave Troll wiring (`enemy_cave_troll.gd` lines ~102..132): override `_physics_process(dt)`: `own_move = true`, d = min(dt, Player.DT_MAX); if running (not removed, not puppet, active, not petrified): `_ensure_init()`, `terrain.pos = _pt()`, `terrain.vel = vel`, `terrain.movable = true`, `terrain.move(d)`, `position = terrain.pos - Vector2(0, -FEET_BELOW)`; `super(dt)` (Think); then `_terrain_step(d)` exactly as the Cave Troll's with `_pt()` for `body()` and `Vector2(0, -FEET_BELOW)` for BODY (terrain works on the exe point = feet - 19). Keep running the step in the death state (the exe keeps `+0x125` while the object is visible; vel is 0, the top-level pieces are not moved).
- **SK7-2 staged spawn.** `stage_objects.gd` `_add_static_enemy`: in the `if e is EnemyNovaSkeleton:` branch add `e.staged = true` (the stage already runs the exe first-frame drop with `EXE_DROP["YA_SK7"] = 0`). Do not add `on_ground` / `land_sweep`.
- **SK7-3 air-time resets.** Set `fall_t = 0.0` (the terrain's `air_t` comes from it) wherever the exe stores 0 to `+0x120`: the walk -> cast branch of `_s_walk` (with `vel = Vector2.ZERO`), `_go_idle()` (also reached from the no-target branch of `_s_pause`), `_on_death()`. `_walk_vel()` keeps writing vy = 0 and leaves `fall_t` alone.
- **SK7-4 test** `tests/enemies/nova_skeleton_terrain_test.gd` (headless, stage 00_04 loaded like `buer_spawn_test.gd`): (a) for every YA_SK7 placement of 00_04 spawned through StageObjects, after 2 updates the feet are on the floor (gap 0 / 1) or vel.y > 0; (b) the (3280, 879) skeleton forced into S_WALK with `failed = true`, the player 30 px on the other side each update, walking for 6 s: it ends on a floor (gap <= 1 below the feet) at a y greater than 880 (its platform), never in a solid tile (feet - 10 not solid); (c) on the same 00_04 map, a skeleton put on the floor of the (3504, 2143) placement and walked toward the nearest wall the test finds by scanning the hit map along x (`hit.solid(x, feet - 10)`): it stops at the wall (x stops changing, `terrain.wall_hit` true) and no body probe is inside a tile; (d) `fall_t` is 0 after the cast entry and after `_go_idle()`. Also re-run `nova_skeleton_exe_test` and `chapter1_spawn_drop_test` (its `ya_skl` cases are not touched, check that the YA_SK7 cases still pass).
- **SK7-5 render.** Re-run `tests/tools/nova_skeleton_render.gd` (both facings, wake, cast, beam both ways, death + 5 s) and look at it: the skeleton stands on its floor in every frame and the death pieces still fall from the body.
- **SK7-6 docs.** Tick step 2 here (replace the "Partial" note with "terrain step built 2026-11-xx"), FACTS "Nova Skeleton" line (already corrected 2026-11-22), the ENEMY_ROUTINES line closed.
- Other classes with the same gap (they call `0x82243b08` / `0x82243b90` / `0x82243ac0`, i.e. `+0x125` = 1, but Godot gives them neither `land_sweep` nor EnemyTerrain) are not part of this list: see ENEMY_ROUTINES "Base terrain audit" (2026-11-22).

## State machine (step 3; CONFIRMED from the listing `0x822ea9c0..0x822eb634`)
Helpers: **face** `0x822ebdd8` (mode 2 when the target x > own x else 0; true when it changed); **keep distance** `0x822ebef0` (|dx| <= 70 `0x821c4510`: direction = against the facing, |dx| >= 130 `0x821c9014`: along it, between: unchanged, returns false); **box** `0x822ebb20(l, r, u, d)` (target body centre inside [x - l, x + r] x [y - u, y + d] of the part point); **can cast** `0x822ebd18` (offline: timer >= 3.5 `0x821ca2ac` and box (130, 130, 60, 1)); velocity = `(+0xf448, +0xf44c) x +0xf450` = (+-60, 0) written by the states (an 8-byte `std` to `+0x80`: every write also sets vy = 0); no ledge test of its own, but the base terrain step falls / lands / pushes it out of walls every update (section "Terrain"; corrected 2026-11-22, this line said "no gravity" before). "Loop end" = sprite `+0x4a` == 0 (the exe returns while it is non-zero: the flag is set by every anim restart and cleared on the wrap).
- **0**: anim 4 (loop) -> 1.
- **1 asleep**: only at a loop end of anim 4 and with a target: without the latch `+0xf460` (set by a hit) the target must be in the spawn room `+0xe4` and in box (250, 250, 100, 100); then timer = 3.5, face, keep distance, vel = dir x 60, anim 0 -> 3.
- **2 idle** (target lost): same at a loop end of anim 4 with the box only (no latch, no room), timer = 0 -> 3.
- **3 walk**: timer += dt; offline `+0xf459` = 1 once the can-cast test passes (the arm persists until used); **only at a loop end of the walk anim (30 ticks)**: armed and `+0xf467` clear -> vel 0, anim 1, the glyph at (x, y - 50) of the part point, arm cleared -> 4; else no target -> vel 0, anim 4, state 2; else face, and when the distance rule changed the direction, vel = dir x 60.
- **4 cast**: whenever anim 1 ended it restarts forced at 1.33467 s (`0x821dfff8`, the held pose); a vanished glyph -> 7; the absorber (a player whose DLL `vt+0x254` is true = Shanoa holding Up, within 400 px) is written into the glyph each update; glyph result 4 (done) -> glyph released, anim 2, beam flag `+0xf494` -> 5; result 3 (absorbed) -> `+0xf467` = 1 (never casts again), glyph released, anim 3 -> 6.
- **5**: anim 2 ended -> anim 3 -> 6. **6**: anim 3 ended -> 7. **7**: the cooldown `+0xf48c` is 0 offline, so at once: timer = 0, no target -> idle (2), else face + keep distance + vel + anim 0 -> 3 (the next cast needs the timer back at 3.5 s).
- **8** (death): see Hit and death. **9**: nothing.

## Draw and boxes (steps 4, 5)
- Base draw `0x82241ba0` (one body part, pivot (69, 77), mirrored about the pivot x; depth = part depth + id x 0.001 + i x 0.001 while `+0x94`, no alpha change; dying: vt+0xa8 draws the piece list). Boxes: base registration `0x82245af8`, the one 8 x 37 box = hurt + contact, power ATK; none in state 8 (the body part is hidden).

## Shots (step 6, rule 9)
- **Spell glyph** (`0x822ec610` -> `0x82230150(phase, mem, rand, &point, 3)`, then `vt+0x38(5)`, byte `+0x5a` = the sprite mode): the maze's spell object with kind 3 (frame `a003` of `p_glyph00`, learn item 2061 + 3 = 2064 Nitesco, rarity row 3). Its own SEs 0x181 / 0x180 and the Shanoa absorb are `EnemyMazeSpell` (maze.md). No hit region.
- **Nitesco beam** (Aux `0x822ea730` -> `0x8250c098(owner, &point, left, &zero, 0, 0, 0)` -> ctor `0x8250c130`, vtable `0x821ee0c0`, init `0x8250c350`, state `0x8250c730`, box `0x8250daa0`, sprite `ram0b`): the point is the part point + (+-16, -12) (`0x821bdd38`, `0x821bf80c`), length 100 (`0x8250c350`: 60 + 7.5 x type, but 100 `0x821c4464` when the owner's object flag bit 1 is clear = not a player), hit flags `0x82533088(3, 3, ...)` without bit 8 = **not breakable** (CONFIRMED), power the owner's ATK (INFERRED, as the maze glyphs). The beam grows and fades like Shanoa's (attacks/glyph/nitesco.md); SE 0xcf at its start. Godot: `EnemyGlyphShot` with glyph id 2064 (`_beam_len` = 100).

## Hit and death (steps 7, 8)
- Damaged but alive (vt+0x84 `0x822eb638`): `+0xf460` = 1 (the awake latch).
- **OnDeath `0x822eb650`**: base `0x82247990`, SE 0xa8 at the part point, vel 0, body hidden, the frame-23 part list shown, the glyph released, **every one of the 5 pieces** launched by `0x82247d00`: u = unit hit direction (`+0x1b4`), turned by `k x frand(0.26, 0.52)` (`0x821c4474` / `0x821d87a4`; against the sign of u.x: negative turn when u.x > 0, `0x821e01c8` / `0x821e01cc`; k = 0.5 when u.y > 0 else 1), speed = hit power (`+0x1cc`) x frand(0.5, 1.2) (`0x82103838` / `0x821c0710`), spin frand(2 pi, 3 pi) (`0x821df6c0` / `0x821dfe6c`) against the sign of the piece's vx, restitution 0.5, delay 0; `+0xf354` = 400 (gravity of the part integrator `0x82247fd0`), timer 0, state 8.
- **State 8** (`0x822eb4dc`): the glyph handle is released; timer += dt; the pieces' alpha = (1 - clamp(timer x 0.5)) x 255 (`0x82247f68`); at 2.0 s the piece part is hidden and the state becomes 9. No code frees the object (`+0x1d2` is set at the kill by the base hit handler `0x82246df0`; the zone wait counts from there).

## Sounds (step 9)
- OnDeath only: SE 0xa8 (`SE_EN_SKEL_SMALL_OUT`). No walk / attack cue exists in the class (no call in Think, Aux or the helpers).

## Routines (checked 2026-11-09)
Status of every row (the generated lists keep their addresses): **FAITHFUL** (read from the listing, built, tested): dtor `0x822ea338` (frees the glyph handle), Load `0x822ea478`, Init `0x822ea548`, Driver `0x822ea628` (offline), Aux `0x822ea730` (beam point; online `0x822ec740` not built), Think `0x822ea9c0` (all ten states), damaged `0x822eb638`, OnDeath `0x822eb650` (hit inputs from the attack since 2026-11-14), helpers `0x822ebb20` / `0x822ebd18` / `0x822ebdd8` / `0x822ebef0` / `0x822ec240` / `0x822ec610`. **NOT BUILT (online only)**: Net sync `0x822ec970`, `0x822ecbf0`, the `0x8243f6d0` branches of Think / Driver / helpers. **Child objects**: the glyph `0x82230150` (`EnemyMazeSpell`, maze.md) and the beam `0x8250c130` (`EnemyGlyphShot`, attacks/glyph/nitesco.md; beam length for a non-player owner CONFIRMED 100, damage = owner ATK INFERRED).

Generated by `tools/enemy_routines.mjs YA_SK7`: class `YA_SK7`, factory 0x822ea428, ctor 0x822ea160, vtable 0x821e3998 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822ea338 | 0xf0 |  | |
| +0x8 | Load (sprites, sound groups) | 0x822ea478 | 0xcc |  | |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x822ea628 | 0x108 |  | |
| +0x68 | Init | 0x822ea548 | 0xe0 |  | |
| +0x6c | Aux update (shots, parts) | 0x822ea730 | 0x28c |  | |
| +0x70 | Think | 0x822ea9c0 | 0xc74 |  | |
| +0x80 | Net sync | 0x822ec970 | 0x280 |  | |
| +0x84 | Damaged but alive | 0x822eb638 | ~0x14 |  | |
| +0x88 | OnDeath | 0x822eb650 | 0x4cc |  | |

Class-private functions reached from the slots (18; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x822ea338 | 0xf0 | +0x0 |  |  |
| 0x822ea478 | 0xcc | +0x8 |  |  |
| 0x822ea548 | 0xe0 | +0x68 |  |  |
| 0x822ea628 | 0x108 | +0x10 | 0x822ec0d0 |  |
| 0x822ea730 | 0x28c | +0x6c | 0x822ec740 |  |
| 0x822ea9c0 | 0xc74 | +0x70 | 0x822ebb20 0x822ebdd8 0x822ebef0 0x822ebd18 0x822ec610 0x822ec240 ... |  |
| 0x822eb638 | ~0x14 | +0x84 |  |  |
| 0x822eb650 | 0x4cc | +0x88 |  |  |
| 0x822ebb20 | 0x1f8 | +0x70 |  |  |
| 0x822ebd18 | 0xc0 | +0x70 | 0x822ebb20 |  |
| 0x822ebdd8 | 0x118 | +0x70 |  |  |
| 0x822ebef0 | 0x1e0 | +0x70 |  |  |
| 0x822ec0d0 | 0x170 | +0x10 |  |  |
| 0x822ec240 | 0x3cc | +0x70 |  |  |
| 0x822ec610 | 0x12c | +0x70 |  |  |
| 0x822ec740 | 0x22c | +0x6c |  |  |
| 0x822ec970 | 0x280 | +0x80 |  |  |
| 0x822ecbf0 | 0xa4 | +0x70 |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|

Shared helpers called (not walked; most-used first):

0x822400e0(8) 0x8243f6d0(6) 0x82441b00(5) 0x82441f48(5) 0x8224f358(5) 0x82232ba0(4) 0x82440f20(4) 0x82441518(3) 0x82440ec0(3) 0x82440e68(2) 0x82441b70(2) 0x8245cd58(2) 0x8245cce8(2) 0x82872dfc(2) 0x82872dec(2) 0x825fc6d0(1) 0x82241df0(1) 0x825fc588(1) 0x82240b88(1) 0x82242c88(1) 0x825c08c8(1) 0x82240cb0(1) 0x82243b08(1) 0x8250c098(1) 0x8225cec0(1) 0x823c3150(1) 0x82247f68(1) 0x82247990(1) 0x82599310(1) 0x825c0958(1) 0x82454930(1) 0x8222ada8(1) 0x82247d00(1) 0x825c09a8(1) 0x82230150(1) 0x822328e8(1) 0x82448730(1)
