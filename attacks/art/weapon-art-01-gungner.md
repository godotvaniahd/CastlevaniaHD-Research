# Weapon art row 1: Gungner spear thrust and beam

Kind: art (weapon art). Used by: [Soma](../../characters/soma.md) with Gungner (weaponset 124). Shared rules: [README.md](README.md). RE 2026-11-18 (Opus). CONFIRMED unless tagged.

## Routines table
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| Soma 0x25 Enter (row 1) | `0x830a33f0` | anim **0x8b** (OPD 51, 48 t), rooted, no weapon hit object; push (1, 9, 0, 1) at the Enter | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| ctor | `0x82561ba8` (408 B) | base(category 4, row 1); f; position = cast point; offset to the owner point (`0x824486b8`) kept: follows the owner | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x08 load | `0x82561eb0` | anim part 0 = `wp/p_wp68.opd` **anim 1** (the thrusting spear), anim parts 1 and 2 = `common/p_com00.opd` **anim 0xf** (beam-end sparks); **plus a static-frame part of p_wp68 (frame 0 at load, `0x82483918(p_wp68, 0)`, frame list `+0xc8`) = the beam texture** (pass 8 2026-11-23; the anim parts are list `+0xd8`); t = 0 | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x60 start | `0x82561f68` | part 0 layer 5 visible; parts 1 / 2 layer 5 hidden, part 1 flip 2 (part 2 not; neither follows the facing), both rotation -f x pi/2 (counter-clockwise angle: Godot +f x pi/2), anim 0xf looping, part 1 started at a random clock frand(0, 1) s; both shown at the beam end (built 2026-12-25, before one spark, wrong turn, not additive) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x68 update | `0x825621e8` | t < **0.2**: nothing; 0.2..0.29: **SE 0x1e** (`SE_PL_ATK_SPEAR`) once; **0.29..0.6**: **SE 0xcf** (`SE_EN_SKEL_BEAMER_BEAM`) once, then every update: beam origin O = (x, y **- 31**); wall probe `0x825626d0` every **8 px** forward (up to 1250 steps; tile flags & 0xc4 or not & 0x20 = blocking, slope tiles through `0x823c2d80` / `0x823c2720`) -> end point, none -> 10000 px; region probe `0x82562908` along the line for the first region with flag **8** (enemy body; flag 10 in Survival, play mode `+0xfb8` == 2) -> end point there; length L = max(0, \|end - x\| - **68** + 2), kept as the **smaller of the last two updates' values** (two slots written alternately); the two spark parts move to (x + (L + 68) f, y - 31) and show. t >= 0.6: removed | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x78 boxes | `0x825633a0` | t < 0.29: every box of part 0's current frame (p_wp68 anim 1), mirrored for f < 0. t >= 0.29 with the beam on: one box x from x + 68 f - **20** f to x + 68 f + (L + **4**) f, y - 31 +- **10** | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |
| +0x24 draw | `0x82562e78` | spear clipped at 68 px, then the beam: a 20 px fade quad + 94 px tiles + a remainder, all cut from the spear's current frame (section "Beam draw", pass 8) | BUILT (see the BUILT / DONE note in this doc; table status was stale) | - |

So the spear thrusts for 0.29 s (its own frame boxes), then a horizontal beam fires 31 px above the feet and runs forward until the first wall or enemy body, for 0.31 s; it does not pierce (stops at the first enemy).

## Player attack checklist
- [x] 1. Routines table: above.
- [x] 2. Costs and gates: Gungner in the pressed hand (o2a 2), Soma gate; **25 MP**.
- [x] 3. Cast state: Soma 0x25, anim 0x8b (48 t), rooted, anim end -> idle.
- [x] 4. Spawn: one object at the Enter on the owner's body point, follows the owner.
- [x] 5. Object state machine: thrust 0..0.29 s, beam 0.29..0.6 s, length re-measured every update.
- [x] 6. Boxes: frame boxes, then the beam box (20 tall, from 48 px ahead to the end + 4); flags 0x80000002 | o0c 32 (bit 5 -> 0x400) | 0x20000 (o08 -250); knock 250; re-hit o26 4 f (0.067 s: multi-hit through the beam).
- [x] 7. Damage: weapon power x **60 %** per hit.
- [x] 8. Effects and draw: p_wp68 anim 1; tiled beam (94 px tiles) + p_com00 anim 0xf sparks at the end, mirrored.
- [x] 9. Sounds: SE 0x1e at 0.2 s, SE 0xcf at 0.29 s.
- [x] 10. Edge cases: follows the owner; a wall right ahead gives L = 0 (no beam box beyond 48..72 px).
- [x] 11. Docs: FACTS row 2026-11-18.
- [x] 12. Test + render (Sonnet 2026-11-20): `weapon_arts_soma_test.gd` green; render `godot/tests/tools/weapon_arts_render.gd -- <prefix> Soma` (both facings, 0.05 / 0.25 / 0.5 / 0.8 s, leftover nodes after 5 s = 0, looked at: matches the doc, no new draw gap beyond step 8); free test `weapon_arts_soma_free_test.gd` (the art object frees itself with its owner gone, and the whole art through a real Soma removed 0.25 s in leaves nothing scripted 6 s later, both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc (the beam-texture source was read in pass 8, 2026-11-23).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SomaAction_WeaponSkill` (Soma; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object = `Shot_WpGungnir` (EBOOT: `Create`, `Initialize`, `PostInitLoading`, `UpdateParallel`, `SetAttackCollision`, `Draw`, plus `SearchEnemy(float, unsigned int, Point2 const&, Point2&)` and `SearchWall(float, Point2 const&, Point2&)`). Those two = our wall probe `0x825626d0` and the first-enemy probe along the beam, and `Draw` = the spear + beam draw `0x82562e78`; our object (`0x82561ba8`, base category 4 row 1) agrees structurally with that twin by name (Xenon routine and PS3 name agree: the beam probes exist in both). INFERRED-by-name mapping only (no PS3 body read); values stay Xenon-CONFIRMED.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Object-class name `Shot_WpGungnir` (and its `SearchEnemy` / `SearchWall` method names) for the Xenon objects `0x82561ba8` ... `0x82562e78`; cast-object cross-ref: none.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list
1. **WA-01** `GungnerArt`: as above; wall probe = `StageHit` solid tiles every 8 px along y - 31; enemy probe = first enemy hurt box crossing the line (Survival: also players); min-of-two-frames length; beam drawn from the beam texture of p_com00 / the art's own sheet (render to check which frames: the draw slot uses the object's mesh, texture source not decoded - name it in the render notes).

**BUILT 2026-11-18 (Sonnet, WA-01):** GungnerArt (`gungner_art.gd`): thrust frame boxes, beam box with wall probe (StageHit.solid every 8 px) + enemy hurt-box probe, min-of-two length; beam look = the exe draw since SO-P8-4 (clipped spear + additive fade / 94 px tiles from the spear frame, 2026-11-23); Survival players-as-targets not built.

## Beam draw (read 2026-11-23, Opus souls pass 8; CONFIRMED from the decompile of `0x82562e78` + PE constants)
The draw edits the four vertices (0x28 B each: x at +0, u at +0x20, the RGBA word at +0x1c with the alpha byte at +0x1f; v0 / v3 = the left edge, v1 / v2 = the right edge, frame-local x from the part point) that a part's grid draw (part vt+0x14 with 1 x 1 cells) returns, and changes only x, u and two alpha bytes. All x values are local and are multiplied by -1 for f < 0 (mirror). Nothing is drawn by this routine while the removed flag or `+0x194` is set.
- **t < 0.29 s** (`0x821c081c`): the spear anim part is drawn as is (mirrored for f < 0).
- **t >= 0.29 s**: (1) the **spear** (anim part 0) is **clipped at x = 68** (`0x821c0838`): right-edge x = 68 and its u = (68 - x0) / (x1 - x0) (x0 / x1 = the quad's own edges), so the shaft beyond 68 px is cut off; (2) the beam frame part is set to **the spear anim's current frame** (`0x823d4098(sheet, anim frame)` -> frame part vt+4) and drawn several times, each a horizontal slice of that frame picture stretched to a quad (only x and u change; y and v are the frame's own): **fade quad** x 48 .. 68 (`0x821c0324`, `0x821c0838`) with u from frame-x **149** to **169**, alpha byte of the near edge (v0, v3) **0**, of the far edge (v1, v2) **0xbb**; **tiles** i = 0 .. n - 1 with n = int(L / 94) (`0x829019c0` = 94): x 68 + 94 i .. 68 + 94 (i + 1), u from frame-x **75** (`0x821c083c`) to **169**, colours untouched; **remainder** r = L - 94 n: x 68 + 94 n .. 68 + 94 n + r, u from frame-x 75 to 75 + r; then the two spark parts (p_com00 anim 0xf) are drawn at their points. The slice end 169 is the RAM float `0x8292ec7c`, set by the static initialiser `0x8285a340` to 94 + 75. So the beam is the spear frame's own picture between 75 and 169 px ahead of the origin, repeated, with a 20 px fade-in in front of the clipped spear.
- Layer / depth / blend (start `0x82561f68`): the beam frame part is set to layer 5 (vt+0xb0(5)), shown (vt+0x20(1)), depth = the spear's + 0.001 (in front of the spear) and **additive** (vt+0xb8(1), the blend setter); the spear anim part keeps normal blend; the two spark parts are additive too.

**Wall probe corrected 2026-12-25** (`0x825626d0` read again): every 8 px from the origin itself, y = int(y + 0.5); a cell stops the beam when it is not a half cell and has a floor **or** wall bit (so a jump-through floor stops it), or a room object is there; the beam ends at the cell's **face** (`0x823c2720` / `0x823c2468`), not up to 8 px inside. Test `combat/beam_probe_test`.
