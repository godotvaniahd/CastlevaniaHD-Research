# Slogra (soulset DLC package 3 row 1, local 0x38)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 3 id 1: MP o2a 10, ATK o22 11 .. o24 66, cap o34 9, re-hit o2e 20 f, element o12 4 (bit 2), knock o10 -200. Game text: "Throw spears.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-15**.

## Source: `dllshotPSberrigansoul` (registry (0, 0x38))
Registry `0x82486ab0(0, 0x38)` = `dllshotPSberrigansoul` (base `0x84c00000`, decompile `re/dllshotPSberrigansoul_decompiled.c`, vtable `0x84c01d58`, object 0x334 B; descriptor 0x80000082, 0.0, 1.0), sprite list 0 = `data/shot/UB05/p_ub05.opd` (not the enemy's spear `dllshotPSberriganshot`). Cast object = host shell `0x8248e1c8` with the soul row: flags **0x80020082** (element bit 2 -> 0x80, knock < 0 -> 0x20000), knock 200, power 11 .. 66, re-hit 20 f (no DLL box records). First base-library layout (part list `+0x268`), helpers as in [fish-head.md](fish-head.md).

## The spear (init `0x84c11ab8`, post-init `0x84c11cb8`, update `0x84c11cd8`)
- **Init**: dir = +1 for facing flag 0, else -1 (`+0x324`); part = **p_ub05 anim 0x1d** (vt+0x2d0(0x1d, 0)), part bytes `+0x2a` / `+0x29` = 1, layer 5, depth **5000**, flip = **1 (vertical flip) when dir <= 0**, else 0 (part flip bit 0 = y flip, bit 1 = x mirror: DLC_ENEMIES / DLL_FCnomi "frame draw `0x823d2648`"); position y -= **8** (x += dir x 0); **v = (700 dir, -200)**; vt+0x17c(1) (byte `+0x207` -> shell `+0xc1` = **quad** frame-box mode, DLC_ENEMIES.md "Frame-box mode of a DLL shot"; built SO-G5); **hit on**; orient `0x84c11fa8`. Post-init (vt+0x14): **SE 0x1f** at the spear.
- **Orient** `0x84c11fa8` (init and every flight update): n = normalize(v) (`+0x74/+0x78`); **tile-test offset** `+0x6c/+0x70` = **30 n** (the spear tip: the shell copies DLL `+0x6c` (vt+0xe0) into its own `+0x34/+0x38` in `0x824920e0`, and the shell base update `0x824823a0` tests the tile at position + that offset); rotation = **atan2(-n.y, n.x)** (library atan2 `0x84c18348`, exe angle ccw) into the part and `+0x328`. With the vertical flip for dir <= 0 the left-flying spear stays upright.
- **Update** (skipped while vt+0x1c0 is set): an end request (`+0x32c`) -> timer 0, state 2. Life `+0x320` += dt: past **30 s** in state < 2 and not yet stopped -> stop (v = 0, end request, stopped byte `+0x32d`, hit off).
  - **State 0 (flight)**: vy += **1280 dt**; orient.
  - **State 1 (stuck)**: timer `+0x31c` += dt; at **0.5 s** -> stop (v = 0, end request, hit off). **The hit stays on while stuck.**
  - **State 2 (fade)**: timer; alpha = 255 x (1 - clamp(2 t, 0, 1)); at **0.5 s** colour 0xffffff00, part byte `+0x29` = 0, state 3 -> removed.
- **Hit slots**: tile vt+0x38 = `0x84c11f78`: in state 0 -> **state 1, timer 0, v = 0** (the spear sticks where its tip hit); guard vt+0x40 = `0x84c11f38`: not stopped -> stop (end request, v = 0, hit off); contact vt+0x44 / attack vt+0x48 = stubs: **pierces** enemies.
- **Level 9** (rank > 7): an afterimage trail of anim 0x1d (vt+0x488: life 0.3, scale0 1.0, interval 0.02, colour 0xffffff40, depth part - 0.001, flip as the part; handle `+0x330`), moved every flight update (vt+0x48c with the rotation); vt+0x488 = the FRAME trail (class `0x821e1a5c`, shared trail; DLC_ENEMIES.md "Afterimage trails of a DLL shot", SO-G6).
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x38) -> shell + DLL init `0x84c11ab8`, post-init `0x84c11cb8`, update `0x84c11cd8`, orient `0x84c11fa8`, tile `0x84c11f78`, guard `0x84c11f38` (built 2026-11-21: SO-B2-15, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9 (DLC package 3).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point - (0, 8), v (700 dir, -200).
- [x] 5. Object state machine: gravity 1280, speed limited to 600 px/s by the host shell from the first update on (DLC-CAP, 2026-12-25; launch 728), rotation along v, sticks on a tile for 0.5 s (still hurting), 0.5 s fade; guard stops it; 30 s cap.
- [x] 6. Boxes: p_ub05 anim 0x1d frame boxes (quad mode, vt+0x17c(1) `0x84c11bac`: turned with the part; DLC_ENEMIES.md "Frame-box mode"), flags 0x80020082, knock 200; pierces; tile test at the tip (30 px ahead).
- [x] 7. Damage: soul formula on package 3 row 1 (11 .. 66), re-hit 20 f.
- [x] 8. Effects and draw: rotation atan2(-vy, vx), vertical flip facing left, depth 5000 layer 5, alpha fade.
- [x] 9. Sounds: SE 0x1f at the throw.
- [x] 10. Edge cases: independent of Soma; level 9 adds the afterimage.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-15.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-15): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `slogra`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds only this box's own text); all values Xenon-CONFIRMED
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_PSberrigansoul` (see enemies/DLL_PSberrigan.md b); own methods Initialize (628 B), updateDirection, checkState, UpdateParallel (812 B), broken, updateDeadTimer, OnHitShild, OnHitObject, PostInitLoading, GetOpdPath match the shipped spear (init dir / flip, orient, hit-shield and tile break, dead timer); no box methods, as the doc's 'no DLL box records'; sibling enemy shot `Shot_Dll_PSberriganshot` audited there
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `Shot_Dll_PSberrigansoul` (the soul twin of the enemy spear) and its method names (updateDirection = the orient routine); no data or shader
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; names confirm structure only
