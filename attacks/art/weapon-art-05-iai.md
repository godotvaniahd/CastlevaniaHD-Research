# Weapon art row 5: Kotetsu / Katana iai flash

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) with Kotetsu (weaponset 11) or Katana (12). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 5) | `0x830a33f0` | anim **0x9d** (OPD 62, 30 t), recovery **0xa1** (OPD 65, 59 t) as idle's first anim; mode **1** (katana shown, no damage), phase slot 0; push (5, 9, 0, 0) at the Enter | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| ctor | `0x82569c58` (416 B) | base(category 4, row 5); f; position = owner body-rect middle (`0x82448730`) with the VMX tail adding (-16 f, -24) (`0x821cb36c`, `0x821f8ee0`) and storing the offset to the owner point in `+0x178` (listing `0x82569e80..f5c`, read through `vmx128.mjs`); point ring `+0x188` | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 load | `0x8256a038` | texture `dchd_notex` (untextured, `0x82617220`) -> `+0x190`; arc polygon `0x8256a630`: a centre point and 30 + 1 rim points (angle i x 2 pi / 30, unit (cos(a + pi/2), cos a)); mesh `0x8256a720` (primitive 5, flags 0x10106, depth by object id) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 start | `0x8258b218` (shared) | draw on (`+0xc0` = 1) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x8256a0b0` | position = owner point (`0x82448998`: body-rect x middle, feet y + rect value 4) + offset; phase 0: k = clamp(6.667 t, 0, 1); half-height `+0x194` = **3 cos(pi k)**; width `+0x198` = **112 k**; **t >= 0.15**: width 112, phase 1; phase 1: removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 box | `0x8256a2e0` | one box x [x, x + w f], y [y - h, y + h] (6 px tall), room checked | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x24 draw | `0x8256a4d0` (tail `0x8256a500`, no .pdata entry: read from the `ppcd.py` listing 2026-11-22) | fan mesh: centre vertex **0xddddffff**, 31 rim vertices **0x00009955** (RGBA, low byte alpha), **additive** (mesh `+0x170` = 0x10106), layer **3**; vertex x = (p.x + f) x w / 2, y = p.y x h; translation = int(position) (section "Draw") | READ, BUILT 2026-11-22 | `IaiFlashArt` |

So a flat 6 px slash line grows 112 px ahead in 0.15 s and is gone; the drawn shape is an ellipse fan scaled by width / height.

## Draw (read 2026-11-22, Opus; CONFIRMED from the listing)
`0x8256a4d0` has no .pdata entry (so no decompile); the listing (`tools/ghidra/ppcd.py` from `0x8256a4d0`) reads:
- **Gate**: returns while the point count `+0x18c` is 0 or the removed byte `+0x17` is set; jumps to `0x8256a500(this, mesh +0x180, f1 = half-height +0x194, f2 = width +0x198)`; a mesh whose vertex buffer `+0x1a8` is null sets the removed byte instead.
- **Vertices** (one per node of the point list `+0x184`, stride 0x28 in the packet): x = (p.x + **f**) x w x 0.5 with f = `+0x174` (the facing sign, +1 / -1 from the ctor `0x82569d4c`), y = p.y x h, z 0, w 1; colour word = the node's colour (`+0x10`). With the unit points of `0x8256a630` (centre (0, 0); rim i = (cos(a + pi/2), cos a), a = i x 2 pi / 30, i = 0..29, then (0, 1) again) the fan is an ellipse centred at x = f w / 2, spanning x 0 .. f w and y -h .. +h: it sits exactly on the box. h = 3 cos(pi k) passes 0 at k = 0.5 (t = 0.075 s), so the fan pinches to a line half-way and opens again (y mirrored, same shape).
- **Colours** (`0x8256a630`, words read as constants from `.data`): centre `[0x82901b54]` = **0xddddffff** = RGBA (221, 221, 255, 255), pale blue-white opaque; every rim point `[0x82901b58]` = **0x00009955** = RGBA (0, 0, 153, 85), dark blue at alpha 85. RGBA order with the alpha in the low byte as every mesh colour of the exe (FACTS "p_com00 effect colour word", Blue Knuckles discs 0x555599dd / 0x00009900). So the fan fades from a bright core to a dim blue edge (vertex colours interpolate over the triangle fan).
- **Blend / layer / depth** (`0x8256a720`): mesh `0x82615080(5 = triangle fan, 32 vertices)`, texture `dchd_notex` (`+0x4c`), `+0x170` = **0x10106 = the additive blend word** (EFFECTS.md "Blend": `0x82931b60` = 0x00010106), flags `+0x198` |= 4 | 0x1c0, depth `+0x19c` = object id x 0.001 + `[0x8292f030]`; each draw copies a translation matrix to int(x), int(y) of the object position (`0x82515898`) and queues the mesh on **layer 3** (`0x82472dc8(mesh, 3, 0)`), i.e. behind the layer-5 effects.
- Godot (built 2026-11-22, AT-P1-1): `iai_flash_art.gd` draws the 32-vertex fan with per-vertex colours, additive, z = DrawOrder.EFFECT_ORTHO; position snapped to whole pixels.

## Player attack checklist
- [x] 1. Routines table: above (draw slot read 2026-11-22).
- [x] 2. Costs and gates: Kotetsu / Katana (o2a 6) in the pressed hand, Soma gate (Alucard's gate refuses row 5); **15 MP**.
- [x] 3. Cast state: Soma 0x25, anim 0x9d then recovery 0xa1, katana shown without damage.
- [x] 4. Spawn: one object at the Enter on the owner point, follows the owner.
- [x] 5. Object state machine: 0.15 s growth, then removed.
- [x] 6. Boxes: one 112 x 6 box (growing); flags 0x80000002 | o0c 1 (0x20) | 0x20000 (o08 -200); knock 200; re-hit o26 30 f.
- [x] 7. Damage: weapon power x **160 %**.
- [x] 8. Effects and draw (**built 2026-11-22, AT-P1-1**: fan centre 0xddddffff / rim 0x00009955, additive, layer 3, test + render): the fan mesh is read; the draw `0x8256a4d0` **read 2026-11-22** from the listing (section "Draw": centre 0xddddffff, rim 0x00009955, additive, layer 3); tick once built (AT-P1-1 in M2/22).
- [x] 9. Sounds: none from the object; **the shown katana's weapon SE (rec+0x2e) plays once at the hit-object spawn** (corrected pass 8 2026-11-23, CONFIRMED from `0x82450fa8`: the SE call `vt+0x41c(row)` -> `0x82453918` comes after the mode 1 / mode 2 / normal branches with no mode test; Soma's vt+0x41c is true for every non-cast row, FACTS "Weapon sound rec+0x2e"). The build plays no SE in `CharacterAttack.art_start`: fix SO-P8-5.
- [x] 10. Edge cases: follows the owner for 0.15 s.
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: the only INFERRED (the white-ellipse fan colour in fix WA-05) was replaced by the exe-read colours (centre 0xddddffff, rim 0x00009955, additive) in the 2026-11-22 draw read (AT-P1-1).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SomaAction_WeaponSkill` (Soma; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object = `Shot_WpIssen` (EBOOT: `Create(.., DIR, unsigned int)`, `Initialize`, `PostInitLoading`, `UpdateSerial`, `UpdateParallel`, `SetAttackCollision`, `MakeVertices`, `MakePacket`, `DrawCircle(gs::Packet*, float, float)`, `CalcWorldMatrix`, `Draw`) = our `IaiFlashArt` object `0x82569c58` (arc polygon of 30 + 1 rim points, fan mesh scaled by width / half-height, one thin box, draw `0x8256a4d0`): `MakeVertices` / `DrawCircle` match the arc polygon + fan draw. Name mapping INFERRED-by-name (no PS3 body read); values stay Xenon-CONFIRMED. `Wp_Katana` is the Katana's ordinary swing object, not this art.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Object-class name `Shot_WpIssen` (with `MakeVertices` / `DrawCircle`) for `0x82569c58`; cast-object cross-ref: none. The colours were read from the exe .data, nothing in the demo contradicts them.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list
1. **WA-05** `IaiFlashArt`: box above for 0.15 s on the owner point + (-16 f, -24); draw a white ellipse fan (width w, half-height |h|) until the draw slot is read (mark the colour INFERRED in code); Soma 0x25 row 5 + recovery 0xa1.

**BUILT 2026-11-18 (Sonnet, WA-05):** IaiFlashArt (`iai_flash_art.gd`): growing 6 px line box, white ellipse fan (colour then INFERRED; the draw was read and built 2026-11-22, AT-P1-1, section "Draw"); Soma 0x25 row 5 + recovery 0xa1.
