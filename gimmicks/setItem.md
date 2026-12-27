# setItem (level object)

Gimmick class `setItem` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x823a4eb8`, name fn `0x823a4ea8`. **Checklist RE run (Opus, 2026-11-14)**: every routine read (below). Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_00 (1), 00_01 (1), 00_02 (1), 00_03 (1), 00_04 (1), 00_05 (1), 00_07 (1), 00_08 (1), 00_09 (1), 00_11 (1).
- Hard sets: 00_00 (1), 00_01 (1), 00_02 (1), 00_03 (1), 00_04 (1), 00_05 (1), 00_07 (1), 00_08 (1), 00_09 (1), 00_11 (1).
- Survival sets: -.
- Totals: 10 normal / 10 Hard / 0 Survival.

## Godot
Built: `StageObjects` spawns it (`gimmick_set_item.gd`). Fix 1 applied 2026-11-14 (Sonnet): online (`StageObjects.net_act` set) each pickup is taken only by the local player (`Pickup.local_only_of`); solo keeps the first-touch rule. Test `set_item_test.gd` (online block).

## Known so far
- set.dat init row from STAGES.md: | setItem | create 0x823a4eb8 (object 0xe4 B), vtable 0x821e7428, init 0x823a4f88 | no visible body, no x/y use (set.dat x = y = 0). params = **12-byte triples {x, y, packed item}** (paramBytes / 12): item id = `0x821d4878[packed >> 16] + (packed & 0xffff)` (same packing as treasureBox pairs); id != 0 and object manager exists -> `0x82377e78(x, y, id, 1)` spawns the item pickup `0x82373940` with spawn flags 1. Initialize 0x823a5000 calls Ready (vt+0x60) then sets sleep byte obj+0x16 = 1. Removal uses obj+0x17 (0x825beb60). CONFIRMED (decompile). stage00_00: 1 object, 5 triples, all category 13 use items: (2928,2352) id 2376 Meat Strip, (294,1136) 2342 Red Licorice, (888,992) 2329 Popcorn, (1930,1679) 2376 Meat Strip, (3616,1376) 2352 Pizza (names from useset.json) |
- Existing notes: STAGES.md "setItem (placed items)".

## RE (Opus, 2026-11-14, checklist run 1)
CONFIRMED from `re/xe_decompiled.c` (exe 0.0.2.4). Godot: `GimmickSetItem` (`godot/gimmicks/gimmick_set_item.gd`), test `tests/gimmicks/set_item_test.gd`.

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x823a4f30` | free | - | FAITHFUL |
| +0x08 | Load `0x823a5000` | Calls Ready (vt+0x60), then sleeps (+0x16 = 1). The [release pass](../UI_AND_GIMMICKS.md#shared-gimmick-dispatch) checks +0x17 | `RefCounted` helper (no node) | FAITHFUL |
| +0x48 | Init `0x823a4f88` | per 12-byte triple {x, y, packed}: id = BASE[packed >> 16] + (packed & 0xffff); id != 0 and objects enabled -> `0x82377e78(x, y, id, 1)` | `entries` / `add_to` | FAITHFUL |
| other | stubs | no update, draw, region, message or online slot | - | n/a |
- The placed thing is the item pickup `0x82373940` (flags 1 = never expires; ground placement by `0x82377e78`): its look, collect SE and notice are the pickup's (STAGES.md "setItem", COMBAT.md "Pickups").
- **Co-op**: the spawner has no online slot, so every console spawns its own copy of each item and the pickup's collect handler applies only to the console's local player (`0x82374ed0`, FACTS "Soul/item pick-up"): every player can take each placed item once. Godot's "first player to touch it takes it" differs.

### Godot fix list (Sonnet): APPLIED 2026-11-14
1. Online: each console keeps its own copy of every setItem pickup, collectable by its local player only (no world event); solo unchanged.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete)
- [x] 2. Spawn and data (triples, packing, id 0 skipped: built)
- [x] 3. State machine (sleeps after spawning the pickups)
- [x] 4. Collision (none)
- [x] 5. Interaction (the pickups: per-console copies in co-op: only the local player takes them, built and tested)
- [x] 6. Hit and break (nothing to break)
- [x] 7. Effects (none)
- [x] 8. Draw (none of its own; the pickup draws)
- [x] 9. Sounds (none of its own)
- [x] 10. Save / persistence (pickups never expire; online copies per console, local player only)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (`set_item_test`; nothing of its own to render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - No `INFERRED` / `INFERRED` item in the doc (all CONFIRMED from the decompile, "Checklist RE run").
    - Shipped difference to note: online each console keeps its own pickup copy, collectable by its local player only (`Pickup.local_only_of`, no world event), as the exe (no online slot, collect handler `0x82374ed0` applies to the local player); solo keeps the first-touch rule.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: **agrees, no mismatch.** PS3 twin `Gimic::SetItem` (5 own rows incl. 2 dtors, the smallest gimmick class): Initialize (3) = Xenon +0x08 Load (PS3 `0x0033706c` and Xenon `0x823a5000` both call Ready and set sleep byte `+0x16`); Terminate (4) = unload; SetParameter (19) = +0x48 Init (12-byte triples {x, y, packed}, id = BASE[packed >> 16] + (packed & 0xffff); Godot `entries` / `add_to` spawning pickups). No PreUpdate / PostUpdate / Draw / ReceiveMessage / NetReceiveMessage rows = Xenon "other: stubs" (no update, draw, region, message, online slot): agrees. Godot `RefCounted` helper (no node) spawns the pickups once and needs no per-frame processing. Child classes: none (the pickup is the shared item object).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: the PS3 class has no helper methods beyond the five overrides (no named spawn helper in `all_symbols.tsv`); the pickup it spawns is the shared item class (COMBAT.md "Pickups").
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: none open: nothing INFERRED in this doc.

Read against the original side by side 2026-12-27 (M8/06): load `0x823a5000` in raw code: same as ours (the class only places items at the load).
