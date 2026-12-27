# enemySwitch (level object): "kill this enemy to open the doors"

Gimmick class `enemySwitch` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8238eec8`, name fn `0x8238eeb8`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_10 (5), 00_11 (4). Hard sets: the same 9 (identical). Survival sets: -.
- All p0 = 1, no parent, children = `bossDoor`s (1..3 each). Each sits exactly on (or within 32 px of) a DLC guardian of its room: 00_10 #67 / #69 DLL_FCmummy, #74 DLL_FCmedusa, #77 DLL_FCfranc, #82 DLL_FCdeath; 00_11 #35 DLL_FuKyokotsu, #41 DLL_FuDokugan (8 px), #47 DLL_FuRyukibi (32 px), #51 DLL_Ryukotsu.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_enemy_switch.gd` (invisible watcher: first look (index % 100) x 0.01 s, once per second, nearest live enemy of the same room, gives up after the 11th try, done -> 0x209 / 0x20a to the `+` children, then removes itself), registered in `stage_objects.gd`, children linked in `_link_children`; test `tests/gimmicks/enemy_switch_test.gd` (real 00_10 / 00_11 links, #74 finds Medusa, synthetic search / give-up / modes). The handle in the first-look delay is the object manager's pool slot (CONFIRMED 2026-12-06, "Reads of 2026-12-06"), which depends on the session's allocation history; Godot uses the set.dat object index (same 0..0.99 s range, a noted ~99% gap); online guests get `done` through the gimmick var resync (`net_vars_applied`) (fix list 4: the exe relay is built since 2026-12-03). No render (invisible). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4).

**Routines** (vtable `0x821e6118`, alloc 0x108, create `0x8238eec8` -> ctor `0x8238ef20` on the gimmick base `0x823722d8`): +0x00 dtor `0x8238f018`; +0x08 Load `0x8238f098` (just vt+0x60: no graphics); +0x0c `0x82392698` (shared); **+0x10 watch step `0x8238f0a8`** (dt in f1); +0x1c Update `0x8238f288`; +0x28 base `0x825bd770`; +0x48 set.dat Init `0x8238f070` (listing); **+0x74 online receive `0x8238f398`**; send-to-children `0x8238f3c0`; no draw, no region, no message handler (base), no hit reaction.

**Ctor**: state `+0xe4` = 0, mode `+0xe8` = 0, target found `+0xf4` = 0, tries `+0xfc` = 0, target handle `+0x100` = 0, done `+0x104` = 0, sent online `+0x105` = 0; **first-look delay `+0xf8` = ((handle & 0xffff) % 100) x 0.01 s** (clamped to [0, 1]): objects look at different frames.

**Init `0x8238f070`**: point `+0xec / +0xf0` = (x, y) (ints); **p0 = mode** `+0xe8` (only when < 3): what it sends to its children when done (below).

**Watch step (`0x8238f0a8`, vt+0x10, every frame until done)**:
- While no target is fixed (`+0xf4` == 0): delay -= dt; at <= 0: delay += 1.0, tries += 1, **target = the nearest live enemy in the same cell room as (x, y)** (`0x8224d840(point, 1)`: walks the enemy list `[0x8291d8f4]+0x14` and every zone's spawned enemies `+0x29c`, skips enemies that are dying (`+0x1d2`) or inactive (`+0x15` == 0), no distance limit; 0 when the enemy manager is off). Found -> `+0x100` = handle, `+0xf4` = 1; **not found by the 11th try (about 10.x s after load) -> `+0xf4` = 1 with no target**.
- Target fixed: **online (mode F `0x8243f6d0`) only the host checks** (`0x82441b00` && `0x82441f48`, as HARD_MODE.md's host rule); offline always. The target handle is dropped when it no longer resolves, or the enemy is dying (`+0x1d2`) or `+0x17` is set; **no target -> done `+0x104` = 1** (so a switch that found no enemy opens its doors at once).
- Done: object flag `+0xc` bit 0 cleared (the step stops).

**Update `0x8238f288`**: state 0: once the stage has started (vt+0x50 == 0, the gimmick base "stage not started" flag: gearobj.md "Stage start flag", 2026-12-05) -> 1, flag `+0xc` |= 1 (watch step on). State 1: when done: **send to every child** (`0x8238f3c0`): **mode 0 -> 0x209; mode 1 -> 0x20a byte 1; mode 2 -> 0x20a byte 0**; then, online and not yet sent: `+0x105` = 1 and relay a 0x209 to the other consoles (`0x82377978(obj, msg, 1)`) -> 2. State 2: `+0x16` = 1, `+0xe` = 0 (the gimmick base's dead flags, as setItem / Rock).
- All placements are mode 1: **0x20a byte 1 = open request for each child bossDoor** (STAGES.md "bossDoor": req_closed = `+0x104` xor byte); no byte 0 ever follows, so the doors stay open.

**Online receive (`0x8238f398`, vt+0x74)**: packet kind 1 while not done -> `+0x105` = 1, done = 1: the guest consoles open their doors when the host's relay arrives (they do not send it back).

**Collision / hit / draw / effects / sounds**: none (no region, no room object, no draw slot, no SE). **Not breakable** (nothing to hit).

**Save / persistence**: nothing saved: after a restart the switch looks for its enemy again (the guardian respawns with the stage set).

### Open (roadmap M4/09)
- None in the class.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_enemy_switch.gd`, invisible)
1. `StageObjects`: `enemySwitch` -> point (x, y), mode p0; children = its `+` bossDoors.
2. Target search: first look after ((index or handle) % 100) x 0.01 s, then once per second: the nearest live enemy in the same room (`StageRooms` cell room) incl. zone-spawned ones; give up after 11 tries (no target).
3. Each frame: target gone / dying -> done; done -> mode 0: `message()` toggle, mode 1: `message(true)`, mode 2: `message(false)` to every child; then free itself.
4. Online later (COOP): host decides, relays once; guests mark done on the relay.
5. Tests: 00_10 #74 opens doors 75 / 76 when Medusa (DLL_FCmedusa) dies; no enemy in the room -> doors open about 10 s after the stage start (state 0 waits for vt+0x50); a dying enemy counts as dead. No render (invisible); a debug draw of the target link is enough.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; decompile + listing `0x8238ef20`, `0x8238eec8`, `0x82377770`, `0x825beae8`, `0x825be978`, release block `0x825be530..0x825be588`)
- **First-look handle** (CONFIRMED): the factory `0x82377770` calls the class create fn with (gimmick manager, **`0x825beae8([0x8291d9f0])`**, gimmick count); the create fn passes it to the ctor as r5, and the ctor uses `(r5 & 0xffff) % 100 x 0.01` (`divwu` / `mulli 0x64`, `0x821c8af0` = 0.01), takes the fraction and clamps it to [0, 1]. `0x825beae8` pops the head of the **object manager's handle free list** (`+0xb8`) and returns its word 0. The pool (`0x825be978`) has **4096 entries of 16 bytes** at `+0xac`, entry word 0 = handle, initially = the slot index; the free list holds slots **1 .. 4095 in order** (slot 0 never handed out = the null handle). Release (`0x825be530..`) writes handle = ((old & 0xffff0000) + 0x10000) | slot (generation in the high half) and **appends the slot at the tail** (`+0xbc`): a FIFO. So the low 16 bits are the **pool slot**, and which slot a gimmick gets depends on every object (players, effects, enemies, menus) created and freed since boot: not reproducible from the stage data. The same handle feeds every per-object `(handle & 0xffff)` term (e.g. the ceiling / Rock depth step x 0.001).
- Godot keeps the set.dat object index as the slot stand-in (same 0.00 .. 0.99 s range for the first look; after that every look is 1 s apart as in the exe). Player-visible only as up to 1 s earlier / later opening of a switch whose room has no enemy. Simulating the pool would mean tracking every object allocation since boot: not worth it (CLAUDE.md rule 1, ~99%).
- Rule 9: not an enemy-owned object (invisible watcher, no hit / hurt box).

### Godot fix list 2 (BUILT 2026-12-06, godot 0d9aa9d; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_enemy_switch.gd`)
6. Comment only: header line 4 "handle = the set.dat object index here, INFERRED" -> "exe handle low 16 bits = the object pool slot (FIFO free list, session-dependent, enemySwitch.md 'Reads of 2026-12-06'); the set.dat index stands in (same range)".

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 0 waits for the hook; the first-look delay and the 11 tries count from the stage start) (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (RE done: none; nothing to build)
- [x] 5. Interaction (first-look handle read 2026-12-06: pool slot, set.dat index stand-in kept; fix 6 comment only) (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: nothing to hit; not breakable; nothing to build)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (RE done: invisible)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (online: the host relays `done` once, guests' `net_recv` sets done = packet kind 1; built 2026-12-03, `gimmick_relay_test`; layout INFERRED, M5/30; the generic var resync still backs it up)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: test green; invisible object, no render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Online packet layout (INFERRED, M5/30): shipped the host relays `done` once (kind 1), guests' `net_recv` sets done = packet kind 1 (built 2026-12-03, `gimmick_relay_test`); the generic var resync still backs it up (`net_vars_applied`). Receiver `0x8238f398` is not decoded for the payload layout.
    - (Not INFERRED, a noted ~99% gap: the first-look delay uses the set.dat object index as the handle stand-in, the exe uses the object-pool slot, CONFIRMED 2026-12-06. No `INFERRED` items.)
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::EnemySwitch`**. Own overrides: Initialize 3, Terminate 4, PreUpdate 5, PostUpdate 8, SetParameter 19 (28 B = p0 mode), NetReceiveMessage 30. Slot map (PS3 slot N = Xenon slot N - 1, dtor shift as in PushBox.md): Initialize 3 = +0x08 Load, Terminate 4 = +0x0c Unload, PreUpdate 5 = +0x10, UpdateSerial 6 = +0x14, PostUpdate 8 = +0x1c Update, Draw 10 = +0x24, ReceiveMessage 17 = +0x40, SetParameter 19 = +0x48 Init, NetReceiveMessage 30 = +0x74. That is Xenon +0x08 Load, +0x0c, **+0x10 watch step = PreUpdate**, +0x1c Update, +0x48 Init, **+0x74 online receive = NetReceiveMessage**. No Draw / ReceiveMessage / UpdateSerial override = this doc's "no draw, no region, no message handler (base), no hit reaction".
    - Helpers match: `notifyChild()` (1172 B) = send-to-children `0x8238f3c0` (0x209 / 0x20a by mode); `notifyNetworkSync()` (148 B) = the once-only relay (`+0x105`); the ctor (380 B) holds the first-look delay. No child or effect class.
  - [x] c. More the demo can give for this file: names the two packet routines: `notifyNetworkSync` (`0x00345004`) + `NetReceiveMessage` (PS3 vtable slot 30) are the PS3 sender / receiver of the kind-1 packet; a Ghidra read gives the field order with names (cross-check only).
  - [x] d. Settled here: the packet layout stays INFERRED: the demo can name the routines but the layout must come from the Xenon sender / receiver (`0x8238f398` and its send site), the same method that settled PushBox `0x216` (16-byte payload via `0x82377978`); a small Opus read, not demo-dependent. Everything else here is CONFIRMED from Xenon.

Read against the original side by side 2026-12-27 (M8/06): watch step `0x8238f0a8`, update `0x8238f288` in raw code: same as ours.
