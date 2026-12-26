# Fleaman (`nirus`)

Source: patched `default.xex` 0.0.2.4, listings with FP/VMX decoding (method: amala.md). Tags CONFIRMED / INFERRED / unknown as in ENEMY_AI.md. Checklist run 2026-11-02 (Sonnet): Load / Init / state 0 / boxes / damaged / OnDeath and the state 7 death listing re-read (constants from `default.pe`). Godot: `godot/enemies/fleaman/enemy_fleaman.gd`; tests `fleaman_test`, `fleaman_exe_test`; render `godot/tests/tools/fleaman_render.gd`.

## Class
- Factory `0x8233e130` (0xf3f4), ctor `0x8233dfc8`, vtable `0x821e4a08`. Slots: +0x24 `0x82316718` (shared draw), +0x4c param `0x8233e528`, +0x68 Init `0x8233e1e8`, +0x70 Think `0x8233e558` (9 states, CTR chain), +0x84 damaged `0x8233ff78`, +0x88 OnDeath `0x8233ffa0`, +0x9c hitboxes `0x82340000`. CONFIRMED.
- Init: sprite flip from the set.dat facing (`+0x78` sign), draw depth = `(u16 this+6)*0.001 + global` on every part (part vt+0x78 `0x8225c260` writes sprite `+0x60` = the depth inside the render layer, STAGES.md; corrected 2026-10-31, was read as an anim speed). CONFIRMED code.

## Data
- EnemyParam row 7: HP 5, ATK 8, DEF 0, EXP 100, item 1560 (rate 50 per mille), rare none, soul 1682 (rate 20), resists [-10,0,-10,0,0,0,0,0,-100,-100,-100]. CONFIRMED.
- OPD `p_nirus.opd`: 21 frames, 1 exported anim (`A_RIDER`, frames 0..4, not used by the class). **Resolved 2026-11-02**: Load `0x8233e180` makes a frame-part sprite with `0x82242c88(this, 6)` (it builds the part with vt+0x34(OPD data, frame index 6), CONFIRMED in the decompile) into `+0xf8` and hides the body sprite; the Think then picks the frame index 6 / 7 (idle twitches), 8 (rising), 9 (falling), 10 (rising, low) on it. So the shown art is OPD frames 6..10 `SEMUSHI_0..4` (24 x 24, pivot (75, 50), body box (72, 43, 8 x 18) = (-3, -7)..(5, 11) from the pivot; frames 11..19 have the same pivot, boxes only on 6..13 / 15..19).
- set.dat `param` (+0x4c, CONFIRMED): low nibble 0 -> mode 0, 1 -> mode 1, other -> mode 2 (`+0xf3dc`). stage00_00 has 13, all param 0.
- Hitboxes: none in state 3 (mode 2 waiting), else OPD boxes (`+0x1c4` = -1 first). CONFIRMED.

## Spawn, draw, boxes, death (steps 2, 4, 5, 7, 8; read 2026-11-02)
- **Init `0x8233e1e8`**: both sprite lists flipped by `+0x78` (< 0 -> 0, else 2), per-instance draw depth on every part (not applied in Godot); no probe, no param. **State 0 (first Think, `0x8233e558`)**: mode 0 -> state 2, mode 1 -> state 1: `0x82243b90(this, box)` with the frame part's box 0 (vt+0x84(..., 0, 0); no +3 shift, probe = box bottom - 1), `+0x11d` = 1, so the base first-update drop runs: a 100 px ray from the pivot, the probe point on the surface -> Godot feet = box bottom = pivot + 11 (`EnemyFleaman._first_drop`, `BodyProbe.exe_drop`); mode 2 -> state 3, `+0x11d` = 0 (no drop). The Think first copies the target point (+0x60 / +0x64) to `+0xf3a8 / +0xf3ac`; any other state value >= 9 hides the object.
- **Position = pivot**: every frame 6..19 has pivot (75, 50), the exe position (part 0) is the set.dat point; Godot position = feet = 11 px below (`stage_objects` adds `FEET_BELOW`), `origin_shift` (-75, -61), `_pivot_x()` 0 (mirror about the pivot). The notice box (200 px around part 0, same room), the room probe `0x8233f808` (part 0 + (vx, 0)) and the turn-toward test all use the pivot / target point (the old build used the feet and anchored the art 13 px off).
- **Boxes `0x82340000`**: handle `+0x1c4` = -1, state 3 (mode 2 waiting) -> nothing, else the shared `0x82245af8` (the frame box of the shown part; flags 0x40000009, power ATK, re-hit `+0x208`). **Damaged `0x8233ff78`**: state 1 or 2 -> 4. **OnDeath `0x8233ffa0`**: base rewards, state 7, sub 0, `+0xf3bc` = 0.
- **Death state 7** (one update, listing `0x8233f4c8..0x8233f7f8`): SE `0xab` at (int part x, int part y); (1) a p_com00 effect (`0x8222d4d0`, type 0 = anim 0, depth 65535) at part 0, scale 1.5 (`0x821c67c8`), velocity (0, -5) (`0x821d8f54`), acceleration (0, -frand(100, 400)) (`0x821c4464` / `0x821eb7e0`); (2) a burst emitter `0x82228780` at part 0: radius 10 (`0x82103b00`), 0.2 s (`0x82103d38`), 5 objects, factory `0x8233f928` = the same p_com00 flame (scale 1) with velocity (0, -10) (`0x821c123c`) and acceleration (0, -frand(100, 400)); (3) `0x8233fa10`: a second emitter radius 5 (`0x821d8700`), 0.4 s (`0x821c06c4`), int(10 x +0x88 scale) + 1 = 11 objects, factory `0x8233fb48` = a flame blob (`0x824970a0`): drift (0, -frand(0.2, 0.5)), damping frand(0.85, 0.95) per axis, colour 0xFFCC7F99, fade after 0.3 s (`0x821c1240`); then state 8, `+0x120` = 0, velocity 0. Godot `_death_effects`: `FxSprite`, `FxBurst`, `FxBlob` (each frees itself). State 8 hides the object.

## Jump table (CONFIRMED, `0x82903ab0`, {vx, vy} px/s)
| i | vx | vy |
|---|---|---|
| 0 | 30 | -100 |
| 1 | 100 | -300 |
| 2 | 150 | -450 |
| 3..5 | 0 | -100 / -300 / -450 |
| 6..8 | -30 / -100 / -150 | -100 / -300 / -450 |
- Height class `+0xf3d0` from vy: <= -450 -> 2, <= -300 -> 1, <= -100 -> 0 (picks the air anim). Air: `vy += 1500*dt`, vy clamped to 700; vx from the table (sign flips by facing logic below). CONFIRMED.

## States (`+0xf3a4`, sub-state `+0xf3b8`)
- **0 setup** by mode: mode 0 -> state 2 (snaps to floor `0x82243b90`, `+0x11d` = 1); mode 1 -> state 1; mode 2 -> state 3 (`+0x11d` = 0). `+0x11d` = base gravity / floor-snap enable (built on `EnemyTerrain`, BT, 2026-12-04, step 13; the old INFERRED tag is gone).
- **1 crouch wait (mode 1)**: counter `+0xf3bc` is a float in **seconds** (+= dt after the test; listing `0x8233e684`, 2026-11-08: the old "frames" reading was wrong): int(counter) % 60 == 0 -> frame 6, else % 30 == 0 -> frame 7, so the twitch is frame 6 for the first second, frame 7 at 30..31 s, frame 6 at 60..61 s (idle twitch). Player in a 200 px box (vt+0xb0 `0x8233fc70`(200,200,200,200): the target point `+0x60` copied to `+0xf3a8` each Think, box around part 0, and the same room id `0x823c3150`; 2026-10-31) -> state 4. CONFIRMED.
- **2 hop in place (mode 0)**: `+0x11d` = 0 every update; sub 0 -> sub 1; sub 1 picks `rand(3,6)` = a vertical hop (table 3..5) into `+0xf3c0 / +0xf3c4` (the base velocity `+0x80` is not touched), player in 200 px box -> state 4 (counter 0), sub 2 either way; sub 2 airborne (air step below), on landing back to sub 1 (no SE). CONFIRMED.
- **3 wait (mode 2)** (listing `0x8233eac0`, 2026-11-08): no probe set yet (`+0x125` = 0), so `0x82240348(this, 1, 0)` is the floor probe `0x823c2d80` at the point + (0, 1); while that point is inside a floor it waits (no boxes), else it registers frame 6 box 0 (`0x82243b90`) and goes to state 2 (sub 0 -> 1: hops from where it is; no gravity of its own, `+0x11d` stays 0). CONFIRMED. No stage places param 2.
- **4 chase hops** (re-read 2026-10-18, `0x8233ed90..0x8233f054`): sub 0 (entry) plays **0x9a `SE_EN_NOMI_JUMP`**, sub 1. Sub 1: `i = rand(0,9)`; when save byte `+0xfc4` is **0** (normal mode; set = hard, COMBAT.md) 1 in 3 (`rand(0,3)==0`) -> `rand(3,6)` vertical. vx/vy = table entry **with its sign** (not along the facing); height class from vy. Sprite flip (vt+0x74): `rand(0,3)==0` turns it toward the target (`+0x60`: flip 0 and dx > 0 -> 2, flip 2 and dx < 0 -> 0); then `rand(0,40)==0` reverses vx when it points against the old flip (flip 0 and vx > 0, else vx < 0). Probe `0x8233f808(vx)` false -> `rand(3,9)` (= 3..8) when vx > 0 else `rand(0,6)` (= 0..5), vx/vy from the table, class kept. **The probe is a room test, not a wall / edge probe** (listing 2026-10-30; the decompile drops the call site): `0x823c3150` (room id at a point) at part 0 + (vx, 0) - the whole x speed in px, y offset `0x821f8ad0` = 0 - compared with the room id stored at spawn (`+0xe4`); it returns false when the hop would land outside the spawn room. Godot tests a 16 px wall/edge probe before this change (INFERRED, wrong). Part 0 = origin and the -8 row are INFERRED. No second probe after the re-pick. Sub 2 airborne; every landing plays 0x9a and goes to sub 1. CONFIRMED; flip 0 = art direction (left) INFERRED.
- **Air step** (states 2/4 sub 2, listing `0x8233e76c..0x8233e990` / `0x8233eb3c..0x8233ed8c`, 2026-11-08): `g += 1500 dt` (`+0xf3c8`); `+0x80 = (f3c0, min(f3c4 + g, 700))`, `+0x84` > 250 -> **250** (`0x821c4440`); head probe in a ceiling (`0x822403e0`) -> `f3c4` = 0 (the gravity term stays, so it falls at once at speed g); frame from `+0x84`: rising with class 1/2 -> 8, `vy > 20` with class 1/2 -> 10, else 9 (no frame 6 on landing); landing = `0x82240348(this, 1, 0)` = not `+0x126` (in-air flag of the last base resolve) and `+0x84` >= 0 -> `+0x84` = 0, sub 1, g = 0 (state 4 also plays 0x9a); the head test runs again. The move itself is the base mover vt+0x74 (pos += `+0x80` dt, 8 px / frame cap) before Think and the base resolve `0x82243ea8` after it, with gravity off (`+0x11d` = 0) and the probe set of frame 6 box 0 (head pivot + (1, -6), feet pivot + 10 at x 1 / -4 / 4, one wall probe (4, 2) tested at x +-5): walls and ceilings push the point out, vx is never stopped; `EnemyFleaman._physics_process` = `EnemyTerrain`. The base velocity is only written in sub 2, so after a landing the old vx keeps moving it on the ground for the landing update, the pick update and the first air update (as the exe). In state 2 the notice test runs at take-off (the hop then lands in state 4).
- **5 knocked back**: sub 0 builds a push vector from the hitter, `vy` = 200 (set as `+0xf3c4`), sub 1 falls with gravity 1500 until on ground -> state 4. vx = `f3c0 * 1.5 * dir.x` with dir = normalised vector from the target (`+0x60`) to part 0. **No code writes 5 or 6 to `+0xf3a4`** (ctor, Think, +0x84 -> 4, +0x88 -> 7 are the only writers in the class): dead code, not built. CONFIRMED.
- **6**: sub 0 stores a direction vector from its part position, sub 1 (used by state 5 setup). INFERRED.
- **7 death** (OnDeath sets 7): see "Spawn, draw, boxes, death" (SE 0xab, flame, two emitters, burn blobs; all built 2026-11-02); state 8. CONFIRMED.
- **8 gone**: hidden (`+0x15` = 0), vt+0x44(0). Respawn: zones only.
- Damaged (+0x84): in state 1 or 2 -> state 4 (a hit wakes it). CONFIRMED.
- Attack: contact only (ATK 8 on OPD attack boxes).

## Sounds
| action | id | cue |
|---|---|---|
| each chase hop take-off | 0x9a | SE_EN_NOMI_JUMP |
| death | 0xab | SE_EN_FIRE_OUT |

## Open
- Per-instance draw depth: read 2026-12-24 (last section), nothing to build.
- Player-facing questions for V: roadmap M1/20-Fleaman "Questions for V".

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (param low nibble -> mode 0 / 1 / 2; Load = frame part 6 in `+0xf8`, body sprite hidden; Init = flip + draw depth only; state 0 modes 0 / 1: probe with the frame part's box + `+0x11d` = 1 -> the base 100 px drop from the pivot; mode 2: no drop; position = pivot (75, 50), feet 11 px lower; no sound group)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (states 0..4, 7, 8 CONFIRMED; 5 / 6 have no writer; 2026-11-08: state 0's `0x82243b90` registers frame 6 box 0 (-3, -7, 5, 11 about the pivot) as the probe set, the hop runs with `+0x11d` = 0, its own vx / vy terms + gravity accumulator, the base mover + base resolve `0x82243ea8` (`EnemyTerrain`, gravity off) push it out of walls / ceilings, landing = the resolve's in-air flag; head bump zeroes the vy term only (`0x822403e0`); crouch counter in seconds; mode 2 waits only while inside a floor; `fleaman_head_probe_test`)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (frames 6..10 shown on the frame part, every frame 6..19 pivot (75, 50) = the exe position, mirrored about it; body box bottom 11 px under it)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (`0x82340000`: handle -1, none in state 3, else the shared `0x82245af8` = the OPD frame box, flags 0x40000009, power ATK)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): none (the class creates no shot; only effects)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (death: p_com00 flame scale 1.5 + two emitters + burn blobs, all read from the state 7 listing and built; `fleaman_exe_test` checks they free themselves)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal
- [x] 9. Sounds: every SE / voice id and its trigger
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (`fleaman_render.gd`, `fleaman_exe_test`)
- [x] 12. Tests pass (`fleaman_test`, `fleaman_exe_test`, shared enemy tests)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): on the shared base path (ENEMY_AI table: done): state 0 `0x82243b90` frame 6 box 0, `+0x11d` per mode, air step on the base mover + resolve `0x82243ea8`
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/c/d done 2026-12-11, Sonnet; b built 2026-12-11: PS3-nirus-1, see "PS3 audit fix list")
  - [x] a. INFERRED items and what we ship: (1) per-instance draw depth `(u16 this+6) x 0.001` not applied (Godot tree order, `enemy_fleaman.gd`); (2) sprite flip 0 = the art direction, left (`art_dir`); (3) state 6 (dead code, no writer; not built); (4) "part 0 = origin and the -8 row" of the old wall probe (stale since the probe was found to be a room test 2026-10-30); (5) the stale tag "`+0x11d` INFERRED = gravity / floor-snap" in the States list (built on `EnemyTerrain` since BT, 2026-12-04, step 13). No INFERRED value shipped.
  - [x] b. Cross-checked against the PS3 class `Nirus` (vtable map) and PS3 code (`tools/ppcdis.mjs` on the unencrypted ELF): **1 mismatch, fix `PS3-nirus-1` below** (the death flame objects are additive). Own overrides vs Xenon vtable `0x821e4a08` (Xenon N = PS3 N+1; ten Xenon own slots all present): 3 `Initialize` = +0x08 Load `0x8233e180` (PS3 88 B); 10 `Draw` = +0x24 shared draw `0x82316718` (36 B); 20 `SetInitParameter(uint)` = +0x4c param `0x8233e528` (64 B vs ~0x30); 27 `PostInitLoading` = +0x68 Init `0x8233e1e8` (1016 B); 29 `UpdateParallel` = +0x70 Think `0x8233e558` (6416 B); 34 `OnDamage` = +0x84 `0x8233ff78` (32 B); 35 `OnDead` = +0x88 `0x8233ffa0` (76 B); 40 `SetHitRect` = +0x9c `0x82340000` (64 B); 45 `Check(float x4)` = +0xb0 `0x8233fc70` (768 vs 0x308 = 776). Private: `CheckRoom(float)` (260 B) = the room probe `0x8233f808` (288 B), called **once** (UpdateParallel, `0x124f0c`; ELF `bl` scan) like the single re-pick probe in the doc; `CheckWall(float)` (480 B) has **no caller** on PS3 (dead code), consistent with the doc's finding that the hop probe is a room test, not a wall test, and with Xenon having no 480-B wall helper; `AddSpark(Point2)` (312 B, one call site in UpdateParallel `0x1253d4`) = the death spark factory `0x8233f928`-`0x8233fa10`; `CreateObj` (216 B) not examined. States are inlined in `UpdateParallel`. **Rule 9 stays: nothing to break**: PS3 `Nirus` has no `CShot_*` / shot class, only effects. Godot `enemy_fleaman.gd` read against the doc: jump table {30/100/150, -100/-300/-450} and the 3..5 / 6..8 rows, g 1500, caps 700 / 250, height classes, frame picks 8 / 9 / 10, the crouch twitch (60 / 30 s), notice box 200 + room id, `rand` picks (rand(0, 9) as 0..8, 1 in 3, turn 1 in 4, reverse 1 in 40, probe re-pick 3..8 / 0..5), SE 0x9a on entry and every landing, SE 0xab at death, the three-part death state: matches except the blend of the two p_com00 flame objects (fix list).
  - [x] c. More from the demo: names (`CheckRoom` = `0x8233f808`, `CheckWall` = dead on PS3, `AddSpark`, `Check`, `SetInitParameter`) and the single-call-site confirmation of the room probe. No data / shader.
  - [x] d. INFERRED items the demo cannot settle: (1) depth, (2) art direction and (4) are host or art-convention items; PS3 symbols give no field layout. Confirmed by the PS3 call-site scan (not by Xenon alone): the hop probe is the room test (`CheckRoom`, one caller; `CheckWall` unused). Stale tag (5) fixed in the States list in this audit; FACTS.md has no line to change.

## PS3 audit fix list (2026-12-11, Sonnet; for a Sonnet builder; Xenon code is the value source)
**BUILT 2026-12-11 (PS3-nirus-1):** godot `f1d0d39`, test `fx_spark_test` (material / anim table / source scan) + `fleaman_exe_test`.

**PS3-nirus-1 death flame objects are additive** (Think state 7: `0x8233f588..0x8233f594` `li r4,0` + `bl 0x8222d4d0` for the big flame (scale 1.5, velocity (0, -5)); factory `0x8233f928`: `li r4,0` + `bl 0x8222d4d0` at `0x8233f96c` for each of the 5 burst flames (velocity (0, -10)). The ctor `0x8222d4d0` writes `+0x5b` = 1 and the sprite `+0x8c` = 1 = **additive blend**, the finding of PS3-ent-1 in [ent.md](ent.md); neither call is followed by a `vt+0x38` layer call). Godot now: `enemy_fleaman.gd:303` `FxSprite.spawn(par, 0, at)` and `:309` `FxSprite.spawn(par, 0, p)` (normal blend, `fx_sprite.gd:22-45`). Build: spawn both through the shared additive spark (`OpdLoader.make_material(FxSprite.DIR, OpdLoader.BLEND_ADD)`, as `FxSprite.contact_puff`, `fx_sprite.gd:68`; best one `FxSprite.spark`, see PS3-ent-1); keep scale 1.5 / velocities / accelerations. Test: the 6 objects' material is the additive shader; look at `fleaman_render.gd` death + 5 s. The burn blobs (`0x824970a0`) were not checked for a blend flag.
## Routines (coverage, 2026-10-31)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe nirus` (vtable `0x821e4a08`: 10 own slots, 14 class-private functions, no child vtables). Status: **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_fleaman.gd`.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8233e0d8` | destructor: base only | - | FAITHFUL (nothing own) |
| +0x08 `0x8233e180` | load: base load, frame part `+0xf8[0]` = OPD frame 6 (`0x82242c88(this, 6)`), body sprite hidden | `show_frame(6..10)` | FAITHFUL (2026-11-02: frame indices on the frame part) |
| +0x24 `0x82316718` | shared draw | EnemyBase | FAITHFUL |
| +0x4c `0x8233e528` | set.dat param -> mode 0 / 1 / 2 | `_init_state` | FAITHFUL |
| +0x68 `0x8233e1e8` | Init: flip from `+0x78`, per-instance draw depth `(u16 this+6) x 0.001` (sprite `+0x60`) | `_init_state` | FAITHFUL flip; INFERRED: per-instance depth not applied (order among overlapping instances) |
| +0x70 `0x8233e558` | Think: first copies the target point `+0x60/+0x64` to `+0xf3a8/+0xf3ac`, states 0..8, air step (g 1500, cap 250) | `_think`, `_air`, `_chase_jump`, `_enter_chase`, `_first_drop` | FAITHFUL states 0..4, 7, 8 (state 0 drop from the pivot 2026-11-02; air collision = base mover + resolve `0x82243ea8` through `EnemyTerrain` 2026-11-08); states 5 / 6 dead code (no writer), not built |
| `0x8233f808` | jump: table entry -> vx / vy, height class | `_jump` | FAITHFUL |
| `0x8233f928`, `0x8233fa10` -> `0x8233fb48` | death effects: p_com00 flame factory (vel (0, -10), accel (0, -frand(100, 400))), emitter (radius 5, 0.4 s, 11 burn blobs), burn blob factory | `_death_effects` | FAITHFUL (2026-11-02) |
| +0x84 `0x8233ff78` | damaged: state 1 / 2 -> 4 | `_on_hit_alive` | FAITHFUL |
| +0x88 `0x8233ffa0` | OnDeath: base rewards, state 7, sub 0, `+0xf3bc` = 0 | `_on_death` | FAITHFUL (SE 0xab in state 7) |
| +0x9c `0x82340000` | boxes: none in state 3, else OPD boxes | `boxes` | FAITHFUL |
| +0xb0 `0x8233fc70` | notice test: point `+0xf3a8` (= target point) inside the box around part 0 **and** same room id `0x823c3150` | `_player_near` | FAITHFUL since 2026-10-31 (used the feet, no room test) |

Child objects: none constructed by the class (the death effects use host effect classes, NOT BUILT).

## Roadmap questions read 2026-12-24
**Per-instance draw depth (CONFIRMED value; no build item).** Init `0x8233e1e8` gives every part of both lists depth `0x82920e2c` + (u16 `+6`) x 0.001. The global is **10000** (static initialiser `0x827e0d98`), layer 3 (sprite default), so Fleamen sit in the normal enemy band behind the players. `+6` is the low half of the object handle = the slot number (FACTS "Object handles"): slots are handed out in rising order and reused first in, first out after 4095 objects. Of two overlapping Fleamen the later-created one is therefore in front, except after the slot numbers wrap. Godot draws later siblings on top at equal z, the same rule. INFERRED: that both create the enemies of a stage in the same order (set.dat order).

Read against the original side by side 2026-12-26 (M8/06): `0x8233e558`: same as ours.
