# Throwing Star (Fuma, `gshuriken`)

Kind: subweapon. Used by: [Fuma](../../characters/fuma.md).
Migrated 2026-11-01 from `docs/FUMA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **`gshuriken` = Throwing Star** (`0x84991aa0`): the parent (param 0) spawns `n` stars by level byte b = level - 1: **b < 4 -> 3, b < 8 -> 4, b == 8 -> 5**
  and removes itself (same counts as the Belmont Shuriken); star i: **vx = dir x 269.73** (4.5 px/tick), **vy = -269.73 x i / n** (a fan upward, star 0
  flat); anim **OPD 31** (frame 54, 16 x 16, box -4,-4 8x8); the vertical speed is cleared at age 0.25 s (the stars then fly straight); lives 1.0 s.
  Sound 0xb4 (the knife whoosh, `SE_PL_ATK_KNIFE`) once at the first star.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Fuma shot DLLs (DLC package 05 (no title-update version); decompiles `re/dllFc{Mdaiko,Gshuriken,Curseexpl}_decompiled.c`, base 0x84880000 / 0x84980000 / 0x84900000). The shot objects are DLL classes; their vtables were not located (the init address is not stored in a plain vtable scan of the DLL image), so only the routines the docs name are listed, the rest are NOT READ.

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| parent init | `0x84991aa0` (744 b) | age 0: builds a request struct (`0x80000042`, power = parent `vt+0x1cc`, flags = `vt+0x1c4`, re-hit = `vt+0x1d0` = row `o14`, child count 3 / 4 / 5 by `vt+0x1c8` < 4 / < 8 / == 8, index in `param`), pushes each child with `vt+0x4b4`, then removes itself (`vt+0x158`) | FAITHFUL (re-read 2026-11-10) | `FumaStar.count_for`, `FumaSubweapons._push` (no parent object) |
| child init (same function, age > 0) | `0x84991aa0` | vx = dir x `UNK_849b10a0`-based 269.73; vy = (`UNK_849b10a4` x `UNK_84981d1c` / n) x i; `vt+0x2cc(0x1f,1,0)` (anim 31), `vt+0x278(0,5)`, `vt+0x19c(1)`; **`vt+0x404(0xb4, pos, 0)` only for index 0** | FAITHFUL | `FumaStar.setup_fuma` / `_start` |
| `84991d88` / `84991e80` / `84991ed0` | sizes 244 / 80 / 272 | update (vy cleared at 0.25 s, life 1.0 s) / hit / death | NOT READ | `FumaStar._update` |
| enemy-hit slot | - | V-OBSERVED (Xenia 2026-10-28) and CONFIRMED 2026-11-16: vtable `0x84981d40` slots +0x38 / +0x40 / +0x44 / +0x48 = `0x84991e80` (hit off, removed next update) | FAITHFUL | `FumaStar._on_enemy` |

### Godot implementation
Host `FumaSubweapons` (`godot/characters/fuma/attacks/fuma_subweapons.gd`, extends `BelmontSubweapons`: `_request`, `_push`, pose 0xde/0xdf for the War Drum, 0xef/0xf0 others, 15 ticks); object **`FumaStar`** (`godot/characters/fuma/attacks/fuma_star.gd`, extends `BelmontShot`, draws from `assets/players/fuma` OPD). Test `godot/tests/characters/fuma_test.gd`; render `godot/tests/tools/fuma_render.gd` shows the body anims only, not the shots.

### Mismatches found (Godot against the documented exe values)
- The DLL's parent object (spawns the stars and removes itself) is not built: Godot spawns the stars directly (equivalent; the request-struct re-hit field `vt+0x1d0` = row `o14` = 1 f is applied through `_configure`).
- Star fan: exe vy = (`UNK_849b10a4` x `UNK_84981d1c` / n) x i with n = child count (the doc reads -269.73 x i / n): matches `FumaStar` (`-SPEED * i / count`).
- C2 applies (Fuma host = `BelmontSubweapons`).

### Data closed 2026-11-10
- OPD p_fuma anim 31 = frame 54 (19 ticks): 16 x 16, origin (-8,-9), box (-4,-4) 8 x 8 (matches the doc).
- Hit flags `flags_of(1570)` = bits 0, 2 -> 0x20 | 0x80 | 0x20000 = 0x200a0 (slash + pierce). Row 19: L1 8 .. L9 32, MP 10, re-hit 1 f, `o08` 50.
- Sound: SE 0xb4 plays once, for index 0, via `vt+0x404` (decompile line 309 of `re/dllFcGshuriken_decompiled.c`).

### Rule 9 (does the attack break shots / breakables)
Star vanishes on an enemy (V-observed), pierces otherwise; breaking enemy shots is not wired (Fuma host = Belmont host, C2). Open RE: whether the star's base class ends it on touching a breakable shot.

### Opus RE briefs (one per open step)
- **Step 1.** Locate the shot class vtable (use `tools/ghidra/shot_registry.py` / `xref.py` on the DLL image; the plain scan for the init address found nothing): list every slot (init, update, hit / enemy slot, tile slot, destructor) with its role.
- **Step 3.** Fuma throw Enter `0x83641518` / `0x83641730` (air): see shared brief S1. The star uses pose 0xef / 0xf0 (OPD 23 / 24, 3 x 5 t).
- **Step 4.** Spawn base point of the request (`p[0x17..0x18]` = position copied from the parent): the cast point? Child offsets 0.
- **Step 5.** The DLL class's enemy-hit slot (what ends the star on an enemy: the host base `0x84a11f98`-style class or the DLC shot base), tile behaviour, the age 0.25 s vy clear, life 1.0 s (all read 2026-11-16: ends on tiles and on the first enemy, closing table below).
- **Step 6.** Box closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 7.** Row 19 -> `gshuriken` mapping is by name; damage inputs come from the request struct (`vt+0x1cc`): confirm they equal `0x82533878(1, 19-row..)`.
- **Step 8.** Star spin? draw layer, both facings (render).
- **Step 9.** Done by decompile: SE 0xb4 for index 0 only (built). Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Exe findings (Opus 2026-11-16)
- **DLL vtables and hit slots (Opus 2026-11-16, from the DLL images)**: vtables hadouken `0x84a01d48`, gshuriken `0x84981d40`, mdaiko `0x84881d38`, curseexpl `0x84901d58`. Shell slots (DLC_ENEMIES.md "Shot hit slots": vt+0x38 tile, +0x40 guard region (flag 0x10), +0x44 the shot's attack hit a body, +0x48 the shot was hit): **pulse (hadouken `0x84a11e38`) and star (gshuriken `0x84991e80`) end on all four** (hit off via vt+0x19c(0), removed next update): they stop at the first enemy they hit and at solid tiles, they do NOT pierce or pass walls; **War Drum (mdaiko)**: only +0x40 (`0x84891cc8`) ends it, tile / contact / hit are `blr`: it pierces and passes walls; **Hexplosives (curseexpl)**: tile `blr` (the bomb uses its own probes), +0x40 -> burst `0x84911fd0`, +0x44 / +0x48 -> burst only for the bomb (`+0x328` = 1 for the parent, 0 for the sparks, `0x84911af8`): the bomb bursts on the first enemy, the sparks pierce.
- **Spawn point (CONFIRMED 2026-11-16)**: the host request spawner `0x8246fb18` places every cast / subweapon object of a player at the owner's **body-rect middle** (`0x82448730`: position + rect centre), + (0, 8) only for Axe Armor (DLL vt+0x240 char id 0x10, `0x821f8980`), and passes it to the factory `0x82487ef8` (`0x824881c8`). Godot `CharacterSpells.cast_origin()` = `Player.target_point()` = the same point.

## Exe findings, closing pass (Opus 2026-11-16)
Read from `re/dllFcGshuriken_decompiled.c` and `_scratch/dllshot/all/dllshotFCgshuriken.pe` (base 0x84980000; constants `0x84981cd8..`: 0.001, pi, 59.94, **0.25**, **1.0**, 10, 0, -1, 5, 2, 3). Class vtable `0x84981d40`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| +0x10 init, parent (param 0) | `0x84991aa0` | builds the child request {pos = own pos, facing, **category 1, id 0x13** (row 19), power = vt+0x1cc (own power), flags = vt+0x1c4, re-hit = vt+0x1d0 (row o14 = 1 f), depth = (u16 `+0x29a` x 0.001) x 2 + vt+0x1d4, layer 5}; n = 3 / 4 / 5 by the level byte < 4 / < 8 / == 8; pushes n children (param = i << 8 \| n) with `vt+0x4b4`, then removes itself (`vt+0x158`) | FAITHFUL (Godot spawns the stars directly, same result) | `FumaSubweapons._push`, `FumaStar.count_for` |
| +0x10 init, child | `0x84991aa0` | dir = -1 if facing else +1; vx = dir x 269.73 (`0x849b10a0`), vy = (-89.91 (`0x849b10a4`) x 3.0 (`0x84981d1c`)) / n x i = -269.73 x i / n (Godot matches); age fields reset; part 0 = anim 0x1f (OPD 31) looping, part `+0x2a` = 1 (DLC sprite file), layer 5 (`vt+0x278(0, 5)`), hit on; SE 0xb4 for i == 0 only | FAITHFUL | `FumaStar.setup_fuma` / `_start` |
| +0x24 update | `0x84991d88` | skip while the freeze byte `+0x1f0`; life `+0x31c` += dt: past **1.0 s** hit off + state 1; flight time `+0x324` += dt: at >= **0.25 s** vy = 0; state 1 -> removed in the same update | FAITHFUL | `FumaStar._update` |
| +0x38 tile, +0x40 guard region, +0x44 body contact, +0x48 was hit | `0x84991e80` (all four) | hit off, state 1 -> removed next update | +0x44 FAITHFUL (`_on_enemy`), tile / guard built (FU-S1, `fuma_shots_test`) | `FumaStar._on_enemy` |
- **Tile**: the shell's base update tests the tile at the star's point (probe offset 0) and calls `vt+0x38` for a non-water, non-half-cell solid tile (DLC_ENEMIES.md "Shot hit slots"): **the star ends at walls, floors and ceilings**.
- **Flags**: o06 = 5 (bits 0, 2) -> 0x80000002 | 0x20 | 0x80 = **0x800000a2**, o08 +50 (no 0x20000).
- **Row mapping CONFIRMED**: the child request names category 1 id 0x13 (row 19), so the host factory maps row 19 to `gshuriken`. Damage = category 1 formula 8 .. 32 (+ INT term), the children carry the parent's power.
- **Breakable shots**: an enemy shot's hurt bit 8 is a body contact for the shell (`vt+0x44`): the star breaks it and ends there. The star itself has no hurt bit (flags have no bit 3), so `vt+0x48` never fires.
- **Edge cases**: pushed at the Enter (shared/subweapon-shot.md 5); the stars outlive the thrower; no child list: each star ends on its own (unlike the Belmont Shuriken, M-S1 does not apply here).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table (vtable located 2026-11-16, hit slots above): every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. Closing table above (2026-11-16).
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10: MP 10, slot pick, poses 0xef / 0xf0 for row 0x13, crouch rewrite, no held type (fuma.md 2); built and tested.**
- [x] 3. Cast state: the shared Belmont throw (shared/subweapon-shot.md 1; Fuma Enters `0x83641358` / `0x83641518` / `0x83641738`): pose 0xef / 0xf0 (OPD 23 / 24, 15 t), push at the Enter. Built.
- [x] 4. Spawn: the owner's body-rect middle (host `0x8246fb18`, CONFIRMED 2026-11-16) plus the init offsets in the facts.
- [x] 5. Object state machine: 269.73 px/s, fan vy cleared at 0.25 s, 1.0 s; ends on the first body / breakable shot (built), on a solid tile and on a guard region (built, FU-S1); re-hit 1 f.
- [x] 6. Boxes: OPD 31 box (-4, -4) 8 x 8; flags 0x800000a2; breaks breakable enemy shots and ends.
- [x] 7. Damage: category 1 row 19 (proven by the child request id 0x13), 8 .. 32 + INT term. Built.
- [x] 8. Effects and draw: OPD 31 looping, layer 5, no scale, no effect object, mirrored by the facing.
- [x] 9. Sounds: every SE / voice with its trigger. **Done 2026-11-10: the only sound call in `gshuriken` is SE 0xb4 for star index 0 (`vt+0x404`), played in Godot.**
- [x] 10. Edge cases: push at Enter, stars outlive the thrower, each star ends alone; freeze byte pause only.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md Fuma line extended; INFERRED items have roadmap lines.**
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed. Built 2026-11-16 (Sonnet): `godot/tests/characters/fuma_shots_test.gd` + render `godot/tests/tools/fuma_shots_render.gd`. FU-S1 built (tile + guard end; breakable walk shared C2).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_FCgshuriken` (Fuma DLC shot DLL (our dllFcGshuriken, vtable 0x84981d40)); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open.
