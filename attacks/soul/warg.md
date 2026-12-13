# Warg (soulset DLC package 3 row 4, local 0x3a)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 3 id 4: MP o2a 12, ATK o22 17 .. o24 136, cap o34 9, re-hit o2e 8 f, element o12 5 (bits 0, 2), knock o10 -200. Game text: "Use fangs to tear at foes.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-17**.

## Source: `dllshotPSanfsoul` (registry (0, 0x3a))
Registry `0x82486ab0(0, 0x3a)` = `dllshotPSanfsoul` (base `0x85380000`, decompile `re/dllshotPSanfsoul_decompiled.c`, vtable `0x85381d50`, object 0x328 B; descriptor 0x8000002a, 10.0, 0.0), sprite list 0 = `data/shot/UB07/p_ub07.opd`. Cast object = host shell `0x8248e1c8` with the soul row: flags **0x800200a2** (element bits 0, 2 -> 0x20 | 0x80, knock < 0 -> 0x20000), knock 200, power 17 .. 136, re-hit 8 f (no DLL box records). Second base-library layout ([killer-fish.md](killer-fish.md)); part getter vt+0x2f4 = part byte `+0x28` (the anim-ended flag the host writes back).

## The fangs (init `0x85391aa0`, update `0x85391c50`)
- **Init**: speed = rank x (35.964 - 17.982) x 0.125 + 17.982 clamped [17.982, 35.964] = **17.982 px/s at level 1 .. 35.964 at level 9** (rank = level - 1); dir = +1 for facing flag 0, else -1; **v = (17.982 dir, 0)**; position += (0, **+20**); part = **p_ub07 anim 0, not looped** (vt+0x2cc(0, 0, 0) + vt+0x280(0, 0, 0, 0) restart); flip **2 when dir <= 0** (this art faces right); layer 5; **hit on**; **SE 0x215** at the point.
- **Update** (skipped while vt+0x1c0 is set):
  - State 0: life `+0x31c` += dt; past **5 s** -> hit off, state 1.
  - vx brakes: vx += dir x **-17.982** x dt, set to 0 when it would change sign (stops after 1 .. 2 s: ~9 px at level 1, ~36 px at level 9).
  - **State 0**: when the part's anim has ended (vt+0x2f4) -> state 1.
  - **State 1 (fade, 0.3 s)**: timer to 0.3; alpha = 850 x (0.3 - t) (255 -> 0); **the hit stays on** (only the life end and a guard region switch it off); then state 2 -> removed.
- **Hit slots**: guard vt+0x40 = `0x85391de0` (state 0 -> hit off, state 1); tile / contact / attack = stubs: **pierces**, ignores tiles.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x3a) -> shell + DLL init `0x85391aa0`, update `0x85391c50`, guard `0x85391de0` (built 2026-11-21: SO-B2-17, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9 (DLC package 3).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point + (0, 20), v (17.982 dir, 0).
- [x] 5. Object state machine: one play of p_ub07 anim 0 while braking to a stop, then 0.3 s fade (still hurting); 5 s cap; a guard region ends it.
- [x] 6. Boxes: p_ub07 anim 0 frame boxes, flags 0x800200a2, knock 200, re-hit 8 f (several hits per bite); pierces.
- [x] 7. Damage: soul formula on package 3 row 4 (17 .. 136).
- [x] 8. Effects and draw: anim 0 once, flip 2 facing left, layer 5, 0.3 s alpha fade.
- [x] 9. Sounds: SE 0x215 at the spawn.
- [x] 10. Edge cases: independent of Soma after the cast; the speed scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-17.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-17): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `warg`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (every value CONFIRMED from the exe / DLL; the only INFERRED line is a cost cross-check, not a shipped value)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_PSanfsoul` (the soul shot DLL = `dllshotPSanfsoul`; same base-library layout as `Shot_Dll_PSkillerfsoul` in killer-fish.md b) own methods: `Initialize`, `PostInitLoading`, `UpdateParallel` (= init `0x85391aa0` / update `0x85391c50`: the fangs' state 0 life, state 1 end), `OnHitObject`, `OnHitShild` (guard), `OnHitVictim`, `OnDamage`, `GetDllInfo` (descriptor), `GetOpdPath` (= p_ub07), `GetResourceNum` / `GetResourcePath` (sprite list 0), `ReleaseShot`; the doc's DLL-state layout (no DLL box records, hit via the host shell row) matches. No mismatch (see enemies/DLL_PSanfauglir.md; soul DLL sibling killer-fish.md b; vtable map + method names, no Ghidra)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the PS3 class and override names above); no data / shader in this class
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle, no INFERRED item open; name-level matches stay INFERRED and the Xenon values stay CONFIRMED [name-only pairing, no value depends; closed for C.3]
