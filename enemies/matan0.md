# Moldy Corpse (`matan0`)

Source: patched `default.xex` 0.0.2.4. The Ghidra decompile of the Think drops its state switch (a `mtctr` + `bdzf` chain: "unreachable block" warnings), so the states were read from `ppcd.py` listings with the `vmx128.mjs` overlay (2026-10-29); walk state and spore spawn re-read for lanes audit row 13 (2026-10-30). Tags as in ENEMY_AI.md. Godot: `godot/enemies/moldy_corpse/enemy_moldy_corpse.gd`, test `tests/enemies/moldy_corpse_test.gd`.

## Class
- Factory `0x8232e730` (0xf500), ctor `0x8232e5c8`, vtable `0x821e45c8`. Slots: +0x08 load `0x8232e780` (sound groups 0x32, 0x35, 0x34; six parts in `+0xf8`, part 4 scaled 0.8), +0x1c Tick `0x822fda20` (shared with cyupa), +0x68 Init `0x8232e910` (drop to floor `0x82243b08`), +0x6c spores `0x8232ebd0`, +0x70 Think `0x8232ed70`, +0x84 damaged `0x8232f958`, +0x88 OnDeath `0x8232f9a0`. CONFIRMED.
- EnemyParam row 14 (HP 15). OPD `matan0`: feet origin (no shift). Anims: 0 idle, 1 crouch (frames 2..9), 2 wiggle, 3 / 4 / 5 grow back up, 6 walk (4 frames x 16 = 64 ticks), 7 spore puff, 8 turn, 9 death (108 ticks), 10 spore smoke. CONFIRMED indices, names INFERRED from the art.

## Player check `0x82330848(lo, hi)` (CONFIRMED)
True when the target `+0xf4c8/cc` (= `+0x60 / +0x64`, the player's body centre; copied at load and at the head of every Think, listing `0x8232ed8c..0x8232eda8`) is inside x `[x + lo, x + hi - 20]`, y `[y - 100, y + 80]` of body part 0 and the room id at part 0 + **(0, -20)** equals the room id at the target (`0x821f8b00` is added to the splatted y only; the same code as grasha's `0x82322610`; re-read 2026-10-31, was written as `(x - 20, y - 20)`). The walk's behind test and the turn's face call (`0x82242a88(this, +0xf4c8)`) use the same point. Godot `player_near` / `_tp` (used the feet and (x - 20, y - 20) until 2026-10-31).

## States (`+0xf3a4`, sub `+0xf4d8`; dir `+0xf4e8` = +1 when the body sprite is flipped, else -1)
- **0**: anim 0, -> 1. **1 wait**: player check (-200, 200) -> 2.
- **2 rise**: sub 0 anim 1; sub 1 vel.x 0, at anim end anim 2; sub 2 anim 2 three times (counter `+0xf4ec` > 2), then **SE 0x63 `SE_EN_MOLDCORPS_KINOKO`** at the body, anim 3; sub 3 -> anim 4; sub 4 -> anim 5, state 3.
- **3 stand**: vel.x 0, timer `+0xf4e4 += dt`; player check (-200, 200) and anim done and timer >= 1.0 s -> 4.
- **4 walk**: sub 0 anim 6 loop. Sub 1: speed accumulator `+0xf4e0` is reset to 0 while the anim tick is in 19..34 or 51..64, else +3 per frame; **vel.x = dir x (acc + 10)** px/s (a lurch: two steps per 64-tick cycle, about 10 -> 64 px/s; dir copied to `+0xf4d0`, acc + 10 to `+0xf4dc`, the product by vmulfp128 at `0x8232f274`). n = unit(target `+0xf4c8` - body part 0): **behind = n.x < 0 facing right or n.x > 0 facing left** (strict, listing `0x8232f354..0x8232f3ec`), and `rand(0, 100) == 0` (0..99) -> state 5 (anim 8, acc 0, timer 0). Then, **every frame regardless of that** (not an else), timer `+0xf4e4` += dt and a second `rand(0, 100) == 0` with the player check (-100, 100) -> state 6 (acc 0, timer 0, sub 0): on a frame where both hit, the spores win. Edge probe `0x82330b90` (listing + vmx128 overlay `0x82330bc0..0x82330d78`, re-read 2026-10-31): walkable when `0x8224e7c0((x + dir x 15, y), 5)` finds floor within 5 px below that point **and** the line test `0x8224eaf8` from **(x, y - 25)** (`0x821f9310`) along (dir, 0) over **15** px (f1 = `0x821c4528`) hits nothing; else vel.x = 0. CONFIRMED (the +3 is per frame, not dt-scaled).
- **5 turn**: vel.x = 10 x old dir (`0x821f89d0`); at anim end face the player (`0x82242a88`), state 4 (anim 6, acc 0).
- **6 spores**: sub 0 vel.x 0, anim 7; sub 1 waits for anim tick > 10; sub 2 sets the spawn flag `+0xf4fc`; sub 3 at anim end -> state 4.
- **Think tail**: not on ground (`0x82240348(this, 1, 0)`) -> vel.y += 5 per frame (300 px/s^2 at 60 Hz). CONFIRMED.

## Spores (vt+0x6c `0x8232ebd0`)
In state 6 with the flag set: burst `0x824dac28(owner, pos, flip, 2)` at **body part 0 + (10 x dir, -30)** (`0x82103b00` x `+0xf4e8`, vector `0x821f8c30`; flip = the body sprite's vt+0x74; listing `0x8232ec28..0x8232ed60`, CONFIRMED). It is the **same object as Charlotte's Poison Spores** (characters/charlotte.md 3c, `CharlottePoisonSpores`): type 2 -> 4 harmful spores + 4 smoke, cue 0x50. Damage: spore setup calls `0x82533878(8, 0xf, owner)`, which returns the owner enemy's ATK for an enemy owner (as for the bone shot): **ATK**, INFERRED by that analogy. Element / ailment bits `0x82533088(8, 0xf)`: poison 0x4000 (FACTS), flags 0x40004001 in Godot (CONFIRMED). Godot: `EnemyMoldSpore` (subclass of the Charlotte class, joins `stage.bones`).
- **Rule 9: the spores are not breakable** by player attacks: the spore init `0x824dafe8` sets the hit flags `+0xb0` = `0x82533088(8, 0xf, ..)` with no target bit 8 (compare the Acidic Bubble's `| 8`, grasha.md); the burst object has no hit region. CONFIRMED flags. Godot spores have no `take_player_hit` (test).

## Death
OnDeath `0x8232f9a0`: base rewards, state 8. Sub 0: cue **`VX_MOLDCORPS_OUT`** (by name, `0x821e45b0`), vel.x 0, anim 9, two cap pieces `0x8232ff80(-dir, 4)` / `(dir, 5)` (see "Effect parts"). Sub 1: anim tick > 100 -> anim held, fade `+0xf4f0` += 8 per frame; alpha 255 - fade <= 0 -> state 9 (hidden). CONFIRMED.

## Effect parts (CONFIRMED, listing + vmx128 overlay, 2026-10-31)
Load `0x8232e780` makes six sprites in `+0xf8` from the enemy's own OPD (`0x82242c88(this, frame)`): parts 0..3 frame 50 (green thread), part 4 frame 53 (big cap, scale 0.8), part 5 frame 52 (small cap). Each has a 0x30-byte record at `+0xf3a8 + i x 0x30` (ctor `0x8232e5c8`: zero, `+0x24 / +0x28` = -1, `+0x2c` = 0). Init mirrors every part (vt+0x70(2)) when facing right; a later turn flips only the body. Depth (part vt+0x78): threads 1.1, caps 0.8, below every other layer-3 item. Units are px and frames (one step per Think call, no dt); the parts skip frames where the Think does not run. Godot: `godot/enemies/moldy_corpse/mold_part.gd` (`MoldPart`), test `tests/enemies/moldy_corpse_parts_test.gd`.
- **Threads** `0x8232fa00(this, i)`, i 0..3, called from the Think head in every state but 0 / 1 / 2 (so a corpse killed before standing starts them at death). First call: start at body + (0, -15), v = normalize(0, rand(-1.5, -1.3)) = (0, -1), k = rand(0.5, 1), rise = 1.9 k, heading = rand(-10, 10) + {50, 70, 110, 130}[i] - 90 deg. Each call: the heading bounces at +-45 deg (sway sign starts -1, so all swing left first), heading += sway x 0.04 x rand(0.1, 1); sprite angle -50 deg - heading (exe y-up); x += cos(heading - 90 deg) x rand(0.5, 1.5); y += v.y x rise + 0.012 t - 0.6 sin(heading); t > 200 -> fade += 8; alpha 255 - fade < 0 -> hidden for good; t += 0.8. One flight per enemy object (t only grows): gone after 282 calls.
- **Cap pieces** `0x8232ff80(d, i)`, i 4 / 5 with d = -dir / +dir, from death sub 0. Start: body + (2d / 3d, -25), piece 4 mirrored when d < 0 and piece 5 when d > 0, r = rand(0.2, 0.6), v = normalize(r d, -1 - r), speed (i - 4) x 0.1 + 3. Each call: x += v.x, y += v.y x speed + 0.05 t; once t > 20 + rand(5, 10) x (i - 4): three smoke emitters `0x82330600` at the piece +- rand(-5, 5) (burst `0x82228780`, radius 15, 0.5 s, 20 objects of `0x823306e0` = p_com00 smoke `0x8222dd18` anim 0x21 `ani_smoke02` looping, life rand(0.2, 1.08) s, alpha byte 80..254 fading to 0, velocity (0, -rand(10, 50)) px/s, layer-3 depth 25000), the piece hides and plays **SE 0x64 `SE_EN_MOLDCORPS_OUT`**. Piece 4 bursts on its 22nd call, piece 5 between the 27th and 32nd.
- Damaged hook vt+0x84 `0x8232f958`: a hit in state 1 -> 2 (rise), in state 3 -> 4 (walk, timer 0).

## Gaps (Godot)
- Line test `0x8224eaf8` of the edge probe sampled every 1 px from (x, y - 25) to (x + 15 dir, y - 25) (INFERRED sampling; until 2026-10-31 a single point at (x + 15 dir, y - 8)).
- Body part 0 point (probes, behind test, spore point) = the Godot position: the OPD pivot is (0, 0) in every frame, so the same point.
- Smoke alpha byte: the low byte of the int rand(-176, -1) (80..254), read as `[lo, hi)`; the exact end of the int rand range is the shared one (INFERRED, METHOD.md).
- Note: audit row 13 named `0x8232ff80` as the Think; that is the death cap-piece helper, the Think is `0x8232ed70`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-10-31)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02: no own vt+0x4c; Load sound groups 0x32 / 0x35 / 0x34 (Godot plays SEs by id); Init `0x8232e910` mirrors the parts when `+0x78` >= 0 and calls `0x82243b08(this, 0)` = box 0 bottom - 1 = 1 px above the feet; Godot runs the generic first-frame drop `BodyProbe.exe_drop` from the set.dat point, probe 0, +-1 px INFERRED as for every class)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (every state CONFIRMED above; part 0 = the object point, CONFIRMED since the OPD pivot is (0, 0); edge-probe ray sampling INFERRED)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02: OPD pivot (0, 0), feet origin; body and boxes now mirror about the exe origin, `_pivot_x()` = 0, were mirrored about the body box centre; effect parts: depths 1.1 / 0.8, "Effect parts")
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (no own box slot: base `0x82245af8`, box 0 hurt, box 1 contact, `0x40000009` split per FACTS, ATK)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (spore burst, not breakable: "Spores"; flags 0x40004001 with poison 0x4000, FACTS; damage = owner ATK INFERRED)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (threads, cap pieces, cap smoke bursts; `moldy_corpse_parts_test` checks they go with the enemy)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (vt+0x84 wakes / skips the stand, OnDeath state 8 / 9, fade 8 per frame, caps)
- [x] 9. Sounds: every SE / voice id and its trigger (0x63 KINOKO after the third wiggle, 0x50 spore burst (Poison Spores object), `VX_MOLDCORPS_OUT` at death start, 0x64 per cap piece; base hit / death cues)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (ENEMY_ROUTINES.md "Moldy Corpse")
- [x] 11. Render looked at (2026-11-02, `godot/tests/tools/matan0_render.gd`: contact strips per phase and facing: wait, rise (crouch, wiggles, grow), walk, turn, spore puff and spore cloud (drifting both ways), death (caps fly up, smoke, body sinks, fade, threads), 5 s after nothing left; looked at, nothing wrong found) + effects-free-themselves test (`moldy_corpse_parts_test`)
- [x] 12. Tests pass (`moldy_corpse_test`, `moldy_corpse_parts_test`, `chapter2_spawn_drop_test`, `enemy_fall_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-2, built 2026-12-04: Init `0x8232e910` (`0x82243b08(0)`) on `exe_terrain`, `+0x11d` = 1 in Think `0x8232ed70`; `enemy_bt2_terrain_test`
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
## Routines (coverage, 2026-10-31)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe matan0` (vtable `0x821e45c8`: 8 own slots, 14 class-private functions; no child vtable in the private code: the spore burst `0x824dac28`, the smoke burst `0x82228780` and the p_com00 smoke `0x8222dd18` are shared classes reached by call). Status: **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_moldy_corpse.gd`, `mold_part.gd`, `EnemyMoldSpore`; tests `moldy_corpse_test.gd`, `moldy_corpse_parts_test.gd`. No own box slot: the base registration `0x82245af8` (box 0 hurt, box 1 contact, FACTS) = EnemyBase.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8232e6d8` | destructor: base only (the parts die with the part list) | MoldPart frees itself when the enemy node is gone | FAITHFUL |
| +0x08 `0x8232e780` | load: 6 parts (frames 50 x 4, 53 at scale 0.8, 52), depths 1.1 / 0.8, hidden; +0xf4c8 = +0x60 | `MoldPart._make` | FAITHFUL |
| +0x1c `0x822fda20` | tick: jump to the base tick `0x822417e0` | EnemyBase | FAITHFUL |
| +0x68 `0x8232e910` | Init: every part mirrored (mode 2) when `+0x78` >= 0, angle 0, drop to the floor `0x82243b08(this, 0)` | `_init_state` (`part_flip`) + stage spawner | FAITHFUL; mirror about the origin since 2026-11-02; floor drop = generic `exe_drop`, +-1 px INFERRED |
| +0x6c `0x8232ebd0` | spores: burst `0x824dac28(owner, part 0 + (10 dir, -30), flip, 2)` when `+0xf4fc` | `_spores` | FAITHFUL; spore damage = ATK INFERRED (Spores) |
| +0x70 `0x8232ed70` | Think: target copy, threads, states 0..8 (state 9 skips the switch), airborne vy += 5 / frame | `_think` | FAITHFUL |
| `0x82330848` | player check: target point box [lo, hi - 20] x [-100, 80], room at part 0 + (0, -20) | `player_near`, `_tp` | FAITHFUL since 2026-10-31 (was the feet and (x - 20, y - 20)) |
| `0x82330b90` | edge probe: floor within 5 px below x + 15 dir, ray (x, y - 25) + 15 px ahead | `_walkable` | FAITHFUL since 2026-10-31 (was one point at (x + 15 dir, y - 8)); ray sampling every 1 px INFERRED |
| `0x8232fa00` | thread part i (0..3) per Think | `MoldPart.thread`, `_thread_step` | FAITHFUL |
| `0x8232ff80` | cap piece 4 / 5 at death | `MoldPart.cap`, `_cap_step` | FAITHFUL |
| `0x82330600` | smoke burst at a cap: `0x82228780` radius 15, 0.5 s, 20 objects | `MoldPart.smoke` (FxBurst) | FAITHFUL |
| `0x823306e0` | smoke object: p_com00 `0x8222dd18` anim 0x21, life rand(0.2, 1.08), alpha byte rand, rise rand(10, 50) | `MoldPart.smoke_puff` | FAITHFUL; alpha byte int-rand end INFERRED (Gaps) |
| +0x84 `0x8232f958` | damaged: state 1 -> 2; state 3 -> 4, timer 0 (listing) | `_on_hit_alive` | FAITHFUL |
| +0x88 `0x8232f9a0` | OnDeath: base rewards `0x82247990`, state 8, sub 0, timer 0 | `_on_death` | FAITHFUL |
| burst `0x824dac28` / spore init `0x824dafe8` | Charlotte's Poison Spores object, type 2 | `CharlottePoisonSpores.make_burst` + `EnemyMoldSpore` | FAITHFUL; breakable no (Spores) |
