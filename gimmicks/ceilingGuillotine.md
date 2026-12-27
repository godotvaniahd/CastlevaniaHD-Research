# ceilingGuillotine (level object): falling cleaver on a rope (and the shared ceiling base class)

Gimmick class `ceilingGuillotine` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8239e368`, name fn `0x8239e358`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). This doc also holds the **ceiling base class** shared with [ceilingEgypt](ceilingEgypt.md) and [ceilingPocky](ceilingPocky.md). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_04 (6). Hard sets: 00_04 (6). Survival sets: -.
- All six: p0 = 1 (timer mode), p1 = f32 wait in s, no parent / children. Objects 85..88 at y 2768 (x 2560 / 2752 / 2944 / 3136), 89 / 90 at y 3040 (x 1648 / 1552).
- p1 Normal 0.6 / 0.4 / 0.5 / 0.3 / 0.6 / 0.8 (set.json read by the build test 2026-11-14; the earlier text said 0.7); **Hard 0.3 / 0.2 / 0.1 / 0.2 / 0.3 / 0.4** (objects 85..90; HARD_MODE.md RE 3 / H7: only p1 differs, no Hard code in the class).

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_ceiling.gd` (base) + `gimmick_ceiling_guillotine.gd`, registered in `stage_objects.gd` (footSwitch child link for the message mode); test `tests/gimmicks/ceiling_test.gd` (00_04 Normal / Hard waits, cycle timing, boxes, SE, dust, messages), render `tests/tools/ceiling_render.gd`. snapCeil / snapFloor with limit 0 = no search limit (read from `0x82377208` / `0x82377178`); the surface is the exe snap helpers' (CONFIRMED 2026-12-06, ceilingGuillotine.md "Reads of 2026-12-06"), and Godot uses them (`snap_ceil` / `snap_floor`, fix 7 built 2026-12-06, godot 12e1ca1). Not seen in play.

## Ceiling base class (shared by ceilingEgypt / ceilingGuillotine / ceilingPocky)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` / `vmx128.mjs` listings (exe 0.0.2.4) unless tagged. Units px / s; y grows downwards.

**Routines.** Base ctor `0x8239cde8` (vtable `0x821e6b80`, abstract: never created alone), shared slots in every subclass vtable: +0x0c Unload `0x8239f1b8` (vt+0xa4 + base `0x823729f0`); +0x10 region slot `0x8239d138`; +0x1c Update `0x8239d2b8` (subclasses: `0x8239d8b0` = `b 0x8239d2b8`); +0x40 message handler `0x8239d640`; +0x48 set.dat Init `0x8239cf58` (subclasses: `0x8239d830` = `b 0x8239cf58`); +0xa8 bounce factor `0x8239d690` = **0.5**; +0xb0 region flags `0x8239d6a0` = **0x30081** (ceilingGuillotine overrides); +0xb4 power `0x82464fe0` = **10**; +0xb8 re-hit `0x8239d6b0` = **0.5 s**; +0xac top offset (base `0x825f4168` = 0); +0x74 online slot = stub (none); +0x30 hit reaction = stub. Subclass hooks: +0x78 armed, +0x7c fall start, +0x80 first landing, +0x84 second landing, +0x88 rise start, +0x8c rise end, +0x90 re-armed, +0x94 load step, +0x98 loaded?, +0x9c after load, +0xa0 pose (region box), +0xa4 unload.

**Ctor fields** (`0x8239cde8`): state `+0xe4` = 0, clock `+0xe8` = 0, mode `+0xec` = 0, wait `+0xf0` = 0, rect `+0xf8..+0x104` = 0, speed `+0x114`, drop `+0x118` = 0, region on `+0x128` = 0, trigger `+0x144` = 0, `+0x145` = 0 (never set to 1 anywhere: the message gate below is always open), shape `+0x12c` (one box: min `+0x134`, max `+0x13c`); **depth `+0x110` = handle (u16 `+6`) x 0.001 + 20393.216** (`0x82922b88` = `0x82922b84` = 65.536 x 6 + 20000, initialisers `0x827f08e0..0x827f0bdc`).

**Init `0x8239cf58`** (set.dat words p0..p4):
- x `+0x108` = x; **top `+0x10c` = y + vt+0xac()** (Egypt 32, Guillotine 40, Pocky 0).
- **ceiling `+0x120` = snapCeil(x, y, 0) - 1**, **floor `+0x124` = snapFloor(x, y + 16, 0)** (`0x82377208` / `0x82377178`), **max drop `+0x11c` = floor - top**.
- **p0 = mode** (`+0xec`, only when < 3): **0 = message**, **1 = timer: p1 (f32) = wait `+0xf0` in s**, **2 = zone: p1..p4 (ints) = rect (p1, p2)..(p3, p4) in world px** (`+0xf8..+0x104`).

**Messages (`0x8239d640`)**: **0x209** -> trigger `+0x144` = 1; **0x20a with byte != 0** -> trigger = 1 (byte 0 ignored); others -> base `0x82372518`. Accepted in every state (the trigger is cleared only at the end of the rise, so a message during the fall / floor / rise states is lost, one during the 1 s top wait (state 7) fires right after re-arming).

**Update `0x8239d2b8`** (state `+0xe4`, clock `+0xe8`, dt = f1):
- **0**: vt+0x94 (load step); when vt+0x98 (loaded): vt+0x9c, Init slot vt+0x60 -> 1.
- **1**: while vt+0x50 is set it waits; then vt+0xa0 (pose), **region on** (`+0x128` = 1, from now on always registered), vt+0x78 (armed), clock 0 -> 2.
- **2 (armed, at the top)**: mode 1: clock += dt, **clock >= p1 -> trigger**; mode 2: **the local player** (`0x82372980`: first non-empty player slot, `0x8245cce8`) has his body centre in the rect (edges inclusive, switch.md) -> trigger; mode 0: messages only. Trigger set -> vt+0x7c (fall start), clock 0, speed `+0x114` = 0 -> 3.
- **3 (fall)**: **speed += 800 dt; drop += speed dt** (`0x821d64c4` = 800); drop > max: drop = max, vt+0x80 (first landing), clock 0, **speed = -speed x 0.5** (vt+0xa8) -> 4. vt+0xa0 every update.
- **4 (bounce)**: speed += 800 dt, drop += speed dt; when speed > 0 and drop > max: vt+0x84 (second landing), drop = max, clock 0 -> 5.
- **5 (on the floor)**: clock += dt; **1.5 s** (`0x821c67c8`) -> vt+0x88 (rise start), clock 0, speed 0 -> 6.
- **6 (rise)**: **drop -= 80 dt** (`0x821d64d0`); drop <= 0: trigger = 0, `+0x145` = 0, vt+0x8c (rise end), drop 0, clock 0 -> 7.
- **7 (top wait)**: clock += dt; **1.0 s** -> vt+0x90, clock 0 -> 2.
So a timer object drops p1 s after the stage start (state 1 waits for vt+0x50; state 1 -> 2 clears the clock) and then every cycle: fall sqrt(2 D / 800) + bounce (0.5 x the impact speed, about D / 4 high) + 1.5 s + D / 80 rise + 1.0 s + p1 (D = max drop).

**Region (`0x8239d138`, while vt+0x54 and `+0x128`)**: one box (shape `+0x12c`, corners from vt+0xa0 each update), registered every update with `0x823c4c40(shape, flags vt+0xb0, room = cell room at the shape centre (`0x823c3150`), own handle, 0, power vt+0xb4 = 10, 0, re-hit)`: neutral list (bit 0), percent 0x10000 + strong 0x20000 -> **10 % of a player's max HP per touch, 0.5 s re-hit**, players only (they query the neutral list, SURVIVAL.md "Hit masks"). **Active in every state from state 2 on, also at rest at the top.** Mode 2 also refreshes `+0xf4` = local player in the rect here.
- **Collision**: no room object / mover is registered (no solid or one-way box): the blocks are not walls or floors, they only hurt.
- **Hit and break (rule 9)**: **not breakable** in all three classes: flags have no target bit 8, no HP, hit-reaction slot +0x30 is the stub.

**Dust** (`0x82372ef0(0.5, 0.2, A, B, n)`, the shared puff line also used by attackBreakWall): n puffs `0x82372d80` (p_com00 anim 0x21 `ani_smoke02`, [attackBreakWall.md](attackBreakWall.md)) spaced evenly from A to B (spacing s = |B - A| / (n - 1)), each moved rand(-0.5, 0.5) x s along the line and rand(-0.2, 0.2) x s across it. Each subclass's first-landing hook gives A / B / n.

**Save / online**: nothing saved; restarts with the room's object set. No online slot (vt+0x74 stub): each console runs its own; timer objects count from each console's own load, so they are not in sync between consoles (CONFIRMED absence of a sync path).

## ceilingGuillotine itself
**Routines** (vtable `0x821e6de8`, alloc 0x16c, create `0x8239e368` -> base ctor + two texture slots `+0x14c` / `+0x15c`): +0x00 dtor `0x8239e408`; +0x08 Load `0x8239e4c8` (`dchd_default` shader -> `+0x148`; `data/gimmick/needleCeil/houtyo00/houtyo00_00.dds` -> `+0x14c`, `houtyo00_01.dds` -> `+0x15c`); +0x24 Draw `0x8239e540` (layer 2); +0x7c fall start `0x8239ee38`; +0x80 first landing `0x8239eed0`; +0x84 second landing `0x8239f078`; +0x98 loaded `0x8239ec30` (both textures); +0x9c `0x8239ec80` (sets the rope texture's sampler to wrap); +0xa0 pose `0x8239ecd8`; +0xa4 `0x8239ede8` (frees both); +0xac top offset `0x8239ee30` = **40**; **+0xb0 flags `0x8239f110` = 0x30021** (element 0x20 = slash instead of 0x80); the rest base.

**Region box (`0x8239ecd8`)**: **x - 9 .. x + 9, (top + drop - 24) .. (top + drop + 4)** (`0x821bd820` = 9, `0x821cba90` = 24, `0x821c070c` = 4), top = y + 40: the cleaver's lower edge.

**Sounds** (all at (x, floor) through `0x82599310`): fall start **0x106 `SE_GM_GIROTIN_FALL`**; first landing **0x105 `SE_GM_GIROTIN_CHAKUTI`**; second landing 0x105 again.

**Dust**: first landing, 2 puffs from (x - 4, floor - 4) to (x + 4, floor - 4).

**Draw `0x8239e540`** (texture size w x h read from the texture header; white vertices, half-texel UV inset; all quads translated to (x, top + drop), render y up; layer 2, flags `|= 4 | 0x1c0`, blend `0x82931b4c`, shader `+0x148`):
1. One 8-vertex item, depth `+0x110`, two rope quads of `houtyo00_00` (5 x 16, wrapped):
   - **moving rope**: x -2.5 .. 2.5, from the ceiling (`+0x120`) down to 24 px above the reference point (world top + drop - 24); v from -drop / 16 to 1 (the texture rides with the cleaver).
   - **fixed guide**: x 8 .. 13, from the ceiling to the floor (`+0x124`); v = world offset / 16 (the texture stays put).
2. **Cleaver** `houtyo00_01` (18 x 56): x -9 .. 9, world top + drop - 48 .. top + drop + 8, full texture, **depth `+0x110` + 32.768** (65.536 x 0.5: in front of the ropes).
Same picture both facings (no flip).

**Effects**: only the landing dust.

### Open (roadmap M4/09)
- None in the class. The cycle length per object depends on the floor under it (max drop D from the 00_04 hit map, computed at build time from snapFloor).

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; decompile + listing `0x8239cf58`, `0x82377178`, `0x82377208`)
- **Snap surface height** (CONFIRMED): Init calls `0x82377208(x, y, 0)` (`li r5, 0`) and `0x82377178(x, y + 16, 0)` (`addi r4, r30, 0x10`, `li r5, 0`): the same snap helpers as the candle / footSwitch / bossDoor (candle.md "Open reads", built as `StageObjects.snap_floor` / `snap_ceil`), with limit 0. Limit 0 means: snapFloor walks y', y' + 16, ... while y' < the stage height (`0x82592868() & 0xffff`); snapCeil walks y', y' - 16, ... while **y' > 0** (limit 0, not y). The surface is the probe's: floor = y' + floor probe `0x823c2d80` + 1 (tile bit 0x01 needed, slope surface at x, climbs up to 2 rows), ceiling = y' + ceiling probe `0x823c29c8` (tile bit 0x02, `StageHit.ceil_ofs`). Both are converted to float after the int result (`fcfid`), ceiling - 1 before the conversion. Godot's `_snap_floor_free` / `_snap_ceil_free` (any tile type != 0, aligned tile edge, no climb) are the old stand-in. snapCeil with limit != 0 does not clamp its limit at 0 (y - maxdist can be negative; the probe then reads above the map).
- Rule 9 unchanged: not breakable (no HP, no hurt-box contact path).

### Godot fix list 2 (BUILT 2026-12-06, godot 12e1ca1, ceiling_test + snap_helpers_test 0 fails; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_ceiling.gd`, `stage/stage_objects.gd`, test `tests/gimmicks/ceiling_test.gd`)
7. Ceiling snap = the exe helpers: in `_add` use `so.snap_ceil(x, y, 0)` and `so.snap_floor(x, y + 16, 0)` and delete `_snap_floor_free` / `_snap_ceil_free` and the "surface INFERRED" header note. `StageObjects.snap_ceil` must treat maxdist 0 as limit 0 (today `maxi(0, y - 0)` = y runs no probe): `var limit := y - maxdist if maxdist != 0 else 0` (exe: no clamp at 0; make sure `ceil_ofs` returns 0 above the map). Test: for every 00_04 ceiling log the old / new ceiling and floor and assert the new ones equal the helper results; re-run `snap_helpers_test` (the 64 px callers must not change).

### Godot fix list (Sonnet; one shared base `gimmick_ceiling.gd` + three small subclasses)
1. Base: Init (top = y + offset, ceiling = snapCeil - 1, floor = snapFloor(x, y + 16), D = floor - top), modes 0 / 1 / 2, messages 0x209 / 0x20a byte (trigger accepted any time, cleared at the end of the rise), states 0..7 exactly (800 px/s^2 fall, x -0.5 bounce, 1.5 s floor, 80 px/s rise, 1.0 s top wait).
2. Base region: one box from the subclass pose, neutral, players only, 10 % max HP (percent), 0.5 s re-hit, active from state 2 on (also at the top); no solid box; not breakable.
3. Base dust helper = `0x82372ef0` (shared with attackBreakWall's dust if it exists in Godot: reuse it).
4. ceilingGuillotine: offset 40, box x +-9 / y -24..+4, flags slash (0x30021), SE 0x106 / 0x105 / 0x105 at (x, floor), dust 2 over x +-4.
5. Draw: moving rope (5 px, -2.5..2.5, ceiling -> ref - 24, texture rides along), fixed guide (8..13, ceiling -> floor), cleaver 18 x 56 at ref - 48 .. ref + 8 in front; layer 2 band, depth 20393.216 + index x 0.001.
6. Tests: 00_04 Normal / Hard waits (p1), first drop p1 s after the stage start, fall time for a given D, bounce speed 0.5 x the impact speed (about D / 4 high), 1.5 s floor, rise D / 80, 1 s wait; box position at rest and at the floor; 10 % hit; trigger lost during the fall; not breakable. Render: top, falling, floor, rising.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (snap surface = exe helpers with limit 0, read + built 2026-12-06 as fix 7, godot 12e1ca1) (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: base state 1 waits for the hook, so ceilingEgypt / ceilingPocky (same base update) too; a timer ceiling drops p1 s after the stage start) (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (built 2026-11-14)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (built 2026-11-14)
- [x] 10. Save / persistence (built 2026-11-14)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: `ceiling_test.gd` green, `ceiling_render.gd` looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None INFERRED in the class (the shared base's former INFERRED item, the ceiling / floor snap surface, is CONFIRMED and built: `snap_ceil(x, y, 0)` / `snap_floor(x, y + 16, 0)`, fix 7, godot 12e1ca1 2026-12-06). **Stale marker:** checklist step 2 still reads `[~] open: Sonnet fix 7`, but "Godot fix list 2" says BUILT 2026-12-06.
    - This doc also holds the **ceiling base class** (Init, modes 0 / 1 / 2, 8-state machine, region, dust, no online): all CONFIRMED from Xenon.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::NeedleCeilingGuillotine`** (`_ZTVN5Gimic23NeedleCeilingGuillotineE`, 18 own rows incl. 2 dtors) on **`Gimic::NeedleCeiling`** (the base documented here). Own: 3 `Initialize` = Xenon Load `0x8239e4c8` (`houtyo00_00/01.dds`); 8 / 10 `PostUpdate` / `Draw` = Update stub / Draw `0x8239e540`; 19 `SetParameter`; 32 `onStepFall` = `0x8239ee38`; 33 `onStepBound` = first landing `0x8239eed0`; 34 `onStepLanding` = second landing `0x8239f078`; 35 / 36 `onStepRollUp` / `onStepAfter`; 39 `isLoadComplete` = loaded `0x8239ec30`; 40 `initSetting` = `0x8239ec80` (rope sampler wrap); 41 `updateHitRect` = pose `0x8239ecd8`; 42 `releaseResource` = `0x8239ede8`; 44 `getReviseY` = top offset `0x8239ee30` = 40; **45 `getAttackAttr` = +0xb0 `0x8239f110` = 0x30021** (slash; the only subclass that overrides it, as the doc says). `onGoSign` (31), `dataLoadUpdate` (38), `getBoundRate`, `getAttackPower` / `Sec` are base.
    - Destructor shift (as PushBox.md): Xenon slot N = PS3 slot N + 1 for N >= 1. PS3 base `Gimic::NeedleCeiling` (own vtable `_ZTVN5Gimic13NeedleCeilingE`, shared by Egypt / Guillotine / Pocky = the doc's "ceiling base class") owns `PreUpdate` (5 = Xenon +0x10 region slot `0x8239d138`), `ReceiveMessage` (17 = +0x40 `0x8239d640`, 0x209 / 0x20a byte), `onGoSign` (31 = +0x78 armed), `onStepIdle` (37 = +0x90 re-armed), `dataLoadUpdate` (38 = +0x94 load step), `getBoundRate` (43 = +0xa8, 0.5), `getAttackAttr` (45 = +0xb0, 0x30081), `getAttackPower` (46 = +0xb4, 10), `getAttackSec` (47 = +0xb8, 0.5 s). `PostUpdate` (8) is the per-subclass 4-byte stub = Xenon `b 0x8239d2b8`; `SetParameter` (19) = Xenon `b 0x8239cf58` (Init). No `NetReceiveMessage` override = the Xenon online slot stub (no sync, as the doc says). No child / effect classes (dust is the shared `0x82372ef0` helper).
  - [x] c. More the demo can give for this file: none beyond optional naming: `Gimic::NeedleCeiling::PostUpdate` (named Ghidra read) is a cross-check of the base state machine / modes only; every constant is CONFIRMED from Xenon. Separate PS3 class `Gimic::PendulumGuillotine` (17 symbols) is a different gimmick, not this one.
  - [x] d. Settled here: (1) PS3 class + method names for all non-dtor own overrides and the whole `NeedleCeiling` base slot table (INFERRED PS3 names by slot - 1, agreed by the Xenon routines; recorded in b); this also covers Egypt / Pocky. Left open: nothing INFERRED; step 2 ticked (the fix is built).

Read against the original side by side 2026-12-27 (M8/06): shared region slot `0x8239d138` and update `0x8239d2b8` (all eight states) plus the own draw in raw code: same as ours.
