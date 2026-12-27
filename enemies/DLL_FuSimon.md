# DLL_FuSimon "Skeleton Simon" (Extra Stage "The Legend of Fuma" whip skeleton) (`DLL_FuSimon`)

DLC enemy class (`DLL_*`), built 2026-11-06 from the DLL `The_Legend_of_Fuma/dll/enemy/DLL_FuSimon.dll` (base `0x88f00000`; decompile `re/dllFuSimon_decompiled.c`, annotated with `tools/dll_annot.mjs`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FuSimon` in `EnemyParam07.dat`: **HP 70, ATK 21, DEF 15, EXP 400**, bestiary picture 85 (CONFIRMED data). In-game name: unknown (no text decoded for the DLC pictures); the sprite folder is `DLL_sklsimon` (a skeleton in Simon Belmont's outfit with a whip). Placed by 00_11 (12 copies, set.dat param 0, flip 0 / 1). Sprites: `enemies_dlc/03/dll_sklsimon/sklsimon` (`p_sklsimon.opd`: 5 frames; anim 0 "walk" frames 0 / 1 at 14 ticks, anim 1 "muti" (whip) frames 2 / 3 / 4 at 11 / 10 / 9 ticks, frame 4 = 64 x 32 with the whip extended; art faces left) and the shared `dll_fumacom/fumacom` set for the death explosion. Godot: `godot/enemies/dll_fusimon/enemy_dll_fusimon.gd` (`EnemyDllFuSimon`, a ground walker on `EnemyDllBase`), test `tests/enemies/dll_fusimon_test.gd`, render `tests/tools/dll_fusimon_render.gd`.

## Enemy checklist (2026-11-06, Sonnet)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param (vt+0x10 default stub), no DLL spawn drop (event mask 0), Init (dir / flip from the facing vector, body rect from frame 0's box -> host terrain lists), host first-frame drop through the shared walker base
- [x] 3. State machine: 0 patrol / 1 approach / 2 whip / 3 death read from the DLL and built
- [x] 4. Draw: pivot (0, 0) = feet, anim 0 looped / anim 1 once by state, mirrored when facing right (art faces left); 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0
- [x] 5. Boxes: one OPD box per frame (frames 0..2 9 x 32, 3 9 x 30, 4 9 x 31) = hurt + contact, flags default `0x40000009`; the whip = a DLL region (OPD frame 4 only, corners (x + dir x 48, y - 22) / (x + dir x 8, y - 16), flags 0x400000c1 = elements 1 + 2, power `vt+0x260` = host ATK `+0xa8`, CONFIRMED 2026-11-08: the DLL never calls the setter `vt+0x230`, so it is the EnemyParam ATK); 2026-11-08: the host registration `0x82256b88` is read (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): OPD frame box moved by the part point and the sprite draw offset, none while the part is hidden, flags = part words `+0x3c` | `+0x40` | host flags (bit `0x80` = element 2)
- [x] 6. Shots and child objects: none except the death effect record; the whip is a hit region record, not an object (nothing to break, rule 9: no)
- [x] 7. Effects: death = effect record {fumacom anim 5 "boss bakuhatsu", layer 5, life mode 1, scale 1} at (x, y - 8), a stage effect that frees itself (tested)
- [x] 8. Hit and death: `+0x84` -> DLL `vt+0x7c` (flag `+0x44cf`, never read) and `+0x88` -> `vt+0x80` (flag `+0x44d0` -> state 3) CONFIRMED; 2026-11-08: the host never removes a set.dat DLL enemy (the request `+0x231` is the zone respawn reset `0x82257160`, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): after the death state the hidden object only idles, so `removed` (hidden, no boxes, no update) is the same on screen
- [x] 9. Sounds: none (the DLL pushes nothing into its sound lists)
- [x] 10. Docs: this file, FACTS.md; INFERRED / unread items have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fusimon_render.gd`: both facings, approach, whip extended, death explosion, nothing left after 5 s); effects-free test
- [x] 12. Tests pass (`dll_fusimon_test.gd` 23 checks, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; Init rect, gravity Load 1 / `0x88f11ed0` 0; Godot matches; nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. Open items:
    - whip power (state 2): shipped as built in the doc table (INFERRED; since CONFIRMED, see d)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees (2026-12-11, Sonnet). PS3 `DLL_FuSimon` self-overrides (slots 0/1 dtor, 3 Initialize, 4 PostInitLoading, 6 PreUpdate, 8 UpdateParallel, 11 Terminate, 32 OnDamage, 33 OnDead, 93 GetOpdPath, 308 ReleaseEnemy) map by Xenon slot N = PS3 N+1 onto the shipped vtable `0x88f01d98` (`tools/dll_vt.mjs`): +0x8 Load `0x88f11578` (Initialize), +0xc Init `0x88f11668` (PostInitLoading), +0x1c Think `0x88f11828` (UpdateParallel), +0x28 `0x88f11810` (Terminate; `ppcdis`: a tail call into vt+0x4cc, no state), +0x7c / +0x80 `0x88f12118` / `0x88f12128` (OnDamage / OnDead), +0x170 `0x88f114b8` (GetOpdPath, 2 paths). PS3 PreUpdate has no shipped body (Xenon +0x14 = `0x88f11820` = `blr`), PS3 has no Update / SetCreateShotParamList override, matching the shipped class having no shots (rule 9: none). Godot `enemy_dll_fusimon.gd` builds every shipped override (Load, Init, Think + 4 states, flags); no missing branch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the six overrides above carry real C++ names; the state functions are DLL-internal and unnamed in the vtable map). No shader / data in this class, nothing more to take.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: whip power (`vt+0x260` = host ATK `+0xa8`, the DLL never calls the setter `vt+0x230`) is CONFIRMED from the Xenon DLL + host (step 5, 2026-11-08); the "INFERRED" tag in step a / the routines table is stale and now reads CONFIRMED. Still INFERRED: the Godot `removed = true` after the death state (the host never removes a set.dat DLL enemy; same on screen); the demo cannot settle it (no Xenon-agreeing PS3 body).

## Behaviour (CONFIRMED from the DLL unless tagged; units px, seconds)
Speed 40 (Hard 64). Walker on the host base resolve (gravity on in Load).
- **Load `0x88f11578`**: wall probes (-10, -14) / (10, -14), floor probe (dir x 10, 4) (set with the direction by `0x88f12040`), event masks 0, gravity on. No ceiling probe.
- **Direction setter `0x88f12040`**: dir >= 0 -> dir +1, part flip 2 (mirrored); else dir -1, flip 0; the floor probe follows.
- **In-range test `0x88f120a0`**: same room as the target and |tx - x| < 128 and -80 < ty - y < 80.
- **Think `0x88f11828`**: done -> nothing. Death flag -> state 3. The damaged-alive flag is stored and ignored. Then the state function.
- **State 0 patrol `0x88f118b0`**: entry anim 0 looped, v.x = dir x speed. Each update: the wall probe on the motion side hit or no ground at the floor probe -> turn (dir flips, v.x = dir x speed). In range -> whip cooldown = 0.8 (ready), state 1.
- **State 1 approach `0x88f11a08`**: entry anim 0, dir toward the player, v.x = dir x speed, clock 0, lost timer 0. Each update: in range -> lost = 0, else lost += dt and > 5 s -> state 0. clock += dt, v.x = dir x speed; every 0.5 s (clock > 0.5, carried) if the player is behind (dx x dir <= 0): turn toward it and v.x = 0. Wall / ledge -> v.x = 0. Cooldown < 0.8 -> += dt and return. Else if the player is ahead (dx x dir > 0), |dx| < 80 and |dy| < 80: cooldown 0, v.x = 0, state 2.
- **State 2 whip `0x88f11cd8`**: entry anim 1 once, v.x = 0 (the entry update does nothing else). Each update: lost timer as in state 1 (-> state 0 after 5 s out of range); while the part's current OPD frame is 4: the attack region (40 x 6 in front of the hand) is pushed; when the anim has ended -> state 1. The whip lasts 30 ticks (0.5 s), the region the last 9 (0.15 s).
- **State 3 death `0x88f11ed0`**: v = 0, part hidden, gravity and the probes off, effect record at (x, y - 8), done.

## Routines (checklist step 1)
DLL object 0x44e0 bytes; vtable `0x88f01d98` (own overrides read with `tools/dll_vt.mjs _scratch/dllpe2/DLL_FuSimon.pe 88f00000 88f01d98`); strings: list 0 `data/enemy/DLL_sklsimon/p_sklsimon.opd`, list 1 fumacom.

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)`, name "DLL_FuSimon" | `0x88f113f0` | `STATIC_CLASSES` | FAITHFUL |
| +0x8 | Load: probes, gravity | `0x88f11578` | `_load_state` | FAITHFUL |
| +0xc | Init: dir, body rect | `0x88f11668` | `_init_state` | FAITHFUL (depth / layer / palette from the part record, 2026-11-08) |
| +0x1c | Think | `0x88f11828` | `EnemyDllBase._think` + `_run` | FAITHFUL |
| states 0 / 1 / 2 / 3 | patrol / approach / whip / death | `0x88f118b0` / `0x88f11a08` / `0x88f11cd8` / `0x88f11ed0` | `_patrol`, `_approach`, `_whipping`, `_dying` | FAITHFUL (whip power CONFIRMED = host ATK) |
| helpers | direction setter, in-range test | `0x88f12040`, `0x88f120a0` | `_set_dir`, `_in_range` | FAITHFUL |
| +0x7c / +0x80 | damaged-alive / death flags | `0x88f12118` / `0x88f12128` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| host | wrapper class `0x821e1960`, effect spawner `0x82259bf0` | exe | `EnemyDllBase`, `spawn_effect` | read in outline (DLC_ENEMIES.md) |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. (Closed 2026-11-08: whip power `vt+0x260` = host ATK `+0xa8`; the float `vt+0x254` = host `+0x208` re-hit time; removal, draw depth / palette row and the host box registration closed too, DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal".)

Read against the original side by side 2026-12-27 (M8/06): all states `0x88f118b0..0x88f11ed0` in the raw code: same as ours.
