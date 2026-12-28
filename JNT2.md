# .jnt2 joint skeletons (decoded)

Big enemies/bosses whose OPD has frames but no anims are animated by a 2D joint skeleton: every joint draws one OPD frame, rotated and placed by its parent. 10 files, all big-endian. Every byte is accounted for: `tools/jnt2.mjs` parses all 10 to exactly the end of file.

| file | opd | joints | poses | anims | draw | pts8 | pts4 |
|---|---|---|---|---|---|---|---|
| enemy/final/j_final.jnt2 | p_final00 | 51 | 88 | 16 | 26 | 0 | 0 |
| enemy/ent/j_ent.jnt2 | p_ent00 | 18 | 36 | 6 | 15 | 8 | 0 |
| enemy/troop/j_guru00.jnt2 | p_troop | 25 | 34 | 7 | 16 | 13 | 0 |
| enemy/dula00/dula.jnt2 | p_dula00 | 20 | 76 | 20 | 20 | 9 | 10 |
| enemy/frdm00, sedm00, thdm00 (j_*dm.jnt2, identical layout) | p_*dm00 | 27 | 16 | 12 | 15 | 7 | 1 |
| boss/fafni/j_fafni.jnt2 | p_fafni_00 | 20 | 159 | 52 | 12 | 7 | 0 |
| boss/last/Last.jnt2, enemy/last/Last.jnt2 | p_last | 39 | 125 / 123 | 30 | 27 | 16 | 0 |

`okunoe` has no jnt2 (its missing anims come from somewhere else; not looked at). `.uvb` (`p_*_uv.uvb`, loaded by the OPD sprite code at 0x823cc0b0 via the `_uv.uvb` suffix) is not needed for jnt2: the baked frames already render correctly. Not decoded.

## Code (patched default.xex 0.0.2.4, CONFIRMED)
- Object ctor 0x823cecc0 (0xe0 bytes, created e.g. at 0x8230e7a8 for Final Guard), file request 0x823cee10 (path strings 0x821e25f4..0x821e532c), state machine 0x823cfa28 (1 = loading, 2 = sprite objects, 3 = ready), section pointers + one OPD sprite object per joint 0x823cfcc0.
- Play request 0x823d13f8 (anim, flags, snap, start step), per-frame tick 0x823d1070, snap to pose 0x823cff40, pose solve 0x823cffc8, draw 0x823d01a0, root-motion/anchor 0x823d0e48, attachment points 0x823cf090 (pts8) / 0x823cf310 (pts4). Angle helpers: 0x822aa6e0 = u16 angle -> radians, 0x822d2870 = sin.

## Layout
Header 0x30 bytes:
| off | type | meaning |
|---|---|---|
| 0x00 | u8[2] | magic `01 23` |
| 0x02 | u8 | name length; 0x03 name of the OPD (`p_final00.opd`, zero padded) |
| 0x20 | u16 | ? (0 or 1, not read by the code found) |
| 0x22, 0x24 | i16 | root joint x, y (CONFIRMED) |
| 0x26 | u8 | nJoints |
| 0x27 | u8 | ? (not read by the code found) |
| 0x28 | u8 | nDraw (draw-order list length) |
| 0x29 | u8 | nPts8 |
| 0x2a | u8 | nPoses |
| 0x2b | u8 | nPts4 |
| 0x2c | u8 | nAnims |

Then, back to back (offsets from 0x823cfcc0):
1. **joints** at 0x30, nJoints x 4: `u8 parent` (0xff = root), `u8 frame` (OPD S4 frame, 0xff = none: a pure bone), `u8 flags`, `u8 prio`. Parents always come before children.
   - flags & 3: extra quarter turns for the bone direction (`(flags&3)<<14` added to the parent's angle).
   - flags & 4: joint angle is relative to the parent's world angle; else relative to the object's base angle (obj+0x30).
   - flags & 8 / & 0x10: toggle the sprite's horizontal / vertical flip.
   - prio: **the palette row of the joint's picture** (corrected 2026-12-28, CONFIRMED `0x823d01a0`: sprite `+0x54` = this byte + object `+0x3a`; `+0x54` is the palette row of every sprite, and `+0x3a` is only ever set to 0, `0x823cecc0`). Of the ten skeleton files only the Gurkha Master's `j_guru00` has values here: 3 on 15 joints. The key in `skeleton.json` keeps its old name. Test `formats/jnt_palette_row_test`.
2. **poses**, nPoses x (2 + nJoints x 4): `u8 anchor joint` (0xff none), `u8 anchorY`, then per joint `i16 angle` (0x10000 = 360 deg), `i8 len` (distance from the parent), `u8 frame override` (0xff = use the joint's frame).
3. **pts8**, nPts8 x 8 and **pts4**, nPts4 x 4: attachment points on a joint (pts8: bytes 0-1 `u16` angle offset, byte 2 distance, byte 3 plain width, byte 4 plain height, byte 5 = joint; the flips come from the joint table (flipX / flipY), not from the extent bytes (decoder 0x823cf090, CONFIRMED by PR #12; `JntPlayer.attachment_box`). Centre = joint point + dist x (sx cos t, sy sin t), **t = the joint's own pose angle (joint record `+0x10`, `lhz` at `0x823cf230`) + the offset**, sx = -1 when facing XOR flipX, sy = -1 on flipY. Not the solved angle `+0xc` (parents added, negated when flipped), which the sprites use: read wrong until 2026-12-25, so in the flipped facing every box sat mirrored about its joint; the pts4 decoder 0x823cf310 is the same; pts4: `u16`, byte 3 = joint, INFERRED). Used by enemy code to get hit/spawn positions; raw bytes exported.
4. **draw**, nDraw x u8 joint index. Only listed joints are drawn. The draw loop (0x823d01a0) walks the list from the end, each sprite 0.001 *less* deep than the previous, so depth falls toward `draw[0]`; the render queue sorts ascending (0x8261bc20) and draws forward (0x8261ae30), so **`draw[0]` is BEHIND, the last entry in front** (CONFIRMED 2026-12-05, corrects the earlier "draw[0] on top"; PR #12). Overlays the exe puts at "joint depth - 0.001" (demon wings, Final Guard afterimage, Dullahan head flame) sit behind every joint: Godot `JntPlayer.min_draw_z() - 1`.
5. **anims**, nAnims x (`u8 nSteps`, nSteps x (`u8 pose`, `u8 dur`, `u8 flags`)). Animation k is found by skipping k lists (0x823d13f8).

## Playback (CONFIRMED unless noted)
- Timer: `timer += speed * dt * 60` (speed obj+0x60, normally 1), so `dur` is in 60 Hz ticks.
- Step k interpolates from pose `steps[k].pose` to the next pose: `steps[k+1].pose`; at the last step `steps[0].pose` if the play request loops (request flag bit1, set by the enemy code, not in the file), else the last pose is held and the "finished" flag (bit 1 of obj+0x48) is set.
- `t = timer / dur` clamped to [0,1], eased by `flags & 3`: 0 linear, 1 `sin(t*pi/2)`, 2 `1 - sin(t*pi/2 + pi/2)`, 3 `(1 - sin(t*pi + pi/2)) / 2`. Other flag bits unused by the tick.
- Per joint: `angle = prev + (short)(target + extra - prev) * t` (shortest way round; `extra` = joint+0xe, a code-set offset, reset to 0 on play), `len = prev + (target - prev) * t`, both truncated to integers.
- When `timer >= dur`: `timer -= dur`, step++, every joint snaps to the reached pose (0x823cff40, prev = current = pose), wrap to step 0 after the last step.
- Frame drawn: the frame override of the *from* pose, else the joint's frame.
- Solve (0x823cffc8), joints in table order: root at (rootX, rootY), angle = local + base. Child: `dir = (quarter<<14) + parent.worldAngle`, `pos = parent.pos + len * (cos dir * scaleX, sin dir * scaleY)` (scale = obj+0x20/0x24), `worldAngle = local + (flags&4 ? parent.worldAngle : base)`. Facing left (obj+0x10 bit0): x and worldAngle negated afterwards, and sprite flips toggled.
- Sprite rotation = `-radians(worldAngle)` in the D3D renderer, which in Godot's y-down space is `rotation = +radians(worldAngle)` (VERIFIED visually: limbs connect for Final Guard, Fafnir, Ent).
- Root motion (0x823d0e48): when the from-pose has an anchor joint and the play flags ask for it (bits 5/6), the object position is moved so that joint stays put across pose changes; `anchorY` and obj+0x24 give a ground height. Not implemented in Godot yet.

## Godot
`node tools/jnt2.mjs <file.jnt2> [out.json]` (summary / JSON); rebuild step 4c runs `--dir <data> godot/assets/enemies` and writes `skeleton.json` next to each baked `object.json`. `godot/formats/jnt_player.gd` (`JntPlayer`) is a 1:1 port of tick + solve + draw (one Sprite2D per joint, palette shader); `godot/debug/jnt_viewer.tscn` browses all 10 (`-- --shot <id> <anim> <ticks>` saves a screenshot).

## Gaps
- Troop: the forearm + kukri (joint 24) is detached by the enemy code (`0x823cf568`) and thrown in anims 4 and 5 (enemies/troop.md); pts8 byte 6 = box type (1 attack, 2 body, 3 body + contact).
- Header 0x20, 0x27; pts4 field meanings; anim step flag bits above bit 1; sprite prio.
- Which anim index the enemy code plays for which action (needs the per-enemy AI, ENEMY_AI.md).
