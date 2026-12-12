# R. Black Knight (soulset DLC package 4 row 0, local 0x3c)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 0: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 4 (bit 2), knock o10 -200. Game text: "Throw spears.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-18**.

## Source: `dllshotSoulFClance` (registry (0, 0x3c))
Registry `0x82486ab0(0, 0x3c)` = `dllshotSoulFClance` (base `0x83d00000`, decompile `re/dllshotSoulFClance_decompiled.c`, vtable `0x83d01d60`; descriptor 0x80000082, 0.0, 1.0), sprite list 0 = `data/enemy/DLL_FCarmor/p_FCarmor.opd` (the DLC Black Knight's sheet). Cast object = host shell `0x8248e1c8` with the soul row: flags **0x80020082** (element bit 2 -> 0x80, knock < 0 -> 0x20000), knock 200, power 8 .. 64, re-hit 20 f (no DLL box records). First base-library layout ([fish-head.md](fish-head.md)); the same skeleton as [slogra.md](slogra.md).

## The lance (init `0x83d11ab8`, post-init `0x83d11bc8`, update `0x83d11be8`)
- **Init**: dir = +1 for facing flag 0, else -1 (`+0x324`); part = **p_FCarmor anim 6** (vt+0x2d0(6, 0)), part bytes `+0x2a` / `+0x29` = 1, **flip 0** (never mirrored: the rotation turns it), layer 5, depth **25000** (`0x83d3150c`, static initialiser chain 5000 + 4 x 5000); y -= **15**; **v = (350 dir, 0)**; vt+0x17c(1); **hit on**; orient. Post-init: **SE 0x1f**.
- **Orient** `0x83d11e00` (init and every flight update): n = normalize(v); tile-test offset `+0x6c/+0x70` = **24 n** (the shell's tile test at the tip, slogra.md "Orient"); rotation = **atan2(-n.y, n.x) - pi/2** (the lance art points up: -pi/2 facing right, +pi/2 facing left).
- **Update** (skipped while vt+0x1c0 is set): an end request -> timer 0, state 2.
  - **State 0 (flight)**: life `+0x320` += dt; past **2 s** -> hit off, **state 2**; orient (no gravity: it flies straight).
  - **State 1 (stuck)**: at **0.5 s** -> stop (v = 0, end request, stopped byte `+0x329`, hit off); **the hit stays on while stuck**.
  - **State 2 (blink out, 0.5 s)**: the part's shown byte `+0x29` toggles **every update**; at 0.5 s hidden, state 3 -> removed.
- **Hit slots**: tile vt+0x38 = `0x83d11dd0` (state 0 -> state 1, timer 0, v = 0: sticks); guard vt+0x40 = `0x83d11d90` (stop once); contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x3c) -> shell + DLL init `0x83d11ab8`, post-init `0x83d11bc8`, update `0x83d11be8`, orient `0x83d11e00`, tile `0x83d11dd0`, guard `0x83d11d90` (built 2026-11-21: SO-B2-18, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9 (DLC package 4).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point - (0, 15), v (350 dir, 0).
- [x] 5. Object state machine: straight 350 px/s for 2 s, sticks 0.5 s on a tile (still hurting), 0.5 s blink every update; guard stops it.
- [x] 6. Boxes: p_FCarmor anim 6 frame boxes rotated by the part (quad mode, vt+0x17c(1) `0x83d11b88`; DLC_ENEMIES.md "Frame-box mode"), flags 0x80020082, knock 200; pierces; tile test 24 px ahead.
- [x] 7. Damage: soul formula on package 4 row 0 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: rotation atan2(-vy, vx) - pi/2, depth 25000 layer 5, blink out.
- [x] 9. Sounds: SE 0x1f at the throw.
- [x] 10. Edge cases: independent of Soma after the cast.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-18.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-18): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_black_knight`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFClance` (see enemies/DLL_FClance.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel / OnHitObject / OnHitShild (no Update override: all in UpdateParallel); matches the soul lance DLL `dllshotSoulFClance` = straight throw, tile stick, guard stop, blink (init / post-init / update / tile / guard routines in the routines table); no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFClance` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
