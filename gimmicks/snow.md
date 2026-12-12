# snow (level object): falling snow flakes (00_01 weather)

Gimmick class `snow` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a6060`, name fn `0x823a6050`. **RE (Opus, 2026-11-13 / 14): class, data, spawn, draw, flake init / step / corners read; built (fix lists below).** Purely visual. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_01 (both sets), four objects at (0, 0) / (0, 0) / (1800, 0) / (2800, 0) with params {mode, count, w, h}: #84 [0, 25, 0, 0] (screen snow, 25 flakes), #85 [1, 70, 1200, 220], #86 [1, 25, 440, 420], #87 [1, 70, 1520, 220] (area snow: rect from the object point, w x h).

## Godot
Built 2026-11-14 (Sonnet, fix list 1-2 and pass 2 fix list 4-7): `godot/gimmicks/gimmick_snow.gd` (`GimmickSnow`), registered as `snow`; mode / count / area from the params; flakes placed at x rand(0, w), 10..20 px **above** the area top (y up), velocity (a, b) per **frame** (x +-0.3, fall 0.3..1.2 px), rotation += c dt, alpha in at 2 / s to 0.7, out at 5 / s after leaving the area (y below the bottom, x outside), then re-placed with a fresh fade-in; 1 x 1 px squares (mode 0: zoom px, node scaled 1 / zoom and counting screen px, height x zoom), white; **mode 0 camera drift**: class k = rand(0, 2) moves (1 - 0.1 k) x the camera movement against the scroll (the node follows the view corner, the drift is the view top-left delta in screen px; mode 1 class 2, no drift); mode 0 on `DrawOrder.BG2`, mode 1 on `DrawOrder.FRONT`. Test `tests/gimmicks/snow_test.gd`, render `tests/tools/snow_render.gd`. **Settled since:** the mode-0 drift sign was read 2026-12-06 (`0x823a6850`: dx = -(cx - prev), dy = cy - prev; fix 8 built) and the flake **colour white** is corroborated by the PS3 twin (`SnowObject::SetVertex` writes vertex RGB 1.0, A = flake alpha; PS3 audit 2026-12-12) in addition to the shader name `dchd_constant_color`; the **mode-1 exit test** (relative to the area: x in (x0, x0 + w), y > y0 - h) is CONFIRMED against PS3 `SnowObject::IsInsideScreen` and the Xenon step. Remaining minor: the flake depth value 100 (`0x821c4464`) is read but mapped to a layer choice (BG2 / FRONT), not the raw 100. Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c`, `QF.py` (`0x823a65d0`, `0x823a6df8`) and listings (exe 0.0.2.4).

**Routines** (vtable `0x821e7550`, create `0x823a6060` -> ctor `0x823a60b8`): +0x00 dtor `0x823a6168`; +0x08 Load `0x823a6398` (shader `dchd_constant_color` -> `+0xfc`); +0x0c Unload `0x823a63e8` (frees the flakes, releases the resource slot `+0xf4`); +0x1c Update `0x823a64a0`; +0x24 Draw `0x823a6568` -> `0x823a69e0`; +0x48 Init `0x823a62a0` (listing); no region slot (**no collision, not breakable**), message = base, no online slot.

**Init `0x823a62a0`**: ready byte `+0xe4` = 1; **mode `+0xec` = p0 (>= 2 -> 0)**, **count `+0xf0` = p1**. Mode 0 (screen): area origin `+0x110` = -0.5 x screen width, `+0x114` = 0.5 x screen height... (`0x8291cfac` / `0x8291cfb8` render size globals), width `+0x118` = screen width, height `+0x11c` = 220 (`0x821d5958`). Mode 1 (world area): origin (x, y), width p2, height p3 (floats). Ctor defaults: `+0x118` = 1280, `+0x11c` = 720.

**Update `0x823a64a0`**: state 0: once ready, **spawn `count` flakes** (`0x823a66f0`: flake objects of 0xc0 B, vtable `0x821f487c`, each placed by `0x823a65d0`), Init slot vt+0x60 -> 2 (state 1 only waits for a resource slot that this class never fills). State 2: per frame `0x823a6850`: mode 0 adds the camera's movement since last frame (`0x82473068`) so the screen snow drifts against the scroll; each flake steps (`0x823a6df8(dt, area x, y, width, height x zoom, camera dx, dy)`) and is **re-placed (`0x823a65d0`) when it leaves the area**.
**Flake placement (`0x823a65d0`)**: x = rand(0, width), y = rand(10, 20) (from the area top), mode 0 also adds the area origin and a depth z = rand(0, 0.5); then `0x823a70f0(x, y, z, rand(-0.3, 0.3), rand(-1.2, -0.3), rand(-0.3, 0.3))` (velocity / spin terms of the flake; per-frame use in `0x823a6df8`, Open).

**Draw `0x823a69e0`**: one item with 4 vertices per flake (the flake's 4 corner points), untextured constant colour (`dchd_constant_color`), vertex alpha = flake `+0x90` x 255 (`0x821ddf30`); **mode 0: layer 1 (BG2, behind the room), screen-fixed; mode 1: layer 5 (FRONT, in front of everything), translated to the area origin**; depth `0x821c4464` (static float of the TU, value read at build time), flags `|= 4 | 0x1c0`.

**Effects / sounds / save**: none besides the flakes.

### Open (roadmap M4/09)
- (Flake step / init and the depth value: read 2026-11-14, pass 2 below.) Sign of the camera movement handed in by `0x823a6850` (`0x82473068`) not checked.

### RE pass 2 (Opus, 2026-11-14): flake init `0x823a70f0`, step `0x823a6df8`, corners `0x823a7228`
CONFIRMED from `ppcd.py` + `vmx128.mjs` listings (VMX code) unless tagged. Flake object (0xc0 B, ctor in `0x823a66f0`): size `+0x14 / +0x18` = **1.0 x 1.0**; fade state `+0x10`; position `+0x20` (x, y, z; layer space, y up); scale `+0x30`; rotation `+0x40` (only z changes); 4 corner points `+0x50..+0x8c`; alpha `+0x90`; velocity `+0xa0`; spin `+0xb0`; drift class `+0xb4`.
- **Init** (`0x823a70f0`, called by the placement `0x823a65d0`): state 0, alpha 0, corners 0, **position (x, y, z)**, **scale (1, 1, 1, 1)** (`0x821f8ab0`), rotation 0, **velocity (a, b, 0, 0)** with a = frand(-0.3, 0.3), b = frand(-1.2, -0.3) (`0x821d5934`, `0x821d593c`, `0x821c1240`), **spin c = frand(-0.3, 0.3)**, **drift class k**: mode 0 = rand(0, 2) (0 or 1), mode 1 = 2. Placement: x = frand(0, width), y = frand(10, 20) (`0x82103b00` 10, `0x820f8cdc` 20); mode 0 adds the area origin (`+0x110 / +0x114`) and z = frand(0, 0.5).
- **Step** (`0x823a6df8(dt, x0, y0, w, h x zoom, cam dx, cam dy)`), every frame:
  1. **position += velocity, per frame (not scaled by dt)**: a = up to 0.3 px sideways and b = 0.3..1.2 px downward per frame (y up: b < 0 falls).
  2. **rotation z += c x dt**, wrapped to (-pi, pi] (round-to-nearest of angle / 2 pi, `0x821df6bc` = 1 / 2 pi).
  3. **k != 2 (mode 0 flakes)**: scale = (zoom, zoom, zoom, zoom) (`[0x8291d9b8]+0x298`, 1 without a renderer) and **position += ((1 - 0.1 k) x zoom x cam dx, zoom x cam dy)** (`0x821037d8` 0.1): two parallax classes, 1.0 and 0.9 on x. Mode 1 flakes (k = 2) keep scale 1 and get no drift.
  4. dt > 0: corners (`0x823a7228`): (-0.5, -0.5), (-0.5, +0.5), (+0.5, +0.5), (+0.5, -0.5) x size, through scale / rotation / position (`0x8238c2c8` builds the matrix): **a 1 x 1 px square (zoom px on screen for mode 0)**, turned by the spin.
  5. Fade (`+0x10`): **0: alpha += 2 dt up to 0.7** (`0x821d8f38` 2, `0x82103bc8` 0.7) -> 1; **1: leaves the area when y <= y0 - h or x <= x0 or x >= x0 + w** -> 2; **2: alpha -= 5 dt** (`0x821d8700`); at 0 the step returns 1 and the caller re-places the flake (new init: fades in again).
- **Draw alpha** = `+0x90` x 255: at most 0.7 x 255 = 178. **Depth `0x821c4464` = 100.0** (read from the image). Colour from `dchd_constant_color` (constant white, INFERRED from the shader name).

**Godot fix list (pass 2; `gimmick_snow.gd`)**:
4. Flakes: 1 x 1 world px squares (mode 0: zoom px on its screen layer), rotation += c dt (c = frand(-0.3, 0.3) rad/s), velocity (a, b) applied **per frame** (60 fps: x up to +-18 px/s, fall 18..72 px/s), y up -> Godot y += -b.
5. Fade in at 2 / s to alpha 0.7, out at 5 / s after leaving the area (bottom y0 - h in y-up = area top + h, or the sides), then re-place (x frand(0, w), y frand(10, 20) from the top).
6. Mode 0: per flake k = randi() % 2; each frame x += (1 - 0.1 k) zoom cam_dx, y += zoom cam_dy from the camera movement (signs read 2026-12-06, "Reads of 2026-12-06": against the scroll on x, **with** the camera on y; superseded by fix 8); mode 1: no drift.
7. Depth 100 on its layer (BG2 for mode 0, FRONT for mode 1). Test: alpha ramps (0.35 s to 0.7, 0.14 s out), per-frame velocity, k parallax factor, re-place after leaving; render.

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_snow.gd`, decoration)
1. `StageObjects`: `snow` -> mode / count / area from the params.
2. Flakes: count quads, placed at rand(0, w) x rand(10, 20), velocity rand(-0.3..0.3, -1.2..-0.3), re-placed when they leave the area; mode 0 screen-space behind the room with camera drift, mode 1 world area in front (layer 5).
3. Write out the flake step from `0x823a6df8` (Open) before tuning the look; render only (no gameplay tests).

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; listings `0x823a6880..0x823a69bc` with `vmx128.mjs`, `0x82473068..0x824731f0`, world-to-screen `0x824731f0`; STAGES.md "Draw order" layer setup)
- **Camera point** `0x82473068` (CONFIRMED): cx = (view x `+0x2e0` + look x `+0x2e8` + W x 0) / zoom, **cy = -(view y `+0x2e4` + look y `+0x2ec`) + H x 0) / zoom** (`fadds` then `fneg f12` at `0x82473170`; the screen-size terms use the (0, 0) vector `0x82931ac0`). The view offset is in y-down px (world x zoom, top-left: `0x824731f0` maps y to y-up as view y - y x zoom; the model eye uses -view y, STAGES.md), so (cx, cy) is the camera's top-left in y-up units.
- **Drift arguments** (`0x823a6850`, CONFIRMED): the previous point is kept at `+0x120 / +0x124`; **dx = -(cx - prev x)** (`fsubs f13` + `fneg f28`), **dy = cy - prev y** (`fsubs f29`, not negated); passed as f6 / f7 to the step `0x823a6df8`, which adds ((1 - 0.1 k) x zoom x dx, zoom x dy) to the flake position (y up, screen-fixed layer 1 BG2: layer 1 gets no per-frame view, STAGES.md "Per frame").
- **Result**: a camera move of (Dx, Dy) screen px (y down) moves a mode-0 flake by **(-(1 - 0.1 k) Dx, +Dy)** on screen: horizontally against the scroll (factor 1.0 / 0.9 by class), **vertically with the camera at full rate, no class factor** (the camera going down carries the screen snow down with it; a world-fixed point would go up). Godot (`gimmick_snow.gd`: `f.p -= cam * (1 - 0.1 k)` on both axes) is right on x and wrong on y (sign and factor): fix 8.
- Rule 9: not an enemy-owned object (decoration, no box).

### Godot fix list 3 (BUILT 2026-12-06, godot 12e1ca1, snow_test 0 fails; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_snow.gd`, test `tests/gimmicks/snow_test.gd` or the existing snow test)
8. Mode-0 drift per the exe signs: `f.p.x -= cam.x * (1.0 - DRIFT_STEP * f.k)`, `f.p.y += cam.y` (no class factor on y); update the comment on line 9 / 91 ("against the scroll on x, with the camera on y, exe 0x823a6850 dx = -(cx - prev), dy = cy - prev with cy y-up"). Test: a camera step of (+10, +10) px moves a class-0 flake by (-10, +10) and a class-1 flake by (-9, +10) on screen.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (all read, built)
- [x] 2. Spawn and data (built: fix list 1)
- [x] 3. State machine (built: spawn, re-place)
- [x] 4. Collision (RE done: none)
- [x] 5. Interaction (RE done: none)
- [x] 6. Hit and break (RE done: nothing to hit, not breakable)
- [x] 7. Effects (flake step / fade / drift built from the listing; drift sign fix 8 built 2026-12-06; mode-1 exit test confirmed vs PS3 2026-12-12)
- [x] 8. Draw (1 x 1 squares, alpha <= 0.7; colour white corroborated by PS3 `SetVertex` + shader name, PS3 audit 2026-12-12; drift sign fix 8 built 2026-12-06)
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none)
- [x] 11. Docs (this doc + FACTS line; open items on the roadmap)
- [x] 12. Render + test (`snow_test`, `snow_render`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included — CLEAN (RE 2026-12-12, no fix items)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Flake **colour white**: INFERRED from the shader name `dchd_constant_color` (Xenon `0x823a6398` Load); shipped white (1 x 1 px squares, alpha <= 0.7, `[x] 8`).
    - Mode 1 flake exit test (relative to the area: x <= 0 / x >= w, y below h): INFERRED, shipped as that.
    - Flake depth value 100 (`0x821c4464`): read, but not mapped inside the layer band (mode 0 BG2, mode 1 FRONT); shipped as layer choice, not the raw 100.
    - Mode-0 drift sign: was INFERRED, now read 2026-12-06 (`0x823a6850`, dx = -(cx - prev), dy = cy - prev) and fix 8 built (godot 12e1ca1); the Godot paragraph in the doc (line 9) still says "Still INFERRED" for it (stale text, left unedited per scope).
    - Not seen in play (doc line 9).
  - [x] b. Shipped behaviour cross-checked against the PS3 class: structure lines up and the two banked questions are resolved (RE 2026-12-12, below), CLEAN. PS3 twin `Gimic::Snow` (7 own rows incl. 2 dtors): Initialize (3) = Xenon +0x08 Load (PS3 `loadTexture()`); Terminate (4) = +0x0c Unload (`releaseTexture()` / `releaseSnow()` = frees the flakes); PostUpdate (8) = +0x1c Update (`createSnow(count)` = spawn `count` flakes `0x823a66f0`, `updateSnow(float)` = per-frame `0x823a6850`, `resetSnow(SnowObject&)` = re-place `0x823a65d0`); Draw (10) = +0x24 (`drawSnow()` `0x823a69e0`); SetParameter (19) = +0x48 Init. No PreUpdate row = Xenon "no region slot (no collision, not breakable)": agrees; no ReceiveMessage / NetReceiveMessage = base message, no online slot: agrees. Child `Gimic::Snow::SnowObject` (dtor-only vtable; non-virtual `Update(7 floats)` = flake step, `ResetParam`, `IsInsideScreen(4 floats)`, `UpdateVertex`, `SetVertex(VERTEX_PNCT*)`) = the 0xc0 B flake object (vtable `0x821f487c`). The one structural difference (PS3 writes a textured `VERTEX_PNCT` quad; Xenon draws untextured `dchd_constant_color` 1 x 1 squares) is a platform / port difference, not a Xenon finding (see c). No fix-list item.
  - [x] c. More the demo gives, with the two questions answered (**PS3 audit RE 2026-12-12**, section below):
    - **Colour = white.** PS3 `SnowObject::SetVertex` (`0x0034474c`) packs vertex colour = (1.0, 1.0, 1.0, flake-alpha): the alpha byte = `[flake+0x80] * 255`, the three RGB bytes come from the 0xffffff constant (`li r0,-0x100` -> `0xffffff00 | alpha`), each channel then `/255` (`[r2-0x5f0]`) to a float; white RGB, per-vertex alpha. Corroborates the Xenon INFERRED white: the Xenon draw `0x823a69e0` writes per-vertex alpha `[flake+0x90] * 255` (`0x821ddf30`) and the RGB comes from the `dchd_constant_color` material uniform (white). The exact Xenon RGB register is not cleanly readable in the VMX byte-pack of `0x823a69e0`, but nothing suggests non-white and the PS3 twin writes white, so white is strongly corroborated (left as the one open-ish item in d).
    - **Texture: PS3 only.** PS3 `loadTexture()` (`0x0032ddcc`) builds a filename (base string table `[r2-0x6a0][idx]` + suffix, indexed by field +0xe4), `FileManager::Load`s it and stores the texture hash at +0xf0, and `SetVertex` writes UVs -> the PS3 flake is a textured quad. The Xenon/shipped flake uses the untextured constant-colour shader `dchd_constant_color` and a 1 x 1 square (Xenon Load `0x823a6398` / draw `0x823a69e0`). This is a demo / port difference; the shipped Xbox 360 build is untextured, and the Godot build (untextured white squares) is faithful. No fix.
    - **Mode-1 exit test: CONFIRMED.** PS3 `SnowObject::IsInsideScreen(x0, y0, w, h)` (`0x0033fcb0`) returns inside iff pos.x in (x0, x0 + w) and pos.y > (y0 - h); outside when pos.y <= y0 - h (below bottom) or pos.x <= x0 or pos.x >= x0 + w. Matches the Xenon step `0x823a6df8` fade-state-1 test exactly (area-relative), so the previously-INFERRED mode-1 exit is confirmed. `updateSnow` (`0x003766e4`) gets the camera via `Screen2D::ScreenFullHD2World` (= Xenon `0x82473068`) and calls `resetSnow` when `SnowObject::Update` reports a flake left the area, matching the Xenon re-place flow.
  - [x] d. Settled and recorded above / in FACTS.md: mode-1 exit test (CONFIRMED vs PS3 + Xenon), drift sign (already fix 8). **Left open with reason:** the flake RGB is INFERRED white — the Xenon constant-colour material uniform is set outside the draw routine and the vertex RGB word is obscured by the VMX byte-pack in `0x823a69e0`; PS3 writes white and the shader name is `constant_color`, so white is strongly corroborated but the exact Xenon RGB register is unread (not behaviourally material; the flake is white either way). No `[PS3]`-only compiled data (the PS3 texture is not part of the shipped Xenon flake).

### PS3 audit RE (2026-12-12, Opus): flake colour, texture, exit test
PS3 `Gimic::Snow` disassembled from `game/ps3demo/elf/USRDIR/EBOOT.BIN` (PPC64 BE, capstone); values stay Xenon-sourced, the PS3 side cross-checks structure. Routines read: `SetVertex` `0x0034474c`, `loadTexture` `0x0032ddcc`, `IsInsideScreen` `0x0033fcb0`, `resetSnow` `0x00339ec4`, `updateSnow` `0x003766e4`. See sub-steps b / c / d for the findings. Summary: colour white (corroborated), the PS3 texture is a port-only addition (Xenon is untextured `dchd_constant_color`, shipped faithfully), mode-1 exit test confirmed. CLEAN, no `PS3-snow-n` items.
