# eraseWall (picture that fades away when its parent wall breaks)

Class index 15, create `0x8238f518` (object 0x118 B), vtable `0x821e61c8`. Init `0x8238f6a8`, update `0x8238f758`, draw `0x8238f858`, message handler `0x8238fcc8` (type 0x209), notify `0x8238fcf8`, load `0x8238fd30`. Godot: `godot/gimmicks/gimmick_erase_wall.gd`, test `chapter1_breakables_test.gd`. CONFIRMED unless tagged. Chapter 1: 1 in stage 00_08 (index 6, parent = the attackBreakWall index 5).

- **Params**: `x, y` -> `+0xec/+0xf0`, `p0, p1` -> `+0xf4/+0xf8`: texture `data/gimmick/ewall/ewall%02d_%02d.dds` (`0x821e6190`), with the stage prefix of `0x8259b9c0` when p0 > 0. 00_08: `ewall00_00` 320x176. No collision object is created.
- **States**: 0 wait for the texture, 1 idle, 2 fade, 3 dead (`+0x16`). Message 0x209 (sent by the break wall, `toggled`) sets `+0x114 = 1` only when `+0x115 == 0`. In state 1 with `+0x114` set: `0x8238fe50` (co-op packet 0x20f, once), state 2, timer 0. State 2: `t += dt`, alpha `+0xfc = 1 - t / 3` (`0x821df680` = 1/3) until t >= 3 s, then state 3 and the object dies. Draw: the picture as a white quad with alpha byte = `alpha * 255` (`0x821ddf30`).
- **Position**: top-left corner (CONFIRMED 2026-11-15: the quad is centred on x + w/2, y + h/2).
- **Draw depth** (read 2026-11-15): layer 5 FRONT, depth 20655.36 (RE section below).

## RE (Opus, 2026-11-15, gimmick checklist)
CONFIRMED from `re/xe_decompiled.c` and the listing (exe 0.0.2.4).

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x8238f5e8` / `0x8238f640` | frees the texture holder `+0x100` | node free | FAITHFUL |
| +0x08 | Load `0x8238f6c8` | shader `dchd_default` (+0x110), texture load `0x8238fd30` (`ewall%02d_%02d.dds`, with the DLC stage folder of `0x8259b9c0` when p0 > 0) | `add_to` | FAITHFUL (fix 1 done) |
| +0x0c | Unload `0x8238f720` | frees the texture, base unload | - | FAITHFUL |
| +0x1c | Update `0x8238f758` | 0: texture loaded -> Init vt+0x60, 1; 1: armed `+0x114` -> net relay `0x8238fe50`, 2, timer 0; 2: alpha `+0xfc` = 1 - t / 3 until t >= 3 -> alpha 0, 3; 3: dead (`+0x16` = 1) | `update` | FAITHFUL |
| +0x24 | Draw `0x8238f858` | one textured quad, centre (x + w/2, y + h/2) (half-texel UV inset), colour white with alpha byte = alpha x 255, **layer 5 (FRONT), depth 20655.36** (`[0x8292232c]` = 65.536 x 10 + 20000, initialiser `0x827ec290`) | `spr` (z FRONT) | FAITHFUL (fix 2 done) |
| +0x40 | message `0x8238fcc8` | 0x209 while `+0x115` == 0 -> armed `+0x114` = 1; else base | `message` | FAITHFUL |
| +0x48 | Init `0x8238f6a8` | x, y -> `+0xec / +0xf0`; p0, p1 -> `+0xf4 / +0xf8` | `add_to` | FAITHFUL |
| +0x74 (net) | receive `0x8238fcf8` | packet kind 6 while not armed: `+0x114` = `+0x115` = 1 (armed, no relay) | `net_recv` | FAITHFUL behaviour; layout INFERRED (BUILT 2026-12-03) |
| other | stub | no collider, no hit reaction, no SE | - | n/a |

- **Position** (was INFERRED): x, y = the picture's top-left corner (the quad is centred on x + w/2, y + h/2): CONFIRMED.
- **Net relay** `0x8238fe50`: when online and not yet sent (`+0x115` == 0): `+0x115` = 1, message 0x20f {own handle, object id `+0x8c`, host flag `0x82441b00`} through `0x82377978` (online M5).
- **Placements**: 00_08 #6 p0 0 (ewall00_00, base files); **00_09 #92 / #94 / #98 p0 3 (ewall03_00 / 03_01 / 03_02) and 00_11 #106 / #108 p0 7 (ewall07_00 / 07_01)**: these textures live in the DLC packs (`_scratch/rebuild/dlcpk/01/data/gimmick/ewall`, `.../03/...`); `tools/rebuild_assets.mjs` `dlcEwall` (also `--dlc-ewall-only`) extracts them to `godot/assets/gimmicks/ewall/ewall03_00..02.png` / `ewall07_00..01.png` (2026-11-15; 464x368, 256x192, 640x352, 64x48, 800x240; 03_00 / 03_01 render as black silhouettes).
- Not breakable (no region; it fades only by its parent's 0x209). No effects, no SE.

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_erase_wall.gd`, `tools/rebuild_assets.mjs`) — DONE 2026-11-15 (1, 2, 4); 3 stays M5
1. Extract the DLC `ewall03_00..02` and `ewall07_00..01` textures (dlcpk 01 / 03) into `godot/assets/gimmicks/ewall/` in `rebuild_assets.mjs`; load them by the same name pattern.
2. Draw in layer 5 at depth 20655.36 (`DrawOrder.layer_depth(5, 20655.36)`): in front of the players and the fg walls.
3. **BUILT 2026-12-03** Online: relay 0x20f on arming (once, `sent` = +0x115), accept the kind-6 packet (`net_recv`: armed, no relay); `gimmick_relay_test`. Layout INFERRED (M5/30).
4. Test + render: the five DLC pictures load, z order over a player, fade 3 s.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-15): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (read 2026-11-15; the five DLC textures are extracted by `rebuild_assets.mjs` `dlcEwall`, fix 1 done): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (2026-11-15: fade 3 s, built): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (2026-11-15: none): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (2026-11-15: parent 0x209 once; built): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (2026-11-15: no region, not breakable): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (2026-11-15: none): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (read 2026-11-15; layer 5 depth 20655.36 built, fix 2): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (2026-11-15: none): every SE with its trigger
- [x] 10. Save / persistence (online 0x20f relay + kind-6 receive built 2026-12-03, fix 3; layout INFERRED, M5/30): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (2026-11-15): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (fix 4; `tests/gimmicks/erase_wall_test.gd`, `tests/tools/erase_wall_render.gd`): a render of every state, a test per rule, effects free themselves when the object is removed
- [ ] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [ ] a. INFERRED / INFERRED items here listed, each with what we shipped
  - [ ] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
  - [ ] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
  - [ ] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
