# candle (level object)

Gimmick class `candle` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x82380e38`, name fn `0x82380e28`. **Checklist RE run (Opus, 2026-11-14)**: every routine read; the drop rules, glow and break sound were already in [ATTACK_AND_CANDLES.md](../ATTACK_AND_CANDLES.md) "2. Candles" (still the reference for the drop tables); this doc adds the state machine, the hit rects, the break pieces / puff, the draw and the online path, and the Godot audit with a fix list. Shared with [candleDlc](candleDlc.md) (own Init only) and [candleRebirth](candleRebirth.md). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_00 (20), 00_01 (20), 00_02 (7), 00_03 (12), 00_04 (70), 00_05 (38), 00_07 (12), 00_08 (29), 00_09 (12), 00_10 (44).
- Hard sets: 00_00 (20), 00_01 (20), 00_02 (7), 00_03 (12), 00_04 (70), 00_05 (38), 00_07 (12), 00_08 (29), 00_09 (12), 00_10 (44).
- Survival sets: -.
- Totals: 264 normal / 264 Hard / 0 Survival. Normal and Hard sets place the same candles (no mode filter in the class).

## Godot
Built: `StageObjects._add_candle` + inner class `StageObjects.Candle` (`godot/stage/stage_objects.gd`), drop `StageObjects._drop` + `Pickup.roll` (`godot/items/pickup.gd`), online through `hit_candle` / `apply_world` (world events, M5/29). **Fix list 1-8 applied 2026-11-14 (Sonnet)**: variant clamp, still frames + mirror, static hit rect list (`hurt_rects()`, `HitCheck.rects_of`), drop point, roll flag bit 0, power-0 hit, glow phase / order, real break pieces (`RockPieces.burst_parts`, one piece per part of frame b3; the baked OPD json needs the `parts` field: re-run `opd2godot.mjs` on old bakes) and the puff (`Candle.puff`). Tests: `tests/gimmicks/candle_test.gd` (26), `tests/stage/candle_glow_test.gd`, `tests/stage/candle_default_sprite_test.gd`, `tests/items/pickup_drop_test.gd`, `tests/characters/spell_candle_test.gd`. Render: `tests/tools/candle_render.gd` (all 51 records standing, then broken). INFERRED left: the mirror axis (the origin), fix 9 (the burst vector direction was read 2026-11-16: candle - attacker, CONFIRMED; only the role of the two query records stays INFERRED).

## RE (Opus, 2026-11-14)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4) unless tagged.

### Routines (vtable `0x821e5ba8`, alloc 0x1c8, create `0x82380e38` -> ctor `0x82380e90` on the gimmick base `0x823722d8`)
| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82381000` | free | node free | FAITHFUL |
| +0x08 | Load `0x823812a0` | OPD: `+0x100` < 0 -> `data/opd/common/p_com00.opd`; else `data/gimmick/candle/dest%02d/p_dest%02d.opd` (`+0x100` twice); the DLC form `p_dest%02d_%02d.opd` (`+0xfc`, `+0x100`, behind the DLC check `0x8259b9c0`) only when `+0xfc` != 0, which the base Init never sets. Glow on (`+0x11c` != 0): texture `data/gimmick/candle/candle_light.dds` -> `+0x1c0`, draw handle `dchd_default` -> `+0x14c`, **start phase `+0x160` = frand(-1, 1) x pi**, alpha `+0x15c` = sin x 0.05 + 0.4 | `Candle.build` | FAITHFUL (start phase frand(-1, 1) x pi) |
| +0x0c | Unload `0x823814a0` | draw handle free + base unload | - | FAITHFUL |
| +0x10 | region slot `0x823814d8` | (a) a pending drop id `+0x164` -> pickup `0x82377e78(drop point x, y, id, 0)` while the object-enable global `0x8291d8fc` is set, then 0; (b) on the break flag `+0x104`: heart-mode decision for the **local player** `0x8245cce8` (below) | `_drop` | FAITHFUL (drop point) |
| +0x1c | Update `0x82381638` | states 0..4 (below) + glow phase | `Candle.take_hit`, `_process` | FAITHFUL (burst vector candle - attacker CONFIRMED 2026-12-06) |
| +0x24 | Draw `0x82381c10` | sprite, glow quads, pieces (below) | `AnimatedSprite2D` / still `Sprite2D` + glow `Sprite2D`s | FAITHFUL |
| +0x28 | base `0x825bd770` | - | - | n/a |
| +0x48 | Init `0x82381100` | set.dat params (below) | `_add_candle` | FAITHFUL (snap helper = fix 9) |
| +0x74 | online receive `0x823821d0` (no .pdata: listing) | packet kind 6 while unbroken: broken `+0xf0` = 1, sent `+0xf1` = 1, burst vector `+0x16c / +0x170` = packet words `+0x18 / +0x1c` | `apply_world("hit")` | FAITHFUL (Godot relays the hit through the host, DECISIONS-style transport) |
| +0x78 | death `0x82382c48` (listing) | dead flag `+0x16` = 1, `+0xe` = 0 (object removed) | `visible = false` | FAITHFUL |
| +0x7c | break hook `0x82382c60` | vt+0x80, then the break sync `0x823829f8` | `broke` signal | FAITHFUL |
| +0x80 | drop decision `0x82382ca0` | drop id -> `+0x164` (below) | `Pickup.roll` | FAITHFUL |
| other | base `0x82372xxx` / stub `0x825f4170` | no hit reaction (+0x30), base message handler (+0x40) | - | n/a |

Helpers: hit-rect build `0x82382268`, break sync send `0x823829f8`, puff `0x82382900`, piece contact callback `0x82382d98`, Gold Ring / Heart Brooch counts `0x82382ba0` / `0x82382af8`; shared piece emitter `0x82378de0` (ctor, here with callback `0x82382d98`) / burst `0x82378fa0` / step `0x823794c8` / free `0x82379428` / draw `0x82379828` ([Rock.md](Rock.md) "Break pieces"); burst emitter `0x82228780` with its default factory `0x8222e090` ([EFFECTS.md](../EFFECTS.md)). Pieces / puff built (2026-11-14).

### Spawn and data (Init `0x82381100`)
- Position `+0xf4 / +0xf8` = placed (x, y). **p0 = snap / group** (`< 3`, else 0): 1 -> y = snapCeil(x, y, 64) `0x82377208`, 2 -> y = snapFloor(x, y, 64) `0x82377178`, 0 -> as placed.
- **p1 = variant**: index inside the p0 group of the 51 x 8 B table `0x821d73f0` (group start / count cached in `0x8291d900` on the first Init); **p1 >= count -> 0 = the group's first record** (not the table's first). Record index -> `+0xe8`.
- Record bytes: b1 -> `+0x100` dest sprite (0xff -> -1 = p_com00), **b2 (signed) -> `+0x114` start anim** (< 0: a still frame, below), **b3 (signed) -> `+0x110` break-piece frame** (< 0: puff instead of pieces), **b4 -> `+0x118` (bit 0: keep box 0 as a hit rect when the frame has several boxes; bit 1: mirrored)**, b5 -> `+0x11c` glow quad count, b6 -> `+0x120` glow half size, b7 -> `+0x124` break sound.
- **p2 = drop flags `+0xec`** (only when the param block is longer than 8 bytes): bit 0 tier +4, bit 1 fixed top tier, bit 2 never heart mode.
- Ctor defaults: layer `+0x128` = 2, depth `+0x12c` = `[0x82921c70]` (runtime depth base; 20589.8 measured for candles, DrawOrder), power `+0x168` = 0. The object index joins the network id (`0x825c07c8`, + the console slot `0x82441b00` online).

### State machine (Update `0x82381638`, state `+0xe4`)
- **0 (load)**: base update `0x82372c10`; waits while loading (`+0x4c`) or the glow texture is pending; then the hit rects `0x82382268` and Init slot vt+0x60 -> 1.
- **1 (armed)**: while not broken (`+0xf0` = 0) each hit rect of the list `+0x138..+0x13c` (0x18 B entries) is queried against **collision mask 1** (player attack boxes and player shots, FACTS) in the drop point's room `+0x130`: first a test-only query (`0x40000001`), then the real one (`1`); the first hit: **`+0x168` = the attacking object's knock value** (corrected 2026-12-24, GIM-5: region `+0x10` -> object -> its `+0x18`, |o08| of a subweapon / spell row, |rec + 0x0c| of a weapon; not the damage; built, `debris_push_test`) (hit record `+0x10` -> region table `[0x8291d9f0]+0xac`, entry `+0x18`; floored at 0), **burst vector `+0x16c / +0x170` = the hit's push vector (`+0x20 / +0x24`) unless it is ~0 (`0x825c1030`: both |x|, |y| <= epsilon), then the vector between the two regions' centres = candle - attacker** (CONFIRMED 2026-12-06: the query `0x823c5098` writes rec[0] = the found region = the attacker, rec[1] = the querier = the candle's rect; the code subtracts the first centre from the second), broken `+0xf0` = 1. Broken (by a hit or by the network) -> **break flag `+0x104` = 1, state 2**. One hit always breaks it (no HP, no power threshold, no attack-type filter).
- **2 (break)**: vt+0x7c (drop decision + sync); **SE by b7** (0 -> 0x108, 1 -> 0x19e, 2 -> 0x19d, 3 -> 0x19f) at the position `+0xf4 / +0xf8`; then **b3 < 0 -> puff `0x82382900(0.2, 6, drop point, -, 3)` -> state 4**; **b3 >= 0 -> pieces**: speed range `+0x1a0 / +0x1a4` = **80 / 200 px/s** (`0x821d64d0` / `0x821d7aa4`), or **power x 0.5 / power x 1.2** when power > 0 (`0x82103838` / `0x821c0710`); burst `0x82378fa0(emitter +0x174, the candle's OPD, frame b3, position (x, y), burst vector)` -> state 3.
- **3 (pieces)**: step the emitter `0x823794c8(dt)`; when it reports done: free `0x82379428` -> state 4.
- **4**: death vt+0x78 (removed).
- **Glow phase (CONFIRMED, M8/05 C.5)** runs at **15 Hz** while the state is nonzero and the candle is unbroken. Xenon `0x82381b94..0x82381bfc` adds `(2π × dt) × 15` to phase `+0x160` using `0x828f7590` (0x40c90fdb) and `0x821c4528` (15). It subtracts the nearest whole number of turns (`fctid`) and stores `sin(phase) × 0.05 + 0.4` at `+0x15c`.
  PS3 `Gimic::Candle::updateLight(float)` at `0x00324df8` checks state and break flag, advances phase `+0x15c` by `94.24778 × dt`, then calls `NormalizeRadian` and `SinF` and writes alpha at `+0x158`. The three floats at TOC `0x00e32e60` minus `0x90c`, `0x908` and `0x904` give the same rate, amplitude and base. Godot `stage/stage_candle.gd` wraps into a positive turn, equivalent for the sine.

### Hit rects (`0x82382268`, built once in state 0; static after that)
Taken from the candle's first OPD (its frame of start anim b2: `0x823d4098`; b2 < 0: frame -b2 - 1). Depth of the OPD instance = obj index x `0x821de404` + `+0x12c`, layer `+0x128`.
- **No box in the frame**: one rect = the bounding box of the frame's sprite parts (part x, y and w, h words), offset by the position.
- **One box**: box 0 (`0x823d3700`, mirrored by b4 bit 1).
- **Several boxes**: boxes 1..n-1 always; box 0 only when b4 bit 0 is set.
- **Drop point `+0x144 / +0x148`** = the centre (`0x823c66d8`) of the single rect, or of box 0 in the several-box case (even when box 0 is not a hit rect); room `+0x130` = `0x823c3150(drop point)`.

### Interaction, hit and break, drops
- Activated only by player attacks / player shots (mask 1), any power including 0; never by enemies, touch or messages (base handler). No re-trigger: broken once until the stage is rebuilt.
- **Breaker = the local player of the console** (`0x8245cce8` + `0x8245cd58`), not the attacker: solo = the player; online every console that sees the break (its own hit or the 0x20f packet) rolls the drop for its own player.
- Heart mode = !(flags & 4) and the local player's MP (`vt+0x298`) < max MP (`vt+0x2bc`): brooch count (effect 0x12) -> `+0x108`; else ring count (effect 0x0b) -> `+0x10c`.
- **Drop id (`0x82382ca0`)**: heart mode -> 0x2a when rand(0, 1000) < brooches x 250, else 0x29. Otherwise **flags bit 1 -> 7; flags bit 0 -> rings + 4 (no random term); else rings + ((rand >> 4) & 0xff) % 3 + 1**; then 0 -> 1, > 7 -> 7. Pickup at the drop point (gold / heart amounts: COMBAT.md "Pickups").

### Effects
- **Pieces** (b3 >= 0): the shared emitter (Rock.md "Break pieces": one piece per sprite part of the frame, direction = burst vector turned by frand(-30, 30) deg, spin frand(2 pi, 3 pi), gravity 250, fade from 3.0 s over 0.5 s, end at 5.0 s), here frame b3 of the candle OPD and the speed range above. A piece entering a solid tile (bits 0x03) is removed and calls `0x82382d98`: **puff `0x82382900(0.1, 1, piece position, -, 1)`**.
- **Puff `0x82382900(duration f1, radius f2, pos, -, count)`**: burst emitter `0x82228780` {pos, radius, duration, count}, vt+0x38(5), added to the effect list `0x822328e8` (outlives the candle); default factory `0x8222e090` = p_com00 effect `0x8222d4d0` with type rand % 6 = anims 0..5 (`ani_fire00..05`), depth 65535, no velocity: plays once and frees itself. Break without pieces: radius 6, 0.2 s, 3 objects at the drop point.

### Draw (`0x82381c10`, while vt+0x4c and vt+0x54)
- Unbroken only: the sprite **b2 >= 0 -> anim b2** played by `0x823d31c8` (mirror b4 bit 1, play flag = vt+0x50 result == 0), **b2 < 0 -> still frame -b2 - 1** (`0x823d2648`, mirror b4 bit 1); table rows with b2 0xff / 0xfd (group 2) are still frames 0 / 2.
- Glow quads (b5 of them): `candle_light.dds`, **centred on the drop point `+0x144 / +0x148`** (the draw translates by (x, -y) of it, the middle of the hit rect; corrected 2026-12-26, Godot had the foot of the candle, up to 40 px too low), y extent shift +- b6 (shift `0x821d62a8` = -9 px in y-up space = 9 px **down** on the screen for quads 1 and 2, else 0; test `gimmicks/candle_glow_place_test`), colour 0xffb440 + alpha byte (alpha x 255), half-texel UV inset, **depth = the sprite's depth - 65.536 x 0.1** (in front of the candle sprite), layer `+0x128`, additive blend (`+0x198 |= 4`, `+0x170` = `0x82931b60`, `|= 0x1c0`).
- Pieces `0x82379828` every frame (also after the break).

### Sounds
Break SE by b7 (0x108 `SE_GM_SHOKUDAI_HAKAI` / 0x19e `_WOOD` / 0x19d `_GLASS` / 0x19f `_STONE`) at the candle position, once in state 2. No other SE.

### Save / persistence / online
- Nothing saved; no respawn (stage rebuild recreates it); death removes the object, so nothing can bring it back during the stage.
- Online: the console whose attack broke it sends packet **0x20f** once (`+0xf1` guard; object id, `+0x8c`, console slot, burst vector) when online (`0x8243f6d0`) and objects are enabled; the receiver (vt+0x74) marks it broken and runs the same break (SE, pieces with power 0 = 80 / 200 px/s, its own drop roll).

### Open (roadmap M4/09)
- None (burst vector, snap helpers, mirror axis and the snap mover branch read; 2026-11-16 / 2026-12-06).

### Godot fix list (Sonnet; `godot/stage/stage_objects.gd` `_add_candle` / `Candle`, `godot/items/pickup.gd`)
1. [done 2026-11-14] `_candle_entry`: a variant past the group's count -> the group's first record (not `CANDLE_TABLE[0]`).
2. [done 2026-11-14] Start anim b2 < 0 -> still frame (-b2 - 1) of the OPD, not anim 0; b4 bit 1 -> mirror sprite and rects.
3. [done 2026-11-14] Hit rects built once at `build()` from the start frame: no box -> the parts' bounding box (as now), one box -> box 0, several -> boxes 1.. (+ box 0 when b4 bit 0); keep them as a list (do not merge); `take_hit` must accept power 0.
4. [done 2026-11-14] Drop point = centre of the single rect / of box 0 (several boxes): pickup there, not at the candle origin. `Pickup.roll`: flags bit 0 -> rings + 4 with no random term (now it adds 4 to the random value).
5. [done 2026-11-14] Glow: start phase = frand(-1, 1) x pi; draw the glow quads in front of the candle sprite (exe depth - 6.5536), not behind it.
6. [done 2026-11-14] Break pieces (b3 >= 0): one piece per sprite part of frame b3 of the candle OPD (needs the frame part list in the baked OPD json; RockPieces cuts a 3 x 3 grid as a stand-in), speed range 80..200 or power x 0.5 .. power x 1.2, direction = the hit's push vector (else the box-centre difference), rest as `RockPieces`; a piece hitting a solid tile -> 1-object puff (0.1 s, radius 1). Generalise `RockPieces` into the shared emitter.
7. [done 2026-11-14] Break without pieces (b3 < 0): puff of 3 p_com00 `ani_fire00..05` (random) objects in a 6 px disc over 0.2 s at the drop point (`FxBurst` + `FxSprite`).
8. [done 2026-11-14] Tests: variant clamp, still-frame rows (group 2 b2 0xff / 0xfd), rect rules (0 / 1 / several boxes, b4 bits), drop point, roll with flag bit 0, power-0 hit breaks, pieces / puff spawn and free themselves after the candle is gone. Render (`tests/tools/candle_render.gd`): one candle per group, glow, break frames with pieces.
9. Shared snap (Open above): 4 probes; surface from the tile probe once `0x823c2d80` is written out (affects every snapped object).

### Open reads (Opus, 2026-11-16)
- **Burst vector sense** (`0x82381638` state 1): the query result holds two records; the first (`local_d0`) carries the attacker's owner handle at `+0x10` (-> power) and the push vector at `+0x20 / +0x24`, so it is the **attacker**; the second is the candle's own rect. The fallback vector = **centre(second) - centre(first) = candle - attacker** (x then y packed at `+0x16c / +0x170`): the pieces fly **away from the attacker's centre**. (Record roles CONFIRMED 2026-12-06, see below.) Godot already uses attacker -> candle.
- **Snap helpers**: `0x82377178(x, y, maxdist)` (snap floor): steps y, y + 16, y + 32 ... while `y' < limit` (limit = y + maxdist when maxdist != 0, else the stage height `0x82592868 & 0xffff`; **maxdist 0x40 = 4 probes: y, +16, +32, +48**, not 5), at each step calls the floor probe `0x823c2d80(x, y', 0, 0)`; the first non-zero result p returns **y' + p + 1**, none -> y unchanged. **Probe `0x823c2d80`**: first mover colliders at the point (`0x823c3f30` mask 1), else the tile byte t (`0x823c31d8`): **needs bit 0x01 (a floor), 0xff = full tile**; slope (bits 0xc0 without 0x02): the surface offset at x (`((x & 15) or (15 - (x & 15))) >> ((t >> 6) - 1)` + `(t >> 2) & 0xc` minus (y & 15)), half-tile (bit 0x20 without 0x04 / 0xc0): the half's surface (+8 for the lower half); a plain tile gives p = -1 - (y' & 15), i.e. the aligned tile top; **then it climbs: it re-probes one pixel above the surface and keeps accumulating while the accumulated rise stays >= -16**, so a solid run is climbed to its top for up to 2 rows (a row-aligned y over a 2-tile floor ends 16 px higher than the first row's top). `0x82377208(x, y, maxdist)` (snap ceiling) steps y, y - 16 ... down to max(0, y - maxdist) with the ceiling probe `0x823c29c8(x, y', 0)` and returns **y' + p**. **Ceiling probe `0x823c29c8(x, y, out)` (checked 2026-11-16, Opus batch 5; the tile part is built as `StageHit.ceil_ofs`, CONFIRMED there)**: each step first asks the mover colliders at the point (`0x823c3f30(stage, x, y, mask 2)`: rect kind 1 / circle kind 2 push-out, written to `out`), else the tile byte: no bit 0x02 -> return the sum; 0xff -> 16 - (y & 15) and repeat; slope -> max(sum + surface - (y & 15) + 1, 0); half cells from row 8. Godot's `ceil_ofs` skips the mover branch; that is exact at object Init (CONFIRMED 2026-12-06, see below).
- **Godot fix list (Sonnet; `StageObjects.snap_floor` / `snap_ceil` / `snap_floor_top`)**: 7. snap_floor: **4 probes** (i 0..3) for maxdist 64; a tile counts when its type has **bit 0x01** (not just `!= 0`): 0x02-only tiles do not; **slopes use the surface y at x** (not the tile top); then climb while the accumulated rise <= 16 px (max 2 rows) instead of the inferred `snap_floor_top` (3 rows, footSwitch only): drop `snap_floor_top`. 8. snap_ceil: 4 probes up, result y' + p with the ceiling probe. 9. Re-check the 51 candle spawns and the footSwitch 113 of 00_07 after the change.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch)
- **Query record roles** (CONFIRMED, decompile `0x823c5098`): on the first match the region query stores `out[0]` = the region found in the room lists (`v`, here a player attack / player shot region) and `out[1]` = the querier's own region struct (`param_3`, the candle's stack rect region built from the hit rect), then sends message 1 to the querier's owner and message 2 to the found region's owner (unless the test-only flag 0x40000000). The candle reads `out[0] + 0x10` (owner handle -> power) and `out[0] + 0x20 / +0x24` (push vector), and for the fallback takes centre(`out[1]`) - centre(`out[0]`) = **candle - attacker** (x -> `+0x16c`, y -> `+0x170`). Godot matches.
- **Mirror axis** (CONFIRMED, box read `0x823d3700`, and the frame draw `0x823d2648` flip bit 1, DLL_FuRyukibi.md): unmirrored box x = pos + (box.x - frame origin `+0x21` - instance offset `+0x74`) = pos + r; mirrored (flag bit 1) x = pos + (`+0x21` + `+0x74` - box.x) - box.w = pos - r - w: the rect is reflected about the **object x** (the draw point), and the sprite the same way. Godot (`stage_candle.gd`: rect [-(x + w), -x], sprite at -ox with scale.x = -1) matches.
- **Snap mover branch** (CONFIRMED): the candle's snap runs in its Init (vt+0x48), which the object factory `0x82377770` calls at creation inside the set.dat loader `0x82594d80`; every stage collider registration (`0x82372cf8` / `0x823c40f8`, 26 call sites, `blx.py`) sits in a class's **region slot +0x10** (vtable words checked for all 21 gimmick classes + the Bone Pillar column; magnetHook's call is direct, kind 0x40000000), which first runs in the stage update. So the mover list is empty while any Init runs and the mover branch of the floor probe `0x823c2d80` (mask 1) and the ceiling probe `0x823c29c8` (mask 2) can never hit during a snap: Godot's tile-only `snap_floor` / `snap_ceil` are exact.
- No behaviour fix; Sonnet fix 10 = comment only.

### Godot fix list (BUILT 2026-12-06, godot 0d9aa9d; Sonnet, comment only; Opus read 2026-12-06)
10. `godot/godot/stage/stage_candle.gd` line 148: replace "(candle - attacker; INFERRED which way, candle.md "Open")" with "(candle - attacker: query 0x823c5098 rec[0] = found attacker region, rec[1] = the candle's rect; CONFIRMED 2026-12-06)". No test change.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, statuses above; NOT BUILT / INFERRED rows = fix list)
- [x] 2. Spawn and data (query record roles confirmed at `0x823c5098`, see step 7) (variant clamp 2026-11-14; shared snap helpers built 2026-11-16 = fix 7-9: 4 probes + floor probe `0x823c2d80` / ceiling probe `0x823c29c8`; `snap_helpers_test`; stage diff: 5 candles of 00_05 move (4 x +8, 1 x -16), no candle elsewhere)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: the start anim holds its first step until the hook; still frames and the glow are not gated) (snap mover branch can never hit at Init, read 2026-12-06) (2026-11-14: states 2 / 3 / 4 built: SE, pieces or puff, free; glow phase)
- [x] 4. Collision (2026-11-14: the static rect list of 0x82382268 built once, one / several / no box, b4 bits, mirror)
- [x] 5. Interaction (2026-11-14: any power breaks, power 0 included)
- [x] 6. Hit and break (2026-11-14: drop point, roll flag bit 0 = rings + 4)
- [x] 7. Effects (built 2026-11-14: pieces per part of frame b3 + puff; fallback burst vector re-read 2026-11-16 in 0x82381638 state 1: first query record = attacker (owner handle +0x10, push vector +0x20), vector = centre(second) - centre(first) = candle - attacker; record roles CONFIRMED 2026-12-06 from the query `0x823c5098`, Godot already matches)
- [x] 8. Draw (2026-11-14: still frames, mirror about the object x (CONFIRMED 2026-12-06, `0x823d3700`), glow in front with the exe start phase)
- [x] 9. Sounds (break SE by b7: built, `candle_glow_test`)
- [x] 10. Save / persistence (no respawn; 0x20f break sync + per-console drop: built as world events)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap M4/09)
- [x] 12. Render + test (`candle_test` 26 checks, `candle_render` looked at: 51 records standing + broken)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Glow phase rate 2 pi x 15 rad/s in `Candle._process`, alpha sin x 0.05 + 0.4, start phase frand(-1, 1) x pi.
    - Draw depth base `[0x82921c70]` = 20589.8 "measured for candles, DrawOrder" (runtime global, plus index x 0.001): shipped as the DrawOrder band value, not read from the compiled init chain.
    - Online transport: shipped a host-relayed world event (`hit_candle` / `apply_world`, "DECISIONS-style transport") instead of the exe's packet 0x20f from the breaking console; each console still rolls the drop for its own player, as the exe does.
    - Break piece RNG and the shared emitter (`RockPieces.burst_parts`): values CONFIRMED (80..200 px/s or power x 0.5 / x 1.2, +-30 deg, gravity 250), RNG draws are Godot's.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Candle`** (34 slots; 10 own rows incl. 2 dtors): Initialize (3) -> Xenon +0x08 Load (`releaseTexture` `0x003264d0`); Terminate (4, `0x0033ade8`) -> +0x0c Unload; PreUpdate (5) -> +0x10 region slot (pending drop pickup, heart mode); PostUpdate (8) -> +0x1c Update states 0..4 (`updateLight` `0x00324df8` = glow phase); Draw (10) -> +0x24; SetParameter (19) -> +0x48 Init (`searchType` `0x0031fac0` = the 51-entry variant table lookup by p0 group / p1); `NetReceiveMessage` (30, `0x0033dc04`, 324 B) -> +0x74 (kind 6); **three Candle-only virtuals 31 `onEnd` (`0x0031faa8`), 32 `onBroken`, 33 `itemDrop` (`0x003310c4`)** -> Xenon +0x78 death / +0x7c break hook / +0x80 drop decision, exactly the three extra slots the Xenon table lists (+0x78 / +0x7c / +0x80). No `ReceiveMessage` override = Xenon base handler (+0x40 n/a).
    - Named helpers pair with the Xenon helpers: `getMoneyRank(Player*)` / `getLargeHeartPossibility(Player*)` (`0x0032fd78` / `0x00330090`) = Gold Ring / Heart Brooch counts `0x82382ba0` / `0x82382af8`; `createFireEffect` (`0x003303a8`) = the puff `0x82382900`; `rebirth()` (`0x00326f58`) = the CandleRebirth re-arm. Child classes: none (pieces use the shared emitter `TexCrashCtrl`).
  - [x] c. More the demo can give for this file: names for the drop-rank helpers and `searchType`: a Ghidra read of `getMoneyRank` / `getLargeHeartPossibility` (792 B each) / `itemDrop` (260 B) is a named structural cross-check of the drop-id formula (rings + rand % 3 + 1, heart 0x29 / 0x2a at brooches x 250 per mille) and `searchType` of the variant table `0x821d73f0`; `createFireEffect` names the break puff. All Xenon values are already CONFIRMED.
  - [x] d. **CONFIRMED** the 15 Hz glow rate from both update bodies (see Glow phase). The depth base 20589.8 depends on a runtime global in the init chain (`0x827e8268`). The online relay shape is a Godot netcode choice (M5/29).

Read against the original side by side 2026-12-27 (M8/06): set-up `0x82382268`, update `0x82381638`, puff `0x82382900`, drop roll `0x82382ca0` in raw code. Fixed: the flame anim starts at a random time (`0x823822f0..0x82382320`), ours started every flame together. Rest same.
