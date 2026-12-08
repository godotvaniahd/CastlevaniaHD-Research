# PushBox (level object): pushable crate

Gimmick class `PushBox` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a1a70`, name fn `0x823a1a60`. **RE complete (Opus, 2026-11-13; player 0x204 sender read 2026-11-15)**; built 2026-11-14 (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_01 (6). Hard sets: 00_01 (6, identical). Survival sets: -.
- Objects (68, 70 and 78 are set.dat mode 1 = co-op only; solo has 72 / 74 / 76) 68 (3900, 991), 70 (1300, 1967), 72 (1720, 799), 74 (3050, 1775), 76 (592, 1583), 78 (1904, 2351); no params, no links.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_push_box.gd` (solid `StageMover` 32 x 32, floor / wall probes, 500 px/s^2 fall, pushers 20 + 8 per extra net pusher, carry, crate-on-crate lock, draw p_box00 at (x, y + 1)), registered in `stage_objects.gd`; `Player.walk_dir` added for the push sender; test `tests/gimmicks/push_box_test.gd`, render `tests/tools/push_box_render.gd`. **Found while building:** set.dat modes: objects 68 / 70 / 78 are mode 1 = **co-op only** (a solo stage has 3 crates: 72 / 74 / 76). **Stand-on contact 0x204 (all senders known, checked 2026-12-06):** (riders = players standing on top: FAITHFUL, 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL), the push sender mapped to walk_dir + facing + front-edge probe (exe: DLL state 2 / 3 / 0x15, posture < 2), probes see terrain + the other crates, snap y = y + 2 + probe offset, the online relay 0x216 (M5). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` / `vmx128.mjs` listings (exe 0.0.2.4) unless tagged. Units px / s, y down; (x, y) = bottom centre of the box.

**Routines** (vtable `0x821e71f0`, alloc 0x18c, create `0x823a1a70` -> ctor `0x823a1ac8` on the gimmick base `0x823722d8`): +0x00 dtor `0x823a1bd8`; +0x08 Load `0x823a1d00` (base OPD loader, `data/gimmick/box00/p_box00.opd`); +0x0c `0x823a1d10`; +0x10 region slot `0x823a1d58`; **+0x14 physics step `0x823a1e38`** (dt); +0x1c Update `0x823a28b8`; +0x24 Draw `0x823a29c0`; +0x40 message handler `0x823a2a80`; +0x48 set.dat Init `0x823a1cc8` (listing); **+0x74 online receive `0x823a2290`**. Helpers: move `0x823a22e0`, carry `0x823a2cd0`, rect update `0x823a2e28`, stand-on contact `0x823a2f50`, pusher add `0x823a3200`.

**Ctor fields**: state `+0xe4` = 0, velocity `+0xf0 / +0xf4` = 0, room object `+0x100` = -1; three contact lists (deques): **pushers `+0x104`** (count `+0x120`, entries {handle, direction}), **boxes on top `+0x124`** (count `+0x140`), **riders `+0x144`** (count `+0x160`); floor-cell info left / right `+0x164` / `+0x168`; online: received state `+0x16c..+0x178`, last sent integer position `+0x17c / +0x180` = -1, velocity accumulators `+0x184 / +0x188` = 0. All three lists are emptied at the end of every physics step.

**Init `0x823a1cc8`**: position `+0xf8 / +0xfc` = (x, y) (floats, no snap).

**Collision (region slot `0x823a1d58` + `0x823a2e28`)**: once a room object of **kind 3 (solid)** (`0x82372cf8(obj, rect, 3, room at (x, y))`); every update the rect is **(x - 16, y - 32) .. (x + 16, y)** = the 32 x 32 crate (matches the OPD box (-16, -32, 32, 32)), switched on while vt+0x4c. During its own move step the rect is first shrunk to (x - 1, y - 33) .. (x + 1, y - 32) and restored after the move (the crate does not collide with itself). It blocks players and enemies like a wall and can be stood on.

**Messages (`0x823a2a80`)**:
- **0x204** (room-object contact, "something touches / stands on me"): sender with object flag bit 1 (players, `+8`) -> **riders** list; sender with flag bit 0 (objects) and the **same class-name hash `+0x88`** (FNV-1a of "PushBox", STAGES.md factory) -> **boxes-on-top** list; others ignored.
- **0x209** (the push: sent every frame by the player's move step `0x82457b80` -> `0x82458d18` when the player's DLL posture vt+0x28c < 2 and state vt+0x3c0 is 2, 3 or 0x15: floor probe `0x823c2d80` at (front edge of the body rect + 3 px in the facing direction (rect x2 `+0x988` facing right, x1 `+0x980` facing left), floor(feet y (pos + rect y2 `+0x98c`)) - 8); when the cell found belongs to a room object of a "PushBox" owner, message 0x209 {player handle, room-object id} to it) from a player (flag bit 1) not yet in the pushers list, whose **DLL state vt+0x3c0 is 2, 3 or 0x15** (the walk group, COMBAT.md "moving") -> pusher {handle, **direction = DLL vt+0x288** (facing; 0 = +x, CHARACTER_PHYSICS.md)}.
- others -> base `0x82372518`.

**Move (`0x823a22e0`, from the physics step)**:
1. Floor probes `0x823c2d80` at (x -+ 15, y + 2) (`0x821f8a70` = 15, `0x821d8f38` = 2). **No floor under either side: falling**: vx = 0, **vy = min(vy + 500 dt, 500)** (`0x821cbb08`), floor info cleared; no pushing while airborne.
   Floor found: the nearer surface (smaller offset) is taken; when |offset| < 15 (`0x821c4528`) y snaps onto it and the floor-cell info is kept; vy = 0.
2. **Pushing** (only on the floor and when no PushBox stands on it (`+0x140` == 0)): n = pushers with direction 0 minus pushers with direction != 0; **n != 0 -> vx = sign(n) x (20 + 8 (|n| - 1))** (`0x820f8cdc` = 20, `0x821c0328` = 8): **20 px/s for one pusher, +8 px/s per extra net pusher**; n == 0 (or no pushers) -> vx = 0.
3. Wall probe ahead (`0x823c2468` left / `0x823c2720` right) at (x -+ 16 + vx dt, y - 16): blocked -> no x move, vx = 0; else x += vx dt. Then y += vy dt.
4. **Carry (`0x823a2cd0`, when no box is on top)**: message **0x205** with the move (vx dt, vy dt) to every rider and every pusher (they move with the crate).

**Stand-on contact (`0x823a2f50`, Update state 2)**: when the floor cell under the left or right probe belongs to a room object whose owner has flag bit 0 and the class hash of "PushBox", the crate sends that owner **0x204** {own handle, room-object id, point (x - 15, y), word 1}: a crate standing on another crate registers in the lower crate's boxes-on-top list, so **a crate with a crate on it cannot be pushed** and does not carry its riders.

**Update `0x823a28b8`**: state 0: base load step; loaded: part 0 **layer 3**, **depth handle x 0.001 + 20131.072** (`0x829230c4` = 65.536 x 2 + 20000, initialiser `0x827f39c0`), Init slot vt+0x60 -> 1. State 1: when vt+0x50 clears -> 2 and flag `+0xc` |= 2 (physics step on). State 2: stand-on contact every frame.

**Online (physics step + `0x823a2290`)**: offline the crate simply moves. Online (mode F `0x8243f6d0`) every console runs the move, then: **the host** (`0x82441b00` && `0x82441f48`) accumulates the velocity and, whenever its integer position changed, relays message **0x216** {position, accumulated velocity} (`0x82377978(obj, msg, 1)`) and resets the accumulators; **guests** overwrite velocity and position with the last received values (`+0x16c..+0x178`, written by vt+0x74 on packet kind 0xe) and re-probe the floor at (x -+ 15, y + 2) for the floor-cell info.

**Draw `0x823a29c0`** (while vt+0x4c and vt+0x54): part 0 `+0xa4` = 0, `0x823d2648(part, frame 0, x, y + 1, 0, -1, 0)`: `p_box00` frame 0 (32 x 32, origin (-16, -32)), one frame, no anim; layer 3 at depth ~20131 (in front of players). No flip.

**Hit and break (rule 9)**: **not breakable**: no hit region, no HP, hit-reaction slot +0x30 is the stub; attacks pass through it.

**Effects / sounds**: none (no effect or SE call in the class).

**Save / persistence**: nothing saved: the crates return to their set.dat points when the stage restarts.

### Open (roadmap M4/09)
- (Read 2026-11-15) The player 0x204 sender is the move step `0x82457b80`: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing players, weight 1, FAITHFUL.
- **Stand-on senders closed (Opus batch 2, 2026-12-06)**: the exe has exactly three 0x204 senders (STAGES.md): the player move step (one per standing player per frame, to the one room object under the feet), the Bone Pillar aux (to the foreign room object under skull 0) and the PushBox itself (`0x823a2f50`, only to an owner with the PushBox class hash). The handler files a sender with object flag bit 1 (a player) as a **rider** and a flag-bit-0 sender with the PushBox hash `+0x88` as a **box on top**; anything else (a Bone Pillar, which never stands on a crate in the placed stages anyway) is ignored. So riders = standing players, boxes on top = crates resting on it: what Godot builds (`gimmick_push_box.gd`). The player update gate `+0x911` is a set-up flag, not a local-control flag (footBreakFloor.md "Reads of 2026-12-06"); whether a remote player's copy also sends 0x204 on each console belongs to M5/34 (Godot: the host relays the crate, 0x216). No Godot fix. Rule 9: not an enemy-owned object (a pushable solid, no hurt box).

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_push_box.gd`, a solid `StageMover`)
1. `StageObjects`: `PushBox` -> position (x, y) = bottom centre; solid 32 x 32 rect (x - 16, y - 32) .. (x + 16, y) for players and enemies.
2. Pushers: each frame a player in walk state 2 / 3 / 0x15 with posture < 2 whose point (front edge + 3 px, feet - 8) lies in the crate pushes it in its facing direction (`0x82458d18`); n = right-facing minus left-facing pushers, vx = sign(n) x (20 + 8 (|n| - 1)).
3. Move: floor probes at x -+ 15, fall 500 px/s^2 capped 500 px/s, snap within 15 px, wall probe at x -+ 16 + vx dt, y - 16; carry riders and pushers by the move.
4. Crate on crate: a crate standing on another crate blocks pushing (and carrying) of the lower one.
5. Draw `p_box00` frame 0 at (x, y + 1), layer 3 band at ~20131 (in front of players).
6. Tests: one / two pushers (20 / 28 px/s), opposite pushers cancel, falls off a ledge at 500 px/s^2 (cap 500), stops at a wall, rider carried, stacked crates, not breakable. Render: on the floor, falling, two stacked.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: no physics step (fall, push, carry, relay) and no stand-on contact before the stage start) (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (stand-on 0x204 senders closed 2026-12-06, no fix; remote copies M5/34) (host relay 0x216 built 2026-12-03; built 2026-11-14 otherwise, see Godot note / Open): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (host relay 0x216 built 2026-12-03: the host relays its integer position on every change, guests follow and re-probe the floor, `gimmick_relay_test`; the packet's accumulated velocity is not sent, layout INFERRED, M5/30)
- [x] 11. Docs (this doc + FACTS line; open item on the roadmap)
- [~] 12. Render + test (open: gimmick_relay_test PushBox FAIL, see roadmap M4/09) (built 2026-11-14: test green, render looked at; not seen in play)
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
