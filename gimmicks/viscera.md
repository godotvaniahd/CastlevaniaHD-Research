# viscera (level object): pulsing normal-mapped flesh tube (00_02 backdrop decoration)

Gimmick class `viscera` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823bd0c8`, name fn `0x823bd0b8`. **RE (Opus, 2026-11-13 / 14): class, data, update, collision, draw and the mesh formula read; built (fix lists below).** Purely visual. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- 00_02 object 0 at (1952, 1152) (both sets), params p0..p9 = 8, 1, 1200, 32, 2, 12, -1 (0xffffffff), 0x333333ff, 10.0 (f32), 7.0 (f32).

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_viscera.gd` (`GimmickViscera`), registered as `viscera`; Init params, the Update state machine (scroll 0.1 /s, wobble 0.4488 rad/s, clock, light sway 0.16) and the **draw (pass 2 fix list 4-6)**: the 32 x 24 quad disc rebuilt every frame (`build_arrays`, `edge_radii`: the formula of "RE pass 2", y-down (r cos, -r sin), u = 1 - row / 24 - scroll, v = i / 32, colour lerp p6 -> p7 per ring, RGBA byte order INFERRED), drawn with `draw_mesh` through a canvas shader (colour x normal map `tex_viscera_nrm`, `light_dir` = (sin a, 0, cos a), a = 0.16 sin(clock pi + pi / 2) every frame), z = layer 2 depth 5000 band (behind the room tiles). Test `tests/gimmicks/viscera_test.gd` (mesh arrays), render `tests/tools/viscera_render.gd` (frames at 0..4 s). The `dchd_normalmap` shader body was decoded 2026-12-07 from the PS3 RSX microcode and built ("Shader" below; the n . L stand-in is gone). **Still INFERRED**: the axis the light angle tilts about (the `0x8228e288` matrix build in `0x823bd540`) and x = r cos (VMX lane lost); the mesh is the read formula.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` listings (exe 0.0.2.4).

**Routines** (vtable `0x821e7fc0`, create `0x823bd0c8` -> ctor `0x823bd120`): +0x00 dtor `0x823bd200`; +0x08 Load `0x823bd3e0`; +0x0c Unload `0x823bd4e8`; +0x1c Update `0x823bd540`; +0x24 Draw `0x823bd910` (2080 B); +0x48 Init `0x823bd2d0` (listing); **no region slot** (+0x10 stub): **no collision, no hurt box, not breakable**; message = base; no online slot.

**Init `0x823bd2d0`**: centre `+0xe8 / +0xec` = (x, y); `+0xf0` = p0 (8); `+0xf4` = p1 (1.0), `+0xf8` = p2 (1200.0), `+0xfc` = p2 - p1 (the tube depth range); `+0x100` = p3 (32, segments round the tube), `+0x104` = p4 (2), `+0x108` = p5 (12) (p4 x p5 = 24 rows along it); `+0x10c` = p6 (colour 0xffffffff), `+0x110` = p7 (colour 0x333333ff); **scroll speed `+0x118` = 1 / p8 (0.1 /s)** (0 when p8 == 0); **wobble speed `+0x11c` = pi / p9 wrapped to [0, 2 pi)** (0.4488 rad/s).

**Load `0x823bd3e0`**: shader `dchd_normalmap` -> `+0x144`; from `data/arc/viscera.arc`: `tex_viscera.dds` (colour, `+0x124`) and `tex_viscera_nrm.dds` (normal map, `+0x134`); one draw item with p3 x p4 x p5 x 4 vertices (`+0x148`); light colour `+0x154` = 1.0.

### Shader: `dchd_normalmap` (decoded 2026-12-07, Opus, from the PS3 demo's RSX microcode)
The Xbox 360 copy (`data/shader/dchd_normalmap.gsp`) is Xenos microcode decoded with tools/xenos_ps_dis.py; the PS3 demo ships the same Cg shader as RSX microcode (`USRDIR/data/shader/dchd_normalmap.fpo`, 14 slots), decoded with `tools/rsx_fp_dis.py` ([re/rsx_fragment_programs.md](../re/rsx_fragment_programs.md)). Used by viscera and the cell types 3..5 ([cell.md](cell.md)). CONFIRMED [PS3] (microcode):
```
000  TEX     R0, f[TEX0], TEX0                 ; base = Material_0(uv0)
010  DP3     R2.x, C, C                        ; C = MaterialParams[0] (patched into slots 020 / 080)
030  TEX     R1.xyz, f[TEX1], TEX1             ; Material_1(uv1) = normal map
040  MAD     R1.xyz, R1, 2, -1                 ; n = 2 nrm - 1 (inline const {2, -1, 0, 0})
060  MOV     R1.w, R0.w                        ; alpha = base.a
070  DIVSQ   R2.xyz, C, R2.x                   ; L = C.xyz / sqrt(C . C)
090  DP3     R1.x, R2, R1                      ; L . n
0a0  DIV     R0.w, R1.x, R2.z                  ; f = (L . n) / L.z
0b0  MUL     R1.xyz, R0.w, R0                  ; base.rgb x f
0c0  MOVH    H0, f[COL0]
0d0  MUL     H0, R1, H0                        ; output (H0) = (base.rgb x f, base.a) x vertex colour
```
- **out.rgb = Material_0.rgb x f x Color.rgb, out.a = Material_0.a x Color.a, f = dot(normalize(L), 2 Material_1.xyz - 1) / normalize(L).z.**
- L = `MaterialParams[0].xyz` = the light vector (viscera: the swaying axis below; cell: the controller's cone vector). Only its direction counts (normalized in the shader); `.w` is not read.
- The division by L.z makes a flat normal (0, 0, 1) give f = 1 for any tilt: the light only moves the shading of the bumps, it never dims the flat surface. Faces turned towards the light go above 1, faces turned away below 0.
- No `_sat` and no clamp anywhere: f and the result are unclamped in the shader (output written to the half register H0); the 8-bit colour target clamps to 0..1. The normal is not renormalized after the unpack.
- `TexCoord1` = `TexCoord0`: `dchd_normalmap.vpo` is `dchd_default.vpo` plus one instruction, a byte copy of the TexCoord0 move with only the output register changed (only input `IN.TexCoord0`, no extra constant). So colour and normal map share the UV (and the scroll).
- Declared but not referenced (isReferenced 0): `Material_2` and `MaterialParams[1..3]`. So the light colour `+0x154` (= 1.0) cannot reach the pixel unless the Draw folds it into `MaterialParams[0]` (direction only) or the vertex colour; with 1.0 it changes nothing either way, which call writes it was not traced (INFERRED: unused).
- Xbox cross-check (why this counts for Xenon although METHOD.md treats the PS3 demo as a naming aid): a shader is a compiled data file of the same source, not PS3 game code. The Xbox `dchd_normalmap.gsp` pixel blob has the same inputs (`_gs_ps_parameter_MaterialParameters`, sampler array `_gs_ps_sampler_Material`, ps_3_0) and its literal table holds the same unpack pair -1.0 / 2.0 (file 0x350 / 0x354). Xbox pixel slots 2?3 fetch normal and base. Slots 4?9 normalize c3 in zxy order, unpack the normal with c255, then multiply the dot product by reciprocal normalized z. Slots 10?11 multiply base RGB by that factor and vertex RGB. The parallel scalar export prints as muls_prev, so the alpha formula above remains PS3-sourced.
- Godot: `GimmickViscera.SHADER` and `GimmickCell.NORMAL_SHADER` are this formula 1:1 (explicit clamp 0..1 for the 8-bit target), built 2026-12-07; viscera_test checks it.

**Update `0x823bd540`**: state 0: both textures loaded -> their samplers set to wrap, Init slot vt+0x60 -> 1. State 1: **scroll `+0x114` += 1 / p8 x dt** (wrapped to [0, 1)), **wobble phase `+0x11c` += its speed x dt** (wrapped), clock `+0x15c` += dt; a light direction (corrected 2026-11-16, Opus batch 5, listing `0x823bd5cc..0x823bd64c`; the old "0.16 (`0x821df94c`)" is not loaded here): with t = clock `+0x15c`, **a = (pi/6) cos(pi t / 2)** (= sin(t pi/2 + 3pi/2) x `[0x821df93c]` -pi/6) and **b = -(pi/6) sin^2(pi t / 2)** (= (0.5 - 0.5 sin(t x 2pi x 0.5 + pi/2)) x -pi/6, `[0x828f8270]` = 2 pi, CONFIRMED 2026-12-05: see pass 2), `0x8228e288(a, b, 0)` rotates the constant (0, 0, 1, 1) (`0x821f8fb0`) and the result goes to `+0x14c..+0x158` (`+0x158` = 0): the same cone construction as cellController's sway, here with a 4 s x period and a 2 s y period (a tilt that never goes positive in y). Lane order of the rotated vector as cellController.md (INFERRED (cos a sin b, -sin a, cos a cos b), strong since the 2026-12-05 re-read there: same routine `0x8228e288`, a = pitch, b = yaw; only the last VMX step is library-matched).

**Draw `0x823bd910`**: the item's vertices are rebuilt every frame: p3 = 32 segments round x 24 rows along a tube centred on (x, y), radius modulated by sin waves of the segment angle and the wobble phase (`0x821c0710` = 1.2 offset, x `+0xfc` / rows), texture v = row / rows - scroll, u = segment / 32; vertex colours p6 / p7, light vector `+0x14c..`; shader `+0x144`; **layer 2, depth 5000** (`0x828f8284`, behind the room tiles' band) (`0x82472dc8(item, 2, 0)`).

**Effects / sounds / save**: none.


### Open (roadmap M4/09)
- ~~Shader body of `dchd_normalmap`~~: decoded 2026-12-07 from the PS3 demo's RSX copy ("Shader" above) and built. Still open: the light vector's lane order (the axis the angles turn about, strong INFERRED as cellController).
- (Mesh formula: read 2026-11-14, pass 2 below.) `[0x828f8270]` = **2 pi** and `[0x828f8284]` = **5000** are initialised data in the image (words `0x40c90fdb` / `0x459c4000`), not BSS. `xref.py` finds no writer of `0x828f8270`, only the two viscera reads (`0x823bd5f8`, `0x823bd9f0`). CONFIRMED 2026-12-05 (the old "BSS globals set by static initialisers" was wrong).

**Godot fix 7 (BUILT 2026-11-16: `light_ab()` / `light_vec()` drive the shader `light_dir`; viscera_test)** (Sonnet; `gimmick_viscera.gd`; Opus batch 5 read): replace `LIGHT_AMP` 0.16 / `light_angle()` by the read light: a = (pi/6) cos(pi t / 2), b = -(pi/6) sin^2(pi t / 2) (t = the clock), `light_dir` = (cos a sin b, -sin a, cos a cos b) (lane order strong INFERRED as cellController, 2026-12-05); the shader itself was decoded and built 2026-12-07 ("Shader").

### RE pass 2 (Opus, 2026-11-14): tube mesh `0x823bd910`
CONFIRMED from `re/xe_decompiled.c` unless tagged. The x lanes were read from the listing on 2026-12-05: `0x823bdb88..0x823bdbb4` keeps f30 = sin(theta_a + pi/2) = cos theta_a, f29 = sin theta_a, f28 = cos theta_b and f27 = sin theta_b. `0x823bdd50..0x823bdd90` stores x = r cos theta and y = r sin theta per corner, so **x = r cos theta is CONFIRMED** (it was INFERRED by symmetry). N = p3 = 32 segments, R = p4 x p5 = 24 rows, step = (p2 - p1) / R = 49.96, phase = `+0x11c` (wobble), scroll = `+0x114`; `K` = `[0x828f8270]` = **2 pi** (initialised data, CONFIRMED 2026-12-05).
- **It is a flat 2D "tunnel" disc, not a 3D tube**: rings of growing radius around (x, y), drawn in the layer plane.
- **Edge angles**: segment i (0..N-1) spans edge angles theta_a = theta(i) .. theta_b = theta(i + 1) with **theta(k) = -k x 2 pi / N (mod 2 pi)** (theta(0) = 0, then (N - 1) 2 pi / N, ...: the mesh winds clockwise in y-up).
- **Edge wave**: w(k) = **pi x cos(2 pi k / N + phase)** for k = 1..N-1; edges 0 and N both use w(1) (the exe computes the first value once with k = 1 and reuses it at the seam).
- **Radius per row** (independent per edge, accumulated from the centre): r(k, 0) = p1 = 1; **r(k, j + 1) = r(k, j) + step x (1.2 + cos(2 pi (j % p5) / p5 + 2 pi (j / p5) / p4 + w(k)))** (`0x821c0710` 1.2; integer j / p5). So each edge's rings breathe with the wobble; max radius ~ (p2 - p1) x 2.2 = 2640 px, average 1440.
- **Vertices** (quad per segment i and row j, 4 vertices of 0x28 B: x, y, z = 0, w = 1, colour, u, v): corners (r(i, j+1), theta_a), (r(i, j), theta_a), (r(i+1, j), theta_b), (r(i+1, j+1), theta_b); **position = (r cos theta, r sin theta)** in the layer's y-up space around the centre; **u = 1 - row / R - scroll** (row = j or j + 1), **v = i / N or (i + 1) / N**; **colour = lerp(p6, p7, row / R) per byte** (`0x825bfdd8`, clamped: white at the centre to 0x333333ff at the rim).
- **Transform**: translation (x - viewW / 2, viewH / 2 - y) only (stage point to layer origin, as lightningWeather.md / light.md): the disc is centred on (1952, 1152), world-aligned, no scale.
- **Submit**: layer 2, depth `[0x828f8284]`, blend `0x10706` normal alpha, flags 4 | 0x40 | 0x80 | 0x100, item `+0x47` = 3 (the normal-map shader `+0x144`), normal map `+0xe4`, light vector `+0x14c..+0x158` copied to the item `+0x50..+0x5c`.

**Godot fix list (pass 2; `gimmick_viscera.gd`)**:
4. Build the disc mesh each frame (ArrayMesh or `draw_polygon` per quad) with the formula above: 32 x 24 quads, y-down Godot position = centre + (r cos theta, -r sin theta), UV (1 - row / 24 - scroll, i / 32), vertex colour lerp(p6, p7, row / 24); repeat-wrapped texture `tex_viscera`.
5. Normal-map lighting: a CanvasItem shader with `tex_viscera_nrm` as NORMAL_MAP and the swaying light direction from the Update (0.16 x sin(2 pi 0.5 t + pi / 2) angles); layer 2 band depth 5000 (behind the room tiles).
6. Render: 5 frames over 4 s (wobble and scroll visible).

### Godot fix list (Sonnet; new `godot/gimmicks/gimmick_viscera.gd`, decoration)
1. `StageObjects`: `viscera` -> params as above; textures from `viscera.arc` (colour + normal map; add to `rebuild_assets.mjs` if not extracted).
2. A tube mesh (32 x 24) at (1952, 1152) drawn far back (layer 2 band, depth 5000), texture scrolling 0.1 /s, wobble 0.4488 rad/s, normal-map light swaying 0.16 rad. **Fixed 2026-12-04:** `DrawOrder.layer_depth` clamped layer-2 depths below 10000 to just in front of `_bg.arc`, so the disc covered the bg picture; now it draws behind it (`STAGE_BG - 1`) and shows only through the bg hole, as in V's Xenia capture. **Also 2026-12-04:** the disc never redrew (no queue_redraw: it stood still while Xenia animates it); now redrawn every frame on a shared 33 x 25 vertex grid (UVs, colours, indices built once, scroll in the shader, cos(phase + w) expanded): 72 us per frame instead of 1.8 ms.
3. Render only (no gameplay tests): one frame per second for 5 s.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built; the shader lighting body is a stand-in, see Open)
- [x] 2. Spawn and data (built: fix list 1)
- [x] 3. State machine (built: states 0 / 1)
- [x] 4. Collision (RE done: none)
- [x] 5. Interaction (RE done: none)
- [x] 6. Hit and break (RE done: nothing to hit, not breakable)
- [x] 7. Effects (RE done: none besides the draw)
- [~] 8. Draw (open: light vector lane order only, strong INFERRED as cellController, see roadmap M4/09) (built 2026-11-14: mesh formula 1:1; shader body decoded from the PS3 RSX microcode and built 2026-12-07, "Shader")
- [x] 9. Sounds (RE done: none)
- [x] 10. Save / persistence (RE done: none)
- [x] 11. Docs (this doc + FACTS line; open item on the roadmap)
- [x] 12. Render + test (`viscera_test`, `viscera_render` looked at)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - Light-vector lane order: shipped `light_vec()` = (cos a sin b, -sin a, cos a cos b), a = (pi/6) cos(pi t / 2), b = -(pi/6) sin^2(pi t / 2); angles CONFIRMED, lane order strong INFERRED (same unnamed VMX128 step as cellController).
    - Vertex colour byte order: p6 / p7 (0x333333ff) shipped as RGBA (`build_arrays`, "RGBA byte order INFERRED").
    - Light colour `+0x154` (= 1.0): shipped as not applied. The decoded shader reads only `MaterialParams[0].xyz`; `Material_2` / `MaterialParams[1..3]` are unreferenced, so with 1.0 it changes nothing (INFERRED: unused).
    - Mesh formula, x = r cos theta (CONFIRMED 2026-12-05), 2 pi / 5000 constants, layer 2 depth 5000, shader body (CONFIRMED [PS3] + Xbox cross-check) are not INFERRED.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::Viscera`** (`_ZTVN5Gimic7VisceraE`, 7 own rows incl. 2 dtors) on `Gimic::Base`; no child / effect classes. Own: 3 `Initialize` (`0x003307b4`) = Xenon Load (both textures); 4 `Terminate` (`0x00348c2c`) = unload; 8 `PostUpdate` (`0x003633a0`) = Update `0x823bd540` (scroll, wobble, clock, light); 10 `Draw` (`0x00375188`) = `0x823bd910` (mesh); 19 `SetParameter` (`0x003371dc`) = Init (p0..p9). No `PreUpdate` / `ReceiveMessage` / `NetReceiveMessage` = the Xenon class has no region slot, no message handler, no online slot (purely visual, no collision, as the doc says). Slot shift as PushBox.md.
  - [x] c. More the demo can give for this file: the named PS3 `Viscera::PostUpdate` (`0x003633a0`) is a structural cross-check of the light-vector matrix build / lane order (candidate for the blocked VMX step; INFERRED until Xenon agrees), and `Viscera::Draw` (`0x00375188`) of the colour byte order and the unused light colour. The shader body is already decoded from the PS3 RSX copy ("Shader" in this doc). No other data left.
  - [x] d. Settled here: (1) PS3 class + method names for all 5 non-dtor overrides (INFERRED PS3 names by slot - 1, agreed by the Xenon routines; recorded in b). (2) Shader body: already CONFIRMED [PS3] + Xbox cross-check (2026-12-07, built). Left open with reasons: **lane order** (known blocked item: unnamed VMX128 forms, only the shading direction); **RGBA byte order** (no visible difference to check without Xenia / a play compare, the p7 colour 0x333333ff is grey so R = G = B and only the alpha position could matter, ff at the end); **light colour unused** (the shader proves it cannot reach the pixel).

## Shader check (2026-12-20)

The base and normal samples use the same scrolling UV. The final tint comes from the vertex, removing the stationary texture that was multiplied into the moving surface. See [PS3 shader evidence and GPU tests](../re/rsx_fragment_programs.md#godot-pixel-checks-2026-12-20).

Read against the original side by side 2026-12-27 (M8/06): update `0x823bd540`, draw `0x823bd910` in raw code. Fixed: the disc stands still until the stage start (vt+0x50, `0x823bd584`). Rest same.

**Light vector lanes CONFIRMED 2026-12-28**: the original update was run in an emulator and gives (cos a sin b, -sin a, cos a cos b) at three times; every "strong INFERRED" / "open" note on the lane order above is closed (EFFECTS.md "Three-angle rotation").
