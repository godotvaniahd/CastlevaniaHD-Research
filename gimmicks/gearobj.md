# gearobj and gear0 (clock-tower gears)

Exe 0.0.2.4, CONFIRMED unless tagged.

## gearobj (decoration)
Class index 2, create `0x82392d70`, vtable `0x821e64c0`; init `0x82392e60`, update `0x82392eb8`, draw `0x82392fc8`.
- Params: **p0 = type 0..26** (row of the 2-byte table `0x821d6958`: OPD file, anim); type 0x1b is never loaded. **p1 == 1 -> mirrored** (+0xf4 = 2, draw flip flag), else normal.
- Table: types 0..3 = `data/gimmick/gearobj/p_gear00.opd` anims 0..3; types 4..25 = `p_gear01.opd` anims 0..21 (p_gear00: 8 anims, p_gear01: 22 anims). File byte 0 indexes the pointer table `0x821d6950` = {`p_gear00.opd` `0x821e6494`, `p_gear01.opd` `0x821e6470`} (Update `0x82392eb8`; CONFIRMED 2026-12-05, "Pass 2").
- Behaviour: load the OPD, then every frame draw the OPD **animation** (`0x823d31c8`) at (x, y) with the flip flag; the animation **holds its first frame until the stage starts** (vt+0x50 = the gimmick base "stage not started" flag, CONFIRMED 2026-12-05, "Stage start flag" below), then plays and loops. Depth constant per file (`0x829225b0` for p_gear01, `0x829225b4` for p_gear00).
- **No collider, no sound, no messages**: pure background animation.
- Chapter 1 (00_00, normal and Hard; the Survival sets carry the same 35): 35 objects in 4 clusters (x 1824..1944 y 488..752; x 1608..1728 y 2024..2288; x 2592..2712 y 2024..2288; x 2112..2166 y 1088..1320); types 0 x 7, 1 x 5, 3 x 3, 6 x 5, 7 x 5, 14 x 3, 15 x 3, 18, 19 x 2, 24; two with p1 = 1 (type 19 at (1824,696) and (2592,2232)).
- 00_07 (normal and Hard): 4 objects: #13 (2008, 1328) type 1, #14 (2200, 1680) type 0, #15 (744, 1872) and #16 (424, 1760) type 2 mirrored (p1 = 1) (set.json, checked 2026-12-05).

## gear0 (rotating gear platform)
Class index 3, create `0x823930c8`, ctor `0x82393120`, vtable `0x821e65c0`; init `0x823932a8`, collider `0x823933d8`, move `0x823934e0`, update `0x82393570`, draw `0x82393708`, message `0x823937d8`, dtor-side `0x82393380`.
- Params: **p0 = type 0..10** (ignored if >= 11; row of the 3-byte table `0x821d6920`: collider radius, OPD file, frame), **p1 = period in seconds (float)**; angular rate = 2 pi / p1 (`+0xf8`), sign of p1 = direction.
- Table rows: 0 = radius 48, `p_gear0`, frame 0; 1..3 = no collider, p_gear0 frames 1..3; 4 = radius 48, `p_gear1` frame 0; 5..7 = p_gear1 frames 1..3 (no collider); 8, 9 = `p_gear2` frames 0, 1 (no collider); 10 = radius 104, `p_lgear0` frame 0. (File byte = index into the pointer table `0x821d6910` = {`data/gimmick/gear0/p_gear0.opd`, `p_gear1.opd`, `p_gear2.opd`, `p_lgear0.opd`} (Load `0x82393358`: `[0x821d6910 + 4 x byte 1]`); CONFIRMED 2026-12-05, "Pass 2".)
- Angle `+0xf4` += rate x dt, wrapped to 0..2 pi; the frame is drawn rotated by the angle.
- Types with a radius get a **one-way collider** (room object kind 1, corrected 2026-11-14) and carry riders: message 0x204 (contact: sender, contact point) queues the rider with its contact point; each move `0x82393a88` turns every rider around the gear centre by rate x dt (`0x82393898`) and sends the new position (`0x825bed60`). So players standing on a solid gear are carried round with it.
- Non-solid types only spin (in update).
- Sound: when the stage starts (vt+0x50 false, "Stage start flag" below) it starts the loop `SE_GM_K_HAGURUMA_TOWER_LOOP` (0xf8) at its position and keeps the handle (+0x124); stopped in the destroy path (`0x82591ab8`).
- Chapter 1: one gear0 at (2170,1184), type 0 (radius 48, solid), p1 = -6.0 -> one turn per 6 s, negative = clockwise on screen (CONFIRMED 2026-11-16, rim move, see "Turning direction").

## Co-op
- Rotation is a function of time only; no online slot in either class (each console runs its own copy).

## Godot
Built: `GimmickGearDeco` (`godot/gimmicks/gimmick_gear_deco.gd`, gearobj) and `GimmickGear` (`godot/gimmicks/gimmick_gear.gd`, gear0, a `StageMover`); tests `tests/gimmicks/gear_test.gd` (new) and `gear_bell_test.gd`; render `tests/tools/gear_render.gd`. Fix list 1-5 applied 2026-11-14 (Sonnet): gear0 is a one-way circle (`oneway_y`, not solid), loop SE 0xf8 for every gear0 (stopped in `_exit_tree`), type >= 11 -> type 1, layer 2 / runtime depth globals written into the code comments; the depth values (read 2026-11-16) are built as `DrawOrder.gear_z`. Open: the stage-start gate (Pass 2 fixes 8-10).

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged; the notes above were checked against the code and stay valid except where corrected here.

### Routines: gearobj (vtable `0x821e64c0`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82392e08` | free | node free | FAITHFUL |
| +0x0c | `0x82392698` | shared unload | - | n/a |
| +0x1c | Update `0x82392eb8` | state 0: load the OPD of the type (`0x821d6958` byte 0: file, skipped for type 0x1b) -> 1; state 1: OPD **layer 2**, depth `[0x829225b4]` (p_gear00) / `[0x829225b0]` (p_gear01) -> 2 | `add_to` | layer 2 read; depth global value open |
| +0x24 | Draw `0x82392fc8` | only while vt+0x4c (alive, stage manager running) and vt+0x54 (loaded); anim (table byte 1) at (x, y), flip `+0xf4`, play flag = vt+0x50 == 0 (anim clock held before the stage start) | `play`, `flip_h` | plays from the load: fix 9 |
| +0x48 | Init `0x82392e60` (listing) | x / y, type `+0xe8` = p0 (no clamp), `+0xf4` = 2 when p1 == 1 | `add_to` | FAITHFUL |
| other | base / stub | no region, no message, no SE, no online slot | - | n/a |
Type 26 reads past the table (its two bytes 0x40 / 0x49 belong to the next constant, the float pi at `0x821d698c`): file index 0x40 takes the word at `0x821d6a50` = 0x407b53d2 (a float, 3.927) as a path pointer, a broken load; type 27 (0x1b) is skipped: valid types 0..25 (Godot drops > 25; no set.dat places 26 or 27).

### Routines: gear0 (vtable `0x821e65c0`, ctor `0x82393120`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x823931d8` | free | node free | FAITHFUL |
| +0x08 | Load `0x82393358` (listing) | OPD of the type (table byte 1: `p_gear0` / `p_gear1` / `p_gear2` / `p_lgear0`) | `build` | FAITHFUL |
| +0x0c | Unload `0x82393380` | **stops the loop SE** (`+0x124`), frees the rider list, base unload | - | FAITHFUL (`_exit_tree` stops the loop) |
| +0x10 | region slot `0x823933d8` | radius types, once: a circle shape (class `0x821e1934`, centre (x, y), radius `+0xfc`) registered as a **room object of kind 1** (the one-way kind, as moveFloor p2 / clockHand) in the room at (x, y); flag `+0xc` bit 0 off | `StageMover` (`solid = false`, `oneway_y` circle top) | FAITHFUL |
| +0x14 | step `0x823934e0` (radius types: runs once `+0xc` bit 1 is set) | angle += rate x dt (wrapped to 2 pi), riders turned (`0x82393a88`) | `update` | FAITHFUL (direction CONFIRMED 2026-11-16: positive rate = counter-clockwise; riders get a tangent step, fix 6) |
| +0x1c | Update `0x82393570` | state 0: OPD **layer 2**, depth `[0x82922670]` (radius types) / `[0x82922664]` -> 1; state 1, when vt+0x50 clears (the stage start): **loop SE 0xf8 at (x, y) for every type** (handle `+0x124`) -> 2, radius types set `+0xc` bit 1 (step on); state 2, non-radius types: angle += rate x dt | `update` | SE 0xf8 for every type FAITHFUL; Godot starts SE and turning at the load: fix 10; depths read 2026-11-16 |
| +0x24 | Draw `0x82393708` | still frame (table byte 2) at (x, y), rotation = angle (OPD `+0x38`), no flip | `spr.rotation` | FAITHFUL (picture sign = rim sign, CONFIRMED by FACTS "Sprite angle handedness") |
| +0x40 | message handler `0x823937d8` | 0x204 on a radius type: rider {sender, contact point `+0x14 / +0x18`} queued (`+0x104`); else base | `_riding` | FAITHFUL (0x204 senders read 2026-11-15: standing players only, STAGES.md) |
| +0x48 | Init `0x823932a8` (listing) | x / y; p0 < 11 -> type (else the **ctor default 1**); rate `+0xf8` = 2 pi / p1; radius `+0xfc` = table byte 0; angle `+0xf4` = 0 | `add_to` | FAITHFUL (type >= 11 -> 1) |
| other | base / stub | no hit reaction, no online slot | - | n/a |
Rider move `0x82393a88`: for each queued rider, `0x82393898` (VMX) moves its contact point along the rim by radius x rate x dt and, when it moved, sends the rider message **0x205** with the displacement. Table `0x821d6920` (radius, file, frame) checked: 0 (48, p_gear0, 0), 1..3 (0, p_gear0, 1..3), 4 (48, p_gear1, 0), 5..7 (0, p_gear1, 1..3), 8 / 9 (0, p_gear2, 0 / 1), 10 (104, p_lgear0, 0). Placed gear0 types: 0 x 10, 1 x 16, 10 x 8 (all sets).

### Hit, effects, sounds, persistence
- Neither class is breakable (no hit region); no effects.
- gear0: loop SE 0xf8 `SE_GM_K_HAGURUMA_TOWER_LOOP` from the end of its load until unload, for every type (also the non-solid ones). gearobj: no SE.
- Nothing saved; no online slot.

### Open (roadmap M4/09)
- Turning direction: **read 2026-11-16 (Opus batch 2)**, see "Turning direction (rim move)" below. The sign of the drawn picture (OPD `+0x38` through the quaternion matrix `0x8228e158`, lanes lost in the decompile) is the same as the rim: CONFIRMED (sprite angle handedness, FACTS; batch 5 2026-11-16).
- (Runtime depth globals: read 2026-11-16, "Runtime depths" below. Pause flag vt+0x50 and table order: read 2026-12-05, "Pass 2".) Nothing left to read.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_gear.gd`, `gimmick_gear_deco.gd`): APPLIED 2026-11-14 (fix 4 = comments only, depth values open)
1. gear0 collider: a **one-way** circle (kind 1: stand on it from above, pass from below / the sides), not a solid one.
2. gear0 loop SE 0xf8 at (x, y) for every placed gear0 (handle kept, stopped when the gear is freed); a positional loop through `SePlayer`.
3. gear0 type >= 11 -> type 1 (ctor default), not dropped.
4. Both: layer 2 (BG band) with their own depths; replace the INFERRED `DrawOrder.GEAR_DECO` comment by "layer 2, depth runtime global".
5. Tests: one-way circle (jump through from below, land on top), SE started per gear and stopped on free, type clamp. Render (`tests/tools/gear_render.gd`): every gear0 type at angles 0 / 90 deg, a gearobj cluster.

### Turning direction (rim move `0x82393898`, Opus batch 2 2026-11-16, CONFIRMED from the projx decompile)
`0x82393a88` (move) computes `da = rate (+0xf8) x dt` and, for every rider (contact point P from message 0x204), calls `0x82393898(da, gear, &out, &P)`. It returns false (rider not moved) when |da| < 1e-5 in all lanes (`0x82903010`); otherwise:
- `d = P - centre` (centre = `+0xec`, `+0xf0` = x, y), `t = normalize(d.y, -d.x)` (`0x825c1108`; a zero vector passes through), **out = t x (radius `+0xfc` x da)**: a step along the tangent of fixed length `radius x da`, whatever the rider's distance. It is sent as the payload of message **0x205** (`{sender +4, rider handle, ..., out}`, `0x825bed60`).
- With y down on screen: a rider at the right of the centre (d = (+, 0)) gets out = (0, -k): it moves **up**; at the top (d.y < 0) it moves left. So a **positive rate (positive p1) carries riders counter-clockwise on screen**, negative p1 clockwise. Chapter 1's gear0 (p1 = -6.0) therefore turns **clockwise** on screen, one turn per 6 s.
- The rider is not rotated about the centre (no arc, no distance change): the step is the tangent at the current spot, so a rider far from the rim drifts outwards over time. The Godot rider carry should be this tangent step, not a rotation.
- Sign of the drawn picture: the angle `+0xf4` goes to OPD `+0x38` (third Euler value, `0x8228e288` -> quaternion matrix `0x8228e158`; the VMX lanes of that matrix are lost in the decompile). **CONFIRMED (Opus batch 5 spot-check, 2026-11-16) by FACTS "Sprite angle handedness"** (`0x823d69e0` flips y and builds the XNA-style roll matrix `0x823d6bc8` -> `0x8228e288` / `0x8228e158`: a positive sprite `+0x38` turns counter-clockwise on screen): the picture turns the same way as the rim (positive rate = counter-clockwise); Godot `spr.rotation = -angle` (fix 6) is right.

### Runtime depths (Opus, 2026-11-16)
Static-init chain values (larger = nearer; layer 2 BG, behind every layer-3 sprite): `[0x829225b0]` (p_gear01) = **20065.535**, `[0x829225b4]` (p_gear00) = **20131.072**, `[0x82922664]` (gear0 non-radius types) = **20000.0**, `[0x82922670]` (radius types) = **20196.608**. The fg tiles are at 15065.536 and candles at 20589.824 in the same layer: the gears sit **in front of the tiles and behind the candles**. **Godot fix (Sonnet)**: gear z between the fg tiles and the candles, ordered 20000 < 20065 < 20131 < 20196.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: both classes complete; INFERRED / NOT BUILT rows = fix list)
- [x] 2. Spawn and data (table order CONFIRMED 2026-12-05: pointer tables `0x821d6950` / `0x821d6910`, Godot names match; gear0 type >= 11 -> type 1 built; gearobj types 0..25, 26 = broken pointer, never placed; 00_07 placements added)
- [x] 3. State machine (vt+0x50 read 2026-12-05 = "stage not started": built 2026-12-05, fixes 8-10, godot 81dc322: the gearobj anims, gear0 SE and turning wait for the stage-start hook) (rim direction CONFIRMED 2026-11-16: positive rate counter-clockwise; picture sign the same (CONFIRMED by the sprite angle handedness, 2026-11-16); Godot sign + rider step = fix 6)
- [x] 4. Collision (gear0 circle is the kind 1 one-way shape, built; test: not solid, top rim one-way floor)
- [x] 5. Interaction (fix list built 2026-11-14..16) (riders by 0x204: 0x204 senders read 2026-11-15, [STAGES.md](../STAGES.md) "Room-object contact 0x204": standing local players only, weight 1, FAITHFUL)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (layer 2, depths 20000 / 20065.535 / 20131.072 / 20196.608 read and built 2026-11-16 via `DrawOrder.gear_z`: in front of the fg tiles, behind the candles; looked at in gear_render; the "depth values open" note was stale, removed 2026-12-05)
- [x] 9. Sounds (gear0 loop SE 0xf8 for every type, stopped on unload)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`gear_test`, `gear_bell_test`, `gear_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No open INFERRED / INFERRED items: depth globals, turning direction, rim step, stage-start flag and table order were all read from Xenon (2026-11-16, 2026-12-05) and built (`DrawOrder.gear_z`, `stage_start()` gate).
    - gearobj (decoration): shipped `GimmickGearDeco` plays the OPD anim from the stage start (holds frame 0 before it), flip when p1 == 1, types > 25 dropped (26 / 27 never placed).
    - gear0: shipped `GimmickGear` one-way circle `StageMover` (`oneway_y`), rim step = fixed tangent length radius x rate x dt per rider (exe `0x82393898`), loop SE 0xf8 started at `stage_start()`, picture rotation `-angle`. Not seen in play.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twins (EBOOT): **gearobj = `Gimic::Gear`** (7 own slots incl. 2 dtors: Initialize 3 `0x003203a4`, Terminate 4 `0x00327b8c`, PostUpdate 8 `0x0033b7c0`, Draw 10 `0x0033500c`, SetParameter 19 `0x00333ff4`) and **gear0 = `Gimic::GearCircle`** (10 own slots: Initialize `0x00328054`, Terminate `0x0033d8c4`, PreUpdate 5 `0x00339c2c`, UpdateSerial 6 `0x0039f874`, PostUpdate 8 `0x0033d6d4`, Draw `0x00336874`, ReceiveMessage 17 `0x00394768`, SetParameter `0x0033b960`). Neither overrides `NetReceiveMessage` = 'no online slot'. Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3).
    - gearobj: Load (shared) = Initialize, shared Unload `0x82392698` = tiny Terminate stub, Update `0x82392eb8` (layer 2, depth) = PostUpdate, Draw `0x82392fc8` = Draw, Init `0x82392e60` = SetParameter; **no ReceiveMessage / PreUpdate override** = 'no region, no message'. gear0: Load `0x82393358` = Initialize, Unload `0x82393380` (stops loop SE) = Terminate (`stopLoopSE()`), region slot `0x823933d8` (one-way circle, radius types) = PreUpdate (`isHitType() const` = the radius-type test), step `0x823934e0` +0x14 = UpdateSerial (`updateAngle(float)`), Update `0x82393570` = PostUpdate, Draw `0x82393708`, message `0x823937d8` = ReceiveMessage (0x204 riders, `clearFootQue()`), Init `0x823932a8` = SetParameter. Rider move: `notifyVelocity(float)` (0x205) + `calcVelocity(Vector2&, Point2 const&, float) const` = `0x82393a88` / `0x82393898` (tangent step from a contact point and an angle delta). INFERRED names, structure agrees with the Xenon reads; `initOpdSetting()` on both = the OPD / layer setup.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: `GearCircle::calcVelocity(Vector2&, Point2, float)` taking an angle delta (not a rate x radius) is a named cross-check of the tangent-step rule (`out = t x radius x da`) if a PS3 Ghidra read is wanted; `isHitType()` names the radius-type gate. No unread constants.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Nothing INFERRED left for the demo to settle. Left open (with reasons): none in the class; the stage-start gate (`vt+0x50`) is Xenon-CONFIRMED and matches PS3 `Base::IsGoSignWait` slot 21 (name only).

### Godot fix list 6-7 (Sonnet; from the 2026-11-16 read, `gimmick_gear.gd`)
6. **(built 2026-11-16, gear_test)** Direction: `rate = TAU / p1` positive must turn **counter-clockwise on screen** (Godot `rotation` positive = clockwise, so `spr.rotation = -angle`; the rim and the picture follow the same sign). Replace the INFERRED comment (line 7 of the file). Riders: each move step adds `tangent x (radius x rate x dt)` with `tangent = normalize(d.y, -d.x)` (d = rider contact point - centre, y down), no rotation about the centre, nothing when `|rate x dt| < 1e-5`. Test: p1 = +6 and -6, rider at right / top, step vector and sign of the sprite rotation.
7. **(built 2026-11-16)** Message 0x205 is a per-frame position DELTA added to the player (FACTS: Gergoth vacuum uses the same message), so the tangent step is applied once per move as a delta (resolved 2026-11-16).

## Pass 2 (Opus, 2026-12-05): stage start flag (vt+0x50) and table order
CONFIRMED from `re/xe_decompiled.c`, `ppcd.py` listings and image words (exe 0.0.2.4).

### Stage start flag
- **vt+0x50 = gimmick base `+0x80` bit 0** (`0x82372628`; slots +0x50..+0x5c are the base `0x82372628` / `0x82372690` / `0x823726f8` / `0x82372760` in the vtables of the base `0x821e5720`, gearobj `0x821e64c0`, gear0 `0x821e65c0` and of every other class listed at the end of this pass, checked 2026-12-05). The base ctor `0x823722d8` sets `+0x80` = 1; the only writer that clears bit 0 is vt+0x5c `0x82372760` (no direct `bl` callers; nothing sets it again).
- vt+0x5c is called for **every object of the gimmick list** `[0x8291d8fc]+0x14` by `0x8247c3b0` (which then broadcasts the enemy stage start vt+0x54, FACTS Gergoth wake), and `0x8247c3b0` has one caller: the stage flow `0x82479998` **state 10**, the frame the intro camera ends, where the stage flags become `& ~0x60 | 0x40` (the stage clock starts, FACTS "Stage clock (flag 0x40)"). So vt+0x50 is true from the object's creation until **the stage start** and false for the rest of the stage: not a pause and not a load flag.
- The other base bits (same lock-guarded word): bit 1 = loaded (set by the Init slot vt+0x60 `0x823727c8`, read by vt+0x54 `0x82372690`); bit 2 with counter `+0x84` = the lock of messages 0x20b / 0x20c (vt+0x64 `0x82372830` sets the bit and counts up, vt+0x68 `0x823728a8` counts down and clears it at 0; read by vt+0x58 `0x823726f8`). vt+0x4c `0x823725b8` = alive byte `+0x15` and the stage manager running.
- gearobj Draw `0x82392fc8` passes `play = (vt+0x50 == 0)` to `0x823d31c8` in r8; it reaches the anim clock `0x823d3330` as its mode (r6, kept across the leaf `0x825c01b8`): mode 1 advances `+0x68 += speed x dt` (loop at the end, sprite `+0x1c`), mode 0 leaves the clock alone. The clock starts at 0, so **before the stage start every gearobj shows the first frame of its anim**, and from the stage start it plays.
- gear0 Update state 1 waits for the same flag: the loop SE 0xf8 and the turning (radius types: the step flag `+0xc` bit 1; others: state 2) **begin at the stage start**.
- Godot: `GimmickGearDeco` plays at once (`g.play(n)` in `add_to`), `GimmickGear` starts the loop SE in `add_to` and turns from the first update. Fixes 8-10.

### Table order
- gearobj file byte 0 -> pointer table `0x821d6950` = {`0x821e6494` "data/gimmick/gearobj/p_gear00.opd", `0x821e6470` ".../p_gear01.opd"} (Update `0x82392eb8`: `PTR[byte 0]`); depth `[0x829225b4]` when byte 0 == 0 else `[0x829225b0]`. Godot (`typ < 4` -> p_gear00) matches.
- gear0 file byte 1 -> pointer table `0x821d6910` = {`0x821e6598` p_gear0, `0x821e6578` p_gear1, `0x821e6558` p_gear2, `0x821e6538` p_lgear0} (Load `0x82393358`); rows `0x821d6920` as in the table above. Godot `TYPES` matches.

### Godot fix list (Pass 2; Sonnet): 8-11 BUILT 2026-12-05 (godot 81dc322, gear_test)
8. **(built 2026-12-05, 81dc322: StageObjects.on_stage_start(callable) + _check_stage_start() / begin_stage(); gimmicks opt in with their stage_start)** **Shared stage-start hook** (the exe's `0x8247c3b0`): when `Hud.timer_started` first turns true (stage flow state 10; online clients get it from the host clock, solo without an intro camera at once), `StageObjects` calls `stage_start()` on every gimmick node that has the method, once per stage. Put it where the stage already watches the HUD, not in each gimmick. Test (`tests/gimmicks/gear_test.gd` or a new `stage_start_test.gd`): a stub gimmick gets exactly one `stage_start()` call, after the intro, not before.
9. **(built 2026-12-05, 81dc322)** `gimmick_gear_deco.gd`: build the sprite on its anim's first frame and **do not play** until `stage_start()`; then `play(n)` (looping as now). Test: before the hook frame 0 and not playing; after it playing.
10. **(built 2026-12-05, 81dc322)** `gimmick_gear.gd`: start the loop SE 0xf8 and the turning / rider step in `stage_start()` instead of `add_to` / the first update (angle stays 0 until then; the one-way collider exists from the load, as the region slot registers it once). Test: no SE and angle 0 before the hook; SE handle valid and angle advancing after it; SE still stopped in `_exit_tree`.
11. **(built 2026-12-05, 81dc322)** Comments: `gimmick_gear_deco.gd` line 11 "26 has no anim in the two files (INFERRED)" -> "26 reads the float at 0x821d6a50 as its path pointer (broken load), 27 is skipped; neither is placed (docs gearobj.md Pass 2)".
Other classes whose docs read vt+0x50 (all with the base slot: Rock `0x821e7270`, PushBox `0x821e71f0`, switch `0x821e7658`, enemySwitch `0x821e6118`, ceilingGuillotine `0x821e6b80`, guillotine `0x821e7158`, firePillar `0x821e6270`, magnetHook `0x821e68e8`, moveFloor `0x821e6a80`, opdObject `0x821e6fd8`, candle `0x821e5ba8`, rotateNeedle `0x821e7320`, survivalItem `0x821e75d8`, SearchLight `0x821e8178`) use the same hook (all converted 2026-12-06, godot 3d34b87, `stage_start_gate_test`): roadmap M4/09 "Gimmick stage-start gate".

Read against the original side by side 2026-12-27 (M8/06): updates `0x82393570` / `0x82392eb8`, step `0x823934e0`, region slot `0x823933d8`, draws `0x82393708` / `0x82392fc8` in raw code: same as ours (nothing turns before the stage start, loop 0xf8 at the gear from then on, only the 48 and 104 px gears carry; layer 2).
