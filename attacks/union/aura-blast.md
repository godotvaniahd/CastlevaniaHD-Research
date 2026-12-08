# Aura Blast (unionset row 152)

Kind: union, index 8, ctor `0x82509f30`, vtable `0x821edf60`. Data row id 152, text: "Scatter shockwaves everywhere.". The **fallback** move (Soma+Soma, Maria-row edges, every pair with Simon/Fuma). Exe RE and Godot build 2026-12-07.

**Mapping correction (2026-12-07, CONFIRMED):** this file and holy-cross.md had the two ctors swapped. Factory `0x82488880` (listing: `mtctr r9; cmpwi r9,0; bdzf...; bne 0x82488a54`) sends row 0 to `0x82523f48` and the fall-out row 8 to `0x82509f30`; the ctors agree (`0x82509f30` calls the skill base `0x82534a18` with category 9 row 8, `0x82523f48` with row 0).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated.

- [x] 1. Routines (vt `0x821edf60`): slot2 Load `0x824bc020`, slot5 spawn `0x8250a450`, slot9 Draw `0x824827f0` (base), slot24 Init `0x8250a1a8`, slot26 Update `0x8250a690`, slot30 Region `0x824844b8`. Child "ray" ctor `0x8250a8f0`, vt `0x821edff8`: Load `0x8250aac0`, Draw `0x8250ba58`, Update `0x8250ac98`, Region `0x8250bb38`. Read.
- [ ] 2. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
- [x] 2/3. (COOP.md, built) shared; player held o1a/59.94 = 1.33 s (o1a=80).
- [x] 4. **Spawn (built):** point = the owner's **body centre** (`0x8246fb18` -> `0x82448730`), x **+12** (param 0) or **-12** (joiner, param 1) (`0x821f8a00`). Step n (0..12) when parent clock >= n x **0.0583333 s** (`0x821dff60`), all rays start at that point. Angles, radians y-up: `a = 5π/4 - nπ/16`, and (n < 12 only) `b = -π/4 + nπ/16`: **13 steps, 25 rays**, 11.25° apart, covering all but the 90° cone below.
- [x] 5. **State machine (built):**
  - Parent: parts 0 / 1 turn ±π/16 (`0x82900778`) per update while state < 2; state 1 after step 12; in state 1 alpha = (1.7 - clock) x 255, clamped at 0; clock >= **1.7 s** (`0x821de35c`) and no child alive -> state 2 -> end.
  - Child state 0 (march): 16 px steps on the major axis from the start (x step ±16 and y step -16 tan(a) x sign(cos a), or y step ∓16 when that exceeds 16; vertical when |cos a| <= 1e-5) until a tile (`0x823c31d8`) has `t & 0xc0`, or `t & 2` unless (`t & 8` and not `t & 1`).
  - Snap: vertical ray: end y += ceiling probe `0x823c29c8` (moving up) or floor probe `0x823c2d80` (down). Else x += wall edge `0x823c2468` (moving left) / `0x823c2720` (right), y by the same ratio; if the tile is not a slope and the cells 1 px left and right of the end are both solid or both free (a floor / ceiling, not a wall), redo the snap with the vertical probe. (= `StageHit.edge_l / edge_r / ceil_ofs / floor_ofs`.)
  - End-sprite orientation `+0x1a0`: ceiling π, floor 0, wall ±π/2 (+ moving right); on slopes the surface angle from the tile (`t & 4` sign; π/4, or atan with 2 / 4).
  - Then state 1, SE 0x1cf; the end sprite is hidden when its anim ends; state 3 (removed) once the clock is > **1.2 s** (`0x821c0710`).
- [x] 6. **Boxes (built):** `0x8250bb38`: while the child clock <= **0.2 s** the beam start -> end: a quad 1 px either side (`0x8250b8d8`), or, when min(|dx|,|dy|) <= 4 px, the AABB of the two points grown 1 px. In addition, at any time, the end sprite's frame box (type 3) when the frame has one. Power `+0x110`, flags `+0xb0`, re-hit `+0x114`. The parent sets hit key byte `+0x9f` = **0x20** and passes it to every ray, so all rays share **one re-hit entry per target** (key rule `0x8224e4e8`, as for soul shots; per player's object).
- [x] 7. (built `UnionTable.power`) d = o0e 80 (TU); flags 0x80020002 (o0c = 0); knock |o08| 200; re-hit o18/59.94 = 0.150 s.
- [x] 8. **Draw (built; same effect family as `DraculaRayFan`, enemies/DRA3.md):**
  - Parent: p_com00 anims **0x25 / 0x20 / 0x12** (Load `0x824bc020`), scale 2.0, part 2 alpha 0.7 (vt+0xec), hidden at its anim end.
  - Beam (`0x8250ba58`, while clock <= 1.2 s): two gradient quads start -> end, 1 px to each side, vertex colours RGBA `0xffffff88`, `0xff88ff44`, `0xff00ff44`, `0xffffff88` (`0x82474b98`, mode 3; white to magenta, as Dracula's fan); after 0.2 s each alpha loses alpha x (clock - 0.2).
  - End: p_sp08 anim 3 at the end point, alpha 0.6; rotation tweens from a + π/2 to the surface orientation over the anim; scale 1 + frame/count.
  - 8 sparks: p_sp08 frames 13 / 14 / 15 (random), speed 16..32 along a + π ± π/4 (global `0x8292c558` = π/2, initialiser `0x82844f30`), moving while the end anim plays, velocity x 0.9 per tick (INFERRED here: taken from `DraculaRayFan`; the VMX operand at `0x821f9210` = 0.9 was not decoded).
- [x] 9. **Sounds (CONFIRMED):** parent Init plays SE **0x1ce** at the point; each ray plays SE **0x1cf** at its end point.
- [x] 10. Edge cases: owner gone -> freed (base). Co-op two objects. Not built.
- [x] 11/12. Docs + FACTS; `tests/coop/dual_crush_test.gd` and `tests/tools/dual_crush_render.gd` cover it.

## Godot (M5/14)
- Built: `godot/godot/characters/common/union/union_aura_blast.gd` (rays extend `DraculaRayFan.FanRay`: exe march / snap / surface angle, beam quad + end-sprite box). Lives ~1.9 s by its own clock.
- Gaps: draw depth values not read (parts front, rays effect layer); the march reads tiles only (no moving colliders, like the other `StageHit` probes); spark damping INFERRED; not checked online (what the other console draws).

## Shots (rule 9)
- Breakable: **no** (no hurt box; flags 0x80020002, no bit 3).
