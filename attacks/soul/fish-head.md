# Fish Head (soulset DLC package 2 row 2, local 0x35)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 2 id 2: MP o2a 10, ATK o22 11 .. o24 88, cap o34 9, re-hit o2e 16 f, element o12 18 (bits 1, 4), knock o10 0. Game text: "Throw Fish Head's head.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-12**.

## Source: `dllshotPSfishhsoul` (registry (0, 0x35))
No dispatcher case -> registry `0x82486ab0(0, 0x35)` = `dllshotPSfishhsoul` (base `0x83b80000`, decompile `re/dllshotPSfishhsoul_decompiled.c`, vtable `0x83b81d50`; descriptor flags 0x8000010a, 10.0, 0.0), sprite list 0 = `data/shot/UB0F/p_ub0f.opd` (DLC package 2). The cast object is the host shell `0x8248e1c8` with the soul row values (flags **0x80000242** = 0x80000002 | element bits 1, 4 -> 0x40 | 0x200, knock 0; power `0x82533878(0, 0x35, owner, type)` 11 .. 88; re-hit 16 f), see [r-fireball.md](../spell/r-fireball.md) "Which flags hit" (the DLL adds no box records, so the shell's flags hit). Rank: the rank byte `+0x204` = soul level - 1 at the DLL Init (the shell Init pushes its type byte first: DLC_ENEMIES.md "Shell <-> DLL sync phases").

DLL helper slots used below (same base library in every soul DLL of this build, read from the stubs): part record (0x84 B, list `+0x268`): `+0x0c` colour (vt+0x2a0), `+0x18` layer (vt+0x2c0), `+0x30` flip (vt+0x298), `+0x38/+0x3c` scale (vt+0x2ac), `+0x50` rotation (vt+0x2b8, exe angle: positive = counter-clockwise on screen); vt+0x2d0(anim, list) adds a part; vt+0x19c hit on / off (`+0x208`); vt+0x1b0 byte `+0x20a` (cleared with the hit; = shell `+0x15b`, the element tile-hit effect `0x82482d38`: DLC_ENEMIES.md "Tile-hit effect byte", read 2026-11-22); vt+0x1c8 rank; probes `+0x230..+0x233` enabled, offsets vt+0xfc floor / 0x104 ceiling / 0x10c left / 0x114 right, results `+0x234` floor, `+0x238` ceiling, `+0x23c` left, `+0x240` right (the shell's probes, DLC_ENEMIES.md "Shot terrain probes"); vt+0x404(id, point, 0) = SE; vt+0x158 = removal.

## The head (init `0x83b91aa0`, update `0x83b91cc8`)
- **Init**: dir = +1 when the facing flag `+0x21c` is 0, else -1 (`+0x320`); v = (**149.85 dir, -269.73**) (`0x83bb10a0` / `0x83bb10a4`); rotation `+0x328` = 0; part = **p_ub0f anim 3** (vt+0x2d0(3, 0)), part byte `+0x2a` = 1, flip 2 when dir >= 0 (the art faces left), layer 5, **hit on**; all four probes on at **12 px** (floor (0, 12), ceiling (0, -12), left (-12, 0), right (12, 0)); **SE 0x1f** at the head. **Level 9** (rank 8 > 7): part scale **2.0** (vt+0x2ac), probes at **24 px**, vt+0x178(1) (byte `+0x206`).
- **Update** (skipped while vt+0x1c0 is set): gravity vy += **719.28 dt**, capped at **599.4** px/s, in every state; part rotation = `+0x328`, then `+0x328` += dir x **-6.276902** x dt (one turn in ~1 s, clockwise on screen facing right).
  - **State 0 (flight)**: life `+0x31c` += dt; after **5 s**: hit off, `+0x20a` off, state 2. A ceiling / left / right probe hit -> end (below) + **SE 0x72**. Else a floor probe hit while vy > 0 -> **SE 0x72**; the first time (`+0x32c` = 0) it **bounces**: v = (**119.88 dir, -209.79**); the second floor hit -> end.
  - **End** (`0x83b91f58`, only from state 0): hit off, `+0x20a` off, state 1.
  - **State 1**: v = (**89.91 dir, -59.94**) (a small hop), state 2.
  - **State 2 (fade)**: timer `+0x324` += dt; alpha = 255 x (1 - t) (colour 0xffffff00 + alpha); at **1 s** state 3 -> removed.
- **Hit slots** (vtable): vt+0x40 (an enemy guard region, flag 0x10) = `b 0x83b91f58` = end; tile vt+0x38, contact vt+0x44, attack vt+0x48 = stubs: it **pierces enemies** and breakable enemy shots, the walls are found by the probes only.
- **Rule 9 (reverse)**: the head has no hurt record (the DLL adds none, the shell has no HP for a player-owned soul): enemy attacks cannot break it.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: registry (0, 0x35) -> shell `0x8248e1c8` + DLL init `0x83b91aa0`, update `0x83b91cc8`, end `0x83b91f58` (vt+0x40) (built 2026-11-21: SO-B2-12, soma_souls_b2b_test).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9 (DLC package 2).
- [x] 3. Cast state: shared bullet-soul cast; no cast voice (local 0x35 not in the vt+0x45c table).
- [x] 4. Spawn: one head at the cast point, v (149.85 dir, -269.73).
- [x] 5. Object state machine: gravity 719.28 capped 599.4, one floor bounce (119.88 dir, -209.79), ends on the second floor hit / wall / ceiling / guard region / 5 s, hop (89.91 dir, -59.94), 1 s fade.
- [x] 6. Boxes: p_ub0f anim 3 frame boxes through the shell's frame-box walk in **scaled** mode (DLL vt+0x178(1) `0x83b91c00`: scaled with the sprite, axis-aligned, NOT turned with the head; gap pass 2, DLC_ENEMIES.md "Frame-box mode", SO-G5), flags 0x80000242, knock 0, hit on in state 0 only; pierces.
- [x] 7. Damage: soul formula on package 2 row 2 (11 .. 88), re-hit 16 f.
- [x] 8. Effects and draw: p_ub0f anim 3, spin -6.28 x dir rad/s, flip 2 facing right, layer 5, 1 s alpha fade.
- [x] 9. Sounds: SE 0x1f at the throw, SE 0x72 on each floor / wall / ceiling contact.
- [x] 10. Edge cases: independent of Soma after the cast (no owner path); level 9 doubles the head and its probes.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-12.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-12): test `godot/tests/characters/soma_souls_b2b_test.gd`, free test `soma_souls_b2b_free_test.gd`, render `godot/tests/tools/soma_souls_b2b_render.gd` (scene `fish_head`, both facings, level 1 / 9, looked at). Gaps: soma.md "Built notes SO-B2-11b .. 25".
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure, vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `Shot_Dll_PSfishhsoul` (soul half of the `PSfishh` shot DLL; the enemy side `DLL_PSfishh` / `Shot_Dll_PSfishhshot` is audited in enemies/DLL_PSfishh.md b: agrees, one muzzle-puff fix already built). `Initialize` 796 B = head init `0x83b91aa0` (velocity / rotation / probes / part, level-9 scale), `UpdateParallel` 1080 B = update `0x83b91cc8` (gravity, rotation, flight / bounce / fade states), `broken` 140 B = the end routine `0x83b91f58`, `updateDeadTimer` 176 B = the state 2 fade timer, `OnHitShild` 140 B = the shield contact, `OnDamage` / `OnHitVictim` / `OnHitObject` are 4-byte stubs (the tile end is the probe check inside `UpdateParallel`, as shipped), `GetResourcePath` / `GetOpdPath` / `GetDllInfo` = the p_ub0f sprite list. No PS3 state or child object the Xenon decompile lacks [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: names the states (`broken`, `updateDeadTimer`); no compiled data to read
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED value open
