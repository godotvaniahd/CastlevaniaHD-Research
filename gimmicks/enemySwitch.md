# enemySwitch (level object): "kill this enemy to open the doors"

Gimmick class `enemySwitch` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8238eec8`, name fn `0x8238eeb8`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_10 (5), 00_11 (4). Hard sets: the same 9 (identical). Survival sets: -.
- All p0 = 1, no parent, children = `bossDoor`s (1..3 each). Each sits exactly on (or within 32 px of) a DLC guardian of its room: 00_10 #67 / #69 DLL_FCmummy, #74 DLL_FCmedusa, #77 DLL_FCfranc, #82 DLL_FCdeath; 00_11 #35 DLL_FuKyokotsu, #41 DLL_FuDokugan (8 px), #47 DLL_FuRyukibi (32 px), #51 DLL_Ryukotsu.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_enemy_switch.gd` (invisible watcher: first look (index % 100) x 0.01 s, once per second, nearest live enemy of the same room, gives up after the 11th try, done -> 0x209 / 0x20a to the `+` children, then removes itself), registered in `stage_objects.gd`, children linked in `_link_children`; test `tests/gimmicks/enemy_switch_test.gd` (real 00_10 / 00_11 links, #74 finds Medusa, synthetic search / give-up / modes). INFERRED: the handle in the first-look delay is the set.dat object index; online guests get `done` through the gimmick var resync (`net_vars_applied`) (fix list 4: the exe relay is built since 2026-12-03). No render (invisible). Not seen in play.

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
5. Tests: 00_10 #74 opens doors 75 / 76 when Medusa (DLL_FCmedusa) dies; no enemy in the room -> doors open about 10 s after load; a dying enemy counts as dead. No render (invisible); a debug draw of the target link is enough.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (RE done: none; nothing to build)
- [~] 5. Interaction (open: first-look handle, see roadmap M4/09) (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: nothing to hit; not breakable; nothing to build)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (RE done: invisible)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (online: the host relays `done` once, guests' `net_recv` sets done = packet kind 1; built 2026-12-03, `gimmick_relay_test`; layout INFERRED, M5/30; the generic var resync still backs it up)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: test green; invisible object, no render)
