# DLL_FCfishman (Extra Stage "Origins" fish man, name unknown) (`DLL_FCfishman`)

DLC enemy class (`DLL_*`), built 2026-11-08 (session dlc-fishman, Sonnet) from the DLL `Origins/dll/enemy/DLL_FCfishman.dll` (base `0x88900000`, PE `_scratch/dllpe/DLL_FCfishman.pe`, decompile `re/dllFCfishman_decompiled.c`, annotated `_scratch/dllann/FCfishman.c`; framework: [DLC_ENEMIES.md](../DLC_ENEMIES.md)). Stats row `DLL_FCfishman` in `EnemyParam04.dat`: bestiary picture 101, **HP 10, ATK 17, EXP 300** (CONFIRMED data), resists -10 / 0 / -10 / 50 / 100 / -100 / 0 / 0 / -100 / -100 / -100. In-game name unknown (DLC picture text not decoded). Zone-spawned: 3 zones on 00_10 (y 3371..3377, pools 3 / 5 / 5, x 3190..3555 / 3610..5091 / 5181..6100; N and H; not in Survival), the zone strip lies in the water band of the pits under the bridge (see "Placement"). Sprites `enemies_dlc/02/dll_fcfishman/fcfishman` (anims 0 `walk`, 1 `jump`, 2 `attack`, 3 `fire` (unused by the DLL), 4 `shibuki` = the splash drop), FCcommon anim 3 = death flame, FCcommon anims 1 / 2 = its fireball. Godot: `godot/enemies/dll_fcfishman/enemy_dll_fcfishman.gd` (`EnemyDllFcFishman` on `EnemyDllBase`, walker), `fishman_drop.gd` (`FishmanDrop`), shot `DllShotFireball`, test `tests/enemies/dll_fcfishman_test.gd` (48 checks), render `tests/tools/dll_fcfishman_render.gd`.

## Enemy checklist (2026-11-08)
- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: no set.dat param read (`+0x222` palette variant 0); Load / Init read; zone placement; **no spawn drop and no first-frame drop** (Load clears the event masks `+0x44a0` / `+0x44a4` and gravity `+0x229`); state 0 hides it
- [x] 3. State machine: states 0..7 read and built, every timing / speed / pick below
- [x] 4. Draw: anims, flips (art faces left, flip 2 when facing right), part 1 offset (0, -16) and layer 5, hidden / shown rules read; 2026-11-08: depth / layer / palette read from the part record (DLC_ENEMIES.md "Wrapper Load / draw / boxes / drop / removal"): layer 3, depth 10000, palette 0 **Applied in the code (`part_layer` / `part_depth` / palette row 0) and ticked 2026-11-09.**
- [x] 5. Boxes: flags `0x40000009` (hurt + contact) in states 1..5, `0x40000008` (contact only; part hidden = no boxes) in states 0 / 6; OPD frame boxes (host `0x82256b88`: anim 0 / 1 = (-5, -31, 11, 31), anim 2 = (-5, -27, 11, 27)); the body rect registered for the terrain resolve is the current-frame box of part 0 at that moment
- [x] 6. Shots: fireball (8, 0x17) = `dllshotFCfireball` (`DllShotFireball`), three spec builders; **breakable: yes** (spec flags `0x4000010a`, bit 3; `hurt_rect` + `take_player_hit` pop it, as bigbat / bonep / whitedra)
- [x] 7. Effects: splash drops (effect records `0x88912b08`, host consumer `0x82259bf0` read: `FishmanDrop`, frees itself after 1.0 s), death flame (FCcommon anim 3, child node, freed with the fish); fireball pop (frees itself)
- [x] 8. Hit and death: `vt+0x7c` -> `+0x44d6`, `vt+0x80` -> `+0x44d7` -> state 7 (flame, done at the anim end), Reset `0x88912c88` -> state 6
- [x] 9. Sounds: none (the DLL calls no sound callback; host generic hit / death sounds are the shared open item)
- [x] 10. Docs: this file, DLC_ENEMIES.md, FACTS.md; INFERRED items (tile bit 3 = water, zone drop to the floor, effect palette) have lines in ENEMY_ROUTINES.md
- [x] 11. Render looked at (`dll_fcfishman_render.gd`: hidden, rise through the bridge with the drops, Hard attack pose, landing, chase, shots, water re-entry, death flame; nothing left after 5 s) + effects-free tests
- [x] 12. Tests pass (`dll_fcfishman_test.gd` 48 checks; all `dll_*_test`, `stage_dlc_dll_load_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) "DLL enemies: terrain registration and the vt+0xa4 forward": wrapper vt+0xa4 `0x8225ab80` -> DLL vt+0x64 = `blr` and no fling requests (`+0x2d4`), so no part-contact hook; rect in `0x88911b58` (gravity 1), clear requests (vt+0x12c(1)) with gravity 0 in Load, `0x889119b0`, `0x88912630`, Update 0; Godot matches; nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Behaviour (CONFIRMED from the DLL listing unless tagged)
Fields: `+0x44c0` state, `+0x44c4` previous state, `+0x44c8` shoot phase, `+0x44cc` timer, `+0x44d0` dir (+1 / -1), `+0x44d4` entered, `+0x44d5` done, `+0x44d6` damaged, `+0x44d7` death, `+0x44d8` body rect registered, `+0x44dc` out-of-room timer, `+0x44e0 / +0x44e4` start point, `+0x44e8` Hard shot fired. Host probes: floor `+0x268` (0, 0), ceiling `+0x269` (0, -32), left / right wall `+0x26a / +0x26b` (-8, -16) / (8, -16), tile `+0x275` (0, -18) -> result byte `+0x274`; the tile test is **bit 3 of the tile type** (`(b << 32) >> 35 & 1`).
- **Load**: part 0 = anim 1 looped (`+0x66` = 1), part 1 = FCcommon anim 3, gravity off (`vt+0x28c(0)`), probes as above, hit flags `0x40000009`, event masks 0 (no spawn drop). **Init**: dir +1 / flip 2 when the facing vector x >= 0 else -1 / flip 0; part 1 at (0, -16), layer 5, hidden, random flip; `vt+0x12c(1)` (host probe lists cleared).
- **Update**: damaged flag zeroes `+0x44dc` (every state); damaged in state 2 -> state 3; death flag -> state 7.
- **0 wait (hidden)**: entry v = 0, anim 1, part hidden, gravity off, lists cleared, probes home, flags `0x40000008`, start = the point. Wakes (state 1) in the target's room with **128 < |dx| < 144 and |dy| < 160**.
- **1 jump out**: entry: face the target (x >= target: right), v = (0, -350), flags `0x40000009`. Every update `vy += 500 dt` (the DLL's own gravity; the host gravity is off). **Rising (vy < 0)**: the part is shown once, the first update the tile bit 3 under the (0, -18) probe is clear (so it stays hidden while that point is still in the water), with the 3 splash drops; **Hard only**: attack pose (anim 2) from vy > -100. **Falling (vy >= 0)**: **Hard only**: one fireball (spec `0x889129f0`, direction (dir, 1) = 45 degrees down-forward) at the start of the fall, jump pose (anim 1) again from vy > 100. Then: tile bit 3 set -> water (below); else, until the body rect is registered, wait for floor, ceiling and both wall probe results to be zero (the arc goes **through** the bridge: nothing collides while rising), then register the current frame box of part 0 (host lists, `EnemyTerrain.register_rect`), wall probes (-8, -14) / (8, -14), floor and ceiling slots off; then while airborne (`+0x43`) keep falling; landed: vy = 0, gravity on, face the target, state 3 or 4 (rand(0, 10000) < 5000 -> 3, else 4).
- **2 walk**: entry turns **round** (dir reversed), speed 60 (Hard 120), anim 0. Turns at the wall probe ahead. Water -> splash. Airborne -> 5. Same room as the target, |dx| < 128 and |dy| < 128 -> 3.
- **3 chase**: entry faces the target, speed 60 (Hard 120), timer 0, anim 0. Turns at walls. Water -> splash; airborne -> 5. Same room: `+0x44dc` = 0, else `+0x44dc += dt` (accumulates over the visits of state 3); when `+0x44dc` has passed 5 s -> state 2; otherwise after the timer > 1.0 s (Hard 0.5) -> state 4.
- **4 shoot**: entry v.x = 0, anim 2. Phase 0: 0.3 s; phase 1: the shot(s) and phase 2: 0.3 s, then state 3. Shot spec `0x889128b8`: velocity (0, 0) (the facing flag decides: 150 px/s level), start (x + 6 dir, y - 24); **Hard** adds a second one toward (dir, -0.5) (about 26.6 degrees up). Power = ATK (`vt+0x260`), flags `0x4000010a`.
- **5 fall**: entry v.x = 0, anim 1; water -> splash; landed -> state 3.
- **Water re-entry** (states 1 / 2 / 3 / 5 when the tile probe has bit 3): `vt+0x29c(1)` (host state reset request), **`vt+0x228(+0x1ec)`: HP := max HP (the fish heals fully)**, the splash records, state 6.
- **6 splash (hidden)**: entry v = 0, anim 1, part hidden, flags `0x40000008`, gravity off, lists cleared, probes home; position: when the previous state was 1 or 5 and the zone flag is set -> x = frand(zone x0, zone x1), y = the start y; else the start point. After > 3.0 s -> state 0.
- **7 death**: v = 0, part 0 hidden, flame shown (part 1), gravity and wall probes off; done at the flame's end.
- **Reset (`vt+0x144`, zone respawn)**: done / fired cleared, start = the new spot, dir from the facing, state 6.

## Placement (INFERRED)
The zone class rule (ENEMY_AI.md: random point in the zone rect, dropped to the floor below unless zone byte 10 is set) puts the fish on the pit floor at y 3392: the **(0, -18) probe point (y 3374) is then in the type 8 water row**, which is exactly why it is hidden and why it only shows once it has risen 14 px and the splash drops start at the surface (y - 16 = 3360 + 2). Tile types on 00_10: row 210 (y 3360..3375) = type 8 (107 tiles, only in the pits), row 211 = type 4 (168 tiles, deep water), row 212 = solid floor; the bridge (solid, y 3296) lies above many pits. So "tile bit 3 = water" is **INFERRED** (the value is CONFIRMED: `0x823c31d8` = the tile type byte), but the geometry fits every use: hidden under water, appears at the surface, dives back into water and heals. Landing on the bridge after a jump (the arc passes through it) is what the render shows.

## Shots
- **Fireball** (8, 0x17): see [DLC_ENEMIES.md](../DLC_ENEMIES.md) "Shot (8, 0x17)". Three spec builders: `0x889128b8` (shoot, level / Hard second), `0x889129f0` (Hard, falling, 45 degrees down). All carry flags `0x4000010a` (bit 3 = breakable, rule 9: **yes, breakable**; evidence = the spec word, the same descriptor bigbat / bonep / whitedra use; the vt+4 preload spec `0x88912800` has flags `0x40000042` but is a resource preload, never fired). Godot: `DllShotFireball.make(pos, v, left, atk, rng, 0x4000010a)` through the spawn hook (`track_shot`, damage list, breakable via `hurt_rect` / `take_player_hit`).

## Effects
- **Splash** (3 effect records per splash, `0x88912b08`, appended to the DLL vector `+0x17c` (0x58 B each) and consumed once by the host `0x82259bf0`): effect object `0x821e08c8`, sprite = the fish's own OPD (string `0x88901d5c`) **anim 4 `shibuki`**, layer 5, position (x, y - 16) of the fish, velocities (24, -250), (48, -120), (-48, -120) (table `0x88901dc0`), acceleration (0, 500) (static `0x8893147c`), life mode 4 with duration 1.0 s (`0x822338e0`: scale 1 -> 1, no fade), hold flag `+0x68` = 1 so the one-tick anim end does not end it; base update `0x822285a8` (`pos += v dt; v += a dt`); removed when the 1.0 s are over. Spawned when the fish first shows in the jump and on every water re-entry. Godot `FishmanDrop` (child of the stage, frees itself at 1.0 s; the palette of the effect is the fish OPD's row 0, INFERRED).
- **Death flame**: FCcommon anim 3 on part 1 at (0, -16), random flip (child node of the fish).

## Routines (checklist step 1)
DLL object 0x44ec bytes; vtable `0x88901df8` (`node tools/dll_vt.mjs _scratch/dllpe/DLL_FCfishman.pe 0x88900000 0x88901df8 320`).

| slot | role | function | Godot | status |
|---|---|---|---|---|
| factory | `Create(alloc, free)` | `0x889113f0` | `STATIC_CLASSES` / `CLASSES` | FAITHFUL |
| +0x4 | preload spec (8, 0x17) | `0x88912800` | - | n/a (host resource preload) |
| +0x8 | Load | `0x88911588` | `_load_state` | FAITHFUL |
| +0xc | Init | `0x889116d0` | `_init_state` | FAITHFUL (depth / palette not replicated) |
| +0x1c | Update | `0x88911828` | `EnemyDllBase._think` + `_run` | FAITHFUL |
| states | wait / jump / walk / chase / shoot / fall / splash | `0x889119b0` / `0x88911b58` / `0x88911fe8` / `0x88912200` / `0x88912450` / `0x88912548` / `0x88912630` | `_wait`, `_jump`, `_walk`, `_chase`, `_shoot`, `_fall`, `_splashed` | FAITHFUL |
| state 7 | death (inline in the Update) | `0x88911828` | `_dying` | FAITHFUL |
| shots | level / Hard second / falling | `0x889128b8` / `0x889129f0` | `_shoot_fire`, `_fire` | FAITHFUL |
| splash | effect records | `0x88912b08` | `_splash`, `FishmanDrop` | FAITHFUL (palette INFERRED) |
| +0x7c / +0x80 | damaged / death flags | `0x889127e0` / `0x889127f0` | `_on_hit_alive`, `_on_death` | FAITHFUL |
| +0x144 | Reset | `0x88912c88` | `_reset` | FAITHFUL |
| +0x148 | zone rect | `0x88910390` | `has_zone`, `zone_rect` | FAITHFUL |
| host | probes, body rect, resolve, effect consumer | exe `0x82252e88` / `0x82243b90` / `0x82243ea8` / `0x82259bf0` | `EnemyDllBase`, `EnemyTerrain` | FAITHFUL |

## Open (also in roadmap/M4/ENEMY_ROUTINES.md)
1. Tile type bit 3 = water is INFERRED (value and use CONFIRMED, meaning from the geometry).
2. Zone placement drop to the floor for this class (generic zone rule) and the effect palette of the drops (INFERRED).
3. Shared wrapper reads: palette row `+0x5c`, draw depth `+0x43fe`, part byte `+0x66`, the class byte `+0x4448` (set in states 0 / 6 / ctor, cleared in state 1; no reader found in the exe or the DLL), host hit / death sounds.
4. Fireball host responses (tile contact, player hit) INFERRED as for all (8, 0x17) users.
