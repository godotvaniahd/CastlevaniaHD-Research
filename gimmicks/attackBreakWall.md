# attackBreakWall (breakable wall)

Class index 14, create `0x8237b4a8`, ctor `0x8237b500`, vtable `0x821e58a0` (exe 0.0.2.4). Init `0x8237b750`, load `0x8237b980` -> texture `0x8237c700`, unload `0x8237b9d8`, per-frame `0x8237ba10`, update `0x8237bc68`, draw `0x8237c278`, vt+0x74 `0x8237c6c8`, break notify `0x8237c9b0`. CONFIRMED unless tagged.

## set.dat params (3 to 9 u32)
| p | field | meaning |
|---|---|---|
| p0 | +0xf0 | texture set; > 0 uses a stage-specific prefix (`0x8259b9c0`) |
| p1 | +0xf4 | wall picture: texture `data/gimmick/bwall/bwall%02d_%02d.dds` (p0, p1) |
| p2 | +0x10c | item dropped when broken, id = BASE[hi] + lo (table `0x821d4878`, as enemy drops); 0 = none |
| p3..p6 | +0x104.. | optional rect (x0, y0, x1, y1) relative to the snapped position; else the texture size |
| p7 | +0x1b4 | optional draw layer: 0 -> 0, 1 -> 2 (BG), else 5 (FRONT); default 5 (corrected 2026-11-14) |
| p8 | +0x1b8 | optional draw depth (f32); default `[0x82921980]` (corrected 2026-11-14) |

Position snapped down to 16 px. Chapter 1 (3 params each): (1232,1872) p1 0 item 0xd0035 (id 2374); (1792,528) p1 1 item 0xd0035 (2374); (3584,864) p1 2 item 0xd0017 (2344); (2288,1296) p1 3 item 0xd0018 (2345). Category 13 (ids 2321..7320) meaning GAP.

## Godot
Built: `GimmickBreakWall` (`godot/gimmicks/gimmick_break_wall.gd`, in `StageObjects.candles`; collision = tile type 3 cells written into the stage grid, 0 at the break), cool-down from the attacking region's re-hit time, power-0 hits, grid debris (stand-in motion), item pickup on the break, dust, reveal rings (size 14 + 2 sin), draw layer / depth from p7 / p8. Tests: `break_wall_test`, `world_sync_test`. Render: `godot/tests/tools/break_wall_render.gd`.

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged. Earlier notes (dust, reveal, item) checked and kept.

### Routines (vtable `0x821e58a0`, ctor `0x8237b500` on the gimmick base)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x8237b650` | free | node free | FAITHFUL |
| +0x08 | Load `0x8237b980` | texture `bwall%02d_%02d.dds` (`0x8237c700`) | `add_to` | FAITHFUL |
| +0x0c | Unload `0x8237b9d8` | base unload | - | FAITHFUL |
| +0x10 | region slot `0x8237ba10` | collision cells (below), reveal flag (Peeping Eye), item spawn in state 3 | `add_to` / `step` / `_spawn_item` | FAITHFUL (fix 1 built 2026-11-14; 2026-12-05 re-read: x snap = fix 13) |
| +0x1c | Update `0x8237bc68` | states 0..5 (below) | `take_hit` | FAITHFUL (fix 2-4, 7-11 built) except the dust puff layout (fix 12) |
| +0x24 | Draw `0x8237c278` | wall quad + debris draw `0x8237abc0` | `Sprite2D` | FAITHFUL layer / depth (fix 5 built); quad origin with a p3..p6 rect = fix 14 |
| +0x40 | base message handler | - | - | n/a |
| +0x48 | Init `0x8237b750` | params (table above) | `add_to` | FAITHFUL (p7 / p8 unused: fix 5) |
| +0x74 | online receive `0x8237c6c8` (listing) | kind 6 while unbroken and unsent: broken `+0x124` = 1, sent `+0x125` = 1 (the next update breaks it) | world events "hit" | FAITHFUL (host relay) |

Helpers: setup `0x8237c820`, dust `0x8237cc78`, break notify `0x8237c9b0`, reveal draw `0x8237ced0` (centre marker `0x8237d008`, three rings `0x8237d290`), grid debris `0x82379c78` / step `0x8237a8f8` / free `0x8237a858` / draw `0x8237abc0` (emitter at `+0x128`, ctor `0x82379a78` with callback `0x8237cb40`).

### Spawn and data (Init `0x8237b750`)
- Position = placed (x, y) floored to 16 px (`+0xe8 / +0xec`); p0 / p1 texture; p2 item (BASE[hi] + lo, 0 = none).
- p3..p6 (param block > 0x1b bytes, only when x0 < x1 and y0 < y1): rect `+0x18c..+0x198` = position + (x0, y0) .. position + (x1, y1), wall point `+0x104 / +0x108` = position + the rect centre (integer halves); else from the texture (setup `0x8237c820`).
- **p7 / p8 (param block > 0x23 bytes) = draw layer and depth** (corrected 2026-11-14; were read as debris values): layer `+0x1b4` = p7 0 -> layer 0, 1 -> **2 (BG)**, else **5 (FRONT)**; depth `+0x1b8` = p8 (f32). **Defaults (ctor): layer 5 (FRONT), depth `[0x82921980]`** (runtime global). The four reveal-marker records `+0x1bc..` copy (layer, depth). Data: 26 walls with p0 4 have p7 1 / p8 20000.0 (BG, depth 20000); every other wall (3 or 7 params) draws in FRONT.
- Hit counter `+0x19c` = 3, cool-down `+0x1a0` = 0.

### State machine (Update `0x8237bc68`, state `+0xe4`)
- **0**: texture ready -> setup, Init slot, collision request `+0x1ac` = 1 -> 1. **1**: -> 2 when ready.
- **2 (standing)**: reveal markers (`0x8237ced0`). Cool-down > 0: count down by dt. Else, while unbroken, the region list `+0x184` is queried against **mask 1** (player attacks / shots; test query 0x40000001 first): a hit -> push vector `+0x1a4 / +0x1a8` (the hit's push vector, else the box-centre difference, as the candle), **cool-down = the hitting region's re-hit time (hit record `+0x1c`), 0.5 s if <= 0**; hits - 1; still > 0 -> dust + **SE 0xfd** at the wall point; 0 -> broken `+0x124`. Broken (hit or network): reveal markers freed, **grid debris** `0x82379c78(depth [0x82921980], texture, rect min, rect max, cols ((w + 15) >> 4) + 1, rows ((h + 15) >> 4) + 1, kind 5)`, break notify (online packet **0x20f** once, **0x209 to every child**), collision request `+0x1ac` = 2, **SE 0x102** at the wall point -> 3.
  - Built 2026-12-24 (GIM-4): walls and candles take the push from the attack itself (`GimmickCell.note_attack` / `noted_push`: swing = facing, shot = velocity, zero = centre - attack box centre); before that Godot used the player's feet, so wall debris flew upwards. A hit relayed from another console still uses the player's place (the original's 0x20f packet carries the vector; online, not built).
- **3**: -> 4 (region slot: the item `0x82377e78(wall point, item, 0)` while objects are enabled). **4**: debris step `0x8237a8f8(dt)` until done -> free -> 5. **5**: dead flag `+0x16`, `+0xe` = 0 (removed).

### Collision (region slot `0x8237ba10`)
On a request (`+0x1ac` 1 or 2) every 16 px cell of the rect is written into the stage collision grid by `0x823c21a8` with **tile type 3 (solid) for 1, 0 (empty) for 2** (listing `0x8237ba94..0x8237bac4`), then the request is cleared. So the wall is part of the tile grid (blocks players, enemies and anything that tests the grid) until it breaks.

### Effects
- **Dust on a non-breaking hit** (`0x8237cc78`, decompile + listing, CONFIRMED 2026-12-05): two calls of the shared puff line `0x82372ef0(along 0.2, across 0.8, A, B, 4)` (f1 = `0x82103d38` 0.2, f2 = `0x821c497c` 0.8; line rule in [ceilingGuillotine.md](ceilingGuillotine.md) "Dust") over the **picture box** = position `+0xe8 / +0xec` (snapped) and the **texture size** `+0xfc / +0x100` (setup `0x8237c820` always writes the texture size there, also when p3..p6 give a rect). With (x, y, w, h) that box: line 1 from (x + 0.2 w, y + 0.2 h) to (x + 0.8 w, y + 0.8 h), line 2 from (x + 0.2 w, y + 0.8 h) to (x + 0.8 w, y + 0.2 h): an **X of 8 puffs**, 4 per diagonal, spacing s = |B - A| / 3, each moved rand(-0.2, 0.2) x s along its diagonal and rand(-0.8, 0.8) x s across it. Each puff `0x82372d80`: p_com00 anim 0x21 via `0x8222dd18`, life frand(0.5, 1.5), start scale frand(0.5, 0.8), end scale start + frand(0.2, 1.0), rise frand(2, 16) px/s, colour 0xccccccff, depth 65535 (`0x821df724`), layer 5 (values as built; only the positions differ: fix 12).
- **Grid debris** (`0x82379c78`, partly read): a (cols + 1) x (rows + 1) vertex grid over the rect; inner vertices are jittered by frand(-0.4, 0.4) x the cell size (`0x821dfbd0` / `0x821c06c4`), each with its texture UV; direction from the push vector (zero -> a default vector). The piece shapes / motion / life in the rest of `0x82379c78` and the step `0x8237a8f8` are **not read** (open).
- Reveal markers (Peeping Eye equipped, earlier notes): marker objects `0x82234c70`, the centre one built with 14 (`0x821da734`) and depth + 200, the three rings with 12 (`0x821c0328`) and depth + 100 (`0x821c4464`); base depth = `[0x82921998]`, or the wall's depth when the wall is in layer 5 and that is larger. Centre: size = 14 + 2 sin(phase) (`0x821d8f38` = 2; Godot uses 0.5), alpha 192 + 48 sin(phase + pi / 4), second colour alpha 64 + 48 sin(phase + pi / 4); 1.2 s cycle, rings staggered -0.4 s. Marker sprite sheet (class `0x82234c70`, anim 5) not traced.

### Draw (`0x8237c278`)
While unbroken: one quad of the wall texture at the snapped position `+0xe8 / +0xec` with the **texture size** (`+0x8` / `+0xa` of the texture record; the p3..p6 rect does not move or resize the picture, re-read 2026-12-05), **layer `+0x1b4` (default 5 FRONT), depth `+0x1b8`**, blend word `0x82931b4c` with `|= 0x1c0` (alpha test / Z off, EFFECTS.md "Blend modes"); then the debris draw every frame.

### Sounds
0xfd `SE_GM_KUZUREYUKA_START` on each non-breaking hit, 0x102 `SE_GM_KABE_KOWARERU` at the break (both at the wall point).

### Save / persistence / online
Nothing saved; broken for the rest of the stage. Online: 0x20f once from the breaking console; the receiver breaks it the same way (debris, SE, children, its own item pickup).

### Open (roadmap M4/09)
- Read 2026-11-16 (see "Grid debris emitter RE"): piece build / motion / life, draw, callback, marker class, depths. Read 2026-11-16 (batch 5, "Disc colours + debris puff"): the disc colours and the puff. Nothing left open in this class's exe reads.

### Grid debris emitter RE (Opus, 2026-11-16)
CONFIRMED from `re/xe_decompiled.c` + listings (exe 0.0.2.4) unless tagged. Emitter object at the wall `+0x128` (ctor `0x82379a78`, callback `0x8237cb40`, vtable `0x821e5860`); the break (`0x8237c278` state 2 -> 3) calls build `0x82379c78(depth [0x82921980], emitter, texture, rect, uv rect, cols, rows, 5, push vector)` then the online notify `0x8237c9b0` and **SE 0x102** at the wall point.
- **Emitter parameters (ctor)**: spread half-angle `+0x2c` = **pi/6 (30 deg)** (`0x821d7a9c`), speed range `+0x30` / `+0x34` = **80 .. 200 px/s** (`0x821d64d0`, `0x821d7aa4`), spin range `+0x38` / `+0x3c` = **2 pi .. 3 pi rad/s** (`[0x828f7478]` / `[0x828f747c]`), **gravity `+0x40` = 250 px/s^2**, **fade start `+0x44` = 3.0 s**, **fade length `+0x48` = 0.5 s**, **max life `+0x4c` = 5.0 s**, `+0x50` = 5 (the build's last parameter), timer `+0x14`, piece total `+0x18`, dead count `+0x1c`, piece list `+0x24`.
- **Build `0x82379c78`**: cols = (w + 15) / 16 + 1, rows = (h + 15) / 16 + 1 over the wall rect (the break passes the wall rect `+0xe8..`, uv rect (0, 0)-(1, 1)); vertex grid (cols + 1) x (rows + 1) of {x, y, u, v}, **inner vertices jittered independently in x and y by frand(-0.4, 0.4) x |cell size|** (outer ring stays on the rect), u / v = the vertex's fraction of the rect over the uv rect (absolute value). One **piece per grid cell** (cols x rows, 0x60 B each): flag byte +0 = 1, **spin rate +4 = frand(2 pi, 3 pi)**, angle +8 = 0, **alpha +0xc = 1.0**, centre +0x10 / +0x14 = the **mean of the four vertices**, velocity +0x18 / +0x1c, four local vertices (vertex - centre; x, y, u, v) at +0x20 (top-left), +0x30 (bottom-left, i.e. (i, j+1)), +0x40 (bottom-right), +0x50 (top-right). **Velocity = the unit direction rotated by frand(-30 deg, +30 deg) x frand(80, 200)**; the direction = the normalised push vector, or **(0, +1) (straight down, y down) when the push vector is zero** (the default). Every piece gets its own angle and speed.
- **Step `0x8237a8f8(dt)`** (wall state 4): timer += dt; alive pieces: angle += spin x dt (wrapped to 0..2 pi); **new centre = centre + velocity x dt, then velocity y += 250 x dt** (y down); **if the stage tile at (centre + velocity x dt) has `(tile & 3) != 0` (`0x823c31d8`, any solid / one-way type bit) the piece dies** and the callback spawns a small puff at its centre (generic effect `0x8222dd18` = p_com00 anim 0x21, scale 0.5 -> 1.5 with a 0.5 s fade (mode 5), colour `0xccccccff`, rising 4 px/s: batch 5); **from t = 3.0 s the alpha = 1 - (t - 3.0) / 0.5** (all remaining pieces are removed without a puff when it reaches 0); the emitter returns "running" until every piece is dead or t >= 5.0 s, then the wall frees it (`0x8237a858`) and goes to state 5.
- **Draw `0x8237abc0`** (the wall draws it every frame, also while the wall stands): per live piece the four local vertices **rotated by the angle** (`0x82239170` rotation matrix), placed at the centre relative to the camera (camera position `[0x8291cfac]` / `[0x8291cfb8]`, zoom `[0x8291d9b8] + 0x298`), the wall texture, vertex colour white with **alpha byte = alpha x 255**, depth = `[0x82921980]`... (the wall's own layer / depth `+0x1b4` / `+0x1b8` when set).
- **Depth globals** (static-init chain, emulated; shared notes `runtime_depth_globals.txt`): `[0x82921980]` = **20000.0**, `[0x82921998]` = **25000.0**.
- **Marker class `0x82234c70`** is **not a sprite**: it is the ctor of a generic **vector disc effect** (vtable `0x821e0f00`: size `+0x3c` = 14 / 12, depth `+4`, colour words `+0x40` / `+0x58`, draw `0x82235de0` -> `0x82235a20`: a **triangle strip circle with N segments**, N from `0x822359a8(radius)`, angle step 2 pi / N, no texture). So the reveal markers are filled circles (centre disc 14 + 2 sin px, three rings), no "anim 5" sheet. (Disc colours: centre `+0x58` yellow, rim `+0x40` white, batch 5.)

**Godot fix list (Sonnet; `gimmick_break_wall.gd`, `_debris`)**:
7. Replace the stand-in motion: per piece velocity = rot(dir, frand(-30 deg, 30 deg)) x frand(80, 200), **dir = normalised push, default (0, +1) down** (replace `DEFAULT_PUSH`), gravity 250 (replace 600), spin = frand(2 pi, 3 pi) rad/s about the piece centre (rotate the polygon), alpha 1 until 3.0 s after the break then linear to 0 at 3.5 s, hard stop 5.0 s; **no per-piece random life** (replace `DEBRIS_LIFE`), the old `vel` formula goes.
8. A piece dies (without fade) when the tile at its next position has `tile & 3 != 0` (use the StageHit tile type bits 0 / 1) and spawns the stage dust puff at its centre; keep the vertex jitter and the grid as built.
9. Marker discs (reveal): draw as **filled circles**, not sprites (no texture); sizes / alphas as in the line above.

### Disc colours + debris puff (Opus batch 5, 2026-11-16; decompile + listing `0x82235de0`, `0x82235a20`, `0x82235900`, `0x8237d008`, `0x8237d290`, `0x8237cb40`, `0x8222dd18`; CONFIRMED)
- **No colour parse**: `0x82235900` is the rim-vertex builder (point at angle a: centre + (cos a x `+0x44`, -sin a x `+0x48`) x radius, z 0, w 1) and stores the colour word **unchanged** into vertex word 7, like `0x82235a20` does for the centre vertex: the disc colour words are vertex colours in the engine's R G B A byte order (low byte = alpha, as the strip colours of treasureBox.md). The draw `0x82235de0` passes `+0x40` and `+0x58`; in `0x82235a20` **the centre vertex gets `+0x58`** (r8 -> r28 -> word 7 of vertex 0) and **every rim vertex gets `+0x40`** (r7 -> r25 -> r8 of `0x82235900`): a triangle-fan disc with a colour gradient from centre to rim.
- **Marker colours** (centre marker `0x8237d008`, rings `0x8237d290`, every frame): `+0x40` = **0xffffff00 | (64 + 48 sin(phase + pi/4))** = **white rim**, `+0x58` = **0xffff0000 | ((192 + 48 sin(phase + pi/4)) & 0xff)** = **yellow centre** (`0x821d6c94` 64, `0x82103bec` 192, `0x821c0324` 48); centre size 14 + 2 sin(phase). So each marker is a **yellow disc fading to a fainter white edge** (the doc above had the two alphas without the colours; Godot draws white discs).
- **Debris puff** (callback `0x8237cb40`, a piece dying on a tile): object `0x8222dd18` = the p_com00-family effect (`0x821e0b7c` group) with **anim 0x21** (`+0x66` = 0x21; the "anim 5" of the old note is the tween mode), parameter block: position = the piece centre, **tween 0.5 s mode 5** (fade out + grow, `0x822338e0`), **scale 0.5 -> 1.5** (`0x82103838`, `0x821c67c8`; ratio 3), colour **0xccccccff** (grey, opaque), **velocity (0, -4)** (rising 4 px/s, `0x821c070c`), kind 0; layer 5 (vt+0x38(5)).

**Godot fix 10-11 (BUILT 2026-11-16, break_wall_test; Sonnet; `gimmick_break_wall.gd`)**:
10. Marker discs: vertex-colour gradient, centre yellow (255, 255, 0) with alpha (192 + 48 sin(phase + pi/4)) / 255, rim white with alpha (64 + 48 sin(phase + pi/4)) / 255 (replaces the white discs).
11. Debris puff: p_com00 anim 0x21 at the dying piece's centre, scale 0.5 growing to 1.5 while fading out over 0.5 s, modulate grey 0xcccccc, rising 4 px/s, layer 5 (replaces the stage-dust stand-in).

**Godot fix 12-15 (BUILT 2026-12-05, godot 922f146, break_wall_test; Opus INFERRED reads 2026-12-05; Sonnet; `godot/godot/gimmicks/gimmick_break_wall.gd`)**:
12. `dust()`: now 8 puffs at uniform random points of `rect()`. Exe `0x8237cc78`: picture box (x, y) = snapped placed position, (w, h) = picture size (not the p3..p6 rect); 4 puffs on each diagonal, A1 = (x + 0.2 w, y + 0.2 h) -> B1 = (x + 0.8 w, y + 0.8 h), A2 = (x + 0.2 w, y + 0.8 h) -> B2 = (x + 0.8 w, y + 0.2 h); puff i (0..3) at A + d (i s + rand(-0.2, 0.2) s) + n rand(-0.8, 0.8) s, d = unit(B - A), n = its normal, s = |B - A| / 3. Keep the puff life / scale / rise / colour. A shared helper for the `0x82372ef0` puff line would also serve ceilingGuillotine fix 3. Test: with randf seeded, every puff lies within 0.8 s of one of the two diagonals, 4 per diagonal.
13. `add_to`: x is not snapped (`int(o.x)`); Init `0x8237b750` snaps x and y alike (toward zero, then x 16; set.dat x are multiples of 16 so far, low). Test: a wall placed at x 1240 sits at 1232.
14. `add_to`: with a p3..p6 rect the picture sprite moves with the rect (`b.position += (x0, y0)`). Exe draw `0x8237c278`: the picture stays at the snapped position with the texture size; only the collision cells, the hit box and the wall point (+0x104 / +0x108 = position + rect centre) use the rect. Keep the node at the rect and offset the sprite by (-x0, -y0) (or keep the node at the position and give `rect()` the offset). Test: a wall with rect (16, 0, 48, 64) draws its picture at the placed position, cells from x + 16.
15. Header comment lines 13-14 are stale ("wall point taken as the rect centre" INFERRED: CONFIRMED by Init; "marker drawn as a white ring": discs since fix 10). Comment only.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_break_wall.gd`) - applied 2026-11-14 (fix 4: stand-in motion, INFERRED)
1. Collision: write tile type 3 into the stage grid cells of the rect at load and 0 at the break (enemies and shots then collide too), instead of (or besides) the `StageMover`.
2. Cool-down = the hitting attack's re-hit time (0.5 s only when it has none); accept power-0 hits.
3. Keep SE 0xfd / 0x102 and the item at the wall point (rect centre) on every console that sees the break.
4. Grid debris on the break (after the Opus read of the open part; until then a stand-in grid of (cols + 1) x (rows + 1) jittered cells of the wall texture that fall and fade).
5. Draw layer / depth: default FRONT (in front of the players), p7 = 1 -> BG band at depth 20000 (the 26 p0-4 walls); reveal centre size 14 + 2 sin.
6. Tests: layer per p7, grid cells solid then empty, cool-down from the attack, power-0 hit counts, online break spawns the item. Render (`tests/tools/break_wall_render.gd`): wall, a dust hit, break.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete; INFERRED rows = fix list)
- [x] 2. Spawn and data (x and y snapped, fix 13 built 2026-12-05) (position, texture, rect, item built; p7 / p8 are draw values: step 8)
- [x] 3. State machine (cool-down = the attack's re-hit time, debris on the break; piece motion / life read 2026-11-16, fix 7-8)
- [x] 4. Collision (tile type 3 cells written into the stage grid, 0 at the break; no mover)
- [x] 5. Interaction (power-0 hits count; cool-down from the attack's re-hit time, 0.5 s without)
- [x] 6. Hit and break (3 hits, item at the wall point, 0x209 to children: built)
- [x] 7. Effects (dust = 2 x 4 puffs on the picture diagonals, fix 12 built 2026-12-05) (dust built; grid debris piece motion / life / fade / terrain death + puff / default direction built 2026-11-16 (fix 7-8); markers drawn as filled discs (fix 9), disc colours + puff READ 2026-11-16 (batch 5): build = fix 10-11, test `break_wall_test`)
- [x] 8. Draw (picture at the placed position, rect only for cells / box / wall point: fix 14-15 built 2026-12-05) (layer / depth from p7 / p8, default FRONT; marker size 14 + 2 sin)
- [x] 9. Sounds (0xfd per hit, 0x102 at the break: built)
- [x] 10. Save / persistence (0x20f break sync, item per console: built as world events)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`break_wall_test`, `break_wall_render.gd`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Item category 13 (ids 2321..7320) meaning (GAP in the spawn table): shipped p2 = item id BASE[hi] + lo from the enemy-drop table `0x821d4878` as set.dat gives it (0xd0035 / 0xd0017 / 0xd0018 in chapter 1), 0 = none, spawned at the wall point on every console that sees the break (`gimmick_break_wall.gd`).
    - Grid-debris piece motion / fade (a stand-in under fix 4 until the 2026-11-16 read, now CONFIRMED values, fixes 7-8 built): 80..200 px/s, +-30 deg, gravity 250, spin 2 pi..3 pi, fade 3.0 s + 0.5 s, 5 s cap, death on tile bits 0 / 1 with a puff; the RNG draws are Godot `randf`, not the exe stream (not 1:1 by design).
    - x snap (fix 13, low): Init snaps x and y alike toward zero then to 16; shipped `int(...)` snap, equal for the shipped placements (all x multiples of 16).
    - Online break: shipped as a host-relayed world event ("hit"), each console runs its own debris / SE / item; the exe sends 0x20f from the breaking console and receives it on vt+0x74 (kind 6). No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::AttackBreakWall`** (31 slots, 9 own rows incl. 2 dtors; override count 7 non-dtor): Initialize (3) -> Xenon +0x08 Load; Terminate (4, `releaseTexture` `0x00326528`) -> +0x0c Unload; PreUpdate (5) -> +0x10 region slot (collision cells); PostUpdate (8) -> +0x1c Update; Draw (10) -> +0x24; SetParameter (19, `0x00331e98`, + `initSetting` `0x0032ad60`) -> +0x48 Init; `NetReceiveMessage` (30, `0x00322224`, 112 B) -> +0x74 (kind 6). Xenon slot N = PS3 slot N + 1 (METHOD.md destructor shift). No `ReceiveMessage` override = Xenon +0x40 base handler (doc row "n/a").
    - Child / effect classes line up with the Xenon helpers: `AttackBreakWall::LightEffect` / `::RingEffect` (`Update` `0x00330468` / `0x00339834`, `Clear`) = the reveal markers (centre disc `0x8237d008`, three rings `0x8237d290`); `TexCrashCtrl::CrashCallBack` (`0x00334288`) = the emitter callback `0x8237cb40` (debris puff); `createHitEffect` (`0x0032e890`, 500 B) = the non-breaking-hit dust `0x8237cc78`; `clearSignalhEffect` (`0x0033f128`) = marker free. Names INFERRED by structure, the Xenon routines already read.
  - [x] c. More the demo can give for this file: a named Ghidra read of `LightEffect::Update` / `RingEffect::Update` (colour / size sin terms) and of the shared `Gimic::TexCrashCtrl` emitter (`Update`, `Parts`) would cross-check the Xenon constants (`0x8237a8f8`, `0x82379c78`) with names; `SetParameter` (596 B) names the p0..p8 decode. No unread value is blocked on it.
  - [x] d. Settled here: nothing new (all marker / debris / dust values are already CONFIRMED from Xenon, CONFIRMED [PS3] needs a directly read compiled table and there is none). Left open (with reasons): item category 13 meaning (a data-table semantic, not a class behaviour; the shipped ids resolve through `0x821d4878` already); online relay design (our netcode choice, M5); RNG stream (exe draws are not reproducible 1:1).

Read against the original side by side 2026-12-27 (M8/06): region slot `0x8237ba10`, update `0x8237bc68`, pieces `0x8237a8f8`, draw `0x8237c278` in raw code: same as ours.
