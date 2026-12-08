# Witch (`majo`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile of the ctor, Init, vt+0x6c, Think `0x822e7fd0`, the state set `0x822e8028`, the state functions, vt+0x84 (`ppcdis`) and OnDeath; constants and cue strings read from the PE image; 2026-10-30, re-read for the enemy checklist 2026-11-02 (Load, base update drop, boxes `0x82245af8`, heal `0x822e8c18`, death `0x822e9158`, the two smoke blocks). Tags as in ENEMY_AI.md. Godot (built 2026-10-30, checklist 2026-11-02): `godot/enemies/witch/enemy_witch.gd` (`EnemyWitch`), orb `enemy_energy_flow.gd` (`EnemyEnergyFlow`, a `CharlotteEnergyFlow`), test `tests/enemies/witch_test.gd` and `tests/enemies/witch_exe_test.gd`, render `tests/tools/majo_render.gd`. Placed by `StageObjects.STATIC_CLASSES` (00_05 4, 00_08 2).

Its pick weights and timers are its own; nothing taken from it.

## Class (CONFIRMED)
- Factory `0x822e7da0` (0xf3fc), ctor `0x822e7c28` (name `0x821e1798`; preloads Charlotte's Heal and Energy Flow data `0x82507790`, `0x82506150`), vtable `0x821e38a0`. Slots (dumped from the PE image 2026-11-02): +0x00 dtor `0x822e7d48`, +0x08 Load `0x82347750` (a single `b 0x82240b88`, the base part loader), +0x10 driver `0x822e7ea8` (base update `0x82240cb0`), +0x24 draw `0x82241ba0` (base), +0x30 hit `0x82247978` (base), +0x4c set.dat param `0x825f4170` (stub = no param), +0x58 death request `0x825f4170` (stub), +0x5c `0x822404d8`, +0x68 Init `0x822e7df0`, +0x6c `0x822e7eb0` (spawns the spells), +0x70 Think `0x822e7fd0`, +0x74 Move `0x82241f10` (base), +0x84 `0x822e9878`, +0x88 OnDeath `0x822e98a0`, +0x9c boxes `0x82245af8` (base), +0xac `0x82247fd0`.
- EnemyParam row 26 (HP 23). OPD `majo` 34 frames, 4 anims: 0 float (loop), 1 cast, 2 turn, 3 death. Frame 0 is the orb (the cat); every frame pivot is (0, 0).

## Spawn (checklist 2, 2026-11-02)
- No set.dat param (vt+0x4c is the base stub). Load = base `0x82240b88` (the vtable slot is `b 0x82240b88`): loads the OPD parts from the name. It does **not** register a drop-to-floor probe (no `0x82243b08` / `0x82243b90` call anywhere in the class), so the base first-frame drop (`0x82240cb0`, gated on the floor-probe count `+0x1b0` != 0) never runs: **the witch hovers at the set.dat point, no floor drop**.
- Init `0x822e7df0` (CONFIRMED): plays anim `+0xf3b4` (0) via `0x8225cec0(0, part, anim, 1, 1, 1)`; per-part depth part vt+0x78 = (u16 enemy+6) x 0.001 + `0x82920298` (a runtime global, not applied); part vt+0xb0(5) = render layer 5 (in front of the players). **No facing / y write**: the facing stays the part's default flag 0 (art faces left) until the turn block in `0x822e8028` sets it, whatever the set.dat flip is (5 of the 6 stage placements have flip 1). Godot `EnemyWitch._init_state` sets `facing = -1` for that. Sound group: none (SEs by id).

## Draw (checklist 4, 2026-11-02)
- vt+0x24 `0x82241ba0` (base): walks the part lists `+0xf8` then `+0x108`, draws each part at its part point; a per-part depth is added when the base draw-flag `+0x94` is set (base ctor sets it), then part vt+0x0c draws. The part flip flag lives at part+0x30 (part vt+0x70 `0x8225c258` writes it, vt+0x74 `0x8223f9c8` reads it): 0 = normal (art faces left), 2 = horizontal mirror (faces right), 1 = vertical flip. The `0x822e8028` turn block sets 2 / 0 via vt+0x70.
- The exe mirrors about the part point = the OPD pivot; every `p_majo` frame pivot is (0, 0), so `EnemyWitch._pivot_x()` returns 0.0 (the same precedent as axe_am). `art_dir` stays -1.

## Boxes (checklist 5, 2026-11-02)
- vt+0x9c `0x82245af8` (base). Per shown part: count = part vt+0xe8; **count > 1** -> box 0 = `0x40000008` (body), box 1 = `0x40000001` (contact), index >= 2 never read, the part loop breaks; **count <= 1** -> `0x40000009` (body + contact). Power = ATK `+0xa8`, knock `+0x208`. The contact bit 0 is cleared only while `+0x1d0` == 0; the base ctor sets `+0x1d0 = 1` (`0x8223fda0` `stb r28,0x1d0`, r28 = 1; the decompile drops this store), so the contact box keeps bit 0 and **the witch hurts on touch at ATK**. Coordinates = part point + frame box (the exe does not mirror the registration; Godot mirrors about `_pivot_x()`, hence pivot 0).
- The slot is called every update while `+0x117` (active) and not removed; `Function_82242798` is the "parts still loading" test (part vt+0x28), **not** a dead test, so the death frames 28..33 (one 24x24 box at (-12, -24)) **do** register body + contact while dying. The old `EnemyWitch.hurt_boxes`/`contact_boxes` death override was removed.
- OPD boxes: frame 0 = orb (-8, -8, 16, 16); 1..4 none; 5 = [broom (-22, -21, 44, 8), torso (-13, -44, 20, 40)] (**reversed**: box 0 = broom = body, box 1 = torso = contact); 6..14 = [torso, broom]; 15..20 = torso only; 21 = [torso, broom]; 22/23 = torso only; 24..27 = [torso, broom]; 28..33 = [(-12, -24, 24, 24)]. So 2-box frames: body = torso, contact = broom (frame 5 the other way); 1-box frames: body + contact.

## States (`+0xf3a4`; requested `+0xf3a8`; sub `+0xf3ac`)
- Every frame in states 0..3: velocity = heading `+0xf3c8` x speed `+0xf3d4` (x and y both scaled, CONFIRMED from `0x822e8900`). A broom sparkle (`0x822e9a10`, 0xb4 B, see "Broom sparkle") every 0.1 s (`+0xf3e0`) except in anims 2 / 3.
- **0 idle**: velocity 0; a **1 s** tick `+0xf3d8` -> `0x822e8d90`: r = rand(-10, 10) = **-10..9** (the exe's rand excludes the top). Hurt (`+0xf3ec`): r < 1 -> next tick in 0.5 s and the wish is dropped; else 2 (heal). Otherwise `0x822e98e8` (the target point `+0x60` / `+0x64` = the player's body centre, copied to `+0xf3b8`; none when both lanes <= 1e-5; Euclid to part 0; **no room test**): a target point within **320 px** -> r < 1 ? 1 (move) : 3 (move and cast) (11 / 20 vs 9 / 20; the roll is drawn only when aware).
- **1 / 3 move**: goal `+0xf3c0` = the target point `+0xf3b8` + (s x (**48** + frand(-24, 12)), -(**24** + frand(-12, 24))), s = -1 when she is right of the target (body x - target x > 0; **CONFIRMED** from the listing, `0x821030c8` = -1: she crosses over to the far side). Heading `+0xf3c8` = normalize(goal - body) is taken **once** at entry (state 4 never updates it). Facing: she faces **left when she is right of the target, right otherwise** (a tie faces right; sprite flag 2 = right, 0 = left); a turn (anim 2, sub 2) first when that differs from her current facing (not the goal side). Speed starts at **80** (sub 3 sets it and falls into sub 4 in the same frame), += 80 / s up to **120** (`0x821c3110`); when the body is inside **24 px** of the goal (Euclid `0x822e7968`) the brake runs the same frame: **120 / s** to 0. Then 1 -> idle; 3 -> anim 1 held on its first frame (sprite +0x4c = 0) for **1.4 s**, cue `VX_MAJO_TAME`, then the anim runs; on OPD frame **19** vt+0x6c spawns **Charlotte's Energy Flow** (`0x82507830(8, 0x14, ..)`, owner = the witch, characters/charlotte.md 3c) from her body; at the anim end -> idle.
- **2 heal** (`0x822e8c18`): the floor is searched straight down in **7 px** steps (`0x823c2d80`; 0 = free, a negative lift inside a floor cell). The loop probes y = part 0 + {0, 7, ..., **196**} (29 probes) and gives up when the offset after a step exceeds **200 px**; the exe does **y += 7 before the probe result counts**, so the heal y = (probe row + 7) + lift, i.e. surface + 7 (the lift to the surface is built since 2026-11-15 with `StageHit.floor_ofs`). Found -> vt+0x6c spawns **Charlotte's Heal** (`0x825061f0(.., pos, 0, 0)`, 0x284 B) on that floor point, cue `VX_MAJO_TAME`, then a **2 s** wait -> idle; no floor -> idle.
- **vt+0x84** `0x822e9878`: a hit that did damage (`+0xf0` > 0) sets the heal wish `+0xf3ec`.
- **4 death** (entry in `0x822e8028`, OnDeath requests it): cue `VX_MAJO_OUT` and SE **0x7c** at part 0, a p_com00 smoke burst at part 0 (below), anim 3, heading = (+1 facing right / -1 left, 0), speed 0, sub 9, `+0x11d` = 1. Update `0x822e9158`: a death clock `+0xf3d0`; past **10 s** -> state 5. Sub 9 falls: vy += 600 x g x dt + 0.8 x g x T^2 x 0.5 per frame (T = `+0xf3dc`, g = `+0xe8`, taken as 1 as for the Merman); the floor probe `0x823c2d80` at part 0 -> sub 10: y onto the floor, speed **80**, **vy 2** (stays 2 while sliding), slide timer frand(0.5, 1) in the reused `+0xf3dc`. Sub 10: vx = heading x speed (x **0.7** on a floor whose attribute `0x823c31d8` & 0xc0, not built); no floor -> sub 9 (T = 0, vy = 0); SE **0xaf** every frand(0.5, 1) s; a wall at part 0 + (+-8, -8) (`0x823c2468` left / `0x823c2720` right) -> state 5. **State 5**: a second smoke burst at part 0 - (12, 12) + SE 0x7c, hidden (part vt+0x20(0)), removed (vt+0x44). Part 0 = the position: the majo frames are drawn around the feet (no pivot).

## Broom sparkle (`0x822e9a10`, vtable `0x821e3950`, CONFIRMED 2026-10-31)
- Spawned at part 0 + (-dir x (16 + frand(0, 8)), frand(-4, 8) - 12) (behind her), with the witch's velocity `+0x80`. Ctor: majo OPD frame 3 + rand(0, 1) (always 3: rand excludes the top), life frand(**0.2, 0.6**), speed frand(**5, 10**) along normalize(velocity) (zero while she hovers), deceleration speed x 0.2 / s; layer 5, part vt+0x78 depth, vt+0xb8(1) (meaning not read). Update `0x822e9c68`: age += dt, removed past the life; speed -= decel x dt; pos += dir x speed x dt; frames 3 / 4 swap every **0.08 s**. No boxes. Godot `EnemyWitchSparkle` (frees itself).

## Shots (rule 9)
- **The orb (Energy Flow) is NOT breakable by the player's attacks.** Its hit flags are `0x82533088(8, 0x14, owner)` copied by the base ctor `0x82534a18` (+0xb0): the learningset row bits map to flags 0x20 and up and the owner bit 0x40000000, never bit 3 (8); its load slot (vtable `0x821edd38` +0x08 = `0x82507d30`) only acquires the two sprite parts and sets no `| 8` (contrast Ice Needle, Acidic Bubble); the contact callbacks are stubs; it has no HP. CONFIRMED from code.
- **The Heal zone** is not a shot (heals, no hit box).
- Orb path (class `CharlotteEnergyFlow`, re-read from the listing `0x82508424`, lanes audit row 17): state 0 velocity = (dir sin a, cos a) x 60 with a from 3 pi / 2 down by pi / s to 0.8 pi (the old text had cos on x and sin on y: the orb first drifts back, then rises, then curls forward-up); then homing as before.

## Effects (checklist 7, 2026-11-02)
- Two **p_com00 smoke** bursts `0x8222dd18` (ani_smoke02, `FxSprite.smoke`, alpha byte 0xff = the colour -1) from the exe's argument block; each frees itself and outlives the owner. **Death entry** (state 4, at part 0): life frand(0.1, 1.2), start scale frand(1.1, 1.5), end scale frand(1.5, 2.0), rise frand(0, 10), type 2. **State 5** (at part 0 - (12, 12)): life frand(0.1, 1.2), start frand(0.6, 1.0), end frand(1.0, 1.5), rise frand(0, 10), type 2.

## Hit and death (checklist 8, 2026-11-02)
- vt+0x30 hit received and vt+0x58 death request: base (no majo override; vt+0x58 is the base stub). **vt+0x84 `0x822e9878` (damaged, still alive): sets the heal wish `+0xf3ec` = 1** (`_on_hit_alive`). **vt+0x88 OnDeath `0x822e98a0`**: base OnDeath `0x82247990` (rewards / score / drops), then request state 4 (`_on_death`). Boxes stay on while dying (the death frames 28..33 register body + contact, see Boxes). Removal: state 5 (hidden + removed) after the slide wall / 10 s clock.
- Death effects: the two smoke bursts (above), SE 0xaf on the slide.

## Sounds (checklist 9)
| trigger | id / cue | where |
|---|---|---|
| death entry (state 4) | `VX_MAJO_OUT` (string `0x821e3860`) | `0x822e8028` |
| heal floor found | `VX_MAJO_TAME` (`0x821e386c`) | `0x822e8c18` |
| cast hold starts | `VX_MAJO_TAME` | `0x822e8e78` |
| death entry | SE 0x7c | `0x822e8028` |
| death slide, every frand(0.5, 1) s | SE 0xaf | `0x822e9158` |
| state 5 (vanish) | SE 0x7c | `0x822e8028` |
| orb launch | SE 0x7b | `0x82507e80` (Charlotte's) |
No voice, no sound group.

## Godot notes
- The orb is `EnemyEnergyFlow` (Charlotte's class with `atk` / `flags`): it homes on players (target pick within 256 px as for Charlotte) and joins `stage.bones`; damage = the witch's ATK (INFERRED, as the other enemy-owned spell objects). Charlotte's Bound Spells may absorb it (player_damage.gd), as for the other enemy spell objects.
- The heal: Charlotte's `CharlotteHeal` zone (2.5 s life, a heal at once and after 92 frames) on the floor point (probe row + 7); it heals every live enemy whose hurt box touches the 24 x 96 zone above that point by **30** per heal. INFERRED placeholder: the witch's call passes (0, 0) where Charlotte passes her spell row; the amount the host applies to enemies is not traced (roadmap M4/03 question).

## INFERRED / gaps
- The heal amount and whom it heals; the x 0.7 slide on floor attribute & 0xc0 (`StageHit` has no tile attributes); the per-instance draw depth (Init part vt+0x78 = (u16 +6) x 0.001 + `0x82920298`, a runtime value); the heal lift to the floor surface (`StageHit.point` has no surface offset, so the zone is placed at the probe row + 7); the sparkle part vt+0xb8(1) and depth.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-10-31)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02: Load = base `0x82240b88`, no drop probe so she hovers at the set.dat point, Init = anim + depth + layer 5, **facing forced left** (Init never reads the set.dat flip; Godot `_init_state`), no sound group)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-10-31: the States section)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02: pivots (0, 0), mirror about the part point (`_pivot_x` 0), layer 5; not built: per-instance depth) (roadmap ENEMY_ROUTINES.md "Witch" [BUILD])
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02: base `0x82245af8`, frame 5 reversed, 2-box split, 1-box = both, death frames kept; contact enabled, `+0x1d0` = 1 from the base ctor)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-02: orb not breakable, heal not a shot)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02: the two smoke bursts built, free themselves + test)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02: vt+0x84 heal wish, OnDeath request 4, death vy 2, smoke, slide, removal)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02: table above)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02: FACTS Witch line, ENEMY_ROUTINES tails)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-02: `majo_render.gd` run on the desktop, 22 PNGs looked at: frames 5 / 9 / 14 / 15 / 19 / 20 / 22 / 24 / 27 / 28 / 30 / 33 in both facings, cast fly / hold / orb / end, heal zone, death smoke / slide / vanish + 5 s, `left: 0`; the smoke / sparkle free-themselves test in `witch_exe_test`)
- [x] 12. Tests pass (2026-11-02: `witch_test`, `witch_exe_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): no base terrain in the exe: no `0x82243b08` / `0x82243b90` call anywhere in the class
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Routines (coverage, 2026-10-31 / 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe majo` (vtable `0x821e38a0`: 8 own slots, 16 class-private functions; child: the broom sparkle `0x821e3950`; the Heal / Energy Flow objects are Charlotte's classes, built as `CharlotteHeal` / `EnemyEnergyFlow`). Status: **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_witch.gd`, `enemy_witch_sparkle.gd`, `enemy_energy_flow.gd`; tests `witch_test.gd` / `witch_exe_test.gd`. No own box slot: base registration (EnemyBase rule), kept in death.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x822e7d48` | destructor: base only (no child handles) | - | FAITHFUL (nothing to free) |
| +0x08 `0x82347750` | load: `b 0x82240b88` (shared base load) | `setup` | FAITHFUL |
| +0x10 `0x822e7ea8` | driver: base driver `0x82240cb0` | EnemyBase `_physics_process` | FAITHFUL |
| +0x68 `0x822e7df0` | Init: anim `+0xf3b4` (0), part vt+0x78 depth, vt+0xb0(5) layer 5, no facing (starts left) | `_init_state` | FAITHFUL; depth INFERRED (not applied) |
| +0x6c `0x822e7eb0` | aux: `+0xf3f8` -> Charlotte's Heal (0x284 B) at `+0xf3f0`; `+0xf3f9` -> Energy Flow `0x82507830(8, 0x14)` at part 0, flip | `_heal`, `_cast` | FAITHFUL; heal amount on enemies INFERRED 30 |
| +0x70 `0x822e7fd0` | Think: request -> `0x822e8028`, then `0x822e8900` | `_think` | FAITHFUL |
| `0x822e8028` | state entry: idle / heal / move+cast (goal from `+0xf3b8`, heading, turn) / death entry (cue, SE 0x7c, smoke, heading) / 5 (smoke, SE 0x7c, removed) | `_enter`, `_pick_goal`, `_vanish` | FAITHFUL (smoke built 2026-11-02) |
| `0x822e8900` | state run + velocity = heading x speed + sparkle every 0.1 s | `_think`, `_trail` | FAITHFUL (sparkle since 2026-10-31) |
| `0x822e8d90` | 1 s tick: heal wish roll / aware roll | `_decide` | FAITHFUL |
| `0x822e98e8` | aware: target point `+0x60` within 320 px of part 0, no room test | `_update_aware` | FAITHFUL since 2026-10-31 (was the feet) |
| `0x822e8e78` | fly: turn, accelerate, brake inside 24 px, cast hold 1.4 s, frame 19 | `_fly`, `_brake` | FAITHFUL |
| `0x822e8c18` | heal: floor 7 px steps to 200 px (last probe 196), cue, 2 s | `_heal` | FAITHFUL since 2026-11-02 (was 189, now 196 + the probe row + 7) |
| `0x822e9158` | death: 10 s clock, fall, floor slide 80 px/s, vy 2, SE 0xaf, wall -> 5 | `_death` | FAITHFUL since 2026-11-02 (vy 2 added); x 0.7 on floor attribute & 0xc0 NOT BUILT (no tile attributes), gravity scale `+0xe8` INFERRED 1 |
| +0x84 `0x822e9878` | damaged: `+0xf0` > 0 -> heal wish | `_on_hit_alive` | FAITHFUL |
| +0x88 `0x822e98a0` | OnDeath: rewards `0x82247990`, request 4 | `_on_death` | FAITHFUL |
| sparkle `0x822e9a10` / +0x0c `0x822e9c68` / +0x00 `0x822e9c00` | broom sparkle: ctor, update, destructor | `EnemyWitchSparkle` | FAITHFUL; vt+0xb8(1) and depth not applied |
