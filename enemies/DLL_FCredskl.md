# DLL_FCredskl (Origins red skeleton, zone-spawned)
Built 2026-11-06 on `EnemyDllBase` (walker); source `DLL_FCredskl.dll` (decompile `re/dllFCredskl_decompiled.c`): factory `0x885913e8`, ctor `0x88592038`, Load `0x88591568`, Init `0x88591688`, spawn drop `0x88591760`, Update `0x885917b0`, pile state `0x885919d8`, active state `0x88591ae8`, direction setter `0x88591d68`, Reset `0x88591e08`. It has no sprite set of its own: it draws the FCskl OPD (`02/dll_fcskl/fcskl`: anim 3 "red skl" walk, 4 "red skl die", 5 "red skl fukkatu" = revive). Zone-spawned (10 zones in 00_10, generic zone class). HP / ATK / DEF from EnemyParam04. Host protocol: [DLC_ENEMIES.md](../DLC_ENEMIES.md). Tests `godot/tests/enemies/dll_fcredskl_test.gd` (23 checks), render `godot/tests/tools/dll_fcredskl_render.gd` (looked at).

## Behaviour (CONFIRMED from the DLL unless tagged)
- States (+0x44c0): **0 bone pile** (anim 5 held on its first frame = frame 5, no boxes), **1 revive** (anim 5 once, frames 5, 4, 3 = 26 ticks), **2 active**, **3 collapse** (anim 4 once = 107 ticks), **4 death**.
- Pile wakes (same room, `|dx| < 80`, `|dy| < 64`) -> revive -> active. Active: first hop at once (timer starts at the period), then hops toward the player: vx = 50 (Hard 100) x dir, vy 64 (host gravity), anim 3 played once at speed = vx x 0.02 (0.4 s = 20 px; Hard 0.2 s); between hops it stands still for 1.0 s (Hard 0.2 s). A wall probe (-8 / 8, -14) or no floor ahead (probe (dir x 4, 12)) turns it around and reverses vx. Not in the player's room for 5 s -> collapse -> pile.
- Death (HP 0): part 0 hidden, part 1 = anim 4 (the die frames, 6 + 10 + 91 ticks), the death spot (dir + position) is saved, the enemy is done when the anim ends. The zone then respawns it after its wait; the DLL **Reset** puts it back at the saved death spot in state 0 with the previous state 4, so the first pile update sends it straight to the revive: a killed red skeleton gets up again (V: "red skeleton revives").
- A damaged-alive hit only resets the unaware timer. Flags default 0x40000009; the pile frames have no box (not hittable).
## Shots
None (nothing to break).
## Open
- Body rect registration: Init sets flag +0x2af / +0x298 = 0: **READ 2026-11-09**: the short is an OPD FRAME number, the host `0x82243b08(this, 0)` registers box 0 of frame 0 of part 0 (-8, -32, 16, 32) as is (DLC_ENEMIES.md "Gravity default and the snap list"); the object rests at floor + 1 (y 641 on a floor row 640).
- Colour: the baked palette row 0 draws the walk frames purple like the skeleton; the host palette row per variant (part `+0x5c`) is unread. `+0x4448` (written 1 in states 3 / 4 / 0, 0 when active) has no reader found in the DLL (host read unknown).

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (this doc: functions with addresses)
- [x] 2. Spawn: Init (dir from the facing vector, flips, palette variant), Reset at the death spot, zone placement, base drop
- [x] 3. State machine: all 5 states read from the DLL (pile / revive / active hops / collapse / death), constants from the listing
- [x] 4. Draw: FCskl OPD anims 3 / 4 / 5, mirrored when facing right; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0 (the purple walk frames are the art)
- [x] 5. Boxes: frame boxes, flags 0x40000009; the registered body rect for the terrain resolve = box 0 of frame 0 as is (snap list, READ 2026-11-09; `register_snap_frame`)
- [x] 6. Shots and child objects: none
- [x] 7. Effects: none (the die frames are the death display)
- [x] 8. Hit and death: vt+0x7c resets the unaware timer, vt+0x80 -> state 4, Reset revives at the death spot
- [x] 9. Sounds: the DLL has none; 2026-11-08: CONFIRMED silent: the wrapper plays sound only in `0x82257310` (the consumer of the DLL's own SE / voice record vectors), the generic OnDeath `0x82247990` and the wrapper Think / Update play none, and this DLL pushes no record
- [x] 10. Docs: this file, FACTS.md; open items in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcredskl_render.gd`: pile, revive, hops both facings, death anim, Reset revive)
- [x] 12. Tests pass (`dll_fcredskl_test.gd`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init snap frame 0 (`+0x2af`), gravity Load 1; Godot `register_snap_frame` matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCredskl` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides map onto the Xenon routines: Initialize / PostInitLoading = Load `0x88591568` / Init `0x88591688`, PreUpdate = spawn drop `0x88591760`, UpdateParallel = Update `0x885917b0`, OnDamage / OnDead = vt+0x7c / vt+0x80, **OnRebirth (PS3 slot 82, 212 B) = Xenon vt+0x144 Reset `0x88591e08`** (the death-spot revive, built as `_reset`); no PS3 SetCreateShotParamList / SetInitParameter (= base no-ops; no shots). PS3 states BrokenWait / Rebirth / Wait / Move / Dead cover the Xenon states 0 pile / 1 revive / 2 active (stand 1.0 s = Wait, hop = Move) / 4 death; the Xenon collapse state 3 (anim 4 after 5 s out of the room, isTargetInMyRoom) has no separate PS3 function (the PS3 enum splits the work differently), the Xenon decompile defines it and Godot follows that; helpers isTargetNear (pile wake `|dx| < 80`, `|dy| < 64`), isFloorEnd / isTouchWall (turn), switchFlip, changeFlipToTarget (hop toward the player) match. No shots, no child objects (the die frames are the death display)
  - [x] c. More the demo can give for this file: **names only** (stateBrokenWait / stateRebirth / OnRebirth / isTargetInMyRoom) for the routines table; no values, no shader or compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason. Nothing INFERRED to settle (step a: none); the open palette row / `+0x4448` reader stay host-side (wrapper), untouched by the demo

Read against the original side by side 2026-12-27 (M8/06): all states `0x885917b0..0x88591e08` in the raw code: same as ours.
