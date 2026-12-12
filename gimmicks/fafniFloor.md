# fafniFloor (Gergoth's breakable floor)

Class index 41 in the gimmick table `0x821d7ac8`; create `0x823b3218`, ctor `0x823b3270`, vtable `0x821e7b38` (patched exe 0.0.2.4). Own slots: +0x00 dtor `0x823b3370`, +0x08 `0x823b3530`, +0x10 `0x823b3540` (collision driver), +0x1c update `0x823b3bd0`, +0x24 draw `0x823b3c80`, +0x40 message `0x823b3de0`, +0x48 init `0x823b3430`. CONFIRMED.

## Placement (stage00_00 set.dat)
5 objects, all x 3088, y 364 / 816 / 1200 / 1584 / 1776, param p0 = 0. The init does not read the params (p0 unused, CONFIRMED).

## Graphics
`data/gimmick/gyuka0/p_hd_gyuka.opd` (+ `f_hd_gyuka.csr`, `c_hd_gyuka.col`): 1 frame, **11 parts** (64x16, 32x16, 48x16, 80x16 slices at x offsets 0..384), no anims. Intact: the whole frame drawn at the snapped position (`0x823d2648`). Broken: each of the 11 parts drawn on its own (`0x823d5008`) as a falling debris piece. CONFIRMED.

## Behaviour (CONFIRMED unless tagged)
- **Init** (`0x823b3430`): x snapped down to 16, y = (y + 15) snapped to 16. From x + 0x1c0 it scans right (16 px steps, up to x + 0x200) for a wall cell (`0x823c2720`); the floor spans **x .. wall** (448..512 px wide), solid row = 1 tile at y. Collision rect stored at +0x120 (x-16, y) .. +0x128 (end+16, y+16).
- **First update**: sets collision type 3 (solid) on every tile of the row (`0x823c21a8`) and registers a box collider (`0x82372cf8`) in the room. So it is an ordinary floor until broken.
- **Message 0x207** (from Gergoth, `0x82299ec8` / `0x82299d10`; payload: impact point +0x14/+0x18, byte +0x1c): ignored only in state 2 (cracked); a stomped floor (state 3) still takes a later byte 0 and becomes cracked (handler `0x823b3de0`, re-read 2026-11-10; this is how Gergoth falls at his anim 0x1f). Byte 0 -> state 2 + cue `SE_GM_KABE_KOWARERU` (wall break sound) at the impact point. Byte 1 -> state 3 (no sound here; Gergoth plays his stomp 0x148).
- **Godot (2026-11-10, Sonnet):** `GimmickFafniFloor.message()` builds two `Quad` movers (sloped quads built to the exe corners 2026-11-13, G-Q1) in STOMPED, takes byte 0 in STOMPED (-> CRACKED, SE 0x102, quads removed); `fafni_floor_test`.
- **State 3** (stomped by Gergoth): collision of the row cleared (type 0), colliders removed, two quad colliders (record `0x821e1948`, type 3) made from the impact point and the row ends with 16 / 32 / -16 offsets, never removed by the update (`0x823b3bd0` has no state-3 path): the notch Gergoth stands in during his anim 0x1e (corners CONFIRMED 2026-11-13: quad A = L, I + (16, 16), I + (16, 32), L + (0, 16); quad B = I + (-16, 16), L + (W, 0), L + (W, 16), I + (-16, 32) with L = left end (x - 1, y), W = width, I = impact; gergoth.md "Closing pass 3"), 11 debris pieces start (`0x823b4360`): each flies away from the impact point, with 4 dust effects (`0x823b47c0`, 0x8c-byte effect objects, random size/speed).
- **State 2** (cracked from above, byte 0): collision cleared, colliders removed, 11 pieces with random spin/speed (`0x823b3e80`), then **falling** (`0x823b4148`): each piece after a random delay accelerates with t^2 x a per-piece random constant and spawns 2 dust effects.
- Anything standing on it falls (no collision any more): players, enemies (FAQ: "surviving enemies fall too"). The floor never comes back during the run (no reset path found).

## Links
- Only Gergoth sends 0x207 to it (searches the collision cell under himself, `0x823c2d80` returns the owner object). No set.dat parent/child links.

## Co-op
- Message sent through the object message system: `0x825becc0` (the function holding `0x825bece0`) only pushes the message pointer onto the local queue at `[0x8291d9f0]+4` under its lock; the dispatcher `0x825bed60` hands it to the target handle (message `+0xc`) through vt+0x40, or to every object when bit 31 of the id word is set. Neither routine sends anything over the network (CONFIRMED 2026-12-05). The 0x207 handler also sets bit 0 of the floor's object flags `+0xc`, which makes the object loop `0x825bef78` call its collision driver vt+0x10 (the collider rebuild). Whether peers get the break by a relayed message or by running Gergoth themselves is unread: online relay layer, roadmap M5/30 "Gimmick online relays" (needs the original player stream).

## Godot
`godot/gimmicks/gimmick_fafni_floor.gd` (`GimmickFafniFloor`, registered as `fafniFloor` in `StageObjects`). Intact: row tiles set to type 3 (`StageHit.set_type`) and the box collider as a StageMover; `message(byte, impact)` is the 0x207 entry (no Gergoth in Godot yet, roadmap 29). Broken: tiles cleared, collider off, the frame hidden, 11 pieces cut from the baked 448x16 frame at the OPD part offsets (`PARTS`: ox, w). Cracked and stomped pieces, dust: built from "Piece motion RE" / "Dust value roles" (fixes 1-5, 2026-11-16). Test: `godot/tests/gimmicks/fafni_floor_test.gd`.

## Gaps
- The tile writes happen at init in Godot, not at the first update (no visible difference expected). Dust spin: fix 6 built 2026-12-05. Everything else read (piece motion, dust, wall probe, stomp quads 2026-11-13 / 16; layer, pivot 2026-12-05).

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e7b38`, slot by slot) against `godot/gimmicks/gimmick_fafni_floor.gd` (test `tests/gimmicks/fafni_floor_test.gd`):
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823b3370` | node free | FAITHFUL |
| +0x08 | load `0x823b3530` | `build` | FAITHFUL |
| +0x10 | collision driver `0x823b3540` (row tiles, box, the two stomp quads) | `StageHit.set_type`, `Quad` movers | FAITHFUL |
| +0x1c | update `0x823b3bd0` (load: OPD depth `[0x82923b8c]`, default layer; pieces) | `_physics_process` | FAITHFUL (piece motion read + built 2026-11-16) |
| +0x24 | draw `0x823b3c80` (whole frame intact; 11 parts as pieces, per-piece depth) | sprite / pieces | FAITHFUL (layer 3, pivot = part centre: 2026-12-05) |
| +0x40 | message `0x823b3de0` (0x207 byte 0 / 1) | `message` | FAITHFUL |
| +0x48 | init `0x823b3430` (snap, wall scan) | `add_to` | FAITHFUL (scan tile bit 0x02 read 2026-11-16) |
| +0x74 | stub (no online slot) | - | FAITHFUL |
- Not breakable by players (only Gergoth's 0x207); no SE of its own besides 0x102 on a crack; nothing saved, never restored.
- Piece motion of both break kinds, the dust and the wall probe were read 2026-11-16 (see "Piece motion RE"); nothing else open here except the hard-coded 504 right end (dust roles read 2026-11-16, batch 5).

### Dust value roles (Opus batch 5, 2026-11-16; `0x823b47c0`, effect ctor `0x8222df60`, tween `0x822338e0`; CONFIRMED)
- The dust object is the p_com00-family effect (`0x821e0b7c` group) with **anim 0x21** (`+0x66`; the "anim 5" above is the layer call vt+0x38(5) = layer 5), white then **colour `+0x54` = 0x996633ff** (brown, opaque). Parameter block of `0x8222df60` (in order): **position** = P + (frand(-50, 50), frand(-50, 50)) -> `+0x10 / +0x14`; **velocity** (frand(-120, 120), frand(-120, -30)) -> `+0x18 / +0x1c` (y up = negative: rising); **acceleration (0, +128)** -> `+0x20 / +0x24` (`0x821c0708` = 128 in the second lane: gravity 128 px/s^2 down; the generic motion `0x822285a8` does pos += v dt, v += a dt); **start scale** frand(1, 2) -> `+0x48 / +0x4c` (both axes); **end scale** frand(2, 3) -> ratio `+0x74` = end / start; **rotation rate** w = frand(-pi/10, pi/10) rad/s -> `+0x7c` with `+0x78` = 0 (the mode-8 rotation term: the update sets `+0x78` = w x age and the draw `0x82233bd8` adds it to the sprite angle on every draw, so the angle grows quadratically, about 30 w t (t + 1/60) at 60 fps: up to about +-3.5 rad over one 0.6 s play; corrected 2026-12-05, sluice.md "Reads 2026-12-05"); the leading frand(0.4, 0.6) is drawn and discarded (an RNG step). Depth: f1 = 65535 (`0x821df724`, `lfs f1` at `0x823b499c`) into the effect base, then vt+0x38(5) = **layer 5** (CONFIRMED 2026-12-05).
- **Tween `0x822338e0(-1, obj, 0xd, .., 1)`**: a duration <= 0 means **the length of the effect's own anim** (`0x823d3460` of anim 0x21; the loop byte is then cleared); mode bits **1** = alpha fade (`+0x6c` = 1 start), **4** = scale tween (`+0x70` = 1, ratio `+0x74`, overwritten here), **8** = rotation tween (`+0x78` = 0, `+0x7c`, overwritten here); bit 2 = scale tween without a preset ratio. So each puff rises and slows under gravity 128, grows from 1..2 to 2..3, spins up (rate up to +-18 deg/s, angle += rate x age per frame) and fades out over one play of anim 0x21. (Same tween for treasureBox / attackBreakWall bursts with mode 5 = fade + scale.)

**Godot fix 5 (BUILT 2026-11-16, fafni_floor_test + render; Sonnet; `gimmick_fafni_floor.gd` dust)**: p_com00 anim 0x21 (one play = the life), modulate 0x996633, position jitter +-50, velocity (frand(-120, 120), frand(-120, -30)), gravity +128 px/s^2, scale frand(1, 2) lerped to frand(2, 3), rotation 0 -> frand(-pi/10, pi/10) over the life (wrong: fix 6), alpha 1 -> 0 over the life, layer 5 (replaces the INFERRED smoke puff values).

### Godot fix list (2026-12-05)
6. **BUILT 2026-12-05 (`fafni_floor_test`, `fafni_floor_render`). Dust spin** (`gimmick_fafni_floor.gd` `_dust`): now `sp.spin = rot / ln` (total turn = rot, linear). Exe: rate w = rot rad/s with angle += w x age on every 60 Hz draw (quadratic). Use the `FxSprite` accumulate opt-in of sluice.md fix 12 with `spin = rot`; fix the comment at line ~154 ("rotation 0 -> frand") and the stale "layer 3 INFERRED" / "pivot centre here" notes at lines ~13 and ~68 (both CONFIRMED now). Test: with w = 0.3 and a 36-frame life the puff's |rotation| at the end = 0.3 x sum(k / 60, k = 1..36) = 3.33 rad.

### Piece motion RE (Opus, 2026-11-16)
CONFIRMED from `re/xe_decompiled.c` + `ppcd.py` / `vmx128.mjs` listings (exe 0.0.2.4) unless tagged. Piece record = 0x3c bytes from `+0x134` (11 pieces, one per OPD part `0x823d5918(tex, 0, part, &a, &b, 0)`), offsets from the piece start: `+0x00` / `+0x04` x / y (starts = the floor origin `+0x100` / `+0x104`), `+0x08` / `+0x0c` velocity (vx, vy), `+0x10` / `+0x14` the part's rect offset (two OPD shorts), `+0x18` angle (rad, 0 at start), `+0x1c` fall timer t, `+0x20` spin sign reference, `+0x24` spin rate, `+0x28` fall delay, `+0x2c` dust-done flag, `+0x30` spin decay a, `+0x34` spin timer, `+0x38` spin-stopped flag. Helpers: vector add `0x824d3cb8`, subtract `0x82340028` (a - b), vector length `0x8228e530`, atan `0x823b4a20` (arctan polynomial, +-pi/2 beyond |x| > 1), random `0x825c0958(min, max)`.
- **Cracked setup `0x823b3e80`** (state 2, once, per piece k = 0..10; P = origin + part offset, I = the impact point `+0x110`): fall **delay (`+0x28`) = |P - I| x 0.002 + frand(0, 0.25)** s (a ripple from the crack point); **velocity (vx, vy) = (0, frand(60, 90))** (y down); **spin rate = frand(0.1, 0.2)** rad per update, **negated when P.x - I.x < 0**; the same value is kept as the spin sign reference; **spin decay constant `a` (`+0x30`) = frand(0, 0.001)**.
- **Fall step `0x823b4148(dt)`** (state 2 in the update `0x823b3bd0`, every frame; **per update call, not scaled by dt, except the position and the timers**): delay `-= dt`; once the delay is <= 0: **position += velocity x dt**; fall timer `t += dt`; **vy += t x 9.8** (`0x821c9b20`, added each update, so the acceleration grows linearly in t; at 60 updates / s this is 588 t px/s^2); **angle += spin rate**; the spin rate decays: spin timer `+= dt`, **rate -> rate -/+ a x t_spin^2** (toward 0 from either sign) and **stops (rate = 0, flag set) when it crosses 0**; on the first active frame **2 dust effects** (`0x823b47c0(obj, k)`, flag so only once). The piece never lands: it falls out of view (no floor test, no life).
- **Stomp setup `0x823b4360`** (state 3, once): **a static tilted pose, no motion afterwards** (the update has no state-3 path; draw `0x823b3c80` draws states 2 and 3 alike): L1 = |I - origin| (left end of the row), L2 = |I - (origin + (504, 0))| (`0x821f98a0` = 504: a hard-coded right end, the real width is 448..512), theta1 = atan(16 / L1), theta2 = atan(16 / L2). Per piece, d = P - I: **right of the impact (d.x >= 0): angle = +theta2 + frand(-pi/8, +pi/8), origin.y -= |d| x 16 / L2; left (d.x < 0): angle = -theta1 + frand(-pi/8, pi/8), origin.y -= |d| x 16 / L1** (x unchanged; `0x821df748` / `0x821df6e0` = -/+ 0.3927); then **4 dust effects per piece** (`0x823b47c0`). The two halves therefore lean up toward the notch like ramps.
- **Dust `0x823b47c0(obj, k)`**: a 0x8c-byte effect object (`0x8222df60`, anim 5 via vt+0x38, colour word `+0x54` = `0x996633ff` (brown), spawned through `0x822328e8`), position = P (piece origin + part offset `+0x10` / `+0x14`) + (frand(-50, 50), frand(-50, 50)); init values (roles read 2026-11-16, "Dust value roles"): velocity (frand(-120, 120), frand(-120, -30)) (upward drift), 128 (`0x821c0708`), frand(1, 2), frand(2, 3), frand(-0.314, 0.314) (`0x821e011c` / `0x821df950`: -/+ pi/10); an extra frand(0.4, 0.6) is drawn first.
- **Draw `0x823b3c80`**: states 2 and 3: each piece = the OPD part i drawn by `0x823d5008(angle, opd, part i, x, y, ...)` with the part offset from `+0x10` / `+0x14` (negated shorts `+0x74` / `+0x76` on the OPD object) and **depth = 20000 - h6 x 0.001 x i** (`[0x82923b8c]` = **20000.0**, copied to `+0x11c` at load; h6 = the u16 at object `+6`, called "width" in batch 1 but not re-read; i = piece index); state 1 (intact): the whole frame at the origin, depth 20000. **Layer** (CONFIRMED 2026-12-05): the Update's load step (`0x823b3bd0`) writes only the depth `+0x60` of the part; the layer `+0x78` keeps the sprite default **3** (`0x823d2280`; vt+0x60 = `0x823727c8` only sets an object flag), so floor and pieces draw in layer 3 at 20000: in front of the players (15000). **Rotation pivot** (CONFIRMED 2026-12-05): `0x823d5918` returns the part's centre offset ((x + w / 2) - frame x, (y + h / 2) - frame y; `0x82103838` = 0.5) into the piece's `+0x10 / +0x14`; the draw puts its negation in the OPD's `+0x74 / +0x76`, and `0x823d69e0` translates the matrix to (x - `+0x74`, y + `+0x76`) while the vertices carry `+0x74 / +0x76` back: the part keeps its place and **turns about its own centre**.
- **Wall probe `0x823c2720(x, y, &collider, flag)`** (the Init scan): first the mover colliders at the point (`0x823c3f30(stage, x, y, mask 2)`: box / shape movers), else the tile byte (`0x823c31d8`): **solid only with tile bit 0x02 set** (not 0xff); plain 0x03 = solid; half-tile and slope variants (bit 0x20 / bits 0xc0) resolve by the row inside the tile. So the Godot wall scan on **tile bit 0x02 is CONFIRMED** (STAGES.md ".hit2" tile bits); mover colliders also stop the scan.

**Godot fix list (Sonnet; `gimmick_fafni_floor.gd`)**:
1. Cracked pieces: delay = |P - I| x 0.002 + rand(0, 0.25) (replace 0.1..0.6), start velocity (0, +rand(60, 90)) (y down; replace the upward pop), gravity = **vy += t x 9.8 per 1/60 s tick** (replace `GRAVITY` 600), spin = rand(0.1, 0.2) rad per tick (negative left of the impact) decaying by a x t^2 (a = rand(0, 0.001)) until it crosses 0; 2 dust on the first active frame; **no `PIECE_LIFE`** (the pieces fall out of the room).
2. Stomp: a **static pose** (angle = +/-atan(16 / L) + rand(+/- 22.5 deg), origin.y -= |d| x 16 / L as above, L1 / L2 from the floor origin and origin + 504), no flight, 4 dust per piece; replace the flying `away` velocity.
3. Dust puffs: position jitter +/-50 px, upward drift (vy -30..-120), brown (0x996633), anim 5 stand-in as built.
4. Draw depth 20000 - w x 0.001 x i per piece.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (snap / span built; the wall-scan probe tile bit 0x02 CONFIRMED 2026-11-16, `0x823c2720`)
- [x] 3. State machine (intact / cracked / stomped, 0x207 rules: built)
- [x] 4. Collision (row tiles type 3, box, two stomp quads: built)
- [x] 5. Interaction (only Gergoth's 0x207 byte 0 / 1: built)
- [x] 6. Hit and break (not breakable by players; breaks by message: built)
- [x] 7. Effects (cracked fall + stomp pose + dust (brown, jitter +-50, 4 per piece / 2 per falling piece) built 2026-11-16, fix 1-3; dust value roles READ 2026-11-16 (batch 5): build = fix 5)
- [x] 8. Draw (intact frame / 11 parts; depth 20000 - h6 x 0.001 x i, layer 3 and pivot = part centre CONFIRMED 2026-12-05; dust spin fix 6 built 2026-12-05)
- [x] 9. Sounds (0x102 on the crack: built)
- [x] 10. Save / persistence (never restored, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap)
- [x] 12. Render + test (`fafni_floor_test`; `tests/tools/fafni_floor_render.gd` intact / cracked / stomped, 2026-11-16)
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
