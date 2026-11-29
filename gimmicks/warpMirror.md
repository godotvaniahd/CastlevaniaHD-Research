# warpMirror (pair of mirrors that move the player between them)

Class index 26, create `0x823adcb8`, ctor `0x823add10`, vtable `0x821e7908` (exe 0.0.2.4). Init `0x823adf68`, load `0x823adfc0` (3 textures `data/gimmick/wmirror00/wmirror00_NN.dds`, table `0x821d5470`, plus two shader groups), unload `0x823ae0e8`, per-frame player reflection + action boxes `0x823ae168`, update `0x823ae6c0`, draw `0x823aebf8`, message `0x823af7d0`. CONFIRMED unless tagged.

## set.dat params
- p0, p1 = (toX, toY) = position of the **second mirror**; the object's own (x, y) is the first mirror. One object = both mirrors (index 0 = own, 1 = target).
- p2 = type 0..2 (>= 3 -> 0). Type 1: +0x120 = 0, +0x150 = 1 and the two mirror surfaces cross-fade during a warp (state 6); meaning of 0/2 GAP.
- Chapter 1: one object at (2880,2116) -> (2712,2116), type 1.

## Behaviour
- **Reflection**: every frame it copies the local player's current sprite frame (character id, anim, flip; `0x824481b0`, `0x82448730`, `0x823d2df8`) into both mirrors (2 sprite objects each), so the mirror shows the player.
- **Action box**: while idle (state 2) each mirror has a box (+0xfc.., `0x82372980`); when the player is inside, the mirror index is stored (+0x1a4) and an "action available" message is sent to that player (same pattern as `switch`: message 0x106 to the player, handled at `0x82460c00` -> `0x824617a8`). When the player then performs the action, the player sends **0x209** -> +0x1a8 = 1.
- **Warp sequence** (update, values CONFIRMED):
  - state 2 -> 3 on +0x1a8: chosen mirror = +0x1a4.
  - state 4: the player is walked to the mirror centre: input left/right (+0x1b8 = 1/2) until |dx| <= 2 px or 3 s.
  - state 5: when the player is within 5 px or after 1 s: camera/screen hand-off (`0x82596ee8`, 0.5 s, global `[0x8291d9cc]` flags 1/2), the player is moved to the other mirror (INFERRED from the target mirror position passed), **`SE_GM_WARP_MIRROR` (0x209 sound id)** at the target.
  - state 6: 1.0 s; type 1 cross-fades the surfaces; then back to state 2.
- No collider, no damage.

## Co-op
- Reflection uses the local player only (`0x8245cce8` local handle). Each player warps himself (INFERRED).
- V: is the warp triggered with RT (contextual action) or Up? The code only shows a player-sent 0x209 after the 0x106 prompt.

## Checklist audit (Opus, 2026-11-14, run 1; no new exe reads: budget)
Routines (vtable `0x821e7908`, slot by slot) against `godot/gimmicks/gimmick_warp_mirror.gd`:
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823ade48` | node free | FAITHFUL |
| +0x08 | load `0x823adfc0` (3 textures + 2 shader groups) | sprites | INFERRED (surface textures / shaders) |
| +0x0c | unload `0x823ae0e8` | node free | FAITHFUL |
| +0x10 | per-frame `0x823ae168`: local player's reflection into both mirrors + action boxes (prompt 0x106) | prompt "Enter mirror" (RT) | INFERRED (reflection NOT BUILT) |
| +0x1c | update `0x823ae6c0` (states 2..6, walk, hand-off `0x82596ee8`, SE 0x209 at the target) | `_physics_process` | INFERRED (hand-off effect, SE not hooked) |
| +0x24 | draw `0x823aebf8` (surfaces, reflections; layer 2 per STAGES.md, INFERRED by address) | sprites | INFERRED |
| +0x40 | message `0x823af7d0` (0x209 from the player's RT) | `try_warp` | FAITHFUL |
| +0x48 | init `0x823adf68` | `add_to` | FAITHFUL |
| +0x74 | stub (no online slot: each player warps on its own console) | - | FAITHFUL |
- Not breakable, no collision, no damage; nothing saved.

### Open (roadmap M4/09)
- (Read 2026-11-15, RE pass 1 below; what stays open is listed there.)

### Godot fix list (Sonnet)
1. (Superseded 2026-11-15 by the RE pass 1 fix list below: the SE plays at the player's point before the move, not at the target.)

## RE pass 1 (Opus, 2026-11-15)
CONFIRMED from `re/xe_decompiled.c` and the listing (exe 0.0.2.4) unless tagged; corrects the 2026-11-14 audit where they differ.

- **Init `0x823adf68`**: type `+0xec` = p2 < 3 ? p2 : 0; mirror 0 point (x, y) `+0xf4 / +0xf8`, mirror 1 point (p0, p1) `+0x124 / +0x128`; type 1 only: weight `+0x120` (mirror 0) = 0, `+0x150` (mirror 1) = 1.
- **Load `0x823adfc0`**: shaders `dchd_default` (`+0x1c0`) and **`dchd_mask`** (`+0x1c4`); **all three** textures (`+0x154 / +0x164 / +0x174`) are loaded for every mirror: they are three stacked layers of one mirror, **not one texture per type**. **File order (corrected 2026-11-16, Opus batch 5: the pointer table `0x821d5470` holds `wmirror00_00`, `_01`, `_02` in that order; the 2026-11-15 reading took the order of the strings in memory, which is reversed): slot 1 `+0x154` = `_00` (golden frame, 102 x 87), slot 2 `+0x164` = `_01` (glass sheen, 102 x 87), slot 3 `+0x174` = `_02` (white 104 x 88 silhouette = the mask texture)**; see "Draw passes and sheen" below for which pass uses which slot (the visible pass order mask < sheen < frame was right). The mirror rects are built from texture 00's size around each point (`0x823af7f0`, a constant 8 involved; VMX, exact rect Open).
- **Reflection setup** (`0x823ae168`, once the local player exists): per mirror two sprite objects: one on the local player's own sprite resource (`0x824481b0`) and one on `update:data/opd/player/skl_pl/p_skl_pl.opd` (the skeleton form). Every frame: the local player's body point (`0x82448730`) -> `+0x184`, position (`+0x40`) -> `+0x18c`, form flag (DLL vt+0xa8: skeleton) -> `+0xf0` (picks the sprite), palette word (`+0x60`) -> `+0x1a2`, current frame id (`0x823d2df8` from the anim clock `+0x64`) -> `+0x19c`, flip (`0x82449f80`) -> `+0x1a0` = 2 when flipped, valid flag `+0x195`.
- **Action boxes** (state 2): the first mirror whose rect holds the local player (`0x82372980`) -> `+0x1a4`, and message **0x10c** (not 0x106) to that player (the RT prompt "Enter mirror", already built). The player's RT sends 0x209 -> `+0x1a8`.
- **Which mirror shows the reflection** (`0x823afaa0`, every frame): the player's current frame rect (frame size `0x823d7260`, centred on the body point) is tested against each mirror rect; when it overlaps mirror i: `+0x198` = the other mirror (i ^ 1), mirror i draws the reflection at (player x + 4, player y - 4) and the other mirror at the same offset from its own point (you see yourself in both). Weights per type: **type 0**: the mirror you stand at 1, the other 0; **type 2**: the other mirror 1, yours 0; **type 1**: left as set (0 / 1, then the warp cross-fade). No overlap: `+0x198` = -1 (no reflection).
- **Warp** (update `0x823ae6c0` + player control `0x823ae418`): 0 load (3 textures) -> 1: parts layer 2 depth `[0x82923994]`, Init -> 2. **2 -> 3** on `+0x1a8` with a chosen mirror: `+0x1ac` = mirror, control `+0x1b4` = 1. Control 1: `0x82449450(player, 1, 1, 0)` (take control; refused -> control 4 = back to state 2); the player becomes **possessed** (`+0x93c` = `+0x93d` = 1) with **scripted input** `+0x940 / +0x944` = `+0x1b8 / +0x1bc`, control 2. **4**: the scripted input walks the player (1 = right, 2 = left, by the sign of mirror x - player x) **with its own walk** until |dx| <= 2 or 3 s, then input `+0x1bc` = 0x10, state 5. **5**: when |mirror y - player y| <= 5 or after 1 s: unless the camera global `[0x8291d9cc]+0x10` is set: `+0x1b0` = 1, `[0x8291d9cc]+4` = 1 and the **camera glide `0x82596ee8(0.5 s, the other mirror's point)`**; **SE 0x209 at the player's body point (before the move)**; control 3 = release and **move the player** by (other mirror point - player position) through a player event (`0x82461f50` / `0x824626f0`); state 6; type 1: weights 1 / 0. **6**: 1.0 s (`0x828f7fe8`); type 1 cross-fades the weights (`+0x120` = 1 - f, `+0x150` = f); at the end `[0x8291d9cc]+4` = 2 (camera hand-off done), state 2.
- **Per-frame sheen offset**: per mirror `+0x10c / +0x13c` (corrected 2026-11-16 from `+0x110 / +0x140`: the loop `0x823aeb90..` starts at `+0xdc` and stores at +0x30 per mirror) = clamp((mirror x (int `+0xf4` / `+0x124`) - camera x) x 0.05, -50, 50) (`0x82596e30` -> `0x82597f88` = the camera view point at the current zoom): a parallax shift used by pass 1 (below).
- **Draw `0x823aebf8`** (per mirror, all **layer 2**): pass 1 (the stage background through the `_02` mask, batch 5) with shader `dchd_mask`, blend `[0x82931b4c]`, depth `[0x82923990]` = base + 65.536; inside it the reflection sprite (the player or skeleton frame `+0x19c`, palette `+0x1a2`, flip `+0x1a0`, blend mode 6, alpha byte = weight x 255, depth `[0x82923994]` = base + 1.3 x 65.536) clipped by the mask; pass 2 `_01`, `dchd_default`, blend `[0x82931b60]`, depth base + 1.6 x 65.536; pass 3 `_00`, `dchd_default`, blend `[0x82931b4c]`, depth base + 1.9 x 65.536 (base = `[0x82923940]` = **20458.752** by the batch 1 depth emulation, read 2026-11-16: pass 1 `[0x82923990]` = 20524.287, reflection `[0x82923994]` = 20543.949, pass 2 `[0x82923998]` = 20563.609, pass 3 `[0x8292399c]` = 20583.270; all layer 2, so in front of players (15000 + slot) and enemies (10000)). Vertex / UV math of the three quads (incl. the sheen offset) is VMX (Open).
- Not breakable, no collider; no online slot (each console warps its own local player); nothing saved.

### Open (roadmap M4/09)
- The mirror rect and the quad's y extent: read 2026-11-16 ("Mirror rect" below); blend states: read (batch 3). Read 2026-11-16 (batch 5): pass 1 UVs + the sheen parallax ("Draw passes and sheen"). Still open: the quad's x lanes (lost splats), the sampler bits written on texture 02 (`0x823af7f0`: two 3-bit fields of word `+0x1c` set to 2, meaning not traced), what `0x82596ee8` does to the camera (path / easing) beyond "glide to the point in 0.5 s".

### Mirror rect (Opus batch 4, 2026-11-16; `0x823af7f0` decompile, draw `0x823aebf8` vertex writes; CONFIRMED)
- `0x823af7f0` (after load) builds each mirror's rect from texture 00's size (w, h) (`+0x154`, `0x82476250`): **x from x - (w >> 1) to x + (w >> 1), y from y - h - 8 to y - 8** (`0x821c0328` = 8; mirror 0 at `+0xf4 / +0xf8` -> rect `+0xfc..+0x108`, mirror 1 at `+0x124 / +0x128` -> `+0x12c..+0x138`). This rect is what the action box (`0x82372980`, prompt 0x10c) and the reflection overlap test (`0x823afaa0`) use.
- The draw quad uses the same 8 px lift: its vertex y values (part space, y-up from the mirror point) are h + 8 (top pair) and 8 (bottom pair) (`0x823aebf8`, `p[1] / [0xb]` = h + 8, `[0x15] / [0x1f]` = 8): **the mirror pictures are drawn with their bottom edge 8 px above the set.dat point**. Godot draws and tests them at y - h .. y (8 px too low): fix 7.

### Draw passes and sheen (Opus batch 5, 2026-11-16; `0x823aebf8` decompile + listing, CONFIRMED unless tagged)
- **Pass 1 (`dchd_mask`, `+0x1c4`, normal alpha `[0x82931b4c]`, depth `[0x82923990]`)**: base texture (item `+0xd0`) = **the stage's background picture** (load slot 5 of `[0x8291d9c8]+0x38` = `data/arc/<stage>_bg.arc`, loaded-mask bit 5, the same picture the BG layer draws; `0x825b7bf8`), mask texture (item `+0xe4`) = slot 3 **`_02`** (the white silhouette). Quad = **slot 1's size (`_00`, 102 x 87)**, y from 8 to h + 8 above the point (batch 4); x lanes are stack splats lost in the decompile (INFERRED +-w / 2 like the rect). **Colour UV** per vertex = the mirror rect in background pixels: **u = (rect x1 `+0xfc` - sheen offset `+0x10c`) / bg width .. (that + 102) / bg width, v = rect y1 `+0x100` / bg height .. (y1 + 87) / bg height** (vertex order: top-left, top-right, bottom-right, bottom-left); **mask UV** (vertex words 4 / 5) = (0, 0), (1, 0), (1, 1), (0, 1): the 104 x 88 silhouette stretched over the quad. So **the glass shows the stage background behind the mirror, shifted horizontally by -clamp((mirror x - camera x) x 0.05, -50, 50) px, cut to the silhouette**: a parallax "reflection" of the backdrop. This is the sheen parallax of the Open list.
- **Reflection** (the player / skeleton frame): its second texture (sprite item `+0xf8`) = slot 3 `_02` with mask UVs relative to the mirror rect (`+0x74..+0x7c`): clipped by the silhouette (as built).
- **Pass 2** (`dchd_default`, `+0x1c0`, **additive** `[0x82931b60]`): texture = slot 2 **`_01`** (sheen). **Pass 3** (`dchd_default`, normal alpha): texture = slot 1 **`_00`** (golden frame). Godot's visible order (mask < reflection < `_01` < `_00`) matches; only pass 1's background picture is missing (Godot draws the silhouette as a pure clip mask).

**Godot fix 8 (BUILT 2026-11-16, warp_mirror_test; Sonnet; `gimmick_warp_mirror.gd`; bg picture found as the host's STAGE_BG sprite; view x = camera centre)**: inside the `_02` mask node, below the reflection, draw the stage background picture (the `_bg` texture the stage's BG layer uses) with region (rect x1 - off, rect y1, 102, 87) in background pixels, stretched to the 102 x 87 quad at the mirror rect, normal alpha, off = clamp((mirror x - camera view x) x 0.05, -50, 50) recomputed every frame; mask = the `_02` silhouette stretched over the quad (not centred 104 x 88). Fix the header comment's slot order (pointer table `_00`, `_01`, `_02`).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_warp_mirror.gd`) - replaces the old single item — DONE 2026-11-15 (1-5); open: sheen offset, quad math, depth base, camera glide mode / easing
1. Draw all three textures per mirror (00 bottom, 01, 02 on top) in layer 2 (`DrawOrder.layer_depth(2, ...)`, order 00 < reflection < 01 < 02), not `wmirror00_<type>`.
2. Reflection: the local player's current frame (skeleton sprite in skeleton form), flip and palette, at (player + (4, -4)) in the mirror it overlaps and at the same offset in the paired mirror, alpha = the mirror weight (type 0: own mirror only, 2: paired only, 1: weights 0 / 1 with the 1 s cross-fade), clipped to the mirror rect (stand-in for `dchd_mask`).
3. Warp walk by scripted input (possessed, the player's own walk and anims) instead of moving `fx`; give up after 3 s; the move happens when |dy| <= 5 or after 1 s.
4. On the move: SE 0x209 at the player's body point before the move; camera glide 0.5 s to the other mirror (PlayerCamera), hand-off flag on until the end of the 1 s state 6.
5. Tests + render: type weights, reflection placement, scripted walk timeout, SE position, render both mirrors with a reflection.

### Blend states resolved (Opus batch 3, 2026-11-16; EFFECTS.md "Blend modes", CONFIRMED) - fix 6 BUILT 2026-11-16 (warp_mirror_test)
`[0x82931b4c]` = **normal alpha**, `[0x82931b60]` = **additive** (EFFECTS.md "Sprite blend mode"), so: **pass 1 (mask texture 00, shader dchd_mask) normal alpha; pass 2 (texture 01) ADDITIVE; pass 3 (texture 02) normal alpha**; every pass packet sets `+0x198 |= 4 | 0x1c0` (blend on, alpha test / Z test / Z write off) and layer 2 (`0x82472dc8(packet, 2, 1)`); quad corners carry vertex colour 0xffffffff; the UV of a pass = (screen offset of the mirror rect - the draw rect origin) / texture size, i.e. the texture is mapped 1:1 in screen pixels (u = x / tex w, v = y / tex h, `tex` = the size words `+8 / +0xa` of the texture), not stretched. The mirror rect itself (`0x823af7f0`) and the perspective factors of `0x823aebf8` stay VMX-unread. **Sonnet fix 6** (`gimmick_warp_mirror.gd`): pass 2 must use the additive material (`OpdLoader.blend_material(BLEND_ADD)` / `CanvasItemMaterial.BLEND_MODE_ADD`), passes 1 and 3 normal alpha; textures 1:1 in pixels.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (pair positions, type: built)
- [x] 3. State machine (read 2026-11-15; built: possession + scripted walk, camera glide, fix 3, 4)
- [x] 4. Collision (none)
- [x] 5. Interaction (action box -> 0x106 prompt "Enter mirror" -> RT 0x209: built)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (fix 8 built 2026-11-16) (read 2026-11-15; reflection + type weights + type-1 cross-fade built, fix 2; the sheen parallax `+0x10c / +0x13c` READ 2026-11-16 (batch 5: pass 1 shows the stage background shifted by it), build = fix 8)
- [~] 8. Draw (quad x lanes INFERRED = README M8 "Gimmick INFERRED sweep") (read 2026-11-15; three passes + clipped reflection built, fix 1, 2, 6 (blend states: pass 2 additive, 1:1 pixel UV), depth base 20458.752 built; mirror rect + quad y read 2026-11-16 (8 px lift, fix 7 built); batch 5 read pass 1's textures + UVs (stage background through the `_02` mask, fix 8) and corrected the slot order; missing: the quad x lanes (lost stack splats, INFERRED +-w/2); the skeleton form uses the player's own sprite)
- [x] 9. Sounds (read 2026-11-15; built: SE 0x209 at the body point before the move, fix 4)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS lines; open items in roadmap)
- [x] 12. Render + test (fix 5; `tests/gimmicks/warp_mirror_test.gd`, `tests/tools/warp_mirror_render.gd`)

### Godot fix list 3 (Sonnet, Opus batch 4 2026-11-16)
7. Mirror rect + draw: lift by 8 px: `box(i)` = Rect2(mirror - Vector2(floor(W / 2), H + 8), Vector2(2 floor(W / 2), H)) and the three sprites at `pos - Vector2(W * 0.5, H + 8)` (`0x823af7f0`, `0x821c0328` = 8; the quad's y values in `0x823aebf8`); the reflection clip follows the box. Test: a player standing on the mirror's floor point is inside the box only if its rect reaches y - 8; the sprite bottom is at y - 8.
