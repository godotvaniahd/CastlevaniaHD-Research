# survivalItem (level object)

Gimmick class `survivalItem` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a74c0`, name fn `0x823a74b0`. Stub from the discovery step of roadmap M4/09; nothing here is reverse engineered beyond the table read by `tools/gimmickclasses.mjs`. Behaviour notes are not written yet: they go into this doc as the checklist steps are read (one topic per file, CLAUDE.md rule 4). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: -.
- Hard sets: -.
- Survival sets: hard (6), normal (33).
- Totals: 0 normal / 0 Hard / 39 Survival.

## Godot
Built 2026-11-14 (Sonnet, fix list 1-2 and 4) and **2026-11-15 (online take built: world event `take` through `StageObjects.act`, `net_take()` removes the local pickup and starts the p2 respawn; pickups `local_only_of`; the params are float-typed raw bits in the real set.json and are decoded through `int()`; Item Score in `StageSession._on_pickup`; `tests/survival/survival_item_net_test.gd`)**: `godot/gimmicks/gimmick_survival_item.gd` (`GimmickSurvivalItem`), registered as `survivalItem` in `StageObjects` (it only runs when a Survival set is fed: the Survival mode / set loading is not built yet); invisible spawner at (x, snapFloor(x, y, 64)), item from p0 by the setItem packing, first delay p1 (<= 0: spawn at once), respawn p2, one-shot when p2 <= 0 (the spawner removes itself), the normal never-expiring `Pickup`, its `collected` signal = message 0x217. Not built: the online take (gimmick message 0x20f kind 6 and its receive, fix list 3) and the Survival Item Score (`o12 x 10`, with the Survival mode). Test `tests/gimmicks/survival_item_test.gd`; no render (invisible).

## Known so far (read 2026-11-08, roadmap M5/27; Survival rules: [SURVIVAL.md](../SURVIVAL.md))
- **A food spawner** (CONFIRMED). Object 0x110 bytes, vtable `0x821e75d8` (base `0x823722d8`): dtor `0x823a7580`, +0x08 init `0x823a7670`, +0x10 spawn step `0x823a76c8`, +0x1c update `0x823a7750`, +0x40 message `0x823a78f8`, +0x48 load `0x823a75d8`, +0x74 net message `0x823a7920`; sender `0x823a7948`.
- **Params** (load `0x823a75d8`): `+0x104` x, `+0x108` y = `0x82377178(x, y, 0x40)`; `p0` -> `+0xf0` item id = `[0x821d4878 + 4*(p0 >> 16)] + (p0 & 0xffff)` (kind << 16 | index; table = item-kind thresholds shifted by one, so kind 13 index i = global 2321 + i); `p1` float -> `+0xf4` first delay s; `p2` float -> `+0xf8` respawn delay s; `+0xec` = `p1 > 0 ? p1 : p2`.
- **Init** (+0x08): runs vt+0x60, then if `p1 <= 0` sets the spawn request `+0x10c`.
- **Spawn step** (+0x10): on a request, `+0xfc` = `0x82377e78(x, y, id, 1)` (the pickup spawner, flags 1 = never expires, STAGES.md setItem) and the pickup's `+0x7c` = this object's handle; -1 when nothing spawned.
- **Update** (+0x1c, dt): state 0 waits until the base "inactive" bit (vt+0x50 = `+0x80` bit 0) is clear, then state 1, timer 0. State 1 with no item out: timer += dt; the three take flags `+0x100..+0x102` are cleared once timer >= 0.5 x `+0xec` (`0x82103838`); timer >= `+0xec` -> spawn request. State 1 with an item out: nothing until a take flag is set; local take (`+0x100`) -> `0x823a7948`; remote take (`+0x101`) -> message 0x218 to the pickup (remove it); then `+0xec = p2`, `+0xfc = -1`, timer 0, and `p2 <= 0` -> the spawner turns itself off (`+0xe = 0`, removed flag `+0x16 = 1`).
- **Messages**: 0x217 from its pickup when a player touches it (pickup touch `0x82374ed0` sends 0x104 to the player and 0x217 to `+0x7c`) -> `+0x100 = 1` (only while an item is out); net type 6 (+0x74) -> `+0x101 = +0x102 = 1`. `0x823a7948`: when online (F) and `+0x102` clear, sets it and sends gimmick message 0x20f through `0x82377978` (packet kind 6 on the other consoles, CONFIRMED 2026-12-06, "Reads of 2026-12-06").
- The pickup is the normal item pickup (category 13 food -> used at once on touch, USE_ITEM_EFFECTS.md); in Survival the use also adds `o12 x 10` to Item Score (SURVIVAL.md).
- Placement / timings per set: SURVIVAL.md "survivalItem".
- **Draw / collision / sounds (checked 2026-11-13, Opus)**: vtable slot +0x24 (draw) is the empty stub `0x825f4170`; a scan of the class's code `0x823a7580..0x823a7a60` finds no call to the SE players (`0x82599310`, `0x825993b0`, `0x82250ad8`), the region / room-object registration (`0x823c4c40`, `0x82372cf8`) or the draw submit (`0x82472dc8`). So the spawner itself is invisible, has no box and no sound: what the player sees, touches and hears is the normal item pickup (`0x82373940`, flags 1 = never expires). CONFIRMED (absence in the class code).
- **Online receive (+0x74 `0x823a7920`)**: packet kind 6 while an item is out -> remote take `+0x101` = `+0x102` = 1 (the next update removes its pickup with 0x218 and starts the respawn timer); so a food taken on any console disappears on all and respawns p2 s later everywhere.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch 2; listing `0x823a7920..0x823a7a38`, decompile `0x82377978`)
- **Type-6 path** (CONFIRMED): the sender `0x823a7948` runs only online (`0x8243f6d0`) with `+0x102` clear; it sets `+0x102` and builds a message (class `0x821e5798`) **0x20f** {sender `+8` = target `+0xc` = own handle `+4`, `+0x10` = 0, `+0x14` = own object id `+0x8c`, `+0x18` = the host byte `0x82441b00()`, `+0x1c / +0x20` = (0, 0) from `0x82931880`}, and, when the gimmick manager `[0x8291d8fc]` exists, posts it with `0x82377978(obj, msg, 1)` (third argument 1 = skip the "sender object has flag bit 0" check). The relay maps 0x20f to **packet kind 6** with the 16 payload bytes `+0x14..+0x20` (FACTS "Gimmick net packet map"); the receiving console routes it by the object id `+0x8c` (= creation order, cellController.md 2026-12-05) to the spawner's vt+0x74 `0x823a7920`: **kind 6 only, and only while an item is out (`+0xfc` != -1)** -> `+0x101` = `+0x102` = 1; the next update sends 0x218 to the pickup (removed) and starts the p2 respawn. The taker's own echo (none is sent back) and a late packet after the take find no item out and do nothing.
- Godot (`gimmick_survival_item.gd` `_on_collected` -> `so.act(self, "take")`, `net_take`, `sent` cleared at half the delay; `survival_item_net_test`) matches; its header still says "NOT BUILT: the online take" (fix 5, comment).
- Rule 9: not an enemy-owned object (invisible, no box).

### Godot fix list 2 (BUILT 2026-12-06, godot 0d9aa9d; Sonnet; Opus read 2026-12-06; `godot/godot/gimmicks/gimmick_survival_item.gd`)
5. Comment only: header line 8: drop "the online take (... Survival online is not built ...)" from NOT BUILT; note "online take = 0x20f -> kind 6 {object id, host byte, 0, 0}, receive only while an item is out (built: `so.act` 'take' / `net_take`)".

## Godot fix list (Sonnet; Survival only, after the Survival mode build: roadmap M5/27)
**BUILT 2026-11-15 (M5/28 Survival, steps 1-4 below; see SURVIVAL.md "Godot build"). Not yet played.**
1. `StageObjects` (Survival sets): `survivalItem` -> invisible spawner at (x, snapFloor(x, y, 64)), item id from p0 (setItem packing), first delay p1 (<= 0: spawn at once), respawn p2.
2. Spawn the normal pickup (never expires); its touch -> 0x217 equivalent -> take; respawn timer p2 (0 = one-shot: the spawner removes itself); the 0.5 x delay take-flag clear rule.
3. Online: send the take (0x20f, kind 6) once; receive -> remove the local pickup, start the respawn.
4. Tests: first spawn after p1, respawn after p2, one-shot when p2 <= 0, take on one console removes it on the other (net test). No render (invisible).

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built; the online receive `0x823a7920` = `net_take`)
- [x] 2. Spawn and data: set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does (read 2026-11-08: p0 item, p1 first delay, p2 respawn; Survival sets only)
- [x] 3. State machine (stage-start gate built 2026-12-06, godot 3d34b87, `stage_start_gate_test`: state 0 waits for the hook (the first delay counts from the stage start); the p1 <= 0 Init spawn stays at the load): every state, timings, speeds, triggers, messages sent and received (switch -> gate links) (read 2026-11-08; online receive kind 6 read 2026-11-13; build pending (fix list 2-3))
- [x] 4. Collision (RE done: none in the class; the pickup's box): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (type-6 path read 2026-12-06, Godot matches; fix 5 comment only) (built: pickup touch = take, remote take online)
- [x] 6. Hit and break (RE done: no region, not breakable): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (RE done: none): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (RE done: invisible; the pickup draws): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (RE done: none in the class; the pickup's collect SE): every SE with its trigger
- [x] 10. Save / persistence (RE done: online take sync; built 2026-11-15): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (this doc + FACTS line): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (`survival_item_test`, `survival_item_net_test`; invisible: no render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No INFERRED / INFERRED value is open in this doc (the only INFERRED hit is the checklist wording). Shipped, all CONFIRMED from the exe: invisible spawner (draw slot = empty stub `0x825f4170`, no box, no sound; the pickup is the normal item pickup `0x82373940`, flags 1), item id from p0 (setItem packing), first delay p1 (<= 0: spawn at once), respawn p2.
    - Online transport shipped = world event `take` through `StageObjects.act` / `net_take` (exe: gimmick message 0x20f -> packet kind 6 {object id, host byte, 0, 0}, receive only while an item is out): same behaviour, Godot's own transport. No `INFERRED` items.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix:
    - **agrees, no mismatch.** PS3 `Gimic::SurvivalItem` overrides: ~dtor pair, Initialize (slot 3 = Xenon +0x08), Terminate, PreUpdate (5), PostUpdate (8 = Xenon update), ReceiveMessage (17 = Xenon +0x40, 0x217 from the pickup), SetParameter (19 = Xenon init, p0..p2), NetReceiveMessage (30 = Xenon +0x74 `0x823a7920`, packet kind 6 take) and NO Draw override (slot 10 inherited) = Xenon's empty draw stub, i.e. an invisible spawner. Extra methods `setItem()` (= p0 item packing) and `notifyBroken()` (= the pickup-taken notification 0x217 -> `+0x100`). Godot `gimmick_survival_item.gd`: spawner, respawn timers, `_on_collected` -> `act("take")`, `net_take` all map 1:1; no child / effect class exists in PS3 either.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why:
    - none: no further names or data. The class has no shader, model or effect object (invisible spawner); the PS3 method names `setItem` / `notifyBroken` only label routines already read (INFERRED names).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason:
    - no INFERRED value open, nothing to settle; the `notifyBroken` name stays INFERRED (a label only, the Xenon routine `0x823a7948` already read and CONFIRMED by the 2026-12-06 listing).

Read against the original side by side 2026-12-27 (M8/06): spawn step `0x823a76c8`, update `0x823a7750` in raw code: same as ours.
