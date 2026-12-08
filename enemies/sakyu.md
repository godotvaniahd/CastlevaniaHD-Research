# Succubus (`sakyu`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile of the function-pointer states, Init, vt+0x6c, the hit hook and the death state; `ppcd.py` listings for the range helpers, the hit hook `0x82348420` and the static initializers of the lunge accelerations; float constants read from the PE image; 2026-10-29. Lanes audit row 12 (2026-10-30, listing + `vmx128.mjs`): range helpers, the delta `0x8234a9f8`, the fly turn test, the picks. Tags as in ENEMY_AI.md. Godot (built 2026-10-29): `godot/enemies/succubus/enemy_succubus.gd`, test `tests/enemies/succubus_test.gd`; player hold `Player.held_by` + `PlayerDamage.drain()`.

## Class
- Name string `0x821e16e4` "sakyu". Factory `0x823476a0` (0xf434), ctor `0x82347450`, dtor `0x82347620`, vtable `0x821e4cf0`. Slots: +0x08 load `0x82347750`, +0x10 driver `0x823479d8`, +0x24 draw `0x823485c0`, +0x68 Init `0x82347758`, +0x6c `0x82347aa8`, +0x70 Think `0x82348210`, +0x84 damaged `0x8235abc8` (shared with the Man-eating Plant: sets `+0xf3c8`), +0x88 OnDeath `0x823484a8`, +0x9c hitboxes `0x8234bda8`; hit hook `0x82348420`. CONFIRMED.
- EnemyParam row 27 (HP 26). OPD `sakyu`: 98 feet-origin frames, 12 anims: 0 start, 1 fly (44 t), 2 attack (47), 3 kiss, 4 tobituki (latch, 36), 5 tobituki:kaeri (36), 6 bite (19), 7 die (77), 8 (169, the disguise), 9 (56), 10 (53), 11 (56).
- Think `0x82348210`: the state function `+0xf3a8` (sub `+0xf3ac`), then the attack cooldown machine (`+0xf428`: flag `+0xf430` set -> 1 with timer 0 -> counts dt until > **2.0 s** -> 2 -> 0 and the flag clears: 2.0 s plus two frames), then **vel += accel `+0xf3b0` x dt**. Sight range `+0xf3b8` = 150 (ctor).

## Range helpers (CONFIRMED from the listing)
- d = target `+0x60` - position (`0x8234a9f8`: x lane and y lane each via vsubfp128, plus |d|). `+0x60` is the player's **body middle** (`0x82448730`, feet - 20.5 standing) and her position is her feet (feet-origin frames), so a player standing on her floor level gives dy = -20.5.
- Sees `0x8234ab38`: cooldown clear, |dx| < 150 (`+0xf3b8`), **-44 < dy < 0, both strict** (`bgt` against -44 `0x821d8f28`, `blt` against 0). In feet terms: the player's feet between 23.5 px above and 20.5 px below hers.
- Attack range `0x8234ac10` (side from the body sprite vt+0x74: 2 = right, 0 = left): 0 < dx < 70 right / -70 < dx < 0 left (`0x821c4510` / `0x821f2b90`, strict), same y band. Close `0x8234b278`: 0 < dx x dir < 40 strict, same y band; `0x8234b138`: dx x dir < 40 only (no lower bound), same y band (only used right after `0x8234b278` passed, so the same in effect).
- **Line of sight `0x8234b430`** (decompile, CONFIRMED): the room id (`0x823c3150`) at her eye point `+0xf37c` equals the room at the player's `+0x60` point, or else the stage line probe `0x823c37d0(.., eye, player, mode 3)` finds no tile (STAGES.md "Line probe"). The eye point is enabled by Init `0x82347758` (`+0xf378` = 1) and written every frame by vt+0x6c `0x82347aa8` as **position + (0, -21)** (`0x821f9780` = -21). It is ANDed with the sight test in four places: the disguise facing `0x82348600`, the wait wake `0x823489b0` (sight + line, or a hit), the fly attack pick and the fly turn `0x82348b10`. Godot `EnemySuccubus._los()` (2026-10-31), test `succubus_los_held_test`.

## States
- Init `0x82347758` (floor drop, read 2026-10-31): rect = vt+0xe4(9) with **y1 forced to 0** -> `0x82243b90`, P = -1, so her origin lands on the floor (generic first-frame drop `0x82240cb0`, ENEMY_AI.md; `+0x11d` untouched = default 1; the kiss state later sets it 0 / 1 with the same rect; BT-3 built 2026-12-04: `exe_terrain`, `_register_probes`, the flying hub zeroes vy each Think so the base gravity only acts when she is over a gap). Godot `BodyProbe.exe_drop` probe 0 (disguised and wait stand on the floor; were 25 px up on 00_01), test `chapter2_spawn_drop_test.gd`. `+0xf3a5` clear -> **disguised** `0x82348600` (anim 8, `+0xf3c9` = 1); else `0x823489b0` (anim 1, waits until it sees the player or is hit, faces, -> fly).
- **Disguised `0x82348600`**: faces a player it sees with line of sight (dx > 0 -> right, dx <= 0 -> left); a player stepping close in front after a turn sets `+0xf3d0`, then -> `0x823487d0` (anim 9 for 0.85 s, back to the disguise). **Hit hook `0x82348420`**: while `+0xf3c9`, a body hit does no damage (the normal hit `0x82246df0` is skipped) and -> `0x82348870` (anim 10, 0.8 s) -> `0x82348910` (anim 11, 0.85 s) -> fly.
- **Fly `0x82348b10`** (anim 1): player in attack range with line of sight and no cooldown -> pick `0x8234b6a0`; a wall ahead (`0x8234b7d0`), or no cooldown and the player **not strictly in front** (dx = 0 counts) while seen with line of sight -> vel.x 0 and turn; |vx| < 3 -> vx = **+-60** (`0x821c3000` / `0x821ec8d8`).
- **Pick `0x8234b6a0`**: not twice in a row and rand(0, 100) < 30 (0..99, `cmplwi 0x1e`) -> **backstep** `0x823493a0` (SE 0xbf), else cue `VX_SUCB_ATK2` (raw random bit 3 clear) / `VX_SUCB_ATK3` (bit 3 set) -> **approach** `0x82348d98`.
- **Approach**: with |vx| >= 3: accel = 2 (+-35 - 1.3 vx) / 1.69 (35 px in 1.3 s, `0x821d8ecc`, `0x821f8b10`, `0x821f92c0`); stops at a wall or after 1.3 s; then `0x8234ba28`: (raw random >> 3) % 100 < 50 -> **claw** `0x82348fd0` (SE 0xc0) else **latch** `0x823498b8` (SE 0xc2).
- **Claw** (anim 2): at anim time 0.4 the afterimage (`0x82233d28`(0.4, 1.0, 0.08), kind = anim 2, follows her; `AfterimageTrail`) and **vel 112.5 x dir, accel -140.625 x dir** (`0x828f6fa4` x -1.25, static init `0x827e1e00`): a 0.8 s lunge that stops itself. From anim time **0.65** (`0x821c2cb8`) the anim is **paused** (sprite `+0x4c` = 0) until the lunge ends (0.8 s), then it resumes; she leaves for the fly hub (with the cooldown) once the anim time is outside [0.65, 0.7) (`0x82103bc8`).
- **Backstep** (anim 5 at anim speed 3, vt+0xec): afterimage kind 5; vel **-90 x dir**, accel +90 x dir (`0x828f6fa8`, static init `0x827e1e28`), 1 s; the anim pauses from 0.48 (`0x821da294`), the wall probe looks **behind** (`0x8234b7d0(-1)`); at 1 s speed 1.0 and resume; leaves once the anim time is outside [0.48, 0.53) (`0x821d8ef8`); no cooldown.
- **Latch** (anim 4): `+0xf3bc` = 1 from the start (body boxes: no contact damage, both hurtable); at anim time 0.27 afterimage kind 4 and the same 112.5 / -140.625 lunge (static `0x8292101c`); the anim pauses from 0.43 (`0x821dab24`); while it moves, her frame box 1 (a frame with 2+ boxes) touching a free player body (`0x8234adc8`, the player not already held `+0x97c`, alive) -> **kiss** `0x82349da8`; else after 0.8 s she waits until the anim time is outside [0.43, 0.51) (`0x821dd6c0`) and goes back to fly with the cooldown, `+0xf3bc` = 0.
- **Kiss** (anim 6): vt+0x6c **holds the player** (`0x82449328`: host `+0x97c` = her, DLL ChangeState(**0x20**), input lock vt+0x218(1)); she snaps 15 px behind the player's front (`0x821f8a70`; state 0 keeps her own y, state 1 follows the player's y; a snap of 30 px or more (`0x821bfa84`) leaves a ghost copy of her fading over 0.5 s, `0x8234a8d0`), cue `VX_SUCB_LAUGH`; every **0.3 s** (`0x821c1240`) a kiss: damage `0x82452198(ATK)` applied directly by `0x82452010` (no flinch, through invincibility), **blood** (the shared emitter `0x822287d8`: 100 red drops over 0.1 s, radius 6, speed 100, centre angle -2.356 facing right / -0.785 left, at her x + 7 dir, y - 40; only while the player is alive), **SE 0xc1**; after **0.9 s** (`0x828f6fb0`) the release (`0x824493f0`), the backstep motion for 1 s with anim 1 **paused** (`+0x4c` = 0), `+0x11d` = 1 and a floor snap, the wall probe behind; then resume, `+0xf3bc` = 0, fly with the cooldown. No player to hold (dead) -> straight back to fly.
- **Death** `0x8234a620` (OnDeath releases a held player): anim 7, cue `VX_SUCB_OUT`, sinks at 4 px/s, 3 petals every 0.0429 s for 1.5 s (`0x8234bb38`, at (x, y - 5), start delay rand(1.2, 1.8) - t), alpha 255 x (1 - t / 3), the draw hook erases the die frame from the top in 100 strips over 3 s while it squashes in x ("Death draw"), removed at 3 s.
- **Death draw** `0x8234bc68` (re-read 2026-11-09): body part vt+0x14(1, **100**) = `0x823d46c8` builds one packet of **1 x 100 quads over the whole composed die frame** (100 horizontal strips, row 0 at the top; vertex stride 0x28, per quad TL TR BR BL), then with n = int(**33.33** t) (`0x821df938`) vertices 0 .. 4n - 3 (the loop starts at index -2) get y = vertex 0's y + **10 t** (`0x828f6fb4`, above the frame top) and alpha 0: strips 0 .. n - 2 vanish, strip n - 1 keeps its opaque bottom edge with its transparent top pulled up (a fading smear); then vertices 0..398 (the exe skips 399) get x *= **1 - t / 3** (`0x821df680`) about her position. The body is erased top-down over 3 s (it was taken for the 7 OPD parts gone in 0.24 s). Godot `SuccubusDissolve`.
- **Depth** (read 2026-11-09): her parts take depth global + id x 0.001 (`0x8234b588`); the globals are static-initialised (`0x827e1890..0x827e1908`): `0x82920f78` = 10000, `0x82920f84` = 25000 (not zero constants). Init and the kiss start use 25000 (layer 3, in front of the players: Godot `DrawOrder.EFFECT_ORTHO`), the latch start (`0x8234995c`) and the kiss push-off (`0x8234a260`) 10000 (the enemy band, behind the held player); the ghost copy 9999. Godot `_set_depth`.
- **Death petals** (init `0x8234c6b0`, update `0x8234c908`, read 2026-11-09 from the listing with the VMX overlay; the decompile shows only byte merges): the offset vector `+0x70` is (r sin a, -5 at init / 0 after, r cos a): a **horizontal ring** seen from the side (x on screen, z = depth); while age < delay: a += w dt, radial speed += 85.714 dt, r += radial speed dt, the position follows the offset change, **scale 1 + 0.2 cos a** (`0x821f8970`), **colour (c, c, c, 255), c = 155 + 100 cos a** (`(int(100 z / r) - 101) & 0xff`, `0x821f8f10`), **depth 10000 when cos a < 0 (behind her) else 25000**, acceleration (0, **rand(-140, -80)**) (`+0x88`, so the ring rises). From the delay: velocity x = w cos a r + sin a x radial speed (y keeps the rise), then age2 += dt; vy < -4: accel (-22 vx, fall target - 15 vy), else vy (<= 0) snaps to 10 and accel (-22 vx, fall target); alpha 255 - int(255 age2 / (delay + 2)) counted from the launch; removed when age2 >= delay + 2 or on a tile (`0x823c31d8`). Godot `SuccubusPetal`.

## Shots
- None (rule 9, answered 2026-11-02): **breakable no** for everything she spawns. The claw / latch / backstep "effect" is the afterimage object `0x82250a78` (start `0x82233d28`; no box registration), the kiss "hearts" are the blood emitter `0x822287d8` (droplets, no hit region; the same emitter heals Alucard's Dark Metamorphosis), the ghost copy `0x8234a8d0` and the death petals `0x8234bb38` / `0x8234c5f0` (her OPD frames 32..35 "hanabira"): all cosmetic, none has a box or HP.

## Boxes (vt+0x9c `0x8234bda8`, CONFIRMED 2026-11-02)
Per frame of each body part: 1 box -> box 0 only; 2+ boxes -> box 0 + box 1 (the frame boxes of the OPD). Flags: box 0 = 0x40000009 (hurt + contact), but 0x40000008 (hurt only) while disguised (`+0xf3c9`) or latching (`+0xf3bc`). Box 1 = 0x40000001 (contact only) while disguised, 0x40000008 (hurt only) while latching, else 0x40000029 (hurt + contact + bit 0x20). Power ATK (`+0xa8`), knock `+0x208`. The room id comes from the box corner. Godot: `hurt_boxes` / `contact_boxes`.

## INFERRED / gaps (Godot)
- (Closed 2026-11-02: the disguise param is `param & 0xff != 0` -> awake, CONFIRMED; the wall probe is the ledge segment + wall ray; the latch contact is frame box 1 of a 2+ box frame.) Open: the wall ray length 8 (f1 at the `0x8224eaf8` call not tracked), the petal orbit axes / launch / drag, the ghost fade mode, the quad order of the dissolve, flag bit 0x20, the online hold packets (`0x82348030`, `0x82349768`, `0x823497f8`).
- **Held player = DLL state 0x20** (shared core; read in dllCharlotte: Enter `0x831c8fd8`, Update `0x831c90e0`, CONFIRMED): Enter plays anim id **0xfc** (each character's animmap entry; Soma OPD 32), speed / acceleration / gravity 0, motion mode 3, input lock vt+0x218(1). Update: speeds 0 every frame; a hit with hit type not 0 / 0xd plays anim **0x32** for **0.2 s** (`0x831b22e4`), then 0xfc again (no flinch, no knockback); HP 0 -> death 0x1f. **No escape input**: it ends only when the host release `0x824493f0` sets byte `+0x257`; then a pending hit type goes to its hurt state (`0x831caa40`), else fall 0xf. Godot (2026-10-31): `Player._physics_process` held branch + `_play_dll`, `PlayerDamage.take_hit` (held: anim 0x32 timer only). Kiss damage uses `PlayerDamage.drain` (Ancient Armor replacement as in `0x82452010`).
- Effects are built (see the checklist); co-op net messages not built.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn (2026-11-02): set.dat param vt+0x4c `0x823485e0` = `+0xf3a5 = (param & 0xff) != 0` (0 = disguised, CONFIRMED, was INFERRED); Init `0x82347758` creates the afterimage object `0x82250a78` (handle `+0xf3c4`, built from her sprite, depth id x 0.001 like the other sprite parts), facing from `+0x78` (>= 0 right), floor drop (rect 9, y1 = 0), anim 8 / 1; sound group generic (`0x82240b88`)
- [x] 3. State machine (2026-11-02): every state re-read; fixed: cooldown counter (`+0xf428` 0 -> 1 -> 2 -> 0, 2.0 s + 2 frames), anim pause (sprite `+0x4c`) at the freeze times, the claw / latch / backstep leave windows ([0.65, 0.7) / [0.43, 0.51) / [0.48, 0.53)), backstep anim speed 3, probes behind in the backstep and the kiss end, the wall probe (ledge segment + wall ray), kiss state 0 keeps her y, a far snap leaves a ghost, anim 1 paused during the kiss retreat + floor snap, petrified driver tail
- [x] 4. Draw (2026-11-02; re-read 2026-11-09): `0x823485c0` = base draw, or while dead (`+0xf420`) the hook `0x8234bc68` (`SuccubusDissolve`): the die frame as **1 x 100 strips** erased from the top at 33.3 per second (all gone at 3 s) with the edge strip's top pulled up 10 t, x scaled by 1 - t / 3 ("Death draw"); her depth switches 25000 / 10000 (Init, kiss start / latch start, push-off; "Depth"), built with `_set_depth`; render looked at
- [x] 5. Boxes (2026-11-02): vt+0x9c `0x8234bda8` is her own rule (see "Boxes"): disguised = box 0 hurt only + box 1 contact only; latching (`+0xf3bc`) = hurt only, no contact; else both boxes hurt + contact (0x40000009 / 0x40000029). Power ATK `+0xa8`, knock `+0x208`. The meaning of flag bit 0x20 (box 1) is not read
- [x] 6. Shots and child objects (2026-11-02): no shot; children = afterimage object (cosmetic), the kiss blood emitter (cosmetic, droplets of the shared emitter; **breakable no**, no hit region), the fading ghost copy, the death petals (cosmetic); rule 9: nothing she spawns can be hit
- [x] 7. Effects (2026-11-02; 2026-11-09): afterimages (kinds 2 / 4 / 5, 0.4 s, 0.08 s interval), kiss blood, ghost copy (her current anim, mode 1 fade 0.5 s, depth 9999), death dissolve and petals (the ring motion, scale / brightness / depth, rise, launch, drag and braked fall read from the listing) built and free themselves (`succubus_exe_test`); her OPD frames 30 / 31 (hearts) have no caller in the class (unused)
- [x] 8. Hit and death (2026-11-02): hook `0x82348420` (state 0x82348870 ignores every hit; disguised: a hit with the hurt bit wakes her without damage), damaged `0x8235abc8` (`+0xf3c8`), request `0x82348538` and OnDeath `0x823484a8` (afterimage hidden, held player released, death state), death `0x8234a620` (anim 7, cue, sink 4 px/s, dissolve + petals, alpha 255 (1 - t / 3), removed at 3 s)
- [x] 9. Sounds (2026-11-02): SE 0xbf backstep (pick), 0xc0 claw, 0xc2 latch (`0x8234ba28`), 0xc1 each kiss; cues VX_SUCB_ATK2 / ATK3 (pick, random bit 3), VX_SUCB_LAUGH (kiss start), VX_SUCB_OUT (death); hit / hurt sounds are the generic `0x82246df0`; no other cue in her classes (grepped the strings `0x821e4cb4..ce0`)
- [x] 10. Docs: tagged here, FACTS.md row, roadmap lines in M4/ENEMY_ROUTINES.md "Succubus"
- [x] 11. Render `godot/tests/tools/sakyu_render.gd` (disguise, wake, fly, backstep, claw, latch, kiss with blood, both facings, death + 5 s; nothing left) looked at 2026-11-02; test `tests/enemies/succubus_exe_test.gd` (effects free themselves when the owner is removed)
- [x] 12. Tests pass (`succubus_test`, `succubus_los_held_test`, `succubus_exe_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (BT-3, 2026-12-04): Init frame 9 box 0 probes (bottom forced to 0) on `EnemyTerrain`; kiss hold clears the probes and `+0x11d`, release re-registers and sets `+0x11d` = 1, death clears `+0x125` (sinks 4 px/s by her own velocity); `enemy_bt3_terrain_test`, `base_terrain_render.gd succubus`
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
## Routines (checked 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe sakyu --doc <this doc> --godot godot/enemies/<dir>` (2026-10-31, citations taken before this section was added). Every row has its status (checklist step 1, 2026-11-02): FAITHFUL (read + replicated + tested) / INFERRED (built, the guessed part named) / NOT BUILT (why); the Godot function is named after the status. The petal class is the only child class she builds (`0x8234c5f0`); the kiss blood is the shared emitter `0x822287d8` (`BloodEffect`), the afterimage the shared `0x82250a78` (`AfterimageTrail`). What stayed unread: ENEMY_ROUTINES.md "Succubus".

Class: class `sakyu`, factory 0x823476a0, ctor 0x82347450, vtable 0x821e4cf0 (44 slots; base 0x821e1500 = enemy base).

Vtable slots that differ from the base:

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82347620 | 0x7c | doc / - | n/a - node free |
| +0x8 | Load (sprites, sound groups) | 0x82347750 | jump to 0x82240b88 | doc / - | FAITHFUL (generic) - generic load (sprite + sound group, `0x82240b88`) |
| +0xc | Free | 0x823476f0 | 0x5c | - / - | FAITHFUL - the afterimage object is freed with her: `trail` child node |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x823479d8 | 0xcc | doc / - | FAITHFUL - `_physics_process`: first-frame Init + drop, a petrified body lets go of a held player and falls back to the fly hub |
| +0x24 | Draw | 0x823485c0 | ~0x1c | doc / - | FAITHFUL (quad order = part order INFERRED) - `SuccubusDissolve` while dead, base draw otherwise |
| +0x30 | Hit received | 0x82348420 | ~0x84 | doc / enemy_succubus.receive_hit | FAITHFUL - `receive_hit` (state 0x82348870 ignores every hit; disguised: wake, no damage) |
| +0x4c | Set.dat param | 0x823485e0 | ~0x20 | - / - | FAITHFUL - `_init_state`: `param & 0xff` != 0 clears the disguise |
| +0x58 | Death request | 0x82348538 | 0x88 | - / - | FAITHFUL - `kill()` -> `_on_death` |
| +0x68 | Init | 0x82347758 | 0x280 | doc / enemy_succubus._init_state enemy_succubus._sees | FAITHFUL - `_init_state` (+ afterimage object, drop in `stage_objects` EXE_DROP) |
| +0x6c | Aux update (shots, parts) | 0x82347aa8 | 0x584 | doc / enemy_succubus enemy_succubus._sees enemy_succubus._kiss | FAITHFUL solo (the DLL-state gate vt+0x28c and the online packets are not built) - `_kiss` + `_drain` + `_release`: hold in kiss sub 0, damage per 0.3 s, release when removed / not kissing |
| +0x70 | Think | 0x82348210 | 0x210 | doc / enemy_succubus | FAITHFUL - `_think` (state fn, cooldown counter, vel += accel dt) |
| +0x80 | Net sync | 0x82349768 | 0x90 | - / - | NOT BUILT (online) - online sync |
| +0x84 | Damaged but alive | 0x8235abc8 | ~0x14 | doc / enemy_succubus enemy_succubus._on_hit_alive | FAITHFUL - `_on_hit_alive` |
| +0x88 | OnDeath | 0x823484a8 | 0x90 | doc / enemy_succubus enemy_succubus._on_death | FAITHFUL - `_on_death` |
| +0x9c | Register boxes | 0x8234bda8 | 0x848 | doc / - | FAITHFUL (flags 0x40000009 / 08 / 01 / 29; the meaning of bit 0x20 not read) - `hurt_boxes` / `contact_boxes` |

Class-private functions reached from the slots (43; each to check):

| function | size | first reached from slot | calls private | cited (doc / godot) | status |
|---|---|---|---|---|---|
| 0x82347620 | 0x7c | +0x0 |  | doc / - | n/a - node free |
| 0x823476f0 | 0x5c | +0xc |  | - / - | FAITHFUL - the afterimage object is freed with her: `trail` child node |
| 0x82347750 | jump to 0x82240b88 | +0x8 |  | doc / - | FAITHFUL (generic) - generic load (sprite + sound group, `0x82240b88`) |
| 0x82347758 | 0x280 | +0x68 | 0x8234b588 0x823489b0 0x82348600 | doc / enemy_succubus._init_state enemy_succubus._sees | FAITHFUL - `_init_state` (+ afterimage object, drop in `stage_objects` EXE_DROP) |
| 0x823479d8 | 0xcc | +0x10 | 0x82348b10 | doc / - | FAITHFUL - `_physics_process`: first-frame Init + drop, a petrified body lets go of a held player and falls back to the fly hub |
| 0x82347aa8 | 0x584 | +0x6c | 0x82348030 0x82349da8 | doc / enemy_succubus enemy_succubus._sees enemy_succubus._kiss | FAITHFUL solo (the DLL-state gate vt+0x28c and the online packets are not built) - `_kiss` + `_drain` + `_release`: hold in kiss sub 0, damage per 0.3 s, release when removed / not kissing |
| 0x82348030 | 0x1e0 | +0x6c | 0x8234b588 0x82349da8 | - / - | NOT BUILT (online) - online packet that applies a remote hold |
| 0x82348210 | 0x210 | +0x70 |  | doc / enemy_succubus | FAITHFUL - `_think` (state fn, cooldown counter, vel += accel dt) |
| 0x82348420 | ~0x84 | +0x30 | 0x82348870 | doc / enemy_succubus.receive_hit | FAITHFUL - `receive_hit` (state 0x82348870 ignores every hit; disguised: wake, no damage) |
| 0x823484a8 | 0x90 | +0x88 | 0x8234a620 | doc / enemy_succubus enemy_succubus._on_death | FAITHFUL - `_on_death` |
| 0x82348538 | 0x88 | +0x58 | 0x8234a620 | - / - | FAITHFUL - `kill()` -> `_on_death` |
| 0x823485c0 | ~0x1c | +0x24 |  | doc / - | FAITHFUL (quad order = part order INFERRED) - `SuccubusDissolve` while dead, base draw otherwise |
| 0x823485e0 | ~0x20 | +0x4c |  | - / - | FAITHFUL - `_init_state`: `param & 0xff` != 0 clears the disguise |
| 0x82348600 | 0x1cc | +0x68 | 0x8234a9f8 0x8234ab38 0x8234b430 0x8234b278 0x8234b138 0x823487d0 | doc / enemy_succubus._face_player enemy_succubus._think | FAITHFUL - `_think` HIDDEN |
| 0x823487d0 | 0x9c | +0x68 | 0x82348600 | doc / enemy_succubus._think | FAITHFUL - `_think` REACT |
| 0x82348870 | 0x9c | +0x30 | 0x82348910 | doc / enemy_succubus._think | FAITHFUL - `_think` WAKE |
| 0x82348910 | 0x9c | +0x30 | 0x82348b10 | doc / enemy_succubus._think | FAITHFUL - `_think` WAKE2 |
| 0x823489b0 | 0x15c | +0x68 | 0x8234a9f8 0x8234ab38 0x8234b430 0x82348b10 | doc / enemy_succubus._think | FAITHFUL - `_think` WAIT |
| 0x82348b10 | 0x284 | +0x10 | 0x8234a9f8 0x8234ac10 0x8234b430 0x8234b6a0 0x8234b7d0 0x8234ab38 | doc / enemy_succubus._fly | FAITHFUL - `_fly` |
| 0x82348d98 | 0x238 | +0x10 | 0x8234ba28 0x8234b7d0 | doc / enemy_succubus enemy_succubus._approach | FAITHFUL - `_approach` |
| 0x82348fd0 | 0x3d0 | +0x10 | 0x8234b7d0 0x82348b10 | doc / enemy_succubus._lunge | FAITHFUL (afterimage kind 2, anim pause at 0.65, leave outside [0.65, 0.7)) - `_lunge(false)` |
| 0x823493a0 | 0x3c8 | +0x10 | 0x8234b7d0 0x82348b10 | doc / enemy_succubus._retreat | FAITHFUL (anim speed 3, kind 5, pause 0.48, leave outside [0.48, 0.53)) - `_retreat` |
| 0x82349768 | 0x90 | +0x80 |  | - / - | NOT BUILT (online) - online sync |
| 0x823497f8 | 0xc0 | +0x10 |  | - / - | NOT BUILT (online) - online latch packet (only called with the online flag) |
| 0x823498b8 | 0x4ec | +0x10 | 0x8234b588 0x8234a9f8 0x8234adc8 0x823497f8 0x8234b7d0 0x82348b10 ... | doc / enemy_succubus._lunge | FAITHFUL (kind 4, +0xf3bc, pause 0.43, window [0.43, 0.51)); the same-frame fall-through after a touch is not replicated - `_lunge(true)` |
| 0x82349da8 | 0x878 | +0x6c | 0x8234b7d0 0x8234a8d0 0x8234b588 0x82348b10 | doc / enemy_succubus._kiss | FAITHFUL (ghost + blood + paused anim 1 + floor snap) - `_kiss` |
| 0x8234a620 | 0x2ac | +0x58 | 0x8234bb38 | doc / enemy_succubus enemy_succubus._death | FAITHFUL (petal motion INFERRED, see `SuccubusPetal`) - `_death` |
| 0x8234a8d0 | 0x124 | +0x6c |  | - / - | FAITHFUL (2026-11-09: sprite effect `0x82233840` of her set at depth 10000 - 1, playing the body part's current anim (vt+0x08) from its start at the old point, `0x822338e0(0.5, mode 1)` = alpha 1 -> 0 over 0.5 s) - `_ghost` |
| 0x8234a9f8 | 0x140 | +0x10 |  | doc / enemy_succubus._dir | FAITHFUL - `_rel` |
| 0x8234ab38 | ~0xd4 | +0x10 |  | doc / enemy_succubus._sees | FAITHFUL - `_sees` |
| 0x8234ac10 | ~0x1b8 | +0x10 |  | doc / enemy_succubus enemy_succubus._in_front | FAITHFUL - `_in_front` |
| 0x8234adc8 | 0x370 | +0x10 |  | doc / enemy_succubus._touch_player | FAITHFUL - `_touch_player` (frame box 1 only; a 1-box frame never touches) |
| 0x8234b138 | ~0x13c | +0x68 |  | doc / enemy_succubus enemy_succubus._in_front | FAITHFUL - `_in_front` |
| 0x8234b278 | ~0x1b4 | +0x68 |  | doc / enemy_succubus enemy_succubus._in_front | FAITHFUL - `_in_front` |
| 0x8234b430 | 0x154 | +0x10 |  | doc / enemy_succubus._sees | FAITHFUL - `_los` |
| 0x8234b588 | 0x118 | +0x68 |  | - / - | FAITHFUL (2026-11-09) - part depth = global + id x 0.001; the globals are 10000 / 25000 from static inits (they read zero in the image) - `_set_depth` |
| 0x8234b6a0 | 0x130 | +0x10 | 0x823493a0 0x82348d98 | doc / enemy_succubus enemy_succubus._pick | FAITHFUL - `_pick` |
| 0x8234b7d0 | 0x254 | +0x10 |  | doc / enemy_succubus._wall_ahead | FAITHFUL (ledge segment 18 px + wall ray at y - 32); ray length 8 INFERRED (f1 not tracked) - `_wall_ahead(side)` |
| 0x8234ba28 | 0x110 | +0x10 | 0x82348fd0 0x823498b8 | doc / enemy_succubus._approach | FAITHFUL - `_approach` sub 2 |
| 0x8234bb38 | 0x130 | +0x58 | 0x8234c5f0 | doc / - | FAITHFUL - `_death` (3 petals per 0.0429 s for 1.5 s at (x, y - 5)) |
| 0x8234bda8 | 0x848 | +0x9c |  | doc / - | FAITHFUL (flags 0x40000009 / 08 / 01 / 29; the meaning of bit 0x20 not read) - `hurt_boxes` / `contact_boxes` |
| 0x8234c5f0 | 0xbc | +0x58 |  | - / - | FAITHFUL (layout) - `SuccubusPetal.spawn` (ctor) |
| 0x8235abc8 | ~0x14 | +0x84 |  | doc / enemy_succubus enemy_succubus._on_hit_alive | FAITHFUL - `_on_hit_alive` |

Child objects (vtables constructed or referenced by the private code):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x8234bda8 | - / -; - / - | FAITHFUL (host) - stage box region base (registered by `0x8234bda8`) |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x8234bda8 0x8234adc8 | - / -; - / - | FAITHFUL (host) - stage box region (the registered boxes) |
| 0x821e4da0 | ctor | 0x8234c5f0 | +c 0x8234c908, +40 0x8234c6b0 | 0x8234c5f0 | - / -; - / - | FAITHFUL (layout) - `SuccubusPetal.spawn` (ctor) |

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): `0x82347aa8` writes the eye point P + (0, -21) (`0x821f9780`) (CONFIRMED); built AIM-2 (`enemy_aim_box_test`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".
