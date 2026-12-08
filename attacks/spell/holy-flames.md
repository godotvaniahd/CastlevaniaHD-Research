# Holy Flames (Yoko B-slot spell 0)

Kind: spell. Used by: [Yoko](../../characters/yoko.md).
Migrated 2026-11-01 from `docs/YOKO.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Spirit (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Holy Flames (111) | 8 | 10 | 80 | 10 | 150 | 1 | 72 | 2 | 2161 |

## Facts (verbatim)
- **Holy Flames** (one object; update `0x82542878`, boxes `0x82542b80`, owner tracking `0x82542720`): two children of `ub11` **anim 0** (16 steps, **49 t** = exactly the 49 t cast anim: the flame appears in the pose's strike), alpha
  `0xcc` and `0x88`, the second **5 px ahead** (by facing; facing flag 0 = right, anim index 0 / mirrored 2). Position = caster body centre + (0, **22**), **re-read every tick** (it follows her, MEASURED with a 1-tick lag, 3b). Anim 0 = frames 2..7 empty
  (21 t), flame frames 8..15 (t 21..42, boxes **40x44 (8,-60), 56x44 (12,-60), 56x28 (16,-52), 44x20 (16,-48), 24x12 (20,-44) x4** from the object origin, facing right), frame 0 (7 t) empty. **Hits = every box of the current
  frame of both children** (the second 5 px ahead), re-hit o28 = 10 f. **No after-hit response (vt+0x84 is a stub): it pierces and burns through enemies.** Sound `0x70` once at tick >= 18 (gate on the child's counter +0x14; unit ticks MEASURED, 3b),
  alpha fades 1000 / s from tick 28; the object ends with the anim (state 2 -> removed). Cosmetic: 0..2 spark particles per tick during ticks 18..27 (`0x82542ec0`), built (HF-S1).
- **Holy Flames (MEASURED, `yoko_flames2`, 6 casts: 3 on the ground, 3 in the air; vtable `821eff10`, +0x2c / +0x30 position)**: **lifetime exactly 49 ticks** (50 samples, state +0x170 = 1, then 2 for the last two ticks) in every cast,
  also when the caster is airborne or lands during the cast (air casts run through states 0xb / 0xd / 0xf / 0x15) and **never cut short** (nothing in the object changes on a hit; no early end, so it pierces). **Position = the caster's
  feet position of the PREVIOUS tick + (0, 1.5)** (= body centre + 22, exact on every row; 1-tick lag, also in the air: x follows the player's per-tick step). **No horizontal offset** (the facing only mirrors the boxes). The facing word +0x17c is 0 in all six
  casts (V's casts: facing not recorded; the 0 = right reading of the decompile is kept). **Sound**: the played flag (+0x184) is set at tick 19 of the log, i.e. the sound fires once when the counter reaches 18 (**unit = ticks CONFIRMED**). **Fade**: the timer +0x180 (seconds) starts
  at tick 28 and adds 1/60 per tick (0.3356 s at the end), so the alpha fade runs 1000 / s (alpha is 0 after ~12 ticks, tick 40). Cosmetic spark particles not logged. Held back: the log has no enemy positions, so the hit behaviour with an enemy in front is
  only "the object does not change" (re-hit o28 = 10 f stays CONFIRMED from the decompile).

## Routines table (checklist step 1, Opus 2026-11-15)
Object `0x82542440` (category 6 id 0), vtable `0x821eff10`.
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor / loader | `0x82542440` / `0x82542558` | two ub11 anim-0 children (alpha 0xcc / 0x88), the second 5 px ahead | FAITHFUL | `YokoSpells` Holy Flames |
| owner tracking | `0x82542720` | position = owner body centre + (0, 22), one tick late | FAITHFUL (MEASURED) | same |
| update | `0x82542878` | 49 t life, SE 0x70 at tick 18, fade 1000 / s from tick 28; calls the spark spawner during ticks 18..27 | FAITHFUL | same |
| boxes | `0x82542b80` | every box of the current frame of both children | FAITHFUL | same |
| spark spawner | `0x82542ec0` (read 2026-11-15) | **rand(0, 3) = 0..2 sparks per call**, each a p_com00 effect object (vtable `0x821effb0`, update `0x82543660`) at the flame + (20 f, -35) (f = -1 facing left), its anim index = the drawn count (1 or 2: the short `+0x9c`, copied to the anim index `+0x66` by the start vt+0x40, CONFIRMED 2026-11-27); the ctor values (direction (f, 0), speed 0, alpha 255, rate 0) are **replaced on the first update by the start vt+0x40 `0x82543188`**: additive, layer 3 depth 14868.928, scale 0.3..0.6, a random direction, speed 20..60, fade 600..1000 / s ("Spark start (exe read 2026-11-27)" below) | built (HF-S1) as static sparks: **TR-2** | `YokoShot` |
| after-hit vt+0x84 | stub | pierces enemies and breakable shots | FAITHFUL | - |

Hit flags follow the shared builder `0x82533088` (FACTS "Attack-info builder"): category 6 (Yoko's spirit records) element = o0c, knock = o08. **Holy Flames (row 0)**: o0c 72 = bits 3 + 6 -> 0x100 | 0x800, o08 +150: **0x80000902**.

- **Spark start (exe read 2026-11-27, CONFIRMED; decompile + listing `0x82543188..0x82543660`)**: the spark class (vtable `0x821effb0`, 0xb4 B, base p_com00 effect `0x82233840` with `data/opd/common/p_com00.opd` at `0x821e0b7c`) overrides vt+0 / vt+0xc (update `0x82543660`) / vt+0x40 (start `0x82543188`). The base ctor `0x822334a8` sets the load-pending byte `+0x5d` = 1; the base update `0x822339d8` (called first by `0x82543660`) calls `0x82233740`, which clears `+0x5d` and calls **vt+0x40 once** as soon as the sprite is ready (`0x823d2520`), i.e. on the spark's first update. The start then sets, in order: sprite `+0x8c` = 1 (**additive**); speed `+0xa0` = **frand(20, 60)** (`0x825c0958`, `0x820f8cdc` / `0x821c3000`); fade rate `+0xac` = **frand(600, 1000)** (`0x821c6d4c` / `0x820f4e74`); render layer vt+0x38 = int(`0x829012d8` = 3.0) = **3**; depth vt+4 = global `0x8292dd58` = **14868.928** (static init `0x82851f10`: `0x8292dd54` - 65.536, `0x8292dd54` = `0x8292dd48` - 65.536 (`0x82851ef0`), `0x8292dd48` = `0x8292dcac` = 5000 + 5000 + 5000 (`0x82851900..0x82851938`, `0x82851e90`); one step behind the second flame's 14934.464); f = -1 if the ctor direction x < 0 else +1; **heading t = atan2(dir y, dir x) + 0.1 k**, k = rand(-31, 31) = -31..30 (`0x825c08c8`, max exclusive; 31 = int(pi x 10), `0x829012d4` = pi, `0x82103b00` = 10, `0x821037d8` = 0.1), so t0 = 0 (facing right) or pi (left) turned by -3.1 .. +3.0 rad; **direction `+0x94` = d = (cos t + 0.5 f, sin t)** (`0x82103838` = 0.5; y lane + 0 from `0x821f8ad0`), **not normalised** (the unit vector from `0x82454930` is used only for the offset below), so |d| = 0.5 .. 1.5; sprite angle vt+0x24 = **atan2(d y, d x)** (exe sign; Godot rotation = -angle, FACTS "Sprite angle handedness"); **position += (k2 x u x, 20 x u y)** with u = d / |d|, k2 = 30 (`0x821bfa84`) if u x * f >= 0 else 0, y factor 20 (`0x821f8990`); scale vt+0x28 = **0.5 + 0.1 r**, r = rand(-2, 2) = -2..1 (0.3 / 0.4 / 0.5 / 0.6); anim `+0x66` = `+0x9c` (1 or 2). **Update `0x82543660`**: base update (anim), timer `+0xb0` += dt, **position += d x speed x dt** (y down), colour alpha byte = max(0, 255 - rate x timer); at alpha <= 0 it returns 0 and the effect list removes it (`0x82232dd0` -> `0x822329c8`), so a spark lives **255 / rate = 0.255 .. 0.425 s** or until its anim ends, whichever is first. Built 2026-11-27 (yoko.md TR-2, `c5612283`).
- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x821eff10` `+0x94` blr). Godot: CC-YO-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP o24 8 at the press; ground and air; built.
- [x] 3. Cast state: cast anim 49 t, push at the Enter; built.
- [x] 4. Spawn: body centre + (0, 22) following her (MEASURED); built.
- [x] 5. Object state machine: 49 t, no early end; built.
- [x] 6. Boxes: frame boxes of both children, pierces, breaks bit-8 shots; flags 0x80000902; built (Y-F1, `yoko_fix_test`; shared `_apply_boxes` walk).
- [x] 7. Damage: `o1c + (o1e - o1c) x 0.125 x type` + INT term, re-hit 10 f; built.
- [x] 8. Effects and draw: spark spawner read 2026-11-15, spark start vt+0x40 `0x82543188` read 2026-11-27 ("Spark start" above); built: the sparks move, turn, scale, fade and blend additively (HF-S1 + yoko.md TR-2, `yoko_fix_test`).
  - **Palette row and depths (read 2026-11-22 pass 5, CONFIRMED)**: no routine of the class (ctor `0x82542440`, loader `0x82542558`, start `0x825425b8`, owner tracking `0x82542720`, update `0x82542878`, boxes `0x82542b80`) calls part vt+0x6c or vt+0xb8: both children draw **row 0** (the authored fire ramp of `c_ub11.col`) with **normal blend** (sprite ctor `0x823d2130` defaults), alpha 204 / 136 through vt+0x8c; Godot matches. The start puts both parts on **layer 3** (`[0x829012d8]` = 3.0) at depth `[0x8292dd50]` = **15065.536** (15000 + 65.536, static initialisers: `[0x8292dd48]` = 5000 + 5000 + 5000, `[0x8292dd4c]` = 65.536); every update while `+0x170` = 0 sets **child 1** (alpha 136, the one 5 px ahead) to `[0x8292dd54]` = **14934.464** (15000 - 65.536). So the bright flame draws **in front of** the players (15000 + slot) and the faint one **behind** them. Godot draws both at the object's z `WEAPON` (in front): **HF-P1-1 built 2026-11-22** ([characters/yoko.md](../../characters/yoko.md) "Fix list HF-P1"). Same sprite as Tulkas / Agni / Hellfire: [art/weapon-art-alucard.md](../art/weapon-art-alucard.md) "p_ub11 palette rows".
- [x] 9. Sounds: SE 0x70 once at tick 18; built.
- [x] 10. Edge cases: follows the caster in the air and through landings; never cut short (MEASURED).
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- yoko` (staff swing, Holy Flames, Blue Splash, Holy Lightning: level 5, both facings, hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at; the dummy was hit by every attack) + `maria_yoko_attacks_free_test.gd -- yoko` (level 1 / 9 / air, caster removed mid-flight: nothing left).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Sonnet fix list (Holy Flames)
1. [x] **HF-S1** sparks: during ticks 18..27, each tick 0..2 (`randi_range(0, 2)`) p_com00 anim (1 or 2, = the count) effects at the flame + (20 f, -35), static, alpha 255, freed at their anim end. (Superseded 2026-11-27: the sparks are not static, yoko.md TR-2.)
2. [x] **Y-F1** hit flags 0x80000902.
