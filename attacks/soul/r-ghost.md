# R. Ghost (soulset DLC package 4 row 6, local 0x42)

Kind: soul (RB familiar, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 4 id 6: slot o0c 5 (RB familiar), MP o2a 2 per second, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 60 f, element o12 640 (bits 7, 9), knock o10 +100. Game text: "Summon an 8-bit ghost as a familiar.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-21**.

## Source: `dllshotSoulFCghost` (registry (0, 0x42))
RB driver -> registry (0, 0x42) = `dllshotSoulFCghost` (base `0x83f00000`, decompile `re/dllshotSoulFCghost_decompiled.c`, vtable `0x83f01db8`; descriptor 0x40000042, 10.0, 0.0), sprite list 0 = `data/enemy/DLL_FCghost/p_FCghost.opd`. Cast object = host shell with the soul row: flags **0x80003002** (element bits 7 -> 0x1000, 9 -> 0x2000; builder `0x82533088`), knock 100, power 6 .. 48, re-hit 60 f. Host inputs as in [gaibon.md](gaibon.md) "Host inputs". The class is the [r-vampire-bat.md](r-vampire-bat.md) familiar with other constants and **no hit switch** (always hit-on, below).

**Level scaling (host sync, 2026-11-21)**: the shell Init pushes the type byte into the DLL rank byte before the DLL Init (rank = **level - 1**) and the soul row values into the DLL's flags / power / re-hit (DLC_ENEMIES.md "Shell <-> DLL sync phases"); so for this soul: familiars per cast = **1 (levels 1..4), 2 (5..8), 3 (level 9)**: the index-0 ghost pushes count - 1 more with child index 1, 2 at its own point (spec id (0, 0x42), facing word = owner facing right, the soul row power / flags / re-hit through vt+0x1cc / 0x1c4 / 0x1d0, life word 5, depth word 25000 + 0.002 x serial), each with phase (pi / count) x (index - 1) and ending with the first one through `+0x288` -> its `+0x371`. Phase offset (pi / count) x 1.7 x (index - 1).

## Always hit-on (as compiled)
No code in this DLL's class calls vt+0x19c (byte-pattern scan of the PE: no `lwz r11, 0x19c(r11)` in the class code, unlike the bat / raven). The DLL base ctor clears its hit byte `+0x208`, but the shell Init pushes the shell's hit byte `+0xc0` before the DLL Init (sync phase 9), and the base shot ctor `0x82481d60` sets shell `+0xc0` = **1**; the update push / pull (phase 1) keeps it. So **the ghost's frame boxes are on in every state** (while its part is shown: the box walk skips hidden parts, so the blink frames have none), with the soul row values (flags 0x80003002, knock 100, power 6 .. 48, re-hit 60 f): it hurts every enemy it flies through, the chase only steers it at one. (Corrected the same day from a first reading "never hits", DLC_ENEMIES.md "Shell <-> DLL sync phases".)

## The ghost (init `0x83f11b38`, post-init `0x83f11d68`, pre-update `0x83f11e10`, update `0x83f11f78`)
- **Init**: part = **p_FCghost anim 0** looped, hidden, **palette row 1** (player owner); count 1 / 2 / 3 by rank (< 4 / < 8 / else; rank = level - 1; extra ghosts pushed by index 0 with the soul row values); `+0x2dc` = 0x4002 (= the phase-0 sync mask word read by DLL vt+0x534: the shell's phase-0 call `0x824901e8` copies only the bit-2 group (position / velocity / tile / gravity / airborne) and the 0x4000 group (frame-box mode bytes); DLC_ENEMIES.md "Shell <-> DLL sync phases"; read 2026-11-22). Post-init: side `+0x74` / flip as the bat, layer 5, depth 25000 + 0.001 x serial (`0x83f3162c`).
- **Pre-update**: as the bat, search range **210**.
- **Update** (removal -> state 4; ending -> `+0x365`):
  - **State 1 (setup)**: flip 2 / `+0x74` = -1 when the owner faces left (`+0x54` = 2), else flip 0 / +1; home H = owner point + (**-30** facing right / **+30** facing left, **-70**); position = H; speed floor `+0x344` = **70 + frand(0, 70)**; heading = angle to H; phase = (pi / count) x **1.7** x (index - 1); state 2.
  - **State 2 (cruise)**: search result handling as the bat; speed steps **0.5 per update** toward the floor; blink in 0.5 s (toggle every update); s = min(|H - position|, speed) + frand(-10, 10) x 0.2 + **10**; heading turns **0.03 rad per update** toward H; v = (cos h, sin h) x s; cooldown -= dt; 1-in-100 per update (rand(0, 100) == 0), ready, cooldown <= 0 -> search armed (range 210, same-room, owner reference). Locked with a non-zero target point -> speed = s, sub 0, **state 3**, cooldown **3 s**. Ending -> blink out -> state 4.
  - **State 3 (chase)**: sub 0: unlock; flip 2 when the target is to the left, else 0; dir = normalize(v); sub 1: flip by the sign of vx (vx <= 0 -> 2); heading turns 0.03 rad per update toward the target; speed += **2 per update** up to **80**; v = (cos h, sin h) x speed; reached (|target - position|^2 < **20**) or **3 s** -> sub 2: speed x= **0.95 per update**, v = dir x speed; below the floor -> state 2.
  - **State 4**: removed.
  - Past state 1: phase += dt; H = owner point + (**10 cos(phase)** +- 30, **20 sin(phase) - 50**).
- **Hit slots**: all stubs.
- **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x42) -> shell + DLL init `0x83f11b38`, post-init `0x83f11d68`, pre-update `0x83f11e10`, update `0x83f11f78`, angle helper `0x83f12920` (built 2026-11-21: SO-B2-21, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 2 / s; RB slot; guardian driver gates; level 1..9.
- [x] 3. Cast state: none (RB driver).
- [x] 4. Spawn: owner point + (-+30, -70), one ghost.
- [x] 5. Object state machine: cruise, 1 % / update search (210 px), slow chase up to 80 px/s for <= 3 s, brake x0.95, 3 s cooldown, blink in / out.
- [x] 6. Boxes: p_FCghost anim 0 frame boxes in every state while shown (hit byte from the shell, never switched), flags 0x80003002, knock 100.
- [x] 7. Damage: soul formula on package 4 row 6 (6 .. 48), re-hit 60 f.
- [x] 8. Effects and draw: palette row 1, depth 25000 + serial, blink in / out, flip by facing / vx.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: frame-based steps (0.5 / update, 0.03 rad, 2 / update, 0.95) not dt-scaled.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-21.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-21): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `r_ghost`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_SoulFCghost` (see enemies/DLL_FCghost.md b); vtable overrides Initialize / PostInitLoading / Update / UpdateParallel (no hit overrides: always hit-on, damage via the shell hit byte, as in 'Always hit-on'); matches the guardian ghost DLL (init / post-init / pre-update / update, angle helper); no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: PS3 `Shot_Dll_SoulFCghost` method names for the routines table; no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
