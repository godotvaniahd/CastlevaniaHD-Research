# light (level object): swinging lamp that picks which painting (warpFrame) is active

Gimmick class `light` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823955c0`, name fn `0x823955b0`. **RE (Opus, 2026-11-13): logic read; draw helper `0x823961a0` read 2026-11-14 (pass 2); blend, offset default and rotation sign CONFIRMED 2026-12-05 ("Pass 3")**; built (Godot below). Parent of the [warpFrame](warpFrame.md) paintings. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_05 (9) and 00_09 (1), both sets identical. Params {p0 two-way, p1 angle f32 = 30.0 deg, p2 start side}; children = 1 or 2 `warpFrame`s (x = y = 0: placed by the light).
- 00_05: #1 (1647, 1968) [1, 30, 0] under switch #0 -> frames #2 / #3; #5 (1135, 816) [1, 30, 0] under #4 -> #6 / #7; #9 (1903, 814) [1, 30, 1] and #12 (1647, 814) [1, 30, 1] both under #8 -> #10 / #11 and #13 / #14; single-frame lights (p0 = 0, no parent) #15, #17, #19, #21, #23 -> one frame each. 00_09: #14 (3056, 2063) [0, 30, 0] -> frame #15.

## Godot
Built 2026-11-13 (Sonnet, fix list 1-3 and 5; draw rebuilt from the quad helper 2026-11-14 (pass 2 fix list 6-7)): `godot/gimmicks/gimmick_light.gd` (`GimmickLight`), registered as `light` in `StageObjects`; its warpFrame children attach with `attach()` (0x206 point + 0x20a side), the parent lever's `toggled` reaches it as 0x20a with the lever as the remembered sender; `LeverSwitch` got the lock counter (`lock()` / `unlock()` = 0x20b / 0x20c: no prompt, no pull while locked). States 0..3 exe-shaped (swing 0.4 s, settle 0.1 s). **Draw (pass 2, `0x823961a0` read)**: wpicture00_01 (the cone, 54 x 128) centred 59 px above the lamp point (foot 5 px below, tip 123 above), additive; _02 centred on the lamp point and turned with it; _03 centred, fixed; all turned about the lamp point by +tilt (cone tip at lamp + 123 (sin tilt, -cos tilt); `cone_end()`), z in the layer 3 band at depths 5065.536 / 5131.072 / 5196.608 (behind the actors). Rotation sign CONFIRMED 2026-12-05 (Pass 3; the code comments still say INFERRED: fix 8). Test `tests/gimmicks/light_test.gd`, render `tests/tools/light_render.gd`. Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `QF.py` (`0x82395758`, `0x82395d28`) (exe 0.0.2.4).

**Routines** (vtable `0x821e6768`, alloc 0x138, create `0x823955c0` builds it inline on the gimmick base): +0x00 dtor `0x82395698`; +0x08 Load `0x82395810` (three textures `data/gimmick/wpicture00/wpicture00_01/02/03.dds` into resource slots `+0xe4..` / handles `+0xf0..`, then sends the beam points and the active side to the children); +0x0c `0x82395910`; +0x1c Update `0x82395968`; +0x24 Draw `0x82395c38`; +0x40 message handler `0x82395d28`; +0x48 Init `0x82395758`; helpers: beam points `0x82395d88`, side message `0x82396088`, quad draw `0x823961a0` (no .pdata).

**Init `0x82395758`**: lamp point `+0x118 / +0x11c` = (x, y - 8); **two-way `+0x120` = p0**; p0 != 0: angle `+0x128` = **p1 deg x pi / 180** (30 deg), start side `+0x130 = +0x131` = (p2 != 0), current tilt `+0x12c` = angle (side 1) or -angle (side 0); p0 == 0: angle 0, side 0.

**Beam points (`0x82395d88`, at load)**: P = lamp + M(-angle) x (0, -74)... (`0x821f92a0` = -74, rotation as hammer.md "Frame"): **message 0x206 {P}** to the first child; when two-way and a second child exists, 0x206 with P mirrored in x about the lamp to the second child. So each painting sits where the beam ends on its side (warpFrame snaps its floor under that point).
**Side message (`0x82396088`)**: **0x20a byte = current side** to the first child and (two-way) the second; a frame is active when its index equals the byte (warpFrame.md).

**Messages (`0x82395d28`)**: **0x209** (lever toggle) -> target side = !side; **0x20a byte** -> target side = byte; the sender is remembered (`+0x134`); 0x208 / 0x20b / 0x20c as the gimmick base.
**Update `0x82395968`**: state 0: textures loaded -> Init slot vt+0x60, beam length term `+0x100` from texture 2's height -> 1. State 1: when the target side differs: **0x20b to the sender** (lock its lever) -> 2. State 2 (swing, 0.4 s): tilt = (t x 2.5 x 2 - 1) x angle (from -angle to +angle; mirrored when going to side 0) -> at 0.4 s tilt = +-angle -> 3. State 3: 0.1 s, then side = target, **side message** to the children, **0x20c to the sender** (unlock) -> 1.

**Draw `0x82395c38`**: three quads (`0x823961a0`, one per texture 01 / 02 / 03) at the lamp, the first two rotated by the current tilt, the third unrotated, depths 5000 + 65.536 x (i + 1) (`0x828f79b8` / `0x828f79a8`); the first quad with flags |= 4 and blend `0x82931b60` = **additive** (the light cone; CONFIRMED 2026-12-05, Pass 3).

**Collision / hit / sounds / save**: none (no region, no SE); not breakable; nothing saved, no online slot (the lever's message drives each console).

### Open (roadmap M4/09)
- None (quad draw `0x823961a0` read 2026-11-14, pass 2; blend, offset default, rotation sign 2026-12-05, Pass 3).

### RE pass 2 (Opus, 2026-11-14): quad draw `0x823961a0`
CONFIRMED from the `ppcd.py` + `vmx128.mjs` listing of `0x823961a0..0x82396878` unless tagged. Call (Draw `0x82395c38`, i = 0, 1, 2): `0x823961a0(angle = tilt for i 0 / 1, 0 for i 2, depth = 5000 + 65.536 (i + 1), texture i, point = lamp +0x118, offset = +0xfc + 8 i)`.
- **Offsets**: ctor `0x823955c0` fills the three offset pairs (+0xfc / +0x104 / +0x10c) from the vec2 at `0x82931ac0` = **(0, 0)** (CONFIRMED 2026-12-05, Pass 3); Update state 0 sets **quad 0's oy (+0x100) = 5 - h0 / 2** (`0x82103838` 0.5, `0x821d8700` 5; h0 = 128 for wpicture00_01) = **-59**. The others stay 0.
- **Quad** (texture w x h, layer coordinates y up): corners x = -w/2 - ox .. w/2 - ox, y = h/2 - oy .. -h/2 - oy, i.e. **centred at (-ox, +oy) in stage (y-down) terms relative to the lamp point**; UVs half-texel inset (0.5 / w .. 1 - 0.5 / w), vertex colour white (0xffffffff).
- **Transform**: local x `0x8228e288(0, 0, -angle)` (the roll-pitch-yaw rotation build: a z rotation by -angle in the y-up layer space) x translation (lamp x - viewW / 2, viewH / 2 - lamp y) (the stage-to-layer origin also used by the bg / fg, lightningWeather.md): **the quad turns about the lamp point; Godot rotation = +tilt** (a y-up rotation by -tilt is clockwise on screen for tilt > 0; the roll sign of `0x8228e288` is CONFIRMED 2026-12-05, Pass 3).
- **Submit**: layer **3** (ORTHO2D), depth as passed (5065.536 / 5131.072 / 5196.608: behind enemies 10000 and players), blend `0x82931b4c` normal alpha, flags |= 4 | 0x1c0; the Draw then switches quad 0 to `0x82931b60` = **additive** (EFFECTS.md "Blend modes"; Pass 3).
- So: **wpicture00_01 (54 x 128, the cone)** additive, centred 59 px above the lamp point (its foot 5 px below the point, tip 123 px above), turned by the tilt about the lamp point; **_02 (14 x 16)** centred on the lamp point, turned by the tilt; **_03 (14 x 16)** centred on the lamp point, never turned.

**Godot fix list (pass 2; `gimmick_light.gd`)**:
6. Replace the stand-in draw: cone sprite centred at lamp + (0, -59) before rotation, pivot = the lamp point (so rotate the cone node about the lamp: child offset (0, -59) under a pivot node at the lamp), rotation = +tilt, additive; _02 centred on the lamp, rotation = +tilt; _03 centred, no rotation; all normal alpha except the cone; layer 3 band depths 5065.536 / 5131.072 / 5196.608 (behind actors).
7. Test: cone foot at lamp y + 5 and tip at lamp y - 123 at tilt 0; at tilt = angle the cone tip lies at lamp + 123 (sin tilt, -cos tilt) (leans right for tilt > 0); render both sides.

### Pass 3 (Opus, 2026-12-05): the last INFERRED draw values
CONFIRMED from `ppcd.py` listings, the decompile and the image words of the patched exe.
- **Cone blend `0x82931b60` = 0x00010106 = additive.** Draw `0x82395c38` at `0x82395cf4..0x82395d0c`: for the loop index 0 only, packet `+0x198 |= 4` (blending on for target 0) and `+0x170` = the word at `0x82931b60`. The static initializer `0x82872048` builds that word: low byte = 3 << 1 = 6 (colour src = src alpha), byte 2 = 1 (colour dst = one), byte 1 = 1 (alpha src = one), byte 0 = 0: RB_BLENDCONTROL colour = src x src alpha + dst (EFFECTS.md "Blend modes"). Quads 1 and 2 keep the helper's `0x82931b4c` normal alpha.
- **Offset default `0x82931ac0` = (0.0, 0.0).** Its only writer is the static initializer `0x828712a8` (two `stfs` at `0x828712d4` / `0x828712d8`), which copies two lanes of the 16-byte constant at `0x821f8ad0` = four zero words; no other code stores to it (the 57 references found by `xref.py` are loads; no `0x82931ac0 =` in the decompile). So the three offset pairs `+0xfc..+0x110` start at (0, 0) and only quad 0's oy is rewritten (-59).
- **Rotation sign.** `0x8228e288` is the same roll-matrix builder the sprite matrix `0x823d69e0` uses; FACTS "Sprite angle handedness" (CONFIRMED 2026-11-07) shows a positive roll there turns counter-clockwise on screen in the y-up layer space. The light passes -tilt in the same y-up space (translation (x - viewW / 2, viewH / 2 - y)), so the picture turns **clockwise on screen for tilt > 0 = Godot rotation +tilt**: the built sign is right.
- Godot (`gimmick_light.gd`) matches all three (cone `BLEND_ADD`, the other quads normal, offsets 0 except -59, rotation +tilt); only the comments still call the sign INFERRED.

**Godot fix list (Pass 3; Sonnet, comments only)** (fix 8 built 2026-12-05, godot ec67022, light_test 0 fails):
8. `gimmick_light.gd` lines 11-12 and 109: replace "(DirectXMath sign INFERRED)" / "Only the rotation sign follows DirectXMath (INFERRED)" by "rotation sign CONFIRMED (0x8228e288 roll = FACTS Sprite angle handedness; docs light.md Pass 3)"; note the cone blend `0x82931b60` = 0x00010106 additive and offsets (0, 0) from `0x82931ac0`. No behaviour change, no new test (`light_test` must still pass).

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_light.gd`, together with warpFrame)
1. `StageObjects`: `light` -> lamp (x, y - 8), two-way p0, angle p1 deg, start side p2; children = its warpFrames.
2. At load: place each child at the beam end (lamp + rotation of (0, -74) by -angle; mirrored for the second child) and send the active side.
3. Lever toggle / set -> lock lever (0x20b), 0.4 s swing between -+angle, 0.1 s, new side to the children, unlock (0x20c).
4. Draw the three wpicture00 pictures. (First built as a stand-in; replaced by pass 2 fixes 6-7 from `0x823961a0`, 2026-11-14.)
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
- [x] 8. Draw (built from `0x823961a0`; blend `0x82931b60` additive, offset default (0, 0) and rotation sign CONFIRMED 2026-12-05, Pass 3; fix 8 = comments only)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (`light_test`, `light_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No open INFERRED / INFERRED items: cone blend (additive `0x82931b60`), offset default (0, 0), rotation sign (+tilt in Godot), beam points, swing 0.4 s / settle 0.1 s were all CONFIRMED from Xenon (Pass 3, 2026-12-05).
    - Shipped: `GimmickLight` (`gimmick_light.gd`): states 0..3, 0x206 / 0x20a to the two warpFrame children, lever `0x209` / `0x20a`, `0x20b` / `0x20c` lock via `LeverSwitch.lock()` / `unlock()`, three quads at layer 3 (depths 5065.536 / 5131.072 / 5196.608), cone additive at lamp + (0, -59), no online slot. Not seen in play.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 twin (EBOOT): **`Gimic::Light`** (`_ZTVN5Gimic5LightE`, 31 slots, base `Gimic::Base`; `Gimic::LightningWeather` is a different class, lightningWeather.md). 8 own slots incl. 2 dtors: Initialize 3 (`0x0037d054`, 56 B), Terminate 4 (`0x00340bcc`), PostUpdate 8 (`0x0034086c`), Draw 10 (`0x003710c0`), ReceiveMessage 17 (`0x00339360`), SetParameter 19 (`0x00333f14`); **no PreUpdate / UpdateSerial / NetReceiveMessage override** = the doc's 'no region, no SE, no online slot'. Xenon slot N = PS3 slot N + 1 for N >= 1 (docs/re/ps3_demo_symbols.md step 3): Load `0x82395810` = Initialize (+ `loadTexture()` / `isLoadBusy()`), `0x82395910` = Terminate (`releaseTexture()`), Update `0x82395968` (states 0..3) = PostUpdate, Draw `0x82395c38` = Draw, message `0x82395d28` (0x209 / 0x20a) = ReceiveMessage, Init `0x82395758` = SetParameter.
    - Named helpers match: `notifyPos()` (2008 B) = beam points `0x82395d88` (0x206 to the children), `notifyValue()` = side message `0x82396088` (0x20a byte), `setValue(bool)` = target side, `lockActionObject()` / `unlockActionObject()` = 0x20b / 0x20c to the remembered sender, `DrawTexture(gs::TextureData*, Point2 const&, Point2 const&, float, unsigned int, float, unsigned int, gs::Shader const*)` = the quad helper `0x823961a0` (texture, point, offset, angle, + depth / flags / shader), `initTexSetting()`. The Xenon `Load` also sends the beam points while PS3 `Initialize` is 56 B and `notifyPos` is separate: where the call sits is unread (not a behaviour difference). No child classes (the paintings are the separate `Gimic::WarpFrame`). INFERRED names; shipped values Xenon-read.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - Names only: the 8-argument `DrawTexture` (2308 B) names the quad-helper arguments (angle, colour / flags, depth, shader), a named cross-check of the cone additive blend if a PS3 Ghidra read is wanted; both blend and offsets are already CONFIRMED from Xenon image words.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - Nothing INFERRED left for the demo to settle. Left open: only the unread call site of the beam points (Xenon Load vs a PS3 `notifyPos` call from state 0 / `Initialize`); it has no gameplay effect (the points are sent before the first frame either way).

Read against the original side by side 2026-12-27 (M8/06): update `0x82395968`, draw `0x82395c38` in raw code: same as ours.
