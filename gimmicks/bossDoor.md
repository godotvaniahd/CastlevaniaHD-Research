# bossDoor (level object)

Gimmick class `bossDoor` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823800d8`, name fn `0x823800c8`. **Checklist RE run (Opus, 2026-11-14)**: every routine read (below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_00 (2), 00_03 (6), 00_04 (2), 00_07 (3), 00_08 (2), 00_09 (4), 00_10 (13), 00_11 (13).
- Hard sets: 00_00 (2), 00_03 (6), 00_04 (2), 00_07 (3), 00_08 (2), 00_09 (4), 00_10 (13), 00_11 (13).
- Survival sets: -.
- Totals: 45 normal / 45 Hard / 0 Survival.

## Godot
Built: `StageObjects.BossDoor` + `BossDoorCollider` (`stage_objects.gd`). Fix list 1-5 applied 2026-11-14 (Sonnet): smooth solid collider box over the drawn extent (a `StageHit` mover; its room scope is not modelled), the texture's bottom fc part with a vertically flipped floor door, SE 0xf2 at the start of the opening too, `boss_flag` (stage flag 0x80) forces every door open once all placed bosses have finished. Tests `tests/gimmicks/boss_door_fix_test.gd`, `boss_door_test.gd`; render `tests/tools/boss_door_render.gd`.

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4) unless tagged. States, timings and the switch message were already in [STAGES.md](../STAGES.md) "Boss door and footSwitch" (checked); new here: the smooth collider, the room check, the draw orientation, the open SE, and the audit. Godot: `StageObjects.BossDoor` + `_add_boss_door`, linked from `FootSwitch` in `_link_children`; test `tests/gimmicks/boss_door_test.gd`.

### Routines (vtable `0x821e5ab8`, create `0x823800d8`, ctor `0x82380130`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82380210` | free | node free | FAITHFUL |
| +0x08 | Load `0x823803b0` | draw handle `dchd_default` (`+0x134`), texture `data/gimmick/shutter/shutter_boss.dds` (`+0x124`) | `texture` | FAITHFUL |
| +0x0c | Unload `0x82380410` | base | - | n/a |
| +0x10 | region slot `0x82380448` | collider + tile cells + the forced-open flag (below) | `BossDoor._apply` + `BossDoorCollider` | FAITHFUL (room scope not modelled) |
| +0x1c | Update `0x823805c8` | states 0, 2, 3, 4 (STAGES.md) + shape `0x82380be0` | `BossDoor.step` | FAITHFUL |
| +0x24 | Draw `0x82380768` | one quad, fc x 64 px (below) | `region_rect` + `flip_v` | FAITHFUL |
| +0x40 | message handler `0x82380bb8` | 0x20a: req_closed `+0x106` = `+0x104` xor byte | `message` | FAITHFUL |
| +0x48 | Init `0x823802c8` | p0 type (< 2), p1 hold (>= 0), snap, room check | `_add_boss_door` | FAITHFUL (the room check of Init is not modelled: movers are not room-scoped) |
| +0x74 | stub | no online slot | - | FAITHFUL |

### Spawn and data (Init `0x823802c8`)
- Position `+0xec / +0xf0`: x as placed; **p0 = 1 (ceiling)**: y = snapCeil(x, y, 64), the door grows down; else y = snapFloor(x, y, 64), it grows up. **p1** (f32) -> hold `+0x100` only when >= 0.
- Room `+0xf4` = the room at (x, y), set only when the room at (x + 16, y +- 64) (the far end) is the same.

### Collision (region slot `0x82380448`)
- **Room object**: once, a collider of kind **0x10000003** (kind 3 solid, flag 0x10000000) with the shape `+0x108` in room `+0xf4`; its shape is rewritten every frame from the extension (`0x82380be0`) and it is enabled only while fc > 0 and active. So the solid edge follows fc x 64 px smoothly.
- **Tile cells**: when n = floor(fc x 64 / 16) changes, the 4 cells from (x, y) stepping +16 (ceiling) or -16 (floor) get type 3 for i < n, else 0 (`0x823c21a8`).
- **Forced open**: while `[0x8291d9c8]+8` bit 7 (0x80) is set, req_closed is forced to 0. Bit 0x80 is the stage flag the stage timer sets when the boss has finished (treasureBox.md "boss chest appear", STAGES.md: `0x825950b0` sets 0x80 and sends 0x215): **after the boss is beaten every boss door opens and stays open.**

### State machine / sounds
- As STAGES.md: closing / closed (3): fc += 2 dt, **SE 0xeb** when it reaches 1; open request -> 2 with **SE 0xf2**; opening (2): fc -= 2 dt; close request -> hold (4): fc -= 2 dt, after p1 s -> 3 with **SE 0xf2**. So **0xf2 (`SE_GM_ROOM_MOVE`) is the door's move sound on both the start of the opening and the start of the closing** (corrected 2026-11-14: STAGES.md said no opening sound).

### Draw (`0x82380768`)
While fc > 0: one quad of `shutter_boss.dds` (16 x 64), **fc x 64 px long from the anchor (down for a ceiling door, up for a floor door)**; texture V from 1 - fc at the anchor to **1 at the free end** for both types: the visible part is the texture's bottom fc fraction, with the texture's bottom row at the free end (a floor door shows the picture upside down, spikes up). Colour white, depth `[0x82921bdc]`, blend word `0x82931b4c` with `|= 0x5c0`; layer 3 (STAGES.md draw table).

### Hit, effects, persistence
Not breakable; no effects. Nothing saved; no online slot (driven by its switch on each console; the forced-open flag is stage state).

### Open (roadmap M4/09)
- The 0x10000000 collider flag meaning; the runtime depth `[0x82921bdc]`.

### Godot fix list (Sonnet; `godot/stage/stage_objects.gd` `BossDoor`): ALL APPLIED 2026-11-14
1. Add the smooth collider: a solid mover box over the drawn extent (fc x 64 px from the anchor, 16 px wide) in the door's room (room check as Init), besides the 16 px tile cells.
2. Draw: show the texture's bottom fc part with its bottom row at the free end: ceiling door = rows (1 - fc) x 64 .. 64 drawn downward from the anchor; floor door = the same rows flipped vertically, drawn upward.
3. SE 0xf2 also when the door starts opening (state 3 -> 2).
4. Forced open: when the stage's boss-finished flag (0x80) is set, every boss door requests open (Godot: hook the boss-finished event that wakes the boss chest).
5. Tests: SE on open and close, flip of a floor door, forced open after the boss, collider follows fc. Render (`tests/tools/boss_door_render.gd`): ceiling and floor door at fc 1 / 0.5 / 0.

### Runtime depth (Opus, 2026-11-16)
`[0x82921bdc]` = **20196.608** (static-init chain `0x827e8268`; larger = nearer). bossDoor is layer 3: **in front of players (15000 + slot), enemies (10000) and enemy shots (24934 stays above)**. **Godot fix (Sonnet)**: draw the door quad above the characters, below enemy bone shots. The collider flag `0x10000000` is still unread (see the roadmap line).

### Open reads (Opus, 2026-11-16)
- **Collider flag `0x10000000`**: the only readers are the segment probe `0x82458530(x0, y0, x1, y1)` (the player's / enemies' collision segment test, mask 0x203) and the mover-collider reaction in `0x82461f50` / `0x824626f0`: in `0x82458530` a collider with flag **0x10000000 is skipped when the probe segment is horizontal (y0 == y1)** (wall sweeps), and **0x20000000** is skipped under the same condition unless the extra argument is 0 or 1; vertical segments (floor / head probes) still see them. So the door's collider is **not returned by horizontal wall probes of the move step**; how a closed boss door still stops walking (the horizontal motion probably uses the shape push `0x82461f50`) is not traced. **Godot: keep the door solid (V's play); no change**. Open: the push path for flagged colliders.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete; INFERRED rows = fix list)
- [x] 2. Spawn and data (type / hold / snap built; room check belongs to step 4)
- [x] 3. State machine (states 2 / 3 / 4, 2 per s, hold p1: built; SE in step 9)
- [x] 4. Collision (tile cells + the smooth solid box built; the collider's room scope is not modelled, equivalent on all shipped doors: [moveFloor.md](moveFloor.md) "Room scope check", 2026-12-04; a door whose far end is in another room gets room 0 = global anyway)
- [x] 5. Interaction (0x20a built; forced open after the boss (flag 0x80) built and tested)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (bottom fc part, floor door flipped; looked at in boss_door_render; layer 3 depth 20196.608 built 2026-11-16: in front of the players, below enemy shots)
- [x] 9. Sounds (0xeb when closed, 0xf2 at the start of the opening and of the closing)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`boss_door_test`, `boss_door_fix_test`, `boss_door_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Room scope: the Init room check (`+0xf4`: room at (x, y) = room at the far end) and the room-scoped collider are not modelled; shipped a `StageHit` mover box (`BossDoorCollider`) over fc x 64 px plus the 16 px tile cells.
    - Collider flag `0x10000000` meaning (Open reads 2026-11-16: skipped by horizontal wall probes `0x82458530`, how a closed door still stops walking is not traced): shipped solid for everything ("keep the door solid, V's play").
    - Runtime depth `[0x82921bdc]` = 20196.608 (read from the static-init chain `0x827e8268`), shipped above characters, below enemy bone shots. No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::BossDoor`** (31 slots; 8 own rows incl. 2 dtors): Initialize (3, `0x00324408`) -> Xenon +0x08 Load; Terminate (4, `0x00327c40`) -> +0x0c Unload; PreUpdate (5, `0x0033a904`, 600 B) -> +0x10 region slot (collider + tile cells + forced-open); PostUpdate (8) -> +0x1c Update; Draw (10) -> +0x24; ReceiveMessage (17, `0x00336568`, 108 B) -> +0x40 (0x20a request); SetParameter (19) -> +0x48 Init. No `UpdateSerial` / `NetReceiveMessage` override = Xenon has no +0x14 / +0x74 (stub, "no online slot").
    - Named helpers match the Xenon helpers: `initSetting` (`0x0031f8d4`), `updateHitRect` (`0x0031f8d8`, 404 B) = shape rewrite `0x82380be0`, `getHitBlockNum(float)` (`0x0031fa78`) = n = floor(fc x 64 / 16) for the tile cells, `changeValue` (`0x0031fa6c`) = req_closed flip. No child / effect classes.
  - [x] c. More the demo can give for this file: `updateHitRect` (`0x0031f8d8`) names the collider shape update: a Ghidra read of it and of `Hit::HitRect` can show whether PS3 even has the 0x10000000 flag word and where the horizontal wall sweep gets the door (the one open item). `PreUpdate` names the forced-open flag read.
  - [x] d. Settled here: nothing new. Left open (with reasons): collider flag `0x10000000` and the push path (a PS3 Ghidra read of `updateHitRect` is the one thing the demo may settle, otherwise Xenon `0x82461f50` / `0x824626f0`; shipped solid door matches play); room scope (Godot movers are not room-scoped, a documented model gap); depth 20196.608 is a CONFIRMED Xenon init-chain value.
