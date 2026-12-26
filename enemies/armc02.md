# Bat (`armc02`)

Chapter 1 enemy. Source: patched `default.xex` 0.0.2.4, decompile + listings (checklist run 2026-11-02, Sonnet; every constant read from `_scratch/rebuild/default.pe`). Tags as in ENEMY_AI.md; this doc replaces the old "Bat" section there (kept as a pointer). Godot: `godot/enemies/bat/enemy_bat.gd`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (Init ceiling search is triangular 0, 1, 3, 6.. not 100 linear px; no `+0x4c` param; no first-frame drop; position = frame pivot)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (speed re-rolled every hang frame, amp rand(-30, 30) b exclusive, fade only while outside the spawn room, death = state 4 then 5 two updates)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (every frame pivot (75, 58): the old art sat (67, 58) px off the set.dat point; mirrored about the pivot; z depth not replicated, see Open)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power, sensor rects (fly: OPD box; every other state a 10 x 10 region under the position; none while alpha < 127.5)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): none (the class creates no object)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself: none (no effect and no death effect; OnDeath only runs the shared base reward code)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal
- [x] 9. Sounds: every SE / voice id and its trigger
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (no effects: render `bat_render.gd`, nothing left 5 s after the death)
- [x] 12. Tests pass (`bat_test`, `bat_contact_test`, `bat_exe_test`, shared enemy tests)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): no base terrain in the exe: no `+0x11d` write and no probes (doc, ENEMY_AI table does not list it)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. Shipped but not replicated, listed under Open: the draw depth offset `id x 0.001` (all enemies share one z band), the slot `+0xb0` box test (nothing in the class calls it, not built), the shared base reward code.
  - [x] b. Shipped behaviour cross-checked against the PS3 class `Bat` (vtable `_ZTV3Bat`, `game/ps3demo/index/vtables.tsv`): **agrees**. Own PS3 overrides and the Xenon slot (rule Xenon N = PS3 N+1, six slots checked here): 27 `Bat::PostInitLoading` = +0x68 Init `0x822c7fe0` (ceiling search, anim, mirror); 29 `Bat::UpdateParallel` = +0x70 Think `0x822c85c0` (PS3 3016 B vs Xenon 0x8ec); 34 `Bat::OnDamage` = +0x84 `0x822c9360` (PS3 16 B, sets the unread flag); 35 `Bat::OnDead` = +0x88 `0x822c9378` (60 B = 0x3c); 40 `Bat::SetHitRect` = +0x9c `0x822c9138` (fly: frame boxes; else the small region); 45 `Bat::Check(float, float, float, float)` = +0xb0 `0x822c8eb0` (the "target inside [x - a, x + c] x [y - b, y + d] and same room" test; PS3 names it Check, and the Think's `0x8224eeb8` wake test is the same shape, so the "caller not found" open line is a shared helper, not a missing behaviour). PS3 `Bat` has no Initialize / Draw / PreUpdate / PostUpdate override, as Xenon (no own +0x08 / +0x24 / +0x1c). The class makes no child object on either build (no `Effect::*` / `Shot*` symbol for Bat), so no shot / effect / breakable question. Godot `enemy_bat.gd` re-read against the doc (states 0..5, wake box 200 / 32 / 160, speed re-roll, amp rand(-30, 29), fade clock, 10 x 10 region, death SE 0x9f): matches.
  - [x] c. More from the demo: names only. The six PS3 method names above; no data, shader or struct layout. PS3 `Bat::CreateObj` is the factory `0x822c7f90`.
  - [x] d. Nothing is INFERRED here, so nothing for the demo to settle. The slot `+0xb0` role is now named (PS3 `Check`); the draw depth offset stays unreplicated by choice (DECISIONS-level z band), not a demo question.

## Class and data (CONFIRMED)
- Factory `0x822c7f90` (alloc 0xf3e0), ctor `0x822c7e38`, vtable `0x821e2d68`. Slots: +0x68 Init `0x822c7fe0`, +0x70 Think `0x822c85c0`, +0x84 damaged `0x822c9360`, +0x88 OnDeath `0x822c9378`, +0x9c boxes `0x822c9138`, +0xb0 `0x822c8eb0`. No +0x4c param slot: the set.dat param is not read.
- EnemyParam row 1: HP 1, ATK 6, DEF 0, EXP 50, item none (rate 50), rare none (rate 20), soul 1684 (rate 25), resists [-10, 0, -10, 0, 0, 0, -25, 0, -100, -100, -100].
- OPD `p_armc02.opd`: 12 frames, 3 anims, **every frame pivot (75, 58)**: `A_YABA_0` = frame 10 (hang, one step of 161 ticks), `A_YABA_1` = frames 10, 11 (wake, 8 + 10 ticks per pass), `A_YABA_2` = fly (13 steps, 24 ticks per loop).
- Fields: state `+0xf3a4`, phase `+0xf3a8`, saved target point `+0xf3ac / +0xf3b0` (copied from `+0x60 / +0x64` at the top of every Think), drift `+0xf3b4`, wake pass counter `+0xf3b8`, damaged `+0xf3bc` (set by vt+0x84, read by nothing), ceiling found `+0xf3bd`, fade clock `+0xf3c8`, speed ramp `+0xf3cc`, max speed `+0xf3d0`, dir `+0xf3d4`, amp `+0xf3d8`, rate `+0xf3dc`.

## Spawn (Init `0x822c7fe0`)
- Both sprite lists mirrored by the facing `+0x78` (`vt+0x70(2)` when >= 0, 0 when < 0; the art faces left, so facing right = mirrored), draw depth `0x8291fbb0 + id x 0.001` (`0x821de404`), layer 5 / mode 0.
- **Ceiling search** (when `+0xf3bd` is 0): for i = 0..99 the position goes **up i px from where the last round left it** (the part position is re-read from `+0x58` each round, so the total is i (i + 1) / 2: 0, 1, 3, 6, 10, ...), then the ceiling probe `0x823c29c8(x, y, 0)` (`StageHit.ceil_ofs`) runs at the new point; a result > 0 (the point is inside a ceiling cell) pushes the position down by it, sets `+0xf3bd`, ends. (The old doc called this "100 px linear".) All 9 stage00_00 bats find it: they end 4 or 16 px above their set.dat point (`bat_exe_test`).
- No `+0x11d` write and no probes (`+0x1b0` stays 0): **no first-frame floor drop**. set.dat enemy, not respawned by a zone. No sound group (the two cues are played by id, below).
- Godot: `_init_state` (the loop on `hit`), `setup` (`origin_shift = -(75, 58)`, mirror pivot 0 = the exe position).

## State machine (Think `0x822c85c0`)
Every update the target point `+0x60` is copied to `+0xf3ac`. Hard flag = `0x82223348()+0xfc4`.
- **0** -> 1 (no anim change).
- **1 hang**: `+0xf3d0 = rand(600, 1200) x 0.1` = 60..119.9 px/s (hard rand(1200, 1800) x 0.1) **re-rolled every update**; the wake test `0x8224eeb8(-behind, 0, ahead, 160, part 0, +0xf3ac)` with room check (r9 = 1: room id `0x823c3150` at part 0 == at the target): **x -32..+200 ahead (facing > 0: [x - 32, x + 200]; facing <= 0 mirrored [x - 200, x + 32]), y 0..+160 below part 0**, edges inclusive. In: anim 1, state 2. Else anim 0 again.
- **2 wake**: the pass counter `+0xf3b8` increments on every update where the anim pass has ended (`sprite+0x4a` clear); when it is > 1 (two passes of anim 1 = 36 ticks): anim 2 (loop), state 3, dir = 1.0, -1.0 when the target x < part 0 x (tie = right), counter 0. Every update of the state: drift = 0.5 (hard 1.0), amp = 1.0 (hard 2.0) + rand(-30, 30) x 0.01 (**b exclusive: -30..29**, so 0.70..1.29), rate = 0.05 (hard 0.1). The three values are re-rolled until the wake update, so the last roll counts.
- **3 fly**: dy = +drift when target y >= y + 50, -drift when target y <= y - 50, else 0. Order of the update: wave = amp x sin(phase) x dt x 60 (`0x82755380` = sin, old phase); ramp `+0xf3cc += max x 10 x dt` (10 = `0x82103b00`); phase += rate x dt x 60; y += wave + dy x dt x 60 (x unchanged: the base Move adds vel x dt); ramp capped at max; **vel = (dir x ramp, 0)**. Fade: when the room id at part 0 differs from the room id at the **spawn position `+0x50`**: alpha = 255 - 240 x clock (byte, `vt+0x8c`); at <= 0: alpha 0 and state 5; the clock `+0xf3c8` += dt **only while outside** (back in the room it stands still and the alpha stays). Flap sound 0x9e on every update with a finished pass. Facing follows the velocity (`0x82242960`: right when vel.x > 0). The bat never returns to hang and never dives: it flies level with a sine wave and a 0.5 px/frame drift toward the player's height.
- **4 death**: SE 0x9f at part 0, `+0x120 = 0`, vel 0, state 5. **5**: `+0x15 = 0` (hidden), `vt+0x44(0)`, vel 0, `+0x1d2 = 1` (removed).
- Godot: `_think` (states 0..5), `_in_wake_box`, `_on_loop` (pass counter / flap).
- Old doc errors fixed 2026-11-02: speed rolled once (now every hang frame), amp rand(-30, 30) inclusive, the fade clock latched (now only while outside), the room test used the spawn room instead of the room at part 0, the target was the feet instead of the body middle (`+0x60`), the death removed the bat at once (now two updates), the hang / wake box was the OPD box, the art was 67 / 58 px off the point.

## Draw (step 4)
- The object position is the OPD frame pivot of every frame (75, 58) (SPRITES.md "Frame pivot"): the sprite is drawn at canvas - pivot and mirrored about the pivot. The old Godot placement had no pivot shift, so the art hung 67 px right and 58 px below the set.dat point (found by the render 2026-11-02). Godot `origin_shift = (-75, -58)`, `_pivot_x() = 0`.
- Hang frame: the 16 x 16 art hangs under the position (top at y), so a snapped bat touches the ceiling.
- Not replicated: the draw depth offset `id x 0.001` (all enemies share one z band here).

## Boxes (step 5, vt+0x9c `0x822c9138`)
- Handle `+0x1c4 = -1` first. Nothing is registered while the body sprite's alpha byte < 127.5 (`0x821ec750`): a fading bat is harmless and cannot be hit.
- **State 3 (fly)**: the shared `0x82245af8`: the OPD frame box (every frame has exactly one box -> body + contact, flags 0x40000009, power = ATK `+0xa8`, re-hit `+0x208`).
- **Every other state (0, 1, 2, 4, 5)**: one region (class `0x821e10c0`) from the part position (x, y): x - 5..x + 5, y + 5..y + 15 (constants `0x821f8a10` = 5, `0x821f89d0` = 10; the VMX lanes of the quad are lossy in the decompile, but both extremes per axis are fixed), flags 0x40000009, owner = `+4`. So a hanging or waking bat is a 10 x 10 target 5 px under the ceiling point, not the OPD box (3 x 12).
- vt+0xb0 `0x822c8eb0`: the generic "target inside [part0.x - a, part0.x + c] x [part0.y - b, part0.y + d] and same room" test (shape of the shared `0x82358150`, unmirrored); the Think uses `0x8224eeb8` instead and nothing in the class calls it (not built).
- Godot `boxes()`; tests `bat_contact_test` (fly frames), `bat_exe_test` (hang box).

## Shots / effects (steps 6, 7)
None: the class never creates an object (the only child vtable it references is the box region `0x821e10c0`, a host class). No breakable-shot question (rule 9). OnDeath shows no effect.

## Hit and death (step 8)
- vt+0x30 hit received: shared base (HP 1, so any damaging hit kills; damage number, spark, sounds in `EnemyBase.receive_hit`). vt+0x84 `0x822c9360` (damaged, still alive): sets `+0xf3bc = 1`, nothing reads it (a hit does **not** wake a hanging bat). vt+0x58 death request: shared. vt+0x88 `0x822c9378`: base `0x82247990` (rewards: item / soul rolls, bestiary counter), then state 4. Removal two updates later (states 4 -> 5 -> removed). No parts, no fling, no fade.
- Godot `_on_death` (state 4); `_think` plays 0x9f and removes it.

## Sounds (step 9)
| action | id | cue | call site |
|---|---|---|---|
| flap, once per finished fly pass (24 ticks) | 0x9e | SE_EN_BAT_WING | Think `0x822c8b84` via `0x82250ad8` at part 0 |
| death (state 4) | 0x9f | SE_EN_BAT_OUT | Think `0x822c86c0` |

No voice, no sound at the wake or the hang.

## Routines (checklist step 1)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe armc02 --doc docs/ENEMY_AI.md --godot godot/enemies/bat` (2026-10-31), all rows read 2026-11-02.

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | `0x822c7f38` | 0x58 | - | FAITHFUL (host sprite lists; nothing owned) |
| +0x68 | Init | `0x822c7fe0` | 0x5e0 | `_init_state`, `setup` | FAITHFUL (draw depth not replicated) |
| +0x70 | Think | `0x822c85c0` | 0x8ec | `_think`, `_in_wake_box`, `_on_loop` | FAITHFUL |
| +0x84 | Damaged but alive | `0x822c9360` | ~0x14 | `_on_hit_alive` | FAITHFUL (flag never read) |
| +0x88 | OnDeath | `0x822c9378` | 0x3c | `_on_death` | FAITHFUL |
| +0x9c | Register boxes | `0x822c9138` | 0x228 | `boxes()` | FAITHFUL (quad lanes: extremes only) |
| +0xb0 | slot b0 (box test) | `0x822c8eb0` | 0x284 | - | NOT BUILT (nothing in the class calls it) |

Child object `0x821e10c0` = the box region class (host, built as `Rect2`). Shared helpers: `0x822400e0` (part position), `0x823c3150` (room id), `0x823c29c8` (ceiling probe), `0x82250ad8` (sound), `0x82242960` (face along velocity), `0x8225cec0` (anim), `0x8224eeb8` (box test), `0x825c08c8` (rand), `0x82245af8` (frame boxes).

## Open
- Draw depth offset (`0x8291fbb0 + id x 0.001`), the caller of box test slot `0x822c8eb0` (host), base reward code (shared). Not seen in play by V.

Read against the original side by side 2026-12-26 (M8/06): Think `0x822c85c0`: same as ours.
