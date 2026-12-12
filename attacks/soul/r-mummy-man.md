# R. Mummy Man (soulset DLC package 4 row 16, local 0x4c)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 16: MP o2a 12, ATK o22 10 .. o24 80, cap o34 9, re-hit o2e 1 f, element o12 516 (bits 2, 9), knock o10 +100. Game text: "Summon an 8-bit Mummy Man.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-30**.

## Source: `dllshotSoulFCmummy` (registry (0, 0x4c))
Registry (0, 0x4c) = `dllshotSoulFCmummy` (base `0x84380000`, decompile `re/dllshotSoulFCmummy_decompiled.c`, vtable `0x84381db8`; descriptor 0x4000000a, 10.0, 0.0), sprite lists 0 `data/enemy/DLL_FCmummy/p_FCmummy.opd`, 1 `data/enemy/DLL_FCcommon/p_FCcommon.opd`: the boss's bandage orb ([DLL_FCmummy.md](../../enemies/DLL_FCmummy.md) "Shots", built as `DllShotSoulFcMummy` for the orb role). Cast object = host shell with the soul row: flags **0x80002082** (element bit 2 -> 0x80, bit 9 -> 0x2000 (curse), knock +100), knock 100, power 10 .. 80, re-hit 1 f. Second base-library layout; rank = level - 1 and children carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Update vt+0x24 `0x84391df0` dispatches on the role byte `+0x32a` (0 = summoner `0x84391fe8`, 1 = orb `0x84391e08`).

## Summoner (child index 0, the cast object)
- **Init** `0x84391af0`: dir = +1 for facing flag 0, else -1; player owner: position += (**25 dir, +20**); `+0x32a` = 0, state 1, **hit off**; part 0 = **p_FCmummy anim 0** looped, flip 2 when dir > 0, layer 5, depth **25000** (`0x843b14ec`; read 2026-11-22: the static initialisers `0x843a4c28..0x843a4ca4` chain [0x843b14e0] = [0x843b112c] (image 5000, no writer) + 5000, then +5000 per step to `0x843b14ec` = 25000; layer 5 draws in front whatever the depth, no build change), **palette row 2** (player owner, both roles); part 1 = p_FCcommon anim 2 (pop), hidden, random flip.
- **Update** `0x84391fe8`: player owner: the body's shown byte **toggles every update** (flicker). **State 1**: pushes count orbs = **1 (levels 1..4), 2 (5..8), 3 (level 9)** at summoner - (0, **24**), directions (table `0x84381d1c`) **(1, 0), (1, -0.3), (1, -0.6)**, facing word (dir <= 0), id (0, 0x4c), child index 1, the row power / flags / re-hit, depth = part depth, life word 5; state 2. **State 2**: **1.0 s**; then 3 -> 5 -> removed.

## Orbs (child index >= 1; the boss's orb role)
- **Init**: `+0x32a` = 1, state 0, v = normalize(spec v) (default (1, 0)) with x times dir, x **90**; part 0 = p_FCmummy **anim 3** (`hotai`) looped, flip 2 when dir <= 0, palette row 2; **hit on**; the start point and velocity are kept (`+0x330 / +0x334`, `+0x338 / +0x33c`) and the host velocity zeroed: the orb moves itself.
- **Update** `0x84391e08` (as DLL_FCmummy.md): along the direction at **90 px/s** on a **sine of +-20 px, period 1.5 s**; after **3 s** -> stop; stop = hit off, pop (FCcommon anim 2), removed at the pop end.
- **Contact slots** vt+0x38 / 0x40 / 0x44 / 0x48 = `0x843922d8`: a tile, a guard region, the **first enemy body** or a hit stops it (pop).
- **Damage**: the row values (flags 0x80002082, power 10 .. 80 by level, re-hit 1 f).
- **Rule 9 (reverse)**: the player orbs' flags have no hurt bit 8 (the boss version 0x4000000a has bit 3): enemy attacks cannot break them.

- **Candle contact (2026-11-23, CONFIRMED)**: the orb **stops** (no DLL filter: shell `0x82490cf0` -> `0x82484918` -> DLL vt+0x44 `0x843922d8`, as on its first enemy body). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x4c) -> shell + DLL init `0x84391af0`, update `0x84391df0` -> summoner `0x84391fe8` / orb `0x84391e08`, stop `0x843922d8` (orb role built as `DllShotSoulFcMummy`; summoner built 2026-11-21: SO-B2-30, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: summoner at cast point + (25 dir, 20); 1 / 2 / 3 orbs from 24 px above it on its first update.
- [x] 5. Object state machine: summoner flickers 1 s; orbs 90 px/s with a +-20 px / 1.5 s wave, 3 s, stop on first contact.
- [x] 6. Boxes: summoner none; orbs p_FCmummy anim 3 frame boxes, flags 0x80002082, knock 100.
- [x] 7. Damage: soul formula on package 4 row 16 (10 .. 80), re-hit 1 f.
- [x] 8. Effects and draw: palette row 2, flicker, FCcommon pop with a random flip.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: independent of Soma; orb count scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-30.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-30): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCmummy` (see enemies/DLL_FCmummy.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCmummy` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
