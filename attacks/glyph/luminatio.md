# Luminatio (glyphset DLC row 2, global id 2068)

Kind: glyph (DLC shot DLL). Used by: Shanoa. Data row: `assets/json/glyphset_dlc_named.json` row 2 (local 7, package 7), game text: "Call forth a ball of light.". Opus pass 2026-11-17 (partial); **Opus pass 2 2026-11-18: init, update and the light-disc draw read whole** (`re/dllGlyphLuminatio_decompiled.c`, constants from the DLL image, `.data` values from its static initializers `0x84ea57a0..0x84ea5814`).

## Sources (CONFIRMED 2026-11-17)
- Record `o36` = 1, `o34` = 111 -> `_scratch/rebuild/dlcpk/03/dll/shot/dllshotGlyphLuminatio.dll` (base `0x84e80000`, `.pdata 84e82e00 840`, helpers `84e99dc0 / 84e99e10`), decompiled 2026-11-17 to `re/dllGlyphLuminatio_decompiled.c`.
- Data: MP `o24` 15, ATK `o1c` 9 .. `o1e` 72, re-hit `o28` 20 frames, element `o0c` 64 (bit 6), knock `o08` +100.
- Sprite `data/skill/ram06/p_ram06.opd` (string `0x84e81d4c`): anim 0 `e` (frames 9..12, 3 t each, no box), anim 1 `e` (frames 0..3, 3 t each, OPD box **(-7, -7) 14 x 14** on every frame), anim 3 `ej` (frames 69, 70, 32..40, 2 t each, no box); mesh texture `dchd_notex` (`0x84e81d6c`).

## Routines table
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| vtable | `0x84e81d90` | shell shot layout; **every hit slot `+0x38..0x4c` is the stub `0x84e90010`**: the light ignores tiles, guard regions and contacts (pierces, passes walls) | CONFIRMED | - |
| init `+0x10` | `0x84e91ad8` | f `+0x320` = +1 (facing flag `+0x21c` == 0) else -1; part = anim 0 (vt+0x2cc(0, 0, 0)), shown, flip 2 when f <= 0, layer 5, depth `0x84eb150c`; velocity 0; hit on (vt+0x19c(1)), `+0x1f6` = 1; a **mesh record** in the list `+0xc0` (texture `dchd_notex`, prim index 4 = triangle fan, 18 vertices, **blend 1 = additive**, alpha test on, depth part - 65.536, the part's layer; decoded pass 3) for the light disc; **index 0 (`+0x284` == 0) pushes one more object** (spec type 3, id 7 = Luminatio, index word 1, its position, the parent's power / flags / re-hit, facing, layer 5): **two lights per cast**; position += (32 f, **-8**) (`0x84e81d10`, `0x84e81d48`); start angle `+0x348` = **-pi** for index 0 (`0x84eb1150`), **0** for index 1 | CONFIRMED | - |
| update `+0x24` | `0x84e91dc8` | end flag `+0x324` in states < 5 -> state 5. **State 0**: **SE 7** at its position (vt+0x404), centre `+0x328 / +0x32c` = position, -> 1. **State 1** (grow): disc radius `+0x350` = clamp(5 t, 0, 1) x **32** (t `+0x34c` up to 0.2 s, `0x84e81d14`); at the part's anim end: radius 32, part anim **1** looped (box frames), state 2, **SE 0xac**. **State 2** (spiral out): orbit angle a `+0x344` += **3 pi / 2** rad/s (`0x84eb1514`, static init `0x84ea57d8`); orbit radius R `+0x33c` = clamp(a / pi, 0, 1) x **48** (`0x84e81d08`); a >= pi: R = 48, state 3, **SE 0xac**. **State 3** (orbit): a += 3 pi / 2 per s; a > 2 pi (`0x84eb1158`) -> state 4. **State 4** (fly off): t `+0x31c` += dt; radial speed `+0x340` += **500** dt (`0x84e81d0c`), R += speed x dt; a += (3 pi / 2 - pi t) dt (`0x84eb115c` = -pi: the turn slows); a > **5 pi / 2** (`0x84eb1518`, static init `0x84ea57f8`) -> part anim **3** (burst, once), state 5. **State 5** (burst): the same motion; disc radius = (1 - clamp(3.333 t2, 0, 1)) x 32 over 0.3 s (`0x84e81d18`, `0x84e81d38`); at the anim end: radius 0, state 6. **State 6**: removed (vt+0x158). **Every update**: position = centre + (f R cos(a + a0), R sin(a + a0)) (a0 = the start angle; sin `0x84e98f80`, cos `0x84e99060`), moved by the delta through vt+0xc8 | CONFIRMED | - |
| draw `+0x28` | `0x84e92210` | the light disc: a fan of **16 segments** (step 2 pi x 0.0625) of radius `+0x350` around the part's screen point (screen-space conversion with the camera zoom x 0.5), centre colour **0x888800FF**, rim colour **0x88880000** (RGBA: dim yellow, opaque centre fading to a transparent rim), drawn with the mesh record of the init | CONFIRMED (blend mode of flags 0x12 not decoded) | - |

So a cast makes **two lights** at cast + (32 f, -8): each grows (0.2 s, disc 0 -> 32 px), then the two spiral out from the shared centre on opposite sides (a0 = -pi and 0) to a 48 px radius in 2/3 s, circle once more, then fly off outward with 500 px/s^2 while the turn slows, and burst after a has passed 5 pi / 2 (anim 3 + disc shrink 0.3 s). They hit only while anim 1 shows (states 2..4: frame box 14 x 14), pass through everything, and have no life timer of their own.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (DLL vt+0x44 = the base stub). Godot: CC-SH-3; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (pass 2).
- [x] 2. Costs and gates: MP 15, shared glyph request; DLL id 111.
- [x] 3. Cast state: the base glyph cast state 0x17 unchanged (row 7), no cast voice (pass 3; globus.md "DLL shot shell").
- [x] 4. Spawn: two lights (index 0 pushes index 1), cast + (32 f, -8), start angles -pi / 0.
- [x] 5. Object state machine: grow, spiral, orbit, fly off, burst (above).
- [x] 6. Boxes: anim 1 frames 0..3 OPD box 14 x 14 at the object position (states 2..4: anims 0 / 3 have no box; the disc mesh has none); no tile / guard / contact reaction (stubs: CONFIRMED); shell walk CONFIRMED pass 3 (globus.md "DLL shot shell").
- [x] 7. Damage: data o1c 9 .. o1e 72, re-hit 20 f, element bit 6. **Read 2026-11-20 (Opus)**: the DLL path uses the same category-3 rule: the case-3 factory `0x824893a8` returns 0 for rows >= 4, so `0x82487ef8` falls back to the DLL registry (`0x82486ab0(3, row)`, the DLL's own (3, row) descriptor) and the shell ctor `0x8248e1c8` sets, for a player owner, flags `0x82533088(3, row)`, power `0x82533878(3, row, owner, level byte)` and re-hit `0x82533c60(3, row)`; the glyph lookup `0x8246e440` -> `0x8246d8e8` serves rows past the base table from the DLC range tables (local 5 / 6 / 7 = glyphset_dlc rows 0 / 1 / 2). So damage = o1c + (o1e - o1c) x 0.125 x (level - 1) + the INT term (plain branch, no mastery), as built (`ShanoaGlyphs.glyph_damage`).
- [x] 8. Effects and draw: anims 0 / 1 / 3, light disc mesh (16-segment triangle fan, radius 0 -> 32 -> 0, colours above, **additive**: pass 3, LU-4).
- [x] 9. Sounds: SE 7 (state 0), SE 0xac (states 1 -> 2 and 2 -> 3).
- [x] 10. Edge cases: no owner use after the init; no life cap (it always ends through state 4 -> 5).
- [x] 11. Docs: roadmap M2/22 line.
- [x] 12. Render + test: `shanoa_dlc_glyph_render.gd` (looked at 2026-11-18: yellow disc + sprite, two lights orbiting), tests in `shanoa_fx_test.gd` (LU-1..3, freeing) and `shanoa_test.gd` (cast).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. None open. LU-4 resolved the disc blend as additive and the Godot disc uses additive blending.
  - [x] b. Agrees at the hook level. `Shot_Dll_GlyphLuminatio` (`vtables.tsv` rows 136192–136219) overrides `Initialize`, `PostInitLoading` and `UpdateParallel`, matching setup and the light's lifecycle in `ShanoaLuminatio._ready` and `_physics_process`. `ShanoaDlcShot.make_cast` creates two instances of the same light, matching the documented Xenon init `0x84e91ad8`. The collision callbacks are inherited, consistent with the Xenon stubs and the absence of Godot collision reactions. The custom `Draw` matches the Xenon light-disc draw and Godot `_Disc._draw`.
  - [x] c. The PS3 draw override and `CalcWorldMatrix` overloads (`all_symbols.tsv` rows 118950–118952) name the custom draw path. Lifecycle slots 6/7/11 align with Xenon slots 4/5/9. The custom `Draw` is paired by its role. Xenon `0x84e92210` and the mesh record provide the disc details.
  - [x] d. No inferred item remains open. Xenon pass 3 settles the mesh layout and blend.

## Sonnet fix list (pass 2, 2026-11-18)
1. [x] **LU-1** `ShanoaLuminatio` (new DLC glyph object): two objects per cast sharing the centre cast + (32 f, -8), a0 = -pi / 0; states 0..6 exactly as the update row (SE 7, 0xac, 0xac); position = centre + (f R cos(a + a0), R sin(a + a0)).
2. [x] **LU-2** sprite p_ram06: anim 0 (grow), anim 1 looped (orbit, hit), anim 3 once (burst), flip for f < 0, layer 5; light disc: a 16-segment polygon of radius r with vertex colours centre (0x88, 0x88, 0x00, 255) and rim (0x88, 0x88, 0x00, 0) behind the sprite.
3. [x] **LU-3** hits: box 14 x 14 centred while anim 1 shows, re-hit 20 f, glyph power / flags; no reaction to tiles, guards, enemies or breakable shots (pierces).

4. [x] **LU-4** (pass 3, 2026-11-19; built 2026-11-19: the disc node has an additive `CanvasItemMaterial`, test `shanoa_fx_test` LU-4, render looked at) draw the light disc **additive** (Godot `blend_add`: src a + dst, the exe word 0x00010106), alpha test kept; still a 16-segment fan (centre 0x888800FF, rim 0x88880000).

## Build status (Sonnet 2026-11-18)
Built: `ShanoaLuminatio` (`shanoa_luminatio.gd`, sprites `assets/fx/skill/dlc_ram06`). Hit flags 0x80000802 (o0c 64 = bit 6 -> 0x800), re-hit 20 f, MP 15.
- LU-1 two lights from the cast point + (32 f, -8) with start angles -pi / 0 and the states 0..6 of the update row (grow 0.2 s, spiral out, orbit, fly off, burst); SE 7 at state 0, SE 0xac at states 1 -> 2 and 2 -> 3.
- LU-2 anim 0 grow, anim 1 looped, anim 3 once; the disc is a 16-segment fan (centre 0x888800FF, rim 0x88880000) drawn behind the sprite.
- LU-3 box 14 x 14 only in states 2..4; no reaction to tiles, guards, enemies or breakable shots.
- **Closed (pass 3, 2026-11-19)**: the disc mesh is **additive** (LU-4). The DLL mesh record (0x24 B: name, texture index, prim index, vertex count, depth, blend, alpha-test byte, layer, textured byte) is copied by the host `0x8248e878` into a 0x2c-byte record: `[2]` = 4 -> D3D prim `0x821c980c`[4] = **5 = triangle fan**; `[3]` = **0x12 = 18 vertices** (the centre + 16 rim points + the first rim point again, as the draw writes them: "flags 0x12" was the vertex count); `[5]` = **1 = blend mode 1** -> the shell mesh draw `0x824911c0` sets packet `+0x170` = `0x82931b60` (**additive**, src a + dst) with `+0x198` \|= 4; `[6]` = 1 keeps the alpha test (bit 0x40 not set), `+0x198` \|= 0x180 (no Z test / write); `[8]` = 0: untextured.
