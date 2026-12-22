# R. Skele-Dragon (soulset DLC package 4 row 12, local 0x48)

Kind: soul (RB summon, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 12: slot o0c 14 (RB summon), MP o2a 2 per second, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 15 f, element o12 2 (bit 1), knock o10 -200. Game text: "Summon an 8-bit skele-dragon as a familiar.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-26**.

## Source: `dllshotSoulFCwhitedra` (registry (0, 0x48))
RB driver `0x824501d0` -> registry (0, 0x48) = `dllshotSoulFCwhitedra` (base `0x84180000`, decompile `re/dllshotSoulFCwhitedra_decompiled.c`, vtable `0x84181de8`; descriptor 0x40000042, 10.0, 0.0), sprite list 0 = `data/enemy/DLL_FCwhitedra/p_FCwhitedra.opd`. Cast object = host shell with the soul row: flags **0x80020042** (element bit 1 -> 0x40, knock < 0 -> 0x20000), knock 200, power 8 .. 64. First base-library layout ([fish-head.md](fish-head.md)); rank = level - 1 and the shell <-> DLL sync as in DLC_ENEMIES.md "Shell <-> DLL sync phases". The DLL form of the base-game [white-dragon.md](white-dragon.md) neck (same curve geometry, own timings).

## Host inputs (CONFIRMED)
Owner point `+0x48/+0x4c` and owner facing `+0x54` (asked by vt+0x78(1), read by vt+0x7c) as in [gaibon.md](gaibon.md); ending `+0x1f1` (vt+0x54); **owner weapon attack** byte `+0x5a` (vt+0xcc), asked by vt+0x80(1): the shell pre-update `0x8248faf8` (line 386213) calls the owner player's DLL vt+0x1f0 (= dllSoma `+0x28d`, set when a weapon attack is accepted, white-dragon.md) and hands it to DLL vt+0x98.

## The neck (init `0x84191b38`, post-init `0x84191ca0`, update `0x84191d70`)
- **Init**: C = owner point (`+0x340/+0x344`); d = +1 for facing flag 0, else -1 (`+0x32c`); mirrored byte `+0x328` = facing flag != 0. Parts: part 0 = **p_FCwhitedra anim 0** (head), parts 1..16 = **anim 2** (bones). **Re-hit** vt+0x16c(**0.75 - 0.05 (level - 1)** s) (DLL `+0x200`, pulled into the shell `+0x114` every update: this replaces the row's 15 f; 0.75 s at level 1 .. 0.35 s at level 9); vt+0x1b0(0), **hit off**, vt+0x178(1), vt+0x78(1), vt+0x80(1). Post-init: byte `+0x33d` = 1; flips of all 17 parts by the mirrored byte (2 when not mirrored), layer and depth set (depth from `0x841b****` statics, not evaluated).
- **Curve**: `bez(t, P0, P1, P2)` quadratic (`0x84192a38`, t clamped [0, 1]); head `+0x34c` = bez(t), bone i (i = 0..15, `+0x354 + 8 i`) = bez(t x 0.06535947 x i) (0.06535947 = 1 / 15.3). **Rest curve**: P0 = C, P1 = C + (**-64 d, -32**), P2 = C + (**0, -80**).
- **Update** (C = owner point each frame; states 0 / 1 take the mirrored byte from the owner facing):
  - Owner weapon attack (vt+0xcc) in state 1 -> **state 2 (bite)**; ending (vt+0x54) in state 1 -> **state 3**.
  - **State 0 (rise)**: t `+0x3d4` += dt to 1 -> state 1; rest curve.
  - **State 1 (hover)**: rest curve at t = 1, then the sway `0x84192248`: phase `+0x324` += **4 dt**; head.y += **8 sin(phase)**; bone i.y += **8 (i / 16) sin(phase - 0.1 (16 - i))**.
  - **State 2 (bite)** `0x841925b8`: timer `+0x320` += dt, hit off first; parts flipped by the mirrored byte. D = **0.75 - 0.05 (level - 1)**, E = **1.5 - 0.1 (level - 1)**. t < D: **hit on**, k = t / D: P1 = (1 - k)(C + (-64 d, -32)) + k (C + (**32 d, -64**)), P2 = (1 - k)(C + (0, -80)) + k (C + (**80 d, -40**)); bones / head on that curve at full length; head anim **1** when k > 0.5, else 0. D <= t < E: k' = 1 - (t - D) / (E - D) back along the same blend, head anim 0, hit off. t >= E: a pending facing change sets d; timers 0; state 1.
  - **State 3 (return)**: t -= dt to 0 on the rest curve -> state 4 -> removed.
  - **Turn** `0x84192320` (states other than 2): facing matches d -> parts flipped, turn timer `+0x31c` = 0; else timer += dt, at > 0.25 s d = the new facing (timer 0.5); k = min(4 timer, 1): P1.x = k (C.x - 64 d_new) + (1 - k)(C.x + 64 d_new), P1.y = C.y - 32, P2 = C + (0, -80); curve recomputed at t; parts flip when k > 0.25.
  - Position = C; part i offsets = bone i - C, part 0 offset = head - C.
- **Boxes**: the frame boxes of the 17 parts (head anim 0 / 1, bone anim 2) while the hit byte is on (bite out-phase only), flags 0x80020042, knock 200, soul power, re-hit 0.75 - 0.05 (level - 1) s.
- **Hit slots**: all stubs. **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

The [three-peer regression](../../SURVIVAL.md#dragon-guardian-bites) checks the replayed bite and DLL cooldown at levels 1 and 9 through victim HP and ReplayVictim.

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x48) -> shell + DLL init `0x84191b38`, post-init `0x84191ca0`, update `0x84191d70`, sway `0x84192248`, turn `0x84192320`, bite `0x841925b8`, bezier `0x84192a38` (built 2026-11-21: SO-B2-26, soma_souls_b2c_test, driven by `SomaGuardian`).
- [x] 2. Costs and gates: MP 2 / s; RB slot; guardian driver gates; level 1..9.
- [x] 3. Cast state: none (RB driver).
- [x] 4. Spawn: at the owner point (body middle), rising neck.
- [x] 5. Object state machine: rise 1 s, hover sway, bite on each weapon attack (out D, back to E), turn 0.25 s, return on release.
- [x] 6. Boxes: all part frame boxes during the bite out-phase, flags 0x80020042, knock 200.
- [x] 7. Damage: soul formula on package 4 row 12 (8 .. 64); re-hit from the DLL (0.75 .. 0.35 s by level).
- [x] 8. Effects and draw: head anim 0 / 1, 16 bone parts, flips 2 / 0 by facing.
- [x] 9. Sounds: none (no vt+0x404 call).
- [x] 10. Edge cases: the bite needs state 1 (not during rise / turn in other states); part depths read 2026-11-21 (gap pass 2, CONFIRMED from the post-init `0x84191cf8..0x84191d6c` and the static initialisers `0x841a53b8`): S = `[0x841b14c8]` = `[0x841b1124]` (image value **5000**, no writer) + **5000** = **10000**; bones (parts 1..16) layer 3, depth **S + 0.003 (k - 1)** (`0x84181d8c` = 0.003); head (part 0) layer 3, depth **S + 0.096** (2 x 16 x 0.003). Build: SO-G16 (b). **Built 2026-11-21 (SO-G16 b: `DrawOrder.layer_depth(3, 10000)`, head last).**
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-26.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-26): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `Shot_Dll_SoulFCwhitedra` (see enemies/DLL_FCwhitedra.md b); vtable overrides ReleaseShot / GetResourceNum / GetResourcePath / Initialize / PostInitLoading / Update / UpdateParallel (base SetCreateShotParamList / Terminate / UpdateSerial, no hit overrides), the same Xenon DLL shot role the doc replicates; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCwhitedra` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
