# Une (`sf_une`)

Source: patched `default.xex` 0.0.2.4, decompile of the factory, Init, Think, wake test and OnDeath; `ppcd.py` for the factory and the hit hook; float constants read from the PE image; 2026-10-30. Tags as in ENEMY_AI.md. Godot (built 2026-10-30): `godot/enemies/une/enemy_une.gd`, test `tests/enemies/une_test.gd`.

Agrees.

## Class
- Not a chapter 1 class: CHAPTER2_ENEMIES.md said "built in ch.1" (wrong; stage00_00 places no `sf_une`), and CAMERA.md / COMBAT.md gave the `last` class (vtable 0x821e2748) the name sf_une (a one-entry shift in the name table, fixed 2026-10-30).
- Name string `0x821e1708` "sf_une". Factory `0x82354a40` (0xf3b8, the ctor is inlined: base ctor `0x8223fbb0`, vtable `0x821e4fe0`, `+0xf3a4` state 0, `+0xf3a8` = 0x80, `+0xf3ac` = 0x40, `+0xf3b0` = 0.0, `+0xf3b4` = 0). Dtor `0x823549e8`. Own slots: +0x08 load `0x82354b00`, +0x68 Init `0x82354b68`, +0x70 Think `0x82354e58`, +0x84 damaged `0x82354c10`, +0x88 OnDeath `0x823554d8`. CONFIRMED.
- EnemyParam row 12 (HP 1). OPD `sf_une`: 28 canvas-origin frames, 7 anims: 0 A_UNE0 sprout (frames 0..3, 20 ticks), 1 A_UNE1 bite (4..7, 24 ticks loop), 2 / 3 a copy of 0 / 1 (frames 8..15), 4..6 small effect frames. Only 0 and 1 are played by this class.

## Behaviour (CONFIRMED unless tagged)
- **Load `0x82354b00`**: base load, `0x82242c88(this, 0)` adds one part to list `+0xf8` (shown), the body (list `+0x108`) is hidden. The added part is read as OPD frame 0 (the 8 x 8 bud, box 6 x 6) (CONFIRMED 2026-10-31: the argument of `0x82242c88` is a frame index, SOUNDS.md).
- **Init `0x82354b68`**: body box from the `+0xf8` part's box (vt+0x84), y0 / y1 shrunk by 1, then `0x82243b90`; no `+0x11d` write, so the generic first-frame floor drop applies (ENEMY_AI.md): the probe (y1 - 1 = pivot + 1) goes on the floor (read 2026-10-31). Since 2026-11-02 the object position is the frame pivot (63, 63): Godot `origin_shift` (-63, -63), `BodyProbe.exe_drop` p_off 2 (position.y = surface - 2; the +-1 px floor row convention INFERRED). Before this the Une hung 24 / 25 px above the floor on every 00_01 spawn (V: "plant in air"); test `chapter2_spawn_drop_test.gd`.
- **State 0 hidden**: wakes when `+0xf3b4` is set (any hit, vt+0x84) or `0x82354c28` is true: the target point `+0x60` (the player's body middle, feet - 20.5) inside the open box +-128 x +-64 (ints, truncated toward zero) around body part 0 of the bud list (`0x822400e0(this, 0, 1)` = the object position), and the room id (`0x823c3150`) at both points equal, or else no wall on the line part point -> target point (`0x823c37d0`, mode 3). Then SE **0x99** at the position, state 1.
- **State 1**: hides the `+0xf8` part, shows the body, plays anim 0 once (`0x8225cec0`), `+0x1c8` = 1, state 2. **State 2**: when the anim ends, anim 1 looped, state 3. **State 3**: nothing (bites in place for good; never moves or turns).
- **OnDeath `0x823554d8`**: base OnDeath, body part `+0x4c` = 0 (the anim is paused on its frame), timer 0, debris `0x823551a8` and a puff `0x823553c8` at body part 0 (`0x822400e0(this, 0, 0)` = the object position), SE **0x38**, state 4. **State 4**: both parts get the colour (c, c, c, c), c = 255 - int(t x 2 x 255), for **0.5 s**, then hidden (`+0x15` = 0, vt+0x44), state 5.

## INFERRED / gaps (Godot)
- (Closed 2026-11-02: the anchor is the frame pivot (63, 63); the bud is the base-registered box of the visible part list +0xf8, one box = body + contact.)
- The line of sight uses the stage line probe `0x823c37d0` mode 3 (`StageHit.ray_hit`, 2026-10-31, STAGES.md "Line probe") between body part 0 (= the position) and the target point `+0x60` (CONFIRMED 2026-11-02). `+0x1c8` meaning unknown (write-only in the code read). Open: the flame blob wobble terms (shared), the +-1 px floor row convention of the drop, the part offset of the bud (vt+0x3c read as 0: nothing writes it).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn (2026-11-02): factory `0x82354a40`: wake box +-128 x +-64 (`+0xf3a8` / `+0xf3ac`), `+0xf3b4` = 0; the set.dat param (vt+0x4c) and the flip are **unused** (no override; Load / Init / Think never call the sprite flip `vt+0x70`), so she is never mirrored (Godot: `facing = art_dir`). Load adds the bud part (OPD frame 0), hides the body; Init: bud box with y0 / y1 -1 -> `0x82243b90`; generic first-frame drop; **placement fixed: the object position is the frame pivot (63, 63)** (every frame, OPD +0x21 / +0x23, exe `0x823d34e0`), was canvas (64, 66) INFERRED; the probe y1 - 1 = pivot + 1 on the floor row -> position.y = surface - 2. Sound group generic (`0x82240b88`)
- [x] 3. State machine (2026-11-02): states 0..5 re-read; fixed: the wake test uses the target point `+0x60` (the player's body middle, feet - 20.5; was the feet) against the object position with **int** truncation (|dx| < 128, |dy| < 64 on the truncated values), and the line probe runs part point -> target point (was 8 px above both feet); the wake test result is ORed with the hit flag. State 1 writes `+0x1c8` = 1: written only here and by the base ctor, no reader in enemy code found (scan of the .text for lbz / stb with displacement 0x1c8: the readers `0x823ea8dc`, `0x824a478c`, `0x8254ba64` are other classes)
- [x] 4. Draw (2026-11-02): base draw (no +0x24 override), two part lists: bud `+0xf8` (shown) and body `+0x108` (hidden until state 1: `vt+0x20(0 / 1)`); one facing only (never mirrored); frames 0..3 sprout (20 ticks), 4..7 bite loop (24 ticks); both parts share the position
- [x] 5. Boxes (2026-11-02): vt+0x9c is the base `0x82245af8`, which registers both part lists (`+0x108`, then `+0xf8`) with the same rule: 1 box = body + contact (0x40000009; the contact bit is cleared while `+0x1d0` = 0, set to 1 by the base ctor `0x8223fda0` and never changed here), power ATK (`+0xa8`), knock `+0x208`; every Une frame has one box (6 x 6 bud, up to 18 x 15 bite). Hidden parts register nothing
- [x] 6. Shots and child objects (2026-11-02): none (rule 9: nothing to break); the flame blobs, sparks and emitters of her death are cosmetic (no box, no HP)
- [x] 7. Effects (2026-11-02; wobble closed 2026-11-08): debris emitter (x, y + 8; radius 4, 0.5 s, 21 flame blobs) and puff emitter (x, y - 8; radius 7, 0.5 s, 20 sparks) built from the exe values, **now at the object position** (was the centre of the first hurt box, INFERRED); they free themselves (`une_test`, `une_exe_test`); the flame blobs use the shared `FxBlob`, which has the wobble terms of `0x82497288` since 2026-11-07
- [x] 8. Hit and death (2026-11-02): damaged-but-alive `0x82354c10` sets `+0xf3b4`; HP 1 so a damaging hit kills; OnDeath `0x823554d8`: base OnDeath, body anim paused (`+0x4c` = 0, **new**), timer 0, debris + puff, SE 0x38, state 4; state 4 fades **both parts with the colour (c, c, c, c), c = 255 - int(t x 2 x 255)** for 0.5 s (RGB darkens with the alpha, **new**; was alpha only), then hidden and removed
- [x] 9. Sounds (2026-11-02): SE 0x99 at the wake (position `+0x58`), SE 0x38 at the death; no other cue in her class; hit / hurt sounds are the generic `0x82246df0`
- [x] 10. Docs: tagged here, FACTS.md row, roadmap lines in M4/ENEMY_ROUTINES.md "Une"
- [x] 11. Render `godot/tests/tools/une_render.gd` (hidden bud, sprout, bite, both set.dat facings, death + 5 s; nothing left) looked at 2026-11-02; effects-free test in `une_test` / `une_exe_test`
- [x] 12. Tests pass (`une_test`, `une_exe_test`, `chapter2_spawn_drop_test`, `enemy_flip_test`, `enemy_first_frame_place_test`, `all_enemy_sprites_test`)
- [x] 13. Terrain and base hooks (BT-5, 2026-12-04): Init bud box (frame 0 box 0, top / bottom - 1) -> `EnemyTerrain.register_frame_box`, `+0x11d` stays 1 (feet (1, 1) (-3, 1) (3, 1): lands 2 px under the position); never cleared, she never moves (`enemy_bt5_terrain_test`, `base_terrain_render.gd une`)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
## Routines (checked 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe sf_une --doc <this doc> --godot godot/enemies/<dir>` (2026-10-31, citations taken before this section was added). Every row has its status (checklist step 1, 2026-11-02): FAITHFUL (read + replicated + tested) / INFERRED / NOT BUILT; the Godot function is named after the status. She builds no child class of her own (the flame blob `0x824970a0`, the spark `0x8222d4d0` and the emitter `0x82228780` are shared effects, EFFECTS.md); the slot +0x4c (set.dat param) and +0x9c (boxes) are the base.

Class: class `sf_une`, factory 0x82354a40, ctor 0x8223fbb0, vtable 0x821e4fe0 (44 slots; base 0x821e1500 = enemy base).

Vtable slots that differ from the base:

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x823549e8 | 0x58 | doc / - | n/a - node free |
| +0x8 | Load (sprites, sound groups) | 0x82354b00 | 0x68 | doc / enemy_une._init_state | FAITHFUL (the added part is OPD frame 0) - `_init_state` (bud shown, body hidden) |
| +0x68 | Init | 0x82354b68 | 0xa8 | doc / - | FAITHFUL (+-1 px of the floor row INFERRED) - `_init_state` + `stage_objects` EXE_DROP 2.0 (bud box -1 -> probe, pivot placement) |
| +0x70 | Think | 0x82354e58 | 0x250 | doc / enemy_une | FAITHFUL - `_think` |
| +0x84 | Damaged but alive | 0x82354c10 | ~0x14 | doc / enemy_une enemy_une._on_hit_alive | FAITHFUL - `_on_hit_alive` (`+0xf3b4` = 1) |
| +0x88 | OnDeath | 0x823554d8 | 0xb4 | doc / enemy_une enemy_une._on_death | FAITHFUL - `_on_death` (anim paused, timer 0, debris + puff, SE 0x38, state 4) |

Class-private functions reached from the slots (11; each to check):

| function | size | first reached from slot | calls private | cited (doc / godot) | status |
|---|---|---|---|---|---|
| 0x823549e8 | 0x58 | +0x0 |  | doc / - | n/a - node free |
| 0x82354b00 | 0x68 | +0x8 |  | doc / enemy_une._init_state | FAITHFUL (the added part is OPD frame 0) - `_init_state` (bud shown, body hidden) |
| 0x82354b68 | 0xa8 | +0x68 |  | doc / - | FAITHFUL (+-1 px of the floor row INFERRED) - `_init_state` + `stage_objects` EXE_DROP 2.0 (bud box -1 -> probe, pivot placement) |
| 0x82354c10 | ~0x14 | +0x84 |  | doc / enemy_une enemy_une._on_hit_alive | FAITHFUL - `_on_hit_alive` (`+0xf3b4` = 1) |
| 0x82354c28 | 0x22c | +0x70 |  | doc / enemy_une enemy_une._init_state | FAITHFUL - `_sees_target` (target point, int box, room / line probe) |
| 0x82354e58 | 0x250 | +0x70 | 0x82354c28 | doc / enemy_une | FAITHFUL - `_think` |
| 0x823550a8 | 0x100 | +0x88 |  | - / enemy_une._body_point | FAITHFUL (blob wobble in shared `FxBlob`) - `_death_fx` flame blob factory (`FxBlob.spawn`) |
| 0x823551a8 | 0x150 | +0x88 | 0x823550a8 | doc / enemy_une._on_death enemy_une._body_point | FAITHFUL - `_death_fx` debris emitter at (x, y + 8) |
| 0x823552f8 | 0xd0 | +0x88 |  | - / enemy_une._body_point | FAITHFUL - `_death_fx` spark factory (`FxSprite`, anim 0) |
| 0x823553c8 | 0x110 | +0x88 | 0x823552f8 | doc / enemy_une._on_death enemy_une._body_point | FAITHFUL - `_death_fx` puff emitter at (x, y - 8) |
| 0x823554d8 | 0xb4 | +0x88 | 0x823551a8 0x823553c8 | doc / enemy_une enemy_une._on_death | FAITHFUL - `_on_death` (anim paused, timer 0, debris + puff, SE 0x38, state 4) |

Child objects (vtables constructed or referenced by the private code):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
