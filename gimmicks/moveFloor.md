# moveFloor (moving platform on a path)

Class index 11, create `0x8239bc88`, ctor `0x8239bce0`, vtable `0x821e6a80` (exe 0.0.2.4; moveFloor2, index 12, shares the ctor). Init `0x8239beb8`, load `0x8239c0e0` (`data/gimmick/movef00/p_movef00.opd`), collider `0x8239c178` (+ box `0x8239cb00`), move `0x8239c2d0`, update `0x8239c708`, draw `0x8239c7e8`, message `0x8239c918`, next point `0x8239ca60`. CONFIRMED unless tagged.

## set.dat params (u32: 5 fixed + (x, y) pairs)
| p | field | meaning (CONFIRMED use) |
|---|---|---|
| p0 | +0xfc | type 0..5 (>= 6 -> 0): row of table `0x821d64e8` (anim, stopped frame, w, h) |
| p1 | +0x100 | 1 = loop (after the last point jump back to the first), 0 = ping-pong (reverse at the ends) |
| p2 | +0x10a | 1 = collider kind 0x20000001 (one-way platform, kind 1), 0 = 0x20000003 (solid) |
| p3 | +0x104, +0x109 | speed in px/s = abs(p3); p3 < 0 = going backwards (starts at the last point unless p1 loop) |
| p4 | +0x108 | 0 = moving from the start; != 0 = stopped until switched |
| p5.. | +0x13c | path points (x, y) as int16; none = stays at the set.dat (x, y) |

Type table: 0 = anim 0, stopped frame 3, 32x16; 1 = anim 1, (no stopped frame), 48x16; 2 = anim 2, frame 12, 32x16; 3 = anim 3, frame 16, 48x16; 4 = anim 4, frame 16, 48x16; 5 = anim 5, (none), 32x8.

## Chapter 1 (stage00_00)
12 objects (all p1 0 ping-pong, p2 1, p4 0): type 0 speed 90 path (2232,1326)->(2088,1326)->(2088,1206); type 0, 40, (1184,2200)<->(1184,2304); type 3 horizontals at (2864..2992, 1136) 50, (2992..2864, 816) 60, (3632..3760, 576/512/448/384) 50/60/40/30; type 4 verticals (2864, 1072..896) 50, (3696, 768..640) 40, (3696, 320..224) 45; one type 3 at (1136,1112) speed 45 with no path (static).

## Godot
Built: `GimmickMoveFloor` (`godot/gimmicks/gimmick_move_floor.gd`, a `StageMover`), registered in `StageObjects` for `moveFloor` and `moveFloor2`; test `tests/gimmicks/move_floor_test.gd` (loop wrap by moving, reverse starts, 0x209 / 0x20a, layer 3 z); render `tests/tools/move_floor_render.gd`. Fix list 1, 2, 4, 5 applied 2026-11-14 (Sonnet); fix 3 (collider room scope) decided 2026-12-04: `StageHit.movers` stay global, equivalent on all shipped data ("Room scope check").

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged.

### Routines (vtable `0x821e6a80`, alloc 0x148, ctor `0x8239bce0` on the gimmick base `0x823722d8`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x8239bd98` | free | node free | FAITHFUL |
| +0x08 | Load `0x8239c0e0` (listing) | base OPD load `data/gimmick/movef00/p_movef00.opd` | `setup` | FAITHFUL |
| +0x0c | Unload `0x8239c0f0` (listing) | frees the path points, base unload | node free | FAITHFUL |
| +0x10 | region slot `0x8239c178` | once: collider registered (`0x82372cf8`), kind **0x20000001 (one-way) when p2 != 0, else 0x20000003 (solid)**, in the room at its position when vt+0x78 returns 1 (**moveFloor**: `0x82220020` = 1) or room 0 (**moveFloor2**: `0x825f4168` = 0); then the box | `StageMover` + `StageHit.movers` | FAITHFUL on the shipped data (room scope not built: equivalent, "Room scope check") |
| +0x14 | move step `0x8239c2d0` (dt) | path motion, riders, box (below) | `step`, `StageMover.update` | FAITHFUL (wrap by moving) |
| +0x1c | Update `0x8239c708` | state 0 load: OPD **layer 3**, depth `[0x82922ae8]`; 1 -> 2 when vt+0x50 clears (stage start), flag `+0xc` \|= 2: only then the path step runs (raw `0x8239c72c..0x8239c754`, corrected 2026-12-27); every frame the rider queue `+0x110` is cleared (`0x8238afb8`) | `setup` | FAITHFUL (layer 3, depth 5065.536) |
| +0x24 | Draw `0x8239c7e8` | stopped and the type has a stopped frame -> that still frame; else the type's anim (play flag = vt+0x50 == 0); no flip | `_draw_state` | FAITHFUL |
| +0x40 | message handler `0x8239c918` | 0x204 rider queue; 0x209 toggles moving; 0x20a moving = (byte != 0); else base | `message` | FAITHFUL |
| +0x48 | Init `0x8239beb8` | params (table above), start point, first target | `add_to`, `setup` | FAITHFUL (loop + reverse start) |
| +0x74 | stub | no online slot | - | FAITHFUL |
| +0x78 | `0x82220020` (moveFloor) / `0x825f4168` (moveFloor2) | room scope of the collider (1 / 0) | - | not built: equivalent (fix 3 decided) |
Helpers: next target `0x8239ca60`, carry riders `0x8239c9a0`, box `0x8239cb00`, rider queue add `0x82393c08`. **moveFloor2** (create `0x8239cd78`, vtable `0x821e6b00`) is moveFloor with only slot +0x78 changed (compared slot by slot): its collider is registered in room 0 instead of its own room.

### Spawn and data (Init `0x8239beb8`)
- Position fields `+0xf4 / +0xf8` (current), set.dat point `+0xec / +0xf0`. Path: point count = (param bytes - 20) / 8, each (x, y) stored as int16 (`+0x13c..+0x140`).
- No points: stays at the set.dat (x, y), current index `+0x130` = -1 (never moves).
- Start index `+0x130` = **the last point only when reverse (p3 < 0) and not loop**; else point 0 (a reverse loop starts at point 0 and heads for the last point). Position = that point; first target by `0x8239ca60`.
- Ctor: moving flag `+0x108` = (p4 == 0), collider handle `+0x10c` = -1, indices `+0x130 / +0x134` = -1.

### State machine / motion (move step `0x8239c2d0`, next target `0x8239ca60`)
- Runs only while active (vt+0x54), a target exists (`+0x134` >= 0) and moving (`+0x108`): distance = speed x dt; while it is > 0: if the target is farther, move along the normalised direction by the distance and stop; else snap to the target, current = target, next target, distance -= segment length (carry-over).
- **Next target**: fewer than 2 points or no current -> -1 (stop). Forward: current + 1; past the end: **ping-pong -> current - 1 and direction backward; loop -> point 0, reached by moving (no teleport)**. Backward: current - 1; below 0: ping-pong -> current + 1, forward; **loop -> the last point, by moving**.
- After the motion: displacement (dx, dy) -> message **0x205 (dx, dy)** to every rider queued this frame (0x204 senders), then the box is rewritten.
- **Rider at a wall (CONFIRMED 2026-12-24, built 2026-12-25, GIM-6):** the player adds 0x205 (`0x82460e80` -> `+0x9d8 / +0x9dc`) to his position before his own move step (`0x82458448`), and that step pushes his body out of tiles and solid boxes also when he stands still (`0x82456ef8`). So he stops at the wall, the platform slides on under him and he drops when it is gone. Godot: `StageMover.carry_x` moves the rider in whole px and stops before the first blocked column; used by every mover that carries sideways (moveFloor, balance, gear0, PushBox, shutterH). Before, five floors of 00_10 pushed him 20 to 40 px into the wall, 00_00 and 00_09 5 to 8 px. Test `gimmicks/platform_ride_test.gd` (19 of 24 checks fail on the old code). Not copied: the original does not carry Soma during his axe hop (vt+0x3b8).
- Data: 14 loop floors (00_10 type 5, speed 120, 5 points) whose last point is not always the first, so the wrap segment is a real move (e.g. (1584, 1280) back down to (1584, 1792)); 00_03 has reverse stopped floors (p3 = -24, p4 = 1).

### Collision (`0x8239cb00`)
Box (x - w/2, y) .. (x + w/2, y + h) from the type table (w, h), rewritten after every move (`0x823c4220`) and enabled by vt+0x4c (`0x823c3360`). Every placement has p2 = 1: one-way platforms (kind 1). Blocks / carries whatever the room collision serves; riders are the bodies that send 0x204 (players; other senders: roadmap M4/09 "0x204 contact sender").

### Interaction, hit, effects, sounds, persistence
- Moved by its path only; 0x209 (toggle) / 0x20a (set) from a parent switch start / stop it (00_03 / 00_04 / 00_05 / 00_09 stopped ones, p4 = 1).
- Not breakable (no region of its own, no hit reaction); no damage; no effects; no SE.
- Nothing saved; no online slot: the path is deterministic from the stage start and the moving flag only changes by the parent's messages (which sync themselves).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_move_floor.gd`): 1, 2, 4, 5 APPLIED 2026-11-14; 3 open (gap)
1. Loop wrap: after the last point head for point 0 by moving (backward: point 0 -> the last point); no teleport.
2. Start: reverse and not loop -> the last point, going backward; reverse loop -> point 0 heading for the last point.
3. **DECIDED 2026-12-04, not built (data check, see below)**: collider room scope: moveFloor only in the room at its position (moveFloor2: room 0 = everywhere); Godot keeps the global `StageHit.movers`.

### Room scope check (Sonnet, 2026-12-04; `node tools/mover_room_scope.mjs`)
The exe registers the collider in one room R (moveFloor: the room at its position; moveFloor2: room 0) and a query in room Q sees R only when R is Q, in Q's `.hit2` list or 0 (`StageHit.hit_rooms`). Godot's global list differs only when a body in a room Q that does not see R touches the box. For every moveFloor / moveFloor2 / furiko / gearobj + gear0 (radius types) / bossDoor of stages 00_00..00_11 (normal / Hard share the positions) and the Survival sets (they use the 00_00 layout; 52 of 56 movers identical) the tool takes the swept box (whole path, furiko swing at full amplitude, gear circle, door extent), pads it 24 px sideways / 40 px up and down for a body, lists the rooms of the covered cells and tests that each sees R (also when R were the room of any cell along the path). Result, 143 stage movers + 56 survival movers: **no mover is seen differently by any body in a room**, with three bossDoor edges reported and all harmless: 00_08 doors 28 / 29 (outside cells = room 0 = solid terrain, no body there) and 00_07 door 114 (room 19 begins at the solid floor row below the door's lower end, y 640). Two rooms' movers overlapping in world space cannot matter either: a mover is only tested by bodies standing in cells it covers, all of which see its room. So the global list is equivalent; the only behavioural gap would be a mover reaching a room that does not see its own, which no data has. Stage 00_06 has no set data. Re-run the tool if stage data changes.
4. Draw in layer 3 (the ORTHO2D band of `DrawOrder`, with the other layer-3 gimmicks), not the default z.
5. Tests: 00_10 loop wrap moves back to point 0 at 120 px/s, 00_03 reverse start, 0x209 / 0x20a toggles, carry-over at a corner. Render (`tests/tools/move_floor_render.gd`): each type moving / stopped frame.

### Runtime depth (Opus, 2026-11-16)
`[0x82922ae8]` = **5065.536** (static-init chain `0x827f0668`, [STAGES.md](../STAGES.md) "Draw order": larger depth = nearer within a layer). moveFloor is **layer 3** at depth 5065.536: **behind enemies (10000) and players (15000 + slot)**, in front of nothing but the shots' 5000 band. **Godot fix (Sonnet)**: draw the platform behind the characters (z below enemies).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete; INFERRED / NOT BUILT rows = fix list)
- [x] 2. Spawn and data (reverse-loop start and reverse ping-pong start built, tested on the 00_03 / 00_10 data shapes)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: the anim holds until the hook; corrected 2026-12-27: the path step is gated too, update `0x8239c708` state 1 tests vt+0x50 and switches the step on) (the loop wrap is a move; carry-over; 0x209 / 0x20a tested)
- [x] 4. Collision (open: fix 3: collider room scope decided, not built (Godot keeps global StageHit.movers), see roadmap M4/09) (box and kinds built; room scope: DECIDED 2026-12-04, global `StageHit.movers` is equivalent on all shipped data, see "Room scope check" below; DECISIONS row) **Closed 2026-12-25 (M8/06):** the global mover list is a decision with evidence (DECISIONS, "Room scope check"), nothing is left to build; rider at a wall = GIM-6 above.
- [x] 5. Interaction (0x209 / 0x20a built; riders = 0x204 senders = standing players only, FAITHFUL, read 2026-11-15)
- [x] 6. Hit and break (not breakable, no damage)
- [x] 7. Effects (none)
- [x] 8. Draw (anim / stopped frame, layer 3 depth 5065.536 built 2026-11-16: behind enemies and players; looked at in move_floor_render)
- [x] 9. Sounds (none)
- [x] 10. Save / persistence (nothing saved, no online slot: deterministic path)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`move_floor_test`, `move_floor_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Room scope of the collider (moveFloor = room at its position, moveFloor2 = room 0): not built, decided 2026-12-04 after a data check (`tools/mover_room_scope.mjs`); shipped = global `StageHit.movers`, equivalent on all shipped data.
    - Runtime depth global `[0x82922ae8]` = 5065.536 (was open, CONFIRMED 2026-11-16): shipped = layer 3 band behind enemies / players.
    - 0x204 contact senders beyond players: open on the roadmap (M4/09 "0x204 contact sender"); shipped = players only.
    - No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::MoveFloor`** (11 rows incl. 2 dtors + slot 31) and **`Gimic::MoveFloor2`** (dtors + `isSetRoomNo`): Initialize (3, 40 B) -> Xenon +0x08 Load; Terminate (4; `releasePointList`) -> +0x0c Unload; PreUpdate (5, 496 B; `updateHitRect`) -> +0x10 collider slot; **UpdateSerial (6, 1736 B) -> +0x14 move step** (`updateNextIndex` = next target `0x8239ca60`, `notifyVelocity` = the 0x205 (dx, dy) to riders, `clearFootQue` = the rider queue); PostUpdate (8, 948 B) -> +0x1c Update; Draw (10, 536 B) -> +0x24; ReceiveMessage (17, 3644 B) -> +0x40 (0x204 / 0x209 / 0x20a; `setActive` / `isActive`); SetParameter (19) -> +0x48 Init. **Slot 31 `isSetRoomNo() const` = Xenon +0x78**, and **MoveFloor2 overrides only `isSetRoomNo`** = the Xenon "moveFloor2 is moveFloor with only slot +0x78 changed". Godot `gimmick_move_floor.gd` (one class for both, `StageMover`) lines up except the intentional room-scope shortcut.
  - [x] c. More the demo can give for this file: names: `isSetRoomNo` for slot +0x78, `updateNextIndex`, `notifyVelocity`, `clearFootQue`. The 3644 B ReceiveMessage is much larger than the three Xenon cases (0x204 / 0x209 / 0x20a); a Ghidra read could show whether PS3 handles more messages (`setActive` / rider handling) than the Xenon handler `0x8239c918`.
  - [x] d. Settled here: nothing new. Left open (with reasons): room-scope equivalence (a data check over all shipped sets, not something the demo can settle); other 0x204 contact senders (the Xenon senders are the authority, the PS3 `ReceiveMessage` read above could name them: left open on M4/09).

Read against the original side by side 2026-12-27 (M8/06): step `0x8239c2d0`, update `0x8239c708` in raw code. Fixed: the path starts with the stage, not with the load. Rest same.
