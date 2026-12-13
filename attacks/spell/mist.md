# Mist form (Alucard RB, states 0x25 / 0x26)

Kind: spell. Used by: [Alucard](../../characters/alucard.md).
Migrated 2026-11-01 from `docs/CHARACTERS.md` "Alucard weapon rows" / "Alucard spells" / code notes: facts copied verbatim, tags kept.

## Section copy (verbatim)
### AlucardMist (`characters/alucard/attacks/alucard_mist.gd`)
Alucard's Mist form on RB (personal skill, V 2026-10-25: fixed on RB). dllAlucard (title update), CHARACTER_PHYSICS.md "Alucard" (CONFIRMED code):
- Request 0x8301d5a8, tried by the idle / walk / crouch / jump / fall / landing updates: local player, not busy (vt+0xa8, vt+0x9c), obj+0x2b4 == 0,
  room to stand (obj+0x254), vt+0x238 (re-use timer obj+0x304 == 0), MP >= obj+0x2fc, RB pressed (input word +4 bit 8) -> ChangeState(0x25) and the
  MP is paid once (vt+0x94(-cost)). Cost obj+0x2fc = **15** (CONFIRMED by the code 2026-11-22, corrects the 2026-10-25 "0"): the writer is vt+0x22c (0x830174e8); the DLL init calls it with
  (0xf, 0, 0, 0) (0x83011118, cost 0), but the host player init 0x82445d78 runs after the factory for every player, reads (kind, id) back via vt+0x230 and overwrites the cost with
  0x823ca298(0xf, 0) = personalskillset row 0 o08 = 15 (host path: heal.md / bound-spells.md "Host caller of vt+0x22c"). The per-frame writer 0x824501d0 (RB guardian souls, kind 6) runs only for DLLs with
  ability bit 0x80 (0x8244fff8, vt+0x424), which Alucard lacks (obj+0x210 = 0x123), so nothing later rewrites it. Mist costs 15 MP at the press.
- 0x25 Enter 0x83013160: anim 0x102 (OPD 78 `fog`), v and a zeroed (no gravity), vt+0x218(1) = obj+0x2b8 (CONFIRMED: the player damage handler 0x8244bf10
  refuses all damage while vt+0x3f0 returns it; the 0x26 Enter sets it again, the 0x26 end clears it), SE 7 SE_PL_CHANGE (0x8301dac8(7)),
  obj+0x4c |= 2 every frame. Update 0x830132a8: phase 0 = transform-in, 0.3 s (progress t * 3.333); phase 1 (timer
  restarted) moves while the timer is below 0.1 s: per axis v = +-0.2 * walk (P+0x13c) from the d-pad (stick: stick * 0.2 * walk, the larger kept),
  |v| below 0.6 * walk snaps to 0 first, drag = walk against motion; facing follows vx. Phase 1 ends at 0.1 s or on a new RB press -> 0x26.
- 0x26 Enter 0x83013538 / Update 0x83013620: transform-out 0.3 s (anim 0x102), then anim 0x22, the air jump counts as used (obj+0x256),
  vt+0x218(0), vt+0x234(0.2) = re-use timer obj+0x304 (CONFIRMED: the DLL update 0x8301624c counts it down by dt, vt+0x238 is true at 0) and
  ChangeState(0xf) fall. So one RB press is a short dodge: 0.3 + 0.1 + 0.3 s, then 0.2 s before the next one.
- Motion trail of the effect update 0x82468008 (not built, CONFIRMED why): it bends the mesh only when the body moved more than 8 px in one frame
  (strong branch above 32 px: 0x821bf808 / 0x821c0328), else it adds the move x dt to a lag and decays the offsets x 0.95; the float moves 0.3 px a frame.
Draw (CHARACTER_PHYSICS.md "Mist draw"): both Enters queue effect 3 with a pointer to the progress (0x8301cb90 -> obj+0x180 list, read by
the host through DLL vt+0x3f4/0x3f8 and 0x82464870). Host effect type 3 (vtable 0x821e9548, Start 0x82469260, update 0x82468008,
draw 0x82468c80) hides the body sprite (player+0x72 = 1) and draws the `fog` frame as a 17x17-vertex mesh (16x16 quads of 8 px):
the mesh grows out of the centre with the progress, every vertex wobbles on a random circle and flickers in alpha, and the
columns/rows breathe. Fx below rebuilds that; colour/blend in alucard_mist.gdshader.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: request `0x8301d5a8`, 0x25 Enter `0x83013160` / Update `0x830132a8`, 0x26 Enter `0x83013538` / Update `0x83013620`, host effect type 3 (`0x821e9548`, start `0x82469260`, update `0x82468008`, draw `0x82468c80`); built (`AlucardMist`).
- [x] 2. Costs and gates: RB, cost 15 (obj+0x2fc, host init 0x82445d78; corrected 2026-11-22), not busy, room to stand, re-use timer 0.2 s.
- [x] 3. Cast state: 0x25 0.3 s in + 0.1 s float (0.2 x walk, 8-way) -> 0x26 0.3 s out -> fall, air jump spent.
- [x] 4. Spawn: no object (host effect 3 on the body).
- [x] 5. Object state machine: as the cast state; the motion trail of 0x82468008 is unused at these speeds (CONFIRMED why).
- [x] 6. Boxes: no damage taken while vt+0x218 is set; no attack box.
- [x] 7. Damage: none.
- [~] 8. Effects and draw: fog mesh built. **Blend read 2026-11-20 (CONFIRMED)**: the draw `0x82468c80` sets the body sprite's blend byte `+0x8c` = **1 = additive** before `0x823d4ef8` cuts the `fog` frame into the mesh. **Palette row READ 2026-11-22 (pass 3, CONFIRMED): row 11, not 24.** The body setup `0x824476b8` still calls `0x82449c30` every frame in Mist, which writes sprite `+0x54` = 0 (dllAlucard vt+0x3a0(0x102) is false), so the sprite row (byte `+0x55`, read by `0x823d7170` in the draw setup `0x823d1938`) is 0. The row comes from the frame itself: the cutter `0x823d4ef8(sprite, anim 0x102, x, y, 16, 16, mesh, 0, play mode 1, colour -1)` -> `0x823d46c8` builds the mesh UVs over a texture that `0x823d42b0` composites from the frame's parts, every pixel written as **part byte `+0xe` x 16 + the sheet pixel** (`0x823cbf98`: 4-bit sheets give the nibble only; the sheet's tile pointers start past the 0x200-byte table A, `0x823cbe18`, so table A is not read here). The `fog` frame (282) has one part (sheet 60 `T_ARU_3C`, 128 x 128) whose byte `+0xe` = **11**; its table A cells are 0 (that is why the baked frame showed entries < 16). Entry = 11 x 16 + v, sprite row 0 on top: **C_X2BASE.COL row 11** = grey ramp (5-bit 2, 4 .. 30 = 16 .. 247 in 8 bit, step 2; entry 0 = (0, 16, 0) key; alpha bytes 0). Row 24 (grey 8..181 with alpha byte 15 - v) was a look-alike chosen from the Xenia capture. The mesh vertices carry colour 0xffffffff (the cutter's 10th argument -1) minus the per-vertex flicker of `0x82468c80`. **Shader alpha SETTLED 2026-12-12 (CONFIRMED [PS3] + Xenon `Col::getColor`)**: the OPD palette shader outputs the palette texel's alpha, and the game builds that alpha as `255 - 17 A` from the .col A byte (re/rsx_fragment_programs.md "OPD sprite palette shaders"); row 11 has A = 0 on all 16 entries, so every drawn texel is fully opaque (alpha 1.0 x the vertex colour's flicker alpha) and the shipped "full alpha where v > 0" is faithful (not a placeholder). The old opacity v / 15 from row 24 was exactly this formula (A = 15 - v gives `v / 15`) applied to the wrong row. Build: AL-P3-1.
- [x] 9. Sounds: SE 7 at the start.
- [x] 10. Edge cases: a new RB press ends the float early.
- [x] 11. Docs: FACTS rows.
- [x] 12. Render + test: a render, a test, effects free themselves when the owner is removed. Done 2026-11-19: render `godot/tests/tools/alucard_attacks_render.gd` (kit-built Alucard, both facings, snapshots, leftover nodes after 6 s = 0, PNGs looked at) + `godot/tests/characters/alucard_attacks_free_test.gd` (cast from the kit: ends by itself, and with the player removed mid-flight nothing is left in the world). Mist rendered (fog blob with an orange rim); palette / blend still the open V check of step 8 (existing `alucard_mist_render` for the Xenia comparison).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED / GAP items, each with what we shipped:
    - shader alpha: palette row 11 CONFIRMED; the OPD palette shader outputs the palette alpha `255 - 17 A` (A = the .col byte, 0 on row 11 = opaque): shipped full alpha where v > 0 (AL-P3-1) is faithful, **CONFIRMED [PS3]** 2026-12-12 (was INFERRED)
    - stale opacity v / 15 from row 24's alpha byte: the same formula on the wrong row; superseded by the item above (CONFIRMED [PS3])
    - motion trail 0x82468008: not built, CONFIRMED why (no gap)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11, vtable map + symbol sizes only, no Ghidra; pairing by role and count, bodies not read, so INFERRED): no shot class (no object, as the doc), the twin is two states and one host effect. PS3 `AlucardAction_Fog` (dllalucard; own Initialize 336 B, Update 1060 B, onFinishAnime 4 B stub) and `AlucardAction_FogTerm` (Initialize 188 B, Update 468 B, onFinishAnime stub) = Xenon 0x25 Enter `0x83013160` / Update `0x830132a8` and 0x26 Enter `0x83013538` / Update `0x83013620`: one Initialize + one Update per state, no anim-finish logic, as the doc's time-driven phases (0.3 s in + 0.1 s float, 0.3 s out + fall); the rest is base `PlayerAction` (IsEnableAttack / CancelAttack). Host effect `PLAYER::EFFECT::MorphFog` (own: Initialize 4 B, Update 8516 B, Draw 1720 B, Terminate 140 B, Active(bool) 1188 B, IsActive, GetType) = host effect type 3 (`0x821e9548`: Start `0x82469260` ~ Active(true), update `0x82468008` ~ Update, draw `0x82468c80` ~ Draw): three working routines each side (sizes differ by compiler / inlined mesh loops); Terminate / IsActive / GetType are host plumbing. Nothing on the PS3 side without a Godot counterpart. Verdict CLEAN.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `AlucardAction_Fog` / `AlucardAction_FogTerm` (the 0x25 / 0x26 states) and `PLAYER::EFFECT::MorphFog` (host effect type 3; `Active(bool)` = the on / off the DLL queues). Shader: the open item (how the OPD palette shader uses the .col alpha byte) was settled by the direct read of the `dchd_opd_*` fragment programs with `tools/rsx_fp_dis.py` (2026-12-12, docs/re/rsx_fragment_programs.md); which program `MorphFog::Draw` binds was not looked up here.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none settled. The shader-alpha item (full alpha where v > 0, AL-P3-1) and the stale opacity v / 15 are settled by the direct `dchd_opd_*` read (2026-12-12, re/rsx_fragment_programs.md; Xenon `0x823d1938` + `0x823cbc30` agree) -> CONFIRMED [PS3], no Godot change for Mist; the motion trail is already CONFIRMED (no gap).

## Also from `docs/roadmap/M2/06-Alucard.md` checklist: Alucard (migrated 2026-11-01, verbatim)
## Facts (verbatim)
- [x] Mist form: RB, cost 15 (paid once; corrected 2026-11-22), 0.3 s in + 0.1 s float (0.2 x walk, 8-way) + 0.3 s out, fall with the air jump spent
- [x] Mist (2026-10-25): cost obj+0x2fc = 15 (corrected 2026-11-22: host init 0x82445d78 overrides the DLL's 0), vt+0x218 = no damage (damage handler 0x8244bf10), vt+0x234(0.2) = re-use timer; motion trail of 0x82468008 not needed (bends only above 8 px per frame, float moves 0.3); built, test `alucard_weapon_rows_test`
- [x] Mist draw: palette row 11 CONFIRMED 2026-11-22 (part byte +0xe of frame 282); built 2026-11-22 (AL-P3-1, `alucard_fix_p3_test`: shader row 11, full alpha where v > 0, `alucard_mist.gdshader`), additive CONFIRMED 2026-11-20; .col alpha byte use settled 2026-12-12 (palette alpha = 255 - 17 A, row 11 opaque: CONFIRMED [PS3])

