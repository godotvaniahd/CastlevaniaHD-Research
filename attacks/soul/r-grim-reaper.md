# R. Grim Reaper (soulset DLC package 4 row 18, local 0x4e)

Kind: soul (RB summon, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 18: slot o0c 14 (RB summon), MP o2a 3 per second, ATK o22 7 .. o24 42, cap o34 9, re-hit o2e 1 f, element o12 1 (bit 0), knock o10 +100. Game text: "Summon the 8-bit Grim Reaper's scythe to attack enemies.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-31**.

## Source: `dllshotSoulFCdeath` (registry (0, 0x4e))
RB driver `0x824501d0` -> registry (0, 0x4e) = `dllshotSoulFCdeath` (base `0x84400000`, decompile `re/dllshotSoulFCdeath_decompiled.c`, vtable `0x84401db0`; descriptor 0x4000002a, 10.0, 0.0): the DLC Death boss's room scythes ([DLL_FCdeath.md](../../enemies/DLL_FCdeath.md) "(0, 0x4e)", attack role built as `DllShotSoulFcDeath`). Sprite lists 0 `data/enemy/DLL_FCdeath/p_FCdeath.opd`, 1 FCcommon. Cast object = host shell with the soul row: flags **0x80000022** (element bit 0 -> 0x20, knock +100), knock 100, power 7 .. 42, re-hit 1 f; rank = level - 1 and children carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Init vt+0x10 `0x84411af0`: child index 1 -> attack role (`+0x32a` = 1); index 0 -> the **soul role**. Update vt+0x24 `0x84411cf8` dispatches on `+0x32a`.

## Soul role (child index 0, the cast object; update `0x84412240`)
- **Init**: v = 0; no part, so no box although the shell's hit byte is on.
- **Update**: position = the owner point (Soma's body middle) every frame; clock `+0x31c` += dt; past the interval **table `0x84401d04`[level - 1] = 4.0, 3.625, 3.25, 2.875, 2.5, 2.125, 1.75, 1.375, 1.0 s** (clock -= interval): one scythe spec at owner point + (**frand(-48, 48), frand(-48, 48)**) (vt+0x4d0), v 0, id (0, 0x4e), facing word = owner facing right, **child index 1** (attack role), the row power / flags / re-hit (vt+0x1cc / 0x1c4 / 0x1d0), life word 5, depth word 25000 + 0.002 x serial (`0x844314ec`). Ending (vt+0x54: RB released / MP out) -> **removed at once**; scythes already out live on.

## Scythes (attack role; DLL_FCdeath.md "(0, 0x4e)" for the full reading)
- **Init** (player owner): dir by the facing word; part 0 = p_FCdeath anim 1 `kama` looped, hidden, flip 2 when dir < 0, layer 5, **palette row 1**; pop part FCcommon anim 2, random flip; **hit on**; the flags keep bit 1 (the enemy owner's `& ~2` warning clear is skipped for a player owner: `0x84411af0`, vt+0x57c true branch), so a player scythe hurts from its first frame.
- **Update** `0x84411d10`: 10 s life; spin every 0.05 s (index mod 4, angle -(dir x index x pi/2)); 1.0 s warning flicker; then the shell target search (range **160**) armed: a player owner searches with 0x80000000 -> **enemies**; sit 1 s, drift 1 s at **60 px/s** toward the found enemy (else a random direction), repeat; pop = hide, FCcommon pop, removed.
- **Contacts**: guard / body / hit slots vt+0x40 / 0x44 / 0x48 = `0x84412458`: pops on its **first contact**; tile vt+0x38 = `0x84412488` (player owner only): in states 0 / 1 it sets `+0x32c`, later a tile pops it. **Use of `+0x32c` (read 2026-11-22, Opus souls pass; listing `0x84411e10..0x84411e8c`)**: state 1 tests it: set -> position (`+0x5c/+0x60`) = **owner point (`+0x48/+0x4c`) + (frand(-48, 48), frand(-48, 48))** (vt+0x4d0 twice, x first) and the scythe **stays in state 1**; clear -> state 2; the byte is cleared on every state-1 update. So a scythe spawned inside a wall re-rolls its spot around Soma's current body point each update until the shell's tile test no longer hits, and only then starts its warning flicker.
- **Damage**: the row values (0x80000022, power 7 .. 42 by level, re-hit 1 f).
- **Rule 9 (reverse)**: the player scythes' flags have no hurt bit 8 (the boss's 0x4000002a has bit 3): enemy attacks cannot break them.

- **Candle contact (2026-11-23, CONFIRMED)**: the scythe **pops** (no DLL filter: shell `0x82490cf0` -> `0x82484918` -> DLL vt+0x44 `0x84412458`, as on its first enemy body). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x4e) -> shell + DLL init `0x84411af0`, update `0x84411cf8` -> soul role `0x84412240` / attack role `0x84411d10`, contacts `0x84412458` / `0x84412488` (attack role built as `DllShotSoulFcDeath`; soul role built 2026-11-21: SO-B2-31, soma_souls_b2c_test, driven by `SomaGuardian`).
- [x] 2. Costs and gates: MP 3 / s; RB slot; guardian driver gates; level 1..9.
- [x] 3. Cast state: none (RB driver).
- [x] 4. Spawn: an invisible emitter on Soma; a scythe every 4.0 .. 1.0 s (by level) within +-48 px.
- [x] 5. Object state machine: emitter follows Soma until released; scythes 10 s, spin, sit / drift toward an enemy within 160 px, pop on contact.
- [x] 6. Boxes: scythe `kama` frame box, flags 0x80000022, knock 100 (none for the emitter).
- [x] 7. Damage: soul formula on package 4 row 18 (7 .. 42), re-hit 1 f.
- [x] 8. Effects and draw: palette row 1 scythes, warning flicker, FCcommon pop.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: release removes the emitter only; a scythe placed inside a wall re-rolls around Soma's body point in state 1 until it is clear (tile byte `+0x32c`, read 2026-11-22; build SO-P5-2).
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-31.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-31): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCdeath` (see enemies/DLL_FCdeath.md b); vtable overrides Initialize / PostInitLoading / UpdateParallel / OnHitObject / OnHitShild / OnHitVictim / OnDamage; matches one class for the soul role (emitter) and the attack role (scythes), contacts `0x84412458` / `0x84412488` = OnHit slots; scythe is breakable per enemies/DLL_FCdeath.md rule 9; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCdeath` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
