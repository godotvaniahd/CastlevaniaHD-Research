# Shared menu widgets: book page flip, riffle, frame hint, markers, scroll bar, number picker, page pictures, menu music, widget tables
Pieces every book page uses, read once (Opus, 2026-11-27) so the screen docs and the Sonnet builds can point here instead of re-tracing the exe. Coordinates are 1080p (the exe's menu space); Godot draws at 1280 x 720 = x 2/3 (720p values in brackets where useful). Tags per METHOD.md. Open work: roadmap/M3/14-Menu-RE.md.

| Piece | Exe | Used by |
|---|---|---|
| Book (manager, one object `*[0x8291d954]`, 0x540 B) | ctor `0x82416d10`, init `0x82416e50`, update `0x82417a60`, draw `0x82417cf8`, page factory `0x82417e48`, wall fade `0x82417bb0` | every page |
| Page base | ctor `0x823d9de8`, vtable `0x821e82c4`, update `0x823d9fb0`, set pos / scale vt+4 `0x823d9f48`, set colour vt+8 `0x823d8b20` | every page |
| Page-flip object ("leaf", 0x38 B) | ctor `0x823d8a48(obj, side)`, points `0x823d8e40`, direction change `0x823d8cf0`, advance `0x823d9758`; curve tables `0x823d8fc8` (built once by `0x823d8b30`), arc table `0x823d9570` | every page (2 per page) |
| Half-page mesh | draw `0x823d9810` -> `0x823d9968`, quad `0x823d9b40`, UVs `0x823d9860` | every page |
| Riffle page base | ctor `0x823db4c0`, vtable `0x821e82e0`, timer `0x823db268`, leaves update `0x823db6a0`, leaves draw `0x823db7a0`, ready `0x823db800` | 0x22 / 0x23 loading, 0x25, 0x29, 0x2b |
| Frame hint style | `0x823dc740` (+ position `0x823dc8b8`) | every page's top-bar hint (46 callers) |
| Markers (arrows) | one `0x823db828(dst, kind)`, pair `0x823db980(dst, 0 / 1)`, update `0x823db8e0` / `0x823dba88`, draw `0x823dbae8` | lists, popups |
| Scroll bar | `0x823dfc60` -> ctor `0x823df978`, draw `0x823dfa40` | Select Character, Select a Chapter, shop, equipment list, ... (9 callers) |
| Number picker | ctor `0x823de348`, layout `0x823df648`, input `0x823de668`, A / B `0x823df810`, draw `0x823de828`, add text id `0x823de440`, add literal `0x823de558` | equipment list Item tab `0x823ebe60`, shop Buy / Sell |

## 1. Book, pages and the page flip (CONFIRMED unless tagged)

### How a page reaches the screen
- The book draw `0x82417cf8` walks its 4 page slots (`book+0x320 + 8 i`): left picture `page+0x78` at top-left (464, 144) and right picture `page+0x7c` at (1168, 144) (`0x823da0c8`, own size, depth 0), the page's own draw (vt+0x14), then **the two half-page meshes** `0x823d9810(page+8)` (left) and `0x823d9810(page+0x40)` (right), then vt+0x18. Every 2D draw of a page goes into the page's render target (slot `page+4`, a ring of targets; the last argument of the menu draw helpers); the half meshes are what put the page on screen. The page content goes through these meshes **also at rest, and the resting page is bowed** (HD rest curve below; measured in V's captures, "The resting page is bowed"). Godot draws a resting page flat since 2026-12-14 (`1acd121`): a deviation, MN-shared-15.
- Half mesh texture = the page's render target, region x 464..1872, y 144..1040 (`[0x8291a27c..0x8291a28c]` = 464 / 144 / 1168 / 1872 / 1040 scaled by the render size / 1920 x 1080); left half = 464..1168, right half = 1168..1872, UVs inset by half a texel.
- Half fields (0x38 B): `+0` leaf object, `+4` texture, `+8..+0x14` u0, u1, v0, v1, `+0x18` spine x **1168**, `+0x1c` top y **144**, `+0x20` z0 **0**, `+0x24` width **704**, `+0x28` height **896**, `+0x2c` depth bias, `+0x30` vertex colour (white), `+0x34` side (0 = left half, 1 = right half). vt+4 (`0x823d9f48`) lets the book move / scale a page: position (x, y, z) into `+0x18..+0x20`, width 704 x s, height 896 x s.

### Mesh (`0x823d9968`, `0x823d9b40`)
- The leaf gives 5 control points (x, y) in page-width units; the curve is the **Bezier of 6 points**: the 5 points then (0, 0) (= the spine) (`0x825fdf08`: Bernstein sum, degree n - 1 over all points).
- 17 samples at the fixed parameters `[0x8291a238..0x8291a278]` (arc-length spacing of the reference curve, below), sample 0 = free edge, sample 16 = spine. Vertex = **(1168 + sx x int(704), 144 or 1040, 0 + sy x 704, 1)**: the curve's y becomes the depth z.
- 16 quads x 1 row. Quad i, side 0: columns a = i, b = i + 1; side 1: a = 16 - i, b = 15 - i. Vertices in order (top a), (bottom a), (bottom b), (top b) with UVs (u_i, v0), (u_i, v1), (u_i+1, v1), (u_i+1, v0), u_i = u0 + (u1 - u0) x i / 16. So both halves map the page edge to the curve's free end and the spine to the spine; one of them is always mirrored (reverse winding).
- Each quad is its own draw on layer **9 = `SRN2D_UI_PERS`** (`0x8223c9e0(key, quad list, 4, tex, 9, ...)`; format 9 = screen space, identity world matrix). Layer 9 is a perspective camera ([STAGES.md](../STAGES.md) "Layer cameras"): eye (960, 540, 1080) looking toward -z, up (0, -1, 0), y scale 2, near 540, far 2160. A vertex (X, Y, Z) lands at **screen = (960, 540) + ((X, Y) - (960, 540)) x 1080 / (1080 - Z)**: z = 0 is 1:1, a lifted page grows toward the viewer.
- Sort key (packet `+0x19c`, larger = drawn later): **key = w x 3000 + half `+0x2c` + max z of the quad's 4 vertices**, with t = leaf `+0x2c`, c = 0.85 (side 0) or 0.15 (side 1), e = (t >= c ? 1 : 0), w = clamp((t - e) / (c - e), 0, 1). Bias `+0x2c` = 0 on the current page, -1.0 on the page being left (`0x823d9fb0`: page byte `+0x98` = 0).
- **Which side is visible: INFERRED back-face culling.** The two halves of one leaf share one curve with opposite windings; with the key alone the back (new page) would be on top during the first half of a forward turn. Build it as: draw a quad only when its projected winding is the half's "home" winding (left-to-right on screen for both halves in their rest position), i.e. cull back faces.
- A half is not drawn when its leaf is at the rest position that hides it: side 0 when t == 1.0, side 1 when t == 0.0 (`0x823d9810`).

### Leaf (page-flip object, `0x823d8a48` ..)
- Fields: `+0` refcount, `+4..+0x28` the 5 current points, `+0x2c` **t** (0..1), `+0x30` last update stamp (book time, so it advances once per frame), `+0x34` **dir** (0 / 1).
- Effective time **tau = t when dir = 1, 1 - t when dir = 0**; points for dir 0 are mirrored (x -> -x). tau = 1 is the rest position: dir 0 = flat on the left, dir 1 = flat on the right. tau 0 -> 1 = a turn: dir 0 sweeps right to left (forward), dir 1 left to right (backward).
- Ctor `0x823d8a48(obj, side)`: dir = side, t = side (0.0 / 1.0), points snapped. Advance `0x823d9758(dt)`: t -= 1.25 dt (dir 0, clamp >= 0) or t += 1.25 dt (dir 1, clamp <= 1): **a turn lasts 0.8 s**. Every update the 5 points move **0.4 of the way** to their targets (per frame, 60 fps; `0x823d8e40(obj, 0)`); `0x823d8e40(obj, 1)` snaps.
- Targets: tau < 0.25 -> table A at s = 4 tau; tau >= 0.25 -> table B at s = (tau - 0.25) x 4 / 3 (s clamped 0..1). Each of the 5 points runs on its own cubic Bezier (4 keys); A's last key = B's first key.
- **Tables (HD layout, flag `[0x8291d94e]` != 0: the layout V's captures show, as in HUD.md; built by `0x823d8fc8` from 0x823d9280):**

| point | A keys (tau 0 .. 0.25) | B keys (tau 0.25 .. 1) |
|---|---|---|
| 0 (edge) | (-1, 0) (-0.3, 0.15) (0.4, 0.3) (0.6, 0.3) | (0.6, 0.3) (0.9, 0.2) (1, 0.1) (1, 0) |
| 1 | (-0.8, 0) (0, 0.25) (0.6, 0.2) (0.7, 0.15) | (0.7, 0.15) (0.8, 0.1) (0.8, 0.05) (0.8, 0) |
| 2 | (-0.5, 0.05) (0.3, 0.2) (0.4, 0.1) (0.5, 0.1) | (0.5, 0.1) (0.5, 0.05) (0.5, 0) (0.5, 0.05) |
| 3 | (-0.1, 0.1) (0.1, 0.1) (0.1, 0.15) (0.1, 0.1) | (0.1, 0.1) x 4 |
| 4 | (0, 0.05) x 4 | (0, 0.05) x 4 |

  (Flag 0, SD layout, for the record: point 0 A (-1, 0) (-0.3, 0.3) (0.4, 0.6) (0.6, 0.6), B (0.6, 0.6) (0.9, 0.4) (1, 0.2) (1, 0); point 1 A (-0.8, 0) (0, 0.5) (0.6, 0.4) (0.7, 0.3), B .. (0.8, 0.2) (0.8, 0.1) (0.8, 0); point 2 A (-0.6, 0) (0.3, 0.4) (0.4, 0.2) (0.5, 0.2), B .. (0.6, 0) x 3; point 3 A (-0.4, 0) (0.2, 0.2) (0.2, 0.2) (0.3, 0.1), B .. (0.4, 0) x 3; point 4 A (-0.2, 0) (0.1, 0.1) (0.1, 0.1) (0.2, 0), B (0.2, 0) x 4: flat at rest.)
- The table **tau = 1** values do describe a bulge (dir 0, x / z per sample: 464/0, 509/1, 554/4, 599/8, 644/12, 689/17, 733/22, 778/26, 823/31, 868/34, 913/38, 958/40, 1003/41, 1048/41, 1093/38, 1137/29, 1168/0). **The live resting page shows this bulge** (CONFIRMED 2026-12-24, next section); the 2026-12-14 note "the resting page is flat" was wrong. What was really broken then is Godot's affine UV mapping of the strips (text baseline zigzag, bars broken at the strip seams).
- Arc table (built once from table A at s = 0 plus (0, 0); 257 samples at k / 256, cumulative length, param of the first sample reaching j / 16 of the length, linear in between): **0, 0.0604, 0.115, 0.1656, 0.2135, 0.2596, 0.3046, 0.3491, 0.3938, 0.4392, 0.4861, 0.5355, 0.5888, 0.6484, 0.7191, 0.8149, 1** (HD; computed from the read algorithm, compute it at run time the same way).
- Direction change `0x823d8cf0(obj, d)`: only from dir 1 to 0 or 0 to 1 (else just stores d). With u = 1 - t (1 -> 0) or u = t (0 -> 1): r = 0.01 for u < 0.7; u - 0.7 for 0.7 <= u < 0.75; u / 3 - 0.2 for 0.75 <= u < 0.9; 3 u - 2.6 for 0.9 <= u < 0.95; u - 0.7 for u >= 0.95; then t = 1 - r (to dir 0) or t = r (to dir 1). A leaf at rest therefore restarts at tau = 0.01 from the other side.

### The resting page is bowed, and why Godot's menu text was "wiggly" (2026-12-24, Opus)
**Report** (V 2026-12-13, play): item names with an uneven baseline on Fuma's B / Up B / Right B / Down B rows. Page = **Offensive Gear, page id 0x12** ([equipment-pages.md](equipment-pages.md)); names = widgets 6..9, font style 1 = **arrab** (not mlscv), scale 1.5 x 2/3 = native 32 px, tracking -1.6 px.

**Cause (CONFIRMED by calculation and by rendering): the book mesh, not the text draw.** Until `1acd121` (2026-12-14 14:54, after the report) `BookView` drew the resting page as 16 curved strips per half, each one `draw_colored_polygon` quad. Canvas triangles interpolate UVs **affinely**, so a straight line on the page breaks at each strip seam (29 px) and at each quad diagonal; letters are 8..20 px wide, so neighbours land up to 0.7 px too high or low.

Ruled out: glyph metrics (04arrab.kbf `yoffset + h` = 31 for every letter of the three names, descenders 38, only `W` 32 = anti-aliased overshoot); per-glyph rounding (`MenuList.draw_text` draws each glyph at local y 0 under one transform); filtering and animation (same transform and phase for the whole line).

Screen y (720p) of the baseline under each letter, 2 px line rendered through the real scripts (Godot 4.7.2, Compatibility):

| Row (page y) | exe mapping | strips, before 12-14 | flat, today | MN-shared-15 |
|---|---|---|---|---|
| War Drum (361) | 361.01 .. 361.02 | 361.10 361.27 361.04 361.38 361.16 361.56 361.00 | 360.94 | 360.94 .. 360.96 |
| Throwing Star (403) | 403.48 .. 404.28, rising | 403.59 404.16 404.01 403.75 404.43 403.99 404.23 404.53 404.35 404.75 404.44 404.49 | 403.01 | 403.50 .. 404.31, rising |
| War Drum (446) | 447.03 .. 448.14, rising | 447.22 447.76 447.52 448.28 448.04 448.56 448.27 | 446.09 | 447.13 .. 448.25, rising |
| Hexplosives (489) | 490.49 .. 492.39, rising | 490.66 491.39 491.41 491.59 492.06 492.03 492.04 492.43 492.73 492.41 492.85 | 489.16 | 490.64 .. 492.56, rising |

**What the original does (CONFIRMED).**
- Text `0x82370bf0`: each glyph quad has integer font-texel corners, top = line y - yoffset, bottom = top - h, x = integer pen + xoffset, UV = exact texels; one matrix places the whole string. No per-glyph snap or rounding.
- Page `0x823d9810` / `0x823d9968` / `0x823d9b40`: the 16 strips are drawn at rest too (the only skip is the hidden half) as (X, Y, Z, 1) vertices on the perspective layer 9, so the GPU maps the texture **perspective-correctly**: the baseline is a smooth curve, no zigzag.
- The curve table is chosen by `[0x8291d94e]` = **`XVIDEO_MODE.fIsHiDef`** (`XGetVideoMode` in `0x82622d30`, byte `+0x16`, stored by `0x825c7210`): HD = bulge at rest, SD = flat at rest (its tau 1 points are (1, 0) (0.8, 0) (0.6, 0) (0.4, 0) (0.2, 0): a 1:1 page). Struct field order from the XDK; the width / height / interlaced tests in `0x82622d30` agree with it.
- **V's own Xenia captures are HD and bowed.** `docs/ref/menus/menus_*gear_*.jpg` (12 captures): the A and B legend cells have the same y (1001) in the exe but sit **10.1 .. 13 px** apart on screen (1080p, mostly 11.8; the glyph shapes bias the colour centroid by about 1 px). Rest curve predicts 10.7, a flat page 0. The right icon column has a pitch of 16.6 px in the 640 x 360 captures: curve 16.6, flat 16.0. The scale comes from the side cards, which are outside the book. By eye: the "Offensive Gear" title climbs toward the spine, OK / Back fall toward it, both page edges bow. V called the pages "straight" on 2026-12-14; lines do look straight, but they are tilted and scaled.
- PS3 twins: `BookMenu::PaperGrid::makeBezier` `0x003f3b40` / `updatePos` `0x0042dcd8`, `BookMenu::PaperDraw::drawPage` `0x0042c828` / `drawOneDivision` `0x0042c248` (names INFERRED by role and call shape, bodies not compared).

**State today:** the zigzag is gone at rest, but the page is up to 3.3 px off on these rows and up to 17 px (x and y together) off at the worst point of the left page, and it snaps from curved to flat when a turn ends. A **turning** leaf still zigzags.

**Pages affected:** every `MenuFrame` page (all share `BookView`): main menu, lobbies, Select Character / Chapter, Grimoire and gear, compendiums, shop, results, options, loading, staff roll. Not affected: pause menu, phrase wheel, HUD, `MenuPopup`, and what lies outside the page region (hint line, side cards).

### Page change (factory `0x82417e48(book, id, back, fresh)`)
- A page leaves by setting `+0x88` = next id, `+0x8c` = back flag, `+0x99` = 1; the book update (`0x82417a60`) then calls the factory (id 1 = close the book).
- **Forward** (back = 0): the current page's `+0x98` = 0 (its halves get bias -1), both its leaves get direction 0 (`0x823d8cf0(.., 0)`: the right leaf, at rest t = 1 dir 1, becomes t = 0.99 dir 0 = starts turning left). The new page's **left half shares that same leaf** (its back side) and its right half gets a new leaf at t = 1, dir 1 (flat right, the new right page lies under the turning leaf).
- **Backward** (back = 1): both current leaves get direction 1 (the left leaf restarts at t = 0.01 dir 1 = turning right); the new page's **right half shares the current left leaf**, its left half gets a new leaf t = 0, dir 0 (flat left).
- **Fresh open** (fresh != 0, no current page): forward: left = new leaf turned at once (t 0.99, dir 0), right = new leaf flat right; backward: left = flat left, right = new leaf t 0.01 dir 1.
- Old page removal: once it is no longer current and both its leaves rest (t = 0 or 1), `+0x9a` = 1 and it stops updating (`0x823d9fb0`); the book deletes it.
- Page content (widget text) is hidden when the page's left leaf has dir 0 and t >= 0.2, or its right leaf has dir 1 and t <= 0.8 (`0x8241e3c8`, constants `0x82103d38` 0.2 / `0x821c497c` 0.8; e.g. main menu, results; `BookView.content_hidden`, PS3-results-3). A fresh forward open (left t 0.99) is hidden from the first frame; a resting page is visible.
- Book background (`0x82417bb0`, called by the book draw `0x82417850` in states 4 / 5 / 6 only): `wallTest2` (book `+0x188`) on layer 8 at depth 10000, alpha = 255 x clamp(4 tau, 0, 1) with tau = book `+0xc` (state 4), 0.25 (5), 0.25 - `+0xc` (6): a 0.25 s fade.
- **Book states** (byte `+0x394`, update `0x824172f8`, a jump table Ghidra drops; CONFIRMED 2026-11-28 from the listing): 0 -> 1; 1 waits for the 12 loads at `+0x354`, `+0x39c` = 1, -> 2; 2 resets the 4 page slots (`+0x320`, timers -1), `+0x340` / `+0x344` = -1, -> 3; **3 closed**: on the open flag `+0x395` -> 4, `+0xc` = 0; **4 opening**: `+0xc` += dt, at 0.25 (and no load pending `+0x31c`) calls `0x82416fc8` (pad repeat 100 ms) -> 5; **5 open**: runs the page (`0x82417a60`); closes when the page asks for page 1 (`0x82417a60` returns 0), on the close flag `+0x396`, or when the owner player's vt+0x9c is true -> 6, `+0xc` = 0, the current page gets `+0x99` = 1; **6 closing** (`0x824176f4`): the page still runs; each live page slot is placed at (1168 - 208 f, 144 - 144 f) (1080p; the spine top at rest), scale 1 + f x 4 / 11 (`0x821e01f8`), alpha 255 (1 - f), f = clamp(4 `+0xc`, 0, 1); `+0xc` += dt; at 0.25 calls `0x82417208` (repeat back to 20 ms, menu mode off) -> 2. So opening = wall fade only; closing = the pages zoom toward the top centre to 15 / 11 while they and the wall fade out, 0.25 s.
- Godot: `MenuFrame.wall_fade(true)` on a fresh open; when the last frame leaves with nothing linked below, `MenuFrame._close_book` adds a `BookClose` overlay (the page's last picture + the wall) that plays `close_pose` for 0.25 s over what is below (stage, title) and frees itself. The page picture is the flat page target (the book's rest curve is not redrawn during the close).

### Riffle page (`0x823db4c0`; loading 0x22 / 0x23, 0x25 before Results, 0x29, 0x2b)
- 8 extra leaves (slots of 0x78 B at riffle `+4`: two halves sharing one leaf, active byte `+0x74`), all textured with the riffle page's own render target (both halves of the current page picture).
- Fields: `+0x3c4` next slot, `+0x3c8` timer, `+0x3cc` stop request, `+0x3cd` done, `+0x3d0` direction (default 0 = forward), `+0x3d4` next page id, `+0x3d8` SE on (default 1), `+0x3dc` period factor (default **0.8**; loading sets 1.2), `+0x3e0` owner page.
- Timer `0x823db268` (page vt+0xc, while owner `+0x99` = 0): timer += dt; period P = factor x 0.125 (**0.1 s**, loading 0.15 s). When timer >= P: timer -= P; if no stop request, or timer is still >= P: start a leaf in the next slot (ring of 8): direction 0 -> leaf t = 1, dir 1, snapped, then `0x823d8cf0(.., 0)` (= tau 0.01, turning left); direction 1 -> t = 0, dir 0, then to dir 1; else: done, owner `+0x99` = 1, `+0x88` = next page, `+0x8c` = direction != 0. **SE kind 6 (SE_SYS_PAGE) at every period end when `+0x3d8`**, the stopping one included.
- Leaves update `0x823db6a0`: advance both halves, a leaf whose t reached its end (dir 0: t <= 0, dir 1: t >= 1) goes inactive; then owner vt+0x1c "ready" -> stop request. Base ready `0x823db800` = page time `+0x90` >= **0.75 s** (loading overrides it, [loading.md](loading.md)).
- Leaves draw `0x823db7a0`: both halves of every active leaf through the same mesh code.
- **Yes / No / OK popup (`MenuPopup`) is never drawn on the page** (V 2026-11-28; the original shows it through the Xbox system message box, on top of everything). A popup on the page crosses the spine and the half-page meshes warp it (notched border, pinched text). Under a `MenuFrame` it is added as a child of the frame after the book (`MenuPopup.attach` / `ask`), flat in the main viewport; `MenuFrame._input` pushes nothing into the page while `has_popup()`, so the popup's list gets each key once from the main viewport and the page none; it is freed with its owner page (`tree_exiting`). Outside a frame (in-game pause) it stays a plain child. Test: `tests/ui/menu_popup_flat_test.gd`; render `tests/tools/menu_popup_render.gd`.

## 2. Frame hint style (`0x823dc740`, CONFIRMED; alignment and pitch verified 2026-12-20)
Every page passes its top-bar hint text widget through this routine after creating it, so the widget-table scale / position of the hint are replaced:
- Text engine scale fields `+0x3c` / `+0x40` = **0.8333 x 0.9333** (= widget-table scale **1.25 x 1.4**; the engine fields are table scale / 1.5, cf. `0x823dc628` using `+0x40 x 1.5`). 720p glyph size: mlscv 38 px -> **31.67 wide x 35.47 tall**.
- Position (`0x823dc8b8`, given in 720p by the routine itself): x **640** (centred), y = **58** for one line, **68** when the text has more than one line (1080p 87 / 102). `+0x78` = 1, `+0x7c` = 3 (horizontal centre, final baseline), tracking `+0x44` = 0.
- `+0x48` = floor(56 x 0.7142857 - h + 0.5), h = the font's line metric (font vt+0x14 = kbf byte 0x0c: mlscv 43, arrab 38, garricob 29, convsym 27, heiseigothic_l 37, heiseigothic / kakougothic 25; CONFIRMED 2026-12-04, `0x82632f80`): extra line spacing for a 56 px (1080p) line pitch. For mlscv the stored spacing is −3.
- Colour **white (255, 255, 255, 255)**, outline colour **black (0, 0, 0, 255)** via `0x825cb2b8` with `+0x54` = 15, `+0x58` = 1 (four diagonal copies, [mask decoding below](#text-shadow-directions)).

**Baseline verification (2026-12-20).** PS3 `BookMenu::SetupTopTitle` sets horizontal mode 1 and vertical mode 3 at 0x1bf574..88, then gets the line height, rounds and sets spacing at 0x1bf5a4..f0. It also names the shadow fields (mode 15 and distance 1 at 0x1bf634..48). `getRenderXYParams` mode 3 at 0xa71488..d4 and Xbox 0x82634098 agree. With ruby disabled the top is Y minus the scaled sum of (n − 1) pitches and the two font metrics at vtable +0x1c and +0x20. Xbox 0x82632fa0 and 0x82632fb0 read KBF bytes 0x10 and 0x11, both 17 for mlscv.

Godot’s mlscv has ascent 34 and descent 4. Pinning the label’s bottom to Y raised the text by four scaled pixels. `MenuFrame.layout_hint` now pivots at the last baseline. In Vulkan and OpenGL, a capital H ended at pixel 57 for one line and 67 for two, previously 53 and 63. The top of the first H in the two-line label differed by one raster row from a plain glyph drawn at the fractional baseline.

### Text shadow directions

**CONFIRMED 2026-12-20.** Shadow mode is a bit mask. Xbox `0x82634d08..e00` tests bits 0 through 3 of +0x54, multiplies the corresponding pair at `0x821f70c4` by signed distance +0x58 and calls `0x82634618` with the shadow colour for each selected bit. The call at `0x82634e14` draws the foreground last. PS3 `doRender` reads getShadowMode at `0xa6ebcc`, gets the distance for both axes and stops at four bits (`0xa6ecd0`). Its float pairs at `0xd2bef4` match Xbox.

| Mask bit | x multiplier | y multiplier |
|---|---:|---:|
| 1 | −1 | −1 |
| 2 | +1 | −1 |
| 4 | −1 | +1 |
| 8 | +1 | +1 |

The frame hint uses mask 15 and distance 1. Highlighted shop rows use mask 8 and distance 1, giving a single (+1, +1) copy relative to the shifted foreground. Godot uses a font outline for the hint, so the exact pixel coverage may differ.

### Page render slots

**CONFIRMED 2026-12-20.** The factory at `0x82418024..6c` advances the slot at book +0x350, wraps at the pool count and keeps the selected index in r28. For the equipment list `0x82418198` stores r28 at +0x154. Init `0x823e8100` passes it to `0x82470c18` (format string `OffScreenTex %02d`) and copies it into scrollbar +0x18. Marker setup `0x823e9f50` copies it to marker +8. Both draw paths load the slot into r6 (`0x823dfb4c`, `0x823dbb4c`). The Grimoire and Martial Arts constructors receive the same slot as argument four at `0x824194ac` and `0x824181cc`.

## 3. Markers (`0x823db828`, `0x823db980`; CONFIRMED)
- Art: **`data/opd/menu/ui_obj00.opd`** (sprite object `0x823d2280`). Anim = byte table `0x821d47b8`[kind x 2 + (animated ? 1 : 0)]: kind 0 = up (anim 13 `up_0` static / 14 `up_1`), kind 1 = down (15 / 16), kind 2 = left (9 / 10), kind 3 = right (11 / 12). The `_1` anims bob 3 px a step: frames 0..3..1 at 4 ticks each (60 Hz), 24 ticks a cycle.
- `0x823db980(dst, 1)` = up + down pair (kinds 0, 1), `0x823db980(dst, 0)` = left + right pair (kinds 2, 3); `0x823db828(dst, kind)` = one marker. Pair object: two marker pointers + two enable bytes (`+8` first, `+9` second, both start 1).
- Marker fields: `+0` x, `+4` y (top-left at the frame origin, own size), `+8` [render-target slot](#page-render-slots), `+0xc` layer (10), `+0x10` depth, `+0x14` pulse timer, `+0x18` kind, `+0x19` animated (0 = static `_0`, 1 = bobbing `_1`; most list pages and the picker set 1, the equipment page's single box marker keeps 0).
- Pulse (`0x823db8e0`, every frame): while `+0x14` > 0 the sprite palette row (`+0x55`) = **2 when floor(14 x t) is even, else 0**, then t -= dt (min 0). Pages set t = **0.5** on a move / scroll in that direction -> 4 flashes of 1/14 s. Row 2 is row 0 + 32 palette entries: the dark-brown arrow turns cream / white (ui_obj00 entries 49..63 -> 81..95).
- Drawn white, unflipped, at its own size; hidden when its enable byte is 0 (the page sets them, e.g. the picker: up while value < max, down while value > min).

## 4. Scroll bar (`0x823dfc60` -> `0x823df978`, draw `0x823dfa40`; CONFIRMED)
- Art: **`data/opd/menu/ui_guid00.opd` frames** (not anims): 8 `gage` (16 x 672, the track), 9 `gage0` / 10 `gage1` / 11 `gage2` (24 x 32: thumb top cap, body, bottom cap), 12 `head` (40 x 40, origin (-20, -20): the skull).
- Fields: `+0` x, `+4` y, `+8` length L, `+0xc` count, `+0x10` rows visible V, `+0x14` top index, `+0x18` [render-target slot](#page-render-slots), `+0x1c` draw track (1), `+0x24` sprite (layer 10). Defaults x 1168 + 560 = 1728, y 256, L 670; pages overwrite x / y / L ([equipment-pages.md](equipment-pages.md), [select-character.md](select-character.md), ...).
- Drawn only when count > V. hidden = count - V; thumb T = max(32, V x L / count); offset o = (L - T) x top / hidden.
  - track frame 8 at (x, y) stretched to height L (depth 2);
  - frame 9 at (x - 3, y + o - 16), frame 10 at (x - 3, y + o) stretched to height T, frame 11 at (x - 3, y + o + T - 16) (depth 3, own size otherwise);
  - skull frame 12 centred at (x + 8, y + o + T / 2) (depth 4).
- The current Godot `BoneScroll` (bone = whole track, skull = thumb, scale 0.6) is not the exe look: replace (MN-shared-7).

## 5. Number picker (`0x823de348`; CONFIRMED unless tagged)
- Defaults: value `+0x1c` = 1, min `+0x20` = 1, max `+0x24` = 9, button text `+0x18` = 0x10011f "OK", position `+0x38 / +0x3c` = top-left **(1136, 432)**, visible `+0x30` = 1, markers `+0x34` = `0x823db980(1)` at **(1460, 572)** (up) and **(1460, 652)** (down), animated, layer 10, depth 500. Value text = `"%d"`.
- Input (`0x823de668`, every frame): up (pad 1 / stick 0x11, press + repeat) -> value + 1 if < max, up marker pulse 0.5; else down (2 / 0x12, press + repeat) -> value - 1 if > min, down marker pulse 0.5; else left (3 / 0x13, fresh press) -> value = min; else right (4 / 0x14, fresh press) -> value = max. **SE kind 2 (SE_SYS_CURSOL) on every change** (none when nothing changes). Markers: up shown while value < max, down while value > min.
- A / B (`0x823df810`): A (button 0xd, fresh) -> result = value; B (0xe) -> result 0 (cancel). The page plays its own SEs ([shop.md](shop.md), [equipment-pages.md](equipment-pages.md)).
- Draw (`0x823de828`, layer 10, only when the book's `sub_card` texture `+0x23c` is loaded), offsets from (x, y) = (1136, 432):

| what | where | look |
|---|---|---|
| shadow | (+32, +64) | `sub_card.dds` (720 x 384) own size, colour (0, 0, 0, 128), depth 100 |
| panel | (+0, +0) | `sub_card.dds` white, depth 100.1 |
| A glyph | (+128, +256) | `err_card0.dds` cell 1 = (0, 400)-(48, 448), 48 x 48, depth 100.2 |
| B glyph | (+400, +256) | `err_card0.dds` cell 2 = (48, 400)-(96, 448), depth 100.3 |
| text-id lines (`0x823de440`) | (+80, +109), left | arrab (style 1), black; equipment: the item name; depths from 100.4 in 0.1 steps (all texts) |
| literal lines (`0x823de558(x, ..., align)`) | (+x, +109) | arrab, black; equipment: "×% 2d" (owned - value) at x 546 left; shop: total value x price ("%d", Sell price / 4) at x 600 right-aligned + "G" at x 607 left |
| "Qty." 0x10019f | (+140, +204), left | arrab, black |
| value "%d" | (+340, +211.5), centred | **mlscv (style 0)**, black; **red (255, 0, 0)** when value >= max |
| "OK" (`+0x18`) | (+184, +293), left | arrab, black |
| "Cancel" 0xc004d | (+456, +293), left | arrab, black |
| markers | (1460, 572) / (1460, 652) absolute | ui_obj00 `up_1` / `down_1` |

  Text y = text bottom; text size = the font's native size at 720p (the helper `0x823df278` scales 720p glyphs by 1.5 into 1080p; INFERRED = widget-table scale 1.5).

## 6. Page pictures and texture groups (CONFIRMED)
Book texture slots: handle `book+0x188 + 4 i` = `data/menu/<name>.dds` from the name table `0x821d03e8`[i] (`0x824196e0`). Groups are loaded / released by reference count `0x82419f88(g)` / `0x8241a118(g)` (lists `0x821d03cc`..):

| slot | file | used for |
|---|---|---|
| `+0x188` | wallTest2 | book background (fade) |
| `+0x1a8` | err_card0 | A / B / X / Y button cells (number picker) |
| `+0x1ac` | ranktex_0 | glyph cells (legend buttons) |
| `+0x210` / `+0x214` | ui_charaF_L0 / ui_charaF_R0 | biography page 0x1f: left (464, 144), right (1168, **244**) |
| `+0x22c` / `+0x230` | shop1_l0 / shop1_r0 | shop top page pictures |
| `+0x23c` | sub_card | number picker panel |
| `+0x244` | result_l0 | Results 0x26 left picture (464, 144) |
| `+0x248` / `+0x24c` | result_r0 / **s_result_r0** | Results right picture (1168, 144): online / solo |
| `+0x2a4` | **equip_R0** | equipment list right picture (1168, 144) (group 6) |
| `+0x2a8` / `+0x2ac` | **marshall_l0 / marshall_r0** | Martial Arts left (464, 144) / right (1168, 144) (group 7; marshall_r0 holds the 7 defensive slot icons) |

Groups: 0 = the lobby / shop / map set (matching_l0 .. sub_card, game_ui0, map2_*), 1 = result_l0, result_r0, s_result_r0, 2 = rank*, 3 = controller01*, 4 = camera_*, 5 = screen_*, 6 = equip_R0, 7 = marshall_l0 / _r0, 8 = play*, 9 = replay_*. The Martial Arts ctor's `0x82419f88(7)` = load group 7.

## 7. Biography page art (page 0x1f, `0x82413ae8`; CONFIRMED)
Draw order: `ui_charaF_L0` top-left (464, 144) depth 1.0; `ui_charaF_R0` top-left (1168, 244) depth 1.0; **the character art (page `+0x14`) top-left (1168, 244) at its own size, depth 1.1** (720p (778.67, 162.67)); B glyph = `ranktex_0` cell at (784 - 54, 988 - 37) depth 1.2. The earlier "(1168, 1040)" reading was wrong.

## 7b. Hold repeat (pad object `0x825c3670`; CONFIRMED 2026-11-28, Opus)
- Every pad button and stick / trigger direction has a held counter in **ms** (timer `0x825fcf60` = timebase / (0.001 x 49 875 000), double `0x821df730` = 0.001). Each update: not held -> counter 0; held -> counter += elapsed ms; the **repeat bit** (queried by `0x824452a0` / `0x825c4068`, "press + repeat" / "held + repeat" in the screen docs) is set when the old counter was 0 (the press), when the counter crosses the **delay** (pad object +0x18), and when it reaches delay + **rate** (+0x1c), after which the counter becomes delay + (counter - delay) mod rate.
- Delay **500 ms** always. Rate **20 ms** by default (pad init `0x825c46e8`) and again when the book closes (`0x82417208`); **100 ms while the book is open** (book open `0x82416fc8`); Window Settings sets 50 ms while a colour value is being edited and 100 ms when it leaves the edit (`0x823f5108`). So in every book menu a held direction moves at press, 0.5 s, then 10 steps / s; the in-stage pause / phrase wheel (no book) repeat at 20 ms.
- Which inputs repeat is chosen per menu (each screen doc says press or repeat); A / B / X / Y are only read as presses.
- Godot: `MenuInput.repeat_step` + `MenuInput.MenuRepeat` (child of SceneFlow, runs while paused) push the repeats of the directions, LB / RB and LT / RT as `InputEventAction` with `MenuInput.repeating` set; `MenuInput.is_repeat(e)` tells a repeat from a press; the rate is 100 ms while a `MenuFrame` lives (`MenuFrame.book_open()`). Keyboard keys use the same timer (ours: the OS key echo is ignored). A stick / trigger counts as a press only on the edge past the dead zone. Window Settings is not built, so its 50 ms is not used. Test `menu_repeat_test`.

## Fix list (Sonnet; values above)
- [x] **MN-shared-1 (book compositor):** render each book page (pictures + widgets) into its own SubViewport (1280 x 720, page region 309.33..1248 x 96..693.33 at 720p) and show it through two half meshes (left 464..1168, right 1168..1872 at 1080p) of 16 strips, vertices from §1 "Mesh", projected as layer 9: screen = (960, 540) + (P - (960, 540)) x 1080 / (1080 - z) (scale x 2/3 to 720p). At rest use the HD rest curve (bulge, x / z table in §1), so pages show the curved edge of the capture. Test: a page at rest maps (464, 144) and (1168, 144) to themselves, the left page's top vertex 12 (x 1003, z 41) to y 128.4 and vertex 8 (x 823, z 31) to y 132.3 (1080p). **BUILT 2026-11-27** (`ui/widgets/book_view.gd` BookView, `MenuFrame.vp` SubViewport per page, `godot/tests/ui/book_view_test.gd`, render `tests/tools/book_turn_render.gd`): everything outside the page region (hint, side crests, wall slivers) is drawn 1:1 from the same target, the wall / background / crests are the backdrop below the book (not in the page target; INFERRED which draws go into the page target, the doc only fixes the region).
- [x] **MN-shared-2 (leaf):** a `PageLeaf` with t, dir, 5 smoothed points (0.4 per 60 Hz frame), speed 1.25 / s, tables A / B (HD), Bezier evaluation, arc table at run time, direction change remap (§1). Test: dir 0 leaf from t 0.99 reaches t 0 after 0.792 s; tau 0.25 target edge = (-0.6 x 704 + 1168, 0.3 x 704) = (745.6, 211.2) before smoothing. **BUILT 2026-11-27** (`ui/widgets/page_leaf.gd`; arc table matches the doc's 17 values to 4 digits, rest bulge matches the x / z table; test in book_view_test).
- [x] **MN-shared-3 (page change):** replace the sweep stand-ins (`loading_page.gd`, `results_screen.gd`, MenuFrame modes) with the factory linking of §1 "Page change": forward / backward / fresh, shared leaf, old page bias -1, sort key w x 3000 + bias + max z, back faces culled (INFERRED), content hidden while a leaf is between 0.2 and 0.8, old page freed when its leaves rest. SE kind 6 stays with the page code that requests the change. Test: forward change shows the old right page on the turning leaf until it passes the spine, then the new left page; backward the mirror. **BUILT 2026-11-27** (`BookView.open`, `MenuFrame._open_book` / `_leave_book`; back-face culling still INFERRED): a frame links to the newest live frame (stacked page = forward turn; closing a stacked page = backward turn of the frame below; replaced scene = forward; no frame = fresh forward open). **Open:** `SceneFlow.go` always opens forward (`MenuFrame.turn_back` exists, no caller sets it: which scene changes are backward is not in the doc); the old page is a snapshot picture taken when the new frame opens. Loading / Results text hide uses the 0.2..0.8 leaf rule; other pages do not hide their content during a turn (only the pages the doc names check it).
- [x] **MN-shared-4 (riffle):** a riffle page per §1 "Riffle page": 8 leaves, period 0.125 x factor (0.8; loading 1.2), SE kind 6 each period end, ready at page time >= 0.75 s (pages may override), then the next page; leaves textured with the current page. Test: base riffle requests its next page at the first period end after 0.75 s (t = 0.8 s) with 8 SEs. **BUILT 2026-11-27** (`ui/widgets/page_riffle.gd`, owned by `BookView.riffle`; Loading uses it with factor 1.2, first leaf at the first period end; the page-0x25 / 0x29 / 0x2b users stay with MN-results-8 and later lines).
- [x] **MN-shared-5 (frame hint):** `MenuFrame.hint_label`: white with a 1 px (1080p; 0.67 px -> use 1 px at 720p) black outline, mlscv scaled 0.8333 x 0.9333 of 38 px (31.67 x 35.47 at 720p), centred on x 640, last baseline y 58 (two or more lines: 68, line pitch 37.33 at 720p). Applies to every page (replaces the per-page hint sizes; main-menu.md / MN-main-menu-1 said 1.4 x 1.4). Test: hint label colour, scale, final baseline for 1 and 2 lines. **BUILT 2026-11-28** (`MenuFrame.layout_hint`, font 38 px with label scale 0.8333 x 0.9333 about the final baseline (corrected 2026-12-20), relaid out when the text changes the line count; per-page overrides in main menu / shop / solo lobby removed; `shared_widgets_test`).
- [x] **MN-shared-6 (markers):** a `MenuMarker` widget: ui_obj00 anims 9..16 by kind and animated flag (bobbing 24-tick cycle), own size at the given top-left, pulse 0.5 s with palette row +2 when floor(14 t) is even, enable flags. Use it everywhere the shop / equipment / select pages draw marker stand-ins. Test: pulse rows over 0.5 s, anim id per kind. **BUILT 2026-11-28** (`ui/widgets/menu_marker.gd`, `shared_widgets_test`); used by the shop list markers and the NumberPicker. **Used 2026-11-28 (second pass)**: Select Character (`smk_up` / `smk_down` at (523.33, 195.33) / (523.33, 595.33), LT pulses up, RT down), Select a Chapter (`cmk_*` at (512.67, 272) / (512.67, 605.33), LT / RT pulse), the Grimoire equipment list (`pk_up` / `pk_down` bobbing at (1000, 186.67) / (1000, 565.33), `pk_box` static down_0 at (514.67, 494); LT / RT and a scroll pulse), the shop (a change of `list.top` pulses the marker of that side). Tests: select_character_test, select_chapter_test, grimoire_test, shop_test.
- [x] **MN-shared-7 (scroll bar):** rewrite `BoneScroll` to §4: track frame 8 stretched to L, caps 9 / 11 and body 10 stretched to T = max(32, V L / count) at offset (L - T) top / hidden, skull frame 12 centred at (x + 8, y + o + T / 2), all at own size x 2/3, hidden when count <= V. Test: thumb length and offset for count 20, V 11, top 9 (L 537 -> T 295.35, o 241.65). **BUILT 2026-11-28** (`BoneScroll.metrics` / `layout(L, count, V, top)`; `MenuList` passes count / V / top; the page positions and lengths stay as before).
- [x] **MN-shared-8 (number picker):** a `NumberPicker` widget per §5 (sub_card panel + shadow, A / B cells of err_card0, texts and positions, mlscv value red at max, up / down markers, input up / down +-1 press + repeat, left = min, right = max, SE kind 2 per change, A = value, B = 0). Shop Buy / Sell and the equipment Item tab use it. Test: input table, SE log, colour at max. **BUILT 2026-11-28** (`ui/widgets/number_picker.gd`; `Shop.picker` replaces the parchment popup, `Grimoire.picker` = the Item tab count picker: A with owned >= 2, range 1..min(owned, 9), result 0 = SE 0, else count + equip + SE 4; Left / Right no longer step the count). Shop Buy max / Sell max unchanged; held-key repeat for up / down relies on the key echo only (pad stick repeat not read by `MenuInput`).
- [x] **MN-shared-9 (page pictures):** use the files of §6: equipment list right = equip_R0 (already), Martial Arts left / right = marshall_l0 / marshall_r0 (Godot names `marshall_L0` / `marshall_R0`), Results left result_l0, right result_r0 online / **s_result_r0 solo**, shop top shop1_l0 / shop1_r0, bio ui_charaF_L0 / ui_charaF_R0. Test: texture path per page. **BUILT 2026-11-28** (`MenuFrame.set_page_pictures`: Martial Arts marshall_L0 / R0 at (309.33, 96) / (778.67, 96); Results solo = s_result_r0, online = result_r0; shop top already shop1_*; bio ui_charaF_*). The Martial Arts code-drawn icons of the 7 defensive slots are still drawn over marshall_R0 (MN-martial-arts-6 open).
- [x] **MN-shared-10 (biography art):** page 0x1f art top-left (1168, 244) own size (720p (778.67, 162.67)) above ui_charaF_R0 at the same corner (MN-select-character-7). **BUILT 2026-11-28** (`SoloLobby` CHARS: ui_charaF_L0 (309.33, 96), ui_charaF_R0 and chara_SELnn top-left (778.67, 162.67), scale 2/3).
- [x] **MN-shared-11 (book background fade).** Built 2026-11-28. State 4 opens over 0.25 s. State 6 closes over 0.25 s. On leaving the last frame, `MenuFrame._close_book` creates the `BookClose` overlay described in section 1. Covered by `shared_widgets_test`.

- [ ] **MN-shared-15 (perspective-correct book strips; needs V's OK, it brings the bowed resting page back):** `godot/godot/ui/widgets/book_view.gd`. (1) `half_quads`: delete the `if leaf.at_rest():` branch (one flat quad), so a resting leaf uses the 16 strips again. (2) New `const ROWS := 16` and `static func strip_grid(q, ua, ub, va, vb)`: cut each strip into 16 rows, points = lerp of the left edge q0 -> q1 and the right edge q3 -> q2, v = lerp(va, vb), two triangles per row; each `half_quads` entry gets `"grid"`. Depth is constant along a strip edge, so the points are exact and only the inside of a 37 px row is affine. (3) `_draw`: `RenderingServer.canvas_item_add_triangle_array` with the grid instead of `draw_colored_polygon`. Culling, sort keys and draw order do not change. Cost 0.2 ms per half and frame in GDScript on the dev PC (cache the two resting halves if the web build needs it).
  - Test: `tests/ui/book_view_test.gd` `_baseline()`: the baselines of the four rows, mapped through the drawn triangles, must stay within 0.1 px of the exe curve, and the B legend cell must sit 10.7 px (1080p) below the A cell. The same check was run on copies of the scripts: before 12-14 0.59 .. 0.66 px = FAIL on all four; today 0.02 / 1.32 / 2.23 / 3.49 px = FAIL on three, legend 0.0 = FAIL; fixed 0.01 / 0.03 / 0.04 / 0.04 px, legend 10.70 = PASS. The old assert "rest: one flat quad per half" becomes 16 strips.
  - If V prefers the flat page: keep today's code, add a line to DECISIONS.md, and still build (2) and (3) for the turning leaf.

## 8. Button prompts (`godot/ui/button_prompts.gd`, roadmap M3/15 phase 1)
One owner of every button glyph. Static class `ButtonPrompts` (not an Autoload: headless `--script` tests compile before autoloads exist); the signal is `ButtonPrompts.bus.layout_changed`.
- `layout` (the effective one: XBOX / PLAYSTATION / KEYBOARD / NINTENDO), `set_layout(l)` emits the signal. Phase 2 (2026-11-28): `override` (`AUTO` or a layout; `set_override(o)` saves to `user://button_prompts.cfg`, `load_settings()` at start), `auto_layout` from `note_event(e)` (key press -> keyboard, pad input past the dead zone -> by vendor id / name through `layout_for_pad_info`; the `Watcher` node SceneFlow adds feeds it). Own art for PLAYSTATION / NINTENDO / KEYBOARD in `ui/prompt_art.gd` (runtime raster, DECISIONS.md); `glyph()` returns the generated texture + region (48 x 48 round, 72 x 32 label, keycap 48 high and wider); FONT style returns a white variant (`texture`, empty `char`); `code_char` returns private-use characters (`PUA + code`) that `draw_font_text` draws. `swap_text(s)` swaps the button words of a game text (applied in `GameText.get_text`), `controller_picture()` falls back to the Xbox picture, `key_of(action)` / `key_of_button(name)` / `label_of(layout, button)` give keycap / word labels.
- `button_of(action)`: pad button name ("A" .. "Start", "LT" / "RT" from the trigger axes) from the **live InputMap**, so a remap follows; an action absent from the InputMap falls back to the default menu button.
- `glyph(action, style)` / `glyph_for_button(name, style)` -> `{texture, region, font, char}`; `Style.CELL` = `ranktex_0` cell (A (0,32) B (48,32) X (96,32) Y (144,32), 48 px; LB (0,0,80,32) / RB (80,0,80,32) top row (the exe source rects, select-chapter.md); LT / RT / Back have none), `Style.FONT` = convsym character (`A B X Y _ ` ] ^ <`). `glyph_char(action)`, `code_char(code)` (exe button code 0..8 of the save's button map; " " otherwise), `convsym()` font.
- `draw_glyph(canvas, action, rect)` draws the cell (nothing when there is none; a wider cell keeps the rect scale x / 48 and is centred); `bind_redraw(canvas)` makes a canvas redraw on `layout_changed`. Screens call these with the menu actions (`menu_ok` A, `menu_cancel` B, `menu_x`, `menu_y`) and keep only their positions / sizes. `MenuFrame.legend_glyphs = true` draws the legend entries as cells (main menu) instead of circles.
- Moved: pause, Results, Shop, Grimoire, Martial Arts (command string + Back cell), main menu legend. Still circles (no cell position read): Select Character / Chapter, lobby, online, compendiums; the Shop X cell stand-in.

## 9. Menu music (book manager `+0x51c..+0x53c`; read 2026-12-03, Opus batch 5; CONFIRMED unless tagged)
- Fields: `+0x51c` state, `+0x520` request (1 = play a pair, 2 = stop), `+0x524` / `+0x528` requested pair {bank group, cue id}, `+0x52c` / `+0x530` current pair, `+0x534` cue handle (-1 none), `+0x538` fade time in **ms** (CONFIRMED 2026-12-04: `0x82591ab8(handle, d)` sends sound command 0xd with duration d (d < 1 = immediate stop); the audio thread `0x825ccd98` runs one tick per `Sleep(16 ms)` (`0x826566d0(16)`, `[0x8291ccc8]` = 16) and the ramp volume steps by -1 / (d / 16) per tick (integer division, AUDIO.md), so the volume falls linearly 1 -> 0 in floor(d / 16) ticks of at least 16 ms = about d ms), `+0x53c` current group. The pair {5, 0x1683} = "none" (0x1683 = one past BGM_001).
- **Select `0x82419f08(g)`**: pair = table `0x821d05e0`[g]; when it differs from the current pair: request 1 with fade 1000; `+0x53c` = g. Groups: **0 = BGM_002** {0x65, 0x165f}: main menu 0x27, solo lobby 0x28; **1 = BGM_003** {0x66, 0x1660}: Online Play 2, team search 4, host / client Preparations 0xc / 0xd; **2 = BGM_004** {0x67, 0x1661}: Help & Options 0x34 when `[0x8291d9c8]+8` bit 6 is clear. This is the outside-stage path in [Help & Options](help-options.md) and [Leaderboards](leaderboards.md). Both pages close the book on the set-bit path. The group and condition are confirmed for this page; **3 = BGM_007** {0x6a, 0x1664}: the staff roll ([ending.md](ending.md)). Pages request it in the factory (`0x82417e48`) before their ctor; Sound Settings re-selects `+0x53c` after its preview.
- Names: cue id = index in the exe cue-name table (0x80-byte strings, `BGM_002` at `0x821bc140` = 0x165f .. `BGM_012`, `BGM_001` at `0x821bd2c0` = 0x1682, matching title-flow.md); bank group -> table `0x828f5190` (16 B: group, kind, xsb index, xwb index) -> xsb name table (0x80 B, `BGM_002.xsb` at `0x821066e0` = index 0x16): group 0x65 = BGM_002.xsb .. 0x6a = BGM_007.xsb.
- **Stop request** (`+0x520` = 2, any pair {5, 0x1683}, fade `+0x538`): used by the staff roll (1000 ms at 0x3e, 4000 ms at its end), the leave page 0x10 coming from 0x2a (250 ms), Sound Settings preview (1000 ms), the scene code `0x8247e680` (200 ms).
- **State machine `0x82419970`** (book update, every frame): 0 idle: request 1 for a new pair -> current = pair; if a cue plays: fade it out over `+0x538` (`0x82591ab8`, sound command 0xd) -> 1, else -> 2 (if slot 1 plays without a handle: stop it `0x82591b58` -> 1); request 2 while slot 1 plays: fade out -> 4 (no handle: stop -> 4; not playing: -> 5). 1: wait until slot 1 is silent -> 2. 2: wait for the sound loader (`0x82591728`), load the bank group (`0x825910f0`) -> 3. 3: wait for the loader, play the cue (`0x82591790`) -> handle, 0. 4: wait until silent, current = none -> 5. 5: wait for the loader, handle -1 -> 0.
- Godot: `MenuMusic` (`audio/menu_music.gd`, owned by `SceneFlow`, built 2026-12-03); BGM_002 / 003 / 004 / 007 extracted with loop points (BGM_007 has none: plays once through).
- [x] **MN-shared-12 (Sonnet), BUILT 2026-12-03 (`MenuMusic`, `menu_music_test`; pages call `MenuMusic.select_group`: main menu / solo lobby 0, Online Play and Preparations 1, Help & Options 2, staff roll 3; SceneFlow stops it for title / stage with 200 ms):** extract BGM_002, BGM_003, BGM_004, BGM_007 in `tools/rebuild_assets.mjs` (as the jingles, with loop points in `bgm.json`); a `MenuMusic` owner (one per book, like the exe's manager): `select(group)` per page as listed (main menu / solo lobby 0, online pages 1, Help & Options 2 outside a stage, staff roll 3), cross-fade = fade the old cue out over 1.0 s then start the new one; `stop(ms)`. Test: page changes main menu -> solo lobby keep BGM_002 playing (same pair, no restart); solo lobby -> Online Play fades to BGM_003.

## 10. Default page pictures (factory tail `0x82417e48`; CONFIRMED 2026-12-03)
- After every page's ctor the factory sets the page pictures `+0x78` (left, drawn at (464, 144)) and `+0x7c` (right, (1168, 144)) from the book textures: left = {`book00`, `left_page00`, `left_page01`}[i], right = {`book01`, `right_page00`, `right_page01`}[j] (name table `0x821d03e8` entries 1..3 / 4..6). i = one random bit (random stream 0, `0x825c09a8(0)` vt+0x10, bit 8), plus 1 when it is >= the previous left index (book `+0x51a`; the book ctor `0x82416d10` sets `+0x518..+0x51b` = 0, so a fresh book starts from index 0, CONFIRMED 2026-12-04): **a random choice among the two pictures not used by the previous page**; j the same with `+0x51b`. No page ctor writes `+0x78` / `+0x7c` (searched 0x823d0000..0x82445000), so page-specific art (result_l0, shop1_*, ...) is drawn by the page itself over these.
- Godot: `MenuFrame` takes its pair from `DefaultPages` (built 2026-12-03), placed as before (PAGE_L / PAGE_R).
- [x] **MN-shared-13 (Sonnet), BUILT 2026-12-03 (`DefaultPages`, `menu_frame_test`):** `MenuFrame` picks each new page's left / right default pictures as above (one random bit, never the previous page's index; start index 0, CONFIRMED 2026-12-04 from the book ctor: only the comment in `default_pages.gd` still says INFERRED). Test: 100 page changes never repeat the previous index and use all three files.

## 10b. Draw order inside a layer (read 2026-12-04, Opus; CONFIRMED)

PS3 cross-check (M8/05 B.3, 2026-12-12). The demo EBOOT function `gs::Renders::Packet::SortFunc` at `0x007ffcb8` loads a float from each packet at `+0xa8` and returns 1 only for strict less-than (`fcmpu`, `blt` at `0x007ffccc`). Xenon partition `0x8261b8f0` compares the two `+0x19c` floats in both directions. Equal keys have no tie-break here. The menu helpers take their key per draw. This comparison supplies no shared menu depth constant.

- Every draw packet carries a key at `+0x19c`; the menu helpers `0x823da0c8` / `0x823da2d0` / `0x823dae00` put their f1 there (`0x82471558`), the book leaf its w x 3000 + bias + max z (section 1), the result splash 1000 + task order (game-over.md). Each render list (4 offscreen lists `VIEWPORT_OFFSCREEN0..3` set up by `0x82470e80`, 11 scene layers by `0x82471b10`; both clear the list's "keep order" flag bit 0) is drawn by `0x8261ae30`: copy, **std::sort ascending by `+0x19c`** (`0x8261b770`, introsort with heap fallback `0x8261bda0`, comparator `<`; not stable: equal keys come out in any order), then each packet in that order (`0x8261b508`). So **a larger key is drawn later = on top**, independent of the call order. Keys seen in the screen docs: 1.0 (Controller Settings highlight), 1.1 (pictures, `ranktex_0` legend cells), 1.2 (the selected leaderboard tab) (controller-settings.md, select-chapter.md, leaderboards.md).
- [x] **MN-shared-14 (Sonnet, 2026-12-04; BUILT 2026-12-04 with MN-controller-settings-11, no other mismatch found):** where two menu items overlap, the Godot node / draw order must follow the exe keys (lower first). Known case: Controller Settings highlight 1.0 under the picture 1.1 (MN-controller-settings-11, Godot draws it on top today). When a screen doc lists f1 values for overlapping items, check the order in its Godot page; no other mismatch is known (equal keys: any order).

## 11. Widget tables as data (rule for tools, 2026-12-03)
- Page widget tables are **parallel data arrays** in the exe, one entry per widget: text id u32, font style u32, alignment u32 (0 left, 1 centre, 2 right), tracking s32 (all in .rdata `0x821c....`/`0x821d....`), x / y f32 pairs and scale f32 pairs (in .data `0x828f....`). A tool reads them from the PE image (`_scratch/rebuild/default.pe`, file offset = address - 0x82000000) with the count from the page's loop.
- **But entries that depend on the page geometry are 0 in the image and filled at boot by C++ static initializers** (small functions at `0x828xxxxx`, only `lis` / `lfs` / `fadds` / `fmuls` / `stfs`, e.g. `0x8280f0c8` for page 0x2c, `0x82806828` for the Monster Compendium list, `0x828041c8` Grimoire top, `0x82811db0` Help & Options title x = 816, `0x82812d78` Settings list title x = 816). Find them with `tools/ghidra/xref.py <pe> 82000000 <table address>` (any reference outside the page code) and evaluate them, or the table is wrong (x 0). The screen docs give the evaluated values.
- Pages without such a table build their widgets in ctor code with constants (e.g. the staff roll 0x3f, ending.md); the screen doc says which.

## 12. Row text anchor (`0x823dc628`; read 2026-12-03, Opus batch 7)
- Pages pass their list-row widgets (and the red cursor copies) through it after creating them (14 callers: Online Play, Match Setup, the lobby pages, ...). It sets the text engine line gap `+0x48` = floor(60 / (sy x 1.5) - h + 0.5) (h = the font's line metric, font vt+0x14 = kbf byte 0x0c, 43 for mlscv / 38 for arrab; a **60 px 1080p line pitch** at the row's y scale), the anchor field `+0x7c` = 0, and moves the widget up by (ascent + descent) x sy x 1.5 x 2/3 (`0x82371880`: font vt+0x1c + vt+0x20 = kbf bytes 0x10 + 0x11: mlscv 17 + 17, arrab 15 + 15). CONFIRMED (code); INFERRED meaning: `+0x7c` 0 = top anchor, so the move keeps a one-line row where the table puts it (y = text bottom) and lets a wrapped row grow downward. Godot: `MenuWidgetTable` (y = text bottom) needs no change for one-line rows.

## PS3 twins (M8/04 audit)
The PS3 debug demo names the shared widgets and page base `BookMenu::MenuBase`, the manager `CampMenu::Internal` and the page classes below. Names matched only by role or signature remain **INFERRED**. The [factory cross-check](#page-factory-cross-check) confirms the page mappings from both binaries. The constructor arguments `(BookMenu::MENU, uint, PaperGrid*, PaperGrid*)` carry the **previous** page ID (zero on a fresh open), viewport index and two leaves. Both factories load the previous ID from the old page at `+0x80` (PS3 `0x001d6070` or `0x001d61fc`) and write the requested ID to the new page at `+0x80` after construction (PS3 `0x001d5fdc`, Xenon factory tail).

**Vtable rule (Xenon slot N = PS3 slot N + 1, destructor shift, ps3_demo_symbols.md).** Every PS3 page vtable has the same 8 slots, `MenuBase` defaults overridden per screen: 0 / 1 dtors, 2 `SetPos(VECTOR3 const&, float)`, 3 `SetColor(uint)`, 4 `onSelect(float)`, 5 `onUpdate(float, float)`, 6 `onDrawPaper()`, 7 `onDrawFront()`; `WaitMenu` adds slot 8 `isReqSelected()`. That lines up with the Xenon page vtable: vt+4 set pos / scale (`0x823d9f48`), vt+8 set colour (`0x823d8b20`), vt+0xc input (the timer slot of the riffle, `0x823db268`), vt+0x10 update, vt+0x14 own draw into the page target (paper, §1), vt+0x18 draw after the half meshes (front), vt+0x1c "ready" (= `WaitMenu::isReqSelected`). Screen classes also use a pimpl: `<Class>::Internal` holds `Initialize`, `createText`, `createCursor`, `setCursor(int, int)`, `Select(float)`, `Update`, `DrawPaper`, `DrawFront`, `createDialog`.

| Shared piece (Xenon) | PS3 class / method (EBOOT addr) | Match basis |
|---|---|---|
| Page base `0x823d9de8` / vtable `0x821e82c4` | `BookMenu::MenuBase` (vtable above; `SetPos` `0x003eb67c`, `Select(float)` `0x003eb6d8`, `DrawPaper()` `0x00429078`, `ForceSelected` `0x004186cc`) | slot order + `SetPos(pos, scale)` = vt+4 pos / scale |
| Book manager `0x82416d10` / `0x82417a60` / `0x82417cf8` | `CampMenu::Internal` (ctor `0x001d3f34`, `update(float)` `0x001db0c4` 3200 B, `updateMenu` `0x001d733c`, `draw` `0x001d8c70`, `drawMenu` `0x001d3158`, `isBusy` `0x001d47a4`), singleton `CampMenu::getInstance` | one object, update / draw split |
| Page factory `0x82417e48` (id, back, fresh) | `CampMenu::Internal::setNewMenu(BookMenu::MENU, BookMenu::Result::DIR, bool)` `0x001d5a30` (6412 B, the big switch); `searchMenuTable()` (page table lookup, address in all_symbols.tsv); open flag ~ `open(OPENMENU, uint)` `0x001d3294` / `OpenMenu`; close ~ `ForceCloseMenu` `0x001d42c8`, `forceChange(CHANGEMENU)` `0x001d78ec` | **CONFIRMED** factory switch and constructor arguments below |
| Book wall / background fade `0x82417bb0` | `CampMenu::Internal::drawBG(float)` `0x001d4680` | name + float alpha arg |
| Texture groups `0x82419f88` / `0x8241a118` (§6) | `CampMenu::Internal::freeDdsGroup(LOAD_TEX, ..)` `0x001d4a30`, `waitDds`, `isDdsReady`, `createOpd` / `destroyOpd` / `waitOpd` | group load / free by enum |
| Menu music `+0x51c..` (§9) | `CampMenu::PlayBgm(MENU_BGM_ID, float)` `0x001d2020`, `Internal::playBgm` `0x001d1f8c`, `updateBgm` `0x001d2374`, `stopBgm(float)` `0x001d2664`, `isMenuBgmBusy`, `GetLastBgmId` | cue + fade-time (float) request |
| Page-flip leaf `0x823d8a48` .. (§1) | `BookMenu::PaperGrid` (`Initialize` `0x0042d980`, `Update(float, float)` `0x0042e0f0`, `updatePos(bool)` `0x0042dcd8` = `0x823d8e40(obj, snap)`, `SetDir` / `ForceSetDir` = direction change `0x823d8cf0`, `ForceSetRate`, `makeBezier()` `0x003f3b40` = curve tables `0x823d8fc8`, `measure(Effect::Bezier)` `0x0042d424` = arc table `0x823d9570`, `IsDone`, `GetCtrlPos`, `GetRateX/Y`, `adjustRate`) | method-per-routine; `updatePos(bool)` = the (obj, 0/1) snap flag |
| Half-page mesh `0x823d9810` / `0x823d9968` / `0x823d9b40` | `BookMenu::PaperDraw` (`drawPage()` `0x0042c828` 3000 B, `drawOneDivision(int, int, PAGE, VECTOR4*)` `0x0042c248` = the strip quad, `SetTexInfo` `0x003f3978` / `0x003f3a68` = UVs `0x823d9860`, `TurnPage(DIR)` `0x00433e98`, `Update`, `SetPos`) | `PAGE` enum = side 0 / 1, division = the 16 strips |
| Riffle page base `0x823db4c0` | `BookMenu::WaitMenu` (ctor `0x00448d10`, vtable + slot 8 `isReqSelected` = Xenon vt+0x1c ready; `SetSecPerPage(float)` = period factor `+0x3dc`, `SetSeEnable(bool)` = `+0x3d8`, `SetDir(DIR)` = `+0x3d0`, `isLastPageInvoked`, `SetDone`, `Internal::initWaitPaper` `0x00445034`) | field-per-setter; vtable slot 8 |
| Frame hint style `0x823dc740` / position `0x823dc8b8` | `BookMenu::SetupTopTitle(agcs::BmpString*)` `0x001bf4fc` (412 B) / `BookMenu::SetPosTopTitle(BmpString*)` `0x001be8ec` (180 B) | name "top title" = the top-bar hint |
| Row anchor / multi-line `0x823dc628` | `BookMenu::SetupMultiLine(BmpString*, int)` `0x001be9a0`, `GetSpacing(int)` `0x001beae4` | weak: line gap + wrapped rows only |
| Markers `0x823db828` / `0x823db980` / update `0x823db8e0` | `BookMenu::Arrow(DIR)` (`SetPos`, `SetSelected`, `SetClicked`, `Update(float)` `0x0042b1c4`, `DrawFront`) = one marker; `BookMenu::ArrowDouble` (`SetPos(v2, v2)`, `SetVisible(bool, bool)` = the two enable bytes, `SetClicked(Arrow::DIR)` = the 0.5 s pulse, `Update` `0x0042b060`) = the pair | pair with two visible flags; `SetClicked` = pulse |
| Scroll bar `0x823dfc60` | `BookMenu::ScrollBar` (`SetPos`, `SetHeight(float)` = L, `SetNumTotalItem` = count, `SetNumPageItem` = rows visible V, `SetCurItem` = top, `SetBaseVisible(bool)` = draw track `+0x1c`) | one setter per field `+0..+0x1c` |
| Number picker `0x823de348` | `BookMenu::NumDialog` (`SetMaxNum` / `SetMinNum`, `GetNum`, `SetAButtonTextId` = button text `+0x18`, `SetPosition`, `GetResult(uint&)`, `ClearTextIdStrList` = add text id `0x823de440`, `ClearCharStrList` = add literal `0x823de558`) | field-per-setter |
| Lobby parchment popup `0x823ddba0` (Yes / No / OK) | `BookMenu::Dialog` (`SetString(textId, Dialog::TYPE)`, `GetResult()` `0x001bf9b4`, `SetPaperInfo`, `DrawPaper` / `DrawFront`, `Update(float)`); `BookMenu::LeftMember::Dialog` (left-page variant); `BookMenu::NumDialog`; per screen `<Class>::Internal::createDialog` / `setDialog` | `TYPE` = popup type arg of `0x8243efc8(text, type, next)` |
| Pen cursor `0x823dc9a0` / check `0x823dca50` / update `0x823dcb20` | `BookMenu::Cursor` (`SetPos(x, y)` `0x00450214`, `ForceDecide` `0x0042891c`, `IsBusy`, `IsDecideAnimFinished`) | "decide anim finished" = the pen check that ends before the page turn |
| Slider bars (Sound Settings) | `BookMenu::Gauge` (`SetPos`, `SetWidth`, `SetRate`, `SetColor(uint, uint)`) | one-to-one with the volume bars |
| Hold repeat §7b (pad object `0x825c3670`, book open `0x82416fc8` / close `0x82417208`) | `BookMenu::SetRepeatSetting()` `0x001beb84` / `ResetRepeatSetting()` `0x001beb60`, `IsRepeated` / `IsPressed` / `IsClicked(FUNC_BUTTON [, PAD_INDEX])` `0x001bebb0..0x001bef0c`, over `agcs::Pad` | set on book open, reset on close = the 100 ms / 20 ms switch |
| Button map / legend glyph cells | `BookMenu::SaveData::GetButtonFromFunc` / `SetButton` / `GetPadFromFunc`, `GetDefaultButtonFromFunc`; legend art `BookMenu::DrawAccept_Paper` / `_Front`, `DrawCancel_Paper` / `_Front` | accept / cancel legend pair |
| Menu SE (move / OK / page kinds) | `BookMenu::PlaySe(SOUND_ID)` `0x001bf698`, `getSoundId(SOUND_ID)` `0x001be7cc`, `PlayCharaSelSe` | `SOUND_ID` enum = SE kinds (values not in symbols) |
| Default page pictures §10 | no PS3 name found: searched `BookMenu::` / `CampMenu::` for Random / Default / Cover / Leaf / Back / Wall / Tab (only `GetDefaultWindowColor` / `GetDefaultVolume` / default-button hits, all unrelated) | the picture choice is probably inside `PaperDraw::SetTexInfo` or `CampMenu::Internal::createOpd`: unread |
| Frame / top bar hint widget and player cards `0x82401300` | no PS3 name found: searched `Card`, `PlayerCard`, `Frame`, `Header` in `BookMenu` / `CampMenu` (player data is `CampMenu::LoadPlayerChara` / `GetCharaTex(COMMON_TEX_CHARA)`) | |

**Pen check (CONFIRMED 2026-12-26: `0x823dca50`, `0x823dcb20`, `0x823dc940`).** `0x823dca50(t, pen)` plays the check animation once and stores t at pen `+0x14`; when the animation has ended, `0x823dcb20` counts t down and returns the pen to idle; t = -1 (`0x821030c8`) never ends. `0x823dc940` = idle at once: every cursor move of every page calls it with the new position, and so does the return from a sub-state to the rows. Calls: t = -1 for a row that opens an edit state or leaves the page (Screen `0x82427ea0` row 0 / Done, Camera `0x82424a08` rows 0 / 1 / 3 and the slot, Window `0x823f5108` colour rows / Done, Sound `0x823f0158`); t = 2.0 for Defaults on Screen, Window, Sound and Controller Settings (`0x823e6eb0`) and for an equip in the Grimoire (`0x823e8500`); Camera's Defaults has no check. Godot: `MenuList.pen_check(pen, hold)`, `pen_idle`, `pen_check_hold` (`tests/ui/pen_check_test.gd`; before that the check dropped after its animation on those pages).

Extra PS3 classes with no Xenon-routine row above: `BookMenu::AutoSave` (the autosave indicator: `Start`, `Update`, `DrawPaper` / `DrawFront`), `BookMenu::Result::DIR`, `BookMenu::PaperGrid` use in every screen ctor.

### Page factory cross-check

**CONFIRMED (M8/05 A1, 2026-12-12).** `CampMenu::Internal::setNewMenu` selects 55 distinct page classes for 62 page IDs. Both builds agree on the dispatch for 61 IDs. At 0x1f Xbox opens a biography and the demo opens a tutorial. The table covers the book pages in [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Of the 34 screen checklists, [title flow](title-flow.md), [pause](pause.md) and [Game Over](game-over.md) are separate sequences or stage overlays. The main menu after the title is 0x27. The notice pages are in the book, while the platform save dialogs are separate.

- **Xenon** `0x82417e48`, Ghidra `re/xe_decompiled.c` lines 605661–607718 and patched PE at `0x82418068..0x824180a4`. For unsigned `id - 2 <= 0x3d`, the target is `0x824180a8 + u16be(0x821df3b0 + 2 * (id - 2))`. The Grimoire entry 0x11 and the default both go to `0x82419488`. The update at `0x82417a60` handles a request for 1 by closing the book.
- **PS3** `USRDIR/EBOOT.BIN` at `0x001d5a30`, Ghidra PowerPC 64 BE listing. The decompiler missed the indirect switch. At `0x001d5be8..0x001d5c0c` the code bounds the unsigned ID at 0x3f and loads the table pointer from `r2 - 0x29e4` (TOC `0x00e32e60`). Each target is `0x001d5c10 + s32be(0x001d5c10 + 4 * id)`. Slots 0, 1, 0x11 and the out-of-range branch all go to `0x001d5d10`. Follow the branches to the constructor calls and resolve their destinations in `game/ps3demo/index/all_symbols.tsv`. All 55 dispatched classes have entries in `vtables.tsv`.
- **Reading the table.** The Xenon column gives the constructor, or the final vtable (`vt`) where the factory builds the derived page inline. The next columns give the PS3 case entry and the constructor it reaches. Matching cases confirm page identities. They do not establish which callers request each page, UI coordinates, network behavior, or enum member spellings.

| ID | Screen | Xenon ctor or vt | PS3 case | PS3 class and ctor |
|---|---|---|---|---|
| 0x02 | Online Play | `0x82409320` | `0x001d6428` | `MatchingMenu_Mode` `0x00499530` |
| 0x03 | Match Setup | `0x8240cc50` | `0x001d63f4` | `MatchingMenu_Root` `0x004aad1c` |
| 0x04 | Join invite | vt `0x821e86cc` | `0x001d62e8` | `MatchingMenu_WaitSearch` `0x00456b20` |
| 0x05 | Quick Match search | vt `0x821e86cc` | `0x001d6348` | `MatchingMenu_WaitSearch` `0x00456b20` |
| 0x06 | Custom Match | `0x82404480` | `0x001d638c` | `MatchingMenu_Custom` `0x0049e53c` |
| 0x07 | Create a Team | `0x824031d8` | `0x001d654c` | `MatchingMenu_Create` `0x00494e98` |
| 0x08 | Custom Match search | vt `0x821e86cc` | `0x001d6358` | `MatchingMenu_WaitSearch` `0x00456b20` |
| 0x09 | Select a Team | vt `0x821e8678` | `0x001d64e4` | `MatchingMenu_Select` `0x004f8b74` |
| 0x0a | Join team | vt `0x821e86e8` | `0x001d6518` | `MatchingMenu_WaitConnect` `0x00456108` |
| 0x0b | Create team | `0x8240f870` | `0x001d64b0` | `MatchingMenu_WaitCreate` `0x00457a74` |
| 0x0c | Host preparations | vt `0x821e85ec` | `0x001d666c` | `MatchingMenu_LobbyP` `0x004d194c` |
| 0x0d | Client preparations | vt `0x821e85d0` | `0x001d6580` | `MatchingMenu_LobbyC` `0x004d6eb0` |
| 0x0e | Host waiting | `0x8240b2a0` | `0x001d6628` | `MatchingMenu_RecruitP` `0x004d5234` |
| 0x0f | Client waiting | `0x82409dd0` | `0x001d6710` | `MatchingMenu_RecruitC` `0x004d2f48` |
| 0x10 | Leave team | vt `0x821e8704` | `0x001d6ab4` | `MatchingMenu_WaitTerm` `0x0045704c` |
| 0x11 | Grimoire top (default) | `0x823ed5a8` | `0x001d5d10` | `CampMenu_Root` `0x004ae91c` |
| 0x12 | Offensive gear | `0x823f3010` | `0x001d6a44` | `CampMenu_Weapon` `0x004a56f8` |
| 0x13 | Defensive gear | `0x823e5260` | `0x001d6a7c` | `CampMenu_Armor` `0x0049250c` |
| 0x14 | Martial arts | `0x823ec468` | `0x001d6964` | `CampMenu_Martial` `0x004abfa0` |
| 0x15 | Sound settings | vt `0x821e848c` | `0x001d699c` | `CampMenu_Sound` `0x004cfaa4` |
| 0x16 | Window settings | `0x823f4c50` | `0x001d69d4` | `CampMenu_Window` `0x004acac8` |
| 0x17 | Controller settings | `0x823e6af8` | `0x001d6a0c` | `CampMenu_Config` `0x0049b478` |
| 0x18 | Equipment list | vt `0x821e83e8` | `0x001d6754` | `CampMenu_Equip` `0x004c3e70` |
| 0x19 | Monster list | `0x823f93d8` | `0x001d678c` | `DicEnemy_Root` `0x004bca9c` |
| 0x1a | Monster spread | `0x823f7340` | `0x001d67c4` | `DicEnemy_Enemy` `0x0044b378` |
| 0x1b | Return to list | `0x823fa5a8` | `0x001d67fc` | `DicEnemy_Wait` `0x0044a9f0` |
| 0x1c | Open spread | `0x823fa5a8` | `0x001d6854` | `DicEnemy_Wait` `0x0044a9f0` |
| 0x1d | Item Compendium | `0x823fadf0` | `0x001d68ac` | `DicItem_Root` `0x004bbce8` |
| 0x1e | Select character | vt `0x821e8750` | `0x001d68f4` | `SelChara` `0x0048fc54` |
| 0x1f | Biography on Xbox, tutorial on PS3 | `0x824137a0` | `0x001d692c` | `SelCharaTut` `0x001d1884` |
| 0x20 | Select chapter | vt `0x821e8798` | `0x001d6e68` | `SelStage_Root` `0x004cce34` |
| 0x21 | Confirm chapter | `0x824163f8` | `0x001d6e9c` | `SelStage_Select` `0x00449dc8` |
| 0x22 | Load game | `0x82422a10` | `0x001d6ed0` | `GameMenu_WaitStage` `0x0045262c` |
| 0x23 | Load replay | `0x82422a10` | `0x001d6ed0` | `GameMenu_WaitStage` `0x0045262c` |
| 0x24 | Chapter after loading | `0x82421e78` | `0x001d6f38` | `GameMenu_Stage` `0x00449928` |
| 0x25 | Before results | `0x8241f778` | `0x001d6f6c` | `GameMenu_WaitResult` `0x00453054` |
| 0x26 | Results | vt `0x821e8e8c` | `0x001d6b34` | `GameMenu_Result` `0x004fc9e4` |
| 0x27 | Main menu | `0x8243d938` | `0x001d7008` | `TitleMenu_Root` `0x004a79a4` |
| 0x28 | Solo lobby | `0x8243cad0` | `0x001d7090` | `SingleMenu_Root` `0x001e5004` |
| 0x29 | Riffle to 0x2a | `0x823db4c0` | `0x001d712c` | `BookMenu::WaitMenu` `0x00448d10` |
| 0x2a | Return-to-title notice | `0x8241dd60` | `0x001d7274` | `ErrorMenu_Title` `0x00449a98` |
| 0x2b | Riffle to 0x2c | `0x823db4c0` | `0x001d7220` | `BookMenu::WaitMenu` `0x00448d10` |
| 0x2c | Network error | vt `0x821e8e50` | `0x001d7240` | `ErrorMenu_Menu` `0x00449c30` |
| 0x2d | Saved films | `0x82432310` | `0x001d7164` | `ReplayMenu_Root` `0x001e027c` |
| 0x2e | Save own film | `0x82432310` | `0x001d719c` | `ReplayMenu_Root` `0x001e027c` |
| 0x2f | Save download | `0x82432310` | `0x001d71bc` | `ReplayMenu_Root` `0x001e027c` |
| 0x30 | Leaderboard mode | vt `0x821e9000` | `0x001d71dc` | `RankingMenu_Root` `0x00496668` |
| 0x31 | Chapter filter | vt `0x821e901c` | `0x001d6c40` | `RankingMenu_Single` `0x004e3c84` |
| 0x32 | Survival filter | `0x8242efc0` | `0x001d6c74` | `RankingMenu_Survival` `0x004a1960` |
| 0x33 | Ranking table | `0x824297d0` | `0x001d6ca8` | `RankingMenu_Ranking` `0x004b6610` |
| 0x34 | Help & Options | `0x82426c78` | `0x001d6cdc` | `OptionMenu_Root` `0x004d0050` |
| 0x35 | How to Play topics | `0x82423868` | `0x001d6d98` | `ManualMenu_Root` `0x004a0014` |
| 0x36 | How to Play text | `0x82422d00` | `0x001d63c0` | `ManualMenu_Manual` `0x004497e8` |
| 0x37 | Controls | vt `0x821e8f68` | `0x001d6e00` | `OptionMenu_Control` `0x00449620` |
| 0x38 | Settings | `0x82428b20` | `0x001d6e34` | `OptionMenu_Setting` `0x004af4c8` |
| 0x39 | Screen settings | `0x82427bd8` | `0x001d6b68` | `OptionMenu_ScreenSetting` `0x004ec738` |
| 0x3a | Camera settings | `0x824244f0` | `0x001d6b9c` | `OptionMenu_Camera` `0x004eda68` |
| 0x3b | Shop | vt `0x821e9114` | `0x001d6bd0` | `ShopMenu_Root` `0x004a28d0` |
| 0x3c | Buy | vt `0x821e90f8` | `0x001d6c08` | `ShopMenu_Buy` `0x004c560c` |
| 0x3d | Sell | vt `0x821e9130` | `0x001d6afc` | `ShopMenu_Sell` `0x004c5b6c` |
| 0x3e | Staff roll transition | vt `0x821e8e30` | `0x001d6fa0` | `Credit_Wait` `0x00453a54` |
| 0x3f | Staff roll entry | `0x8241c560` | `0x001d6dcc` | `Credit_Root` `0x0049cf04` |

#### Shared cases and exceptions

- **Search and replay.** 0x04 and 0x05 run different setup before reaching the 0x08 constructor. Xenon installs `0x821e86cc` after the shared `0x8240f2a8` base. Joining (0x0a) and leaving (0x10) install their own vtables after that same base. Loading 0x22 and replay loading 0x23 share a single case. For 0x2d–0x2f, both builds pass modes 0, 1, 2 in order to one replay constructor (Xenon join `0x824193d0`, PS3 `0x001d7180`).
- **Compendia.** Both factories pass book `+0x388` to the monster list and spread. Both riffles use the same class and set the next page to 0x19 or 0x1a (Xenon `0x824183b4`, inner `+0x3dc`, PS3 `DicEnemy_Wait::SetNextMenu` calls at `0x001d6848` and `0x001d68a0`). The item page receives book `+0x38c` after construction (`0x823fb078` and `DicItem_Root::SetData` at `0x004c2b5c`). The earlier name search missed the `DicEnemy` and `DicItem` prefixes.
- **Character biography.** Xenon `0x82418a74` allocates 0xa0 bytes for `0x824137a0` (vt `0x821e876c`). Its structural twin is **`SelCharaExp`**. The PS3 ctor `0x00449f50` and initializer `0x004284c8` match the 0x30-byte internal object at `+0x9c`, owner at internal `+0x28`, common data at `+0x24`, text creation (`0x82413c68` / `0x0040d6f8`) and final stores to `+0x10` and `+0x14`. The demo factory instead allocates 0x180 bytes and calls `SelCharaTut` at `0x001d6958`. No case calls `SelCharaExp`. Keep the Xbox biography.
- **Notices.** 0x29 and 0x2b both use the generic `BookMenu::WaitMenu`. Xenon sets 0x2a or 0x2c before `0x82418d38`. PS3 sets the target at `0x001d7140` or `0x001d7234` and joins at `0x001d7148`. The 0x2a `ErrorMenu_Title` constructors share the 0x24-byte internal object, owner at `+0x1c` and two cleared flags. The Xbox sign-in and storage triggers remain platform-specific. Page 0x2c uses `ErrorMenu_Menu`. The matchmaking waits belong to other IDs.

**Scope.** The class map resolves the factory question. The switch contains no member names for `BookMenu::MENU`, `SOUND_ID`, `OPENMENU` or `LOAD_TEX`. No Godot fix follows from the factory comparison.

## Compared with the captures at rest, 2026-12-28 (order 37)
- **Pen and arrows are drawn at their own size in the 1080-line menu space = x 2/3 on our 720-line pages** (nib 56 px -> 37, arrow 32 -> 21). Ours drew both unscaled, 1.5 times too large, on every page; `MenuList.OPD_SCALE`, `shared_widgets_test`. All other menu OPD art had the factor already.
- Method: `_scratch/pagevis.sh` renders pages at rest, `_scratch/tools/pagepairs.py` / `pagezoom.py` put them beside `docs/ref/menus`.

## Player card (solo) (`0x823ff438`, read and built 2026-12-28, CONFIRMED + capture)
- Card manager `[0x8291d950]`: kind 0 = lion crest (`0x823ff3a8`), **1 = the player's card**, 2 = lobby grid (`0x823ffbf0`). The solo lobby switches it on (`0x82401300(1)`), main menu and ending off, so it stays over Shop, Grimoire, settings and Results. Ours lived inside the lobby page and vanished on every page above it.
- 336 x 144 at (96, 192): `mem_card.png` strip (0, 288); solo (S `+0xfc6`): the two lions (0, 784, 240 x 48) at card + (92, 83) over the online badges; the character's sprite in the chosen colour, **animation = record `+0x296`** (Soma 1, Alucard 9, Jonathan 1, Julius 33, Richter 30, Shanoa 1, Charlotte 1, Yoko 1, Maria 1, Simon 1, Fuma 2), scale 1.5 (`0x821c67c8`), at card + (53, 120 + 1.5 x record `+0x28c`); profile name at (12, 8); short name centred at (209, 76).
- Built: `ui/widgets/solo_card.gd` in `MenuFrame`, `ui/solo_card_test`. Ours: the name of the online settings stands for the Xbox profile; drawn in the bitmap font `gamertag0`, black set (`0x823db1d8`), as on the Results page; no slide-in. The multiplayer lobby's `LobbyCards` still use the round portrait (online part, not touched).

## Letter spacing: two text engines (CONFIRMED 2026-12-28, code + captures)
- **Menu texts** (object `0x82370628` -> `0x82636168`, defaults `0x82637810`; pen `0x82635000`, `0x82635188`): pen += (advance byte + spacing `+0x44`) x text scale. The spacing is a whole number of **font pixels** and **1 by default**; pages set it with `(int)(0x823dc5c0(t) x 36 or 24)` (t < -50 halved in English): -100 -> -1, -120 (mlscv) -> -2, +100 -> +2. So it grows with the text scale; ours used x 2/3 at every size, and 0 where the exe keeps the default (pause menu rows and legend).
- **Mesh texts** (`0x82370bf0`: popup cards, notice boxes, prompts, speech bubbles, phrase wheel, number picker, colour picker, player card, Controls page): pen += **ink width** (`.kbf` byte 6; a blank uses the advance byte 10) + half the left bearing (byte 8, cut towards 0); the ink starts at the pen. No spacing argument (the -2 is the line pitch). A text of several lines is one mesh: the block is centred, its lines start at the left.
- Built: `MenuList.mesh_width` / `draw_mesh_text`, `MenuWidgetTable.track_px(t, unit, scale)`, `MenuList.DEFAULT_SPACING`; `ui/menu_tracking_test` (word widths of the popup capture within 5 px). Captured book pages are 2 to 3 % wider than flat ones (the page bends), which had hidden the difference.
- **Text scale fields count in the 720-line space** (38 px x 0.8 = 30.4 px); only positions are x 2/3.
