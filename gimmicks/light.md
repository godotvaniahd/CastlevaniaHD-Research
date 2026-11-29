# light (level object): swinging lamp that picks which painting (warpFrame) is active

Gimmick class `light` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823955c0`, name fn `0x823955b0`. **RE (Opus, 2026-11-13): logic read; the draw helper `0x823961a0` (no .pdata) not read (Open)**; nothing built (fix list below). Parent of the [warpFrame](warpFrame.md) paintings. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_05 (9) and 00_09 (1), both sets identical. Params {p0 two-way, p1 angle f32 = 30.0 deg, p2 start side}; children = 1 or 2 `warpFrame`s (x = y = 0: placed by the light).
- 00_05: #1 (1647, 1968) [1, 30, 0] under switch #0 -> frames #2 / #3; #5 (1135, 816) [1, 30, 0] under #4 -> #6 / #7; #9 (1903, 814) [1, 30, 1] and #12 (1647, 814) [1, 30, 1] both under #8 -> #10 / #11 and #13 / #14; single-frame lights (p0 = 0, no parent) #15, #17, #19, #21, #23 -> one frame each. 00_09: #14 (3056, 2063) [0, 30, 0] -> frame #15.

## Godot
Built 2026-11-13 (Sonnet, fix list 1-3 and 5; draw rebuilt from the quad helper 2026-11-14 (pass 2 fix list 6-7)): `godot/gimmicks/gimmick_light.gd` (`GimmickLight`), registered as `light` in `StageObjects`; its warpFrame children attach with `attach()` (0x206 point + 0x20a side), the parent lever's `toggled` reaches it as 0x20a with the lever as the remembered sender; `LeverSwitch` got the lock counter (`lock()` / `unlock()` = 0x20b / 0x20c: no prompt, no pull while locked). States 0..3 exe-shaped (swing 0.4 s, settle 0.1 s). **Draw (pass 2, `0x823961a0` read)**: wpicture00_01 (the cone, 54 x 128) centred 59 px above the lamp point (foot 5 px below, tip 123 above), additive; _02 centred on the lamp point and turned with it; _03 centred, fixed; all turned about the lamp point by +tilt (cone tip at lamp + 123 (sin tilt, -cos tilt); `cone_end()`), z in the layer 3 band at depths 5065.536 / 5131.072 / 5196.608 (behind the actors). Only the rotation sign (DirectXMath z-roll) is INFERRED. Test `tests/gimmicks/light_test.gd`, render `tests/tools/light_render.gd`. Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `QF.py` (`0x82395758`, `0x82395d28`) (exe 0.0.2.4).

**Routines** (vtable `0x821e6768`, alloc 0x138, create `0x823955c0` builds it inline on the gimmick base): +0x00 dtor `0x82395698`; +0x08 Load `0x82395810` (three textures `data/gimmick/wpicture00/wpicture00_01/02/03.dds` into resource slots `+0xe4..` / handles `+0xf0..`, then sends the beam points and the active side to the children); +0x0c `0x82395910`; +0x1c Update `0x82395968`; +0x24 Draw `0x82395c38`; +0x40 message handler `0x82395d28`; +0x48 Init `0x82395758`; helpers: beam points `0x82395d88`, side message `0x82396088`, quad draw `0x823961a0` (no .pdata).

**Init `0x82395758`**: lamp point `+0x118 / +0x11c` = (x, y - 8); **two-way `+0x120` = p0**; p0 != 0: angle `+0x128` = **p1 deg x pi / 180** (30 deg), start side `+0x130 = +0x131` = (p2 != 0), current tilt `+0x12c` = angle (side 1) or -angle (side 0); p0 == 0: angle 0, side 0.

**Beam points (`0x82395d88`, at load)**: P = lamp + M(-angle) x (0, -74)... (`0x821f92a0` = -74, rotation as hammer.md "Frame"): **message 0x206 {P}** to the first child; when two-way and a second child exists, 0x206 with P mirrored in x about the lamp to the second child. So each painting sits where the beam ends on its side (warpFrame snaps its floor under that point).
**Side message (`0x82396088`)**: **0x20a byte = current side** to the first child and (two-way) the second; a frame is active when its index equals the byte (warpFrame.md).

**Messages (`0x82395d28`)**: **0x209** (lever toggle) -> target side = !side; **0x20a byte** -> target side = byte; the sender is remembered (`+0x134`); 0x208 / 0x20b / 0x20c as the gimmick base.
**Update `0x82395968`**: state 0: textures loaded -> Init slot vt+0x60, beam length term `+0x100` from texture 2's height -> 1. State 1: when the target side differs: **0x20b to the sender** (lock its lever) -> 2. State 2 (swing, 0.4 s): tilt = (t x 2.5 x 2 - 1) x angle (from -angle to +angle; mirrored when going to side 0) -> at 0.4 s tilt = +-angle -> 3. State 3: 0.1 s, then side = target, **side message** to the children, **0x20c to the sender** (unlock) -> 1.

**Draw `0x82395c38`**: three quads (`0x823961a0`, one per texture 01 / 02 / 03) at the lamp, the first two rotated by the current tilt, the third unrotated, depths 5000 + 65.536 x (i + 1) (`0x828f79b8` / `0x828f79a8`); the first quad with flags |= 4 and blend `0x82931b60` (the light cone, INFERRED additive from the blend slot name).

**Collision / hit / sounds / save**: none (no region, no SE); not breakable; nothing saved, no online slot (the lever's message drives each console).

### Open (roadmap M4/09)

### RE pass 2 (Opus, 2026-11-14): quad draw `0x823961a0`
CONFIRMED from the `ppcd.py` + `vmx128.mjs` listing of `0x823961a0..0x82396878` unless tagged. Call (Draw `0x82395c38`, i = 0, 1, 2): `0x823961a0(angle = tilt for i 0 / 1, 0 for i 2, depth = 5000 + 65.536 (i + 1), texture i, point = lamp +0x118, offset = +0xfc + 8 i)`.
- **Offsets**: ctor `0x823955c0` fills the three offset pairs (+0xfc / +0x104 / +0x10c) from the vec2 at `0x82931ac0` (0, 0 in the image; a zero-vector default used by many ctors, INFERRED runtime value 0); Update state 0 sets **quad 0's oy (+0x100) = 5 - h0 / 2** (`0x82103838` 0.5, `0x821d8700` 5; h0 = 128 for wpicture00_01) = **-59**. The others stay 0.
- **Quad** (texture w x h, layer coordinates y up): corners x = -w/2 - ox .. w/2 - ox, y = h/2 - oy .. -h/2 - oy, i.e. **centred at (-ox, +oy) in stage (y-down) terms relative to the lamp point**; UVs half-texel inset (0.5 / w .. 1 - 0.5 / w), vertex colour white (0xffffffff).
- **Transform**: local x `0x8228e288(0, 0, -angle)` (the roll-pitch-yaw rotation build: a z rotation by -angle in the y-up layer space) x translation (lamp x - viewW / 2, viewH / 2 - lamp y) (the stage-to-layer origin also used by the bg / fg, lightningWeather.md): **the quad turns about the lamp point; Godot rotation = +tilt** (a y-up rotation by -tilt is clockwise on screen for tilt > 0; INFERRED only in that the z-roll follows the DirectXMath sign, the call itself is read).
- **Submit**: layer **3** (ORTHO2D), depth as passed (5065.536 / 5131.072 / 5196.608: behind enemies 10000 and players), blend `0x82931b4c` normal alpha, flags |= 4 | 0x1c0; the Draw then switches quad 0 to `0x82931b60` = **additive** (FACTS "Blend modes").
- So: **wpicture00_01 (54 x 128, the cone)** additive, centred 59 px above the lamp point (its foot 5 px below the point, tip 123 px above), turned by the tilt about the lamp point; **_02 (14 x 16)** centred on the lamp point, turned by the tilt; **_03 (14 x 16)** centred on the lamp point, never turned.

**Godot fix list (pass 2; `gimmick_light.gd`)**:
6. Replace the stand-in draw: cone sprite centred at lamp + (0, -59) before rotation, pivot = the lamp point (so rotate the cone node about the lamp: child offset (0, -59) under a pivot node at the lamp), rotation = +tilt, additive; _02 centred on the lamp, rotation = +tilt; _03 centred, no rotation; all normal alpha except the cone; layer 3 band depths 5065.536 / 5131.072 / 5196.608 (behind actors).
7. Test: cone foot at lamp y + 5 and tip at lamp y - 123 at tilt 0; at tilt = angle the cone tip lies at lamp + 123 (sin tilt, -cos tilt) (leans right for tilt > 0); render both sides.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_light.gd`, together with warpFrame)
1. `StageObjects`: `light` -> lamp (x, y - 8), two-way p0, angle p1 deg, start side p2; children = its warpFrames.
2. At load: place each child at the beam end (lamp + rotation of (0, -74) by -angle; mirrored for the second child) and send the active side.
3. Lever toggle / set -> lock lever (0x20b), 0.4 s swing between -+angle, 0.1 s, new side to the children, unlock (0x20c).
4. Draw the three wpicture00 pictures (read `0x823961a0` first). **Built as an INFERRED stand-in** (rects / anchor / sign above); replace once `0x823961a0` is read.
5. Tests: 00_05 #1: lever flips the active frame #2 <-> #3 after 0.5 s; single-frame lights keep frame 0 active.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (all read, built)
- [x] 2. Spawn and data (built: fix list 1-2)
- [x] 3. State machine (built: states 0..3, fix list 3)
- [x] 4. Collision (RE done: none)
- [x] 5. Interaction (built: lever 0x209 / 0x20a, lock 0x20b / 0x20c via `LeverSwitch.lock()` / `unlock()`)
- [x] 6. Hit and break (RE done: nothing to hit)
- [x] 7. Effects (RE done: none)
- [x] 8. Draw (built from `0x823961a0`; rotation sign INFERRED)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (`light_test`, `light_render`)
