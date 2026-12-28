# DLL_FCghost (Origins ghost, zone-spawned flier)
Built 2026-11-06 on `EnemyDllBase` (flier mode); source `DLL_FCghost.dll` (base `0x88180000`, decompile `re/dllFCghost_decompiled.c`): factory `0x881913f0` (object 0x44dc B), Load `0x88191580` (vt+0x8), Init `0x88191650` (vt+0xc), Update `0x88191798` (vt+0x1c), states `0x88191930` (blink) / `0x881919e0` (fly), wake test `0x88191cb8`, aim helpers `0x88191b28` (face) / `0x88191be8` (unit vector), damaged `0x88191dc8` (vt+0x7c), death request `0x88191dd8` (vt+0x80), Reset `0x88191de8` (vt+0x144), zone rect `0x88190398` (vt+0x148, stored, unused). Stats: EnemyParam04 row `DLL_FCghost` (bestiary picture 92): **HP 1, ATK 17, DEF 60, EXP 300**, no drops, element resist (25, 25, 25, -100, -100, -100, -100, 50) (CONFIRMED data, `tools/dlc_enemyparam.mjs`). Placed by 00_10 as 2 `zones[]` entries (generic zone class, [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Sprites `godot/assets/enemies_dlc/02/dll_fcghost/fcghost` (anim 0) + `fccommon` for the flame. Godot `godot/enemies/dll_fcghost/enemy_dll_fcghost.gd`, test `tests/enemies/dll_fcghost_test.gd` (17 checks), render `tests/tools/dll_fcghost_render.gd` (looked at: both facings, blink, flight, death flame, nothing left after 5 s).

## Behaviour (CONFIRMED from the DLL unless tagged)
- **Load**: part 0 anim 0 (own OPD), part 1 anim 3 of `FCcommon` (not looped); hit flags `vt+0x220(0x40001009)` = hurt + contact + **dark element** (0x1000, as the imp); `+0x44a0 / +0x44a4` event masks 0. **No** terrain probes, no gravity (`+0x229` never raised, no spawn drop), no walls: it flies through everything.
- **Init**: dir `+0x44cc` = +1 and part flip 0 when the host facing vector x >= 0, else -1 and flip 2 (so the art faces **right**); part 0 hidden, layer 5, depth `u16(+0x43fe) x 0.001 x 2` (host data), part 1 flip rand(0, 1000) < 500, `+0x4448 = 1`.
- **State 0 (wait, hidden)**: velocity 0; wakes when the target is in the same room (`+0x220 == +0x221`) and |dx| < 128, |dy| < 128 (`0x88191cb8`). A hit does **not** wake it (vt+0x7c only sets `+0x44d2`, which the Update clears).
- **State 1 (blink-in)**: turns to the target, then 1.0 s with part 0 toggling **every update** (first shown), then shown and state 2.
- **State 2 (fly)**: timer starts at 0.5 so the first heading is picked on the first update; every time it exceeds 0.5 s: velocity = **40 px/s (Hard 50)** x (unit vector to the target + rand(-0.1, 0.1) per component) (host float rand `+0x43f8`; no heading when exactly on the target), then turns to the target (dir by target x - x >= 0). Never ends; the generic zone class removes / respawns it.
- **State 3 (death)**: velocity 0, part 0 hidden, part 1 (FCcommon anim 3, **no offset**, flip random) shown, gravity off (vt+0x28c), removed when the flame ends. Reset: timer / done cleared, dir from the facing, state 0.
- Multi-player target list (`+0x448c`, FUN `0x88193850 / 0x881938c8 / 0x881937b8`): single player = the one record = `+0x9c`; the code is the same as FCbat / FCcrow.

## Shots (rule 9)
None: the DLL never pushes a shot spec and has no child objects (grep of the own code: no `+0x1c8` list use). Nothing to break.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (this doc: functions with addresses)
- [x] 2. Spawn: Init (dir / flip from the facing, part 0 hidden), zone spawn, no floor drop (verified: no `vt+0x28c(1)`, masks 0)
- [x] 3. State machine: 4 states read, every constant from the listing
- [x] 4. Draw: part 0 at the object point (pivot 0), art faces right (flip 2 when dir = -1), blink = visible toggle; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 5, depth 25000, palette 0
- [x] 5. Boxes: frame boxes of part 0 = hurt + contact, flags 0x40001009 (dark) from Load; 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots: none (rule 9: nothing to break)
- [x] 7. Effects: death flame only (FCcommon anim 3, frees itself)
- [x] 8. Hit and death: vt+0x7c no effect, vt+0x80 -> state 3, Reset
- [x] 9. Sounds: the DLL has none; 2026-11-08: CONFIRMED silent: the wrapper plays sound only in `0x82257310` (the consumer of the DLL's own SE / voice record vectors), the generic OnDeath `0x82247990` and the wrapper Think / Update play none, and this DLL pushes no record
- [x] 10. Docs: this file, FACTS.md; open items in ENEMY_ROUTINES.md
- [x] 11. Render looked at, effects free themselves (test: flame removed with the owner, nothing left)
- [x] 12. Tests pass
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; no lists, gravity 0 only (no effect); Godot: no lists; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. No INFERRED / INFERRED / GAP items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class `DLL_FCghost` (2026-12-11, vtable map + symbol index, Xenon decompile as the judge): **agrees, no fix.** Overrides: Initialize / PostInitLoading = Init `0x88191650` / Load `0x88191580`, PreUpdate (4-byte stub) = no spawn drop, UpdateParallel = Update `0x88191798`, OnDamage / OnDead (12 B flag setters) = vt+0x7c / vt+0x80 (`0x88191dc8` / `0x88191dd8`), **OnRebirth = Reset vt+0x144 `0x88191de8`** (built `_reset`), no SetCreateShotParamList (inherits the base: no shots). States 4 for 4 (PS3 stateWait / Appear / Move / Dead = Xenon 0 wait, 1 blink-in, 2 fly, 3 death); helpers: isTargetNear = wake test `0x88191cb8`, changeFlipToTarget = `0x88191b28`, getDirectionToTarget = unit vector `0x88191be8`, initHit = flags `0x40001009` (Xenon decompile line 160). **Rule 9**: no shots, no child objects (the PS3 `ShotGhost` in the EBOOT is the player's Puppet ghost shot, `dllshotsoulfcghost` is the player soul, neither is owned by this enemy); nothing to break
  - [x] c. More the demo can give for this file: **names only** (stateAppear / stateMove / getDirectionToTarget / isTargetNear); no values, no shader or compiled data
  - [x] d. none: no INFERRED items (step a), nothing to settle

Read against the original side by side 2026-12-27 (M8/06): all states `0x88191798..0x88191cb8` in the raw code: same as ours.

**Target lock (read and built 2026-12-28, CONFIRMED).** The wake-up (state 0 in `0x88191798`) stores the host target in `+0x44d8` and requests the player list; blink and flight follow this player, the host target replaces him only when he left the list. Of the 49 DLC enemy files FCbigbat, FCcrow, FCdeath, FCfranc, FCghost, FCmedusa, FCmummy, FuKetsugan and PSgaibon store a player; all nine do so in Godot now. Test `dll_fcghost_test`.
