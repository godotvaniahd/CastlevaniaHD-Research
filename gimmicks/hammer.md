# hammer (level object): giant pendulum hammer (Menace arena, 00_02)

Gimmick class `hammer` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823b90c8`, name fn `0x823b90b8`. **RE complete (Opus, 2026-11-13): pass 1 state machine, data, messages, regions, sounds; pass 2 region corners, draw, gear speeds, lever lock.** Built (pass 1 + pass 2). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_02 (1).
- Hard sets: 00_02 (1).
- Survival sets: -.
- Totals: 1 normal / 1 Hard / 0 Survival.
- Object 2 at (1856, 416), **p0 = 127 Normal / 255 Hard**, child of the lever `switch` 1 (1540, 432; p0 = 1: sends 0x20a on every change, [switch.md](switch.md)); its own child is the `attackSwitch` 3 (2408, 390; the "gear", [attackSwitch.md](attackSwitch.md)).
- Community guide INFERRED: the lever drops the hammer on the boss; hitting the gear in the north many times resets it ("use a fast weapon").

## Godot
Built 2026-11-13 (Sonnet, pass 1) and **pass 2 built 2026-11-14 (Sonnet, fix list 6-11)**: `godot/gimmicks/gimmick_hammer.gd`, registered as `hammer`. Pass 1: the lever (parent) -> `message(on)`, the gear (child attackSwitch `triggered`) -> `hit_gear()`, states 0..8, sounds, the strike hits `EnemyMenace.hammer_hit` (weak regions 0..2). Pass 2: the frame is the exe's (`local.rotated(-angle)`: rest = heavy end left, spike right), the exact corners (strike (272, 864)..(320, 976), spike (-16, -272)..(23, -208): "head" renamed "spike"), the real draw (the 8 `hummer00` items in submission order at layer 2 / depth 20000, gear spins 5.655 / 2.513 / -3.770 rad/s while cranking), the lever lock (`lever.lock()` at the release, `unlock()` at the reset; the hammer's 0x20a byte 0 still flips it back). **INFERRED:** the draw order of the equal-depth items (submission order; see "Reads 2026-12-05"). The latch slide `k` was read 2026-12-05 (state 5 slides it back 0 -> 1, not an unset register): built in Godot (fix 12). **Note:** the pass 2 text puts the spike at rest at "y - 23..16"; its own formula gives y - 16..23 (tested). Test `tests/gimmicks/hammer_test.gd` (corners at rest / A1 / a = 0, lever lock, gear spins), render `tests/tools/hammer_render.gd` (real draw). Not seen in play.

## RE pass 1 (Opus, 2026-11-13)
All CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged. The update decompile drops most blocks ("unreachable"), so the state machine below is read from the listing of `0x823b9668`. Angles in radians.

**Routines** (vtable `0x821e7e58`, alloc 400, create `0x823b90c8` -> ctor `0x823b9120` on the gimmick base `0x823722d8`): +0x00 dtor `0x823b9260`; +0x08 Load `0x823b93e0` (texture `data/gimmick/hammer/hummer00.dds` into a draw object at `+0x11c`); +0x0c Unload `0x823b9440`; +0x10 region slot `0x823b9498`; +0x1c Update `0x823b9668` (+ pose / region corners `0x823bbd48` every update); +0x24 Draw `0x823b9ce0` (8216 B, layer 2 per STAGES.md "Draw order"); +0x28 `0x825bd770` (base); +0x40 message handler `0x823bbcf8`; +0x48 set.dat init `0x823b9348` (no .pdata entry: listing); +0x70 = base `0x82372200` = the parent object (`+0xe0`, the lever).

**Statics** (initialisers `0x827fbd80..0x827fbe88`): rest angle **A0 = -pi/2** (`0x82923fdc`), strike angle **A1 = 0.7 x pi/2 = 1.0996** (`0x82923fe0`), range **R = A1 - A0 = 2.6704** (`0x82923fe4`); 333 x cos 30 = 288.39 (`0x82923fe8`), 333 x 0.5 = 166.5 (`0x82923fec`), 2 pi / 48 = 0.1309 (`0x82923ff0`), half of it 0.06545 (`0x82923ff4`), 368 - 166.5 = 201.5 (`0x82923ff8`) (333 is a literal float in the shared constant pool, `0x828f81fc`, read by the initialisers `0x827fbdd8` / `0x827fbe00`; CONFIRMED 2026-12-05. Its only use in the class is the draw: it is the distance from the pivot to the big gear P1, not the length of the arm picture, which reaches 1024 px below the pivot.)

**Init `0x823b9348`**: pivot `+0xec / +0xf0` = (x, y); **reset steps `+0xf4` = p0 (0 -> 1)**. Ctor: state `+0xe4` = 0, clock `+0xe8` = 0, angle `+0xf8` = A0, angular speed `+0xfc` = 0, `+0x100` = 1.0, trigger `+0x104` = 0, hits received `+0x108` = 0, steps done `+0x10c` = 0, gear angles `+0x110..+0x118` = 0, strike region on `+0x130` = 0, quads at `+0x134` (strike) and `+0x164` (head), gear SE handle `+0x18c` = -1.

**Messages (`0x823bbcf8`)**: **0x20a** with byte != 0 (the lever pulled) -> trigger `+0x104` = 1; **0x209** (one per attackSwitch hit) -> `+0x108` += 1 only while `+0x108` == `+0x10c` (one hit can be pending at a time, extra hits are lost); others -> base `0x82372518`.

**Update `0x823b9668`** (state `+0xe4`):
- **0**: wait for the texture (`0x824761f0(+0x11c)`), Init slot vt+0x60 -> 1.
- **1 (ready, raised)**: on the trigger: message **0x20b** to the lever (no byte), clock 0, trigger / `+0x108` / `+0x10c` = 0, **SE 0x120 `SE_GM_L_HAMMER_LATCH` at the fixed point (1648, 480)** (`0x82250ad8`) -> 2. Pulls while not in state 1 are ignored (the trigger is only read here, and cleared only here).
- **2 (release, 0.2 s)**: clock += dt; `+0x100` = 1 - 5 x clock; at 5 x clock >= 1: angular speed 0, clock 0, **strike region on**, **SE 0x121 `SE_GM_L_HAMMER_SWING`** at the strike quad's centre -> 3.
- **3 (swing)**: pendulum, angular speed += **-2.5 sin(angle) dt**, angle += speed dt (from A0 = -pi/2: down through 0 to A1); when angle > A1: angle = A1, clock 0, **strike region off**, **SE 0x11e `SE_GM_L_HAMMER_HIT`** at the strike quad's centre -> 4. (Energy: speed at A1 = sqrt(5 cos A1) = 1.51 rad/s.)
- **4 (rebound, 0.4 s)**: clock += dt, k = 2.5 x clock; angle = A1 - tri(k) x 0.05236 (tri(k) = k up to 0.5, then 1 - k: a 3 deg bounce back and forth); at k >= 1: angle = A1, clock 0, **SE 0x11f `SE_GM_L_HAMMER_HOOK`** at the pivot -> 5.
- **5 (settle, 0.2 s)**: clock += dt; **`+0x100` = 5 x clock** (the latch slides back); at 5 x clock >= 1: `+0x100` = 1.0, clock 0 -> 6. (Corrected 2026-12-05, CONFIRMED from the listing `0x823b9910..0x823b9948`: the branch goes to the store `0x823b980c` with f0 = 5 x clock, or f0 = 1.0 on the exit, and skips state 2's `fsubs` at `0x823b9808`. The old "unset register" reading was wrong.) State 2's exit also stores exactly 0 (f31 is set to 1.0 before the `fsubs`), so k never goes below 0.
- **6 (down, waiting for the gear)**: when a hit is pending (`+0x108` != `+0x10c`): `+0x10c` += 1, clock 0, **SE 0xf7 `SE_GM_K_HAGURUMA_SMALL`** (handle `+0x18c`) at (x + 288.39 + 240.496 + 0.06, y + 166.5 - 201.5 - 20) = **(x + 528.95, y - 55)** = (2385, 361), next to the attackSwitch (the gear) -> 7.
- **7 (crank one step, 1.0 s)**: step = R / p0 (**0.02103 rad = 1.2 deg Normal, 0.01047 rad = 0.6 deg Hard**); from = A1 - (`+0x10c` - 1) x step; clock <= 0.8: angle = from - 1.25 x clock x step (the gears spin: `+0x110..+0x118` += speed x dt (speeds `0x82924004..0x8292400c`, static, not read) wrapped to 2 pi); 0.8 < clock < 1: angle = from - step - tri(5 (clock - 0.8)) x 2 x 0.015 (a small overshoot); at clock >= 1: gear SE stopped, then
  - steps done < p0: angle = from - step, clock 0, **SE 0x120 latch** at the pivot -> 6;
  - steps done >= p0 (back at A0): message **0x20a byte 0** to the lever (flips it back), angle = A0, clock 0, **SE 0x11f hook** at the pivot -> 8.
- **8**: message **0x20c** to the lever, clock 0 -> 1 (ready again).
- So **one reset takes p0 gear hits, at most one per second: 127 hits / >= 127 s on Normal, 255 / >= 255 s on Hard**.

**Regions (`0x823b9498`, while vt+0x54)**, rebuilt every update from the angle by `0x823bbd48` (corners = pivot + rotation by -angle (`0x8222ada8`, `0x8236e4f8`) of fixed local points):
- **Strike quad `+0x134`** (only while `+0x130`, i.e. the swing state 3): flags **0x80030044** (player-side list; attack bit 2 = hits enemy-side targets; 0x10000 percent, 0x20000 strong), **power 100, re-hit 1.0 s**, room = the cell room at its centre; it carries a direction (|cos angle|, -sin angle) at `+0x15c`. Local corners from the constants 272 / 320 / 864 / 976 (`0x821f90c0..0x821f90f0`; paired in pass 2). Menace reads this hit as the hammer knock-down ([last.md](../enemies/last.md) states 0x12 / 0x13, vt+0x30).
- **Head quad `+0x164`** (pass 2: this is the **spike tip above the pivot**, not the hammer head; always, every state): flags **0x30081** (neutral list, attack bit 0, element bit 0x80, percent 0x10000, strong 0x20000), **power 30 = 30 % of a player's max HP**, re-hit 1.0 s (`0x828f81f8`). Local corners from -272 / -208 / -16 / 23 (`0x821f90a0`, `0x821f90b0`, `0x821f8e70`, `0x821f9090`). The player body queries the neutral list (mask 0x15, SURVIVAL.md "Hit masks"), so touching the hammer head hurts at rest too.

**Hit and break (rule 9)**: **not breakable**: no target bit 8 on either quad, no HP, vt+0x30 is the stub. Player attacks do nothing to it; the gear is the separate attackSwitch.

**Sounds**: 0x120 latch (lever pull, at (1648, 480); each finished crank step), 0x121 swing, 0x11e hit, 0x11f hook (end of the rebound, full reset), 0xf7 gear (each crank step, stopped at its end).

**Save / persistence**: nothing saved; restarts raised with the room's object set. No online slot (vt+0x74 stub): every console runs its own hammer from its own lever / gear messages (switch.md: the lever's online handling decides who receives the 0x20a).

**Normal vs Hard**: only p0 (127 -> 255 gear hits per reset); no Hard code in the class (HARD_MODE.md RE 3).

Roughly the same idea, values differ (exe wins).

## RE pass 2 (Opus, 2026-11-13): region corners, draw, gear speeds, lever lock
CONFIRMED from `ppcd.py` + `vmx128.mjs` listings of `0x823bbd48` / `0x823b9ce0`, static initialisers `0x827fbe90..0x827fbf48`, `0x827fb790..0x827fb808`, and the gimmick base `0x82372518` / `0x82372830` / `0x823728a8` / `0x823726f8`.

**Frame.** Every corner is pivot + M(local), M = `0x8222ada8(-angle)` = [c, s, -s, c] built from the sine routine `0x8222acc0` (c = sin(theta + pi/2), s = sin theta), applied by `0x8236e4f8`: **world = pivot + (lx cos a + ly sin a, -lx sin a + ly cos a)** (a = angle `+0xf8`, ly grows downwards along the arm at a = 0). So at rest (a = A0 = -pi/2) the arm lies horizontal with its heavy end to the **left** of the pivot; the swing runs down through a = 0 (arm straight down) to a = A1 = 1.0996 (heavy end right and down). The draw (`0x82239170(angle)` on y-up render vertices) uses the same frame.

**Region corners (local, in order).**
- **Strike quad `+0x13c..+0x158`** (the ribcage drum at the heavy end): (272, 864), (272, 976), (320, 976), (320, 864): a 48 x 112 box, 864..976 px down the arm, 272..320 px to its side. Direction `+0x15c` = (|sin(a + pi/2)|, -sin a) = (|cos a|, -sin a) (`0x822d2870` = sin).
- **Spike quad `+0x16c..+0x188`** (the spiked tip **above** the pivot, the old "head quad" name was wrong): (-16, -272), (-16, -208), (23, -208), (23, -272): a 39 x 64 box 208..272 px up the arm. At rest it sticks out 208..272 px to the right of the pivot at pivot height (world (x + 208..272, y - 23..16)): this is what hurts players at rest.

**Draw `0x823b9ce0`** (one texture `hummer00.dds`, 816 x 1360, draw object `+0x11c`; shader handle `+0x12c` from Load; 8 draw items, each a 4-vertex quad (item 7: 8 vertices), white vertex colour, UVs inset by half a texel (0.5 / size), all submitted to **layer 2 at depth 20000** (static `0x82923f3c` = 5000 x 4, initialisers `0x827fb790..0x827fb808`), flags `|= 4 | 0x1c0`, blend `0x82931b4c`; equal depth, so the submission order below is the draw order only while the layer-2 list is short (INFERRED, see "Reads 2026-12-05")). Vertex coordinates are y-up (render), listed here as world offsets (y down) from the item centre; P1 = (x + 288.39, y + 166.5) (333 px from the pivot at 30 deg below the horizontal: `0x82923fe8` / `0x82923fec`), P2 = P1 + (240.496, -201.5) = (x + 528.89, y - 35):
1. **Ring gear** (texture u 464..784, v 352..672; 320 x 320 quad centred) at **P2**, rotation **1.2 x angle + 0.13308** (static `0x82924000` = 2 pi / 96 x 0.8333 + 2 pi x 0.025 x 0.5).
2. **Big gear** (u 464..816, v 0..352; 352 x 352) at **P1**, rotation **-angle - 0.06545** (half a tooth of 48: meshes with item 3).
3. **Hub gear** (same big-gear picture, 352 x 352) at the **pivot**, rotation **+angle**.
4. **Small dark gear** (u 560..624, v 688..752; 64 x 64) at **P2 + (-20, +5)**, rotation `+0x114`.
5. **Small dark gear** (same picture) at **P2 + (10, -20)**, rotation `+0x118`.
6. **Gold gear** (u 464..560, v 688..784; 96 x 96) at **P2 + (24, 8)**, rotation `+0x110`.
7. **Lever key**, unrotated, at the hard-coded point **(1540, 432)** (= the lever switch 1): (a) the shaft, texture u 624..784, v 736..752, quad x 0..160, y 0..16 (16 px below); (b) the latch head, u 752..784, v 688..736 (32 x 48 texels stretched to 32 x 64), quad x **108 + 16 k .. 140 + 16 k**, y from 48 above to 16 below, k = `+0x100` (1.0 from the ctor, 1 - 5 t during the 0.2 s release (0 at its end), so the latch slides 16 px left as the hammer drops; 5 t during the 0.2 s settle after the hook (state 5), so it slides back right and is 1.0 from then on).
8. **Arm (spine)** (u 0..464, v 0..1360, the whole left strip) at the **pivot**, rotation **+angle**: local x -144..320, y from 336 above to 1024 below the pivot (pivot = the round joint in the picture at texel (144, 336)).

**Gear spins** (state 7, while clock <= 0.8 s; `+= speed x dt`, wrapped to [0, 2 pi)): `+0x110` (gold) **2 pi x 0.9 = 5.655 rad/s**, `+0x114` (dark a) **2 pi x 0.4 = 2.513 rad/s**, `+0x118` (dark b) **2 pi x -0.6 = -3.770 rad/s** (statics `0x82924004..0x8292400c`, initialisers `0x827fbef0..0x827fbf48`). Items 1..3 follow the hammer angle, so they turn during the swing and each crank step.

**Lever lock (0x20b / 0x20c).** The switch's message handler `0x823a8158` passes both to the gimmick base `0x82372518`: **0x20b -> vt+0x64 `0x82372830`** (flag `+0x80` |= 4, lock count `+0x84` += 1), **0x20c -> vt+0x68 `0x823728a8`** (count -= 1, at 0 clear bit 4). The switch's use check (vt+0x10 `0x823a7d70`) posts the 0x106 prompt only when vt+0x58 `0x823726f8` (= `+0x80` bit 2) is 0. So **the lever is locked (no "Move lever" prompt, cannot be pulled) from the hammer's release (state 1 -> 2) until its full reset (state 8)**; the hammer's own 0x20a byte 0 still flips the lever back while locked (messages bypass the use check).

**Effects**: none (no emitter or particle call in the update, regions or draw).

### Reads 2026-12-05 (Opus)
- **Latch slide k** (`+0x100`): CONFIRMED, see state 5 above (0 -> 1 over the settle, not an unset register).
- **333**: a literal (`0x828f81fc`), the pivot-to-P1 radius; CONFIRMED.
- **Equal-depth draw order** (still INFERRED, what was tried): the layer sort (STAGES.md "Draw order") keeps the submission order only for a layer list of <= 32 items, because those go straight to the stable insertion sort `0x8261bc20`. Longer lists are first partitioned (`0x8261b8f0`), and that can reorder equal items. The hammer's Draw is gated only by vt+0x4c `0x823725b8` (object byte `+0x15` and online flags) and vt+0x54 `0x82372690` (flag `+0x80` bit 1). Neither is a camera test, so the hammer submits its 8 items every frame. In 00_02, layer 2 also gets the bg and fg items, viscera (1), shutterH (1), 12 magnetHook instances and 7 candles plus their glow quads. That is at least 31 items before the glow quads, so the list is most likely over 32. Whether the partition step moves the hammer's eight 20000 items depends on the exact frame list (pivot choice), and the other classes' camera gates were not read. Not settled statically. Ways to close it: a live Xenia frame read of the layer-2 list at `[0x8291d9b8]` + 2 x 0x30, or V's look (does the hub gear at the pivot show over the arm or under it?). Godot keeps the submission order. Roadmap: this line.

### Open (roadmap M4/09)
- Equal-depth draw order of the 8 items (above): needs a live Xenia read (V asked 2026-12-05 whether the hub gear shows over or under the arm: does not know).

### Godot fix list 3 (Sonnet, `godot/godot/gimmicks/gimmick_hammer.gd`, 2026-12-05, BUILT 2026-12-05, `hammer_test`)
12. **Latch slide**: now `latch_k` = 1 - 5 x clock in state 2 (it can end slightly below 0) and jumps to 1.0 only in state 8. Exe: state 2 sets it to exactly 0 on its exit frame; state 5 sets `latch_k = 5 x clock` and 1.0 on its exit; state 8 does not touch it. Drop the INFERRED header lines 9-10 and the `latch_k = 1.0` in state 8. Test: pull, run to the state 2 -> 3 change and check `latch_k == 0`; 0.1 s into state 5, `latch_k` is about 0.5; in state 6, 1.0.

### Godot fix list (pass 1; Sonnet, new `godot/gimmicks/gimmick_hammer.gd`; regions / draw wait for the open items)
1. `StageObjects`: `hammer` -> pivot (x, y), reset steps p0 (0 -> 1); link the parent lever (0x20a byte) and the child attackSwitch (its `triggered` = 0x209, one pending hit at most).
2. States 0..8 exactly as "Update" (0.2 s release, pendulum -2.5 sin a, A0 = -pi/2 -> A1 = 1.0996, 0.4 s 3-deg rebound, 0.2 s settle, crank 1.0 s per step of R / p0 with the 0.8 s turn + overshoot, full reset -> 0x20a byte 0 to the lever, then ready). The lever's 0x20b / 0x20c: send as signals, no lever reaction until switch.md reads them.
3. Sounds as listed (0x120 at (1648, 480) on the pull).
4. Regions: strike quad (enemy-side attack, power 100 percent, re-hit 1 s, swing only, knock direction) and head quad (players, 30 % max HP, re-hit 1 s, always) as rotated rects about the pivot; until the corner pairing is read use local x 272..320 / y 864..976 (strike) and x -272..-208 / y -16..23 (head), marked INFERRED pairing in the code header.
5. Tests: Normal 127 / Hard 255 hits to reset, one hit per second max (extra hits lost), pull ignored while not ready, swing time from the pendulum, head hurts 30 % at rest; Menace receives the strike (last.md knock-down). Render: raised, swing frames, struck, a crank step, reset.

### Godot fix list (pass 2; Sonnet, `gimmick_hammer.gd`)
6. Frame: world = pivot + (lx cos a + ly sin a, -lx sin a + ly cos a); check the current code's angle sign against this (rest: heavy end left, spike right).
7. Regions: replace the INFERRED quads with the exact corners: strike (272, 864) (272, 976) (320, 976) (320, 864); spike (-16, -272) (-16, -208) (23, -208) (23, -272); rename "head" to "spike" in code and test.
8. Draw (layer 2 band, depth 20000, one `hummer00` texture, items 1..8 in order as "Draw" in pass 2): ring gear at P2 (1.2 a + 0.13308), big gear at P1 (-a - 0.06545), hub gear at the pivot (+a), dark gears at P2 + (-20, 5) / (10, -20) and the gold gear at P2 + (24, 8) on `+0x114` / `+0x118` / `+0x110`, lever key + sliding latch at (1540, 432) (k = `+0x100`), arm strip x -144..320, y -336..+1024 at the pivot (+a).
9. Gear spins in state 7 (clock <= 0.8): 5.655 / 2.513 / -3.770 rad/s.
10. Lever lock: on 0x20b lock the parent lever (no prompt, no pull; `gimmick_lever.gd` lock counter), unlock on 0x20c; drop the "a pull during the swing fires again" note (the lever is locked then).
11. Tests: corners at rest and at A1, lever locked from release to reset, gear spin per step; render every state with the real draw.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14, pass 2): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (RE done, built): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14, pass 2): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14, pass 2): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14, pass 2): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (RE done: not breakable, built): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none in update, regions or draw; nothing to build): every emitter / particle / palette effect with the exe values; each frees itself
- [~] 8. Draw (open: equal-depth draw order vs the hub gear needs a live Xenia read of the layer-2 list, see roadmap M4/09) (built 2026-11-14, pass 2): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (RE done, built): every SE with its trigger
- [x] 10. Save / persistence (RE done: none, no online slot; built): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (this doc + FACTS line; build items on the roadmap): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (built 2026-11-14, pass 2): a render of every state, a test per rule, effects free themselves when the object is removed
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Equal-depth draw order of the 8 `hummer00` items (layer 2, depth 20000): INFERRED (Xenon layer-sort partition `0x8261b8f0` may reorder equal items for lists > 32); shipped keeps the exe's submission order (hub gear over / under the arm unknown). Open item, needs a live Xenia read of the layer-2 list at `[0x8291d9b8]` + 2 x 0x30, or V's look.
    - Community guide INFERRED (line 11): the lever drops the hammer on the boss; hitting the gear in the north many times resets it. Shipped from the exe state machine (lever message `0x20a` -> `0x20b` lock, swing, gear child `attackSwitch` hits counted against p0 = 127 Normal / 255 Hard); the INFERRED note only describes it.
    - No other INFERRED values: region corners, gear speeds, latch slide `k`, 333 px radius and lever lock are CONFIRMED Xenon (pass 2, 2026-12-05). Not seen in play.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twin (EBOOT): **`Gimic::Hammer`** (`_ZTVN5Gimic6HammerE`, 31 slots, base `Gimic::Base`). 9 own slots incl. 2 dtors: Initialize 3 (`0x003241cc`), Terminate 4 (`0x0033b630`), PreUpdate 5 (`0x00334864`), PostUpdate 8 (`0x003af1a0`), Draw 10 (`0x00367794`), ReceiveMessage 17 (`0x003335c8`), SetParameter 19 (`0x003312cc`); **no UpdateSerial / NetReceiveMessage override** = 'no online slot'. Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3): Load `0x823b93e0` = Initialize, Unload `0x823b9440` = Terminate (`releaseTexture()`), region slot `0x823b9498` = PreUpdate, Update `0x823b9668` (states 0..8) = PostUpdate, Draw `0x823b9ce0` = Draw, message `0x823bbcf8` = ReceiveMessage, Init `0x823b9348` = SetParameter; Xenon +0x70 (= the base parent `0x82372200`) = PS3 slot 29 `Base::GetConnectParent`.
    - Named helpers match: `updateAttackParam()` (2996 B) = pose / region corners `0x823bbd48`, `lockSwitchObject()` / `unlockSwitchObject()` = the 0x20b / 0x20c lever lock (Godot fix 10), `clearSwitchValue()` = the trigger / hits reset, `stopLoopSE()` = gear SE handle `+0x18c`. No child classes; `CShot_ThorsHammer*` and `Last::status*Hammer*` are the player subweapon and a boss, unrelated. INFERRED names; shipped values Xenon-read.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: `Hammer::updateAttackParam` (`0x003ae5ec`) and `Draw` (`0x00367794`) could be read in PS3 Ghidra as a second source for the strike / spike quads and the 8 draw items; but the PS3 layer-sort is a runtime list too, so the draw-order item cannot be settled from the demo.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Left open (demo cannot settle): the equal-depth draw order of the 8 hammer items (a): the order depends on the runtime layer-2 list and the engine's sort (Xenon `0x8261bc20` / `0x8261b8f0`), not on a value in the class; the PS3 build also submits to a runtime layer list (not read). Known live-Xenia-read open item (roadmap M4/09), not a NEEDS-RE for the demo.

Read against the original side by side 2026-12-27 (M8/06): hit slot `0x823b9498`, update `0x823b9668` (all nine states, sounds, the gear handle), draw `0x823b9ce0` (layer 2) in raw code: same as ours.
