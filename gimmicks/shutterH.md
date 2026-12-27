# shutterH (level object): horizontal sliding bridge / gate

Gimmick class `shutterH` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823bc160`, name fn `0x823bc150`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). The horizontal sibling of [shutterV](shutterV.md) (same switch protocol). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_02 #5 at (160, 1376), **child of the lever `switch` #4**, p0 = 320, p1 = 1.0 (both sets).
- 00_04 #30 at (2520, 1776), no parent, p0 = 224, p1 = 1.0 (both sets).
- Survival (normal / hard) #76 at (1072, 1952), no parent, p0 = 224, p1 = 1.0.
- Without a parent nothing sends it 0x20a, so the 00_04 and Survival ones never move (the class has no other trigger).

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_shutter_h.gd` (solid slab `StageMover`, two end hurt regions in `bones`, states 0..3, riders carried, `started` / `finished` -> the parent lever lock / unlock in `_link_children`, draw shutter1 u 14..418 v 15..48 layer 2), registered in `stage_objects.gd`; test `tests/gimmicks/shutter_h_test.gd` (00_02 lever throw / back / lock, 00_04 stays put, shapes, hurt, rider), render `tests/tools/shutter_h_render.gd`. Not seen in play. **Fixed 2026-12-24:** the end boxes never hurt a player (`PlayerDamage` kept the hitting object in a Node variable, an `EndBox` is no Node, the script stopped there), found by `chaos_run.gd`; they are now searched from every room (room 0) and the hit side comes from the box (`shutter_end_hurt_test`, 24 checks failed before).

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4).

**Routines** (vtable `0x821e7f00`, create `0x823bc160` -> ctor `0x823bc1b8` on the gimmick base): +0x00 dtor `0x823bc2b8`; +0x08 Load `0x823bc470` (`dchd_default` -> `+0x184`, texture `data/gimmick/shutter/shutter1.dds` (432 x 96) -> `+0x174`); +0x0c Unload `0x823bc4d0`; +0x10 region slot `0x823bc508`; **+0x14 move step `0x823bc620`** (dt); +0x1c Update `0x823bc700`; +0x24 Draw `0x823bc838`; +0x40 message handler `0x823bcc80`; +0x48 Init `0x823bc3a0`; helpers: shapes `0x823bce28`, carry `0x823bccf0`, finish-notify `0x823a5d10` (shared with shutterV: 0x20c to the parent).

**Init `0x823bc3a0`** (p0 int, p1 f32): closed x `+0xf8` = x; position `+0xec / +0xf0` = (x, y); **open x `+0xfc` = x + p0**; **travel time `+0x100` = p1 s (<= 0 -> 0.05)**; shapes built.

**Shapes (`0x823bce28`, from the position (X, Y))**:
- **solid** (`+0x10c`, corners `+0x114 / +0x11c`): **(X + 21, Y) .. (X + 381, Y + 25)**: a 360 x 25 slab (room object kind 3, solid).
- **left end hurt box** (`+0x124`, `+0x12c / +0x134`): (X + 2, Y + 1) .. (X + 20, Y + 29).
- **right end hurt box** (`+0x13c`, `+0x144 / +0x14c`): (X + 382, Y + 1) .. (X + 400, Y + 29).

**Region slot (`0x823bc508`, while vt+0x54)**: the solid slab registered once as a room object of kind 3 and rewritten every update (on while vt+0x4c); **both end boxes registered every update with `0x823c4c40(0.5 s, shape, 0x30081, room 0, handle, 0, power 10)`: neutral list, percent -> 10 % of a player's max HP per touch, 0.5 s re-hit** (the skull ends of the picture). Not breakable (no target bit 8, no HP, no hit reaction).

**Messages (`0x823bcc80`)**: **0x204** (contact) -> the sender into the riders list `+0x154` (emptied every update); **0x20a** with byte != direction `+0xf4` -> request `+0x104` = 1; others -> base.

**Update (`0x823bc700`) + move step (`0x823bc620`)**:
- 0: wait for the texture, Init slot vt+0x60 -> 1.
- 1 (idle): on request: **0x20b to the parent** (vt+0x70; the lever locks, hammer.md "Lever lock"), request 0, clock 0, **direction flipped** -> 2.
- 2 (moving, move step): clock += dt, f = min(clock / T, 1); at f = 1: finish-notify (**0x20c** to the parent), clock 0 -> 3; **x = closed + (open - closed) x (direction ? f : 1 - f)** (linear); riders get **0x205 (dx, 0)** for the frame's dx when |dx| > 1e-5 (they ride along); Update rebuilds the shapes.
- 3: finish-notify again (0x20c twice, as shutterV) -> 1.
So the first lever throw (byte 1) slides it p0 px to the right in p1 s (00_02: 320 px in 1.0 s), the next throw (byte 0) slides it back; the lever is locked while it moves.

**Draw (`0x823bc838`)**: one quad of `shutter1.dds`, **texture u 14..418, v 15..48** (half-texel inset), quad **x - 2 .. x + 402, y - 1 .. y + 32** (render y up: from 1 px above to 32 px below the position), white, **layer 2, depth 20393.216** (`0x82924070` = 65.536 x 6 + `0x82924028` (5000-chain = 20000), initialiser `0x827fc278`), no flip. The rest of the picture (chains, bones) is not drawn by this class.

**Sounds / effects**: none (no SE or effect call in the class; shutterV's 0xef / 0xee are its own).

**Save / online**: nothing saved; no online slot: the lever's message drives each console.

### Open (roadmap M4/09)
- None in the class.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_shutter_h.gd`, a solid `StageMover`, or a horizontal mode of `gimmick_shutter.gd`)
1. `StageObjects`: `shutterH` -> closed x = x, open x = x + p0, time p1 (<= 0 -> 0.05), parent lever link (0x20a byte).
2. Solid slab (X + 21, Y) .. (X + 381, Y + 25); two end hurt boxes (X + 2..20 / X + 382..400, Y + 1..29), players only, 10 % max HP, 0.5 s re-hit.
3. States 0..3, direction flip, linear slide, 0x20b on start / 0x20c twice at the end to the parent lever (lock / unlock), riders carried by dx.
4. Draw `shutter1` u 14..418 / v 15..48 at x - 2 .. x + 402, y - 1 .. y + 32, layer 2 band depth 20393.216.
5. Tests: 00_02 lever throw -> 320 px right in 1.0 s, back on the next throw, rider carried, end boxes hurt 10 %, lever locked while moving; 00_04 one stays put. Render: closed, half, open.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none; no online slot)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: test green, render looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No `INFERRED` / `INFERRED` / `GAP` text in the doc; routines table items were all read from the exe (shapes `0x823bce28`, init p0 = open offset, p1 = travel time <= 0 -> 0.05, hit boxes 0x30081 10 %, 0.5 s).
    - Shipped as built from the Xenon read (2026-11-14, Sonnet): solid slab `StageMover` with riders carried, two end hurt boxes in `bones`, states 0..3, `started` / `finished` -> parent lever lock / unlock, draw shutter1 layer 2.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: **agrees, no mismatch.** PS3 twin `Gimic::ShutterH` (10 own rows incl. 2 dtors): Initialize (3) = Xenon +0x08 Load (texture shutter1.dds; PS3 helper `releaseTexture()` = +0x0c Unload); Terminate (4); PreUpdate (5) = +0x10 region slot `0x823bc508` (PS3 `updateHitRect()` = solid slab + two end hurt boxes); **UpdateSerial (6) = Xenon +0x14 move step `0x823bc620`** (the extra slot only this class has; Godot `StageMover` movement); PostUpdate (8) = +0x1c Update states 0..3; Draw (10) = +0x24; ReceiveMessage (17) = +0x40 (0x204 contact -> riders list, 0x20a byte != direction -> request; PS3 `clearFootQue()` = the riders list emptied every update, `notifyVelocity(float)` = the carry); SetParameter (19) = +0x48 Init (p0 open offset, p1 travel time). `lockSwitchObject()` / `unlockSwitchObject()` = the finish-notify `0x823a5d10` (0x20c to the parent lever; Godot `started` / `finished` -> `_link_children`). Child classes: none.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: more from the demo: names only: `lockSwitchObject`, `unlockSwitchObject`, `notifyVelocity`, `clearFootQue`, `updateHitRect`, `releaseTexture`; no values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none open: nothing INFERRED in this doc (all read from the Xenon exe).

Read against the original side by side 2026-12-27 (M8/06): region slot `0x823bc508`, step `0x823bc620`, update `0x823bc700`, draw `0x823bc838` in raw code: same as ours (no sound).
