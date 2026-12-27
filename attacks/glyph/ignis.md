# Ignis (Shanoa glyph)

Kind: glyph. Used by: [Shanoa](../../characters/shanoa.md).
Migrated 2026-11-01 from `docs/SHANOA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **Ignis** (CONFIRMED arithmetic): three fireballs, headings `(cos a x dir, sin a)` for a = -45 / 0 / +45 deg (the first goes up, the last down). Timeline per fireball: state 1 holds **0.2 s** at the cast point
  (only the muzzle puff, `ram00` anim 1, is shown, the sound plays on index 1), state 2: velocity = heading x speed, speed 400 px/s **falling 900 px/s^2** to 0 (so **92 px** of travel in 0.45 s: each update stores the velocity first and brakes after, `0x824ddbe8..0x824ddcbc`);
  the three fireball sprites (`ram00` anim 0, frames 0..3, box **(-9, -6, 15 x 12)** on every frame) appear after 0.03 s; after 0.2 s in state 2 the fade counter runs at **500 /s** (sprite alpha 255 - counter, the
  two trailing sprites 153 - counter), **boxes exist only while the counter <= 127.5** (so 0.455 s after launch); **first hit or a wall -> state 3**: hit off, counter runs at 1000 /s, gone. Two trailing sprites sit
  `c` and `2c` px behind the head with `c` growing 24 /s up to 7 (behind the head: sign CONFIRMED, child state row `0x824dd928`). Sprite rotated by the heading. Spark particles every 3rd tick (`0x824de400`): built (IG-S1). Kind-8 / kind-1 tile contacts
  are ignored by the wall rule (`0x824de280`).

## Routines table (checklist step 1, Opus 2026-11-15)
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| container / setup | `0x82534c58` / `0x82535308` | three children at -45 / 0 / +45 deg | FAITHFUL | `ShanoaGlyphShot` Ignis |
| child state | `0x824dd928` (read 2026-11-15) | 0.2 s muzzle hold, launch 400 px/s braking 900, fade counter 500 / s; **trail: child sprite 1 at -c x (cos A, sin A) and child 2 at -2c x (cos A, sin A) of the heading A, i.e. BEHIND the head (sign CONFIRMED)**, c += 24 / s up to 7; **all three sprites rotated by -A** (vt+0x64(-A), A = the velocity angle from acos, wrapped 0..2 pi); **tile probe `+0x34` = 10 x the unit velocity** (10 px ahead) | FAITHFUL except the probe if Godot differs (IG-P1) | same |
| box / after-hit | `0x824de4f0` / `0x824de518` | 15 x 12 box while the counter <= 127.5; first hit -> state 3 | FAITHFUL | same |
| wall rule | `0x824de280` | kind 8 / 1 tiles ignored | FAITHFUL | same |
| sparks (read 2026-11-16, closed 2026-11-17) | `0x824de400` spawn, class ctor `0x824de538` (vtable `0x821ec7e8`), activation `0x824de670`, update `0x824a20b0` | spawned by the Ignis update in state 2 (flight) on every update where int(t x 60) is a multiple of 3 (t = the state-2 timer `+0x17c`; one spark per 3 frames at 60 fps) while the fade counter `+0x188` < **76.5** (counter runs at 500 / s after 0.2 s: sparks for the first ~0.353 s of the flight): one p_com00 particle, **frame 0xb0 + rand(0, 2)** (0xb0 / 0xb1). Ctor: direction = **the negated Ignis velocity** (listing `0x824de57c..0x824de630`: both lanes xor the sign bit), alpha `+0x7c` = 255, timer 0. Activation: speed `+0x74` = frand(**50, 100**) px/s, fade rate `+0x80` = frand(**600, 1000**) / s, layer 5, depth 25000 - 2 x 65.536 = 24868.93 (`0x8292b25c` static init, `0x828ffd98`); direction d normalised; position = Ignis position + (-d.y, d.x) x frand(**-10, 10**) (sideways); new heading = atan2(d) + frand(**-0.7, 0.7**) rad (`0x821dfb50`, `0x82103bc8`), d = (cos, sin) of it. Update: t += dt; position += d x speed x dt; alpha = 255 - rate x t; removed at alpha <= 0 (**0.255 .. 0.425 s**). So: sparks shoot backward out of the fireball within +-40 deg, 50..100 px/s, fading in about a third of a second | built (IG-S1, `shanoa_fx_test`) | - |

Common glyph rules (characters/shanoa.md 3 / 3a, read 2026-11-15): factory case 3 `0x824893a8`, cast point body centre + (30 dir, -10) (Nitesco: its own offset, below); damage `0x82533878(3, id)` = `o1c + (o1e - o1c) x 0.125 x (level - 1)` + INT term; re-hit `o28` frames; MP `o24` at the press; push at the Enter (anim 0x49 stand 38 t, 0x4b air 36 t); voice `vt+0x45c(6, row)` = `VX_SHA_WAZA13..16` (rows 0..3) with the 30 % roll; use counter (kind 9): each enemy touch adds max(1, int(F0 x int(1 + Master Rings))) points (the shared subweapon rule, FACTS); hit flags from the builder (category 3: element o0c, knock o08). **Ignis (row 0)**: o0c 8 = bit 3 -> 0x100, o08 +100: **0x80000102**.

- **Candle contact (2026-11-23, CONFIRMED)**: the fireball **ends** (`0x824de398` filter p4 0 -> `vt+0x84` `0x824de518`); no use-counter point (`0x824de2b8` needs the toucher's owner). Godot: CC-SH-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15; spark spawn / ctor / activation 2026-11-16; spark update and every constant 2026-11-17).
- [x] 2. Costs and gates: MP 15, B slots, ground / air; built.
- [x] 3. Cast state: 0x49 / 0x4b, push at the Enter; built.
- [x] 4. Spawn: cast point (30 dir, -10), three headings; probe 10 px ahead along the velocity (IG-P1 built 2026-11-16, `shanoa_fix_test`).
- [x] 5. Object state machine: hold, launch, brake, fade, first hit / wall end; built.
- [x] 6. Boxes: 15 x 12 per sprite while counter <= 127.5; ends on an enemy or a breakable shot; flags 0x80000102; SH-F1 and the shared `stage.bones` walk built 2026-11-16.
- [x] 7. Damage: category 3 formula, re-hit 1 f; built.
- [x] 8. Effects and draw: trail behind the head CONFIRMED, rotation -A (IG-T1: already so in Godot, 2026-11-16); sparks read whole 2026-11-17 and built (IG-S1, `ShanoaSpark`, `shanoa_fx_test`).
- [x] 9. Sounds: SE 0x162 on the middle fireball; voice WAZA13 (30 %) at the cast (SH-V1, built 2026-11-16).
- [x] 10. Edge cases: three independent children; co-op per owner.
- [x] 11. Docs: FACTS Shanoa glyph lines 2026-11-15.
- [x] 12. Render + test: **done 2026-11-20 (SH-R1)**: `godot/tests/tools/shanoa_glyph_render.gd -- <prefix> ignis` (ignis fireball fan (both facings, open and wall 160 px ahead) at 0.3 / 0.6 / 1.0 s) looked at (both facings, two variants); `godot/tests/characters/shanoa_glyph_free_test.gd` casts at level 1 and 9, removes the owner 0.15 s in and checks that no node of the cast is left within its exe life (and none after 11 s).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. None open in this document. The trail sign and probe offset are confirmed and shipped. Godot assigns a separate re-hit key to each fireball. The PS3 symbols identify the three child objects but do not describe the re-hit key.
  - [x] b. Agrees at the hook level. PS3 `CShot_PluralsCreate::CreateIgnis` (`all_symbols.tsv` row 14275) and `ShotIgnis` (`vtables.tsv` rows 200055–200089) align with the Xenon container and child. `ShanoaGlyphs._push` creates three `ShanoaGlyphShot` instances. The child has `Initialize`, `PostInitLoading`, `UpdateParallel`, `SetAttackCollision`, `OnHitObject` and `OnDamage`, matching setup, `_ignis_step`, `_ignis_boxes`, tile reaction and `on_hit`. The hit callbacks match the shared hit routing and use-counter paths. `ShotIgnis::AddEffect` is consistent with the separate sparks from `_ignis_sparks`.
  - [x] c. `CShot_PluralsCreate` (`vtables.tsv` rows 197035–197062) names the fan spawner and `ShotIgnis::AddEffect` (`all_symbols.tsv` row 11754) names the spark helper. Xenon provides the trail, fade and probe values.
  - [x] d. No inferred behavior remains open in the topic. The PS3 vtable cannot settle the per-child re-hit key recorded in the source comment. That requires the shared hit registration path.

## Sonnet fix list (Ignis)
1. [x] (2026-11-16: no change needed) **IG-T1** trailing sprites at -c and -2c along the velocity (behind the head), all three rotated by -A (Godot rotation = the velocity angle in y-down if Godot's sign is the opposite convention: check in the render that the flame points along the flight).
2. [x] (built 2026-11-16) **IG-P1** tile probe = 10 x unit velocity.
3. [x] (built 2026-11-17) **IG-S1** (values read 2026-11-17) sparks in `godot/characters/shanoa/` Ignis glyph object: in flight state 2, on each frame where int(t x 60) % 3 == 0 (t = time in state 2) and the fade counter < 76.5: one world Sprite2D of p_com00 frame 0xb0 + randi_range(0, 1); d = -velocity.normalized(); position = Ignis position + Vector2(-d.y, d.x) x randf_range(-10, 10); heading = d.angle() + randf_range(-0.7, 0.7), d = Vector2.from_angle(heading); speed randf_range(50, 100), fade rate randf_range(600, 1000); each frame: position += d x speed x dt, alpha = (255 - rate x t) / 255, free at <= 0; drawn in front of the players (layer 5). Test: sparks stop after the counter passes 76.5 and all free within 0.43 s.
3. [x] (built 2026-11-16) **SH-F1** flags 0x80000102; **SH-V1** cast voice.

**Build status 2026-11-16 (Sonnet):** SH-F1 / SH-V1 / SH-U1 / FU-J1 / NI-O1 / PN-B1 / IG-P1 built (`shanoa_fix_test`); IG-T1: the trailing sprites already sit behind the head in the rotated body frame (no change); IG-S1 not built then (values unread then, per the doc).
