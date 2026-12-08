# Ghost (`sf_bor`)

Chapter 1 zone enemy. Source: patched `default.xex` 0.0.2.4, Think `0x82352ae8` from the decompile + listing (VMX lanes decoded by hand, 2026-11-02, Sonnet), every constant read from `_scratch/rebuild/default.pe`. Tags CONFIRMED / INFERRED as in ENEMY_AI.md. Godot: `godot/enemies/ghost/enemy_ghost.gd`; tests `ghost_test`, `ghost_exe_test`; render `godot/tests/tools/ghost_render.gd`. The old ENEMY_AI.md section is now a pointer here.

## Class
- Factory `0x82352698` (0xf3ec), ctor `0x82352538`, vtable `0x821e4f28`: +0x68 Init `0x823526e8`, +0x70 Think `0x82352ae8`, +0x78 Reset `0x82354920`, +0x84 damaged `0x823548a8` (writes `+0xf3e0`, which nothing reads), +0x88 OnDeath `0x823548c0`, +0x9c boxes `0x82354198`. CONFIRMED.
- Data: EnemyParam row 3 (`enemy.json`): HP 6, ATK 8 (`o0e`), EXP / drops from the json. OPD `p_sf_bor.opd`: 8 frames, anim 0 `A_BOR0` (frames 0..5, 8 x 8 -> 16 x 24, **never played**: the class only plays anim 1), anim 1 `A_BOR1` (frames 6 / 7, 24 x 24, box (18, 14, 14 x 14), 3 ticks each). **Every frame has pivot (24, 22)** (`px / py` in `object.json`) = the exe position (part 0); body box = (-6, -8) 14 x 14 from it (FACTS: "Ghost A_BOR1 14 x 14 at (-6, -8)" agrees). The old build anchored the art and boxes at the canvas origin (24, 22 px off the exe point); now `origin_shift = -(24, 22)`.
- Spawn: zone enemy only (3 zones in 00_00, `enemyParam` 0, zone byte 10 = 0); no set.dat `param` (no +0x4c). Placement / respawn = the generic zone rule (ENEMY_AI.md). Init `0x823526e8`: sprite depth `(u16 this+6) x 0.001` + global on every part, part vt+0xb0(5) = sprite `+0x78` = **render layer 5** (in front of the players; Godot `DrawOrder.FRONT`, was ENEMY), vt+0xc0(0) = sprite `+0xa4` (the frame draw `0x823d2648` rebuilds its packet each frame when set, else reuses the cached one `+0xa0`: nothing visible) (part vtable `0x821e1408`, slots read 2026-11-08), anim 1 via `0x8225cec0`; every part flipped by `+0x78` (< 0 -> flip 0 = the left-facing art, else flip 2), no probe, no drop. It does turn later: see `0x82242960` / `0x82242a88` below.

## States (`+0xf3a4`; counter `+0xf3d0` += dt x 60; `f = dt x 60`)
Base speed `s` = **20** (`0x820f8cdc`), Hard (`+0xfc4` of `0x82223348`) **30** (`0x821bfa84`). **Movement model CONFIRMED:** a unit direction `+0xf3b8/+0xf3bc` is nudged by random accelerations and normalised (`0x82454930`), and velocity = direction x speed (`+0xf3dc`); the old build accumulated a px/s velocity (wrong model).
- **0 appear** (first Think): SE **0x3d** at part 0; counter 0, opaque flag `+0xf3e9` = 0; home `+0xf3b0/b4` = part 0; direction = (cos a, sin a) with a = pi / (int((x + y) x 0.1) % 55 + 1) (`0x821037d8` 0.1, `0x82103530` pi, 0x37), normalised; alpha 0; state 1. CONFIRMED (cos / sin = `0x82755460` / `0x82755380`; the second is also the sine of the bob).
- **1 fade-in + drift**: alpha byte = int(counter) until counter >= 255 (`0x821ddf30`), then full alpha and `+0xf3e9` = 1; anim 1. Per frame: `ax, ay = frand(0, 0.02)` (`0x821c2cb4`), `w = frand(0.8, 1.2)`; **far** = |spawn `+0x50` - part 0| > **64** (`0x821d6c94`, was INFERRED) or room id at part 0 != the spawn room `+0xe4`. The pull is toward home on both axes (x: `part.x <= home.x` -> +, else -; same for y): near `a = ax`; far `a = (ax + 0.03) x f` (`0x821beebc`). `dir += a x f`, normalised. Speed = `s + sin(counter x 0.01) x s x 0.05 x w x f` (`0x821c8af0`, `0x821bfa40`). **Only when int(counter) % 10 == 0** (and `0x82242960` runs, unread): `vel = dir x speed`, and when the spawn is farther than 150 px (d^2 > 22500, `0x821dfeb8`) `vel += normalize(spawn - part 0) x speed x 0.5 x f`. When the opaque flag is set and the player (`+0x60` body point) is in the 100 px box (`0x8224f0f8(100, -100, ...)`, same room) -> state 2, counter 0. It never steers toward the player here (V 2026-10-30: ghosts crossed the map). CONFIRMED; open: the `0x8224f0f8` argument lanes (box 100 x 100 kept), `0x82242960`.
- **2 chase** (never left): when int(counter) % 50 == 1: `ax, ay = frand(0, 0.02)` (on Hard, save `+0xfc4`, two more frand(0, 0.04) (`0x821d5368`) are rolled and **thrown away**: listing `0x82353018..0x82353040` leaves the results in f1 while `+0xf3c0 / +0xf3c4` are written from f28 / f27 = the 0.02 pair, CONFIRMED 2026-11-08; Hard only changes s), acceleration (`+0xf3c0/c4`) = + if part 0 <= target point else - (toward the player). Speed: dist = `0x824a35b0(part 0, +0xf3a8)`; >= 150 (`0x821c4468`): `s`; 0 < dist < 150: `(2 - dist / 150) x s` (`0x821dfe30` = 1/150; **was INFERRED, now CONFIRMED**). `dir += acc x f`, normalised, `vel = dir x speed` every frame. CONFIRMED.
- **3** (the "recoil" of the old doc): its code is in Think but **no code writes 3** (writers of `+0xf3a4`: ctor, Think, Reset, OnDeath = 4): dead code, not built. CONFIRMED.
- **4 death** (OnDeath sets 4, sub 0, counter 0): SE **0x38** at part 0, `+0x120` = 0, velocity 0, effects (below), state 5. **5**: hidden (`+0x15` = 0), vt+0x44(0); the zone respawns it (Reset `0x82354920`: shown, state 0, counter 0, opaque flag 0, anim reset).

## Boxes (`0x82354198`, CONFIRMED)
Handle `+0x1c4` = -1; while the sprite alpha byte (`vt+0x90`) < **127.5** (`0x821ec750`): a +-5 px box around part 0 (`0x821f8a10 / 18 / 1c` = 5), flags **0x40000008** (bit 0 clear: touches the player, cannot be hit), re-hit `+0x208`; from alpha 128 on the shared `0x82245af8` (OPD frame box, 0x40000009, power ATK).

## Shots and effects (steps 6, 7; Think state 4 listing, CONFIRMED)
- **No shot or child object** (rule 9: nothing to break). The vtable `0x821e10c0` the routines table lists is the box object registered by `0x82354198`.
- Rising effect: p_com00 effect (`0x8222d4d0` type 0, then vt+0x38(5) = `ani_fire05`, the same anim the soul drop uses, SOULS.md) at part 0, scale **1.5** (`0x821c67c8`), velocity (0, **-10**) (`0x821c123c`), acceleration (0, **-300**) (`0x821d82c0`). Godot `FxSprite.spawn(.., 5, ..)`.
- Puff emitter `0x82354398` (`0x82228780`): radius **5** (`0x821d8700`), **0.2 s** (`0x82103d38`), `int(+0x88 scale x 6) + 1` = **7** objects (`0x821bd5bc`), factory `0x82354498` = the burn blob of Fleaman (`0x824970a0`: drift (0, -frand(0.2, 0.5)), damping frand(0.85, 0.95) per axis, colour 0xFFCC7F99, fade after 0.3 s). Godot `FxBurst` + `FxBlob`; `ghost_exe_test` checks that all of them free themselves.

## Sounds
| action | id | cue |
|---|---|---|
| appear (state 0) | 0x3d | SE_EN_GHOST_SHUTSUGEN |
| death (state 4, the Think after the kill) | 0x38 | SE_EN_ZAKO_OUT_SMALL |

## Open
- **Facing** (listing 2026-11-08): state 1 calls **`0x82242960`** every 10th count, before the velocity refresh: a non-zero velocity `+0x80` sets the part flip and `+0x78`: vx <= 0 -> flip 0 / (-1, 0), else flip 2 / (1, 0). State 2 calls **`0x82242a88(this, +0xf3a8)`** every 50th count (int(counter) % 50 == 1), before the new accelerations: n = normalize(target point - position `+0x58`), skipped for a zero delta; n.x > 1e-5 (`0x8210378c`) -> right, n.x < -1e-5 -> left, else unchanged. So the Ghost faces its drift direction and then the player (the 2026-11-02 "never flips" was wrong). Per-instance depth (u16 `+6`) x 0.001 + `0x82921154` only orders overlapping ghosts inside layer 5; Godot keeps tree order (spawn order). Anim 0 is never used by the class.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (zone only, no param; Init: no flip / probe / drop, anim 1; position = pivot (24, 22); no sound group)
- [x] 3. State machine (states 0, 1, 2, 4, 5 CONFIRMED incl. the direction x speed model, the 64 px and the speed form; 3 is dead code; 2026-11-08: the facing helpers `0x82242960` / `0x82242a88` read and built, Hard accel pair thrown away)
- [x] 4. Draw (pivot (24, 22) on every frame, alpha byte ramp; 2026-11-08: mirrored by facing, render layer 5 (vt+0xb0(5)), vt+0xc0(0) = packet cache flag (nothing visible); per-instance depth only orders overlapping ghosts, Godot tree order)
- [x] 5. Boxes (`0x82354198`: +-5 box flags 0x40000008 below alpha 127.5, else the OPD box)
- [x] 6. Shots and child objects: none (rule 9: nothing breakable)
- [x] 7. Effects (anim 5 flame scale 1.5 vel (0, -10) acc (0, -300), puff emitter 7 blobs; free themselves, tested)
- [x] 8. Hit and death (damaged only writes a field nothing reads; OnDeath -> state 4 -> effects -> state 5 hidden)
- [x] 9. Sounds (0x3d, 0x38)
- [x] 10. Docs (this file, FACTS.md, ENEMY_ROUTINES.md)
- [x] 11. Render looked at (`ghost_render.gd`: fade-in, drift, chase, death, 5 s after: nothing left) + effects-free test
- [x] 12. Tests pass (`ghost_test`, `ghost_exe_test`, `enemy_flip_test`, `enemy_sounds_test`, `chapter2_sprites_test`, `enemy_item_drop_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus; ENEMY_AI row sf_bor): **no probes** (blx of `0x82243ac0` / `0x82243a78` / `0x82243b08` / `0x82243b90`: no call site in the class; scan: no `+0x125` / `+0x114` / `+0x1a8` / `+0x1ac` / `+0x1b0` store), so `+0x125` stays 0 from the base ctor: the base collision `0x82243ea8` never runs and there is no first-frame drop; no `+0x11d` write; base driver / mover / Tick; vt+0xa4 = stub `0x825f4170`; no terrain query in `0x82352640..0x82354a10`. Godot has no terrain code: matches, no change.
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Routines (coverage, 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe sf_bor --doc docs/ENEMY_AI.md --godot godot/enemies/ghost` (2026-10-31). Status per row: FAITHFUL (read + replicated + tested) / INFERRED / NOT BUILT. Godot = `enemy_ghost.gd`.

Generated by `tools/enemy_routines.mjs sf_bor`: class `sf_bor`, factory 0x82352698, ctor 0x82352538, vtable 0x821e4f28 (45 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82352640 | 0x58 | - / - | FAITHFUL (base only) |
| +0x8 | Load (sprites, sound groups) | 0x82347750 | jump to 0x82240b88 | - / - | FAITHFUL (base load) |
| +0x68 | Init | 0x823526e8 | 0x400 | doc / - | FAITHFUL anim 1, layer 5 (`_init_state`); per-instance depth = tree order |
| +0x70 | Think | 0x82352ae8 | 0x16ac | doc / enemy_ghost._think | FAITHFUL states 0, 1, 2, 4, 5 (`_think`) + facing helpers (`_face_vel`, `_face_point`); state 3 dead code, not built |
| +0x78 | Reset / respawn | 0x82354920 | 0xc8 | doc / - | FAITHFUL (`_reset`) |
| +0x84 | Damaged but alive | 0x823548a8 | ~0x14 | doc / - | FAITHFUL (nothing to do: field never read) |
| +0x88 | OnDeath | 0x823548c0 | 0x60 | doc / - | FAITHFUL (`_on_death`) |
| +0x9c | Register boxes | 0x82354198 | 0x1fc | doc / - | FAITHFUL (`boxes`, `hittable`) |
| +0xb0 | slot b0 | 0x823545c0 | 0x2e4 | - / - | FAITHFUL: box test slot +0xb0 (box around part 0 + same room), used by dead state 3 only; not built |

Class-private functions reached from the slots (11; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x82347750 | jump to 0x82240b88 | +0x8 |  | - / - |
| 0x82352640 | 0x58 | +0x0 |  | - / - |
| 0x823526e8 | 0x400 | +0x68 |  | doc / - |
| 0x82352ae8 | 0x16ac | +0x70 | 0x82354398 | doc / enemy_ghost._think |
| 0x82354198 | 0x1fc | +0x9c |  | doc / - |
| 0x82354398 | 0x100 | +0x70 | 0x82354498 | doc / - |
| 0x82354498 | 0x124 | +0x70 |  | - / - |
| 0x823545c0 | 0x2e4 | +0xb0 |  | - / - |
| 0x823548a8 | ~0x14 | +0x84 |  | doc / - |
| 0x823548c0 | 0x60 | +0x88 |  | doc / - |
| 0x82354920 | 0xc8 | +0x78 |  | doc / - |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10c0 | ref (the box object of `0x82354198`) | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x82354198 | - / -; - / - | FAITHFUL (`boxes`, `hittable`) |

Shared helpers called (not walked; most-used first):

0x8225cec0(3) 0x822400e0(3) 0x823c3150(3) 0x822328e8(2) 0x825c0958(2) 0x82241df0(1) 0x825fc588(1) 0x82223348(1) 0x82250ad8(1) 0x8222d4d0(1) 0x82242a88(1) 0x824a35b0(1) 0x82454930(1) 0x82755380(1) 0x82242960(1) 0x8224f0f8(1) 0x82755460(1) 0x82247990(1) 0x823c4c40(1) 0x82245af8(1) 0x82228780(1) 0x824970a0(1)
