# Pejora's Mask (soulset DLC package 7 row 6, local 0x53)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 6: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 2 (bit 1), knock o10 +100. Game text: "Summon a Pejora's Mask.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-35**.

## Source: `dllshotSoulFumaHannya` (registry (0, 0x53))
Registry (0, 0x53) = `dllshotSoulFumaHannya` (base `0x85080000`, decompile `re/dllshotSoulFumaHannya_decompiled.c`, vtable `0x85081d90`; descriptor 0x4000010a, 10.0, 0.0), sprite lists 0 `data/enemy/DLL_hannya/p_hannya.opd`, 1 `data/enemy/DLL_fumacom/p_fumacom.opd`. Cast object = host shell with the soul row: flags **0x80000042** (element bit 1 -> 0x40, knock +100), knock 100, power 8 .. 64, re-hit 20 f; rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Second base-library layout ([killer-fish.md](killer-fish.md)); target search as in [killer-fish.md](killer-fish.md) / DLL_FCdeath.md "shell tracker".

## The mask (init `0x85091ad8`, post-init `0x85091c90`, update `0x85091d48`)
- **Init**: dir = +1 for facing flag 0, else -1; **v = (160 dir, 0)**; part 0 = **p_hannya anim 0** looped, layer 5, depth 25000 (`0x850b144c`), palette row 1, flip **0 when dir >= 0, else 2** (this art faces right); life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**; **hit on**; vt+0x1b8(1) = the tile-contact pre-check with the launch room = DLL `+0x20d` = the room under the spawn point (souls pass 7: the shell push writes it; it flies through solid cells of that room when its air follows within 1024 px; build SO-P7-4).
- **Post-init** and **every update**: the shell target search with the same-room rule (vt+0x4fc(0)) at **position + (96 dir, 0)**, range **160**, reference point = its own position (vt+0x504); the post-init arms it (vt+0x4e4(1)). A player owner searches with 0x80000000 -> enemies.
- **Update**: life past the life (state < 4) -> stop (v = 0, end request, hit off) -> state 4.
  - **State 0 (fly)**: v = (160 dir, 0); the search reported an enemy (busy clear, handle valid) -> lock it (vt+0x51c(1), vt+0x524(handle)), state 1.
  - **State 1 (line up)**: target still valid (vt+0x520) -> vx = 0, **vy = +-160** toward the target's y, state 2; else state 0, unlock.
  - **State 2 (vertical)**: target lost -> state 0; it reaches or passes the target's height on this frame ((target.y - (y + vy dt)) x vy <= 0) -> faces the target (dir = +1 when target.x >= x, flip 0; else -1, flip 2), **v = (160 dir, 0)**, unlock, **state 3**; else after **3 s** -> state 0, unlock.
  - **State 3 (charge)**: straight on for **3 s**, then state 0 and the search re-armed (vt+0x4e4(1)) (also after a lost target / a vertical time-out).
  - **State 4 (vanish)**: v = 0, part hidden; OPD anim effect **p_fumacom anim 5** at position - (0, 8) (vt+0x4ac, as [hellmont.md](hellmont.md)); state 5 -> removed.
- **Hit slots**: tile vt+0x38 and guard vt+0x40 = `0x85092208` (stop once -> vanish); contact / attack stubs: **pierces** enemies. No gravity (it flies); the tile slot is the shell's base tile test at the object point.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x53) -> shell + DLL init `0x85091ad8`, post-init `0x85091c90`, update `0x85091d48`, stop `0x85092208` (built 2026-11-21: SO-B2-35, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point, v (160 dir, 0).
- [x] 5. Object state machine: fly 160 px/s; an enemy within 160 px of the point 96 px ahead -> move vertically to its height, then charge horizontally at it for 3 s; repeat; life 3 .. 5 s; stops on a tile / guard.
- [x] 6. Boxes: p_hannya anim 0 frame boxes, flags 0x80000042, knock 100; pierces.
- [x] 7. Damage: soul formula on package 7 row 6 (8 .. 64), re-hit 20 f.
- [x] 8. Effects and draw: palette row 1, depth 25000 layer 5, vanish puff.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; life scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-35.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-35): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; read from the DLL listing, CONFIRMED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure by vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `Shot_Dll_SoulFumaHannya` (sibling enemy `DLL_FuHannya`, enemies/DLL_FuHannya.md b: agrees, no fix). Own overrides vs Xenon `dllshotSoulFumaHannya`: `Initialize` 524 B = init `0x85091ad8` (dir, v = 160 dir, life 3 .. 5 s), `PostInitLoading` 296 B = post-init `0x85091c90` (arms the same-room target search), `UpdateParallel` 1800 B = update `0x85091d48` (fly / lock / chase states 0..4), `checkState` 120 B + `updateDeadTimer` 140 B = life / state 4 end, `broken` 100 B / `ReleaseShot` 68 B = stop, `setFlip` 84 B = flip (art faces right), `OnHitObject` 100 B / `OnHitShild` 100 B = tile / shield hooks, `GetOpdPath` = p_hannya. No `OnDamage` override = unbreakable (rule 9 agrees). [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names for the shot DLL (`checkState` / `updateDeadTimer` / `broken` split); no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; life by level and search range stay Xenon-CONFIRMED.
