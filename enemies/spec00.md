# Specter (`spec00`)

Enemy class from the exe's spawner table (factory `0x822e6188`, ctor `0x822e5fb8`, vtable `0x821e37b0`; 44 slots, base `0x821e1500`). Source: patched `default.xex` 0.0.2.4 decompile (`re/xe_decompiled.c`: Init `0x822e6210`, Aux `0x822e64a8`, Think `0x822e6720` / `0x822e6980`, state entry `0x822e6780`, states `0x822e6c80` / `0x822e6f80` / `0x822e7130` / `0x822e74c0` / `0x822e77e8`, OnDeath `0x822e98a0`; the lantern child ctor `0x824f4460`, vtable `0x821ed200`, slots `0x824f4680` / `0x824f4a00` / `0x824f4b28` / `0x824f4f10`; break burst `0x824f4e00`; fire `0x824f4fd0` (vtable `0x821ed298`), shard `0x824f5300` (vtable `0x821ed330`), glow trail `0x824f5830` (vtable `0x821ed36c`)), `ppcd.py` + `vmx128.mjs` listings for the functions without a .pdata entry (`0x822e78e8`, `0x822e7900`, `0x824f4fd0`, `0x824f5258`, `0x824f5300`) and the static initializers `0x827da6d0..0x827da724`; constants read from the PE. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `spec00`). Godot: `godot/enemies/specter/` (`enemy_specter.gd`, `specter_lantern.gd`, `specter_glow.gd`, `specter_shard.gd`, `specter_fire.gd`).

**2026-11-07 (second pass, Opus): the held object is a LANTERN, not a scythe.** p_spec00 frames 1..6 are lantern / glow sprites, the child shows frame 6, the class init `0x824f4338` preloads `data/gimmick/candle/candle_light.dds` for its glow, the break SE is `SE_EN_SPECTOR_LAMP`. The first pass's "thrown, breakable scythe" was a guess and is gone (player-facing: the Specter no longer throws anything and its lantern never hurts).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-07)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-07; no vt+0x4c override, no floor drop; placed in 00_03 (3) and 00_08 (5), `stage_enemies_probe` lists it, not skipped)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-07; all 6 states, the oscillator rates from their static initializers, `0x822e7900` = `a.x > b.x`; the home range before the first state 0 entry is uninitialised heap memory, see State machine)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-07; drawn point = logic point + (facing x 11.5, bob), layer 5, lantern on top)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-07; body box 14 x 19 at the drawn point; the lantern registers none)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **the lantern is NOT breakable** (no box is ever registered: its first update clears `+0xc0`), it breaks only on the floor after the death release (2026-11-07)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-07; glow trail, shards, fire built from the exe; 2026-11-08: the glow packet flags decoded: `+0x198 |= 4` = blending on with `+0x170` = `0x82931b60` = additive, `|= 0x1c0` = no alpha test / Z test / Z write, EFFECTS.md "Blend modes")
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-07; the death alpha is always 0, the lantern is released)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-07; `VX_SPECTOR_OUT`, `SE_EN_SPECTOR_LAMP` 0xb0, `SE_EN_FIRE_OUT` 0xab)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-07)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-07; `specter_render.gd`: lantern + glow trail on both, death: body gone at once, lanterns fall and burst into fire on the floor, "left: 0"; `specter_exe_test` checks every child frees itself)
- [x] 12. Tests pass (2026-11-07; `specter_exe_test`, `specter_spawn_test`, enemy_flip, enemy_first_frame_place, all_enemy_sprites, chapter2_spawn_drop)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) base terrain table: no probe registration, no flag store, no terrain query in the class (`0x822e5fb8..0x822e7c28` + OnDeath `0x822e98a0`; the queries and the `+0x11d` store between them are majo's); base mover / Tick, vt+0xa4 stub; the lantern's tile break is the shot shell (step 6): nothing to change)
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a-d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items and what we ship: (1) the screen-rotation sign of the held lantern (pi/2 x sin x 0.5, symmetric about 0): shipped as read, either sign draws the same swing; (2) the home range `+0xf3e0` before the first state 0 entry is uninitialised heap in the original (undefined): Godot uses 0 (fresh memory); (3) the second sprite `+0xf8` gets the body flip each update but plays no anim (nothing visible traced); (4) Godot-only guard: a released lantern that meets no solid tile is removed after 10 s (the exe has none); (5) stale text fixed: the Routines paragraph said "glow blend (INFERRED additive)" while Effects has it CONFIRMED 2026-11-08 (`specter_glow.gd:27` builds it additive; its file header comment at `:7` still says INFERRED, a code comment, not touched); not seen in play; no INFERRED value used.
  - [x] b. Cross-checked against the PS3 classes `StdEnemy_Specter`, `CShot_Specter`, `CShot_Specter_Fire`, `CShot_Specter_Splinter`, `CEffect_SpecterLight` (vtable map + ELF): **agrees**. `StdEnemy_Specter` own overrides vs Xenon vtable `0x821e37b0` (Xenon N = PS3 N+1): 3 `Initialize` = +0x08 Load `0x822e61d8`; 10 `Draw` = +0x24 `0x82316718`; 27 `PostInitLoading` (728) = +0x68 Init `0x822e6210` (0x294 = 660); 28 `Update(float)` (712) = +0x6c Aux `0x822e64a8` (0x278 = 632); 29 `UpdateParallel` (72) = +0x70 Think `0x822e6720` (0x60 = 96); 34 `OnDamage` (16) = +0x84 `0x822e78e8`; 35 `OnDead` (72) = +0x88 `0x822e98a0` (the same function as the Witch's: vtable words of `0x821e37b0` and `0x821e38a0` +0x88 are equal; PS3 `StdEnemy_Witch::OnDead` is also 72 B). States as named methods: `StepMain_Move` (936 vs 0x300 = 768) = drift `0x822e6c80`, `StepMain_Turn` (520 vs 432) = brake `0x822e6f80`, `StepMain_Attack` (1176 vs 908) = chase `0x822e7130`, `StepMain_HomeSick` (1196 vs 808) = head back `0x822e74c0`, `StepMain_Dead` (248 vs 252) = `0x822e77e8`, `GoHome` / `HomeSick` helpers, `GetLength` (256) = distance `0x822e7968`, `LengthCheck` (64) = `0x822e7aa0`, `UpdateTarget` (280) = `0x822e7b18`, `GetTargetDirection`. Children: `CShot_Specter` = the lantern (only `OnHitObject` = +0x6c break `0x824f4f10` and `OnShieldHitCallback` overridden; no `OnHitCallback`, `OnDamage` or `SetAttackCollision`: consistent with "no box, NOT breakable", rule 9 stays), `CShot_Specter_Fire` (no hit hooks), `CShot_Specter_Splinter` = the shard (effect class `onUpdate` / `onDraw`), `CEffect_SpecterLight` = the glow trail (`onUpdate` / `onDraw`). Godot read for blend / layer: glow additive (`specter_glow.gd:27`, matches `+0x198 |= 4`, `+0x170` = `0x82931b60`), shard normal (`specter_shard.gd:25`; ctor `0x824f5300` listing: part vt+0x20(1) and depth only, no `vt+0xb8`; update / draw `0x824f5618` / `0x824f5758` only `vt+0x8c` colour), fire normal (`specter_fire.gd:28`; `0x824f51d8` / `0x824f5290` no blend call, anim 1 played once, freed on `animation_finished` at `:37`), lantern normal; no `0x8222d4d0` / `0x8222d5f8` / `0x8222dd18` call in `0x822e6980`, `0x822e77e8`, `0x824f4e00`, `0x824f4f10`, `0x824f5290` (decompile scan): no p_com00 spark to check. Not checked: the PS3 body of any method (names and sizes only), `CShot_Specter_Fire` vs the soul fire (the Specter soul's PS3 class not examined; PS3 Fire has no `SetAttackCollision`, consistent with harmless for an enemy owner), the glow / shard / death-alpha numbers (taken from the doc and `specter_exe_test`).
  - [x] c. more from the demo: the state method names (`Move` / `Turn` / `Attack` / `HomeSick` / `Dead`, `GoHome`), the helper names (`GetLength`, `LengthCheck`, `UpdateTarget`) and the child class names above (`CShot_Specter_Splinter` = shard, `CEffect_SpecterLight` = glow). No shader / data read (the glow draws `candle_light.dds` through the exe's own packet code).
  - [x] d. INFERRED items the demo cannot settle: the rotation sign (symmetric), the uninitialised home range (undefined in both builds), the unused second sprite. Nothing newly CONFIRMED; the glow blend was already CONFIRMED 2026-11-08 (stale tag fixed). No FACTS.md change.

Result: **12/13 ticked** (2026-11-08). Open line: ENEMY_ROUTINES.md "Specter". Not seen in play.

## Class (CONFIRMED)
- EnemyParam row 42: HP **13**, name "Specter", ATK 15 (`o0e`). `p_spec00.opd`: 35 frames, 5 anims: **0** (frames 7..12, the death pose), **1** (13..20, the lantern fire), **2** (21..25, embers), **3** (26..31, smoke), **4** (32, 0, 33, 34, the body 40 x 56). Frames 1..6 (no anim): lantern and glow sprites (frame 6 = the held lantern, 12 x 18, pivot (12, 11)). Body frame pivot (0, 0); the body box (0) is **14 x 19 at (-5, -11)** (frames 0, 32..34). Frames 13..20 carry boxes but their object never registers them for an enemy owner (Effects, fire). The art faces LEFT, flip 2 = faces right, mirror axis x = 0.
- Fields: state `+0xf3a4`, next `+0xf3a8` (-1 none), seen `+0xf3b0`, anim `+0xf3b4`, target point `+0xf3b8 / +0xf3bc`, home point `+0xf3c0 / +0xf3c4`, player point `+0xf3c8 / +0xf3cc`, direction `+0xf3d0 / +0xf3d4`, lantern handle `+0xf3d8`, death timer `+0xf3dc`, home range `+0xf3e0`, speed `+0xf3e4`, facing offset `+0xf3e8`, bob `+0xf3ec`, pulse angle `+0xf3f0`, bob angle `+0xf3f4`, pulse magnitude `+0xf3f8` (int), re-aim timer `+0xf3fc`, hit flag `+0xf400`, turned flag `+0xf401`.

## Spawn (step 2)
- No set.dat param override (vt+0x4c is the base, unused). Stages: 00_03 (3), 00_08 (5), Hard 00_03 / 00_08 (INDEX.md); both spawn it (`stage_enemies_probe`).
- **ctor `0x822e5fb8`**: state 0, next -1 (the first state runs WITHOUT its entry), anim id 4, re-aim timer 0, **speed = frand(20, 60)**, **dir = (`+0x78` facing, 0)**, bob angle = frand(pi/2 / 3, pi/2), pulse angle = frand(pi/4 / 3, pi/4) (`0x825c0958(rate x 1/3, rate)`, `0x821df680`). `+0xf3e0` (home range) is not written by the ctor and lies past the base memset (`+0x254..+0xf354`, `0x8223fbb0`): heap content until the first state 0 entry. Traced 2026-11-08: the factory allocates 0xf404 bytes with `0x825fc4b0` on heap `0x828f57a4` (0x1800000 bytes, vtable `0x821e0470`), whose malloc slot goes to the dlmalloc mspace (`0x825f3fa0`, alloc `0x825f7418` -> memalign `0x825fa070`): no clear, so the value is stale data from an earlier object at that address, 0 on memory never used before. It is undefined in the original; Godot uses 0 (the fresh-memory case): the first drift then brakes as soon as the speed reaches 60 px/s while moving away from the spawn.
- **Init `0x822e6210`**: anim 4 looped; both sprites (`+0x108`, `+0xf8`) on **layer 5** (in front of the players), depth id x 0.001 (+65.536 for `+0xf8`); **target = home = the spawn point**; facing offset `+0xf3e8` = (facing right ? 1 : -1) x **11.5** (`0x821df9a0`); bob and pulse computed but not added to the position (the first Aux removes them, so the logic point starts at spawn - (offset, bob)); the lantern made at the spawn point (owner = this, left = sprite flip 0).
- **No floor drop**: no floor probe (it floats). Sound group: generic (`0x82240b88`).

## State machine (step 3)
- **Update order** (base update `0x82241300` / tick `0x822417e0`): mover (pos += v dt) -> Aux -> Think. `+0x58` holds the **drawn point** = logic point + (`+0xf3e8`, bob): **Aux `0x822e64a8`** first removes both offsets, Think runs every state on the logic point and re-adds them at its end (`0x822e6980`: pos.y += bob, then the lantern anchor + alpha, then pos.x += `+0xf3e8`). Boxes and the draw use the drawn point.
- **Aux oscillators** (state < 4): bob angle += `0x82920250` x dt (wrapped by -2 pi), pulse angle += `0x82920254` x dt (past 2 pi it is set to 0); **`0x82920250` = pi/2** (static initializer `0x827da6f0`: `0x828f6744`), **`0x82920254` = pi/2 x 0.5 = pi/4** (`0x827da708`) (CONFIRMED; the first pass took them for runtime globals); bob = **sin**(angle) x **20** (`0x82755380` = sin); pulse = **int(abs(sin(angle)) x 255)** (truncated); colour `0xffffff00 + pulse` (RGBA, alpha byte) on both sprites. Bob period 4 s; pulse 4 s per abs cycle, 8 s per angle wrap.
- **Think `0x822e6720`**: a pending next -> entry; `0x822e7b18` (player point = `+0x60`; **seen** = the point has x or y > 1e-5 (`0x8210378c`) and lies within **192 px** (`0x82103bec`) of the logic point); the state; vel = dir x speed.
- **Entry `0x822e6780`**: 0: home range = **frand(0, 16) + 64** (`0x821bdd38`, `0x821d6c94`), timer 1.0, anim 4 looped; 1: timer 1.0, turned flag cleared; 3: hit flag cleared; 4: anim 0 once, dir 0, death timer 1.0, the lantern released (`0x82487e28` -> its vt+0x5c) and the handle cleared, voice `VX_SPECTOR_OUT` at the point; 5: removed (vt+0x44). A dying Specter (`+0x1d2`) entering any other state gets next = 4. The anim changes only when it differs.
- Helpers: `0x822e7968` = distance; **`0x822e7aa0` = distance(logic, target) >= 576** (`0x828f6774`; it returns the inverse of "< 576"); **`0x822e7900(a, b)` = a.x > b.x** (listing: both x lanes splatted, `vsubfp128`, x > 0; the first pass misread it as self.x > 0). "In front" below = (self right of p and facing left) or (self not right of p and facing right).
- **0 drift `0x822e6c80`**: speed += 30 dt capped 100 (`0x821bfa84` / `0x821c4464`), timer -= dt; below 60 px/s (`0x821c3000`) nothing else. Far from the target (>= 576): target in front -> 3, else 1. Else, farther than the home range from home: next 1 when moving away from home (right of home with dir.x > 0, or left of it with dir.x < 0), otherwise nothing. Else every 1.0 s, when seen or hit: player in front -> 2, else 1.
- **1 brake `0x822e6f80`**: speed -= 45 dt (`0x828f6778`); **the turn waits for an update with pulse == 0** (the body invisible): sprite flip toggled and `+0xf3e8` recomputed, once (`+0xf401`). Below speed 0: not turned yet -> speed held at 0; turned -> dir x (-1, -1) (`0x821f8a50`) and next 0.
- **2 chase `0x822e7130`**: speed += 30 dt capped 100, timer -= dt. Far from the target -> target in front ? 3 : 1. Else every 1.0 s: n = normalize(player - logic); if n.x has the other sign than dir.x -> next 1 (turn first), else dir = n. Between re-aims: within **8 px** (`0x821c0328`) of the player -> hit flag cleared, next **0**.
- **3 head back `0x822e74c0`**: speed += 30 dt capped 100, timer -= dt, dir = normalize(target - logic) every update; a dir.x sign change -> next 1. Within 576 of the target: closer than **28.8 px** (`0x8292024c` = 576 x 0.05, static initializer `0x827da6d0`) -> next 0; else every 1.0 s, when seen or hit: player in front -> 2, else 1.
- **4 death `0x822e77e8`**: see Hit and death.
- Godot: `_think` (mover + `_aux` + entry + `_refresh` + states + offsets), `_enter`, `_drift`, `_brake`, `_aim`, `_home`, `_dying`, `_far`, `_front`, `_pick_player`, `_pick_target`.

## Draw (step 4)
- Base draw (`0x82241ba0`): the body is OPD part 0 (anims 0 / 4), mirrored about x = 0 by facing, at the drawn point, colour alpha = the pulse. Layer 5 (Godot `DrawOrder.FRONT`); the lantern and its glow have depth +131.07 (larger = on top) -> drawn over the body. The second sprite `+0xf8` gets the body's flip each update (`0x822e6980`); the class gives it no anim (nothing visible traced).

## Boxes (step 5)
- Base `0x82245af8` rule: one box = hurt AND contact. Body frames (0, 32..34): **14 x 19 at (-5, -11)** from the drawn point; power = ATK (15). No boxes in the death states. The lantern and its fire register no boxes (below).

## Shots (step 6, rule 9): the lantern
- **Lantern `0x824f4460`** (vtable `0x821ed200`, 0x1a4 bytes; base weapon object `0x82534a18`, category 0 / row 0x1a, the same class as case 0x1a of the weapon factory `0x82488ae8`): owner handle `+0xa4`, left flag `+0x178`, anchor `+0x18c / +0x190` = the spawn point, alpha `+0x188`, glow handle `+0x198` = -1, spin flag `+0x1a0` = 1. Slots: +0x08 `0x824f4638` (sprite: p_spec00 frame 6, via `0x82483918`), +0x14 `0x824f4a00`, +0x60 `0x824f4680`, +0x68 `0x824f4b28`, +0x6c / +0x90 `0x824f4f10`, +0x58 / +0x5c base (`+0x16c` / `+0x16d`).
- **First update `0x824f4680`** (from the base `0x82482128`): layer 5, depth id x 0.001 + 65.536 x 2. Owner flags (`+8`): **bit 2 (enemy, set by `0x8223fbb0`) and not bit 1 (player, `0x824457b8`) -> HELD**: mode 0, `+0x184` = 1, part draw offset **(0, 9)** (vt+0xa0), pos.y += 9, spin flag 0. (Any other owner: thrown: pos + (±16, -16), v = (±120, -100), mode 1, spin on: the player-weapon use of the class, not used by the Specter.) Then **`+0xc0` = 0** and the glow trail is made.
- **Rule 9: NOT BREAKABLE.** `+0xc0` gates the box registration (base `0x82482128` calls vt+0x78 = `0x824844b8` only with it set); the lantern clears it and nothing sets it again, so it has no hurt / contact box: it neither hurts the player nor can be struck. `+0x16d` is set only through `0x82487e28` (vt+0x5c), which only the Specter's death entry calls.
- **Pre-update `0x824f4a00`**: burst pending (`+0x1a1`) -> `0x824f4e00`; not held -> age += dt, > 10 s dead (never for a held lantern); held in mode 0 -> pos = anchor, colour `0xffffff00 + +0x188` (it pulses with the body).
- **Update `0x824f4b28`** (after the base mover pos += v dt `0x824823a0`): mode 0: angle `+0x17c` += pi/2 dt (`0x82900164`), rotation = **pi/2 x sin(angle) x 0.5** (±45 deg, 4 s; sign of the screen rotation INFERRED, symmetric); `+0x16d` -> mode 1. Mode 1: spin flag (0 when held) -> angle += ±pi dt; **vy += 588 dt while vy < 300** (`0x821df910`, `0x821d9470`); vx stays 0 -> a released lantern drops straight. Mode 2: the glow is told to finish, dead. Held in mode 0: pos.y += 9. Glow timer `+0x19c` += dt; > 0.02 (`0x821c2cb4`) -> a glow point at (pos.x - 9 cos(pi/2 + rotation), pos.y), timer 0.
- **Terrain**: the base mover probes the object point; a solid tile -> `0x82482ac0` -> vt+0x6c **`0x824f4f10` (break)**: only when not held or mode != 0; mode 2, v 0, hidden, `+0x1a1` -> next pre-update **`0x824f4e00`**: `SE_EN_SPECTOR_LAMP` (0xb0) at the point, **rand[3, 6) + 2 shards**, one **fire**.
- Owner removal: the Specter's destructor calls `0x82487e90` (vt+0x58: `+0x16c`, dead next update) on a lantern still held; a released one lives on until it breaks. Godot only: a released lantern that meets no solid tile is removed after 10 s (guard; the exe needs none, read 2026-12-24, last section).
- Godot: `SpecterLantern` (`release`, `remove_now`, `_physics_process`, `_break`, `_burst`); not on the stage's bones list (no box).

## Effects (step 7)
- **Glow trail `0x824f5830`** (0x60 bytes, effect heap; update `0x824f5ba8`, draw `0x824f5de0`, add `0x824f59d0`): points stay where added; life **1.0 s**, scale 1.0 + frand(**0.3, 0.6**) x t (`0x821c1240`, `0x821c5144`); quad of `candle_light.dds`, half size **16 x scale** (`0x821cb36c` / `0x821bdd38`), vertex colour **0x40350a00 + int(128 x life)** = RGBA (64, 53, 10, 128 x life) (`0x821dacb4` = -128), layer 5; `+0x41` (finish, from the lantern's break or destructor) stops new points, the trail goes once all are dead. Blend (CONFIRMED 2026-11-08): `+0x198 |= 4` with `+0x170` = `0x82931b60` (RB_BLENDCONTROL 0x00010106 = src a + dst) = additive; `|= 0x1c0` = alpha test, Z test and Z write off (EFFECTS.md "Blend modes").
- **Shard `0x824f5300`** (0x9c bytes, update `0x824f5618`, draw `0x824f5758`): p_com00 frame **rand[5, 11)** (`brock05..10`), scale **0.3**, at the point + (frand(-3, 3), -frand(2, 6)), v = (cos a, sin a) x **100** with a = frand(10, 14) x pi/8 (an upward 90 deg fan); age += dt, gone past **0.3 s**; vy += 588 dt; colour white, alpha **255 - 850 x age**.
- **Fire `0x824f4fd0`** (0x178 bytes, weapon object row 0x1a, vtable `0x821ed298`): init `0x824f51d8`: visible, **p_spec00 anim 1 once**, `SE_EN_FIRE_OUT` (0xab); `0x824f5290`: removed when the anim has stopped; `0x824f5258`: removed past 5 s. `+0xc0` (boxes) = 1 only when its owner has `+8` **bit 1 (a player)** (listing `0x824f5064..0x824f5074`: `rlwinm. r11, r11, 31, 31, 31` = (flags >> 1) & 1; corrected 2026-11-21, was read as bit 0 "stage object"); the Specter is an enemy -> **harmless**; the same fire is the damaging part of the Specter soul (attacks/soul/specter.md).
- All free themselves (test `specter_exe_test`).

## Hit and death (step 8)
- vt+0x84 `0x822e78e8` (listing): a damaging hit sets `+0xf400` = 1 (no flinch). OnDeath `0x822e98a0`: base OnDeath (clear ailments), next = 4 when none pending. State 4: dir / vel 0, the lantern released, `VX_SPECTOR_OUT`; timer 1.0 s (`0x82102fdc`) -> state 5 -> removed.
- **Death alpha (CONFIRMED arithmetic)**: colour = int(pulse x timer + 4294967040.0) with `fmuls` / `fadds` in single precision (listing `0x822e7868` / `0x822e7880`; `0x821df808` = 0xffffff00 as a float). At 2^32 the float spacing is 256, so the sum rounds to 0xffffff00 or 2^32 and the alpha byte is **0 for every pulse value**: the dying Specter is invisible for its whole 1 s death state (the pulse stops in state 4). Godot replicates the sum (`EnemySpecter.death_alpha`).

## Sounds (step 9)
- `VX_SPECTOR_OUT` (voice, string `0x821e37a0` via `0x825993b0`; se.json id 400) on the death entry. `SE_EN_SPECTOR_LAMP` (0xb0) at the lantern break, `SE_EN_FIRE_OUT` (0xab) at the fire init. No walk / other SE in the class.

## Routines (checked 2026-11-07)
Status of every row (the generated lists keep their addresses): **FAITHFUL** (read, built, tested): dtor `0x822e6120` (`_exit_tree`: a held lantern is removed), Load (generic), Init `0x822e6210` + ctor `0x822e5fb8` (`_init_state`), Aux `0x822e64a8` (`_aux`), Think `0x822e6720` / `0x822e6980` (`_think`), `0x822e6780` (`_enter`), `0x822e6c80` (`_drift`), `0x822e6f80` (`_brake`), `0x822e7130` (`_aim`), `0x822e74c0` (`_home`), `0x822e77e8` (`_dying`, `death_alpha`), `0x822e78e8` (`_on_hit_alive`), `0x822e7900` (`_front`), `0x822e7968` (distance), `0x822e7aa0` (`_far`), `0x822e7b18` (`_refresh`), OnDeath `0x822e98a0` (`_on_death`). Lantern `0x821ed200`: ctor `0x824f4460` + `0x824f4680` (`SpecterLantern.make`), `0x824f4638` (frame 6), `0x824f4a00` / `0x824f4b28` (`_physics_process`), `0x824f4f10` (`_break`), `0x824f4e00` (`_burst`), dtor `0x824f4558` / `0x824f45b0` (`_die` / `_exit_tree` finish the glow). Fire `0x821ed298` (`SpecterFire`), shard `0x821ed330` (`SpecterShard`), glow `0x821ed36c` (`SpecterGlow`): FAITHFUL (glow blend additive: CONFIRMED 2026-11-08, packet `+0x198 |= 4`).

Generated by `tools/enemy_routines.mjs spec00`: class `spec00`, factory 0x822e6188, ctor 0x822e5fb8, vtable 0x821e37b0 (44 slots; base 0x821e1500 = enemy base).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822e6120 | 0x64 |  | |
| +0x8 | Load (sprites, sound groups) | 0x822e61d8 | 0x38 |  | |
| +0x24 | Draw | 0x82316718 | jump to 0x82241ba0 |  | |
| +0x68 | Init | 0x822e6210 | 0x294 |  | |
| +0x6c | Aux update (shots, parts) | 0x822e64a8 | 0x278 |  | |
| +0x70 | Think | 0x822e6720 | 0x60 |  | |
| +0x84 | Damaged but alive | 0x822e78e8 | ~0x14 |  | |
| +0x88 | OnDeath | 0x822e98a0 | 0x48 |  | |

Class-private functions reached from the slots (19; each must be read):

| function | size | first reached from slot | calls private | cited (doc / godot) |
|---|---|---|---|---|
| 0x822e6120 | 0x64 | +0x0 |  |  |
| 0x822e61d8 | 0x38 | +0x8 |  |  |
| 0x822e6210 | 0x294 | +0x68 |  |  |
| 0x822e64a8 | 0x278 | +0x6c |  |  |
| 0x822e6720 | 0x60 | +0x70 | 0x822e6780 0x822e7b18 0x822e6980 |  |
| 0x822e6780 | 0x1fc | +0x70 |  |  |
| 0x822e6980 | 0x2fc | +0x70 | 0x822e77e8 0x822e74c0 0x822e7130 0x822e6f80 0x822e6c80 |  |
| 0x822e6c80 | 0x300 | +0x70 | 0x822e7aa0 0x822e7900 0x822e7968 |  |
| 0x822e6f80 | 0x1b0 | +0x70 |  |  |
| 0x822e7130 | 0x38c | +0x70 | 0x822e7aa0 0x822e7900 0x822e7968 |  |
| 0x822e74c0 | 0x328 | +0x70 | 0x822e7aa0 0x822e7968 0x822e7900 |  |
| 0x822e77e8 | 0xfc | +0x70 |  |  |
| 0x822e78e8 | ~0x14 | +0x84 |  |  |
| 0x822e7900 | ~0x64 | +0x70 |  |  |
| 0x822e7968 | 0x138 | +0x70 |  |  |
| 0x822e7aa0 | 0x74 | +0x70 | 0x822e7968 |  |
| 0x822e7b18 | 0x110 | +0x70 | 0x822e7968 |  |
| 0x822e98a0 | 0x48 | +0x88 |  |  |
| 0x82316718 | jump to 0x82241ba0 | +0x24 |  |  |

Child objects (vtables stored = constructed here, or referenced) and their own slots (in no other vtable):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821ed200 | ctor | 0x824f4460 | +0 0x824f4558, +14 0x824f4638, +68 0x824f4a00, +6c 0x824f4b28 | 0x824f4460 | ;  | |

Shared helpers called (not walked; most-used first):

0x822400e0(9) 0x8225cec0(2) 0x82755380(2) 0x82454930(2) 0x82487e90(1) 0x82241df0(1) 0x825fc588(1) 0x82240b88(1) 0x82242c88(1) 0x824f4460(1) 0x82247990(1) 0x82487e28(1) 0x825993b0(1) 0x825c0958(1)

## Roadmap questions read 2026-12-24
**Released lantern off-stage (CONFIRMED): there is no off-stage removal; the map edge is solid.** The shot mover `0x824823a0` probes the tile at the object point after every move. The tile lookup `0x823c31d8` returns **3 (solid)** for any point outside the map (its default value), so a lantern that leaves the map gets a tile contact (`0x82482ac0` -> vt+0x6c `0x824f4f10`) and breaks there with its sound, shards and fire. The 10 s age limit in `0x824f4a00` needs `+0x184` = 0 (a thrown lantern) and nothing clears that byte on release. Godot's `StageHit.type_at` also returns 3 outside the map, so `FALL_GUARD` can only act without a stage (tests).

The mover's contact test accepts **one-way floors** too: any non-zero tile with bit 1 or 2 is a contact.

**RQ-spec00-1 (built 2026-12-24, `specter_exe_test`: the lantern now asks `StageHit.shot_contact`, the shot mover's rule `0x82482ac0`; Soma's thrown lantern too).** Before, `specter_lantern.gd` used `is_solid` = `StageHit.point`, which skips one-way floors (type 1), so a released lantern falls through a one-way ledge where the exe breaks it. Build: also break on a tile whose type has bit 1 or 2. Test (`specter_exe_test`): a lantern released above a one-way floor breaks at its row.

Read against the original side by side 2026-12-27 (M8/06): all states `0x822e6780..0x822e77e8`, refresh and draw offsets in the raw code: same as ours.

Read against the original side by side 2026-12-27 (M8/06): render layer 5 of both sprites (Init `0x822e6210`): ours drew the body behind the players although step 4 says layer 5; fixed.
