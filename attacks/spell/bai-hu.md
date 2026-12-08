# Bai Hu (Maria beast 2)

Kind: spell. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 2 | Bai Hu (140) | 10 | 9 | 72 | 20 | 100 | 1 | 33 | 2 | 2213 |

## Facts (verbatim)
- **Bai Hu (CONFIRMED code, ground follow CONFIRMED too: see the +0x68 update row and the 2026-11-21 re-read below; `0x82517698`, `0x82517a60`, `0x82517d50`, `0x82517fe0`)**: spawn = cast point (feet + (0, 5.5), 3c) + (16 dir, -8), velocity (**(15 x type + 120) dir**, -50), box offset +0x34 = 12 dir. State 0: gravity **588** (vy
  capped at 450); on a floor contact (tile flags 0xc0) state 1 = running at the full speed with vy pinned to 4, a ground probe (`0x823c2d80`) steps it up (< 16 px) or sends it to state 2, no ground = falls again. A wall contact or a solid
  object: stop and fade. Lifetime **3.0 s** (then state 2: speed 0, hit off, fade 0.2 s). Sound **0x1ea** every 0.2 s while running. (Corrected 2026-11-15: the ribbon object `0x82519db8` is not Bai Hu's; it belongs to the next class, see "Routines table".) Re-hit 20 f (beast row 2).
  **MEASURED (Xenia log `maria_bai`, 2 casts on flat floor, type 0; 2026-10-29)**: speed exactly 120 px/s (left and right), lifetime timer (+0x170, float seconds) passes 3.0 and the speed goes to 0 on that frame, the fade takes 12 frames = 0.2 s (both casts ended by the timeout, not a wall); gravity steps of 9.8 px/s per frame (588); on the floor vy is pinned to **4.0** and every 4-5 frames the object has no floor contact for 1-3 frames (vy 14 / 24 / 33, y +1.3 px) and snaps back: a flat-floor wobble of 1.3 px, no climbing. The object fields are x +0x2c, y +0x30, vx +0x44, vy +0x48, state +0x20 (float-looking value, not the state), timer +0x170. The spawn frame was not captured (scan lag), the slope case and types > 0 are not measured.
- **Bai Hu (2 casts, both ended by the 3.0 s timeout)**: speed 120.0 (type 0), life +0x170 reaches 3.0 -> speed 0, fade 0.2 s, as in `maria_bai`. Start x (x - 120 x life) = player + 16 for the first tiger (946.5 .. 948.6 for 948.6), **7 px short** for the second (895 .. 897 for 903.6: a stall of ~3 ticks, not in the log). The first cast came from player y 2325 (spawn y 2322.5 = feet + 5.5 - 8 by the code) and the logged part (x 1213 .. 1309) is at y 2351.6 .. 2352.4: the tiger **ended about 29 px below its spawn height while keeping vx = 120 exactly**,
  then the usual floor wobble (vy 4 / 14 / 24 / 33, 1.3 px). **Not captured: the descent itself (first 2.5 s lost to scan lag), a climb, a wall hit** (V saw it vanish on a wall; no log has it). Wall handling (state 2 vanish anim, alpha 255 - 1275 t over 0.2 s; walls end the run through the ground probe) is CONFIRMED from code, see the +0x68 update row and the 2026-11-21 re-read below (BH-T2 / BH-G2).

## Routines table (checklist step 1, Opus 2026-11-15)
Class `0x82517698` (category 7 id 2), vtable `0x821ee580`.
| Slot | Address | Role (read 2026-11-15) | Status | Godot |
|---|---|---|---|---|
| ctor / init / activation | `0x82517698` / `0x82517930` / `0x82517980` | spawn cast point + (16 dir, -8), v ((15 type + 120) dir, -50), probe `+0x34` = 12 dir; sprite p_mws00 | FAITHFUL | `setup_bai_hu` |
| +0x14 pre-step | `0x82517a20` | lifetime `+0x170` > **3.0 s** -> state 2 | FAITHFUL | `_update` |
| +0x68 update | `0x82517a60` | state 0: vy += 588 dt while vy < 450; **state 1**: SE 0x1ea every 0.2 s; **ground probe `0x823c2d80` at the position: depth 0 -> state 0 (falls); -16 < depth -> y += depth (follows the floor up and down, any step under 16 px); depth <= -16 -> state 2**; state 2: **sprite anim 2 (the vanish anim) from the start**, v = 0, hit off, state 3; state 3: alpha 255 - 1275 t, 0.2 s -> state 4 removed | Godot differs (BH-G1, BH-V1) | `_update` |
| +0x6c tile | `0x82517d50` | tile 8 or **1 (thin one-way floor) ignored**; only in states 0 / 1; **slope tile (t & 0xc0): vx = speed x 0.7 (`0x82103bc8`), state 1, vy = 4**; flat tile without the floor bit 1 and without 0x20: contact normal `0x82483d08` -> wall (|n.x| > 0.9, n.y < 0.1) -> state 2; other tiles: state 1, vy = 4, vx = full speed | Godot differs (BH-T1) | `_on_tile` |
| +0x90 guard / solid | `0x82517fe0` | stop and fade | FAITHFUL | `_on_solid` |
| +0x94 | stub | pierces enemies and breakable shots | FAITHFUL | - |

- **Tile slot and probes re-read 2026-11-21 (CONFIRMED, decompile `0x82517d50` / `0x82517a60` / ctor `0x82517698`, constants from the exe image)**: the wall test runs only for tile bytes with **bit 0 (0x01, floor) clear and 0x20 clear** (`(t & 1) == 0 && (t & 0x20) == 0`); the normal is a wall when n.x > 0.9 or n.x < -0.9 with n.y < 0.1 (`0x821bd4a8` 0.9, `0x821df8e4` -0.9, `0x821037d8` 0.1). A plain solid tile (0x03) has bit 0, so it **never** wall-stops in the tile slot: it sets state 1, vy = 4 (`0x821c070c`), vx = (15 type + 120) dir (`0x821c4528` 15, `0x821c3110` 120, sign `0x82102fdc` / `0x821030c8` by `+0x178`). Walls end the run through the update's ground probe: `0x823c2d80` at the **object point itself** (`+0x2c`, `+0x30`, no offset): 0 -> state 0, -16 < d -> y += d, else state 2; a 16 px step or a wall gives d <= -16. The tile probe offset is **(12 dir, 0)** (ctor `+0x34` = 12 x sign (`0x821bf80c`), `+0x38` = the base ctor's zero vector `0x82931ac0`). State 0 has no landing test of its own: gravity only; landing = the tile slot. Godot differs: wall test on `(t & 3) != 1` (so solid 0x03 wall-tests), ground probe at (x + 12 dir, y + 16), tile probe (24 dir, 8), a state-0 `_feet_solid` landing snap; these compensate for M-P1 and go with it (BH-T2, BH-G2).
- **OPD frame pivot (read 2026-11-21, CONFIRMED)**: the shot-base box walk `0x824844b8` takes each box through part vt+0x84 (the frame-box getter `0x823d34e0`, which subtracts the frame pivot, SPRITES.md "Frame pivot") and the draw `0x823d5008` subtracts the same pivot. `p_mws00` frames carry pivots: P_CAT (Bai Hu) **(13, 16)**, RYU (Qing Long) **(33, 42)**; tori (Zhu Que), es00 (Hymn notes) and wpa5 (Doves) have (0, 0). So the exe draws and boxes Bai Hu with its **feet on the object point** (box = point + (-13, -16, 24, 16), mirrored (-11, -16, 24, 16)) and Qing Long with its box at point + (-17, -26, 40, 48) (mirrored (-23, -26, 40, 48)). Godot's `BelmontShot.set_frame` ignores `px` / `py`, so Godot draws / boxes Bai Hu 13 px ahead with its top-left on the point, and Qing Long 33 px ahead and 42 px low (M-P1). The Bai Hu log fits the pivot: on flat floor the logged object y wobbles 2351.6 .. 2352.4 around the tile top 2352 = 147 x 16 (the point is the feet).
- **Correction (2026-11-15): Bai Hu has no ribbon companion.** The ribbon object `0x82519db8` (category 9 id 6, sprite sp06) is spawned only by `0x82518290`, a routine of the **next class** (vtable `0x821ee620`, a category-9 spell), not by any Bai Hu routine (calls of every Bai Hu slot listed 2026-11-15). The old line "a companion ribbon object is spawned once" was wrong.

**Hit flags (shared builder `0x82533088`, read 2026-11-15)**: element word and knock value per damage category: category 0 (souls) element `+0x12`, knock `+0x10`; category 1 (subweapons) element u32 `+4`, knock `+8`; categories 2..9 (Charlotte / Yoko / Maria / Shanoa ... records) element u16 `+0x0c` (o0c), knock `+8` (o08); category 10 (weapon table) element u32 `rec+8`, knock `rec+0x0c`. Element bits 0..7 -> 0x20 << i, 9 / 10 / 11 / 12 -> 0x2000 / 0x4000 / 0x8000 / 0x800000; a negative knock ORs 0x20000 and |knock| goes to the shot `+0x18`; owner part 0x80000002 for a player. **Bai Hu (category 7 row 2)**: o0c 33 = bits 0 + 5 -> **0x20 | 0x400**, o08 +100 -> no 0x20000: flags **0x80000422**. Godot: no flags (M-F1).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`+0x94` blr). Godot: CC-MA-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP o24 10 at the press; built.
- [x] 3. Cast state: as Qing Long; built.
- [x] 4. Spawn: cast point + (16 dir, -8), speed 15 type + 120, vy -50, probe 12 dir; built.
- [x] 5. Object state machine: read whole 2026-11-15 (ground snap within 16 px, slope speed x 0.7, one-way floors ignored, wall by the normal, vanish anim); BH-G1 / BH-T1 built (`maria_fix_test`, `maria_test`). **Re-read closing pass 2026-11-21**: the wall test is `(t & 1) == 0 && (t & 0x20) == 0` (solid 0x03 never wall-tests; walls end it by the ground probe), ground probe at the object point, tile probe (12 dir, 0), no state-0 landing snap. **Built 2026-11-21: BH-T2, BH-G2** (`maria_fix_test`: flat floor wobble, 16 px step and 2-tile wall end the run at the obstacle edge, solid 0x03 never wall-stops; `maria_test`).
- [x] 6. Boxes: pierces, breaks bit-8 shots, guard stop, flags 0x80000422: built (M-F1 `maria_fix_test`; breakable shots by `CharacterSpells.hit_bones`). **Built 2026-11-21 (M-P1)**: the box is the frame box minus the pivot (13, 16) = point + (-13, -16, 24, 16) / mirrored (-11, -16, 24, 16) (`maria_fix_test`).
- [x] 7. Damage: formula as Qing Long, re-hit 20 f; built.
- [x] 8. Effects and draw: no ribbon (corrected), vanish anim 2 then fade: built (BH-V1, `maria_fix_test`). **Built 2026-11-21 (M-P1)**: the sprite is drawn at point - pivot (13, 16), feet on the point; render looked at (both facings).
- [x] 9. Sounds: SE 0x1ea every 0.2 s while running; built.
- [x] 10. Edge cases: outlives the cast; co-op per owner.
- [x] 11. Docs: FACTS Bai Hu line corrected 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)

## Sonnet fix list (Bai Hu)
1. [x] **BH-G1** state 1: ground probe at the position (`StageHit.floor_ofs`): 0 -> state 0; -16 < d -> y += d; d <= -16 -> state 2 (replaces the 1 px climb loop).
2. [x] **BH-T1** `_on_tile`: ignore t == 1 and t == 8; slope tile -> vx = speed x 0.7 x dir, vy = 4, state 1; flat tile without bit 1 / 0x20 -> contact normal wall test -> state 2; otherwise vy = 4, vx = full speed, state 1.
3. [x] **BH-V1** state 2 plays sprite anim 2 (vanish) from the start, then the 0.2 s fade.
4. [x] Remove the "ribbon companion" note from `maria_bai_hu.gd`; M-F1 flags 0x80000422.

**Build status 2026-11-16 (Sonnet):** all built (`maria_fix_test`, `maria_test`). QUESTION for main / V: BH-T1 says "flat tile without bit 1 / 0x20" -> wall test; a solid tile (3) carries bit 1, so it was read as "not a floor-only tile (t & 3 != 1)" (answered 2026-11-21 from the decompile: the test is `(t & 1) == 0 && (t & 0x20) == 0`, CONFIRMED, see the re-read below; BH-T2 built). Open: render `maria_render.gd` and the free test of item 8.
