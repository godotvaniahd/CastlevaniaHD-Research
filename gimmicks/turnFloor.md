# turnFloor (level object): flipping wooden plank

Gimmick class `turnFloor` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823aadd8`, name fn `0x823aadc8`. **RE pass 1 (Opus, 2026-11-13): whole class read**; nothing built yet (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_01 (8), 00_05 (13).
- Hard sets: 00_01 (8), 00_05 (13).
- Survival sets: -.
- Totals: 21 normal / 21 Hard / 0 Survival.
- p0 (f32 delay): 00_01 Normal **0.2**, Hard **0.1**; 00_05 0.2 in both. All mode 0, no parent / children.

## Godot
Built 2026-11-13 (Sonnet, fix list pass 1): `godot/gimmicks/gimmick_turn_floor.gd` (a `StageMover`, one-way 32 x 8 rect, registered as `turnFloor`), woody0 drawn from the OPD, SE 0xf6. Rule 9: not breakable. Test `tests/gimmicks/turn_floor_test.gd`, render `tests/tools/turn_floor_render.gd`. Only players trigger it: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL.

## RE pass 1 (Opus, 2026-11-13)
All CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged. Units px / s.

**Routines** (vtable `0x821e77a8`, alloc 0x120, ctor = gimmick base `0x823722d8` + fields): +0x00 dtor `0x823aae98` (-> `0x823aaef0`); +0x08 Load `0x823aafa0` (-> base loader `0x82372ae8` with `data/gimmick/yuka0/p_yuka0.opd`); +0x0c `0x82392698` (shared); +0x10 region slot `0x823aafb0`; +0x1c Update `0x823ab2a0`; +0x24 Draw `0x823ab400`; +0x28 `0x825bd770` (base); +0x40 message handler `0x823ab500`; +0x48 set.dat init `0x823aaf48` (no .pdata entry: listing); the rest base `0x82372xxx` or the stub `0x825f4170` (no hit reaction +0x30, no online slot +0x74).

**Ctor fields**: state `+0xe4` = 0, clock `+0xe8` = 0, turning `+0xf8` = 0, anim done `+0xf9` = 0, `+0xfa` = 0, **floor on `+0xfb` = 1**, box handle `+0xfc` = -1, contact queue `+0x100` (a deque of u32, `0x8237f898`; count at `+0x11c`).

**Init `0x823aaf48`**: point `+0xec / +0xf0` = (x, y) (no snap); **delay `+0xf4` = p0 (f32) when > 0, else 0.15** (`0x821c448c`).

**Collision (region slot `0x823aafb0`, while vt+0x54)**: once, a room object of **kind 1** (`0x82372cf8` -> `0x823c40f8(rect, 1, room, handle)`; room = the cell room at (x, y), `0x823c3150`): kind 1 = the tile bit "floor" only = a **one-way platform** stood on from above (room-object kinds use the tile bits, honeb.md "Pillar column": 3 = solid, moveFloor 0x20000001 one-way). Every frame the rect is rewritten (`0x823c4220`): **(x - 16, y) .. (x + 16, y + 8)** (`0x821f89f0` = 16, `0x821f8980` = 8; the top edge is the object y) and switched on / off (`0x823c3360`): **on while the object is active (vt+0x4c) and `+0xfb` = 1**.

**Contact (message handler `0x823ab500`)**: message **0x204** (the room-object contact message; honeb.md: "something stands on it") pushes its word `+8` into the queue `+0x100`; other messages -> base `0x82372518`. Only the queue count is used. The queue is emptied at the end of every Update (`0x8238afb8`), so "count > 0" = **something stood on the plank since the last update**. Who sends 0x204: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL (no enemy sends it); the Godot build (a player standing on it) matches.

**Update `0x823ab2a0`**:
- **State 0**: base load step `0x82372c10`; once loaded (`+0x4c` == 0): part 0 `+0xa4` = 0, **layer 3**, **depth `0x829237e4`** (static init `0x827f7828`: 65.536 + 5000 = **5065.536**, behind enemies (10000) and players (15000)); Init slot vt+0x60; -> state 1.
- **State 1 (idle)**: queue count > 0 (stood on) and delay > 0 -> clock = 0, **state 2**.
- **State 2 (delay)**: clock += dt; when clock >= delay: clock = 0, **turning `+0xf8` = 1, floor off `+0xfb` = 0, state 3, SE 0xf6 `SE_GM_KAITEN_YUKA`** at (x, y). Stepping off during the delay does not cancel it.
- **State 3 (turning)**: waits for `+0xf9` (the turn anim finished, set by the draw); then clock = 0, `+0xf8` = 0, **floor on**, -> state 1. A player still standing there re-arms it on the next contact.
- Every update ends with: queue cleared; `+0xfa` = (dt > 0) (the draw advances the anim only on a non-paused frame).

**Draw `0x823ab400`** (active, loaded): part 0 (`p_yuka0`):
- not turning: **frame 0** (32 x 16, origin (-16, 0): the plank top at the object y) drawn at (x, y) (`0x823d2648(part, frame 0, x, y)`), no flip;
- turning: **anim 0 "woody0"** played (`0x823d31c8(part, 0)`; frames 0, 8, 7, 6, 5, 9, 4, 3, 2, 1, 0, 8, 0, 1 for 4 x 9 + 3 + 2 + 3 + 3 + 3 = **50 ticks = 0.833 s** at 60 ticks/s); when the call reports the anim is no longer playing (on a frame with dt > 0) -> `+0xf9` = 1. So **the floor is gone for the whole 0.833 s turn**. Anim 1 "woody1" (the mirrored turn) and the other frames (wood, r0..r3, break) are not used by this class.

**Hit and break (rule 9)**: **not breakable**: no hit region at all (the kind-1 room object is terrain, not a target), vt+0x30 is the stub, no HP; attacks pass through.

**Effects**: none (no effect call in `0x823aadd8 .. 0x823ab558`). **Sounds**: SE 0xf6 once at the start of each turn.

**Save / persistence**: nothing saved; state restarts with the room's object set. No online slot (vt+0x74 stub) and no net send: every console flips its own planks from its own contacts (a remote player standing on a plank flips it on the console where the contact message arrives; whether the room-object contact covers remote players' copies was not read).

**Normal vs Hard**: only the p0 delay (00_01: 0.2 -> 0.1 s); no Hard code in the class (HARD_MODE.md RE 3).

### Godot fix list (pass 1; Sonnet, new `godot/gimmicks/gimmick_turn_floor.gd`)
1. `StageObjects`: `turnFloor` -> plank at (x, y), delay = p0 if > 0 else 0.15.
2. Collision: a one-way `StageHit.movers` proxy (like moveFloor's 0x20000001) rect (x - 16, y) .. (x + 16, y + 8), enabled only while not turning.
3. States idle -> delay (started by a player standing on the plank; leaving does not cancel) -> turning (floor off, SE 0xf6, anim "woody0" 50 ticks) -> idle (floor on). Re-arm on the next contact.
4. Draw p_yuka0 frame 0 at (x, y) when idle, the woody0 anim while turning; z in the gimmick band behind enemies and players (depth 5065.536, layer 3).
5. No hit box (rule 9: not breakable), no effects.
6. Tests: Normal 00_01 delay 0.2 vs Hard 0.1; a player standing on it falls through after delay + 0 (floor off at the turn start) and the floor returns after 0.833 s; one-way (jump up through it); no damage. Render: idle, every turn frame, idle again.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (RE done, built): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (RE done, built): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (RE done, built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (RE done, built): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (RE done, built; 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL; remote player copies = the shared M5 item): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: not breakable, built): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none, built): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (RE done, built): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (RE done, built): every SE with its trigger
- [x] 10. Save / persistence (RE done: none, no online sync; built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (RE done: this doc + FACTS line; built): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (built): a render of every state, a test per rule, effects free themselves when the object is removed
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No INFERRED / INFERRED value in this doc (only checklist wording). Shipped, all CONFIRMED: delay p0 (f32) when > 0 else 0.15 s, one-way 32 x 8 platform (room-object kind 1), depth 5065.536 in layer 3, SE 0xf6, woody0 OPD, only players trigger via 0x204 contact messages; Hard sets use p0 0.1.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 `Gimic::TurnFloor` overrides: ~dtor pair, Initialize (3 = Xenon +0x08 load), Terminate, PreUpdate (5 = region slot +0x10, the room-object rect), PostUpdate (8 = Update `0x823ab2a0`, states 0..), Draw (10 = `0x823ab400`), ReceiveMessage (17 = `0x823ab500`, 0x204 contact), SetParameter (19 = init, delay p0). Extra methods `clearFootQue()` = the contact queue `+0x100` emptied at the end of every Update, `isRidePlayer() const` = "queue count > 0" (stood on since last update), `initOpdSetting` = state 0 OPD / depth. No NetReceiveMessage override = no online slot, matching the Xenon class. Godot `gimmick_turn_floor.gd` (`StageMover`, delay, flip states, SE) covers each.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - none: the class is small and fully read on Xenon; the PS3 names `clearFootQue` / `isRidePlayer` only label the contact queue and its read (INFERRED names). No shader or extra data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - no INFERRED value open; nothing to settle.

Read against the original side by side 2026-12-27 (M8/06): region slot `0x823aafb0`, update `0x823ab2a0`, draw `0x823ab400`, message `0x823ab500` in raw code: same as ours; draw depth now 5065.536 on layer 3.
