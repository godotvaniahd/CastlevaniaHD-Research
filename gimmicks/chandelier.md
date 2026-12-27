# chandelier (level object): tilting chandelier platform

Gimmick class `chandelier` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82389d80`, name fn `0x82389d70`. **RE complete (Opus, 2026-11-13)** except the sender side of the contact word (see Open); built 2026-11-14 (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_01 (3). Hard sets: 00_01 (3, identical). Survival sets: -.
- Objects 15 / 16 / 17 at (624, 1440), (1648, 1632), (2672, 1664), p0 = 0, no parent / children.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_chandelier.gd` (StageMover one-way slab, weigh + tilt + carry-down, SE 0x117, draw p_chand0 rotated, layer 3 depth 20000), registered in `stage_objects.gd`; `StageHit.oneway_floor` asks a mover with `oneway_y(px)` for its sloped top row. Test `tests/gimmicks/chandelier_test.gd`, render `tests/tools/chandelier_render.gd`. **Fix 7 / 8 done 2026-11-15:** the clink follows each player's contact word (`Player.exe_state`: changed and 0x11..0x15 -> 0x116 for 0x13, else 0x117), contact point (x, feet + 1); riders = standing local players only (the exe's sender, FAITHFUL). Rising-side lift read 2026-12-06 (the player's own step-up, "Reads of 2026-12-06"; Sonnet fix 9 open). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged. Angles in radians, y down.

**Routines** (vtable `0x821e5f08`, alloc 0x16c, create `0x82389d80` -> ctor `0x82389dd8` on the gimmick base `0x823722d8`): +0x00 dtor `0x82389ee0`; +0x08 Load `0x8238a030` (base OPD loader `0x82372ae8`, `data/gimmick/chand/p_chand0.opd`); +0x0c Unload `0x8238a040` (clears the contact queue, base unload); +0x10 region slot `0x8238a078`; **+0x14 tilt step `0x8238a1a8`** (dt in f1); +0x1c Update `0x8238a2a0`; +0x24 Draw `0x8238a358`; +0x28 base `0x825bd770`; +0x40 message handler `0x8238a460`; +0x48 set.dat Init `0x82389fa0` (no .pdata: listing); the rest base / stub (no hit reaction +0x30, no online slot +0x74). Helpers: quad rebuild `0x8238ab78`, weigh + landing SE `0x8238a868`, carry-down `0x8238a598`, queue clear `0x8238a508` (`0x8238afb8`).

**Ctor fields**: state `+0xe4` = 0, angle `+0xf8` = 0, weights `+0xfc` (left) / `+0x100` (right) = 0, six per-player contact words `+0x104..+0x118` = 0, dirty `+0x11c` = 0, room-object handle `+0x120` = -1, quad shape `+0x124` (vtable `0x821e1948`, type `+0x128` = 3, corners `+0x12c` / `+0x134` / `+0x13c` / `+0x144`), contact queue `+0x14c` (deque, count `+0x168`).

**Init `0x82389fa0`**: point `+0xec / +0xf0` = (x, y) as floats (no snap); `+0xf4` = p0 (the draw frame, below).

**Collision (region slot `0x8238a078`, while vt+0x54)**: once, a room object of **kind 1** (one-way floor, as turnFloor) from the quad shape (`0x82372cf8(obj, shape, 1, room at (x, y))`); every update the shape is rewritten (`0x823c4220`) and the object switched on while vt+0x4c (active). **Quad (`0x8238ab78`, rebuilt when dirty)**, c = cos a, s = sin a (a = angle `+0xf8`, `0x822d2870` = sin): top-left P0 = (x - 64 c, y + 64 s), top-right P3 = (x + 64 c, y - 64 s), bottom-left P1 = P0 + (16 s, 16 c), bottom-right P2 = P3 + (16 s, 16 c) (`0x821f8af0` = 64, `0x821f89f0` = 16): **a 128 x 16 one-way slab whose top edge runs through (x, y); a > 0 lowers the left end.**

**Contacts (message handler `0x8238a460`)**: message **0x204** (the room-object contact message, as turnFloor) pushes a record {sender handle `+8`, contact point `+0x14 / +0x18`, word `+0x24`} into the queue `+0x14c`; other messages -> base `0x82372518`. The queue is emptied at the end of every update and on unload, so it holds this frame's riders.

**Weighing (`0x8238a868`, every update)**: both weights and the six player words are cleared (the old words kept for the compare), then for every record: d = |contact point - (x, y)|; **weight += d / 64** (`0x821df710` = 0.015625) on the **left** (`+0xfc`) when the point's dx < 0, else the **right** (`+0x100`). If the sender is a player (object type `+8` == 2, slot `+0x914` < 6): its word slot `+0x104 + 4 slot` = the record word; **when the word differs from last frame's and is 0x11..0x15: SE `0x116 SE_GM_CHANDELIER_HIGHER` for 0x13, else `0x117 SE_GM_CHANDELIER_NORMAL`** at the contact point (`0x82599310`). So a player landing on it (word changes from 0) clinks; which player states the words 0x11..0x15 are is not traced (Open).

**Tilt step (`0x8238a1a8`, vt+0x14, every frame while vt+0x54)**: w = clamp(left - right, -1, 1); **target = w x 0.0698132 (4 deg)**; the angle moves toward it at **0.139626 rad/s (8 deg/s)** (`0x828f7708`), snapping when within one step. When the angle changed: dirty `+0x11c` = 1 and **carry-down `0x8238a598(new, old)`**: every rider on the side that went down (dx < 0 and the angle grew, or dx >= 0 and it shrank) gets message **0x205** with the vector (0, d x |sin new - sin old|): the drop of its contact point, so riders follow the slab down (the rising side is lifted by the player's own move step, read 2026-12-06 below).

**Update `0x8238a2a0`**: state 0: base load step `0x82372c10`; loaded (`+0x4c` == 0): part 0 **layer 3** (`+0x78`), **depth 20000** (`0x82922050` = 65.536 x 0 + `0x82921fbc` (5000-chain = 20000), initialiser `0x827ea978`), Init slot vt+0x60, dirty = 1 -> 1. Every update: quad rebuild, weighing, queue clear.

**Draw `0x8238a358`** (while vt+0x4c and vt+0x54): part 0 rotation `+0x38` = the angle, drawn with `0x823d2648(part, frame p0 & 0xffff, x, y, 0, -1, 0)`; `p_chand0` has 2 frames (128 x 72, origin (-64, -8): the slab top 8 px below the picture top); every placement uses frame 0 (frame 1 is the same size, unused in the sets). Layer 3 at depth 20000: **in front of the players (15000 + slot) and enemies (10000)**. No flip.

**Hit and break (rule 9)**: **not breakable**: no hit region at all, no HP, hit-reaction slot +0x30 is the stub. It does not hurt. (The OPD's frame 0 box (-48, -144, 32, 32) is never read by the class.)

**Effects**: none. **Sounds**: 0x116 / 0x117 only (landing clink). **Save / online**: nothing saved; no online slot: each console tilts its own chandelier from its own riders (remote players' bodies send their own contacts on that console if they stand on it there, not traced).

### Open (roadmap M4/09)
- (Read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204") The sender is the player move step `0x82457b80`: every frame a standing player sends 0x204 to the one room object under its feet, point (x, feet + 1), **word = the DLL state (vt+0x3c0)**. 0x11..0x14 = the landing states (0x13 = hard / knock-back landing -> `0x116 CHANDELIER_HIGHER`), 0x15 = walk out of a light landing; enemies never send it (Bone Pillar / crates aside, none placed on a chandelier). Build = fix 7 / 8.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_chandelier.gd`, a `StageMover`-style one-way slab)
1. `StageObjects`: `chandelier` -> point (x, y), frame p0.
2. One-way 128 x 16 slab, top edge through (x, y), rotated by the angle (a > 0 = left end down); riders = bodies standing on it this frame.
3. Tilt: weight = sum of |rider point - (x, y)| / 64 per side, w = clamp(L - R, -1, 1), target 4 deg x w, 8 deg/s; carry riders on the descending side down by d x |sin new - sin old|.
4. Landing SE: on a player landing (contact starts) play 0x117 (0x116 for the "higher" landing kind; superseded by fix 7: the word source was read 2026-11-15).
5. Draw `p_chand0` frame 0 rotated by the angle about (x, y), layer 3 band at depth 20000 (in front of players).
6. Tests: one player at the right end tilts it -4 deg at 8 deg/s, two players on both ends balance, rider carried down, landing SE once per landing, no damage, not breakable. Render: level, left-heavy, right-heavy.
7. (2026-11-15) Landing SE from the word: keep each player's last word (0 when not on the slab this frame); word = `Player.exe_state`; when it differs from last frame's and is 0x11..0x15 play **0x116 for 0x13, else 0x117** at the contact point. So walking on in state 2 / 3 is silent, a hard landing plays 0x116, a light landing 0x117, and stepping from a landing into walk-out 0x15 clinks again (exe behaviour). Test: hard landing -> 0x116, light landing -> 0x117, walk-on -> none.
8. (2026-11-15) Contact point = (fx, fy + 1) for the weight distance; one contact per player per frame (the object under the feet). Drop the INFERRED notes in the code header.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch)
- **Landing SE word source** (CONFIRMED 2026-11-15, the INFERRED lines were stale): the player move step `0x82457b80` sends 0x204 with word = the DLL state; built as fix 7.
- **Rising-side lift** (CONFIRMED, PLAYER_PHYSICS.md "Ground follow" step 4 + decompile of the floor probe `0x823c2d80`): the chandelier only carries the **descending** side (0x205); nothing in the class moves a rider on the rising side. The rider is lifted by its **own move step** `0x824571b0`: every frame (also with no horizontal move, step 0) step 4 "step up" runs when the ground kind at (x, y) is standable, y += `0x823c2d80(int x, int(y + bottom))`, without the `floor()` on a room object. The probe's room-object branch (`0x823c3f30` mask 1 finds the slab; shape type 3 -> `0x823c4708` mode 0) gives p = -1 - int(depth) and **re-probes at the row above, accumulating, until the point is outside the slab** (then the tile path: air returns the sum). So whenever the rising slab top passes into the rider's bottom row, the bottom row is pushed to the **first whole row above the slab top at x** (whole-pixel steps; the fraction of y is kept). At 8 deg/s the end of the slab rises about 9 px/s (0.15 px per frame), so the rider climbs 1 px every ~7 frames, never sinks in by more than 1 px. The same step lifts enemies' bodies only through their own movers (none stand on the chandelier in the sets).

### Tilt and player movement order (M8/05 C.5, 2026-12-14)

**CONFIRMED.** Tilt runs before player movement. Collision geometry and weights refresh after movement. PS3 `agcs::GameObjectManager::SyncUpdateJob::main` (`0x007a3f28`) matches Xenon `0x825bf680`. Its [serial pass](../UI_AND_GIMMICKS.md#shared-gimmick-dispatch) (`0x825bf068`) calls slot `+0x14` in ascending object key order (`0x825bf120`, `0x825bf270`). The base constructor `0x825bd588` gets key `0x10000` from `0x823722d8` for gimmicks and `0x40000` from `0x824457b8` for players.

1. PS3 `Gimic::Chandelier::UpdateSerial` (`0x0039add0`), Xenon `0x8238a1a8`, uses the preceding weigh pass, updates the angle and calls `0x8238a598` for descending riders when the angle changes.
2. PS3 `Player::UpdateSerial` (`0x00205ab0`), Xenon slot `0x821e9230 + 0x14` → `0x824470b8` → `0x82447d40` → `0x82457b80`, moves the player and reports contacts. The new angle has yet to reach the collision quad.
3. PS3 `Gimic::Chandelier::PostUpdate` (`0x0038f2b0`), Xenon `0x8238a2a0`, rebuilds the dirty quad (`0x8238ab78`), weighs contacts (`0x8238a868`) and clears the queue (`0x8238a508`). Godot combines rider sampling, weighing and tilt in `GimmickChandelier.update`. That grouping alone does not establish sub-frame parity.

### Godot fix list 3 (BUILT 2026-12-06, godot 0d9aa9d, chandelier_test 0 fails; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_chandelier.gd`, test `tests/gimmicks/chandelier_test.gd`)
9. Rising side = the player's step-up, not a continuous surface clamp: in `tilt_step`, replace the `else: p.fy = minf(p.fy, surface_at(p.fx))` branch by: if the rider's bottom row `int(p.fy) - 1` is at or below the slab top at `p.fx` (`int(p.fy) - 1 >= surface_at(p.fx)`), lift `p.fy` by whole pixels until `int(p.fy) - 1 < surface_at(p.fx)` (keep the fraction of `fy`); otherwise leave it. If `Player`'s ground follow already runs PLAYER_PHYSICS step 4 against movers with `oneway_y` (check `StageHit.floor_ofs` / the player's step-up), delete the branch instead and let the player do it. Drop the "floor push, INFERRED" comments (header line 10, line 130). Test: one rider at the rising end of a tilting slab stays within 1 px above the slab top every frame and moves up in 1 px steps.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (rising-side lift read 2026-12-06 = the player's step-up; fix 9 built 2026-12-06; tilt precedes player movement, C.5) (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14; 0x204 sender read 2026-11-15: players only, FAITHFUL; fix 7 / 8 done 2026-11-15): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none; nothing to build)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (built; word source read 2026-11-15; 0x116 / 0x117 by the contact word = DLL state, fix 7 done 2026-11-15)
- [x] 10. Save / persistence (built 2026-11-14: none, no online slot)
- [x] 11. Docs (this doc + FACTS line; open item on the roadmap)
- [x] 12. Render + test (built 2026-11-14: test green, render looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None INFERRED in the class. Former INFERRED items are CONFIRMED and built: landing-SE word source (player move step `0x82457b80`, word = DLL state, fix 7, 2026-11-15) and rising-side lift (the player's own step-up, fix 9, godot 0d9aa9d 2026-12-06).
    - Tilt order confirmed in C.5 above. Remote players’ 0x204 messages remain a separate M5/34 question.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Chandelier`** (`_ZTVN5Gimic10ChandelierE`, 10 own rows incl. 2 dtors) on `Gimic::Base`; no child / effect classes. Own: 3 `Initialize` (`0x003280f4`) = Xenon Load `0x8238a030` (`p_chand0.opd`); 4 `Terminate` (`0x0033e288`) = Unload `0x8238a040`; **5 `PreUpdate` (`0x0033438c`) = region slot `0x8238a078` (kind-1 one-way room object, quad rewrite)**; **6 `UpdateSerial` (`0x0039add0`) = tilt step `0x8238a1a8` (vt+0x14)**; 8 `PostUpdate` (`0x0038f2b0`) = Update `0x8238a2a0` (quad rebuild, weigh, queue clear); 10 `Draw` (`0x003369f0`) = `0x8238a358`; 17 `ReceiveMessage` (`0x00396eec`) = handler `0x8238a460` (0x204 contact queue); 19 `SetParameter` (`0x00331e34`) = Init `0x82389fa0`. Slot shift as PushBox.md. No `NetReceiveMessage` override = the Xenon no-online-slot note. No hit / break class (rule 9: not breakable) = no `OnHitCallback` override beyond `agcs::GameObject`'s.
  - [x] c. The PS3 `UpdateSerial` and `PostUpdate` split identifies the two frame phases. See C.5 above for the object keys and player call chain.
  - [x] d. The eight non-destructor overrides agree with the Xenon routines. Tilt precedes movement and quad rebuild follows movement. Remote 0x204 senders belong to M5/34.

Read against the original side by side 2026-12-27 (M8/06): tilt `0x8238a1a8`, carry `0x8238a598`, weigh `0x8238a868`, quad `0x8238ab78`, update `0x8238a2a0` in raw code: same as ours.
