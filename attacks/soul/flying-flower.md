# Flying Flower (soulset DLC package 7 row 5, local 0x52)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 5: MP o2a 10, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 30 f, element o12 2 (bit 1), knock o10 +100. Game text: "Summon a Flying Flower.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-34**.

## Source: `dllshotSoulFumaHisyouka` (registry (0, 0x52))
Registry (0, 0x52) = `dllshotSoulFumaHisyouka` (base `0x85000000`, decompile `re/dllshotSoulFumaHisyouka_decompiled.c`, vtable `0x85001da0`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_hisyouka/p_hisyouka.opd`, 1 `data/enemy/DLL_fumacom/p_fumacom.opd`. Cast object = host shell with the soul row: flags **0x80000042** (element bit 1 -> 0x40, knock +100), knock 100, power 8 .. 64, re-hit 30 f. Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md); shell terrain mover inputs as in [r-black-leopard.md](r-black-leopard.md); rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases").

## The flower (init `0x85011ad8`, update `0x85011cf8`)
- **Init**: dir = +1 for facing flag 0, else -1; probes floor (0, **1**), ceiling (0, **-21**), left (**-5, -12**), right (**5, -12**); vt+0x150(1), vt+0x148 rect (0, 0, 6, -8); **hit on**; part 0 = **p_hisyouka anim 0** looped, flip 2 when dir <= 0, layer 3, depth 10000 (`0x85031428`), palette row 1. **v = (80 dir, -110)**; life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**.
- **Update**: life past the life (state < 3) -> stop (v = 0, end request, hit off) -> state 3.
  - **Hop states 0 / 2**: vy += **320 dt**; the wall probe ahead hit -> **bounce**: dir flips (flip 2 when now facing left, 0 right), vx = -vx. Rising: a ceiling hit -> vy = 0. Falling and the floor probe hits -> **state 1**, part anim **1** restarted.
  - **State 1 (land, 0.1 s)**: v = 0; after **0.1 s** v = (80 dir, -110), part anim 0 restarted, state 2.
  - **State 3 (vanish)**: v = 0, part hidden, probes off; one OPD anim effect (vt+0x4ac: **p_fumacom anim 5** at position - (0, 8), depth 25000, layer 5, as [hellmont.md](hellmont.md)); state 4 -> removed.
- **Frame order, wall and landing (souls pass 7, 2026-11-22, CONFIRMED; soma.md "Souls pass 7")**: the shell moves it by v dt, then probes, then runs this update, then the body mover (rect (0, 0, 6, -8), side point +-7) pushes it out; the mover holds the side point 1 px inside a wall and the next step (1.33 px at 80 px/s) brings the +-5 probe in within 3 frames: it **bounces off walls**. The landing is the floor probe (0, 1), not the mover's airborne byte. Build: SO-P7-1 / SO-P7-2 (body sides on, land on the probe).
- **Hit slots**: guard vt+0x40 = `0x85012030` (stop once); tile / contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x52) -> shell + DLL init `0x85011ad8`, update `0x85011cf8`, guard `0x85012030` (built 2026-11-21: SO-B2-34, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, hop v (80 dir, -110).
- [x] 5. Object state machine: hops (80 dir, -110) with gravity 320, 0.1 s landings (anim 1), bounces off walls, life 3 .. 5 s, p_fumacom anim 5 puff.
- [x] 6. Boxes: p_hisyouka anim 0 / 1 frame boxes, flags 0x80000042, knock 100; pierces.
- [x] 7. Damage: soul formula on package 7 row 5 (8 .. 64), re-hit 30 f.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, vanish puff.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; life scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-34.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-34): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (CONFIRMED from the exe / DLL 2026-11-21; wall bounce / landing probes CONFIRMED in souls pass 7, 2026-11-22)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure, vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `Shot_Dll_SoulFumaHisyouka` (same shot DLL family as the enemy `DLL_FuHisyouka`, audited in enemies/DLL_FuHisyouka.md b: agrees, no fix; that doc lists no shot of its own, so this soul half is read here by names). Own members: `Initialize` 732 B (init `0x85011ad8`: dir, probes, hit on, part, v 80 / -110, life), `UpdateParallel` 1164 B (update `0x85011cf8`: hop states 0 / 2, land 1, vanish 3), `setBGCheck` / `setCheckFloor` / `setCheckCeil` / `setCheckWall` + `clearCheck*` + `isOnFloor` / `isTouchCeil` / `isTouchWall` (the probe set: floor, ceiling, left / right, as shipped), `setFlip` 84 B + `switchFlip` 100 B (the wall bounce: dir flips, vx = -vx), `checkState` 120 B, `broken` 100 B + `updateDeadTimer` 140 B (the vanish state with the p_fumacom anim-5 puff), `OnHitShild` 100 B; `OnHitObject` is the base stub (no tile reaction beyond the probes, as shipped). No PS3 state or child object the Xenon decompile lacks [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: names the probe set and the flip / bounce helpers; no compiled data to read
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED value open
