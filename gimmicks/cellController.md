# cellController (level object): grid of breakable flesh cells (chapter 3)

Gimmick class `cellController` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82388048`, name fn `0x82388038`. **RE pass 1 (Opus, 2026-11-14)**: Init / grid spawn, sway, hit relay and online batches read; the per-cell break loop's packed event word and the message handler `0x82389308` are summarized (pass 2, roadmap M4/09). **Built 2026-11-14 (Sonnet).** The cells themselves: [cell.md](cell.md). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_02 (58). Hard sets: 00_02 (58, same params). Survival sets: -.
- Params {p0 cell type 0..5, p1 columns, p2 rows}; all mode 0, no parent. Type counts (Normal): 0 x1 (12 x 1 row), 1 x3, 2 x8, 3 x7, 4 x33, 5 x6; grids from 1 x 1 up to 14 x 1 and 4 x 4.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_cell_controller.gd` (`GimmickCellController`: Init params, 16 px grid snap, p1 x p2 cells of type p0, the sway clock; no draw / box), registered in `stage_objects.gd` (`cellController`). Test `tests/gimmicks/cell_test.gd` (all 58 controllers = 227 cells, normal + Hard; controller 77 = 12 cells of 32 px at (1456 + 32 i, 1264); snap rule; sway), render `tests/tools/cell_render.gd`. **Not built:** the hit relay (0x205 to the cells, packed events, 0x210 online batches, receive 0x82389878): the Godot cells run their own hit check, so the relay only matters online (M5); message handler `0x82389308` and the release walk at `+0xf8` unread. The sway angle only tilts the normal-map light of the type 3..5 cells (INFERRED: how the exe draw uses the sway vector is unread). **Order (INFERRED):** `StageObjects` makes the cell grids after the zones and enemies, so enemies snap to the floor before the tile-3 blocks exist (00_02 has an eye at (1488, 960) inside the 64 px block grid at (1392, 928): with the cells first it was lifted onto their top; `chapter1_spawn_drop_test`). The exe order of the enemy floor snap vs the cell Init is unread. Not seen in play.

## RE (Opus, 2026-11-14)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged.

**Routines** (vtable `0x821e5e60`, alloc 0x138, create `0x82388048` -> ctor `0x823880a0` on the gimmick base `0x823722d8`): +0x00 dtor `0x823881d0`; +0x08 Load `0x823885d8` (clears the event list, Init slot vt+0x60); +0x0c release `0x82388660`; **+0x1c Update `0x82388720`**; no draw (+0x24 stub), no region slot; **+0x40 message handler `0x82389308`**; +0x48 Init `0x82388330`; **+0x74 online receive `0x82389878`**.

**Init `0x82388330`**: type p0 -> `+0x11c`; cell size = **32 / 64 / 128 for p0 % 3 = 0 / 1 / 2**; (x, y) **rounded to the 16-px grid** (remainder < 9 down, else up); then **p1 x p2 cells** are created through the factory (`0x82377770("cell", x0 + i size + size/2, y0 + j size + size/2, {p0}, 4)`), column i < p1, row j < p2; the controller's rect `+0x108..+0x114` = (x0 - 4, y0) .. (x0 + p1 size + 4, y0 + p2 size), `+0x104` = 1, room id at (x0, y0) -> `+0x118`. The cells register with the controller (the controller walks them through its child list `+0xd4..+0xd8`; each cell finds the controller with vt+0x70).

**Update `0x82388720`** (skipped while byte `+0x120` is set):
1. **Sway**: clock `+0x134` += dt; angle = sin(pi/2 x t + 3 pi/2) x (-pi/6) = **(pi/6) cos(pi/2 t)** (`0x821df71c`, `0x821df764`, `0x821df93c`; `0x822d2870` = sin): a 30 deg swing with a **4 s period**, turned into a rotation (`0x8228e288`) and applied to a constant vector (`0x821f8fb0..`); the result is stored at `+0x124..+0x130` and copied by every type-3..5 cell each frame (their mesh sway; how the cell draw uses it is cell pass 2).
2. **Hit relay**: queries the hit manager with its whole rect (room `+0x118`, mask 0x40000041 for types 0..2, 0x40000040 for 3..5, same rule as cell.md); when a region hits it, for every live, unbroken cell in its list it repeats the query with that cell's region and, on a hit, sends the cell **0x205** {impulse}: player-side region -> attack direction (`0x82227f00`) normalized, y negated, scaled by `0x821f8c40..` constants; flagged enemy-side region -> the knock vector `+0x20`, normalized, length capped at 600. It also appends one **packed event** (cell index `+0x8c` in the high half, sign / magnitude bits of the impulse in the low half: `|v| x 100` clipped to a byte, x / y sign bits) to its event list `+0xe4..+0xf0`.
3. **Online batch**: when events are queued, up to **60** per frame are packed into message **0x210** {count, events} and relayed (`0x82377978(obj, msg, 1)`); receivers get it through vt+0x74 (packet kind 9 -> local message 0x210 to the controller -> handler `0x82389308` breaks the listed cells, INFERRED from the shapes: pass 2).
4. Releases the deferred cell handles queued at `+0xf8` (list walk at the end, not read in detail).

**Collision / hit (rule 9)**: the controller itself has no box and no draw; it is **not breakable**. Everything the player sees and hits is the cells (cell.md: solid tile-3 grid cells, one-hit break, types 0..2 by player attacks).

**Effects / sounds**: none of its own (the cells play SE 0x119 when they break).

**Save / persistence**: nothing saved: a stage restart rebuilds the grid. Online: breaks are synced by the 0x210 batches (event list above).

### Sway vector and impulse constants read (Opus batch 2, 2026-11-16; listing `0x82388768..0x823887c0`, `0x82388bd4..0x82388dec`, projx decompile)
- **Correction of Update item 1**: the sway is not a one-axis swing. With `t` = clock `+0x134`: `a = (pi/6) cos(pi/2 t)` and `b = (pi/6) sin(pi/2 t)` (`sin(t pi/2 + pi) x -pi/6` and `sin(t pi/2 + 3pi/2) x -pi/6`, `0x822d2870`); `0x8228e288(a, b, 0)` builds the Euler rotation (x = a, y = b, z = 0; third angle f3 = 0 = `[0x821030c4]`) and the constant vector `[0x821f8fb0]` = **(0, 0, 1, 1)** is multiplied by it: the result is the **z axis turned by (a about x, b about y): a cone of 30 deg half angle, one circle per 4 s**. The vector's three lanes go to `+0x124 / +0x128 / +0x12c` (`+0x130` = 0) and are copied into every type-3..5 cell. With the engine's D3D-style row-vector Euler convention the lanes are **(cos a sin b, -sin a, cos a cos b)** (INFERRED sign / order: the engine's quaternion helper `0x8228e158` lost its lanes in the decompile; only a mirror of the sway would differ). It is a **direction (light) vector**, not a displacement; how the cell draw consumes it stays with cell.md (shader light, not traced).
- **Hit impulse (item 2)**: player-side region: `d` = normalize(attack direction from `0x82227f00`, zero passes through), **impulse = (d.x x 200, -d.y x 200)** (`[0x821f8c40]` = 200 in all four lanes; y negated by a sign-bit xor). Enemy-side region: knock vector `+0x20` (x, y): if its length < **600** (`0x821c6d4c`) it is used unchanged; else it is normalized and scaled to **600** (`0x821f92b0`). The impulse is sent in message 0x205 and packed as `|v| x 100` clipped to a byte plus sign bits (as written above).
- **Not read**: the message handler `0x82389308` (1388 B) and the release walk at `+0xf8`; the Godot controller has no consumer of the sway vector yet (cells types 3..5 draw it as a light).
### Message handler, online receive and the end walk read (Opus batch 3, 2026-11-16; decompile `0x82389308`, `0x82389878`, tail of `0x82388720`; CONFIRMED unless tagged)
- **Event word** (4 B, queued by Update item 2 and by handler 0x205 alike): bits 31..16 = cell index (region `+0x8c`), byte 1 = packed direction, byte 0 = strength flag. Direction d = `normalize(impulse)` (`0x82454930` is the engine's normalize; its argument is lost in the decompile, INFERRED from its other uses); byte 1: bit 0 = x negative, bits 1..3 = `(int(|d.x| x 100) & 0xff) >> 5` (0..3), bit 4 = y negative, bits 5..7 = the same for y. Byte 0 = 1 when the impulse length > **205** (`[0x821dfe5c]`) (enemy-side knock vector, up to 600), 0 for the player-side impulse (length 200).
- **Handler `0x82389308` (vt+0x40)**: message **0x205** (the controller receives it too: payload region handle `+8`, impulse `+0x14 / +0x18`): the region must be alive (flag bit 0); queues the event word above for the batch (no cell is hit by the handler itself). Message **0x210** (n = `+0x104` words from `+0x14`): for each word whose cell index is not yet in the pending map `+0xf4` (std::map header `+0xf8`, key = cell index), **decode and insert**: x = ((b >> 1) & 7) x (-1 if bit 0), y = (b >> 5) x (-1 if bit 4) (small integers 0..+-3), **normalize**, then **x 200 if byte 0 = 0, x 600 if byte 0 = 1** (`[0x821f8c40]` / `[0x821f92b0]`), stored as an 8-byte {x, y}. Any other message goes to the base handler `0x82372518`. So a remote hit arrives as a direction quantized to 7 steps per axis (-3..+3) with a fixed strength of 200 (a player hit) or 600 (an enemy hit), not the exact vector.
- **Receive `0x82389878` (vt+0x74)**: packet kind **9** only: copies the body (size >> 2 words) into a message **0x210** (sender and target = the controller's id `+4`) and posts it locally (`0x825becc0`). The sender side (Update item 3) splits the event list into messages of at most **60** words (`0x3c`), `0x82377978(controller, msg, 1)` when online (`[0x8291d8fc]` set).
- **The `+0xf4` walk (end of Update, runs every frame, also online-only data)**: for each pending entry, finds the cell object by the index in the stage object list (`[0x8291d8fc]` list `+0x14`) and **sends it message 0x205 {impulse x, y}** (sender = the controller), frees the {x, y}, then clears the map (`0x82596378`). So the remote hit reaches the cell through the same 0x205 as a local hit; the cell breaks in its own state 3 (cell.md).
- **Controller end rule (new, tail of Update)**: after the walk it scans all its cells (list `+0xd4..+0xd8`, handles that still resolve; under the critical section when `+0xcc`): **all broken** (cell `+0x2858`, AND over the cells) latches byte **`+0x120`** = 1 (Update, sway and hit relay, is skipped from then on); **all dead** (`+0x2859`, the burst finished) latches `+0x121` = 1 and sets the object word **`+0xe` = 0** (the controller ends itself, a stage object released by the base). Unresolved handles are skipped (they count as neither broken nor unbroken).
- Nothing left unread in this class except the engine's online object list indexing (`[0x8291d8fc]` list element = the cell by creation order, INFERRED = the cell's `+0x8c` index) and the lane order of the sway vector (above).

### Open (pass 2, roadmap M4/09)
- (Read 2026-11-16: the message handler, the release walk and the end rule, section above.) The cell side: cell.md Open.

### Godot build list (Sonnet; new `godot/gimmicks/gimmick_cell_controller.gd`, together with cell.md's list)
1. `StageObjects`: `cellController` -> snap (x, y) to the 16-px grid (remainder < 9 down), spawn p1 x p2 cells of type p0 at the centres x0 + i size + size/2, y0 + j size + size/2 (size 32 / 64 / 128 by p0 % 3).
2. **(built 2026-11-16, cell_test)** Sway clock: the cone vector (cos a sin b, -sin a, cos a cos b), a = (pi/6) cos(pi/2 t), b = (pi/6) sin(pi/2 t), handed to its type-3..5 cells (light vector, visual only; replaces the one-axis angle). 3. **(built 2026-11-16: `GimmickCell.player_impulse`; the exe y negation = its render y-up, Godot pieces are y-down so no negation)** Impulse constants: player-side (d.x x 200, -d.y x 200), enemy-side knock vector capped at length 600 (see "Sway vector and impulse constants read"); check `gimmick_cell_controller.gd` against both.
3. Break relay: the cells take their own hits (cell.md build list 3); the controller only matters online (0x210 batches, M5).
4. Test: 00_02's 58 controllers spawn the right number of cells at the right centres and sizes (e.g. index 77 type 0 12 x 1 at (1440, 1248) -> 12 cells of 32 px), the controller is not hittable.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (all slots read 2026-11-16, incl. 0x82389308 / 0x82389878)
- [x] 2. Spawn and data (built 2026-11-14)
- [x] 3. State machine (built: per-frame sway)
- [x] 4. Collision (none of its own)
- [x] 5. Interaction (RE done 2026-11-16: 0x205 queue, 0x210 batches of <= 60, decode to a quantized direction x 200 / 600, 0x205 to the cell; relay itself waits for M5 online, fix 6 here)
- [x] 6. Hit and break (not breakable itself; test)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (no draw; sway feeds the cell draw)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done 2026-11-16: not saved; 0x210 batches read; build = M5, fix 6)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (cell_test, cell_render)

### Godot fix list 5-6 (Sonnet; `gimmick_cell_controller.gd`, from the 2026-11-16 read)
5. **BUILT 2026-11-16 (cell_test; a freed cell counts as dead, INFERRED)** End rule: each frame after the sway, count the cells of the grid: when **all are broken** stop the sway (`step` returns at once; the cells' light vector keeps its last value); when **all are dead** (the burst finished) `queue_free` the controller. Test with one 1 x 1 grid: break the cell, sway stops; after its burst the controller is freed.
6. **BUILT 2026-12-03** (`GimmickCellController.event_word` / `word_impulse` / `relay_hit` / `net_recv`; `gimmick_relay_test`; one word per world event, not the exe's batches of up to 60; layout INFERRED, M5/30) (M5 online, with the cell relay) Quantize a hit sent to a peer like the exe: direction normalize(impulse), per axis sign + `(int(|d| x 100) & 0xff) >> 5` (0..3), strength flag = impulse length > 205; the receiver rebuilds normalize((+-m.x, +-m.y)) x 200 (flag 0) or x 600 (flag 1) and delivers 0x205 to the cell. At most 60 events per message.
