# Gyropyre (soulset DLC package 7 row 8, local 0x55)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 8: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 10 (bits 1, 3), knock o10 +100. Game text: "Summon a Gyropyre.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-37**.

## Source: `dllshotSoulFumaHiguruma` (registry (0, 0x55))
Registry (0, 0x55) = `dllshotSoulFumaHiguruma` (base `0x85180000`, decompile `re/dllshotSoulFumaHiguruma_decompiled.c`, vtable `0x85181da8`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_higuru/p_higuru.opd`, 1 `data/enemy/DLL_fumacom/p_fumacom.opd`. Cast object = host shell with the soul row: flags **0x80000142** (element bits 1, 3 -> 0x40 | 0x100, knock +100), knock 100, power 8 .. 64, re-hit 20 f; rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md); airborne flag vt+0x214 and terrain mover inputs as in [r-black-leopard.md](r-black-leopard.md).

## The fire wheel (init `0x85191ad0`, update `0x85191cf8`, turn `0x85192148`)
- **Init**: dir = +1 for facing flag 0, else -1; probes floor (**18 dir, 6**) (ahead), ceiling (0, -18), left (**-16, -8**), right (**16, -8**); vt+0x150(1), vt+0x148 rect (0, 0, 8, -16); **hit on**; part 0 = **p_higuru anim 0** looped, flip 2 when dir >= 0, layer 3, depth 10000 (`0x851b1428`), palette row 1. **v = (150 dir, -200)**; life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**.
- **Turn** `0x85192148`: dir flips (flip 0 facing left, 2 right), floor probe at (18 dir, 6).
- **Update**: life past the life (state < 4) -> stop (v = 0, end request, hit off) -> state 4.
  - **Hop states 0 / 2**: vy += **640 dt**; the wall probe ahead hit -> turn, vx = 150 dir. Rising: a ceiling hit -> vy = 0. Falling: still airborne -> keep falling; landed -> wall probes back at (-16, -8) / (16, -8), vx = 150 dir; the floor probe ahead finds no floor -> **vy = -200, state 2** (hops on), else **state 1**, vy = 0.
  - **State 1 (roll)**: v = (**150 dir, 16**); a wall ahead or no floor ahead -> v = (150 dir, -200), **state 2** (hops over it).
  - State 3 (land with wall probes at +-40) has no entry in this class.
  - **State 4 (vanish)**: v = 0, part hidden, probes off; OPD anim effect **p_fumacom anim 5** at position - (0, 8) (vt+0x4ac, as [hellmont.md](hellmont.md)); state 5 -> removed.
- **Hit slots**: guard vt+0x40 = `0x85192108` (stop once); tile / contact / attack stubs: **pierces** enemies.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x55) -> shell + DLL init `0x85191ad0`, update `0x85191cf8`, turn `0x85192148`, guard `0x85192108` (built 2026-11-21: SO-B2-37, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, hop v (150 dir, -200).
- [x] 5. Object state machine: hop (gravity 640), roll 150 px/s, hops over walls and gaps (turns on a wall hit mid-air), life 3 .. 5 s, puff.
- [x] 6. Boxes: p_higuru anim 0 frame boxes, flags 0x80000142, knock 100; pierces.
- [x] 7. Damage: soul formula on package 7 row 8 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, vanish puff.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; life scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-37.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-37): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED / INFERRED item open: hop / roll / vanish states, probes, life 3 .. 5 s, flags 0x80000142 are CONFIRMED from the DLL and built (SO-B2-37).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (vtable map + symbol sizes, no Ghidra): PS3 `Shot_Dll_SoulFumaHiguruma` (the soul shot DLL, = `dllshotSoulFumaHiguruma`; enemy twin DLL_FuHiguruma.md b agrees) own methods: `Initialize` 744 B = init `0x85191ad0` (probes: `setBGCheck`, `setCheckCliff` = floor ahead (18 dir, 6), `setCheckCeil` = (0, -18), `setCheckWall` = (+-16, -8), `setCheckWallJump`), `UpdateParallel` 1744 B = update `0x85191cf8` with `checkState` 120 B, `isTouchWall` / `isTouchCeil` / `isTouchCliff`, `switchFlip` / `setFlip` = turn `0x85192148`, `updateDeadTimer` + `broken` = state 4 vanish (puff anim 5), `OnHitShild` 100 B = guard `0x85192108` (stop once), `GetOpdPath` / `GetResourcePath` = the 2 sprite lists. No other hit overrides = stubs (pierces). Godot agrees. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `Shot_Dll_SoulFumaHiguruma` + its private helpers (probe setters, `checkState`, `updateDeadTimer`, `broken`); no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here.
