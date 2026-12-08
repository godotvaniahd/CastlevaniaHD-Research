# Fire Demon (`frdm`, sprite set `frdm00`)

Source: patched `default.xex` 0.0.2.4, decompile of the ctor `0x8231bda8`, load, Init, Think, driver vt+0x6c, boxes, draw, the state functions `0x8231d970..0x8231f7e0`, the helpers `0x8231d7e0` / `0x8231f9a0` / `0x8231fa70` / `0x8231fbb0` / `0x8231fcd0` / `0x8231fd90` / `0x8231fec8`, the code shared with `thdm` / `sedm` (`0x8234ee40`, `0x8234eeb8`, `0x82360348`, `0x82360488`, `0x8235f410`, `0x8235fdf8`), `ppcd.py` + `vmx128.mjs` listings of `0x8231db20`, `0x8231d2d0`, `0x82360488`, `0x8231eb50`, `0x8231df20`, `0x8231fec8` and the static initializer `0x827de708..0x827de830`; float constants read from the PE image; 2026-10-30, whole checklist re-read 2026-11-01. Godot: `godot/enemies/fire_demon/enemy_fire_demon.gd`, `fire_demon_husk.gd`, fireball `enemy_flame_shot.gd`, test `tests/enemies/fire_demon_test.gd`, render `tests/tools/frdm_render.gd`. Not seen in play. The community soul list (guide.md "FIRE DEMON": "Shoot devastating fireballs") matches its shot, which is the Fire Demon soul object.

## Class (CONFIRMED)
- Name `0x821e417c` "frdm00" (set.dat name `frdm`). Factory `0x8231c198` (0xf468), ctor `0x8231bda8`, vtable `0x821e4188`. Slots: +0x00 dtor `0x8231c088`, +0x08 load `0x8231c1e8`, +0x10 `0x8235f410`, +0x24 draw `0x8231d0e8`, +0x30 hit `0x8231c6f8`, +0x4c param `0x82360488`, +0x58 death start `0x8231d2d0`, +0x68 Init `0x8231c3d0`, +0x6c driver `0x8231c830`, +0x70 Think `0x8231cce0`, +0x80 net `0x8234f278`, +0x88 OnDeath `0x8235fdf8`, +0x9c boxes `0x8231d330`. The Thunder Demon `thdm` (vtable `0x821e5238`) shares param, death, +0x10 and the facing / touch helpers.
- EnemyParam row 28 (HP 33, ATK 16). Load: base load, a jnt object (`0x823cecc0`, 0xe0 B) at `+0xf3a8` from `data/opd/enemy/frdm00/j_frdm.jnt2` (`0x821e4158`; 27 joints, 15 drawn, 12 anims, 7 pts8), scale (1, 1), depth = object `+6` x 0.001, play request anim 0 loop; OPD `p_frdm00.opd`: the body part +0x108[0] plays OPD anim 0 "wings" (frames 15..26, 5 ticks each = 1 s cycle; anim 1 = frames 17 / 27), the frame part +0xf8[0] is frame **30** (the husk, `0x82242c88(this, 0x1e)`); wing time `+0xf3dc` = **frand(0, anim 0 length)** (a random wing phase per demon); state = setup; `+0xf378` = 1 (the driver keeps the eye point `+0xf37c` = body point). Hard: hover wait `+0xf3d0` = **1.5 s** (`0x821c67c8`), else **3 s** (`0x821be748`).
- Positions (static init `0x827de798`): body point = position + **(0, -40)** (`0x829209b4`); the jnt object at the body point + bob `+0xf3d4` (`(0, bob)`), rounded: jnt `+0x18` = int(x + 0.5) (`0x821f88c0`), `+0x3c` = that as float; wings and husk at the body point + bob + **(0, -5)** (`0x829209a4` / `0x829209ac`). The steering, the notice, the fireball and the flame puffs use the body point **without** the bob; the jnt, its boxes and the detect rect use the rounded jnt point with it (Godot `body()` / `jnt_point()`; Godot had the bob in every use until 2026-11-01). The exe position is the Godot position (a flier, no feet, no floor drop: Init writes no probe box and no `+0x11d`).
- Param `0x82360488` (listing): `+0xf3a4` = (param byte != 0): 0 = visible idle, else hidden until it wakes (Init hides the jnt and the wings). All 00_02 / 00_05 placements have param 0.
- Init `0x8231c3d0`: wing part depth = jnt depth - 0.001 (behind the jnt), wings anim 0 from `+0xf3dc`, wings placed; husk depth jnt + 0.001, husk layer 5, placed, hidden; hidden start: wings and jnt hidden; jnt placed; facing `0x8234eeb8(+0x78)` (the set.dat facing).
- Sounds: 0xd0 `SE_EN_DEMON_WING`, 0xd1 `SE_EN_DEMON_KICK`, 0xd2 `SE_EN_F_DEMON_OUT`, 0xd3 `SE_EN_F_DEMON_TOUJOU`; the fireball 0x39 / 0xab. No sound group is loaded.

## Update (CONFIRMED)
- State = function pointer `+0xf430`, enter flag `+0xf434`, timer `+0xf3bc`. A transition writes the pointer, timer 0 and the enter flag; the **entry runs on the state's next call** (next Think). Only setup runs the idle state in the same call. The hit wake and the death request write the pointer the same way.
- Think `0x8231cce0`: dying (`+0x1d2`) -> vt+0x58 (death request) every update; acceleration `+0xf3c4` = 0; a lost target (`0x8245cd58(+0xf3e0)` == 0) outside setup / idle / hidden / appear and not dying -> visible idle (enter flag), v = 0; the jnt and the wing part placed (with the last bob); the touch test `0x82360348`; the state function; the jnt tick; **v += a dt**, then |v| capped at `+0xf3cc` (normalize x cap). Move = base `0x82241f10` `pos += v dt` with the step capped at 8 px per 1/60 s (480 px/s), no tile collision (section "Terrain", 2026-11-22).
- Steering `0x8231d7e0(gain, damp, point)`: **a += (point - body) gain - v damp**.
- Wings `0x8231fa70` (most states): `+0xf3dc` = the wing anim time; bob `+0xf3d8` = (1 - sin(time / length x 2 pi + 2 pi / 12 + pi / 2)) x **3** px (y); **SE 0xd0** once per cycle when the time passes **0.33 s** (`+0xf465` latch).
- Facing `0x8234ee40` / `0x8234eeb8`: dir = -1 if the player offset x < 0 else 1; dir >= 0 sets the part flip (wings and husk, vt+0x70(2)) and the jnt flip bit (art faces left), `+0xf3c0` = dir.
- Player point = `0x8231fbb0` -> `0x82448730` = the locked target's body centre (`+0x60`, Player.target_point), (0, 0) without one; its second output is point - body.
- Target `+0xf3e0`: both idle states copy the base target `+0x2c` every update; the hit handler writes the attacker; once awake it is kept (Godot `lock`).
- Random numbers: `0x825c09a8(&handle)` = the per-object RNG (CAMERA.md), vt+0x10 = next u32.

## States
- **0x8231d970 setup**: jnt layer 5, wings layer 5, room id at the body stored, -> visible idle or hidden idle (run at once).
- **0x8231dcb8 visible idle**: entry: jnt anim 0 loop, jnt and wings shown. Each update: target = base target; notice `0x8231fd90` -> wake; wings. **0x8231de18 hidden idle**: same without the entry and the wings. Notice: |dx| and |dy| (player point - body point) < **150** (`0x821c4468`), and the same room (`0x8231fcd0`: room id at the body = room id at the player point) or a clear line (`0x823c37d0` mode 3) from the eye point `+0xf37c` (the body point, written by the driver) to the player point. A player hit in idle (`0x8231c6f8`: attacker box flag 8 and a player owner) takes the attacker as target and wakes.
- **0x8231db20 wake** (listing): if t >= **1** - net latency `+0xf3fc` (0 offline): latency 0, not yet appeared and hidden -> appear, else hover; otherwise t += dt (the test comes before the timer step, so 61 updates). Wings when appeared or visible.
- **0x8231df20 appear**: entry: jnt anim 0 loop, **SE 0xd3** at part 0, jnt and wings shown, puff timer `+0xf460` = 0. Each update: puff timer += dt, one flame puff per **0.02 s** (`0x821c2cb4`, below); if t >= **2** -> the 15 drawn joints of `0x821d9fb4` ({0, 1, 2, 4, .., 26} = all drawn joints) and the wing part (vt+0x8c) colour 0xffffffff, -> hover; else t += dt, colour 0xffffff00 | int(t x 0.5 x 255). Wings. Boxes: the pts8 boxes register 0x40000008 (no contact).
- **0x8231e1b8 hover**: entry: jnt anim 0 loop, **wings anim 0 resumed at `+0xf3dc`** (no restart), max **200**, `+0xf3e8` = 1, face, ox = frand(**55, 85**) then oy = frand(**-85, -55**), offset = (-dir x ox, oy) (own side, above). Each update: t += dt, face, steer(**5, 2**) to player + offset; once t > the wait (3 s / Hard 1.5) and within **30** px of the point -> pick `0x8231f9a0`: r = RNG, **(r >> 3) % 5 < 2** -> rise (dive kick), else approach (fireball). Wings.
- **0x8231e478 rise**: entry: r = RNG; **bit 3 of r clear -> straight to brake** (no rise at all, half the dive kicks; the doc read this as a target flag before 2026-11-01); else jnt anim 1 loop, max 200, vy = **-100** (`0x821d8780`), offset (dir x frand(55, 85), frand(**-115, -85**)) (beyond the player, higher). Each update: t += dt, face, steer(**3, 1.5**); within **40** px -> brake. Wings.
- **0x8231e7b8 brake**: a = v x **-3**; |v| < **10** -> wind-up. Wings.
- **0x8231e8f0 wind-up**: entry: jnt anim 3 once, max **100**, the player point stored `+0xf448`, v = normalised (player point - body) x **-100** (backs off; `-0x828f6b64`). Each update: t += dt, a = normalised v x **-100** (`0x829209bc`: v falls linearly to 0 over the 1 s); t >= **1 s** -> kick. Wings. CONFIRMED from the listing.
- **0x8231eb50 kick**: entry: jnt anim 4 once, **wings anim 1** from 0, **SE 0xd1**, max **600**. Each update: rel = stored point - body; rel.x x dir > 0: a = normalised rel x **1000** (`0x821f8ff0`, listing; the decompile names `0x821f8fe8` = -45, wrong); else a = v x -3 and |v| < **40** -> hover. No wings (no bob, no flap sound), no timer.
- **0x8231ee40 approach**: entry: jnt anim 2 loop, max 200, offset x frand(**30, 75**), y frand(**-10, 10**). Each update: t += dt, face, point = (player x - dir x offset x, player y + offset y), steer(**6, 3**); |dy| to the point < **15** -> aim. Wings.
- **0x8231f0b0 aim** (anim 7 once): t += dt, a = v x **-5**, t > **0.4 s** -> **0x8231f210 hold** (anim 8 loop, `+0xf45c` = 1: the driver makes the held fireball): a = v x -5, t >= **0.5 s** (tested before the timer step) -> **0x8231f380 shoot** (anim 9 once, `+0xf45d` = 1: released, vx = dir x **-100** recoil): t += dt, a = v x -5, t > **0.3 s** -> **0x8231f508 recover** (anim 10 once): t > **1 s** -> hover. All with wings.
- **Death** (OnDeath `0x8235fdf8`: base OnDeath `0x82247990` (rewards), vt+0x58 `0x8231d2d0` (listing): unless in death / husk, pointer `0x8231f660`, timer 0, enter flag): **0x8231f660** entry: jnt anim 6 loop, **wings anim 1**, **SE 0xd2**, v 0, puff timer 0. Each update: puffs every 0.02 s; t += dt; t > **1.5 s** -> husk. No wings (bob frozen).
- **0x8231f7e0 husk**: entry: jnt anim 6, wings hidden, husk shown at the body point + bob + (0, -5), v 0, `+0xf464` = 1 (husk draw). Each update: while t < **1 s** puffs every 0.02 s (the timer `+0xf460` continues from the death state); t += dt; t > **3 s** -> hidden, removed (vt+0x44(0)).

## Fireball (`0x824ca6a0`, CONFIRMED)
- The driver `0x8231c830` makes it on `+0xf45c` at the body point + (dir x **4**, 0) (y offset 0: the vector added is the zero vector `0x821f8ad0`; listing 2026-10-30) heading (dir, 0), depth jnt + 0.001, owner flag `+0x16b` = 1 (held: state `0x824cafb8`, hidden, no box, still) and keeps the handle `+0xf458`; on `+0xf45d` it sets the fly state `0x824cb050`. The destructor `0x8231c088` removes a still held fireball. It is **Charlotte's Flame Shot** object (Fire Demon soul skill 0x27, characters/charlotte.md "Flame Shot"): SE 0x39, scale 0 -> 1 in 0.3 s, v += heading x 600 dt, |v| <= 400, square box half 15 x scale, flags `+0xb0` = `0x82533088(0, 0x27, ..)`, power = owner ATK for an enemy owner (`0x82533878`). A tile contact (vt+0x6c `0x824cace8`) or a contact reaction (vt+0x7c / +0x80 `0x824cad08` -> `0x824cad10`: hit off, hidden, stopped, SE 0xab, removed after 1 s) ends it. Godot: `EnemyFlameShot` (extends `CharlotteFlameShot`) created at the release with the stored point (equivalent: the held object draws and hits nothing); `on_player_hit` ends it (since 2026-11-01).
- **Breakable (rule 9): no.** `0x82533088` never sets bit 8 (SHOT_FLAGS.md) and no Flame Shot routine ORs it in; the base after-hit dispatch `0x82484918` needs region bit 8 for a player attack, so a player attack passes through it. Test: `fire_demon_test` "not breakable".

## Boxes (`0x8231d330`, CONFIRMED)
- Runs every update after Think. Nothing in hidden idle or while dying (`+0x1d2`); the registrations of the last update are dropped first (`+0xf3ac` list, `+0x1c4`, `+0xf3ec` = -1).
- Detect rect `+0xf3ec`: **+-50** (`0x821f8b40`, all lanes) around the jnt point, flags 0x40000000 (sensor).
- While `+0xf3e9` is clear: one body rect, x **-16..16**, y **-28..36** around the jnt point (`0x821f89f0` = 16, `0x821f9140` = 28, `0x821f9300` = 36, all four lanes equal), flags **0x40000008** (hurt only), power 1.
- Once set: the **pts8 records** of `j_frdm.jnt2` (`0x823cf090`) from index `+0xf3e4` in steps of 2, then `+0xf3e4` ^= 1: **the even boxes (0, 2, 4, 6) one update, the odd ones (1, 3, 5) the next**; flags **0x40000009** (hurt + contact; **0x40000008** while appearing), power ATK (`+0x208`), each added to the `+0xf3ac` list.
- Touch test `0x82360348` (Think, before the state, not while dying): if `+0xf3e9` is set and any listed pts8 box touches something with mask 1 (`0x823c4e00`), it stays set; otherwise `+0xf3e9` = the detect rect touches a player region (`0x823c4e00(+0xf3ec, 0x40000003)`). **A proximity switch recomputed every update** (as the Treant's, ent.md), not a latch: when the player leaves the detect rect the demon is back to the body rect (Godot latched it forever until 2026-11-01). Godot: the target's `body_rect()` stands for "a player region" (INFERRED: which player regions answer mask 0x40000003, only the base target is tested).

## Draw (`0x8231d0e8`, CONFIRMED)
- Normal: the wing part (vt+0x0c), then the jnt (`0x823d01a0`) when shown. Depths: wings jnt - 0.001, jnt sprites (draw list walked from its end, each 0.001 less deep, render list sorted ascending 0x8261bc20 / 0x8261ae30: list entry 0 BEHIND, the last in front), husk / fireball jnt + 0.001, flame puffs jnt + 0.005 (in front). Godot: the jnt sprites are children above the wing sprite; puffs at the enemy z + 16.
- **Jnt sprites**: `0x823d01a0` puts each drawn joint's sprite at (int)(jnt `+0x3c` + joint x, jnt `+0x40` + joint y) with angle -joint angle and the flip bits, and draws it with the generic frame draw `0x823d2648` -> `0x823d46c8`: the frame's parts at **part x - pivot x, part y - pivot y** (OPD header +0x21 / +0x23, SPRITES.md "Frame pivot"). The frdm00 joint frames carry real pivots (e.g. torso frame 7 pivot (-1, -49), head frame 8 (-3, -53), wings 15..27 (0, 0), husk 30 (-1, -49)), so each frame's pivot sits on its joint. Godot `JntPlayer.use_pivot` (2026-11-01) replaces the INFERRED canvas-rest assembly + `CANVAS_SHIFT` (0, 49) matched by eye (2026-10-30); needs `object.json` with `px` / `py` (opd2godot since 2026-10-25: rebuild the assets, `node tools/rebuild_assets.mjs`, if they are older). Render `frdm_render.gd`: all 12 anims assembled in both facings.
- **Appear**: colour 0xffffffAA on the 15 drawn joints and the wings (above).
- **Husk** (`+0xf464`): the frame part's vertex buffer from vt+0x14(1, 2) = `0x823d4ef8` -> `0x823d46c8` with a **1 x 2 grid** (two quads, vertex stride 0x28: x +0, y +4, colour +0x1c (RGBA, alpha low byte), uv +0x20 / +0x24, normalised per part, table `0x821d4808`), then with k = t / 3 (`0x821df680`) and the D3D y-up world: top row y raised by h k, colour alpha 0; middle row moved to the top + h k (screen: it sweeps from the top to the bottom), colour alpha int((1 - k) x 255) (`0x821ddf30`); both rows sample v = k; the bottom row keeps its place, uv and colour. So the husk burns away from the top down, the burning row smeared upward into a fading streak. Godot `FireDemonHusk` (`draw_polygon` with the palette shader). CONFIRMED (vertex order from the grid writer; the bottom row's colour = the part colour, white).

## Effects
- **Flame puffs** `0x8231fec8` (listing, CONFIRMED 2026-11-01): one per 0.02 s in appear, death and the husk's first second (~50 / s). A p_com00 effect object (ctor `0x82233840`, class `0x821e08c8`, EFFECTS.md) at the **body point + (frand(-40, 40), frand(-40, 40))** (`0x821d833c` / `0x821d8f34`), depth jnt + 0.005, layer 5 (vt+0x38), anim **0x3b** (`gekka_hire_0`, frames 438..450, 3 ticks), palette shift **0x73** (effect `+0x58` -> sprite `+0x54`, the effect palette shift of maze.md; Godot `shift_all`, whose wrap rule is INFERRED there), colour 0xffffffff, scale **frand(0.4, 1)**, angle a = **frand(-pi/4, pi/4)** (`0x828f6b34` x -0.5 / 0.5), speed r = **frand(20, 40)** (`0x820f8cdc`, `0x821d8f34`), velocity **(r sin a, -r cos a)** (upward fan), sprite roll a (vt+0x24 -> sprite `+0x38`; the world is y-up (`0x823d69e0`) and `0x8228e158` is DirectXMath RollPitchYaw, so a turns it counter-clockwise on screen: Godot rotation -a), life **0.62 s** with mode 1 (`0x822338e0`: alpha 1 -> 0 over the life), removed at the end. Dark smoke in the render. Godot `_puff` (`FxSprite`, frees itself). Blend: sprite `+0x8c` = 1 (effect `+0x5b`) = **additive** (CONFIRMED 2026-11-08, EFFECTS.md "Blend modes"; Godot `OpdLoader.make_material(dir, BLEND_ADD)`).

## Hit and death
- vt+0x30 `0x8231c6f8`: base hit `0x82246df0` (damage, spark), then the idle wake above. No vt+0x84 of its own. vt+0x58 / +0x88: death above. Dtor `0x8231c088`: frees the jnt, removes a held fireball.
- Net (online only, not built): `0x8231cb58` applies a received wake (target, latency `+0xf3fc`) from `+0xf400..`; `0x8231dc28` sends one; `0x8234f278` (vt+0x80) stores the packet.

## Sounds
| action | id | cue |
|---|---|---|
| wing flap: the wing anim time passes 0.33 s (idle, wake, appear, hover, rise, brake, wind-up, approach, aim..recover) | 0xd0 | SE_EN_DEMON_WING |
| kick start | 0xd1 | SE_EN_DEMON_KICK |
| death start | 0xd2 | SE_EN_F_DEMON_OUT |
| appear start (hidden demons only) | 0xd3 | SE_EN_F_DEMON_TOUJOU |
| fireball launch / end (Flame Shot object) | 0x39 / 0xab | - |

## Open (GAP / INFERRED)
- Touch query: only the base target's body rect stands for "a player region" (mask 0x40000003; N players, attack regions not tested).
- Hit wake: Godot's `receive_hit` has no attacker: the base target is taken; the attacker box flag 8 test is not applied.
- Flame puff palette wrap rule (`shift_all`) INFERRED (maze.md). (The sprite `+0x8c` = 1 is the additive blend, read 2026-11-08.)
- `JntPlayer` keeps float sprite positions (the exe truncates jnt + joint to int) and ticks on render frames (the exe once per update).
- Net sync (`0x8231cb58`, `0x8234f278`, `0x8231dc28`) not built.
- Roadmap lines: ENEMY_ROUTINES.md "Fire Demon".

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-11-01)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-01: param listing; Init places jnt / wings / husk, random wing phase from the load, facing by the set.dat facing, no floor drop (flier, no probe box, no `+0x11d`), no sound group; body point without the bob, jnt point rounded with it)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-01: enter flag = entry on the next call; wake / hold test before the timer step; rise entry skips to the brake on RNG bit 3 clear; pick (r >> 3) % 5; hover resumes the wing anim; lost target -> idle; notice with the eye-line ray; kick accel 1000 from the listing)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-01: jnt frames by their OPD pivot on the joint (was canvas rest + a shift matched by eye), wings behind, appear alpha on all 15 drawn joints + wings, husk 1 x 2 grid burn-away; puff sprite `+0x8c` = 1 = additive (read 2026-11-08, EFFECTS.md "Blend modes"))
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-01: body rect lanes CONFIRMED, pts8 even / odd halves per update, touch flag recomputed every update; GAP: the touch query tests the base target's body rect only)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (fireball = Flame Shot, not breakable (no bit 8, SHOT_FLAGS.md), ends on a player contact)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (flame puffs `0x8231fec8`: position, fan, roll, scale, life, palette 0x73; test "free themselves")
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (idle wake, death request listing, death 1.5 s + husk 3 s with puffs for 1 s, removal; GAP: attacker identity)
- [x] 9. Sounds: every SE / voice id and its trigger (0xd0..0xd3 and the fireball's 0x39 / 0xab; no other caller)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (`frdm_render.gd` 2026-11-01: 12 anims both facings, appear smoke, fireball both ways, kick, husk burn, nothing left 6.7 s after; `fire_demon_test` "free themselves")
- [x] 12. Tests pass (`fire_demon_test` 2026-11-01)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): no base terrain in the exe: none of `0x82243ac0` / `0x82243a78` / `0x82243b90` / `0x82243b08` is called (see "Terrain" section)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Routines (coverage, 2026-11-01)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe frdm` (vtable `0x821e4188`: 13 own slots, 24 class-private functions, 2 host box classes) plus the fireball class `0x821ebda0` and the p_com00 effect class `0x821e08c8`. Status: **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_fire_demon.gd` unless named.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x8231c088` | dtor: frees the jnt, removes a held fireball, base dtor | the fireball exists only after the release | FAITHFUL (equivalent) |
| +0x08 `0x8231c1e8` | load: jnt `j_frdm.jnt2`, husk frame 30, random wing phase, state setup, hover wait (Hard 1.5) | `setup`, `_init_state` | FAITHFUL |
| +0x0c `0x8231c698` | free (listing): removes a held fireball (`+0xf458`; cleared at the release, so a flying one lives on) | the fireball exists only after the release | FAITHFUL (equivalent) |
| +0x10 `0x8235f410` | driver: base update, jnt tick while loading | EnemyBase | FAITHFUL |
| +0x24 `0x8231d0e8` | draw: wings then jnt; husk mode grid rewrite | `JntPlayer` (`use_pivot`), `FireDemonHusk` | FAITHFUL (2026-11-01) |
| +0x30 `0x8231c6f8` | hit: base hit, idle wake with the attacker as target | `_on_hit_alive` | INFERRED: attacker = base target |
| +0x4c `0x82360488` | param: `+0xf3a4` = param != 0 | `param`, `hidden_start` | FAITHFUL |
| +0x58 `0x8231d2d0` | death request (listing) | `_on_death` -> `_go(S_DEATH)` | FAITHFUL |
| +0x68 `0x8231c3d0` | Init: parts placed / hidden, facing | `_init_state`, `_place_sprite` | FAITHFUL |
| +0x6c `0x8231c830` | driver: make / release the fireball, eye point | `_release`, `_notices` | FAITHFUL |
| `0x8231cb58`, `0x8231dc28`, +0x80 `0x8234f278` | net wake packets | - | NOT BUILT (online) |
| +0x70 `0x8231cce0` | Think: lost target, place, touch, state, v += a dt, cap | `_think`, `_state` | FAITHFUL |
| +0x88 `0x8235fdf8` | OnDeath: base rewards + vt+0x58 | EnemyBase.kill -> `_on_death` | FAITHFUL |
| +0x9c `0x8231d330` | boxes: detect, body rect, pts8 halves | `_register`, `_pts_box` | FAITHFUL |
| `0x82360348` | touch switch | `_touch_test` | INFERRED: player region = base target body rect |
| `0x8231d970`, `0x8231dcb8`, `0x8231de18`, `0x8231db20` | setup, idle, hidden idle, wake | `_state` S_SETUP..S_WAKE | FAITHFUL |
| `0x8231df20` | appear: fade, puffs, SE 0xd3 | S_APPEAR | FAITHFUL |
| `0x8231e1b8`, `0x8231f9a0` | hover, pick | S_HOVER, `_pick` | FAITHFUL |
| `0x8231e478`, `0x8231e7b8`, `0x8231e8f0`, `0x8231eb50` | rise (RNG skip), brake, wind-up, kick | S_RISE..S_KICK | FAITHFUL |
| `0x8231ee40`, `0x8231f0b0`, `0x8231f210`, `0x8231f380`, `0x8231f508` | approach, aim, hold, shoot, recover | S_APPROACH..S_RECOVER | FAITHFUL |
| `0x8231f660`, `0x8231f7e0` | death, husk | S_DEATH, S_HUSK | FAITHFUL |
| `0x8231d7e0` | steering | `_steer` | FAITHFUL |
| `0x8231fa70` | wings: time, bob, flap SE | `_flap` | FAITHFUL |
| `0x8231fbb0`, `0x8234ee40`, `0x8234eeb8` | player point, facing | `_tp`, `_face`, `_place_sprite` | FAITHFUL |
| `0x8231fcd0`, `0x8231fd90` | same room, notice (box, room, eye line) | `_notices` | FAITHFUL |
| `0x8231fec8` | flame puff | `_puff` | FAITHFUL (additive blend read 2026-11-08) |
| fireball `0x824ca6a0` (+ `0x824cafb8`, `0x824cb050`, `0x824cadb0`, `0x824cace8`, `0x824cad10`) | Flame Shot (characters/charlotte.md) | `EnemyFlameShot` | FAITHFUL use; not breakable |
| `0x821e10ac`, `0x821e10c0` | host box region classes | - | n/a |

Child objects: fireball `0x821ebda0` (not breakable), flame puff = p_com00 effect `0x821e08c8`, husk = own frame part.

## Terrain (V play report 2026-11-22 "inside walls", Opus; CONFIRMED)
- **No tile collision in the exe.** The base ctor `0x8223fbb0` sets `+0x125` = 0 (and `+0x11d` = 1, which only matters inside `0x82243ea8`). The frdm class (listing `0x8231bda8..0x8231ffff`, call list) calls none of the probe registrations `0x82243ac0` / `0x82243a78` / `0x82243b90` / `0x82243b08` and stores nothing to `+0x125` / `+0x1a8` / `+0x1ac` / `+0x1b0`, so the base Tick `0x822417e0` never runs the base collision `0x82243ea8` and the base first-frame drop has no probe (`+0x1b0` = 0). Its only tile-map calls are the room id `0x823c3150` (setup, boxes, the same-room test `0x8231fcd0`) and the notice eye-line ray `0x823c37d0` (`0x8231fd90`). No vt+0x74 override: the base Move `0x82241f10` is `pos += v dt` with no tile test.
- **Base Move step cap (missing in Godot):** `0x82241f10` moves by v dt only while |v| dt <= dt x 60 x **8** (`0x821c0328` = 8.0, the 60 from the frame-rate globals `0x8291cc3c` / `0x8291cc40`); above that it moves unit(v) x that cap, i.e. **at most 480 px/s**. v itself is not changed. For the Fire Demon only the kick exceeds it (max 600, accel 1000): the exe kick travels at 480 px/s, Godot (EnemyBase `position += vel * dt`) at up to 600.
- **No clamp of the steering points:** hover `0x8231e1b8` steers to player point + (own side 55..85, -85..-55), rise `0x8231e478` to player + (beyond 55..85, -115..-85), approach `0x8231ee40` to player + (30..75 beside, -10..10): raw points, no room / tile test. The kick `0x8231eb50` accelerates toward the stored point until it is passed in x, then brakes (a = -3 v) from up to 480 px/s, so it overshoots past the player into walls / the floor; the wind-up backs off at 100 px/s for 1 s. A player under a ceiling lower than ~85 px above the body centre makes it hover in the ceiling.
- **Godot draw vs body point (checked 2026-11-22, scratch script):** the drawn jnt sprites (`use_pivot`) span x -28..28, y -43..43 about the jnt point in anims 0 / 2 / 4 / 6, both facings; the exe body rect (-16..16, -28..36) lies inside it, the wing part sits at body + bob + (0, -5). No draw offset: what V saw is where the body really is.
- **Repro (00_04, scratch, 2026-11-22):** the three placements (1780, 1538), (4110, 1642), (3088, 2074) with a player on the floor below / 120 px to each side for 15 s: the body rect overlapped solid tiles in 0..481 of 900 updates (kick overshoot into the floor under the player, hover in a low ceiling). **Verdict: the exe flier goes through tiles the same way; Godot matches the exe except the step cap (FD-1), which makes Godot's kick overshoot deeper.** If V remembers the original keeping them out of walls, that needs a Xenia look (question in the report, not a code change).

### Fix list FD (Sonnet; from this section only) - BUILT 2026-11-22 (FD-1..4; `fire_demon_test` incl. step cap + no-clip guard; `thdm_exe_test`, `sedm_exe_test`, `sedm_spawn_test`, `bat_test`, `bat_exe_test`, `medusa_exe_test`, `enemy_fall_test` green; render looked at)
- **FD-1 base Move step cap.** `godot/enemies/common/enemy_base.gd` `_physics_process`, the plain branch `elif not own_move: position += vel * dt`: replace by the exe Move `0x82241f10`: `var cap := dt * 60.0 * 8.0`; `var l := vel.length()`; if `l * dt <= cap`: `position += vel * dt`, elif `l > 0.0`: `position += vel / l * cap` (exactly `EnemyTerrain.move`; v unchanged). This is the generic base Move of every enemy without its own vt+0x74, so it applies to all classes on that branch. Constant comment: `0x821c0328` = 8.
- **FD-2 test** in `tests/enemies/fire_demon_test.gd`: (a) a demon with vel (600, 0) moves 8.0 px in one 1/60 s update and keeps vel.x = 600; (b) "no tile collision" guard: a demon steering through a solid test map (`is_solid` / `hit` that answers true everywhere between the demon and its point) still reaches the point (documents that tiles are ignored, so nobody adds a clip later). Then run `fire_demon_test`, `thdm_exe_test`, `sedm_exe_test`, `sedm_spawn_test`, `bat_test`, `bat_exe_test`, `medusa_exe_test`, `enemy_fall_test` (plain-branch movers, some fast); if one fails because its speed was > 480 px/s, check that class's vt+0x74 in the exe before changing anything and report it.
- **FD-3 render:** re-run `tests/tools/frdm_render.gd` and look at the kick frames (shorter charge than before; nothing else changes).
- **FD-4 docs:** FACTS "Fire Demon" line (no tile collision, step cap 480 px/s) already written 2026-11-22; close the ENEMY_ROUTINES line.

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): driver `0x8231c830` writes the body point P + (0, -40) (`0x829209b4`) every update, without the bob (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".
