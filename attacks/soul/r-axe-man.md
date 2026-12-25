# R. Axe-Man (soulset DLC package 4 row 1, local 0x3d)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 1: MP o2a 12, ATK o22 10 .. o24 80, cap o34 9, re-hit o2e 20 f, element o12 1, knock o10 -300. Game text: "Throw axes.". **Opus pass 2026-11-21** (CONFIRMED from the exe / DLL unless tagged).

## Source: the shot DLL `dllshotFCaxe` (registry (0, 0x3d))

**CORRECTION 2026-11-21 (souls batch 2 Part B, Opus; CONFIRMED)**: the shell Init `0x8248ec38` pushes the shell's own values into the DLL **before** the DLL Init (sync phase 9) and again every shell update (phase 1): the DLL rank byte `+0x204` = the shell's type byte = **soul level - 1**, and `vt+0x1c4 / 0x1cc / 0x1d0` return the **soul row** flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Every "rank 0 from a cast" and "registry values" statement in this doc is superseded: **extra axes**: levels 5..8 push 1 more axe (child index 1, (100 dir, -310)), level 9 two more (child 2, (140 dir, -290)), each with the soul row values (spec flags = vt+0x1c4, power vt+0x1cc, re-hit vt+0x1d0), life word 5. Fix item: soma.md SO-B2-D1b.
No dispatcher case (local 0x3d > 51) -> `0x82487ef8` falls back to the registry `0x82486ab0(0, 0x3d)` = `dllshotFCaxe` (base `0x83980000`, decompile `re/dllshotFCaxe_decompiled.c`): the axe the DLC enemy `DLL_FCaxe` throws ([DLL_FCaxe.md](../../enemies/DLL_FCaxe.md) "Shots", built as `DllShotAxe`). Host shell `0x8248e1c8` (0x1cc B): point = the cast point, facing `+0x170`, `+0x9e` = type; for a player owner flags / power / re-hit come from the soulset_dlc row through `0x82533088 / 0x82533878 / 0x82533c60(0, 0x3d)`.

## Player branch (init `0x83991ad0`)
- dir = +1 when the facing flag is 0, else -1 (`0x83981d44` 1 / `0x83981d30` -1).
- **Extra axes**: a player owner (DLL vt+0x57c) with child index 0 and rank byte `+0x204` > 3 pushes 1 (rank 4..7) or 2 (rank 8) more axes (child index 1 / 2, spec flags 0x40000042, life 5). The rank is written only by DLL vt+0x170 from the shell's contact sync, so it is **0 when the init runs** ([r-fireball.md](../spell/r-fireball.md) "Rank byte"): **one axe per cast at every level** (the extra-axe branch never fires from a cast).
- **Arc**: state **6** (player owner): x += dir x 0; velocity = table `0x83981cf4`[child] x (dir, 1) = **(60 dir, -330)** for the main axe ((100, -310), (140, -290) for children 1 / 2); update `0x83991e38` state 6: **vy += 640 dt** (`0x83981d0c`), no cap in the DLL, 600 px/s by the host shell (DLC-CAP); the boomerang states 0..2 are the enemy's.
- **Ends**: life > **10 s** (`0x83981ce4`) -> state 3 (pop); hit slots vt+0x38 (tile), vt+0x40 (flag-0x10 region), vt+0x48 (attack) all pop it once (`0x83992090`); vt+0x44 (contact) = `blr`, so it **pierces** what it hurts. Pop = FCcommon anim 2, then removed.
- **Damage**: soul formula `0x82533878(0, 0x3d, owner, type)` (10 .. 80); flags `0x82533088(0, 0x3d)` = element o12 1 -> 0x20, knock -300 -> **0x80020022**, knock 300; re-hit 20 f.
- **Breakable enemy shots** (rule 9 reverse): a breakable shot is an attack region for it (vt+0x48 pops the axe); the player axe carries no bit 8 from the soul builder.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: registry (0, 0x3d) -> shell `0x8248e1c8` -> DLL init `0x83991ad0`, update `0x83991e38`, hit `0x83992090` (DLL_FCaxe.md; `DllShotAxe` built for the enemy, player branch built 2026-11-21).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9 (DLC package 4 owned).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice (vt+0x45c(3, 0x3d) = 0).
- [x] 4. Spawn: cast point, (60 dir, -330), one axe.
- [x] 5. Object state machine: gravity 640, pop on a tile / after 10 s.
- [x] 6. Boxes: the DLL part box (FCarmor anim 2 frame 5, (-5, -6, 9, 9), as for the enemy) through the shell's frame-box walk; flags 0x80020022 knock 300; pierces.
- [x] 7. Damage: soulset_dlc package 4 row 1 (10 .. 80), re-hit 20 f.
- [x] 8. Effects and draw: spinning axe, FCcommon pop (DLL_FCaxe.md).
- [x] 9. Sounds: none pushed by the DLL (no vt+0x404 SE push in `dllshotFCaxe`, as for the other FC shot DLLs).
- [x] 10. Edge cases: rank never > 3 at init (one axe); independent of Soma after the push (no owner removal path); 10 s cap.
- [x] 11. Docs: FACTS "DLC souls from shot DLLs" line (2026-11-21); build item SO-D1.
- [x] 12. Render + test: Built 2026-11-21 (SO-D1): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `r_axe_man`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_FCaxe` (see enemies/DLL_FCaxe.md b); vtable overrides Initialize / PostInitLoading / Update / UpdateParallel / OnHitObject / OnHitShild / OnDamage / GetOpdPath; matches the same enemy axe shot (dllshotFCaxe) reused for the player branch; hit / pop overrides match the Xenon vt+0x38 / 0x40 / 0x48 pop slots read there; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_FCaxe` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
