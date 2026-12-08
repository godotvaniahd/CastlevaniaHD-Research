# Skeleton Gunman (`fu_sg`)

> **Naming check (2026-10-31):** the Godot folder `godot/enemies/skeleton_gunman/` implements **`fu_sg`** (Skeleton Gunman, EnemyParam row 35), not YA_SK7. Evidence: `enemy_skeleton_gunman.gd` line 1 (`Skeleton Gunman ("fu_sg")`, factory 0x822e2498, vtable 0x821e35a8, which are the fu_sg values in the Routines section below), lines 67-68 (squad mates spawned as `"name": "fu_sg"`, params 1 and 2), `enemy_gunman_bullet.gd` line 11 (`DIR := "res://assets/enemies/fu_sg"`). Neither file mentions `YA_SK7` or `ya_sk7`. The earlier claim that this folder was YA_SK7 (ENEMY_ROUTINES.md) was wrong. fu_sg is placed only in stage 00_07 (3 placements, normal and hard; `stage00_07_set*.json`); no other stage places it. YA_SK7 is a different class (Nova Skeleton, row 40, factory 0x822ea428) with no Godot code: see [YA_SK7.md](YA_SK7.md).

Enemy class from the exe's spawner table (`0x821ddc00..`, ENEMY_AI.md). Source: patched `default.xex` 0.0.2.4, decompile + listings + constants read from `_scratch/rebuild/default.pe` (checklist run 2026-11-02, Sonnet). Tags as in METHOD.md. Godot: `godot/enemies/skeleton_gunman/` (`enemy_skeleton_gunman.gd`, `enemy_gunman_bullet.gd`); sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `fu_sg`).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (squad of three, position = frame pivot (102, 24), 16 px above the feet, first-frame drop with the Init floor probe, set.dat facing wins over the Init mode entry)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (3 modes, 10 subs, sight test, walk directions read from the listing lanes; the anim step counter meaning INFERRED, below)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (pivot (102, 24) on every frame, mirror about it; z depth not replicated)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (base `0x82245af8`, one box per frame = body + contact; kept while dying)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (flash + bullet from the ctors, NOT breakable CONFIRMED; **2026-11-15 (Opus)**: the bullet's end = the generic contact check `0x82482ac0` with the pre-check on (`+0x15e` = 1, ctor `0x824efca4`: the forward trace of DLC_ENEMIES.md "Tile-contact pre-check byte"; corrected 2026-11-27, was read as "another room than the launch room `+0x15f`, or a non-zero tile byte `0x823c2230`" at the point; Godot: AL-I-15 built 2026-11-27) + its tile slot vt+0x6c `0x824ef830` (removed unless the tile byte has bit 0x20 or 0x10: it flies through one-way ledges and the 0xa1 / 0xd1-type slope cells, ends on solid tiles, plain slope cells, water and room borders), built; the flash's launch slot vt+0x60 is called by the shot driver `0x82482128` on its first update (once), so flash, bullet and SE 0x6d come together as built; `+0x170` = 0.1 has no reader in the bullet's slots)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (death sparks = p_com00 anim 0 every 0.02 s; muzzle flash; both free themselves)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (no overrides but OnDeath; 1.5 s fade with SE 0x38 + sparks)
- [x] 9. Sounds: every SE / voice id and its trigger
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (`skeleton_gunman_render.gd`, `skeleton_gunman_exe_test`)
- [x] 12. Tests pass (`skeleton_gunman_exe_test`, `skeleton_gunman_spawn_test`, `kick_hit_test`, shared enemy tests)
- [x] 13. Terrain and base hooks (BT-3, 2026-12-04): Init foot probe (0, box bottom - 1 - pivot = 15) on `EnemyTerrain`, `+0x11d` = 1 (ctor), base fall / landing; no head / wall probes in the exe (`enemy_bt2_terrain_test`, `base_terrain_render.gd skeleton_gunman`)|
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Class and data (CONFIRMED)
- Factory `0x822e2498` (0xf3e8 bytes), ctor `0x8223fbb0`, vtable `0x821e35a8` (44 slots). Own slots: +0x00 destructor `0x822e2440`, +0x08 Load = base (`0x82347750` -> `0x82240b88`: sprite load only), +0x4c set.dat param `0x822e2198`, +0x68 Init `0x822e2538`, +0x6c shot request `0x822e2768`, +0x70 Think `0x822e2838` -> `0x822e2840`, +0x88 OnDeath `0x822e3180`. No override of +0x30 / +0x58 / +0x84 / +0x9c (all base).
- OPD `p_fu_sg.opd`: 30 frames, every frame pivot **(102, 24)**; frames 0..22 body box (94, 10, 16, 30) (frame 26 (94, 3, 14, 37)), frames 23..25 (93, -7, 12, 47) (standing guard), frames 27..29 = the muzzle flash (no boxes). Anims: `A_GUN_0` shoot (12 steps, 86 ticks; frames 7..11 raise the rifle, steps 5.. recoil), `A_GUN_1` reload, `A_GUN_2` stand up (0, 26, 25), `A_GUN_3` walk (25, 24, 23, 24, 25; 36 ticks, looped), `A_GUN_4` crouch (25, 26, 0), `A_GUN_5` flash (27, 28, 29, 1 tick each).
- The exe position `+0x58` is the frame pivot; the box bottom (the feet, Godot `position`) is 16 px lower (canvas 40 - 24). Godot `origin_shift (-102, -40)`, `FEET_BELOW = 16`.
- Fields: state `+0xf3a4`, sub `+0xf3a8`, death time `+0xf3ac`, clock `+0xf3b0` (state 6: spark clock), reload clock `+0xf3b4`, range `+0xf3b8`, shot done `+0xf3bc`, shot request `+0xf3bd`, sight flag `+0xf3c4`, SE clock `+0xf3c8`, cue bits `+0xf3cc`, target point copy `+0xf3d8 / +0xf3dc`. Sprite `+0x4c` = playing flag: **every anim start (`0x8225cec0`: sprite, anim, loop, force, `+0x4c`) writes it 1**; the watch / guard states write it 0.

## Spawn (checklist 2)
- **Set.dat param** (vt+0x4c `0x822e2198`): param 0 -> state 3 and **two more gunmen** (`0x8224c478`, class `0x821e1790`) at `+0x50 x + d x 48` (param 1, `0x821c0324`) and `x + d x 24` (param 2, `0x821cba90`), same y, same flip, d = **+1 when `+0x78` < 0 (faces left: behind it), -1 facing right**; param 1 -> state 4, any other -> state 5. 00_07 places 3 squads (9 gunmen): `(1600, 1340)` flip 1, `(3530, 1200)` flip 0, `(2970, 1079)` flip 1. Godot `EnemySkeletonGunman.mates()` called by `StageObjects._add_static_enemy` (the normal spawner; `skeleton_gunman_spawn_test`). 00_07 itself is still in `StageObjects.EMPTY_STAGES` (map only), so none appear in the game until that stage is released.
- **Init** (`0x822e2538`): range `+0xf3b8` by state 3 / 4 / 5 = **320 / 368 / 344** (`0x821db778`, `0x821df9f0`, `0x821df9f4`), starts anim 0 / 1 / 3 (loop 0; the mode entry restarts 0 and 1), calls the mode entry with the range test, then **mirrors the sprite by `+0x78` (vt+0x70(2) when `+0x78` > 0): the set.dat facing wins over the entry's face-the-player**, `+0x4c = 0`, clears the clocks, cue bits and shot flag, and registers the floor probe `(0, box 0 bottom - 1)` (`0x82243ac0`).
- **First-frame drop**: no `+0x11d` write; the registered probe makes the generic first-update drop (`0x82240cb0`) put the probe row on the floor, as the Axe Knight. The set.dat point is the pivot: Godot adds 16 px (`FEET_BELOW`), `EXE_DROP` 0, `EXE_RAY_DY` -16 (100 px ray from the pivot). In 00_07 all 9 stand on the floor (`skeleton_gunman_spawn_test`).
- Sound group: none (Load = base).

## State machine (Think `0x822e2840`; checklist 3)
Active modes 0 / 1 / 2 run the mode functions; watch states 3 / 4 / 5 run the sight test `0x822e37b8` each update and, when it sets the flag `+0xf3c4`, the mode entry (`0x822e3210` / `0x822e3370` / `0x822e34f0`, param 1 = with the range test). Mode-end entries use param 0 = the **room test only** (`0x822e3648`): the next mode starts whenever the player is in the same room; otherwise the watch state of that mode (anim paused, `+0x4c = 0`).
- **Sight** (`0x822e37b8`): room at the target point (`+0x60` / `+0x64`, the player's body middle) = room at part 0 (`0x823c3150`, `0x822400e0` = the exe point), and with the range: target x within `[x, x + R]` when the sprite is mirrored (faces right, vt+0x74 == 2) else `[x - R, x]`, and target y in **`[y - 48, y + 24]`** (`0x821f89e0`, `0x821f8950`) of the part point (the pivot).
- **Mode entry**: sub / clock reset, cue bits 0; mode 0: anim 0 (no loop), sub 0; mode 1: anim 1, sub 4, reload clock 0; mode 2: sub 7, `+0x4c = 0`, vel 0, no anim change. Then the sight flag, the sprite faces the player (mirrored when `+0x60` - part x >= 0), seen -> state = mode (the anim start leaves `+0x4c` = 1), not seen -> watch state, `+0x4c = 0`.
- **Mode 0 shoot** (`0x822e2c30`; clock `+0xf3b0`): sub 0: `+0x4c = 1`; anim step counter (sprite `+0x58` & 0xffff) == 4 clears the shot-done flag, == 6 with the flag clear sets the request `+0xf3bd` (the aux slot `0x822e2768` then makes the flash and sets the flag; one shot per pass); at **2.333 s** (`0x821db74c`) -> sub 1, anim 2 (no loop). Sub 1: at **0.5 s** (`0x82103838`) -> sub 2, anim 3 (loop), **vx = 24 x `+0x78` x -1** (backwards; `0x821f8950`, `0x821f8a50`). Sub 2: at **2.0 s** (`0x821d8f38`) -> sub 3, anim 4 (no loop), vx 0. Sub 3: at 0.5 s -> reload mode entry (room only).
- **Mode 1 reload** (`0x822e2e30`): sub 4: reload clock `+0xf3b4`: **SE 0x6e at 0.567 s** (`0x821dfb68`), **SE 0x6f at 1.667 s** (`0x821df980`), once each (cue bits); at **3.667 s** (`0x821db768`) -> sub 5, anim 2. Sub 5: at **0.667 s** (`0x821db770`) -> sub 6, anim 3, **vx = 24 x `+0x78`** (forward: no -1 factor in the listing). Sub 6: at 1.0 s (`0x82102fdc`) -> mode 2 entry.
- **Mode 2 guard** (`0x822e3018`): sub 7: `+0x4c = 0` (paused on the pose it ended in), at 3.667 s -> sub 8, anim 3, `+0x4c = 1`, vx = 24 x `+0x78`. Sub 8: at 1.0 s -> sub 9, anim 4, vx 0. Sub 9: at 0.667 s -> shoot mode entry.
- **The walk direction is the set.dat facing `+0x78`, never the sprite facing** (the sprite turns to the player at each mode entry; the body keeps walking along `+0x78`). Net per cycle: -48 + 24 + 24 = 0 px. Param 1 starts in the reload mode, param 2 in the guard mode, so a squad fires in turn.
- Move = base `0x82241f10` (pos += vel dt) then the base collision `0x82243ea8` (+0x125 set by the one Init foot probe): **gravity and landing only, no wall probe** (BT-3 built 2026-12-04: `EnemyBase.exe_terrain` with one foot (0, 15), `exe_pt` (0, -16); no own fall code).
- INFERRED: the anim step counter `+0x58` is the step index of the playing anim (= Godot `spr.frame`; the OPD steps carry no event ids and Gergoth's doc uses the same counter as a step index); step 6 of anim 0 is the frame-2 recoil step. Godot `_mode_shoot`, `_mode_reload`, `_mode_stand`, `_enter`, `_sees`.

## Draw (checklist 4)
Every frame pivot (102, 24) = the exe position; all frames mirror about the pivot (the wide guard frames 23..25 included: Godot `_pivot_x() = 0`; the base used the body-box centre, which moves 3 px). Draw depth `id x 0.001` not replicated (shared enemy band). The art faces left (`art_dir -1`); mirrored = faces right.

## Boxes (checklist 5)
Base `0x82245af8`: one OPD box per body frame -> body + contact `0x40000009`, power ATK; frames 27..29 (flash) have none. The slot is not gated by death (witch doc, same base), so the fading body keeps its boxes (`contact_damage` still returns 0 once HP <= 0). Godot base `hurt_boxes` / `contact_boxes`.

## Shots (checklist 6)
- **Flash** `0x824ef958` (vtable `0x821ece00`, base shot `0x82534a18` with (8, 1) = the learningset row): created by the aux slot `0x822e2768` when the request flag is set: owner id, position = part 0 (`0x822400e0`), flip arg = 1 when the body sprite is NOT mirrored (faces left). vt+0x08 load `0x824efa40` loads fu_sg anim 5 (dead if it fails), vt+0x60 launch `0x824efa88`: sprite mirror = `-(flag == 0) & 2`, **makes the bullet and plays SE 0x6d at the flash position**, vt+0x68 update `0x824efb38`: removed when the anim has looped (3 ticks = 0.05 s). INFERRED: vt+0x60 runs once when the flash is created (call site not traced).
- **Bullet** `0x824efb68` (vtable `0x821ece98`, 0x17c bytes, same base): no sprite (vt+0x08 = stub), position = flash `(x, y - 10)` (`0x821f89d0`), **vx = +-500** (`0x821cbb08`, left when the flash flag is set), vy 0, field `+0x170 = 0.1` (`0x821037d8`, read by nothing found), flags `+0xb0` = the shot base value (`0x40000002`; Godot `0x40000001`); box `0x824efcb0` = x +-2, y +-1 (`0x821f8940`, `0x821f8ab0`) swept by `0x823c4c40` along the velocity; base update `0x82482128` + age `0x8250e7e0`: **removed after 20 s** (`0x820f8cdc`). vt+0x30 `0x8249c280`: `+0x17 = 1` (removed) when it is hit; the result callback vt+0x6c `0x824ef830`: removed unless the result has bit 0x10 / 0x20. Power = owner ATK (`0x82533878`). Godot `EnemyGunmanBullet` (hits the player through `stage.bones`, `on_player_hit` removes it; the old code spawned it at the muzzle with a 10 s life, INFERRED).
- Flash `+0x15e` (Opus 2026-11-28): the flash ctor writes the tile pre-check byte (`0x824ef9c4`), but its vt+0x6c is the empty stub `0x825f4170`: no tile reaction, nothing to build (M2/22 (b)5).
- **Breakable: NO** (rule 9). The bullet's flags carry no bit 8 (ctor `0x824efb68` / base `0x82481d60` never OR it; the SHOT_FLAGS.md scan of 2026-10-30 lists the classes that do, the gunman is not one): a player attack passes through it and the kick does not bounce (`kick_hit_test`). The muzzle flash is cosmetic.
- Tile contact (read 2026-11-15): `0x82482ac0` reports a contact on a room change or a non-zero tile byte; the bullet's vt+0x6c `0x824ef830` returns for tile bytes with bit 0x20 / 0x10 and else sets `+0x17` (removed). Godot probes every 4 px of the sweep (`_contact_ends`).

## Effects (checklist 7)
- Muzzle flash: fu_sg anim 5 drawn at the exe position with the frame pivots (muzzle about 35 px in front, 8 up), mirrored about the pivot when it faces right; frees itself (`animation_finished`).
- **Death sparks** (state 6, `0x822e2840`): one p_com00 effect (`0x8222d4d0` type 0 = `ani_fire00`, EFFECTS.md) **every time the clock `+0xf3b0` passes 0.02 s** (`0x821c2cb4`; at 60 Hz that is every second update, about 30 per second) at part 0 + (**+6 when mirrored, -6 otherwise** (`0x821bd5bc`, `0x821dacec`) + frand(-12, 12), frand(-24, 24)), velocity (0, -5) (`0x821d8f54`), acceleration (0, -frand(100, 400)); plays once and frees itself (`FxSprite`; `skeleton_gunman_exe_test` checks nothing stays). The depth argument (`0x828f66a8 + 0x82920044`) is not replicated (EFFECT band).

## Hit and death (checklist 8)
- vt+0x30 hit received, vt+0x58 death request, vt+0x84 damaged: base (no override). Contact / hurt: base boxes.
- **OnDeath `0x822e3180`**: base OnDeath `0x82247990` (rewards / drops), `+0xf3ac = 1.5` (`0x821c67c8`), state 6, clocks 0, vel 0 (`0x82931880`), `+0x4c = 0` (anim frozen on its frame). **State 6**: SE clock `+0xf3c8` > 0.06 s (`0x821c4cc8`) -> reset + **SE 0x38** at part 0; spark clock (above); `+0xf3ac -= dt`; when < 0: state 7, sprite hidden (vt+0x20 0), `+0x15 = 0`, vt+0x44(0) = removed. Colour every update = `(v >> 1) x 0x1010100 + v` with `v = +0xf3ac x 170` (`0x821dab00`): RGB and alpha fall together from 255 to 0 over the 1.5 s (Godot `Color(c, c, c, c)`, as the Une). State 7: nothing.
- Godot `_on_death`, `_dying`, `_debris`; nothing is left 5 s after (`skeleton_gunman_render.gd` prints "left: 0").

## Sounds (checklist 9)
| action | cue | call site |
|---|---|---|
| shot (flash launch) | SE 0x6d `SE_EN_S_GUNMAN_RIFLE` at the flash | `0x824efa88` |
| reload, shell ejected (0.567 s) | SE 0x6e `SE_EN_S_GUNMAN_SHELL` at part 0 | `0x822e2e30` |
| reload, load (1.667 s) | SE 0x6f `SE_EN_S_GUNMAN_SOUTEN` at part 0 | `0x822e2e30` |
| dying (every 0.06 s) | SE 0x38 `SE_EN_ZAKO_OUT_SMALL` at part 0 | `0x822e2840` |

No voice, no footsteps, no wake sound; the hit / hurt sounds are the generic `0x82246df0`.

## Routines (checklist step 1, read 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe fu_sg --godot godot/enemies/skeleton_gunman` (2026-10-31). Class `fu_sg`, factory `0x822e2498`, ctor `0x8223fbb0`, vtable `0x821e35a8` (44 slots; base `0x821e1500` = enemy base).

| slot | role | function | size | Godot | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | `0x822e2440` | 0x58 | (node free) | FAITHFUL |
| +0x8 | Load (sprite only, base) | `0x82347750` -> `0x82240b88` | jump | `EnemyBase.setup` | FAITHFUL |
| +0x4c | Set.dat param (mates) | `0x822e2198` | 0x2a4 | `mates`, `param`, `StageObjects._add_static_enemy` | FAITHFUL |
| +0x68 | Init | `0x822e2538` | 0x22c | `_init_state`, `_enter` | FAITHFUL |
| +0x6c | Aux update (shot request) | `0x822e2768` | 0xcc | `_fire` | FAITHFUL (flash launch at once: INFERRED timing) |
| +0x70 | Think | `0x822e2838` -> `0x822e2840` | jump | `_think`, `_mode_shoot`, `_mode_reload`, `_mode_stand`, `_dying` | FAITHFUL |
| +0x88 | OnDeath | `0x822e3180` | 0x8c | `_on_death` | FAITHFUL |

Class-private functions (all read): `0x822e2c30` shoot, `0x822e2e30` reload, `0x822e3018` guard, `0x822e3210` / `0x822e3370` / `0x822e34f0` mode entries, `0x822e3648` room test, `0x822e37b8` sight test (Godot `_mode_*`, `_enter`, `_sees`).

Child objects: flash vtable `0x821ece00` (ctor `0x824ef958`, slots +8 `0x824efa40`, +0x60 `0x824efa88`, +0x68 `0x824efb38`) and bullet vtable `0x821ece98` (ctor `0x824efb68`, +0x30 `0x8249c280`, +0x6c `0x824ef830`, +0x78 `0x824efcb0`): built as `EnemyGunmanBullet` (the flash is drawn inside it). Values FAITHFUL; INFERRED: the tile-contact end and the flash launch timing.

Shared helpers called (not walked): `0x82241df0`, `0x825fc588`, `0x8224c478` (enemy spawn), `0x8225cec0` (play anim, read), `0x822400e0` (part point), `0x82243ac0` (floor probe), `0x82247990` (base OnDeath), `0x82534a18` (shot base), `0x8222d4d0` (p_com00).
