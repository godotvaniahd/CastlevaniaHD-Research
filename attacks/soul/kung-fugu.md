# Kung Fugu (soulset DLC package 7 row 2, local 0x50)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 2: MP o2a 6, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 1 f, element o12 2, knock o10 +100. Game text: "Fire a Kung Fugu's energy balls.". **Opus pass 2026-11-21** (CONFIRMED from the exe / DLL unless tagged).

## Source: the shot DLL `dllshotSoulFumaFugubara` (registry (0, 0x50))

**CORRECTION 2026-11-21 (souls batch 2 Part B, Opus; CONFIRMED)**: the shell Init `0x8248ec38` pushes the shell's own values into the DLL **before** the DLL Init (sync phase 9) and again every shell update (phase 1): the DLL rank byte `+0x204` = the shell's type byte = **soul level - 1**, and `vt+0x1c4 / 0x1cc / 0x1d0` return the **soul row** flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Every "rank 0 from a cast" and "registry values" statement in this doc is superseded: **life = 3 + 0.25 (level - 1) s** (3 .. 5 s). Fix item: soma.md SO-B2-D1b.
No dispatcher case -> registry `0x82486ab0(0, 0x50)` = `dllshotSoulFumaFugubara` (base `0x84f00000`, decompile `re/dllshotSoulFumaFugubara_decompiled.c`): the energy ball of the DLC enemy Kung Fugu `DLL_FuFugubara` ([DLL_FuFugubara.md](../../enemies/DLL_FuFugubara.md) "Shot (0, 0x50)", built as `DllShotFumaFugubara`). Host shell `0x8248e1c8` as for every DLC soul (cast point, facing, type; player-owner values from the soulset_dlc row).

## Player branch (init `0x84f11ac0`)
- dir = +1 for facing flag 0, else -1 (`0x84f01ce8` / `0x84f01d38`); a player owner with child index 0 adds dir x **0** to x (`0x84f01d18` = 0: no offset); probes (-2, 0) / (2, 0) enabled; anim 2 of `dll_fumacom` ("siromaru").
- **Life** `+0x32c` = rank x **0.25** + **3** (`0x84f01d00`, `0x84f01cfc`); the rank byte `+0x204` is 0 at the init (written only from the shell's contact sync, r-fireball.md "Rank byte"), so **3 s at every level**.
- **Motion** (DLL_FuFugubara.md): starts with v = 0, falls at 640 px/s^2 until the ground probe (x, y + 4) hits, sits 4 px above the surface, crawls at **80 px/s** along the floor (12 px ground probe, slopes, falls off ledges); a wall 2 px ahead, the life, or a contact bursts it (v 0, hit off, hidden next update, removed one more).
- **Damage**: `0x82533878(0, 0x50, owner, type)` (9 .. 72); flags `0x82533088(0, 0x50)` = element o12 2 -> 0x40, knock +100 -> **0x80000042**, knock 100; re-hit 1 f; one hit (the contact bursts it).
- **Breakable enemy shots** (rule 9 reverse): slots +0x40 / +0x44 / +0x48 all run the burst `0x84f11f60`: any region contact, a breakable shot included, bursts it.

- **Candle contact (2026-11-23, CONFIRMED)**: it **bursts** (no DLL filter: shell `0x82490cf0` -> `0x82484918` -> DLL vt+0x44 `0x84f11f60`, as on its first enemy body). Godot: CC-SO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: registry (0, 0x50) -> shell `0x8248e1c8` -> DLL init `0x84f11ac0`, update `0x84f11c30`, burst `0x84f11f60` (`DllShotFumaFugubara` built for the enemy, player branch built 2026-11-21).
- [x] 2. Costs and gates: MP 6; bullet slots; shared soul cast gates; level 1..9 (DLC package 7).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: the cast point, v 0.
- [x] 5. Object state machine: fall 640, crawl 80 px/s, 3 s, wall / contact burst.
- [x] 6. Boxes: the ball's part box through the shell walk; flags 0x80000042 knock 100.
- [x] 7. Damage: soulset_dlc package 7 row 2 (9 .. 72), re-hit 1 f.
- [x] 8. Effects and draw: `dll_fumacom` anim 2, burst (DLL_FuFugubara.md).
- [x] 9. Sounds: none pushed by the DLL (as built for the enemy).
- [x] 10. Edge cases: falls from an air cast; a cast against a wall bursts at once; independent of Soma.
- [x] 11. Docs: FACTS "DLC souls from shot DLLs" (2026-11-21); build item SO-D2.
- [x] 12. Render + test: Built 2026-11-21 (SO-D2): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `kung_fugu`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (values CONFIRMED from the exe / DLL; no INFERRED item)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFumaFugubara` (see enemies/DLL_FuFugubara.md b). Vtable overrides: ReleaseShot, GetResourceNum / GetResourcePath, Initialize, PostInitLoading, UpdateParallel (= the DLL update `0x84f11c30`), OnHitShild / OnHitVictim / OnDamage (= the three Xenon slots +0x40 / +0x44 / +0x48 all running the one burst `0x84f11f60`: any contact bursts, as shipped), GetDllInfo, GetOpdPath; no OnHitCallback / OnDead override (base stubs, no candle filter: bursts via the burst handler, agrees with the candle-contact line). The soul runs the enemy's shot class unchanged.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond enemies/DLL_FuFugubara.md c: the three overrides name the burst slots; no shader or data.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item in this file; shot-internal values (fall 640, crawl 80, life 3 s, box) are Xenon DLL reads, PS3 gives names only.
