# piano (level object): walkable piano keyboard, melody puzzle (00_01)

Gimmick class `piano` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823b75f0`, name fn `0x823b75e0`. **RE (Opus, 2026-11-13): complete except two draw details (Open)**; built 2026-11-14 (fix list below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_01 object 61 at (0, 0) (both sets), one param: **p0 = 0x000E0001 = the reward item** (packed {category 0xE, index 1} -> item id `0x821d4878[0xE]` + 1 = **0x1c9a (7322)**, same packing as treasureBox / setItem). Its keyboard is hard-coded at x 1840 (0x730), y 1552..1584.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_piano.gd` (solid white-key top + six one-way black key boxes, per-key press / release 0.05 s, note SE at (key x + 1840, 1584), last-8-notes melody check, reward item 7322 at (2162, 1400) + SE 0x174 once, `net_vars_applied` for guests), registered in `stage_objects.gd`; test `tests/gimmicks/piano_test.gd`, render `tests/tools/piano_render.gd`. Draw lanes read and built 2026-11-16 (fix 6). **Wrong (read 2026-12-05):** the black key boxes sit at y 1547 + sink in Godot; the exe registers them once at **y 1505** (`int(1547 - 42)`, static): fix 7. The player contact = standing on the surface row (STAGES.md "Room-object contact 0x204"). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c`, `QF.py` (`0x823b88f0`) and `default.pe` tables (exe 0.0.2.4).

**Routines** (vtable `0x821e7d28`, create `0x823b75f0` -> ctor `0x823b7648`): +0x00 dtor `0x823b7790`; +0x08 Load `0x823b78b0` (texture `data/gimmick/piano/pianokey.dds` 128 x 64, `dchd_default`, the 16 key records); +0x0c `0x823b79a8`; +0x10 region slot `0x823b79f0`; **+0x14 reward step `0x823b7d60`**; +0x1c Update `0x823b7de0`; +0x24 Draw `0x823b7ed0`; +0x40 message handler `0x823b83b0`; +0x48 Init `0x823b7878` (listing: p0 -> item id `+0xe8` when p0 != 0); **+0x74 online receive `0x823b8458`**. Helpers: contacts -> keys `0x823b86e8`, key steps `0x823b8480`, note + melody check `0x823b88f0`, online send `0x823b8b00`, queue clear `0x823b85a0`.

**Keys** (table `0x821d4c88`, 16 records {type, SE, x offset}; per-key record of 0x24 B from `+0xe8`: index, clock, state, type, SE, x, depth (1 = up), stood-now / stood-last bytes):
| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| type | black | black | black | black | black | black | white | white | white | white | white | white | white | white | white | white |
| note (SE) | C#3 0x1c2 | D#3 0x1c3 | F#3 0x1c4 | G#3 0x1c5 | A#3 0x1c6 | C#4 0x1c7 | B2 0x1c1 | C3 0x10a | D3 0x10b | E3 0x10c | F3 0x10d | G3 0x10e | A3 0x10f | B3 0x110 | C4 0x111 | D4 0x1c8 |
| x offset | 120 | 200 | 312 | 384 | 456 | 568 | -0.5 | 64 | 127.75 | 192 | 255.75 | 320 | 382.75 | 447 | 511.25 | 576 |
(SE names `SE_GM_PIANO_<note>`.)

**Collision (region slot `0x823b79f0`, once)**: a **solid** room object (kind 3) **(1840, 1552) .. (2480, 1568)** (`0x821f94e0` = 1840, `0x821f94d0` = 1552, + 640 x 16) = the white keys' top; and for each of the six black keys a **one-way** room object (kind 1) **(int(x off + 1830), int(1547 - y base)) .. (+20, +16)** (`0x821dfe4c` = 1830, `0x821dfe48` = 1547) with y base = the key record's word 8 = **42** for black keys, so **y 1505 .. 1521** (corrected 2026-12-05, "Black-key boxes"); cell room of (0x730, 0x610).

**Contacts -> keys (`0x823b86e8`, each update)**: every 0x204 contact (message handler: {sender, point, room-object id} queue `+0x344`) on a black key's room object marks that key; a contact on the solid base marks **white key 6 + (point x - 1840) / 64** (64 px columns). Each key keeps last frame's mark.
**Key steps (`0x823b8480`)**: up (0) -> newly stood on -> pressing (1): depth = 1 - 20 t, at 0.05 s -> down (2) and **note** (`0x823b88f0`); down: left -> releasing (3): depth = 20 t, at 0.05 s -> up. So a note plays once per press (standing still does not repeat it).
**Note (`0x823b88f0`)**: SE of the key at (key x + 1840, key y + 1584); until solved the key index joins the history queue `+0x364`; **when the last 8 notes equal the melody table `0x821d4c64` = keys 10, 4, 11, 10, 1, 10, 4, 11 = F3, A#3, G3, F3, D#3, F3, A#3, G3**, solved `+0xec` = 1 (the queue drops its oldest entries on a mismatch, so any run of those 8 notes counts).
**Solve (Update + reward step)**: solved -> `+0xed` = 1, reward step on, online (mode F) one relay **0x214** (`0x823b8b00`, with the local network id); reward step: **item 0x1c9a dropped at (2162, 1400)** (`0x82377e78(0x872, 0x578, item, 1)`) and **SE 0x174 `SE_GM_ELEVATOR_BELL`** there, once. Other consoles: vt+0x74 packet kind 0xc -> solved (and no relay back).

**Draw (`0x823b7ed0`)**: one 64-vertex item of 16 quads from `pianokey.dds`, layer 2, flags `|= 4 | 0x5c0`, depth static `0x82923e68`: white keys texture u 0..64 / v 0..(64 - drop) / 64, visible height 64 - drop with **drop = (1 - depth) x 34**; black keys u 64..90, v 18 / 64 .., height 46 - (1 - depth) x 9; key x from the table.

**Hit and break**: no hurt region; **not breakable**. **Save**: nothing saved (the reward drops again after a restart).

### Draw lanes (Opus batch 2, 2026-11-16, CONFIRMED from `0x823b7ed0` listing `0x823b8170..0x823b82e0` + projx decompile + Load `0x823b78b0`)
Key record (9 words, from `+0xe8`; key k at `+0xe8 + 0x24 k`): word 6 = type (1 = **black** (note: the table's "black" rows are type 1), else white), word 7 = x offset (float), word 8 = **y base: 42.0 for black keys, 0.0 for white** (Load: `-(type == 1) & 0x2a`), word 9 = depth (1.0 up). Object matrix translation = (1840 - cam, cam - **1584**): render y is up, so a vertex (vx, vy) lands at world (1840 + vx, **1584 - vy**) (same convention as shutterV).
- **White key** (types != 1): x from **its own x offset to the next record's x offset** (key 15: x + 64), so adjacent keys touch with no gap and the widths follow the table: keys 6..15 = 64.5, 63.75, 64.25, 63.75, 64.25, 62.75, 64.25, 64.25, 64.75, 64.0 (x -0.5 .. 640). Texture u 0..64 (of 128), v 0..(64 - drop)/64 (top of the picture cropped as it sinks). Vertex y: bottom 0, top **64 - drop**, drop = (1 - depth) x **34**. World: y 1584 down to **1520 + drop**.
- **Black key** (type 1): x = x offset **-13 .. +13** (26 wide, centred), texture u 64..90, v 18/64 .. 1 (bottom rows 18..64 = 46 px). Vertex y: bottom **42**, top **42 + 46 - drop**, drop = (1 - depth) x **9** (`0x821bd820`). World: y 1542 down to **1496 + drop**.
- Colour white (0xffffffff x 4 per quad), layer 2, flags `|= 4 | 0x5c0`, depth `[0x82923e68]` = **20262.145** (runtime-global emulation as in [gearobj.md](gearobj.md) "Runtime depths"; larger = nearer; the fg tiles are at 15065.5, so the keys are in front of the tiles, behind the candles of 20524.3).
- Alignment (exe values, 2026-12-05): the white picture spans 1520..1584 while the white collider top is y 1552 (the player stands 32 px below the picture top, as on a 3/4-view keyboard); the black picture spans 1496..1542 and its collider top is **1505** (9 px below the picture top = the full black sink), not 1547 (the old note read the box y wrong).

### Black-key boxes (Opus, 2026-12-05; `ppcd.py` + `vmx128.mjs` listing `0x823b7b6c..0x823b7d48` (region slot `0x823b79f0`), Load `0x823b78b0`; CONFIRMED)
- Load writes each key record (stride 0x24 from `+0xe8`): `+0x10` index, `+0x14` SE, `+0x18` type, `+0x1c` x offset, **`+0x20` y base = 42 when type == 1 else 0** (`addi -1; addic -1; subfe; and 0x2a`), `+0x24` depth 1.0.
- The region slot loop (r31 = obj + 0xe4, 6 passes = keys 0..5, the type-1 "black" keys) loads `f13 = [r31 + 0x20]` = **x offset** and `lfsu f0, 0x24(r31)` = **y base (42)**, then `x0 = int(x + 1830)` (`0x821dfe4c`), **`y0 = int(1547 - 42) = 1505`** (`0x821dfe48`), `x1 = x0 + 20`, `y1 = y0 + 16` (vector adds of `0x821f8990` 20 and `0x821f89f0` 16), kind 1 (one-way) via `0x82372cf8`. The depth word is not read: the boxes **do not move** when a key sinks (only the picture sinks). After the loop the slot clears `+0xc` bit 0 (the request bit of the gate vt+0x54, as in the other gimmicks' one-shot collider registration).
- So the six black keys are one-way platforms **47 px above the white keys' solid top** (1505 vs 1552): a player reaches them by jumping, not by walking across the white keys. Godot put them at 1547 + (1 - depth) x 9; built static at 1505 2026-12-05 (fix 7).

**Godot fix 7 (BUILT 2026-12-05, godot 846fea6, `piano_test`; no render with a player on a black key; Sonnet; `gimmick_piano.gd`)**: black key box = `Rect2(int(XOFF[k] + 1830), 1505, 20, 16)` for keys 0..5, static (drop the `(1 - depth) x 9` term; `BLACK_Y` = 1547 - 42); update the header comment lines 7-8 (box y read, not INFERRED). Test: key 0 box = (1950, 1505, 20, 16) both idle and pressed; a player standing at feet y 1505 on it presses key 0 (C#3 0x1c2). Render the keyboard with a player on a black key.

### Open (roadmap M4/09)
- Nothing unread in the draw or the colliders (black-key box y read 2026-12-05: fix 7).

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_piano.gd`)
1. `StageObjects`: `piano` -> reward item from p0 (packing as setItem), keyboard at x 1840, y 1552.
2. Collision: solid white-key top (1840..2480, 1552..1568), six one-way black-key tops (x off + 1830, 20 x 16).
3. Keys: press when a body starts standing on a key (white by 64 px column, black by its platform), 0.05 s press / release, note SE at (x + 1840, 1584); history of the last 8 notes vs F3 A#3 G3 F3 D#3 F3 A#3 G3 -> drop item 0x1c9a at (2162, 1400) + SE 0x174 once.
4. Draw keys sinking (white 34 px, black 9 px) from `pianokey`.
5. Tests: the melody solves it (with wrong notes before), standing still does not repeat a note, reward once. Render: idle, a pressed white / black key.
6. **(built 2026-11-16, piano_test + render looked at)** (from the draw read, section "Draw lanes") Draw lanes: white key k quad x = XOFF[k] .. XOFF[k+1] (key 15: +64), world y = 1520 + sink .. 1584, texture u 0..64, v 0..(64 - sink); black key x = XOFF -13 .. +13, world y = 1496 + sink .. 1542 (sink 9 x (1 - depth)), u 64..90, v 18..64; sink = (1 - depth) x 34 white; draw depth 20262.145 in layer 2. Today `gimmick_piano.gd` draws white 64 wide from y 1552 down and black from `BLACK_Y`: re-anchor to these lanes and update the INFERRED header comment (line 7). Test: quad rects of keys 6 / 14 / 15 and a black key, idle and pressed.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (built 2026-11-14)
- [x] 3. State machine (built 2026-11-14)
- [x] 4. Collision (built 2026-11-14; black-key box y corrected 2026-12-05 to a static 1505: fix 7 built, `piano_test`)
- [x] 5. Interaction (built 2026-11-14: standing on a key presses it, melody puzzle)
- [x] 6. Hit and break (RE done: no region, not breakable)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (lanes read 2026-11-16 and built: white x = own offset .. next offset, black +-13, y bases 0 / 42, drops 34 / 9, depth 20262.145)
- [x] 9. Sounds (built 2026-11-14: note SEs + 0x174)
- [x] 10. Save / persistence (built 2026-11-14: none saved; the solved flag syncs through the gimmick var resync)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (built 2026-11-14: test green, render looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Draw depth `[0x82923e68]` = 20262.145 (runtime-global emulation as in gearobj.md "Runtime depths"): shipped = keys above the fg tiles, behind the candles (z via `DrawOrder`).
    - Black-key boxes y 1505 (corrected 2026-12-05, fix 7), static, and white-key / black-key draw lanes (fix 6): CONFIRMED, shipped as read; reward item 0x1c9a at (2162, 1400) + SE 0x174 once; the reward drops again after a restart (nothing saved).
    - Online: shipped = `net_vars_applied` for guests, the exe's 0x214 relay is a host-relayed Godot event (M5/30).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Piano`** (11 rows incl. 2 dtors): Initialize (3, 1448 B) -> Xenon +0x08 Load (`pianokey.dds`, the 16 key records; `initTexture`, `releaseTexture`); Terminate (4) -> +0x0c; PreUpdate (5, 2356 B) -> +0x10 region slot (solid base + six one-way black boxes); **UpdateSerial (6, 204 B) -> +0x14 reward step**; PostUpdate (8, 1444 B) -> +0x1c Update (`updateKey` 1188 B = key steps `0x823b8480`, `checkFootQue` / `clearFootQue` = contacts -> keys `0x823b86e8`); Draw (10, 2096 B) -> +0x24 (16 quads); ReceiveMessage (17, 3956 B) -> +0x40 (0x204 contacts); SetParameter (19) -> +0x48 Init (p0 item); **NetReceiveMessage (30) -> +0x74 online receive** (kind 0xc). Helpers: `pushKey(KeyInfo const&)` (4828 B) = note `0x823b88f0` (SE + the last-8 melody check); `notifySuccess()` = the 0x214 relay. Child / message class: `GimicPianoSuccessMsg` (dtors only). Godot `gimmick_piano.gd` (key press / release 0.05 s, melody queue, reward + SE once, `net_vars_applied`) lines up.
  - [x] c. More the demo can give for this file: names: `pushKey`, `updateKey`, `checkFootQue`, `notifySuccess`, `GimicPianoSuccessMsg`. Ghidra reads of `pushKey` (4828 B, melody table / history queue) and `ReceiveMessage` (3956 B) are optional named cross-checks of the melody rule (last 8 notes = keys 10, 4, 11, 10, 1, 10, 4, 11); the Xenon values are already CONFIRMED.
  - [x] d. Xenon static initialization confirms draw depth 20262.145 at `0x82923e68` (see the runtime depth table in [FACTS](../FACTS.md)).

Read against the original side by side 2026-12-27 (M8/06): region slot `0x823b79f0`, update `0x823b7de0`, key steps `0x823b8480`, contacts `0x823b86e8`, draw `0x823b7ed0` in raw code: same as ours.
