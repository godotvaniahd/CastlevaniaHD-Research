# Ectoplasm (`fu_he`)

Source: patched `default.xex` 0.0.2.4 (checklist 2026-11-02: Load / Init / Aux / box re-read from `re/xe_decompiled.c`), Ghidra decompile of Think `0x822cff10` (6.6 KB, keeps its `switch`; most vector lanes lost), damaged hook from the `ppcd.py` listing, float constants read from the PE image; 2026-10-29. Tags as in ENEMY_AI.md. Godot (built 2026-10-29): `godot/enemies/ectoplasm/enemy_ectoplasm.gd`, test `tests/enemies/ectoplasm_test.gd`. `syoku` uses the same sprite set (its own class, see syoku.md once read).

Same trigger as the exe (hit-triggered lunge), other path (the exe spiral, below); fan values not used.

## Class
- Factory `0x822cf958` (0xf5e8), ctor `0x822cf670`, vtable `0x821e2ff8`. Slots: +0x08 load `0x822cf9a8`, +0x0c `0x822cfe68`, +0x68 Init `0x822cfc88` (home `+0xf3a8` = position, body anim 4), +0x6c `0x822cfeb0` (target point `+0xf4bc`), +0x70 Think `0x822cff10`, +0x84 damaged `0x822d2798`, +0x88 OnDeath `0x822d2820` (state 4), +0x1c part update `0x822d23d8` (places the wisp parts at their records), +0x9c hit box `0x822d24c0`, wisp helper `0x822d18f8` (Think, states 1 / 2 / 4). CONFIRMED (vtable read from the PE image 2026-10-31; the doc had `0x822cf418` for +0x9c, which is the previous class's box).
- EnemyParam row 18 (HP 13). OPD `fu_he`: 45 frames (40x40 body frames with the origin at the top left), 8 anims; body anim 4 (frames 11..14). Body frames 11..18 have their pivot at (20, 19) (OPD header): the position sits there. Load makes **five wisp parts** (`+0xf8[0..4]`, frame rand(0, 5) + 0x13 = 19..23 each) and a trail ribbon object `0x82235320` (see "Wisps").
- **Hit box `0x822d24c0`**: the body frame's own box (part vt+0xe4) around the position, x -8..9, y -16..16 for the body frames, flags 0x40002009 (body + contact). CONFIRMED 2026-10-31 (was built as 10 x 10 from the wrong function).
- **Draw layer**: Init `0x822cfc88` puts every part on render layer 5 (part vt+0xb0(5), SRN2D_FRONT): the Ectoplasm draws in front of the players; the wisp list `+0xf8` draws before the body list `+0x108`. CONFIRMED.

## Behaviour (state `+0xf3a4`, sub `+0xf414`)
Re-read 2026-10-30 after the VMX128 lane fix (LANES_AUDIT row 4): the decompile still reads stale stack lanes in state 1, so states 1 / 2 / 4 and the tail are from the `ppcd.py` + `vmx128.mjs` listing (state dispatch `0x822cff70`: 0 `0x822d1778`, 1 `0x822d0fac`, 2 `0x822d0480` with sub 0 `0x822d0d14`, 1 `0x822d0948`, 2 `0x822d0584`, 3 `0x822d04a0`, 4 `0x822cffb0`, tail `0x822d17b4`). CONFIRMED unless tagged.
- **0** (`0x822d1778`): dir.x `+0xf3c0` = facing vector x `+0x78` (dir.y stays 0) -> 1.
- **1 wander** (`0x822d0fac`): rx, ry = frand(0.01, 0.03) (`0x821c8af0`, `0x821beebc`, `0x825c0958`). Per axis: body > home `+0xf3a8` / `+0xf3ac` -> -r, else +r; when the body's room (`0x823c3150`) differs from the spawn room `+0xe4` it is -(r + 0.01) / +(r + 0.01). dir += (rx, ry), normalized (`0x82454930`). **v = dir x 10** (`0x821f89d0`, stored at `0x822d1758`; an earlier v from the offset to `+0x50` when it is over 100 px, `0x821c0828` = 10000 squared, is overwritten by it). `+0xf418` += 60 dt while under 10 but is not used for the velocity; `+0xf438` += 60 dt.
- **Damaged `0x822d2798`** (CONFIRMED listing): sets `+0xf4b0` and the wobble flag `+0xf4b8`, and stores its own target point `+0x60` (the player's body centre, ENEMY_AI.md fields) in `+0xf3b8` as the lunge goal.
- **Wobble** (Think tail, not in states 4 / 5): 49 frames (counter `+0xf4b4` 0..48), `+0xf428` = sin(n x 0.5), **y scale** = 1 + 0.4 x that (`0x821c06c4`, `0x82103838`; `0x822402e0` = body part vt+0x58, height only); at the end, if the target point `+0x60` is inside body +-300 on both axes **and in the same room** (`0x8224eeb8(-300, -300, 300, 300)`, r9 = 1 room test) and the state is 1 -> **2**, sub 0. Without the wobble `+0xf428` returns to 0 by 0.1 per frame and y scale = 1 + **0.5** x `+0xf428`.
- **2 lunge** (all steps per 60 Hz frame, position += dir x speed via `0x824d3cb8`):
  - sub 0: n = normalize(goal - body); angle `+0xf41c` = acos(-n.x) (`0x825c0368`), negated when -n.y < 0, so it is the angle of (body - goal), wrapped with fmod 2 pi; spiral point `+0xf3b0` = goal - n x 140 (`0x821f8b90`); t `+0xf444` = 0; speed `+0xf418` = 1.2 (`0x821c0710`).
  - sub 1: angle = fmod(angle + 2.5 deg, 2 pi) (`0x821e0184`); spiral point = goal + (cos, sin)(angle) x (140 - 7 t) (cos as sin(a + pi/2), `0x821df71c`; `0x821d4b54`, `0x821d87bc`); t += 1 when the old offset's x or y was 0 or that axis changed sign (an axis crossing, 4 per turn); dir = normalize(spiral point - body); t >= 3 (`0x821be748`) and |spiral point y - goal y| < 50 (`0x821c4524`) -> sub 2, t 0; speed += 0.05 per frame while under 4 (`0x821bfa40`, `0x821c070c`; peaks at 4.05).
  - sub 2: dir = normalize(dir x 0.87 + normalize(goal - body) x 0.13) (`0x821f99a0` / `0x821f99b0`), same speed ramp, step, t += 1; **|body x - goal x| <= 3** (`0x821be748`; y not tested, no time limit) -> sub 3.
  - sub 3: speed <= 1 -> state 1 (speed kept), else speed -= 0.08 (`0x821c5f20`); steps in both cases.
- **4 death** (OnDeath `0x822d2820`): sub 0: cue `VX_ECTOPLASM_OUT` (`0x821e2fe4`), t `+0xf438` = 0, frame counter `+0xf43c` = 0. Each frame: **SE 0xab `SE_EN_FIRE_OUT`** when int(60 t) % 7 == 0; when `+0xf43c` % 3 == 0 and `+0xf42c` < 250 a spark emitter (`0x82228780`) at (x, y + 10) (`0x821f89d0`): radius 20 x scale, 0.1 s, 2 objects of `0x822d2090` (p_com00 type 0 anim 0 `ani_fire00`, velocity (0, -5), acceleration (0, -rand(100, 400)), layer 5); **every frame** a flame-blob emitter `0x822d21a8` at (x, y + 5): radius 17 x scale, 0.1 s, int(2 x scale) + 1 blobs (factory `0x822d22f0`: drift (rand(-1, 1), -rand(2, 4)) px per tick, colour 0xFFCC7FCC = start alpha 204, ctor defaults damping 1 and fade from 0 s); **position.y += 3 t^2** (`0x821be748`, `0x822d0128..0x822d0168`; y grows downward, so the body **sinks**, about 60 px in the first second); scale `+0xf424` -= t / 150 per frame (`0x821dfe30`): body x scale = scale, y scale = scale - 0.5 sin(25 t) (`0x821bd494`, `0x822d0338..0x822d03b0`); `+0xf420` = scale x 90 (`0x821dab1c`) is the wisp spawn spread (not a spin); `+0xf42c` += 1, alpha = 255 - 2 `+0xf42c` on the body and the five wisps -> **5** removed at 0 (128 frames); t += dt.

## Wisps `0x822d18f8` (CONFIRMED, listing + vmx128 overlay, 2026-10-31)
Records at `+0xf4c4 + 0x24 i`: pos, vel (px per frame), age (frames), fade, frame counter, state byte (0 spawn, 1 alive, 2 ended). Godot: `EnemyEctoplasm._wisps`, test `ectoplasm_test`.
- **Count (LOD)**: 2 when the camera zoom <= the full-screen fit zoom (`0x825989e8`); else 5 when the local player's target point `+0xf4bc` is within 1400 / 800 / 500 px of the body (zoom <= 1 / <= 2 / more), else 0 (no new spawns).
- **Spawn** (state 0, index < count): a = rand(90 - spread, 90 + spread) deg (spread `+0xf420`, 90 alive); pos = body + 12 x (sin(a + pi/2), sin(a + 3.0)) (the y term adds 3.0, not pi: `0x821be748`); vel.y = -rand(0.5, 1.8).
- **Alive**: vel.x = -normalize(`+0x80`).x in the lunge (`+0x80` is the last state-1 velocity), rand(-5, 5) every frame while dying, else unchanged; pos += vel; age += 1; scale = 1 - 0.7 x age / 60 (<= 0 ends it); once age > rand(10, 30) (re-rolled each frame) fade += 4000 dt; alpha 255 - fade (<= 0 ends it); drawn every other frame (flicker). Ended -> respawns on the next call. Life 11..35 frames.
- **Trail ribbon** `0x82235320` (vtable `0x821e0ec4`, widths `+0x48 / +0x4c` = 10, colours 0xffffffff -> 0xff000000, the doc's former "black glow"): made at load (handle `+0xf5e4`, listing `0x822cfc48`) and removed at unload `0x822cfe68` (`0x822cfe80`); no other code touches `+0xf5e4`, so it never gets points, and its draw `0x82234bb0` needs at least 2: **it never draws**. CONFIRMED; nothing built.

## Spawn, facing, name (checklist 2-4, 2026-11-02, CONFIRMED)
- Name **Ectoplasm** CONFIRMED 2026-11-02: text category 9 index 11 ("A substance created by souls who cannot find rest.") and the bestiary picture of the row (`o02` = 11, `data/opd/enemy/dictionary/enemy_011.dds`) shows this orb (viewed; the picture is magenta, the in-game palette purple / teal).
- set.dat: 18 placements in 5 stages (00_01 2, 00_03 3, 00_04 10, 00_05 3, 00_08 2), all **param 0**, flips 0 and 1. The class does not override vt+0x4c (base stub `0x825f4170`): the param is ignored. **No floor drop**: Init `0x822cfc88` never calls `0x82243b90` / `0x82243b08`, so `+0x1b0` stays 0 and the generic first-frame drop has no probe; it floats at the set.dat point (the object position = the frame pivot (20, 19)).
- **Facing (fixed 2026-11-02)**: the loader's flip only sets the facing vector `+0x78` (read by state 0 for the first drift direction). Load, Init and Think never call the part flip vt+0x70 (Init `0x822cfc88` calls only part vt+0x78 depth and vt+0xb0 layer), so **the art is never mirrored** (was mirrored by the set.dat flip, like the Une before her fix). Godot: `set_facing` (drift) and `facing = art_dir`.
- Load `0x822cf9a8`: sound group `0x82240b88`, five wisp parts with frame rand(0, 5) + 0x13, a per-wisp rand(0, 180) and rand(0, 100) that are discarded (the records are re-spawned by state 0), the trail ribbon (never drawn). Part depth: every part `(u16 +6) x 0.001` (per instance, only orders separate Ectoplasms; Godot keeps the sibling order), body part 0 + 65.536 (`0x828f6470`) so the body always draws after its wisps (modelled), layer 5.
- Aux `0x822cfeb0`: `+0xf4bc` = the local player's target point (`0x8245cce8` / `0x82448730`), read only by the wisp LOD. Free `0x822cfe68`: releases the ribbon handle. Part tick `0x822d23d8`: base tick, then wisp part i = record i (vt+0x40), body parts = `+0x58` (the position).
- **Box** `0x822d24c0`: only body part 0 (list `+0x108`), registered when the part is shown and not hidden, in **every state** (no state test: the dying body keeps registering until it is removed; the base hit resolver decides what a target at 0 HP does, Godot: `contact_damage` returns 0 once hp <= 0), first box of the current frame (vt+0xe4(part, rect, frame data, 0, 0)), flags `0x40002009`, power `+0xa8` (ATK), knock `+0x208`, room id of the body point (`0x823c3150`). The wisps and the ribbon have no box.
- Sounds: only `VX_ECTOPLASM_OUT` (`0x821e2fe4`, death entry) and SE `0xab` every 7th death frame; wake / lunge / hit have no cue of their own (generic hit SE `0x82246df0`).
- Shots (rule 9): none. The wisps are cosmetic part records (no box, no HP); the death sparks / blobs are shared effect objects without boxes: nothing to break.

## INFERRED / gaps (Godot)
- The lunge goal and the lunge box use `Player.target_point()` (the `+0x60` point); `0x822400e0` taken as the position.
- Effect layers (2026-11-15): sparks layer 5 depth 25000, blobs layer 3 depth 15065.536 (built). The flame blob wobble of the shared class is built (`FxBlob`, 2026-11-07).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn (2026-11-02): param ignored (no vt+0x4c override), no floor drop (no probes), position = frame pivot (20, 19), sound group generic, EnemyParam row 18 (HP 13); facing = drift vector only, art never mirrored (**fixed**)
- [x] 3. State machine (2026-11-02): states 0..5 and the lunge subs 0..3 re-read against the earlier listing notes; wake / wander / wobble / lunge / death values unchanged (test `ectoplasm_test`); a hit during the lunge retargets the goal and restarts the wobble
- [x] 4. Draw (2026-11-02): body anim 4 (frames 11..14, pivot (20, 19)), five wisp parts (frames 19..23, pivot (8, 7)) drawn before the body, layer 5, body y scale (wobble) / x and y scale (death), alpha 255 - 2 n; **never mirrored** in either facing (fixed); per-instance depth `(u16 +6) x 0.001` only orders separate Ectoplasms (sibling order kept)
- [x] 5. Boxes (2026-11-02): one box (first box of the frame, x -8..9, y -16..16), body + contact, flags 0x40002009 (curse), power ATK, registered in every state; wisps none
- [x] 6. Shots and child objects (2026-11-02): none; rule 9 answered (nothing breakable: wisps are part records, no box / HP)
- [x] 7. Effects (2026-11-02): wisps, death sparks (`0x822d2090`), flame blobs (`0x822d22f0`) built with the exe values and free themselves (`ectoplasm_test`); flame blob wobble built 2026-11-07 (shared `FxBlob`); **layers read 2026-11-15**: the spark factory sets vt+0x38(5) = layer 5 at depth `0x8291fc90` = 25000 (in front of the Ectoplasm's layer-5 parts), the blob factory sets no layer (effect base default 3) at depth 65.536 + `0x8291fc70` = 15065.536 (in front of the players, behind the Ectoplasm); the depth globals come from the static initialiser chain at `0x827d7400..` (+5000 per step); built (z) and tested
- [x] 8. Hit and death (2026-11-02): vt+0x30 / vt+0x58 are the base; damaged `0x822d2798` (wobble flag + goal = target point `+0x60`), OnDeath `0x822d2820` (base `0x82247990`, state 4, sub 0), death sink / shrink / fade / removal at 128 frames
- [x] 9. Sounds (2026-11-02): `VX_ECTOPLASM_OUT` at the death entry, SE 0xab every 7th death frame; nothing else in the class
- [x] 10. Docs (2026-11-02): this doc, FACTS.md, roadmap line for the open partials in ENEMY_ROUTINES.md
- [x] 11. Render `godot/tests/tools/ectoplasm_render.gd` (wander, both set.dat facings, wobble, spiral + dash, death + 5 s; nothing left) looked at 2026-11-02; effects-free test in `ectoplasm_test`
- [x] 12. Tests pass (`ectoplasm_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): no base terrain in the exe: Init `0x822cfc88` never calls `0x82243b90` / `0x82243b08` (no probes)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/c/d done 2026-12-11, Sonnet; b built 2026-12-11: PS3-fu_he-1, see "PS3 audit fix list")
  - [x] a. INFERRED / INFERRED items and what we ship: (1) the lunge goal and the lunge box use `Player.target_point()` as the `+0x60` point, and `0x822400e0` is taken as the position (`enemy_ectoplasm.gd`); (2) per-instance draw depth `(u16 +6) x 0.001` not replicated (sibling order kept: orders only separate Ectoplasms); (3) the trail ribbon `0x82235320` is CONFIRMED never to draw (nothing writes `+0xf5e4`'s points) and is not built; (4) effect layers (read 2026-11-15, built: sparks layer 5 depth 25000, blobs layer 3 depth 15065.536); (5) INFERRED `Enemy_EctoPrizm.cs` (idle drift +-20 px, hit-triggered lunge on two Bezier arcs): same trigger, other path, no fan value used; (6) not seen in play.
  - [x] b. Cross-checked against the PS3 class `Ect` (vtable map): **1 mismatch, fix `PS3-fu_he-1` below** (the death spark's blend flag, the same as `PS3-ent-1`). Own overrides vs Xenon vtable `0x821e2ff8` (Xenon N = PS3 N+1, eleven slots): 3 `Initialize` = +0x08 Load `0x822cf9a8` (PS3 1072 B vs 732); 4 `Terminate` = +0x0c free `0x822cfe68` (76 vs 72 B, releases the ribbon handle); 8 `PostUpdate` = +0x1c part update `0x822d23d8` (380 vs 228); 27 `PostInitLoading` = +0x68 Init `0x822cfc88` (704 vs 476); 28 `Update` = +0x6c aux `0x822cfeb0` (176 vs 92); 29 `UpdateParallel` = +0x70 Think `0x822cff10` (7628 vs 6632); 34 `OnDamage` = +0x84 `0x822d2798` (172 vs ~136); 35 `OnDead` = +0x88 `0x822d2820` (68 vs 76); 40 `SetHitRect` = +0x9c `0x822d24c0` (760 vs 724). No `SetInitParameter` override on either side (param ignored, as shipped). Private: `AddSpark` (304 B) = the death spark / blob emitters `0x822d2090` / `0x822d21a8` / `0x822d22f0`, `showEffect` (2872 B) = the wisp / wobble effect code (`0x822d18f8` is 1940 B; not disassembled, the PS3 body is larger because the state bodies are inlined), `CreateObj` = factory. No `CShot_*` / child class on PS3: **rule 9 stays, nothing to break** (the wisps are part records, the death objects are effects without boxes). Godot `enemy_ectoplasm.gd` death effects re-read against the decompile of `0x822d2090` (p_com00 type 0, depth `0x821df724`, velocity (0, `0x821d8f54`), acceleration (0, -frand(`0x821c4464`, `0x821eb7e0`)), vt+0x38(5) layer 5, depth `0x8291fc90` = 25000): values and layer agree. Mismatch: the blend flag (fix list).
  - [x] c. More from the demo: names (`Ect`, `AddSpark`, `showEffect`, `PostUpdate` = the part update). Whether the ribbon is ever fed on PS3 (`showEffect` is bigger than the Xenon wisp routine) is not answered, but the Xenon class is what we replicate and it never feeds it. No data or shader to read.
  - [x] d. INFERRED items the demo cannot settle: the `+0x60` target point choice and `0x822400e0` as the position (host base code), per-instance depth, the ribbon. Nothing newly CONFIRMED except the names.

## PS3 audit fix list (2026-12-11, Sonnet; for a Sonnet builder; Xenon code is the value source)
**BUILT 2026-12-11 (PS3-fu_he-1):** godot `f1d0d39`, test `fx_spark_test` (material / anim table / source scan) + `ectoplasm_test` (layer FRONT + 1 kept).

**PS3-fu_he-1 death spark objects are additive** (Xenon factory `0x822d2090` -> ctor `0x8222d4d0(f1 = 0x821df724 = 65535, mem, type 0)`: writes `+0x5b` = 1 and the sprite's `+0x8c` = 1 = **additive blend** (read as additive in zombi.md and skeleton-gunman.md); anim table[0] = 0 `ani_fire00`; vt+0x1c velocity (0, `0x821d8f54`), vt+0x20 acceleration (0, -frand(`0x821c4464`, `0x821eb7e0`)), vt+0x38(5) layer 5, vt+0x4 depth `0x8291fc90` = 25000). Godot now: `enemy_ectoplasm.gd:314-319` `_spark`: `FxSprite.spawn(parent, 0, at)` (normal blend; z, velocity and acceleration are right). Build: additive material (`OpdLoader.make_material(FxSprite.DIR, OpdLoader.BLEND_ADD)`), through the shared `FxSprite.spark(parent, type, at)` proposed in `PS3-ent-1` (docs/enemies/ent.md); keep `z_index = DrawOrder.FRONT + 1`. Test: the spark's material is the additive shader; look at `ectoplasm_render.gd` death + 5 s. The flame blobs (`0x822d22f0`) are another class and unchanged.

## Routines (checked 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe fu_he --doc <this doc> --godot godot/enemies/<dir>` (2026-10-31, citations taken before this section was added). Every row has its status (checklist step 1, 2026-11-02): FAITHFUL (read + replicated + tested) / INFERRED / NOT BUILT, with the Godot function. She builds no child class of her own (spark `0x8222d4d0`, flame blob `0x824970a0` and emitter `0x82228780` are shared effects, EFFECTS.md).

Class: class `fu_he`, factory 0x822cf958, ctor 0x822cf670, vtable 0x821e2ff8 (44 slots; base 0x821e1500 = enemy base).

Vtable slots that differ from the base:

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822cf900 | 0x58 | - / - | n/a - node free |
| +0x8 | Load (sprites, sound groups) | 0x822cf9a8 | 0x2dc | doc / enemy_ectoplasm._make_wisps | FAITHFUL - `_make_wisps`, `_init_state` |
| +0xc | Free | 0x822cfe68 | 0x48 | doc / - | n/a - the trail ribbon never draws (nothing built) |
| +0x1c | Tick (ailments, Think, gravity) | 0x822d23d8 | 0xe4 | - / enemy_ectoplasm enemy_ectoplasm._wisps | FAITHFUL - `_wisps` places the records, the body sits at the position |
| +0x68 | Init | 0x822cfc88 | 0x1dc | doc / enemy_ectoplasm enemy_ectoplasm._init_state | FAITHFUL - `_init_state` (no drop, no mirror since 2026-11-02) |
| +0x6c | Aux update (shots, parts) | 0x822cfeb0 | 0x5c | doc / - | FAITHFUL - `_target_point` / `_wisp_count` (LOD point) |
| +0x70 | Think | 0x822cff10 | 0x19e8 | doc / enemy_ectoplasm | FAITHFUL - `_think`, `_wander`, `_lunge`, `_squash` |
| +0x84 | Damaged but alive | 0x822d2798 | ~0x88 | doc / enemy_ectoplasm enemy_ectoplasm._on_hit_alive | FAITHFUL - `_on_hit_alive` |
| +0x88 | OnDeath | 0x822d2820 | 0x4c | doc / enemy_ectoplasm enemy_ectoplasm._on_death | FAITHFUL - `_on_death`, `_death` |
| +0x9c | Register boxes | 0x822d24c0 | 0x2d4 | - / enemy_ectoplasm | FAITHFUL - `contact_flags`, base boxes (frame box 0) |

Class-private functions reached from the slots (14; each to check):

| function | size | first reached from slot | calls private | cited (doc / godot) | status |
|---|---|---|---|---|---|
| 0x822cf900 | 0x58 | +0x0 |  | - / - | n/a - node free |
| 0x822cf9a8 | 0x2dc | +0x8 |  | doc / enemy_ectoplasm._make_wisps | FAITHFUL - `_make_wisps` |
| 0x822cfc88 | 0x1dc | +0x68 |  | doc / enemy_ectoplasm enemy_ectoplasm._init_state | FAITHFUL - `_init_state` |
| 0x822cfe68 | 0x48 | +0xc |  | doc / - | n/a - ribbon never draws |
| 0x822cfeb0 | 0x5c | +0x6c |  | doc / - | FAITHFUL - `_target_point` |
| 0x822cff10 | 0x19e8 | +0x70 | 0x822d21a8 0x822d18f8 0x822d2090 | doc / enemy_ectoplasm | FAITHFUL - `_think` |
| 0x822d18f8 | 0x794 | +0x70 |  | doc / enemy_ectoplasm enemy_ectoplasm._wisp_count enemy_ectoplasm._wisps | FAITHFUL - `_wisps`, `_wisp_count` |
| 0x822d2090 | 0x118 | +0x70 |  | - / enemy_ectoplasm enemy_ectoplasm._spark | FAITHFUL - `_spark` |
| 0x822d21a8 | 0x148 | +0x70 | 0x822d22f0 | - / enemy_ectoplasm | FAITHFUL (blob wobble in shared `FxBlob`) - `_death` emitter |
| 0x822d22f0 | 0xe4 | +0x70 |  | - / enemy_ectoplasm enemy_ectoplasm._blob | FAITHFUL (blob wobble in shared `FxBlob`) - `_blob` |
| 0x822d23d8 | 0xe4 | +0x1c |  | - / enemy_ectoplasm enemy_ectoplasm._wisps | FAITHFUL - `_wisps` placement |
| 0x822d24c0 | 0x2d4 | +0x9c |  | - / enemy_ectoplasm | FAITHFUL - `contact_flags`, base boxes |
| 0x822d2798 | ~0x88 | +0x84 |  | doc / enemy_ectoplasm enemy_ectoplasm._on_hit_alive | FAITHFUL - `_on_hit_alive` |
| 0x822d2820 | 0x4c | +0x88 |  | doc / enemy_ectoplasm enemy_ectoplasm._on_death | FAITHFUL - `_on_death` |

Child objects (vtables constructed or referenced by the private code):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x822d24c0 | - / -; - / - | n/a - the box record handed to the hit resolver `0x823c4c40` (not an object) |

Read against the original side by side 2026-12-26 (M8/06): wander part and lunge start of `0x822cff10`: same as ours.
