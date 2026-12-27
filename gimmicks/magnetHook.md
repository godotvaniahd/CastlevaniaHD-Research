# magnetHook (Magnes anchor points)

Class index 6, create `0x823989c0`, vtable `0x821e68e8` (exe 0.0.2.4). Init `0x82398b60`, colliders `0x82398cd8` -> `0x82398ee8`, update `0x82398d20`, draw `0x82398e00`, dtor `0x82398ab0`. CONFIRMED unless tagged.

## set.dat params
- Variable length: **(paramBytes / 8) pairs (x, y)**, each one anchor point in stage pixels (stored as 16-bit). The object's own (x, y) is only used for the room lookup.
- Chapter 1: (2926, 840/940/1040) [3 points under (2926,740)]; (3696, 260..660 step 100) [5]; (1408,1712), (1616,1712) [2]; (2192,880) [1]; (2192,512), (2192,416) [2]. 13 anchors in 5 objects.

## Behaviour
- For every point: loads `data/opd/common/p_com00.opd` (one sprite part per point) and draws its **anim 0x2f** at the point (`0x823d31c8`, paused while vt+0x50 is true).
- Registers one collider per point with flags **0x40000000** and shape `0x821e1934` (kind word 2, lanes 0.95 / 0.95; the 0x40000000 room objects are what the anchor users query), all in the room of the object's (x, y). No solid or damage collider.
- No sound, no messages, no state changes: a static anchor. The swing itself is Shanoa's state 0x25 (CHARACTER_PHYSICS.md: breaks off past 80 px, radius 384 px).
- Users in Godot: Shanoa's Magnes and Julius (their own docs); for the other characters the hooks are only decoration.

## Co-op
- Static; no online slot. Each player's own Magnes / swing code queries the anchors.

## Godot
Built: `GimmickMagnetHook` (`godot/gimmicks/gimmick_magnet_hook.gd`, group `magnet_hooks`; sprites in layer 2 at depth `[0x82922968]` = 20524.287 = `DrawOrder.BG_OBJECT - 1` (just behind the candles); `room` = room of the object's (x, y), `points_in_room(r)` / `query(tree, r)`), read room-scoped by Shanoa's Magnes (`shanoa_magnes.gd`) and Julius (`julius_attack.gd`); tests `magnet_hook_test`, `shanoa_test`, `shanoa_char_test`, `julius_test`, `mirror_test`. Render: `tests/tools/magnet_hook_render.gd`.

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4); the notes above checked.

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x82398a58` | free | node free | FAITHFUL |
| +0x0c | Unload `0x82398c50` | frees the point list, base unload | - | FAITHFUL |
| +0x10 | region slot `0x82398cd8` | in state 1, once: `0x82398ee8` registers one shape per point (class `0x821e1934`, kind word 2, centre = the point, lane constants 0.95 / 0.95 / 0 / 0 from `0x821f8ac8`) as a room object with flags **0x40000000**, all in the room of the **object's own (x, y)** (Init stores the placed (x, y) as two int16 at `+0xe8`, `0x82398ee8` looks the room up from them; re-read 2026-12-05); then flag `+0xc` bit 0 off | `room`, `points_in_room` / `nearest` | FAITHFUL (fix 2 built 2026-11-16) |
| +0x1c | Update `0x82398d20` | state 0: every OPD instance **layer 2** (`+0x78`), depth `[0x82922968]` (`+0x60`), `+0xa4` = 0 -> 1, flag `+0xc` bit 2 off | `build` | FAITHFUL (fix 1 built; depth 20524.287 = z `BG_OBJECT - 1`) |
| +0x24 | Draw `0x82398e00` | per point: p_com00 **anim 0x2f** at the point, no flip, play flag = vt+0x50 == 0 | `AnimatedSprite2D` per point | FAITHFUL |
| +0x48 | Init `0x82398b60` | per (x, y) pair (count = param bytes / 8): one p_com00 OPD instance + the point as int16 | `add_to` | FAITHFUL |
| other | base / stub | no message handler of its own, no hit reaction, no online slot | - | n/a |

Not breakable; no SE, no effects, no states beyond the load; nothing saved.

### Open (roadmap M4/09) — room scope + nearest pick BUILT 2026-11-16 (`GimmickMagnetHook.nearest`, used by Shanoa's Magnes and Julius; magnet_hook_test)
- Runtime depth `[0x82922968]` (read, below). **Shape lanes 0.95 / 0.95: read by nobody** (Opus batch 5, 2026-11-16): the only reader of 0x40000000 room objects is `0x823c3440(x, y)` (the room at (x, y) via `0x823c3150`, then the **nearest** 0x40000000 collider of that room by the distance from (x, y) to the shape centre `+8 / +0xc`; returns its id, -1 when none; no distance cap, the lanes are never read), and every other room-object query skips flag 0x40000000. Its two callers: **`0x8244fee8`** (every player update from `0x82446ad8`: clears the DLL magnet (vt+0x224 with id -1), then, when DLL vt+0x424(4) (ability bit 4 = **Shanoa**) and the player is local (`+0x930` == 1), stores the nearest hook to the **body-box centre** `+0x8ec / +0x8f0` (written each update from `0x82448730`) through vt+0x224 (x, y, id): the Magnes hook source, [attacks/glyph/magnes.md](../attacks/glyph/magnes.md)) and `0x824527f0` (Julius's whip grab, [attacks/art/magnet-swing.md](../attacks/art/magnet-swing.md)). So a hook is found only from the room it is registered in (the room of the magnetHook object's own (x, y)).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_magnet_hook.gd`) - applied 2026-11-14
1. Draw in layer 2 (the BG band) instead of the default z.
2. Room scope: the anchors live in the room of the object's (x, y); when the users query anchors, filter by that room (or note the gap if Godot has no room-scoped queries).
3. Render (`tests/tools/magnet_hook_render.gd`): an anchor cluster.

### Runtime depth (Opus, 2026-11-16)
`[0x82922968]` = **20524.287** (static-init chain `0x827ef940`; layer 2 BG): in front of the fg tiles (15065.536) and **just behind the candles (20589.824)**. **Godot fix (Sonnet)**: hook z just below `DrawOrder.CANDLE`. The 0.95 shape lanes are unused (batch 5, Open above).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete)
- [x] 2. Spawn and data ((x, y) pairs, one anchor each: built)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: the point anims hold their first frame until the hook) (load only; static)
- [x] 4. Collision (0x40000000 point shapes in the object's room: `points_in_room`, both users query with the player's room; the chapter-1 anchors are in the object's room)
- [x] 5. Interaction (static anchor for Shanoa's Magnes and Julius: built on their side)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (anim 0x2f, layer 2 depth 20524.287 built 2026-11-16: z = BG_OBJECT - 1, just behind the candles)
- [x] 9. Sounds (none)
- [x] 10. Save / persistence (nothing saved, no online slot)
- [x] 11. Docs (this doc + FACTS line; open items in roadmap M4/09)
- [x] 12. Render + test (`magnet_hook_test`, `magnet_hook_render.gd`)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No INFERRED / `INFERRED` items in the doc (all CONFIRMED). Shipped: one p_com00 anim 0x2f sprite per (x, y) pair in layer 2 at depth 20524.287 (`DrawOrder.BG_OBJECT - 1`, read 2026-11-16), `points_in_room` / `nearest` for the 0x40000000 anchors (read 2026-11-16, lanes 0.95 unused), static, stage-start gate.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::MagnetHook`** (8 rows incl. 2 dtors): Initialize (3) -> Xenon +0x08 Load; Terminate (4) -> +0x0c Unload (frees the point list); PreUpdate (5) -> +0x10 region slot (registers one 0x40000000 shape per point); PostUpdate (8) -> +0x1c Update (state 0 layer / depth set); Draw (10) -> +0x24 (anim 0x2f per point); SetParameter (19) -> +0x48 Init ((x, y) pairs). No ReceiveMessage / NetReceiveMessage override = Xenon none (no messages, no online slot). Godot `GimmickMagnetHook` (`build`, `points_in_room`, `nearest`, draw) lines up. Child classes: none.
  - [x] c. More the demo can give for this file: none: the doc is complete and CONFIRMED from the Xenon routines; the PS3 class has the same 5 own slots.
  - [x] d. Settled here: nothing new. Left open (with reasons): nothing INFERRED to settle.

Read against the original side by side 2026-12-27 (M8/06): update `0x82398d20`, draw `0x82398e00`, region slot `0x82398cd8` in raw code: same as ours (anim 0x2f at every point, still before the stage start, layer 2, depth 20524.3).
