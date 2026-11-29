# gearobj and gear0 (clock-tower gears)

Exe 0.0.2.4, CONFIRMED unless tagged.

## gearobj (decoration)
Class index 2, create `0x82392d70`, vtable `0x821e64c0`; init `0x82392e60`, update `0x82392eb8`, draw `0x82392fc8`.
- Params: **p0 = type 0..26** (row of the 2-byte table `0x821d6958`: OPD file, anim); type 0x1b is never loaded. **p1 == 1 -> mirrored** (+0xf4 = 2, draw flip flag), else normal.
- Table: types 0..3 = `data/gimmick/gearobj/p_gear00.opd` anims 0..3; types 4..25 = `p_gear01.opd` anims 0..21 (p_gear00: 8 anims, p_gear01: 22 anims).
- Behaviour: load the OPD, then every frame draw the OPD **animation** (`0x823d31c8`) at (x, y) with the flip flag; the animation is paused while vt+0x50 is true (INFERRED: global pause / off-screen). Depth constant per file (`0x829225b0` for p_gear01, `0x829225b4` for p_gear00).
- **No collider, no sound, no messages**: pure background animation.
- Chapter 1: 35 objects in 4 clusters (x 1824..1944 y 488..752; x 1608..1728 y 2024..2288; x 2592..2712 y 2024..2288; x 2112..2166 y 1088..1320); two with p1 = 1 (type 19 at (1824,696) and (2592,2232)).

## gear0 (rotating gear platform)
Class index 3, create `0x823930c8`, ctor `0x82393120`, vtable `0x821e65c0`; init `0x823932a8`, collider `0x823933d8`, move `0x823934e0`, update `0x82393570`, draw `0x82393708`, message `0x823937d8`, dtor-side `0x82393380`.
- Params: **p0 = type 0..10** (ignored if >= 11; row of the 3-byte table `0x821d6920`: collider radius, OPD file, frame), **p1 = period in seconds (float)**; angular rate = 2 pi / p1 (`+0xf8`), sign of p1 = direction.
- Table rows: 0 = radius 48, `p_gear0`, frame 0; 1..3 = no collider, p_gear0 frames 1..3; 4 = radius 48, `p_gear1` frame 0; 5..7 = p_gear1 frames 1..3 (no collider); 8, 9 = `p_gear2` frames 0, 1 (no collider); 10 = radius 104, `p_lgear0` frame 0. (Files `data/gimmick/gear0/p_gear0/1/2.opd`, `p_lgear0.opd`, INFERRED order from the file list.)
- Angle `+0xf4` += rate x dt, wrapped to 0..2 pi; the frame is drawn rotated by the angle.
- Types with a radius get a **one-way collider** (room object kind 1, corrected 2026-11-14) and carry riders: message 0x204 (contact: sender, contact point) queues the rider with its contact point; each move `0x82393a88` turns every rider around the gear centre by rate x dt (`0x82393898`) and sends the new position (`0x825bed60`). So players standing on a solid gear are carried round with it.
- Non-solid types only spin (in update).
- Sound: when it first becomes active (vt+0x50 false) it starts the loop `SE_GM_K_HAGURUMA_TOWER_LOOP` (0xf8) at its position and keeps the handle (+0x124); stopped in the destroy path (`0x82591ab8`).
- Chapter 1: one gear0 at (2170,1184), type 0 (radius 48, solid), p1 = -6.0 -> one turn per 6 s, negative = clockwise on screen (CONFIRMED 2026-11-16, rim move, see "Turning direction").

## Co-op
- Rotation is a function of time only; no online slot in either class (each console runs its own copy).

## Godot
Built: `GimmickGearDeco` (`godot/gimmicks/gimmick_gear_deco.gd`, gearobj) and `GimmickGear` (`godot/gimmicks/gimmick_gear.gd`, gear0, a `StageMover`); tests `tests/gimmicks/gear_test.gd` (new) and `gear_bell_test.gd`; render `tests/tools/gear_render.gd`. Fix list 1-5 applied 2026-11-14 (Sonnet): gear0 is a one-way circle (`oneway_y`, not solid), loop SE 0xf8 for every gear0 (stopped in `_exit_tree`), type >= 11 -> type 1, layer 2 / runtime depth globals written into the code comments (the z values stay: GEAR_DECO for gearobj, the generic gimmick band for gear0, depth values open).

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged; the notes above were checked against the code and stay valid except where corrected here.

### Routines: gearobj (vtable `0x821e64c0`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82392e08` | free | node free | FAITHFUL |
| +0x0c | `0x82392698` | shared unload | - | n/a |
| +0x1c | Update `0x82392eb8` | state 0: load the OPD of the type (`0x821d6958` byte 0: file, skipped for type 0x1b) -> 1; state 1: OPD **layer 2**, depth `[0x829225b4]` (p_gear00) / `[0x829225b0]` (p_gear01) -> 2 | `add_to` | layer 2 read; depth global value open |
| +0x24 | Draw `0x82392fc8` | anim (table byte 1) at (x, y), flip `+0xf4`, play flag = vt+0x50 == 0 | `play`, `flip_h` | FAITHFUL |
| +0x48 | Init `0x82392e60` (listing) | x / y, type `+0xe8` = p0 (no clamp), `+0xf4` = 2 when p1 == 1 | `add_to` | FAITHFUL |
| other | base / stub | no region, no message, no SE, no online slot | - | n/a |
Type 26 reads past the table (its two bytes belong to the next constant) and type 27 is skipped: valid types 0..25 (Godot drops > 25).

### Routines: gear0 (vtable `0x821e65c0`, ctor `0x82393120`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x823931d8` | free | node free | FAITHFUL |
| +0x08 | Load `0x82393358` (listing) | OPD of the type (table byte 1: `p_gear0` / `p_gear1` / `p_gear2` / `p_lgear0`) | `build` | FAITHFUL |
| +0x0c | Unload `0x82393380` | **stops the loop SE** (`+0x124`), frees the rider list, base unload | - | FAITHFUL (`_exit_tree` stops the loop) |
| +0x10 | region slot `0x823933d8` | radius types, once: a circle shape (class `0x821e1934`, centre (x, y), radius `+0xfc`) registered as a **room object of kind 1** (the one-way kind, as moveFloor p2 / clockHand) in the room at (x, y); flag `+0xc` bit 0 off | `StageMover` (`solid = false`, `oneway_y` circle top) | FAITHFUL |
| +0x14 | step `0x823934e0` (radius types: runs once `+0xc` bit 1 is set) | angle += rate x dt (wrapped to 2 pi), riders turned (`0x82393a88`) | `update` | FAITHFUL (direction CONFIRMED 2026-11-16: positive rate = counter-clockwise; riders get a tangent step, fix 6) |
| +0x1c | Update `0x82393570` | state 0: OPD **layer 2**, depth `[0x82922670]` (radius types) / `[0x82922664]` -> 1; state 1, when ready: **loop SE 0xf8 at (x, y) for every type** (handle `+0x124`) -> 2, radius types set `+0xc` bit 1 (step on); state 2, non-radius types: angle += rate x dt | `update` | FAITHFUL (SE 0xf8 for every type); layer 2 read, depth global value open |
| +0x24 | Draw `0x82393708` | still frame (table byte 2) at (x, y), rotation = angle (OPD `+0x38`), no flip | `spr.rotation` | FAITHFUL (picture sign = rim sign, CONFIRMED by FACTS "Sprite angle handedness") |
| +0x40 | message handler `0x823937d8` | 0x204 on a radius type: rider {sender, contact point `+0x14 / +0x18`} queued (`+0x104`); else base | `_riding` | FAITHFUL (0x204 senders read 2026-11-15: standing players only, STAGES.md) |
| +0x48 | Init `0x823932a8` (listing) | x / y; p0 < 11 -> type (else the **ctor default 1**); rate `+0xf8` = 2 pi / p1; radius `+0xfc` = table byte 0; angle `+0xf4` = 0 | `add_to` | FAITHFUL (type >= 11 -> 1) |
| other | base / stub | no hit reaction, no online slot | - | n/a |
Rider move `0x82393a88`: for each queued rider, `0x82393898` (VMX) moves its contact point along the rim by radius x rate x dt and, when it moved, sends the rider message **0x205** with the displacement. Table `0x821d6920` (radius, file, frame) checked: 0 (48, p_gear0, 0), 1..3 (0, p_gear0, 1..3), 4 (48, p_gear1, 0), 5..7 (0, p_gear1, 1..3), 8 / 9 (0, p_gear2, 0 / 1), 10 (104, p_lgear0, 0). Placed gear0 types: 0 x 10, 1 x 16, 10 x 8 (all sets).

### Hit, effects, sounds, persistence
- Neither class is breakable (no hit region); no effects.
- gear0: loop SE 0xf8 `SE_GM_K_HAGURUMA_TOWER_LOOP` from the end of its load until unload, for every type (also the non-solid ones). gearobj: no SE.
- Nothing saved; no online slot.

### Open (roadmap M4/09)
- Turning direction: **read 2026-11-16 (Opus batch 2)**, see "Turning direction (rim move)" below. The sign of the drawn picture (OPD `+0x38` through the quaternion matrix `0x8228e158`, lanes lost in the decompile) is the same as the rim: CONFIRMED (sprite angle handedness, FACTS; batch 5 2026-11-16).
- Runtime depth globals `[0x829225b0]` / `[0x829225b4]` / `[0x82922664]` / `[0x82922670]`.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_gear.gd`, `gimmick_gear_deco.gd`): APPLIED 2026-11-14 (fix 4 = comments only, depth values open)
1. gear0 collider: a **one-way** circle (kind 1: stand on it from above, pass from below / the sides), not a solid one.
2. gear0 loop SE 0xf8 at (x, y) for every placed gear0 (handle kept, stopped when the gear is freed); a positional loop through `SePlayer`.
3. gear0 type >= 11 -> type 1 (ctor default), not dropped.
4. Both: layer 2 (BG band) with their own depths; replace the INFERRED `DrawOrder.GEAR_DECO` comment by "layer 2, depth runtime global".
5. Tests: one-way circle (jump through from below, land on top), SE started per gear and stopped on free, type clamp. Render (`tests/tools/gear_render.gd`): every gear0 type at angles 0 / 90 deg, a gearobj cluster.

### Turning direction (rim move `0x82393898`, Opus batch 2 2026-11-16, CONFIRMED from the projx decompile)
`0x82393a88` (move) computes `da = rate (+0xf8) x dt` and, for every rider (contact point P from message 0x204), calls `0x82393898(da, gear, &out, &P)`. It returns false (rider not moved) when |da| < 1e-5 in all lanes (`0x82903010`); otherwise:
- `d = P - centre` (centre = `+0xec`, `+0xf0` = x, y), `t = normalize(d.y, -d.x)` (`0x825c1108`; a zero vector passes through), **out = t x (radius `+0xfc` x da)**: a step along the tangent of fixed length `radius x da`, whatever the rider's distance. It is sent as the payload of message **0x205** (`{sender +4, rider handle, ..., out}`, `0x825bed60`).
- With y down on screen: a rider at the right of the centre (d = (+, 0)) gets out = (0, -k): it moves **up**; at the top (d.y < 0) it moves left. So a **positive rate (positive p1) carries riders counter-clockwise on screen**, negative p1 clockwise. Chapter 1's gear0 (p1 = -6.0) therefore turns **clockwise** on screen, one turn per 6 s.
- The rider is not rotated about the centre (no arc, no distance change): the step is the tangent at the current spot, so a rider far from the rim drifts outwards over time. The Godot rider carry should be this tangent step, not a rotation.
- Sign of the drawn picture: the angle `+0xf4` goes to OPD `+0x38` (third Euler value, `0x8228e288` -> quaternion matrix `0x8228e158`; the VMX lanes of that matrix are lost in the decompile). **CONFIRMED (Opus batch 5 spot-check, 2026-11-16) by FACTS "Sprite angle handedness"** (`0x823d69e0` flips y and builds the XNA-style roll matrix `0x823d6bc8` -> `0x8228e288` / `0x8228e158`: a positive sprite `+0x38` turns counter-clockwise on screen): the picture turns the same way as the rim (positive rate = counter-clockwise); Godot `spr.rotation = -angle` (fix 6) is right.

### Runtime depths (Opus, 2026-11-16)
Static-init chain values (larger = nearer; layer 2 BG, behind every layer-3 sprite): `[0x829225b0]` (p_gear01) = **20065.535**, `[0x829225b4]` (p_gear00) = **20131.072**, `[0x82922664]` (gear0 non-radius types) = **20000.0**, `[0x82922670]` (radius types) = **20196.608**. The fg tiles are at 15065.536 and candles at 20589.824 in the same layer: the gears sit **in front of the tiles and behind the candles**. **Godot fix (Sonnet)**: gear z between the fg tiles and the candles, ordered 20000 < 20065 < 20131 < 20196.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: both classes complete; INFERRED / NOT BUILT rows = fix list)
- [x] 2. Spawn and data (gear0 type >= 11 -> type 1 built; gearobj types 0..25)
- [x] 3. State machine (rim direction CONFIRMED 2026-11-16: positive rate counter-clockwise; picture sign the same (CONFIRMED by the sprite angle handedness, 2026-11-16); Godot sign + rider step = fix 6)
- [x] 4. Collision (gear0 circle is the kind 1 one-way shape, built; test: not solid, top rim one-way floor)
- [x] 5. Interaction (fix list built 2026-11-14..16) (riders by 0x204: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (layer 2, depths 20000 / 20065.535 / 20131.072 / 20196.608 built 2026-11-16 via `DrawOrder.gear_z`: in front of the fg tiles, behind the candles; looked at in gear_render)
- [x] 9. Sounds (gear0 loop SE 0xf8 for every type, stopped on unload)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`gear_test`, `gear_bell_test`, `gear_render`)

### Godot fix list 6-7 (Sonnet; from the 2026-11-16 read, `gimmick_gear.gd`)
6. **(built 2026-11-16, gear_test)** Direction: `rate = TAU / p1` positive must turn **counter-clockwise on screen** (Godot `rotation` positive = clockwise, so `spr.rotation = -angle`; the rim and the picture follow the same sign). Replace the INFERRED comment (line 7 of the file). Riders: each move step adds `tangent x (radius x rate x dt)` with `tangent = normalize(d.y, -d.x)` (d = rider contact point - centre, y down), no rotation about the centre, nothing when `|rate x dt| < 1e-5`. Test: p1 = +6 and -6, rider at right / top, step vector and sign of the sprite rotation.
7. **(built 2026-11-16)** Message 0x205 is a per-frame position DELTA added to the player (FACTS: Gergoth vacuum uses the same message), so the tangent step is applied once per move as a delta (resolved 2026-11-16).
