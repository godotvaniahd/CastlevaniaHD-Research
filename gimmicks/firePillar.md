# firePillar (flame jet hazard)

Class index 17 (registration order, STAGES.md), vtable `0x821e6270` (class-name string `0x821e6264`), constructor `0x8238ffc0`, destructor `0x823900b8`. Slots: +0x48 init `0x823901e8`, +0x0c unload `0x82390438`, +0x10 hit registration `0x823904d8`, +0x1c update `0x82390590`, +0x24 draw `0x82390850`, +0x40 message `0x82390a28`. Helpers: segment creation `0x82390ae0`, segment placement `0x82390bf0`, segment respawn `0x82390da0`, damage polygon builder `0x82390eb0`, particle update `0x82391448`. Graphics `data/gimmick/fire00/p_hd_fire00.opd` (path string just before the class name). Exe 0.0.2.4. CONFIRMED unless tagged. Data checked first: set.dat (`setdat.mjs`) and the baked OPD; both lack timings, so the class code was read (Ghidra decompile + `ppcd.py`/`vmx128.mjs` for the polygon).

## set.dat params (6 x u32; p4, p5 floats)
| p | field | meaning |
|---|---|---|
| p0 | +0x104 | type 0..3 (else 0) = flame direction up / down / left / right (table `0x821d6c74`: (0,-1) (0,1) (-1,0) (1,0)) |
| p1 | +0x108 | length in px; 0 = scan (below) |
| p2 | +0x10c | mode 0..3 (else 0), see "Modes" |
| p3 | +0x118/+0x119/+0x15c | starts on (bool) |
| p4 | +0x110 | seconds ON (mode 3: delay before switching OFF); `<= 0` -> default 1.0 s in modes 0 and 2, else 0 |
| p5 | +0x114 | seconds OFF (mode 3: delay before switching ON); `<= 0` -> default 1.0 s in modes 0 and 1, else 0 |

Object position (+0xf0, +0xf4) = set.dat (x, y). Flame origin (+0xfc, +0x100) = position + 8 px along the direction.

**Length scan** (p1 = 0, `0x8239031c`): start value = distance from the origin to the next 16 px grid line in the direction (up: y mod 16, down: 16 - y mod 16, left: x mod 16, right: 16 - x mod 16); then step the origin by 16 px along the direction, ask the room collision (`0x823c31d8`, INFERRED = solid-tile test) and add 16 until a solid tile is hit or the value reaches 0x200 (512). Stored; 0 -> 16. Segments = (length + 19) / 20.

## Modes (state machine at +0xe4, timer +0xe8)
States: 0 load, 1 set up, 2 ready (one frame each), 3 ON, 4 OFF, 5 switching on, 6 switching off. `on` = +0x119, `want` = +0x15c (set by messages, starts = p3).
- Mode 0 (timed): ON for p4 s, OFF for p5 s, forever; the timer carries the remainder (t mod T). Chapter 1 stage 00_00: ON 5.0 s / OFF 2.0 s.
- Mode 1: ON ends as soon as `want` differs from `on` (switch); OFF ends by itself after p5 s.
- Mode 2: ON lasts p4 s then OFF; OFF ends immediately when `want` differs from `on`.
- Mode 3 (switch follows): when `want != on`, wait p4 (to switch off, state 6) or p5 (to switch on, state 5) seconds, then flip. Stages 00_01 (p4 = 0, p5 = 1.0 s) and one in 00_07.
- Message `0x20a` (byte b, from a switch/footSwitch with p0 != 0): ignored in mode 0; v = (b != p3). Mode 1: v == 0 -> want = 0 (v != 0 ignored); mode 2: v != 0 -> want = 1; mode 3: want = v. Message `0x209` (toggle from a p0 == 0 switch): same with v = (want == 0).
- A SE loop `SE_GM_HIBASIRA_FIRE` (0x114) starts at the origin while ON (and the object is ready); the loop is refreshed every 1 s. `SE_GM_HIBASIRA_WARNING` (0x115) is not played by this class.

## Flame
- Particles (16 B each): anim 0..3 (rand(0,4) = OPD anims fb0..fb3, INFERRED upper bound exclusive), flip bit, perpendicular jitter rand(-2,3) px, position `pos` along the direction, alpha (+8), scale (+0xc). Start positions i x 20 px, visible if ON and pos < length.
- Every frame `pos += 300 x dt`. At `pos >= length` the particle respawns at `pos - length` (new anim/flip/jitter) and is visible **only if ON**. So when the pillar switches off, the flame drains outward at 300 px/s starting from the base.
- Ramps: pos >= length - 64: t = (pos - (length - 64)) / 64, alpha 1 - t, scale 1 - 0.9 t; pos < 25.6: alpha 0.2 + 0.8 pos / 25.6; else 1.
- Draw: pedestal (OPD frame 0, 32x16, anim a004; INFERRED) at the object position; each visible particle's OPD frame (48x64, origin bottom centre) at origin + dir x pos + perp x jitter, alpha = value x 255, scale (+0xc).

## Damage
- Each frame while `ready` the class registers an attack (`0x823c4c40`, power 10, float 0.5 = victim re-hit time (`player_rehit`, built 2026-11-30), flags **0x30101**) with the polygon at +0x12c when `hi > lo`: `hi` (+0x124) = max over visible particles of pos + scale x 64, clamped to length; `lo` (+0x128) = 0 while ON, else the smallest visible particle pos; `lo` is raised to at least 10 px (`0x82103b00`). Polygon = box from lo to hi along the direction, half width 28 px (the vector builder multiplies the perpendicular by a splat of 28.0 at `0x821f9140`; the corner order was not traced, INFERRED a plain rectangle).
- Flag bit 0x10000 = percent attack (COMBAT.md): a touch costs 10 % of max HP (same path as rotateNeedle with 0x30081; bit 0x100 vs 0x80 meaning unknown).

## Placed in chapter 1 and later
- stage00_00: (3552,1936) type up, length scan, mode 0, ON 5 s / OFF 2 s.
- stage00_01: 9 pillars in three groups of three (x 3000/3040/3080 y 1120; 3128/3168/3208 y 1216; 3256/3296/3336 y 1120), mode 3, start ON, children of the three footSwitches (p0 = 1), switch off at once, back on after 1 s.
- stage00_07 (not chapter 1): types/modes 0..3 incl. a left/right pair set.

## Co-op
- Mode 0 is a pure function of stage time (same on every peer if the start frame matches); switched modes follow the switch message. Particle jitter/anim are random cosmetics. INFERRED.

## Gaps / V check
- Godot (2026-11-14): the 0x114 loop is built (started when ON, re-posted every 1 s if the handle ended, stopped when OFF / freed); the base is in FRONT, the particles share one layer-3 band in index order (`DrawOrder.EFFECT_ORTHO`; the depth global `[0x829223f0]` is unread, so the band is INFERRED); the base is frame 0 rotated with the direction (read 2026-11-14); the scan probe uses `StageHit.solid`.
- V: how far does the flame reach in 00_00 and is the 5 s / 2 s cycle right; contact damage 10 % and half width 28.

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e6270`, slot by slot) against `godot/gimmicks/gimmick_fire_pillar.gd` (test `tests/gimmicks/fire_pillar_test.gd`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823900b8` | node free | FAITHFUL |
| +0x0c | unload `0x82390438` | node free | FAITHFUL |
| +0x10 | hit registration `0x823904d8` (0x30101 polygon, 10 %, 0.5 s) | damage polygon | FAITHFUL |
| +0x1c | update `0x82390590` (states 0..6, modes, particles, SE loop) | `_physics_process` | INFERRED (SE loop, fix 2) |
| +0x24 | draw `0x82390850` | sprites | INFERRED (layers, fix 1) |
| +0x40 | message `0x82390a28` (0x209 / 0x20a by mode) | `message` | FAITHFUL |
| +0x48 | init `0x823901e8` (params, length scan) | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot) | - | FAITHFUL |

**Draw read (2026-11-14, `0x82390850` + placement `0x82390bf0`)**: the base is **still frame 0** of the OPD at the object position, **layer 5 (FRONT)**, depth `[0x829223f0]`; every particle has its own OPD instance in **layer 3** with depth `[0x829223f0]` + i x 65.536 (i = particle index), flag `+0x8c` = 1, its anim (0..3) played with the flip bit, colour alpha = value x 255, scale `+0x2c`. **Rotation (set once at placement on the base and every particle)**: up 0, down pi, left +pi/2, right -pi/2 (`0x828f7824` = pi/2; renderer y up, so left = a quarter turn counter-clockwise on screen): the same picture as Godot's `d.angle() + pi/2` in y-down space, so the side flames and the base are rotated (the doc's earlier V question is settled).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_fire_pillar.gd`) - applied 2026-11-14
1. Layers: base in FRONT (layer 5); particles in the layer-3 band, each one 65.536 depth units in front of the previous (draw order by index).
2. SE loop 0x114 `SE_GM_HIBASIRA_FIRE` at the origin while ON (refreshed every 1 s), stopped when OFF / freed.
3. Render (`tests/tools/fire_pillar_render.gd`): each direction ON, switching OFF (drain), a mode-3 group.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (params, length scan: built)
- [x] 3. State machine (modes 0..3, states, 300 px/s particles: built)
- [x] 4. Collision (no solid; the 0x30101 damage polygon: built)
- [x] 5. Interaction (0x209 / 0x20a per mode: built)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (flame particles with ramps and rotation: built)
- [x] 8. Draw (base FRONT, particles in the layer-3 band by index; the layer-3 depth base `[0x829223f0]` unread, open)
- [x] 9. Sounds (loop 0x114 while ON, refreshed every 1 s)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`fire_pillar_test`, `fire_pillar_render.gd`)
