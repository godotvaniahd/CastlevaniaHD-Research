# Medusa Head (`medusa`)

Source: patched `default.xex` 0.0.2.4, decompile (`re/xe_decompiled.c`: ctor `0x822d87d0`, Load `0x822d8bf8`, param `0x822d8bb8`, Init `0x822d8c68`, Think `0x822d9000` + helpers `0x822d9f48` / `0x822da008` / `0x822da0d8` / `0x822da218`, Reset `0x822da368`, boxes `0x822da478`; zone class `0x822c69f0` / `0x822c6c00`) and `ppcd.py` listings (`0x822c7d30`, `0x822c7ac0`, vtable words); constants read from `default.pe`. Sprite / stage data: [CHAPTER2_ENEMIES.md](../CHAPTER2_ENEMIES.md) (grep `medusa`). Godot: `godot/enemies/medusa_head/` (`enemy_medusa_head.gd`, `medusa_zone.gd`, hooked in `stage_objects.gd` `_add_zone`); tests `godot/tests/enemies/medusa_exe_test.gd`, `medusa_effects_free_test.gd`; render `godot/tests/tools/medusa_render.gd`.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-02)
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-02; solo zone CONFIRMED; **2026-11-15 (Opus): the "dormancy" read**: there is none: the base ctor clears `+0x117` (Think vt+0x70 and the boxes only run while it is set), and the stage load activates every enemy and every zone member at once (vt+0x54 = `0x82240b30` sets `+0x117`, broadcast `0x8224ce60` from `0x8247c3b0`), so pooled heads run from the start with their zero rect (ctor `+0xf428..+0xf434` = 0: they cross at the map origin) until the zone wake writes rect, edge position, facing and start delay without touching their state; the co-op wake flag `+0x110` has no writer in the exe (only the online respawn message path, M5); `+0x11c` = 0 from the zone init is the area manager's free-when-dead flag (`0x8224bf0c`), cleared so dead heads are reused)
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-02)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-02)
- [x] 6. Shots and child objects built; breakable yes / no (rule 9): **no projectile, nothing to break** (2026-11-02)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-02)
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-02)
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-02; the loop property of 0x9c INFERRED)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-02)
- [x] 11. Render looked at (all anims, both facings, weave, fade, death + 5 s) + effects-free-themselves test (2026-11-02; `medusa_render.gd` looked at)
- [x] 12. Tests pass (2026-11-02)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus; ENEMY_AI row medusa): **no probes** (blx of `0x82243ac0` / `0x82243a78` / `0x82243b08` / `0x82243b90`: no call site in the class; scan: no `+0x125` / `+0x114` / `+0x1a8` / `+0x1ac` / `+0x1b0` store), so `+0x125` stays 0 from the base ctor: the base collision `0x82243ea8` never runs and there is no first-frame drop; no `+0x11d` write; base mover `0x82241f10` / Tick `0x822417e0`; vt+0xa4 = stub `0x825f4170`; no terrain query in the class (blx scan as for harpy). Godot has no terrain code for the head: matches, no change.
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

Result: **11 ticked + 1 partial (step 3)**. Open lines: ENEMY_ROUTINES.md "Medusa Head".

## Class (CONFIRMED)
- Name string, factory `0x822d8b68` (0xf440 bytes), ctor `0x822d87d0`, vtable `0x821e3288` (44 slots). EnemyParam row 25 (HP 1; name CONFIRMED; soul drop 3 per mille, FACTS). OPD `p_medusa.opd`: 4 frames (24 x 24 / 24 x 21), **2 anims** (0 = frames 0 / 1, 1 = frames 2 / 3, 10 ticks each = 6 flaps per second), one 8 x 8 box at (4, 12) on every frame, **pivot (8, 16)** on every frame = the exe object point (the Godot position is that pivot, `origin_shift` -(8, 16)). **The art faces left**; Think flips the part (`vt+0x70`) 0 = unflipped when `+0x78 < 0`, else 2 = mirrored.
- Fields (offset = word x 4): state `+0xf3a4`, saved point `+0xf3a8/ac`, speed ramp `+0xf3ec`, vy `+0xf3d8` (px per 60 Hz frame), weave accel `+0xf3d4`, timers `+0xf3e4/e8`, fade-in done `+0xf3f1`, variant param `+0xf3fc`, variant flag `+0xf400`, alpha `+0xf404`, own max speed `+0xf408`, dead flag `+0xf40c`, weave step `+0xf410` = 0.08 (`0x821c5f20`), vy limit `+0xf414` = 2.0, `+0xf418` = 60 (`0x821c3000`), sound handle `+0xf41c` / timer `+0xf420`, zone rect `+0xf428 x0, +0xf42c x1, +0xf430 y0, +0xf434 y1`, start delay `+0xf438`, side flags `+0xf43c / +0xf43d`.
- **Load** `0x822d8bf8` (vt+0x08): base load, then **max speed `+0xf408` = 80 + rand(-200, 200) x 0.1** = 60..100 px/s, one roll per head for its life.
- **Param** (vt+0x4c `0x822d8bb8`, zone byte enemyParam & 0xf): 2 -> `+0xf3fc` = 2, 1 -> 1, 0 -> 0, else unchanged. The zones of 00_07 use 1, those of 00_08 use 2.
- **Init** `0x822d8c68` (vt+0x68): both part lists flipped by `+0x78`, part depth (u16 `+6` x 0.001 + a global, not replicated), **render layer 5** (`vt+0xb0(5)`: Godot `z_index = DrawOrder.FRONT`), part 0 hidden (`vt+0x20(0)`). No floor probes (`+0x1b0` stays 0): **no first-frame drop**.

## Zone (step 2 / 3, CONFIRMED solo; zone class `0x821e2d18`, 0x124 bytes, init `0x822c69f0`, update `0x822c6c00`)
- Init builds the **pool** (set.dat `pool` heads, 6 / 8 in 00_07 / 00_08), each pool entry 0x14 bytes {head id, pending flag +4, timer +8, respawn point +0xc}; `+0xd4` = count = pool, `+0xd8` = `spawnLimit`, `+0xe0` = done, `+0x10c` = state.
- **State 0 -> 1**: when `+0x110` (never written by the zone code; INFERRED network / co-op) or the local player's position (`+0x104/+0x108`, written each update in solo) is **inside the rect, edges inclusive** (`0x822c7d30`: x0 <= px <= x1, y0 <= py <= y1). Then each head i gets its start delay **`+0xf438` = frand(0.5, 2) x i** (the entry timer x its index; head 0 starts at once), the zone rect, and is placed at an edge. The zone stays in state 1 for good (nothing leaves it).
- **State 1, every update** (only until `+0xe0` is set): solo with the player inside: `left = player.x >= x0 + (x1 - x0) / 2` (so a head starts on the **side away from the player**: the right edge while the player is in the left half), written to every head as `+0xf43c` (left) / `+0xf43d` (right); the player outside: a 50 / 50 roll per update; co-op (`0x8243f6d0`): left. For each pool entry: not pending and the head's removed flag (`+0x1d2`, raised by the Kill vt+0x5c) is set -> pending, timer = **frand(0.5, 2)**, respawn point = (x0 if left else x1, **frand(y0, y1)**); pending -> timer -= dt; below 0 -> **spawn limit**: with a limit, refused for good once limit < count; otherwise count += 1 (the head was removed) and when limit < count the zone is **done** (this head is still reset); the head is moved to its point, facing from the side of the middle, hp = max, `removed` cleared and vt+0x78 Reset runs. So a limit L with pool P allows **L - P + 1** respawns (30 / 6 -> 25, 32 / 8 -> 25), then the zone stops and dead heads stay dead.
- The first wave: the heads' own state 0 (below) picks the side: with both flags clear it is a 50 / 50 roll per head (the zone writes the flags only from its next update), so the first wave starts on random edges; respawns use the player-side rule.
- **No dormancy (read 2026-11-15):** a pooled head is active from the stage load (`0x8224ce60` broadcasts vt+0x54 = `0x82240b30` to every enemy and zone member; Think and the boxes need `+0x117`, cleared by the base ctor). Before the wake its rect is the zero vector, so it runs states 0..3 at the map origin (x snapped to 0, y = rand(0, 0)); the wake (zone state 0 -> 1) sets for head i: position = (x0 if the edge is the left one else x1, frand(y0, y1)), the edge away from the player (solo: player x >= the middle -> left; co-op: rand(0, 2) != 0 -> left), facing vector `+0x78` = (+1, 0) at the left edge / (-1, 0) at the right, the rect `+0xf428..+0xf434`, start delay `+0xf438` = frand(0.5, 2) x i; the state is kept, so a head already flying continues from the edge at once and only heads in states 0 / 1 use the stagger. `+0x11c` = 0 (zone init) = the area manager's free-when-dead-and-hidden flag (`0x8224bf0c`): a dead pooled head is kept for reuse. Co-op: `+0x110` has no writer outside the online respawn message (`0x822c7760`, M5); `0x822c7ac0` (flag `+0xe8` from the players' rooms) has no reader in the wake path; Godot wakes the zone when any player is inside (co-op only). Godot `MedusaZone.add_to` / `_activate`.

## States (step 3, `+0xf3a4`; CONFIRMED unless tagged; `dt` = frame time, "frame" = 1/60 s)
- **0 hidden**: not visible, timers 0, `+0xf420` 0. Side: solo with exactly one of `+0xf43c` / `+0xf43d` set -> that edge (left = x0), else (flags clear, both set or co-op) a roll rand(0, 2) == 0 -> x0 else x1; x is then snapped to the edge on its side of the zone middle; **y = rand(y0, y1)** (integers, end exclusive INFERRED). Variant: param 2 -> stone; param 1 -> stone when rand(0, 2) == 0 (a roll per spawn); stone = sprite palette shift 1 (`vt+0x6c(1)`, sprite `+0x54`) + hit flags 0x8000; else palette 0. Weave accel = frand(3, 70) x **0.7** (`0x82103bc8`), sign 1 in 2. -> **1**.
- **1 wait**: alpha 0, velocity 0; `+0xf3e4` += dt; at >= the start delay: timer 0 -> **2**.
- **2 appear** (one update): visible, **facing: left (-1) when the zone middle <= the head's x, else right** (it flies to the far side), **SE 0x3d** at (int x, int y), **anim 1** (looped), colour alpha 0, fade-in flag clear, **weave accel = frand(3, 70) x 0.01** px per frame^2 (0.03..0.70), sign 1 in 2 (this replaces the state 0 roll), speed ramp 0 -> **3**.
- **3 fly** (every update): ramp += max x dt x **0.7**, capped at max; vel.x = ramp x facing (the base Move adds it); vy limit: vy >= 2 -> accel = -0.08, vy < -2 -> accel = +0.08, otherwise unchanged; **vy += (ramp / max) x accel x dt x 60**; **anim 1 when vy < 0, else anim 0** (restarts only on a change; the exe skips the call on a frame the previous call flagged `+0x4a`, so a change can lag one frame, not replicated); **y += vy x dt x 60** (x is left to the Move). Over the whole crossing the head weaves: vy bounces between +-2 px per frame (about +-25 px, 2.4 s per cycle), speed ramp reaches max after 1.43 s. Ambient sound below.
  - Past the far edge (`vel.x < 0` and x < x0, or `vel.x > 0` and x > x1) **after the fade-in is finished** (`+0xf3f1`): alpha -= dt x **600**; at <= 0: alpha 0, hidden, delay 0, sound stopped, state **0** (the same head starts its next crossing; vy keeps its value, only Reset clears it).
  - Fade-in: alpha += dt x **100** (2.55 s to 255; colour alpha = alpha), done at 255 (`+0xf3f1` = 1). The fade-out only begins when the fade-in is finished, so a head that is faster than its fade (crossing a 208 px zone at 100 px/s takes 2.1 s) reaches the far edge still fading in and flies on until it is opaque.
- **4 dying** (one update, set by OnDeath): velocity 0; if hp <= 0: SE 0x9d and SE 0x38, the spark, the burst (below); -> **5**. **5 gone**: sound handle released (`0x82591ab8(handle, 0)`), not visible, `+0xf438` = 0; stays (the zone resets it).
- **Reset** (vt+0x78 `0x822da368`, only when state 5 and the dead flag): state 1, visible, removed cleared, dead flag clear, timers 0, fade-in flag clear, anim 1, alpha 0, vy 0, RNG reseeded.
- vt+0x84 (hit, alive) `0x822da300` only sets a byte `+0xf3f0` that nothing reads.

## Draw (step 4, CONFIRMED)
- One part (the OPD anim), pivot (8, 16) = the object point, mirrored about it (Godot: `SpriteFlip` about 0, `art_dir` -1: facing right is mirrored). Colour (vt+0x8c) = (255, 255, 255, alpha) with alpha as above (palette shift 1 for the stone variant). Render layer 5 (in front of the players). Both facings and both anims in `medusa_render.gd`.

## Boxes (step 5, CONFIRMED)
- vt+0x9c `0x822da478` registers the part's frame box (**one box = hurt and contact**, the generic OPD rule) **only while alpha >= 127.5** (`0x821ec750`: 1.275 s into the fade-in, and again below that while fading out), through the box tester `0x823c4c40`; flags **0x40000009**, **0x40008009 for the stone variant** (0x8000 = stone ailment on the player), power `(int)+0xa8` (EnemyParam ATK), knockback `+0x208`. The region class (vtable `0x821e10c0`) is the generic one. Godot: `boxes()` empty under alpha 127.5, dying, removed or hidden; `contact_flags()`.

## Shots and child objects (step 6, rule 9)
- **None.** A Medusa Head owns no projectile and no breakable object; the head is the enemy itself (HP 1, any hit kills it). Effects have no boxes.

## Effects (step 7, CONFIRMED values; positions at the object point)
- **Death** (state 4, SE 0x9d + 0x38): a p_com00 effect `0x8222d4d0` type 0 (anim 0 `ani_fire00`, once) at the point, velocity (0, -5) (`0x821d8f54`), acceleration (0, -frand(100, 400)), layer 5 (`FxSprite`); then `0x822da0d8`: a burst emitter `0x82228780` at (x, y + 3) (`0x821f8a40`), radius **7** (`0x821d87bc`), **0.3 s** (`0x821c1240`), **int(+0x88 scale 1.0 x 6) + 1 = 7** objects (`0x821bd5bc`), factory `0x822da218` = a flame blob `0x824970a0` with drift (frand(-1, 1), -frand(3, 4)) px per tick (`0x821030c8` / `0x82102fdc`, `0x821be748` 3 / `0x821c070c` 4), colour 0xffcc7fcc (blob `+0xb8`, alpha 204), damping 1, fade delay 0 (ctor defaults; the same blob as the Ectoplasm's, `FxBlob`). The head vanishes at once (no fade, no pieces).
- All effects are children of the stage, not of the head, and free themselves (`medusa_effects_free_test`: freeing the owner right after the kill leaves nothing 5 s later).

## Hit and death (step 8)
- Hit (vt+0x30): the generic handler (HP 1 -> any damaging hit kills; ailments per EnemyParam). vt+0x84 sets an unused flag. Kill (vt+0x5c) raises `+0x1d2` (removed) at once; **vt+0x88 `0x822da318`**: the base OnDeath `0x82247990` (exp, item / soul drop 3 per mille, bestiary counter), dead flag `+0xf40c` = 1, state 4. Godot: `removed` is raised in state 5, two updates after the kill (the exe sets it at the kill; the zone's 0.5..2 s timer starts two frames later, INFERRED harmless).
- Removal: none; the pooled head is reused by the zone (Reset) until the spawn limit.

## Sounds (step 9)
- **0x3d** `SE_EN_GHOST_SHUTSUGEN` at the appear update, at (int x, int y). **0x9c** `SE_EN_MED_HEAD_FLY`: started on the first fly update (`0x82250ad8` -> `0x82599310` returns a handle), its position refreshed once a second (`0x822d8700` -> `0x82591d70`), stopped when the head fades out or dies (`0x82591ab8(handle, 0)`); the cue is **assumed to loop** (INFERRED: a handle that is stopped by hand and repositioned; Godot loops it on a positional player). **0x9d** `SE_EN_MED_HEAD_OUT` and **0x38** `SE_EN_ZAKO_OUT_SMALL` at the death.

## Docs / values (step 10)
- FACTS.md rows (grep `Medusa Head`). INFERRED values with roadmap lines: the co-op zone wake, the dormancy mechanism, the loop property of 0x9c, the one-frame anim deferral (all in ENEMY_ROUTINES.md "Medusa Head").

## Routines (step 1, 2026-11-02)
Generated by `tools/enemy_routines.mjs medusa`: class `medusa`, factory 0x822d8b68, ctor 0x822d87d0, vtable 0x821e3288 (44 slots; base 0x821e1500 = enemy base). Godot: `EnemyMedusaHead` (`godot/enemies/medusa_head/enemy_medusa_head.gd`), `MedusaZone` (`medusa_zone.gd`).

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x822d8b10 | 0x58 | frees the part lists (`_exit_tree` stops the sound) | FAITHFUL |
| +0x8 | Load (sprites, sound groups) | 0x822d8bf8 | 0x70 | Class / `setup` max speed | FAITHFUL |
| +0x4c | Set.dat param | 0x822d8bb8 | ~0x40 | Class / `param` | FAITHFUL |
| +0x68 | Init | 0x822d8c68 | 0x394 | Class / `_init_state` (layer 5, hidden part 0; part depth not replicated) | FAITHFUL |
| +0x70 | Think | 0x822d9000 | 0xf44 | States / `_think` + `_hidden` `_wait` `_appear` `_fly` `_dying` `_gone` | FAITHFUL (anim change deferral not replicated) |
| +0x78 | Reset / respawn | 0x822da368 | 0x110 | States / `_reset` | FAITHFUL |
| +0x84 | Damaged but alive | 0x822da300 | ~0x14 | sets a flag nothing reads | FAITHFUL (no code needed) |
| +0x88 | OnDeath | 0x822da318 | 0x4c | Hit and death / `_on_death` | FAITHFUL |
| +0x9c | Register boxes | 0x822da478 | 0x3b8 | Boxes / `boxes`, `contact_flags` | FAITHFUL |

Class-private functions: `0x822d9f48` (start the ambient sound, `_se_start`), `0x822da008` (refresh its position every 1 s, `_se_move`), `0x822da0d8` (death burst, `_dying`), `0x822da218` (burst factory = flame blob, `_blob`): FAITHFUL.

Child objects: vtable `0x821e10c0` = the generic hit region class (referenced by `0x822da478`, constructed by the box tester `0x823c4c40`): no own behaviour. Zone class `0x821e2d18` (init `0x822c69f0`, update `0x822c6c00`, helpers `0x822c7d30` rect test, `0x822c7ac0` room flag, `0x822c7760` network respawn message, `0x822c79c8` free): `MedusaZone` FAITHFUL for solo; `0x822c7760` (a message that kills a head and sets its timer and point: online only) NOT BUILT, `0x822c7ac0` NOT BUILT (co-op).

Shared helpers (not walked): `0x822400e0` part point, `0x825c08c8` / `0x825c0958` int / float random, `0x82250ad8` play SE, `0x8225cec0` play anim (same anim + looping = no restart), `0x8222d4d0` p_com00 effect, `0x82228780` burst emitter, `0x824970a0` flame blob.
