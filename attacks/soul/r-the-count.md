# R. The Count (soulset DLC package 4 row 19, local 0x4f)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 19: MP o2a 15, ATK o22 16 .. o24 128, cap o34 9, re-hit o2e 50 f, element o12 130 (bits 1, 7), knock o10 -300. Game text: "Summon an 8-bit Dracula.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-32**.

## Source: `dllshotSoulFCdracula` (registry (0, 0x4f))
Registry (0, 0x4f) = `dllshotSoulFCdracula` (base `0x84480000`, decompile `re/dllshotSoulFCdracula_decompiled.c`, vtable `0x84481d88`; descriptor 0x42, 10.0, 1.0), sprite list 0 = `data/enemy/DLL_FcDracula/p_FCdracula.opd` (the DLC Dracula boss's sheet; the boss does not use this DLL). Cast object = host shell with the soul row: flags **0x80021042** (element bits 1, 7 -> 0x40 | 0x1000, knock < 0 -> 0x20000), knock 300, power 16 .. 128, re-hit 50 f. Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md); shell terrain mover inputs as in [r-black-leopard.md](r-black-leopard.md); no rank use.

## The Count (init `0x84491aa8`, update `0x84491cb0`)
- **Init**: dir = +1 for facing flag 0, else -1; player owner: y += **16**; probes floor (0, 0), ceiling (0, **-30**), left (**-16, -24**), right (**16, -24**); vt+0x150(1), vt+0x148 rect (0, 0, 12, -24); **hit on**; part 0 = **p_FCdracula anim 6** looped (part byte `+0x2b` = 0), flip 2 when dir > 0, layer 3, depth 10000 (`0x844b1428`), palette row 1. **v = (400 dir, -150)**.
- **Update**:
  - **State 0 (leap)**: vy += **640 dt**; while vx != 0 the wall probe ahead hit -> **turn** (dir flips, flip 0 facing left / 2 right) and vx = 400 dir (it rebounds from walls). Rising: a ceiling hit -> vy = 0. Falling and the floor probe hits -> floor probe (0, **6**), **state 1**, part anim **7** restarted.
  - **State 1 (land, 0.2 s)**: v = 0; on the floor: y += 6 + the floor distance (snap); after **0.2 s** part anim **5** restarted, **state 2**. No floor -> state 0, anim 6, floor probe (0, 0).
  - **State 2 (pose)**: v = 0, snapped to the floor; no floor -> state 0, anim 6.
  - Life `+0x320` += dt: from **2.0 s** to 2.5 s: **hit off** and the part colour toggles every update between 0xffffffff and 0 (blink); at **2.5 s** removed.
- **Frame order + landing (souls pass 7, 2026-11-22, CONFIRMED; soma.md "Souls pass 7")**: the shell moves it by v dt, then probes, then runs this update, then the body mover (rect (0, 0, 12, -24)) lifts it to (int) y = floor top - 1; the next fall step puts the (0, 0) probe into the floor, so it **lands and poses at once** (no slide in the leap pose); the wall probe (+-16) is outside the mover side point (+-13), so the rebound comes before any mover push. Build: SO-P7-1 / SO-P7-2 (land on the probe only, move before the update).
- **Hit slots**: all stubs (`0x84490010`): pierces enemies, walls only through the probes, a guard region does not stop it.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x4f) -> shell + DLL init `0x84491aa8`, update `0x84491cb0` (built 2026-11-21: SO-B2-32, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 15; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point + (0, 16), leap v (400 dir, -150).
- [x] 5. Object state machine: leap with gravity 640 (wall rebound), land 0.2 s (anim 7), pose (anim 5), hits for 2 s, blinks out 0.5 s.
- [x] 6. Boxes: p_FCdracula anim 6 / 7 / 5 frame boxes until 2 s, flags 0x80021042, knock 300; pierces.
- [x] 7. Damage: soul formula on package 4 row 19 (16 .. 128), re-hit 50 f.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, colour blink every update for the last 0.5 s.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; no level scaling in the DLL.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-32.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-32): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none beyond the checklist template; values read from the Xenon routines / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCdracula` (see enemies/DLL_FcDracula.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel (rest inherited from `Shot_DllBase`, no extra OnHit override unless listed) match the Xenon soul DLL routines (init / update) documented here: 8-bit Dracula leap, wall turn and fireballs; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCdracula` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
