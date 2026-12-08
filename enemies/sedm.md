# Sea Demon (`sedm`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile (`re/xe_decompiled.c`, read by range `0x8234d230..0x82352158`, `0x8235f410..0x82360488`) and the `ppcd.py` listing where lanes were lost (the dash, `0x82350100`), 2026-11-02, enemy checklist (Sonnet). Tags as in METHOD.md. Godot: `godot/enemies/sea_demon/enemy_sea_demon.gd` (`EnemySeaDemon`), `sea_demon_fang.gd` (`SeaDemonFang`); tests `tests/enemies/sedm_exe_test.gd`, `sedm_spawn_test.gd`; render `tests/tools/sedm_render.gd`. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `sedm`): 27-joint jnt2 skeleton (12 anims, 7 pts8 boxes, 15 drawn joints) + OPD sprite anims "wings" / "" / "tail". Stages 00_03 (2), 00_07 (2), 00_08 and Hard 00_01 (2); all four are still `EMPTY_STAGES` except 00_01 (Hard set).

So it behaves **roughly like the exe** (a hovering demon that lunges at the player and shoots an ice fang; hard mode is faster) but none of its timings or values match the exe's spring / state machine; nothing was taken from it.

## Class
- Factory `0x8234d340` (size 0xf46c), ctor `0x8234cf68` (base `0x8223fbb0`), vtable `0x821e4e30`: +0x00 dtor `0x8234d230`, +0x08 load `0x8234d390`, +0x10 driver `0x8235f410` (base update `0x82240cb0`, jnt tick while not ready), +0x24 draw `0x8234e5b8`, +0x30 hit received `0x8234d8b8`, +0x4c set.dat param `0x82360488`, +0x58 death request `0x8234e7a0`, +0x68 Init `0x8234d5f0`, +0x6c aux update `0x8234d9f0`, +0x70 Think `0x8234e1b0`, +0x80 net sync `0x8234f278`, +0x88 OnDeath `0x8235fdf8`, +0x9c boxes `0x8234e800`. CONFIRMED
- EnemyParam row 37: HP 33 (before the stage scale), blood colour o4a 3. The class shares its code shape with Thunder Demon (`0x82360638`, `0x8235fe98` are the same functions at other addresses). CONFIRMED (rec).
- **State = a function pointer** at `+0xf430`; transition = write the pointer, timer `+0xf3bc` = 0, entry flag `+0xf434` = 1; the state function runs its entry block and then its body in the same call (unlike the jnt enemies' "sub 0 one update late"). Fields: `+0xf3a8` jnt object, `+0xf3c0` facing (+1 right, -1 left), `+0xf3c4` acceleration, `+0xf3cc` speed cap, `+0xf3d0` attack delay, `+0xf3d8` bob, `+0xf3dc` wings sprite time, `+0xf3e0` target handle (= base `+0x2c`), `+0xf3e9` near latch, `+0xf3a4` set.dat param, `+0xf458` fang handle, `+0xf45c` / `+0xf45d` fang requests, `+0xf460` death timer, `+0xf464` death wave.
- **Reference points** (CONFIRMED): object position P (`+0x58`); body point **M = P + (0, -40)** (vector `0x829210f8` = (0, -40): static initializer `0x827e25c0` stores lane 0 of `0x821f8ad0` (0) as x and lane 0 of `0x821f8e80` (-40) as y, listing 2026-11-07); every "me" in the AI (target delta, spring, awareness box) is M. The jnt object is placed at M + (0, bob) (Think `0x8234e1b0`: int(x + 0.5), int(y + 0.5)); all boxes are about that **root point R**. Bob `+0xf3d8` = (1 - sin(2 pi r + pi/6 + pi/2)) x 3 = (1 - cos(2 pi r + pi/6)) x 3 with r = the wings sprite's anim phase (`0x823510f8`; `0x82921108` = 2 pi x 0.0833333, `0x822d2870` = sin, CONFIRMED).
- Movement (Think): the acceleration is zeroed, the state adds to it, then `vel += acc x dt` and `|vel|` is capped to `+0xf3cc` (`0x8228e530` length, `0x82454930` normalize); the base Move adds `vel x dt` to P. No floor / wall probes are registered anywhere in the class (the box slot and Think register none): it flies through terrain (the dash overshoots below the floor in the render). INFERRED from the absence of registrations.
- **Spring** `0x8234ecb0(a, b, goal)`: `acc += (goal - M) a`, then `acc -= vel b` (listing, CONFIRMED).

## Spawn (checklist 2)
- set.dat param `0x82360488`: `+0xf3a4 = (byte != 0)`. param 0: starts in F300 (visible); param != 0: starts in F460 (**submerged**: jnt hidden, wings hidden, no boxes) and later emerges (F568). CONFIRMED. The stages' params: see `docs/roadmap/M4/ENEMY_ROUTINES.md` (not tabulated).
- Load `0x8234d390`: jnt object `0x823cecc0` from `0x821e4e04` at (int(x + 0.5), int(y + 0.5)) of the set.dat point, scale 1, depth (id & 63) x 65.536, anim 0 flags 2 (loop), `+0xf378` = 1; **attack delay `+0xf3d0` = 3.0 s, 1.5 s when the save's `+0xfc4` (Hard) flag is set** (`0x82223348` + 0xfc4; Godot `hard`). Init `0x8234d5f0`: sprite depths (wings -0.001, tail +0.001, layer 5), tail sprite hidden, param != 0 hides the jnt and the wings, the facing from the set.dat flag through `0x8234eeb8` (>= 0 mirrored = facing right, +0xf3c0 = +1; < 0 left, -1). **No first-frame drop** (no probes registered): the object sits on the set.dat point. CONFIRMED.
- EFC0 (first Think): jnt layer 5, room id at P stored `+0xf3b8`, then F300 (param 0) or F460 (param != 0). Sound group: none (SEs by id).
- Godot: `_init_state`, `staged` hook not needed; `StageObjects.STATIC_CLASSES["sedm"]` (2026-11-02).

## States (checklist 3)
Every state ends with the tail `0x823510f8` (bob + one swim stroke SE per wings cycle) except where noted. `t` = `+0xf3bc`. Target = `0x82352158`: the tracked player's point (`target_point()`; INFERRED that `0x82448730` returns the body middle, as the other enemies use). B = target - M (`0x82351238`). Facing from B (`0x8234ee40`): B.x < 0 -> left else right, applied every update in the states marked "faces".
| exe state | Godot | what |
|---|---|---|
| EFC0 | `S_INIT` | picks F300 / F460, runs it at once |
| F300 `0x8234f300` | `S_IDLE` | entry: anim 0 loop, show jnt + wings. Body: **aware** (`0x82351400`: |B.x| < 150 and |B.y| < 150 and (same room at P and the target, or no tile hit on the line M -> target, probe mode 3)) -> F170 |
| F460 `0x8234f460` | `S_HIDDEN` | the same awareness test, nothing drawn, **no boxes** (`0x8234e800` skips this state) |
| F170 `0x8234f170` | `S_AGGRO` | waits `t` < 1.0 s (1 - the net term `+0xf3fc`, 0 offline); then F568 when `+0xf3a4` (param) else F7C0; no tail call in the param case |
| F568 `0x8234f568` | `S_EMERGE` | entry: SE 0xd7 at P, anim 0 loop, show; `t` += dt, **colour alpha = t x 0.5 x 255** on the 15 drawn joints (opaque after 2.0 s, then F7C0); boxes registered 0x40000008 (hittable, no contact damage) |
| F7C0 `0x8234f7c0` | `S_HOVER` | entry: anim 0 loop, cap 200 (`0x821d7aa4`), faces, offset x = **-facing x frand(55, 85)**, y = **frand(-85, -55)** (fixed for the state); body: faces, goal = target + offset, spring (5, 2); when `t` > 3.0 s (1.5 Hard) **and** |goal - M| < 30 -> pick an attack: `rand % 5 < 2` (40 %) -> FA68 else 823503F0 (`0x82351028`) |
| FA68 `0x8234fa68` | `S_LUNGE` | entry: **a random bit (`& 8`) clear -> straight to FD68** (a feint); else anim 1 loop, cap 200, vel.y = -100, offset x = **+facing x frand(55, 85)** (far side of the player), y = **frand(-115, -85)**; body: faces, spring (3, 1.5) toward target + offset; when |goal - M| < 40 -> FD68 |
| FD68 `0x8234fd68` | `S_BRAKE` | acc = vel x -3; when |vel| < 10 -> FEA0 |
| FEA0 `0x8234fea0` | `S_WIND` | entry: anim 3 once, cap 100 (`0x82921104`), aim point = target now, **vel = normalize(B) x -100** (recoils away); body: acc = normalize(vel) x -100 (decelerates); after 1.0 s -> 82350100 |
| 82350100 | `S_DASH` | entry: anim 4 once (wings anim 1 = the 2-frame blur), **SE 0xd1**, cap 600 (`0x821c6d4c`); body: d = aim - M; if d.x x facing <= 0 (aim passed): acc = vel x -3 and, at |vel| < 40, -> F7C0; else **acc = normalize(d) x 1000** (`0x821f8ff0`, from the listing: the decompile showed -45, a lost lane) |
| 823503F0 | `S_AIM` | entry: anim 2 loop, cap 200, dx = frand(70, 115), dy = frand(-130, -70); body: faces, goal = target + (**-facing x dx**, dy) (the demon's own side), spring (6, 3); when |goal - M| < 15 -> 82350688 |
| 82350688 / 823507E8 / 82350958 / 82350AC0 | `S_B1..S_B4` | each brakes with acc = vel x -5: B1 anim 7 once, 0.4 s; B2 anim 8 loop, 0.5 s, **requests the fang**; B3 anim 9 once, 0.3 s, **releases the fang** (recoil); B4 anim 10 once, 1.0 s; then F7C0 |
| 82350C18 / 82350EC0 | `S_DEATH` / `S_GONE` | see Hit and death |
- Lost target (`0x8245cd58(+0xf3e0) == 0`) outside EFC0 / F300 / F460 / F568 / death: back to F300 with the acceleration cleared. Godot: only when the target node is null.
- Net sync (read 2026-11-15, online only, M5): host send `0x8231dc28`; client receive vt+0x80 `0x8234f278` (flag, host ms, target slot) and apply in the aux update `0x8234e028` (latency offset `+0xf3fc` = |local ms - host ms| x 0.001, target from the slot, state forced to F170 with t = 0); not built (offline: the `0x8243f6d0` host test is true).

## Draw (checklist 4)
- vt+0x24 `0x8234e5b8`: skeleton drawn by `0x823d01a0` (skipped while hidden, `+0xf468` = 0 normal path); the 15 draw-list joints (0, 1, 2, 4, 6, ... 26, table `0x821d8c78`) carry the colour word alpha for the F568 fade. Joint frames are drawn about their OPD pivots (`use_pivot`, like the Fire Demon / Gurkha Master). Mirror: the art faces **left**, a right-facing demon is mirrored (jnt bit 0 + `+0x28` = 1).
- Wings = the OPD sprite object `+0x108` (anim 0 "wings", frames 15..26, 5 ticks each, depth -0.001 behind the skeleton), position M-relative `(bob) + (829210e8) + (829210f8)`; the vector `0x829210e8` = **(0, -5)** (CONFIRMED 2026-11-07: static initializer `0x827e2530` stores lane 0 of `0x821f8ad0` (0) at +0 and lane 0 of `0x821f9130` (-5) at +4). Anim 1 (frames 17 / 27, 1 tick each = a flicker) plays in the dash and the death (`0x8225cec0(.., 1, ..)`).
- Tail = the OPD sprite object `+0xf8` (anim 2 "tail", frames 33..40, 31, 32, depth +0.001, layer 5): hidden until the end state, then shown for 3 s. Position (CONFIRMED 2026-11-08, `0x82350ec0` entry): set once to (`+0xf3d4`, `+0xf3d8` = bob) + `0x829210f0` + `0x829210f8` relative to P; the ctor zeroes `+0xf3d4` (VMX zero vector `0x821f8ad0`) and nothing writes it again, and `0x829210f0` = (0, -5) (static init `0x827e2578`), so the tail sits at **M + (0, bob - 5)** with the bob of that update (the tail stroke `0x823510f8` no longer runs). Godot does the same (shared sprite offset).

## Boxes (checklist 5, `0x8234e800`, `0x82360348`)
- Registered every update except in F460 (hidden), while dying or removed. About the root point R: **sensor rect +-50 x +-50** (flags 0x40000000, handle `+0xf3ec`); with `+0xf3e9` clear one **body rect x +-16, y -27..+42** (0x40000008: hittable, no contact damage; `+0x1c4`); with it set the **pts8 records** of `j_sedm00.jnt2` (7 records, type byte 3 -> 0x40000009, power = ATK `+0xa8`; **0x40000008 in F568**), even / odd indices alternating each update (`+0xf3e4 ^= 1`, 4 / 3 boxes per frame).
- `+0xf3e9` (`0x82360348`): stays set while any registered pts8 box touches a player body, else = "the sensor rect touches a player" (`0x40000003`). A recomputed proximity switch, as the Treant's. Godot `_update_near`, `boxes`, `contact_boxes`.

## Shots (checklist 6, rule 9)
- **Ice shot**: B2 -> aux update `0x8234d9f0` (flag `+0xf45c`) creates **Charlotte's Ice Fang object** (`0x82503558`, vtable `0x821edbd0`, p_ram03 (corrected 2026-11-18), count 5) at M + (4 facing, 0) with the owner id; B3 (flag `+0xf45d`) takes it by its handle, **steps 50 times 10 px down from the target point until the floor test `0x823c2d80` < 0** (the floor point L under the player, placed on the surface), writes the fang's launch vector (`+0x13d4` = L - start) and start (`+0x13dc`), sets its go flag when it has one, and **kicks the demon back: vel = (L - start) x -100, capped to 200 by the next Think**. Godot: `SeaDemonFang.launch` (flies along L - start at Charlotte's 200 px/s, then Charlotte's 3 spikes and timings, `docs/attacks/spell/ice-fang.md`), `_aux`, `_landing`.
- **Fang contract (CONFIRMED 2026-11-07, update `0x82503b08`, listing switch `0x82503b9c`)**: the ctor sets `+0x1508` = 1 for an enemy owner (owner `+8` bit 2); state 0 sets the go flag `+0x1509` = 1 and, for an enemy owner, waits (a player owner launches at once); the demon's release (B3) writes `+0x13dc` = start, `+0x13d4` = L - start (`0x823201d0` = a - b) and, the go flag being set, state 1; **state 1 (`0x82503bf8`)**: visible, pos = start, **v = normalize(L - start) x 200** (`0x821f8c40`, all lanes 200), sprite angle from acos, **SE 0x50** (`SE_EN_GURA_SMOKE_1SHOT`) at the start, state 2; the later states are the shared Ice Fang code (Charlotte's build, ice-fang.md).
- **Rule 9: NOT breakable (CONFIRMED 2026-11-07).** The fang uses the generic object base `0x82481d60` (not the weapon base), which sets `+0xb0` = **0x40000002** for an owner with `+8` bit 2 (enemy) and no bit 1; the region `0x825058b8` registers, for an enemy owner (`+0x1508`), exactly `+0xb0` (the `& 0xfffffff8` form is the player-owner branch): no bit 3, so the player's attacks cannot strike it.
- **Spike count (2026-11-18, Charlotte RE pass):** the demon's ctor call (`0x8234db98` `li r7, 5`) passes 5 as the count and the init keeps it for an enemy owner, so the demon's fang grows **5 spikes** at theta_i = i x 40 - 170 deg (directions (-cos theta, sin theta): 10 / 50 / 90 / 130 / 170 deg up), not Charlotte's level-1 four; everything else as [ice-fang.md](../attacks/spell/ice-fang.md) "Exe read" (sprite `p_ram03`, triangle boxes, shatter). Build: `SeaDemonFang` sets the count 5 once IF-2 lands (charlotte.md fix list 2026-11-18).
- The dash has no object; the death debris objects (`0x82351670`) are effects without boxes.

## Effects (checklist 7)
- **Death debris** (read 2026-11-07) `0x82351540(angle, a)` -> one effect `0x82351670` (effect heap, 0x8c, vtable `0x821e4ee0`, update `0x82351848`, draw `0x82351f30`) at **M** exactly (2026-11-08: `0x82351540` calls the vec2 add `0x824d3cb8(P, 0x829210f8)` twice with the same r4 / r5, which the callee never touches, so there is no second vector): sprite **`data/opd/skill/ram/p_ram03.opd` frame 3** (an ice-shard burst; not the body parts), colour (ff, ff, ff, **0x80**), layer 5 at the skeleton depth + 2, rotated by the angle (vt+0x24 -> draw object +0x38), `+0x74` = a, life `+0x78` = **frand(1, 3)**. State 0: one record per cell of frame 3 (`0x823d1660(.., 3)`, `0x823d5918`), drawn in cell order (CONFIRMED 2026-11-08, both draws inside the cell loop): angle, spin **frand(-2, 2)** rad/s, the cell offset rotated by the angle, accel (0, **frand(50, 100)**). State 1: scale = t x **5** for **0.2 s**. State 2: **palette shift** (sprite `+0x54`) = int(t / a x **15** + **16**) for a s, then 0. State 3: alpha = (1 - t / life) x **128**; each cell: v += accel dt, pos += v dt, angle += spin dt; a solid tile at the cell's point after it has been in the air stops it (v, accel, spin 0); removed at life. Godot `SeaDemonDebris` (4 cells baked one by one, each with its own accel / spin / stop; one random draw per cell INFERRED).
- Swim stroke SE (below) is not a particle. No smoke / blob emitters are made by the class.

## Hit and death (checklist 8)
- vt+0x30 `0x8234d8b8`: base `0x82246df0`; if the state is F300 / F460 and the hit sets the target flag and the attacker resolves (`0x82248c48`): target = the attacker, **-> F170** (a hit wakes it). Godot `_on_hit_alive`. vt+0x84: none. vt+0x58 death request `0x8234e7a0` (also from every Think when `+0x1d2` is set): unless already in 82350C18 / 82350EC0 -> 82350C18. OnDeath `0x8235fdf8`: base OnDeath `0x82247990`, then vt+0x58. Godot `_on_death` (also drops an unreleased fang).
- **82350C18** (death): entry: anim 6 loop, wings anim 1, SE 0xd6 at P, vel = 0, death timer `+0xf460` = 0; body: at > 0.2 s one wave of 3 debris (wave 1), at > 0.5 s wave 2, each followed by **SE 0x45** at M; `t` > 1.5 s -> 82350EC0. **82350EC0**: jnt anim 6 held and hidden, wings hidden, the **tail sprite shown for 3.0 s**, then removed. No boxes while dying (`0x82242798`). Drops / score: the base. Godot `_dying`, `_end_state`, `_gone`.

## Sounds (checklist 9)
| trigger | id | where |
|---|---|---|
| swim stroke, once per wings cycle when the wings time passes 0.33 s | 0xd0 | `0x823510f8` at P |
| emerge start (F568) | 0xd7 | P |
| dash start (82350100) | 0xd1 | P |
| death start | 0xd6 | P |
| each debris wave | 0x45 | M |
No voice, no sound group. Cue-to-file mapping is the project's SE table (AUDIO.md); not listened to.

## Open (named in ENEMY_ROUTINES.md "Sea Demon")
- Death debris: the spawn point's second vector (lost lanes); the net client states, the target point of `0x82448730`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-11-02, table below)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02: param byte = submerged start, Load / Init values, attack delay 3.0 / 1.5 s Hard, no drop, M = P + (0, -40))
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02: all 17 states read; the dash from the listing; **2026-11-15 (Opus): the net path read** (online only, M5, not built): the host's aggro entry sends a sync (`0x8231dc28`, from F300 / F460 when `0x8243f6d0` is true); a client's vt+0x80 `0x8234f278` stores {flag, the host clock in ms, the target's player slot} under the lock `+0xf410`, and its aux update `0x8234e028` applies it once: latency offset `+0xf3fc` = |local ms (`0x82440f20` x 1000) - host ms| x 0.001 (`0x821de404`, sign by the order, `0x821df940` = -0.001), target `+0xf3e0` = the player of that slot (`0x82440ec0`), state forced to F170 with t = 0, so the client's aggro wait is 1 s - the latency. Offline every branch is built)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02: pivots, wings behind, bob, emerge fade, mirror; the wings vector `0x829210e8` (0, -5) CONFIRMED 2026-11-07)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02: sensor +-50, body rect, pts8 parity, F568 no contact, none while hidden)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-07: the ice fang = Charlotte's object; launch contract read (state 0 wait, state 1 = start + normalize(L - start) x 200, SE 0x50); NOT breakable (`+0xb0` = 0x40000002, no bit 3))
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-07: debris read and built; 2026-11-08: p_ram03 frame 3 baked per cell (`tools/bake_opd_tree.mjs` PART_PNGS, `frames/003_p0..3.png`) and each of the 4 cells falls / spins / stops on its own (`sedm_debris_test`); the spawn point is exactly M and the per-cell draws are CONFIRMED, 2026-11-08)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02: table above)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02: FACTS lines, ENEMY_ROUTINES "Sea Demon")
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-02: `sedm_render.gd`: idle, wake, hover, lunge / brake / wind-up / dash, ice shot with fang, param 1 emerge, death waves + end sprite, nothing left 5 s after; `sedm_exe_test` frees the pieces and the unreleased fang; looked at by the author, not seen in play)
- [x] 12. Tests pass (2026-11-02: `sedm_exe_test`, `sedm_spawn_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): no base terrain in the exe: no floor / wall probes registered anywhere in the class (flies)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **13/13 (2026-11-15: the net path read, online-only, M5)**; 2026-11-07: 11 ticked + 1 partial (step 3: net client states) (step 7 closed 2026-11-08: per-cell debris). Open lines: ENEMY_ROUTINES.md "Sea Demon".

## Routines (coverage, 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe sedm` (class `sedm`, factory 0x8234d340, ctor 0x8234cf68, vtable 0x821e4e30: 44 slots, base 0x821e1500). **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_sea_demon.gd`.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8234d230` | destructor | (node freed) | FAITHFUL |
| +0x08 `0x8234d390` | load | `setup`, `_init_state` | FAITHFUL |
| +0x10 `0x8235f410` | driver | EnemyBase | FAITHFUL |
| +0x24 `0x8234e5b8` | draw | JntPlayer + wings sprite | FAITHFUL (wings offset INFERRED) |
| +0x30 `0x8234d8b8` | hit received | `_on_hit_alive` | FAITHFUL |
| +0x4c `0x82360488` | set.dat param | `param` | FAITHFUL |
| +0x58 `0x8234e7a0` | death request | `_on_death` | FAITHFUL |
| +0x68 `0x8234d5f0` | Init | `_init_state`, `_place_sprite` | FAITHFUL |
| +0x6c `0x8234d9f0` / `0x8234e028` | aux update (fang) / net | `_aux`, `_landing` | INFERRED (fang contract); net NOT BUILT (offline) |
| +0x70 `0x8234e1b0` | Think | `_think`, `_run` | FAITHFUL |
| +0x80 `0x8234f278` | net sync receive (flag, host ms, target slot) | - | NOT BUILT (online only, M5; read 2026-11-15) |
| +0x88 `0x8235fdf8` | OnDeath | `_on_death` | FAITHFUL |
| +0x9c `0x8234e800` / `0x82360348` | boxes / near latch | `boxes`, `_update_near` | FAITHFUL |
| `0x8234efc0 .. 0x82350ec0` (17 states) | state functions | `_idle` .. `_gone` | FAITHFUL (tail `0x823510f8` bob phase) |
| `0x8234ecb0` / `0x8234ee40` / `0x8234eeb8` | spring / face | `_steer`, `_face` | FAITHFUL |
| `0x82351028` | attack pick | `_pick_attack` | FAITHFUL |
| `0x82351238` / `0x82351328` / `0x82351400` | target delta / room test / awareness | `_delta`, `_same_room`, `_aware` | FAITHFUL (target point INFERRED) |
| `0x82351540` / `0x82351670` / `0x82351848` / `0x82351f30` | debris spawn / object / update / draw | `_debris`, `SeaDemonDebris` | FAITHFUL (per-cell split built 2026-11-08; per-cell draws CONFIRMED) |
| `0x82503558` | Ice Fang object | `SeaDemonFang` (Charlotte's) | INFERRED launch |

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): `0x8234d9f0` writes M = P + (0, -40) (`0x829210f8`), no bob (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".
