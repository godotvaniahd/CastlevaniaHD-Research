# searchSwitch (invisible hidden-item sensor)

Class index 37, create `0x823a48e8` (object 0x120 B), vtable `0x821e73a8`. Init `0x823a4a08`, update `0x823a4d58`, sensor `0x823a4bd8`. No draw, no sprite, no sound. Godot: `godot/gimmicks/gimmick_search_switch.gd`, test `godot/tests/gimmicks/fountain_search_test.gd`. CONFIRMED (decompile) unless tagged.

- **Params** (u32 each; the item part exists only when the param block is >= 0x1c bytes): `p0` / `p1` = box width / height (0 keeps the default 16 / 16, `+0xf0/+0xf4`); `p2` = mode (< 7, `+0xf8`, else 0); `p3` != 0 -> flag `+0xfc`; `p4` = packed item (same packing as setItem / treasureBox: `BASE[p4 >> 16] + (p4 & 0xffff)`, `+0x110`); `p5`, `p6` = item spawn x, y (`+0x114/+0x118`). Box centred on `(x, y)` (raw set.dat y, no floor snap): `x +- w/2`, `y +- h/2` (`+0x100..0x10c`).
- **Sensor** (`0x823a4bd8`, every frame): asks `0x82372980` whether the local player's body centre is in the box (all edges inclusive, switch.md); mode 0 fires for any player, otherwise the player's current DLL state (`player+0x924` object, vt+0x3c0) must match: mode 1 = 7, 8, 9, 10 or 0x18 (crouch family / slide / crouch swing); 2 = 0xa (slide); 3 = 0x21; 4 = 0xc (double jump); 5 = 0x16 (dive kick); 6 = 0x16..0x19 or 0xa (swings, dive kick, slide). A match sets `+0xfd`. State 0x21 is entered from idle while input bit 2 is held (CHARACTER_PHYSICS.md); bit 0x4 is Up (ATTACK_AND_CANDLES.md, INFERRED), so **mode 3 = stand in the box holding Up** (was INFERRED; settled below, "Mode 3" = look-up state 0x21, FACTS).
- **Update** (state `+0xe4`): 0 waits for the object to load, then 1. State 1 with `+0xfd` set: sends 0x209 to its child list (`0x823b51e8`; stage00_08 index 30 has the child `lightningWeather`, not built), and online (`0x8243f6d0`) with `p3 != 0` relays the trigger to the other consoles (corrected 2026-11-14, "Checklist audit"); sets `+0x11c`, state 2. The sensor then spawns the item with `0x82377e78(p5, p6, item, 0x11)` (flag 0x10 = no ground placement, flag 1 = no despawn timer) and state 2 removes the object. So **one trigger per object, the item stays until picked up** (collect sound for category 14 is `0x25`, `Pickup.collect_se`).
- **Corrected 2026-12-24:** the items are 5000-point treasures (Konami Man, Crown, Bell, ...), used on touch and never stored. The tables carry the right names since then; see [loot](../loot/README.md) "Hidden treasures".
- **Chapter 1 placements** (all items are category 14 = specialset, global id 7321 + record index; names from `assets/json/specialset_named.json`):

| stage | index | box at (x, y), w x h | mode | item at (x, y) |
|---|---|---|---|---|
| 00_00 | 104 | (480, 1312) 32x32 | 0 any | 7323 Bell at (384, 1256) |
| 00_02 | 89 | (1952, 1120) 32x32 | 5 dive kick | 7326 Moai at (1952, 1088) |
| 00_05 | 72 | (4048, 736) 32x32 | 0 any | 7328 Goemon at (3872, 784) |
| 00_07 | 116 | (3584, 320) 32x32 | 3 hold Up | 7325 Vic Viper at (4048, 180) |
| 00_08 | 32 | (1616, 488) 32x48 | 3 hold Up | 7321 Konami Man at (3728, 472) |
| 00_08 | 30 | (1536, 724) 30x90 | 0 any | no item, only 0x209 to the child (lightning), co-op flag set |

- **Godot** (online relay built 2026-11-14: p3 != 0 online posts the world event `trigger` through `StageObjects.act`; the host's broadcast calls `net_trigger()` on every console's copy, which fires its children and its own item once; `relayed` = +0xfe stops a re-send; p3 = 0 and solo fire locally; test `search_switch_test`): `GimmickSearchSwitch` is registered in `StageObjects` (movers list, `update` per frame). Fires when the player's `body_rect()` overlaps the box; `state_id()` maps the rebuilt Player to the DLL state ids (slide 0xa, dive kick 0x16, double jump 0xc, swings 0x17/0x18/0x19, crouch 7, hold-Up idle 0x21; INFERRED mapping); the spent object stays inert. The pickup = `Pickup` persistent, flags 0x11, at (p5, p6). The 0x209 messages are only the `triggered` signal (the lightning child is not built).
- **Gaps / V check**: Up = state 0x21 (does holding Up at the 00_07 / 00_08 spots give the item?); what a category 14 special is for (traced 2026-10-25: only stored, slot class -1, no other reader; not a spell for Alucard either: CHARACTERS.md "How Alucard gets spells"; question for V); 00_08 index 30's lightning effect.
- **Pick-up check (2026-10-24, `godot/tests/items/ch1_loot_audit_test.gd`)**: the 00_00 spot spawns item 7323 = specialset record 2 "Bell" (category 14, **not** the soul 1651+row; the soulset row "Lerajie" is a separate item). Soma can collect it: `Pickup.apply` -> `save.acquire(7323, 1)` (cap 9), collect sound 0x25, notice "Lerajie". `ItemCatalog` now names kind 14 from `specialset_named.json` and the pickup icon is item-sheet cell `o30` (`0x823c9448` case 0xe reads rec+0x30). The generic pick-up (0x82460f40) does nothing else for category 14, so the soul level of Lerajie is **not** raised; what a held special item does for Soma (specialset ids 62..70 share their numbers with soulset ids 62..66) is OPEN (needs a trace of readers of save bytes 0x1400+7321..7329).

## Checklist audit (Opus, 2026-11-14, run 1)
Routines (vtable `0x821e73a8`, slot by slot) against `godot/gimmicks/gimmick_search_switch.gd`:
| slot | routine | Godot | status |
|---|---|---|---|
| +0x00 | dtor `0x823a49b0` | node free | FAITHFUL |
| +0x08 | Load `0x8238f098` (just calls vt+0x60: no graphics) | - | FAITHFUL |
| +0x10 | sensor `0x823a4bd8` (mode test, item spawn once `+0x11c`) | `update` | FAITHFUL |
| +0x1c | Update `0x823a4d58` (states 0..2) | `update` | INFERRED (online relay, fix 1) |
| +0x24 | stub (no draw) | - | FAITHFUL |
| +0x48 | Init `0x823a4a08` | `add_to` | FAITHFUL |
| +0x74 | online receive `0x823a4e80` (listing): kind 1 while untriggered -> `+0xfe` = 1 (no re-relay), `+0xfd` = 1 (triggered) | `net_trigger` via the world event `trigger` | BUILT 2026-11-14 (fix 1) |
- **Correction (2026-11-14)**: the 0x209 sent when online (`0x8243f6d0`) with p3 != 0 goes through `0x82377978(.., 1)`, the network relay, **not to the parent**: the other consoles' copies receive it (vt+0x74 kind 1) and trigger as well (children 0x209, their own item spawn). With p3 = 0 every console's copy only reacts to the players it sees itself. Placed: 00_08 #30 (the lightning child) has p3 set.
- **Mode 3** = the look-up state 0x21 (Up held in idle; FACTS "Look-up state 0x21"): settled, no longer INFERRED.
- Not breakable, no collision (the box is only the sensor), no draw, no SE (the item's collect SE belongs to the pickup).
- `lightningWeather` (00_08 #30's child) is built since 2026-11-14 and linked (`triggered` -> `stop`).

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_search_switch.gd`) - applied 2026-11-14
1. Online: when p3 != 0, send the trigger as a world event so every console's copy fires (children + its own item); p3 = 0 stays local.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-14: complete, "Checklist audit")
- [x] 2. Spawn and data (box, mode, flag, item, item point: built)
- [x] 3. State machine (load, trigger once, removal: built)
- [x] 4. Collision (none; sensor box only)
- [x] 5. Interaction (modes 0..6 by player state, mode 3 = look-up 0x21: built)
- [x] 6. Hit and break (not breakable)
- [x] 7. Effects (none)
- [x] 8. Draw (none: invisible)
- [x] 9. Sounds (none)
- [x] 10. Save / persistence (online relay of the trigger when p3 != 0: world event `trigger`, `search_switch_test`)
- [x] 11. Docs (this doc + FACTS lines)
- [x] 12. Render + test (`fountain_search_test`; nothing to render)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - `state_id()` mapping of the rebuilt Player to the DLL state ids (slide 0xa, dive kick 0x16, double jump 0xc, swings 0x17 / 0x18 / 0x19, crouch 7, hold-Up idle 0x21): shipped as INFERRED in the Godot paragraph (modes 1..6 read from `0x823a4bd8`, the Godot player state names are mapped by us). Mode 3 = state 0x21 is settled.
    - Online relay (fix 1, `trigger` world event, `net_trigger()`, `relayed` = +0xfe): rated INFERRED in the routines table; shipped as a host-relayed world event instead of the exe's packet via `0x82377978`.
    - Open (not INFERRED values): what a category 14 special is for (question for V); 00_08 #30 lightning child (built since 2026-11-14).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: **agrees, no mismatch.** PS3 twin `Gimic::SearchSwitch` (8 own rows incl. 2 dtors): Initialize (3) = Xenon +0x08 Load (no graphics); Terminate (4) = unload; PreUpdate (5) = +0x10 sensor `0x823a4bd8` (Godot `update`, box vs `body_rect()`, mode test, item spawn once); PostUpdate (8) = +0x1c Update states 0..2; no Draw row = Xenon +0x24 stub (no draw); SetParameter (19) = +0x48 Init (p0..p4 box / mode / flag / packed item); NetReceiveMessage (30) = Xenon +0x74 online receive `0x823a4e80` (Godot `net_trigger` via the world event). Helpers: `notifyChild()` = the 0x209 to the child list (`0x823b51e8`; Godot `triggered` signal, lightningWeather child), `notifyNetworkSync()` = the p3 != 0 relay `0x82377978` (Godot `StageObjects.act` `trigger`). Child classes: none (pickup spawn is the shared Pickup path).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: more from the demo: names only: `notifyChild`, `notifyNetworkSync`, `NetReceiveMessage(Gimic::Packet const*)` (the packet type of the relay).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: (1) the `state_id()` -> DLL-state mapping: the vtable map gives no player-state enum names; settling it needs the PS3 Player state names against the Xenon DLL state ids (belongs to the characters audit, not this class). (2) the online transport (world event vs the exe packet) is a DECISIONS-style transport difference, not a value the demo can settle. (3) category 14 special use: a game-design question for V.

Read against the original side by side 2026-12-27 (M8/06): sensor `0x823a4bd8` (the seven player states), update `0x823a4d58` in raw code: same as ours.
