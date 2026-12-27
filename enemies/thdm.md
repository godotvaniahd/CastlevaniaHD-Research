# Thunder Demon (`thdm`)

Enemy class from the exe's spawner table (factory `0x8235ed38`, ctor `0x8235e970`, vtable `0x821e5238`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`, read by range `0x8235e890..0x82363cd0` and `0x824fd480..0x824fe470`) of the ctor, Load `0x8235ed88`, Init `0x8235eff8`, hit `0x8235f2d8`, driver `0x8235f410`, Aux `0x8235f470` / `0x8235f868`, Think `0x8235f9f0`, OnDeath `0x8235fdf8`, boxes `0x8235fe98`, touch `0x82360348`, spring `0x823604a8`, the 17 state functions `0x82360638..0x82362420`, the helpers `0x823625e0` / `0x823626b0` / `0x823627f0` / `0x82362910` / `0x823629e8`, the arc spawner `0x82362b28` and its effect class (`0x82362e08`, `0x82363098..0x82363c08`), Charlotte's Thunderbolt (`0x824fd480`, `0x824fd638`, `0x824fd988`, `0x824fe3b8`, `0x824fe418`); `ppcd.py` listings where the decompile lost lanes or labels (the wake state `0x823607e8`, the kick `0x82361770`, the death request `0x8235fe38`, the segment count `0x8235e890`, the static init `0x827e3688..0x827e37b0`); constants from the PE (2026-11-07, Opus). The class is the **Fire Demon's code shape** ([frdm.md](frdm.md): same fields, same draw `0x8231d0e8`, same jnt anim use, same husk) with its own values, a different shot and lightning arcs in place of the flame puffs. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md). Godot: `godot/enemies/thunder_demon/enemy_thunder_demon.gd` (`EnemyThunderDemon`), `thunder_demon_bolt.gd` (`ThunderDemonBolt`), `thunder_demon_arc.gd` (`ThunderDemonArc`); test `tests/enemies/thdm_exe_test.gd`; render `tests/tools/thdm_render.gd`. Not seen in play.

So it behaves **roughly like the exe** (a hovering demon that dives at the player or shoots), but none of its values match the exe springs / timers; nothing was taken from it.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-07 coverage table below)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-07: param byte = hidden start; jnt object, wings, husk; no random wing phase (unlike frdm); attack wait 3 / Hard 1.5 s; floats, no floor drop; facing from the set.dat flag; no sound group; placed on 00_08 (3, probe: not skipped))
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-07: all 17 states read and built (the old "hover -> cast -> movement chain" reading was wrong: `0x82360b58` is the appear state); wake and kick accel from the listing; net client states not built (offline), as frdm) (net client states = M5)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-07: jnt2 `j_thdm.jnt2` by its OPD pivots (the "magnet" `0x823cecc0` is the jnt object), wings behind, appear alpha on the 15 drawn joints + wings, husk burn-away by the shared draw; OPD anim 2 "thander" is not played by any thdm routine)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-07: sensor +-50, body rect x +-16 / y -26..+39, pts8 halves 0x40000009 (0x40000008 in appear), power ATK, none in hidden idle / dying)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-07: Charlotte's Thunderbolt made at the approach, released at 150 px/s; **not breakable** (no bit 8); ends on a player contact; arcs have no box)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-07: lightning arc effect `0x82362e08` (polyline rebuilt every 0.05 s, drift 500, 2-layer draw, 0.1 s + 0.2 s fade) every 0.04 s in appear, death and the husk's first second; frees itself (test); unread: sprite flag `+0x8c` / effect `+0x5b` blend meaning, as frdm) (`+0x8c` = 1 = additive, read 2026-11-08; roadmap ENEMY_ROUTINES.md "Fire Demon" [RE] for `+0x5b`)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-07: idle wake on a player hit, death request listing, death 1.5 s + husk 3 s with arcs for 1 s, removal; GAP: attacker identity, as frdm)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-07: 0xd0 wing, 0xd1 kick, 0xd4 death, 0xd5 appear; the bolt's 0x81 / 0x7f; no other caller in the class)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-07)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-07: `thdm_render.gd`: 12 jnt anims in both facings, appear with arcs, bolt, kick, death arcs, husk burn, "left: 0" 6.7 s after; looked at by the author; `thdm_exe_test` "arcs free themselves", "the bolt ends by itself")
- [x] 12. Tests pass (2026-11-07: `thdm_exe_test` 0 fails, `all_enemy_sprites_test`, `chapter2_spawn_drop_test`, `enemy_first_frame_place_test`, `enemy_flip_test`, `fire_demon_test`, `sedm_exe_test`)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus; ENEMY_AI row thdm): **no probes** (blx of `0x82243ac0` / `0x82243a78` / `0x82243b08` / `0x82243b90`: no call site in the class; scan: no `+0x125` / `+0x114` / `+0x1a8` / `+0x1ac` / `+0x1b0` store), so `+0x125` stays 0 from the base ctor: the base collision `0x82243ea8` never runs and there is no first-frame drop; no `+0x11d` write; own vt+0x10 `0x8235f410` calls the base driver `0x82240cb0`; base mover / Tick; vt+0xa4 = stub `0x825f4170`; one terrain query: the notice line `0x823629e8` (ray mode 3 `0x823c37d0` from the eye point, already built as `hit.ray_cast(.., 3)`). Matches, no change.
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / unread items and what we ship: (1) the attacker identity of the wake (Godot: the base target; a GAP shared with frdm); (2) the net client states / sync: NOT BUILT (online); (3) the other callers of the bolt's vt+0x6c `0x824fe388` (read 2026-12-24: none can reach it); (4) the bolt passes through tiles (the base tile test is gated off, CONFIRMED from the listing); (5) the OPD anim 2 "thander" is not played (read); (6) the sprite / effect blend flag meaning (since read: `+0x8c` = 1 additive, built). No INFERRED value used.
  - [x] b. Cross-checked against the PS3 classes `Thdm`, `ShotThuBol`, `Effect::TwoPointsThunder` (vtable map + ELF call lists): **agrees, no fix**. `Thdm` own overrides vs Xenon vtable `0x821e5238` (Xenon N = PS3 N+1): 3 `Initialize` (676 B; `MagicJoint::Initialize`, `AddPattern` x2, `GameWork::IsHardMode`) = +0x08 load (attack delay 3.0 / 1.5 s Hard); 4 `Terminate`; 5 `PreUpdate` = +0x10 driver; 10 `Draw` = +0x24; 13 `OnHitCallback` (504) = +0x30 (wake on a hit); 20 `SetInitParameter` = +0x4c param; 23 `Dead` = +0x58; 27 `PostInitLoading` = +0x68 Init; 28 `Update` (1000: `ShotThuBol::ShotThuBol`, `ShotThuBol::Fire`, `GetObject` x2) = +0x6c Aux (bolt make / release); 29 `UpdateParallel` = +0x70 Think; 33 = +0x80 net; 35 `OnDead` = +0x88; 40 `SetHitRect` (2272) = +0x9c. No `OnDamage`, no `SetBGColPoint*` (no probes, as step 13). Tasks as the Sea Demon plus `AddThunder`: `TaskApeear`, `TaskDeadFire`, `TaskDeadDisappear` each call `AddThunder` (the arcs: appear, death and the husk's first second); `AddThunder` (1192 B) = `RandFloatRange` x4 (two ends, each (frand(-40, 40), frand(-40, 40))), `Effect::TwoPointsThunder(VECTOR2, VECTOR2, int)` and **`Effect::OpdBase::SetBlendMode(BLEND_MODE)`**: the arc is blend-mode set, matching the additive `ThunderDemonArc` (Godot `thunder_demon_arc.gd:64`, `BLEND_ADD`, CONFIRMED 2026-11-08 from the exe sprite `+0x8c`). The bolt: `ShotThuBol` = Charlotte's Thunderbolt (Xenon vtable `0x821ed868`): own overrides `OnHitCallback` (124 B via `ENEMY::UTILITY::IsHit` = the filter `0x8224fdd0`) = +0x30 `0x824fe3b8`, `OnHitObject` (40) = +0x6c `0x824fe388`, `UpdateParallel` (2256) = +0x68 `0x824fd988`, `OnDamage` (100) = +0x84 `0x824fe418`; Xenon hit slots +0x7c / +0x80 / +0x88 = stub `0x825f4170`; `UpdateParallel` makes no `Hit::Manager` tile call (only `OPDAnimeData::SetAnime` x6, `PlayPos` x2 = SE 0x81 / 0x7f, `ShowEffect` x2): the bolt does not test tiles, as the doc. No bit 8 (init flags only from the builder) so rule 9 "not breakable" stands (the `OnDamage` is the end-on-player-contact reaction, as traced). No p_com00 spark and no part `vt+0xb8` / `vt+0xec` write in the class. Not checked: the PS3 task bodies and `ShotThuBol::ShowEffect`.
  - [x] c. more from the demo: names (`AddThunder`, `UpDown`, `CalcRelationWithTarget`, `Task*`, `ShotThuBol` = the Thunderbolt incl. `ShowEffect`, `Effect::TwoPointsThunder`), the PS3 slot name `OnHitObject` for the bolt's untraced vt+0x6c. No shader / data.
  - [x] d. INFERRED items the demo cannot settle: the wake's attacker identity (`Thdm::OnHitCallback` calls `Enemy::GetHitPlayerHandle`, so the PS3 takes the hit player's handle; Xenon `0x82248c48` resolves the attacker: Godot's base target equals it offline), the net states, the bolt's other vt+0x6c callers (name only). Newly CONFIRMED by the PS3 call list: the arc blend is set explicitly (`SetBlendMode`). No FACTS.md change.

Result: **12 ticked** (2026-11-07). Remaining gaps (shared with frdm; ENEMY_ROUTINES.md "Thunder Demon"): the attacker identity of the wake, the net client states, the two other vt+0x6c callers of the bolt.

## Class (CONFIRMED)
- EnemyParam row 41: HP **44**, ATK **18** (`o0e`), name "Thunder Demon". `j_thdm.jnt2` (path `0x821e5208`): 27 joints, 15 drawn, 12 anims, 7 pts8, 16 poses (same layout as frdm / sedm). `p_thdm00.opd`: OPD anims 0 `wings` (frames 15..26, 5 ticks each = 1 s), 1 (17 / 27, the flicker), 2 `thander` (31..33, not played by the class); frame 30 = the husk. Object size 0xf468.
- Fields (as frdm): state function pointer `+0xf430`, enter flag `+0xf434`, timer `+0xf3bc`, jnt object `+0xf3a8` (class `0x823cecc0`, JNT2.md; the old "magnet" name was wrong), set.dat param byte `+0xf3a4`, facing `+0xf3c0`, acceleration `+0xf3c4`, speed cap `+0xf3cc`, attack wait `+0xf3d0`, bob `+0xf3d8`, wing time `+0xf3dc`, target `+0xf3e0`, touch flag `+0xf3e9`, parity `+0xf3e4`, offsets `+0xf438` / `+0xf440` / `+0xf450`, kick point `+0xf448`, bolt handle `+0xf458`, bolt make / release `+0xf45c` / `+0xf45d`, arc timer `+0xf460`, husk mode `+0xf464`, wing SE latch `+0xf465`, eye point `+0xf37c`.
- Points (static init `0x827e3688..0x827e37b0`, the same VMX lane build as frdm / sedm): body point = position + **(0, -40)** (`0x82921310`), wings / husk + **(0, -5)** (`0x82921300` / `0x82921308`); `0x82921318` = **-100**, `0x8292131c` = **100**, `0x82921320` = 2 pi x 0.0833333 (the bob phase).

## Spawn (step 2)
- Param `0x82360488` (shared): `+0xf3a4` = (byte != 0) = hidden start. Godot reads `enemyParam` from set.dat.
- **Load `0x8235ed88`**: base load; jnt object (0xe0) from `j_thdm.jnt2` at (int(x + 0.5), int(y + 0.5)), scale 1, depth = id x 0.001, anim 0 loop; husk part = frame 30 (`0x82242c88(this, 0x1e)`); first state `0x82360638`; `p_ram04.opd` asked (`0x82242da0`, the arc sprite); attack wait `+0xf3d0` = **3.0 s**, **1.5 s** with the save's Hard flag (`+0xfc4`). **No random wing phase** (listing: no RNG call; frdm's load has frand(0, 1 s)): `+0xf3dc` = 0 from the ctor. CONFIRMED.
- **Init `0x8235eff8`**: wings depth jnt - 0.001, anim 0 from `+0xf3dc`, placed at (0, -5) + (0, -40); husk depth jnt + 0.001, layer 5, placed, hidden; param != 0 hides the wings and the jnt; the jnt at the body point + bob; facing `0x8234eeb8(+0x78)` (set.dat flag). Floats: no floor probe, no drop. Sound group: none (SEs by id). Godot `StageObjects.STATIC_CLASSES["thdm"]`; probe 00_08: thdm00 3, not skipped.

## State machine (step 3, CONFIRMED)
Think `0x8235f9f0`: dying (`+0x1d2`) -> vt+0x58 each update; acceleration = 0; a lost target (`0x8245cd58(+0xf3e0)` == 0) outside setup / idle / hidden / appear and not dying -> visible idle with v = 0; jnt placed at the body point + bob (rounded); touch test `0x82360348`; the state function; jnt tick; **v += a dt, |v| capped at `+0xf3cc`**. A transition writes the pointer, timer 0 and the enter flag; the entry runs on the state's next call. Spring `0x823604a8(a, b, goal)`: **acc += (goal - body) a, acc -= v b**. Player point `0x823627f0` -> `0x82448730` (the locked player's body centre). Tail `0x823626b0` ("wings" below): wing time from the wing sprite, bob = (1 - sin(time / 1 s x 2 pi + 2 pi / 12 + pi / 2)) x **3**, SE **0xd0** once per cycle when the time passes **0.33 s**.

| exe state | Godot | what |
|---|---|---|
| `0x82360638` | `S_SETUP` | jnt layer 5, wings layer 5, room id at the body stored; idle or hidden (param), run at once |
| `0x823608f0` | `S_IDLE` | entry: jnt anim 0 loop, jnt + wings shown. Target = base target; **notice** `0x823629e8`: abs dx and abs dy < **150** (`0x821c4468`) and (same room `0x82362910` or a clear line from the eye point, `0x823c37d0` mode 3) -> wake. Wings |
| `0x82360a50` | `S_HIDDEN` | the same notice; nothing drawn, no boxes, no wings |
| `0x823607e8` (listing) | `S_WAKE` | if t < 1 - `+0xf3fc` (net, 0 offline): t += dt; else `+0xf3fc` = 0 and -> appear when `+0xf3e8` == 0 and param, else hover. Wings when `+0xf3e8` or no param (`+0xf3e8` is written only by the ctor and the net code: 0 offline) |
| `0x82360b58` | `S_APPEAR` | entry: jnt anim 0 loop, **SE 0xd5**, shown, arc timer 0. Arcs every **0.04 s** (`0x821d5368`); if t >= **2.0**: colour 0xffffffff on the 15 drawn joints (`0x821d84a0`) and the wings, -> hover; else t += dt, alpha int(t x 0.5 x 255). Wings |
| `0x82360df8` | `S_HOVER` | entry: jnt anim 0, wings anim 0 resumed at `+0xf3dc`, cap **300** (`0x821d9470`), face, offset (-dir x frand(**55, 85**), frand(**-85, -55**)). Body: t += dt, face, spring (**6, 3**) to player + offset; t > `+0xf3d0` and within **30** px -> pick `0x823625e0`: **(r >> 3) % 5 < 2** -> rise, else approach. Wings |
| `0x82361098` | `S_RISE` | entry: RNG bit 3 clear -> brake at once; else jnt anim 1 loop, cap 300, vy = **-100**, offset (dir x frand(55, 85), frand(**-115, -85**)). Body: face, spring (**3, 1.5**); within **40** px -> brake. Wings |
| `0x823613d8` | `S_BRAKE` | a = v x **-5** (`0x821f9130`); speed < **10** -> wind-up. Wings |
| `0x82361510` | `S_WINDUP` | entry: jnt anim 3 once, cap **100**, kick point = player point, v = normalize(player - body) x **-100**. Body: a = normalize(v) x -100; t >= **1.0** -> kick. Wings |
| `0x82361770` | `S_KICK` | entry: jnt anim 4 once, wings anim 1, **SE 0xd1**, cap **600**. Body: d = kick point - body; d.x x dir <= 0: a = v x **-3** and speed < **40** -> hover; else a = normalize(d) x **1000** (listing `0x823618dc` = `0x821f8ff0`; the decompile reads -45, a lost lane). No wings |
| `0x82361a60` | `S_APPROACH` | entry: jnt anim 2 loop, cap 300, ox = frand(**40, 65**), oy = frand(**-10, 10**), **bolt make flag `+0xf45c`**. Body: face, spring (**6, 3**) to player + (-dir x ox, oy); length(goal - body) < **15** -> aim. Wings |
| `0x82361d00` | `S_AIM` | jnt anim 7 once; a = v x **-6** (`0x821f9360`); t > **0.4** -> hold. Wings |
| `0x82361e60` | `S_HOLD` | jnt anim 8 loop; a = v x -6; t >= **0.1** (tested before the step) -> shoot. Wings |
| `0x82361fc0` | `S_SHOOT` | entry: jnt anim 9 once, **bolt release flag `+0xf45d`**, vx = dir x **-0.0** (stopped: no recoil; frdm has -100). a = v x -6; t > **0.3** -> recover. Wings |
| `0x82362148` | `S_RECOVER` | jnt anim 10 once; a = v x -6; t > **1.0** -> hover. Wings |
| `0x823622a0` | `S_DEATH` | see Hit and death |
| `0x82362420` | `S_HUSK` | see Hit and death |
- Net sync `0x8234f278` and the client branch (`0x8235f868`, timer offset `+0xf3fc`, the forced wake) are not built (offline), as frdm / sedm.

## Draw (step 4)
- Shared draw `0x8231d0e8` (frdm.md "Draw"): the wings part, then the jnt (`0x823d01a0`, frames by their OPD pivots, `JntPlayer.use_pivot`); husk mode (`+0xf464`) draws only the husk's 1 x 2 grid burn-away (`FireDemonHusk`). Mirror: the art faces left; dir >= 0 sets the part flip and the jnt flip bit. Depths: wings jnt - 0.001, husk jnt + 0.001, arcs jnt + 10.001.

## Boxes (step 5, `0x8235fe98`, `0x82360348`)
- Registered every update when the jnt is ready, not dying and not in hidden idle: **sensor** +-**50** about the jnt point (0x40000000, `+0xf3ec`); with `+0xf3e9` clear the **body rect x +-16, y -26..+39** (0x40000008, `+0x1c4`; `0x821f89f0` = 16, `0x821f9050` = 26, `0x821f98b0` = 39); with it set half of the 7 pts8 records (`0x823cf090`, index parity `+0xf3e4`, toggled each update) as **0x40000009**, **0x40000008 in the appear state**, power ATK `+0xa8`. `+0xf3e9` (`0x82360348`): the sensor holds any player's body, guard region or attack region (swing or shot) in it (pair test `0x823c4ec8`; ENEMY_AI.md "Touch switch"); an accepted hit on a registered box holds it for that update (`EnemyBase.touch_switch`, 2026-12-24). Godot `_register`, `_touch_test`.

## Shots (step 6, rule 9)
- **Charlotte's Thunderbolt** (`0x824fd480`, vtable `0x821ed868`, `p_ram05`, [attacks/spell/thunderbolt.md](../attacks/spell/thunderbolt.md)). Aux `0x8235f470`: on `+0xf45c` (approach entry) it removes a previous handle, makes the object at the body point + (dir x **4**, 0) with direction (dir, 0) and type 0 (`+0x9e` = 0: duration 0.5 s), depth jnt + 0.001, keeps the handle; an enemy owner sets the hold byte `+0x3d4` (ctor, owner flags), so the object stays in its state 0 (setup `0x824fd638` hid its parts; no box) and raises `+0x3d5`. On `+0xf45d` (shoot entry) it writes the start `+0x39c` = body point + (dir x 4, 0), the direction `+0x394` = (dir, 0), the speed `+0x3b0` = **150** (`0x821c4468`) and, with `+0x3d5`, state 1; then Charlotte's update runs: parts shown, SE **0x81**, anim 0; after anim 0 and 0.1 s the ball (anim 1, frame boxes 44 x 44), speed 150 minus **100 / (2 x 0.5)** per s (the rate uses the constant 100 `0x821c4464`), SE **0x7f** every 10 frames; after 0.5 s anim 2 (no box), speed x 30 dt per frame, fade, removed. The destructor `0x8235ec28` removes a held bolt. Godot `ThunderDemonBolt.launch` at the release (equivalent: the held object draws and hits nothing).
- Damage = owner ATK (`0x82533878`, enemy owner, frdm.md); flags `+0xb0` = `0x82533088(8, 0xd, ..)`: learning row 13 `o0c` = 32 -> element hit flag **0x400**.
- **Breakable (rule 9): no.** The class's only `+0xb0` write is that builder call (`scan.py` over `0x824fd3e8..0x824fe390`: one `stw r3,0xb0` at `0x824fd764`), which never yields bit 8 (SHOT_FLAGS.md). Test "bolt: no bit 8, not breakable".
- Player contact: after-hit `0x824fe3b8` -> (filter `0x8224fdd0`, a player is type 2) vt+0x84 `0x824fe418`: in the fly state 3, vx x -0.5 (overwritten next update) and state 4 = the end (`on_player_hit`). Tiles: the base shot ctor sets `+0x15e` = 0 and no thunderbolt routine sets it, so the base tile test (`0x82482ac0`, gated by `+0x15e`) never runs and the bolt passes through tiles; vt+0x6c `0x824fe388` (contact types 2 / 3 end state 3) is never reached (read 2026-12-24, "Thunderbolt contact callers" at the end); the PS3 names that slot `ShotThuBol::OnHitObject(unsigned char)` (40 B), so the callers are very likely the base shot's hit-object dispatch (INFERRED, PS3 name only).
- The arcs have no box.

## Effects (step 7)
- **Lightning arc** (`0x82362b28` -> effect object `0x82362e08`, 0xb8 bytes, vtable `0x821e52e8`, base effect `0x822334a8` with `p_ram04.opd`), one per **0.04 s** in appear, death and the husk's first second. Spawner: two ends, each the body point + (frand(**-40, 40**), frand(-40, 40)); depth jnt + 10.001; layer 5; life **0.1 s** (`+0x98`), fade **0.2 s** (`+0x8c`, `+0x88` = 1), drift **500** (`+0x74`), segments n = **max(2, int(length / 20 + 0.5) + 1)** (`0x8235e890`, listing: f1 = 20 kept across the length call). Effect: polyline start -> end with the n - 1 inner points on the line pushed sideways by frand(**-10, 10**) (`+0x70`), rebuilt every **0.05 s** (`+0x9c`) while alive; inner points drift (sin a, cos a) x 500 with a = frand(-6 pi, 6 pi); each point after the first draws a segment toward the previous point with ram04 frame **14 + rand % 5** (byte table `0x821d85e0`, re-picked each update), x scale = length / **29** (`0x821dfcf0`), twice: blue glow 0x8080ff, y scale 2 + 0.5 f, alpha (1 - f) x **153**, then the white core, y scale 1 + 0.5 f (`+0x78` / `+0x7c` = 1 / 1.5), alpha (1 - f) x 255 (f = the fade 0..1). Godot `ThunderDemonArc` (frees itself, test). Blend: the spawner's sprite `+0x8c` = 1 (effect `+0x5b` = 1) = sprite blend mode 1 = **additive** (CONFIRMED 2026-11-08, EFFECTS.md "Blend modes"; Godot `OpdLoader.BLEND_ADD`).

## Hit and death (step 8)
- vt+0x30 `0x8235f2d8`: base `0x82246df0`; in idle / hidden, a hit whose attacker box has flag 8 and resolves (`0x82248c48`) takes the attacker as target and goes to the wake state (pointer, timer 0, enter flag). vt+0x84: none. vt+0x58 `0x8235fe38` (listing): unless in death / husk -> death (pointer, timer, enter flag). OnDeath `0x8235fdf8` (shared): base OnDeath `0x82247990`, then vt+0x58.
- **`0x823622a0` death**: entry: jnt anim 6 loop, wings anim 1, **SE 0xd4**, v = 0, arc timer 0. Arcs every 0.04 s; t > **1.5 s** -> husk. No wings.
- **`0x82362420` husk**: entry: jnt anim 6, wings hidden, husk shown at the body point + bob + (0, -5), v = 0, `+0xf464` = 1. While t < **1 s** arcs (timer `+0xf460` continues); t > **3 s** -> removed (vt+0x44(0)). No boxes while dying.

## Sounds (step 9)
| trigger | id | where |
|---|---|---|
| wing flap, once per wing cycle at 0.33 s | 0xd0 | tail `0x823626b0` |
| appear start | 0xd5 | `0x82360b58` |
| kick start | 0xd1 | `0x82361770` |
| death start | 0xd4 | `0x823622a0` |
| bolt start / every 10 frames in flight | 0x81 / 0x7f | Charlotte's update `0x824fd988` |

No other SE call in the class; the arcs make no sound. (The old notes "0xd5 cast", "0xd6" and "stroke / death debris cues" were wrong: there is no cast state and no debris.)

## Routines (coverage, 2026-11-07)
**FAITHFUL** = read + replicated + tested; **NOT BUILT** = why. Godot = `enemy_thunder_demon.gd` unless named.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8235ec28` | destructor (removes a held bolt) | node freed, `bolt_held` | FAITHFUL |
| +0x08 `0x8235ed88` | load | `setup`, `_init_state` | FAITHFUL |
| +0x0c `0x8231c698` / +0x24 `0x8231d0e8` | free / draw (shared with frdm) | JntPlayer, wings, `FireDemonHusk` | FAITHFUL |
| +0x10 `0x8235f410` | driver (jnt tick until ready) | EnemyBase | FAITHFUL |
| +0x30 `0x8235f2d8` | hit received | `_on_hit_alive` | FAITHFUL (attacker = base target) |
| +0x4c `0x82360488` | set.dat param | `param` | FAITHFUL |
| +0x58 `0x8235fe38` / `0x8235e890` | death request / arc segment count | `_on_death` / `ThunderDemonArc.segments` | FAITHFUL |
| +0x68 `0x8235eff8` | Init | `_init_state`, `_place_sprite` | FAITHFUL |
| +0x6c `0x8235f470` / `0x8235f868` | aux (bolt make / release, eye point) / net client | `_release` / - | FAITHFUL / NOT BUILT (offline) |
| +0x70 `0x8235f9f0` | Think | `_think` | FAITHFUL |
| +0x80 `0x8234f278` | net sync | - | NOT BUILT (offline) |
| +0x88 `0x8235fdf8` | OnDeath | `_on_death` | FAITHFUL |
| +0x9c `0x8235fe98` / `0x82360348` | boxes / touch | `_register`, `_touch_test` | FAITHFUL |
| `0x82360638 .. 0x82362420` (17 states incl. `0x823607e8`) | states | `_state` | FAITHFUL |
| `0x823604a8` / `0x823625e0` / `0x823626b0` | spring / pick / wings tail | `_steer` / `_pick` / `_flap` | FAITHFUL |
| `0x823627f0` / `0x82362910` / `0x823629e8` | player point / room test / notice | `_tp` / `_notices` | FAITHFUL |
| `0x82362b28`, `0x82362e08`, `0x82362fb0`, `0x82363008`, `0x82363098`, `0x82363670`, `0x823637d8`, `0x823638c8`, `0x82363918`, `0x82363a40`, `0x82363c08` | arc spawner / effect class | `_arc`, `ThunderDemonArc` | FAITHFUL (additive, 2026-11-08) |
| `0x824fd480` / `0x824fd638` / `0x824fd988` / `0x824fe3b8` / `0x824fe418` | Thunderbolt ctor / setup / update / after-hit / contact | `ThunderDemonBolt` (extends `CharlotteThunderbolt`) | FAITHFUL use (its own draw: Charlotte's checklist) |
| box classes `0x821e10ac` / `0x821e10c0` | host region records | `_register` | FAITHFUL |

Generated by `tools/enemy_routines.mjs thdm`: class `thdm`, factory 0x8235ed38, ctor 0x8235e970, vtable 0x821e5238 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x8235ec28 | 0x10c |  | |
| +0x8 | Load (sprites, sound groups) | 0x8235ed88 | 0x270 |  | |
| +0xc | Free | 0x8231c698 | ~0x60 |  | |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x8235f410 | 0x60 |  | |
| +0x24 | Draw | 0x8231d0e8 | 0x1e8 |  | |
| +0x30 | Hit received | 0x8235f2d8 | 0x134 |  | |
| +0x4c | Set.dat param | 0x82360488 | ~0x20 |  | |
| +0x58 | Death request | 0x8235fe38 | ~0x60 |  | |
| +0x68 | Init | 0x8235eff8 | 0x2e0 |  | |
| +0x6c | Aux update (shots, parts) | 0x8235f470 | 0x3f4 |  | |
| +0x70 | Think | 0x8235f9f0 | 0x408 |  | |
| +0x80 | Net sync | 0x8234f278 | 0x88 |  | |
| +0x88 | OnDeath | 0x8235fdf8 | 0x40 |  | |
| +0x9c | Register boxes | 0x8235fe98 | 0x4ac |  | |

Class-private functions reached from the slots (26; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x8231c698 | ~0x60 | +0xc |  |  |
| 0x8231d0e8 | 0x1e8 | +0x24 |  |  |
| 0x8234f278 | 0x88 | +0x80 |  |  |
| 0x8235e890 | 0xdc | +0x58 |  |  |
| 0x8235ec28 | 0x10c | +0x0 |  |  |
| 0x8235ed88 | 0x270 | +0x8 | 0x82360638 |  |
| 0x8235eff8 | 0x2e0 | +0x68 |  |  |
| 0x8235f2d8 | 0x134 | +0x30 | 0x823608f0 0x82360a50 |  |
| 0x8235f410 | 0x60 | +0x10 |  |  |
| 0x8235f470 | 0x3f4 | +0x6c | 0x8235f868 |  |
| 0x8235f868 | 0x188 | +0x6c |  |  |
| 0x8235f9f0 | 0x408 | +0x70 | 0x82360348 0x82360638 0x823608f0 0x82360a50 0x82360b58 |  |
| 0x8235fdf8 | 0x40 | +0x88 |  |  |
| 0x8235fe38 | ~0x60 | +0x58 | 0x823622a0 0x82362420 |  |
| 0x8235fe98 | 0x4ac | +0x9c | 0x82360a50 0x82360b58 |  |
| 0x82360348 | 0x13c | +0x70 |  |  |
| 0x82360488 | ~0x20 | +0x4c |  |  |
| 0x82360638 | 0x1ac | +0x8 | 0x82360a50 0x823608f0 0x82360a50 0x823608f0 |  |
| 0x823608f0 | 0x15c | +0x30 | 0x823629e8 |  |
| 0x82360a50 | 0x108 | +0x30 | 0x823629e8 |  |
| 0x82360b58 | 0x2a0 | +0x70 | 0x82362b28 |  |
| 0x823622a0 | 0x17c | +0x58 | 0x82362b28 0x82362420 |  |
| 0x82362420 | 0x1bc | +0x58 | 0x82362b28 |  |
| 0x82362910 | 0xd8 | +0x30 |  |  |
| 0x823629e8 | 0x13c | +0x30 | 0x82362910 |  |
| 0x82362b28 | 0x2e0 | +0x58 | 0x8235e890 |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x8235fe98 |  | |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x8235fe98 |  | |

Shared helpers called (not walked; most-used first):

0x824d3cb8(7) 0x82242798(3) 0x8243f6d0(3) 0x82441b00(3) 0x82441f48(3) 0x8231dc28(3) 0x823c3150(3) 0x824f6238(2) 0x823ceea0(2) 0x8225cec0(2) 0x8228e530(2) 0x82872dfc(2) 0x82872dec(2) 0x823627f0(2) 0x823626b0(2) 0x822400e0(2) 0x82599310(2) 0x823cf848(1) 0x8228f128(1) 0x825fc6d0(1) 0x825fc588(1) 0x82241df0(1) 0x82240b88(1) 0x823cecc0(1) 0x823cee10(1) 0x82242c88(1) 0x82242da0(1) 0x82223348(1) 0x82240cb0(1) 0x823d01a0(1) 0x82246df0(1) 0x82248c48(1) 0x8234eeb8(1) 0x824fd480(1) 0x8245cd58(1) 0x82454930(1) 0x82247990(1) 0x823c4c40(1) 0x823cf090(1) 0x82268290(1)

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): `0x8235f470` writes the body point P + (0, -40) (`0x82921310`), no bob (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

## Thunderbolt contact callers (read 2026-12-24, Opus 5.6; CONFIRMED from decompile + listing)
Question: can anything call the bolt's terrain contact slot vt+0x6c `0x824fe388` (types 2 / 3 end the fly state)? **No.**
- `0x82484de0` is not a caller: it calls slot +0x6c on the shot's **sprite parts** (lists `+0xd8` and `+0xc8`, argument the palette shift `+0x104`), a different class whose +0x6c is the palette setter.
- `0x82484eb0` (body mover) does call the shot's vt+0x6c, but its only caller, the base tick `0x824823a0`, runs it only when `+0xb4` != 0. The base ctor clears `+0xb4` (`0x82481e84`) and no store in the bolt class (`0x824fd480..0x824fe470`) or its spawner `0x8235f470` sets it.
- The remaining path, the tile test `0x82482ac0`, returns at once while `+0x15e` is 0 (`0x82482acc..0x82482ae0`), as already read.
- So the bolt passes through terrain and ends only on a player contact or its own timing. Godot agrees; no fix.

Read against the original side by side 2026-12-27 (M8/06): all state functions `0x82360638..0x82362420`, pick `0x823625e0`, awareness `0x823629e8` in the raw code: same as ours.

Read against the original side by side 2026-12-27 (M8/06): render layer: joint model `+0x38` = 5 and wings vt+0xb0(5) = in front of the players (ours was behind them, fixed; STAGES.md "Draw order").
