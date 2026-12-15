# Hexplosives (Fuma, `curseexpl`)

Kind: subweapon. Used by: [Fuma](../../characters/fuma.md).
Migrated 2026-11-01 from `docs/FUMA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **`curseexpl` = Hexplosives** (`0x84911aa8`, `0x84911ce8`): the parent (param 0) is a rolling bomb: spawn `y + 4`, anim **OPD 32** (frame 56, box
  -4,-4 8x8), **vx = dir x 149.85** (2.5 px/tick), **vy = 119.88** (2 px/tick) while it has no floor under it and 0 on the floor (it follows the ground; floor
  flag `+0x8d`, contact probes at (0, 8), (0, -8), (-8, 0), (8, 0)); it explodes after **1.0 s** or when the ceiling / left / right probe touches
  (`0x84911fd0`). The explosion pushes `n` children (3 / 4 / 5 by level as the stars) at angles **180 x i / (n - 1) degrees** (0, 90, 180 / 0, 60, 120, 180 / 0, 45,
  90, 135, 180): child speed **149.85** along the angle, `vx = 149.85 cos a`, `vy = -149.85 sin a` (a fan over the top, not mirrored by the facing), anim
  **OPD 33** (frame 55, box -4,-4 8x8), lives **0.4 s**; sound 0xb4 at the launch, 0x37 at the burst. The bomb itself is removed after the burst.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Fuma shot DLLs (DLC package 05 (no title-update version); decompiles `re/dllFc{Mdaiko,Gshuriken,Curseexpl}_decompiled.c`, base 0x84880000 / 0x84980000 / 0x84900000). The shot objects are DLL classes; their vtables were not located (the init address is not stored in a plain vtable scan of the DLL image), so only the routines the docs name are listed, the rest are NOT READ.

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| parent init | `0x84911aa8` (576 b) | rolling bomb: spawn `y + 4`, anim OPD 32 (frame 56), vx = dir x 149.85, vy 119.88 off the floor / 0 on it; **`vt+0x404(0xb4, pos, 0)` at the launch** | FAITHFUL (decompile line 270) | `FumaHexplosive.setup_bomb` / `_start` |
| burst / child init | `0x84911ce8` (740 b) | n children (3 / 4 / 5), angles 180 x i / (n - 1) degrees, 149.85 px/s, OPD 33 (frame 55), 0.4 s; **`vt+0x404(0x37, pos, 0)` at the burst** (decompile line 395) | FAITHFUL | `FumaHexplosive._burst` / `setup_spark` |
| probe / ceiling-wall test | `0x84911fd0` (92 b) | explode after 1.0 s or when the ceiling / left / right probe touches | FAITHFUL (doc) | `FumaHexplosive._update` |
| `84912050` (272 b) | - | neighbouring shot routine (update / hit) | NOT READ | - |
| enemy-hit slot | - | V-OBSERVED (Xenia 2026-10-28) and CONFIRMED 2026-11-16: +0x44 / +0x48 -> burst `0x84911fd0` for the bomb only (`+0x328` = 1), the sparks pierce | FAITHFUL | `FumaHexplosive._on_enemy` |

### Godot implementation
Host `FumaSubweapons` (`godot/characters/fuma/attacks/fuma_subweapons.gd`, extends `BelmontSubweapons`: `_request`, `_push`, pose 0xde/0xdf for the War Drum, 0xef/0xf0 others, 15 ticks); object **`FumaHexplosive`** (`godot/characters/fuma/attacks/fuma_hexplosive.gd`, extends `BelmontShot`, draws from `assets/players/fuma` OPD). Test `godot/tests/characters/fuma_test.gd`; render `godot/tests/tools/fuma_render.gd` shows the body anims only, not the shots.

### Mismatches found (Godot against the documented exe values)
- Bomb spawn uses the cast point + (0, 4). See the launch clearance adjustment below.
- Flags (corrected 2026-11-16): element bit 9 maps to hit flag **0x2000** in the exe builder (`0x82533088`; bit 10 = 0x4000, the poison bit SHOT_FLAGS reads for the Mold Spore); Godot's `0x20 << 9` = 0x4000 is wrong (FU-H3).
- Spark fan is not mirrored by the facing (matches the doc). C2 applies.

### Data closed 2026-11-10
- OPD p_fuma anim 32 = frame 56 (bomb): 16 x 16, origin (-8,-8), box (-4,-4) 8 x 8; anim 33 = frame 55 (spark): 16 x 16, origin (-9,-8), box (-4,-4) 8 x 8 (both match the doc).
- Hit flags of row 18 = bits 3, 9 -> 0x100 | **0x2000** | 0x20000 = 0x22100 (corrected 2026-11-16: bit 9 -> 0x2000 in the exe builder; Godot `flags_of` gives 0x4000, fix FU-H3), `o08` -300. Row 18: L1 12 .. L9 72, MP 10, re-hit 12 f.
- Sounds read in the DLL: 0xb4 (launch), 0x37 (burst), both via `vt+0x404`.

### Rule 9 (does the attack break shots / breakables)
Bomb and sparks: no enemy-shot interaction is documented; the bomb is V-observed to explode on an enemy. Breaking enemy shots is not wired for Fuma shots (C2). Open RE: whether the bomb explodes on touching a breakable shot.

### Opus RE briefs (one per open step)
- **Step 1.** Locate the shot class vtable (use `tools/ghidra/shot_registry.py` / `xref.py` on the DLL image; the plain scan for the init address found nothing): list every slot (init, update, hit / enemy slot, tile slot, destructor) with its role. Include the bomb ground-follow routine (flag `+0x8d`).
- **Step 3.** Fuma throw Enter (pose 0xef / 0xf0): see shared brief S1.
- **Step 4.** Spawn base: cast point vs the object position given by the host; bomb y + 4 offset; whether the bomb is created inside the floor (Godot lifts it) or the exe places it differently.
- **Step 5.** Ground follow (probes, `+0x8d`), explode conditions, the enemy-hit slot, spark lifetime 0.4 s and whether sparks interact with tiles.
- **Step 6.** Boxes closed from data. Open: flag 0x4000 meaning, enemy-hit slot, breakable shots. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 7.** Row 18 -> `curseexpl` by name; confirm the spark damage = the row power (each spark is a request child like the stars).
- **Step 8.** Bomb / spark draw: spin? additive? the burst has no explosion effect object in the docs (only the sparks): confirm nothing else is drawn at `0x84911ce8`.
- **Step 9.** Done by decompile: SE 0xb4 (launch) and 0x37 (burst) only. Open: none.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Exe findings (Opus 2026-11-16)
- **DLL vtables and hit slots (Opus 2026-11-16, from the DLL images)**: vtables hadouken `0x84a01d48`, gshuriken `0x84981d40`, mdaiko `0x84881d38`, curseexpl `0x84901d58`. Shell slots (DLC_ENEMIES.md "Shot hit slots": vt+0x38 tile, +0x40 guard region (flag 0x10), +0x44 the shot's attack hit a body, +0x48 the shot was hit): **pulse (hadouken `0x84a11e38`) and star (gshuriken `0x84991e80`) end on all four** (hit off via vt+0x19c(0), removed next update): they stop at the first enemy they hit and at solid tiles, they do NOT pierce or pass walls; **War Drum (mdaiko)**: only +0x40 (`0x84891cc8`) ends it, tile / contact / hit are `blr`: it pierces and passes walls; **Hexplosives (curseexpl)**: tile `blr` (the bomb uses its own probes), +0x40 -> burst `0x84911fd0`, +0x44 / +0x48 -> burst only for the bomb (`+0x328` = 1 for the parent, 0 for the sparks, `0x84911af8`): the bomb bursts on the first enemy, the sparks pierce.
- **Spawn point (CONFIRMED 2026-11-16)**: the host request spawner `0x8246fb18` places every cast / subweapon object of a player at the owner's **body-rect middle** (`0x82448730`: position + rect centre), + (0, 8) only for Axe Armor (DLL vt+0x240 char id 0x10, `0x821f8980`), and passes it to the factory `0x82487ef8` (`0x824881c8`). Godot `CharacterSpells.cast_origin()` = `Player.target_point()` = the same point.

## Exe findings, closing pass (Opus 2026-11-16)
Read from `re/dllFcCurseexpl_decompiled.c` (init line ~213, update ~292) and `_scratch/dllshot/all/dllshotFCcurseexpl.pe` (base 0x84900000). Class vtable `0x84901d58`, object 0x32c bytes (ctor `0x849118e0`). Fields: `+0x284` param, `+0x318` state, `+0x31c` age, `+0x320` life, `+0x324` dir, **`+0x328` = 1 bomb / 0 spark**.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| +0x10 init, bomb (param 0) | `0x84911aa8` | life **1.0 s**, `+0x328` = 1, part 0 = anim 0x20 (OPD 32) looping; enables the four shell probes (`+0x230..+0x233` = 1) at **floor (0, 8), ceiling (0, -8), left (-8, 0), right (8, 0)** (`vt+0xfc / 0x104 / 0x10c / 0x114`); **y += 4**; vx = dir x 149.85 (`0x84931140`), vy = **119.88** (`0x84931144`); SE 0xb4 | FAITHFUL (probe kinds differ, below) | `FumaHexplosive.setup_bomb` / `_start` |
| +0x10 init, spark (param = angle \| 0x100) | `0x84911aa8` | life **0.4 s**, `+0x328` = 0, anim 0x21 (OPD 33) looping, angle = (param & 0xff) x pi/180, vx = 149.85 cos a, vy = -149.85 sin a (`0x84931148`; no facing); no probes | FAITHFUL | `FumaHexplosive.setup_spark` |
| common init tail | | part `+0x2a` = 1 (DLC sprite file), layer 5 (`vt+0x278(0, 5)`), hit on | FAITHFUL | - |
| +0x24 update | `0x84911ce8` | skip while the freeze byte; state 0: age += dt, past life -> burst `0x84911fd0`; bomb: **if the ceiling, left and right probe results are all 0: vy = floor result == 0 ? 119.88 : 0, else burst**; state 1 (bomb only, same update as the life burst, next update after a probe burst): push n children {category 1, **id 0x12** (row 18), power / flags / re-hit (row o14 12 f) of the bomb, depth as hadouken, layer 5, param = (180 x i / (n - 1)) \| 0x100}, n = 3 / 4 / 5 by level byte < 4 / < 8 / == 8; SE 0x37 at the bomb; state 2; state 2 -> removed | FAITHFUL (order and probes; closing table 2026-11-16) | `FumaHexplosive._update` / `_burst` |
| burst `0x84911fd0` | `0x84911fd0` | state 0 only: hit off; state = 1 for the bomb, 2 for a spark (`lzcnt(+0x328) >> 5` + 1) | FAITHFUL | `FumaHexplosive._burst` |
| +0x40 guard region | `0x84912030` | `b 0x84911fd0`: the bomb bursts, a spark ends | built (FU-H1, `fuma_shots_test`) | - |
| +0x44 body contact / +0x48 was hit | `0x84912038` | `+0x328 == 0` (spark) -> return; else burst: **the bomb bursts on the first body or breakable shot, the sparks pierce** | FAITHFUL | `FumaHexplosive._on_enemy` |
| +0x38 tile | `blr` | the shell tile test does nothing for this class (the bomb uses its own probes, the sparks pass walls) | FAITHFUL | - |
- **Probes (shell update `0x82490310`, DLC_ENEMIES.md "Shot terrain probes")**: before the DLL update the host runs, at the integer point position + offset, the floor probe `0x823c2d80` (`StageHit.floor_ofs`, one-way floors count), the ceiling probe `0x823c29c8` (`ceil_ofs`), the left / right wall edges `0x823c2468` / `0x823c2720` (`edge_l` / `edge_r`: 0 for slopes, half walls in their open half and cells without bit 0x02); results `+0x234..+0x240` (non-zero = touching). **There is no push-out**: the bomb is not lifted onto the floor; it falls at 119.88 px/s until its point (0, 8) is inside a floor cell (it can sink up to 2 px), then rolls with vy 0; it bursts when the head point (0, -8) is in a ceiling or the side points (+-8, 0) are in a wall cell. Spawned at the body-rect middle + (0, 4) (standing: about 11 px above the feet, box bottom above the floor; crouching: the floor probe starts inside the floor and the bomb rolls on at that height). Godot uses the directional StageHit probes and the clearance adjustment below.
- **Flags**: o06 = 520 (bits 3, 9) -> 0x80000002 | 0x100 | **0x2000** (bit 9 -> 0x2000, FACTS "Attack-info builder") = 0x80002102; o08 = **-300** -> **0x20000** and |300| -> shot `+0x18` (player victims only, shared doc 4). The 2026-11-10 "bit 9 -> 0x4000" in "Data closed" was wrong: bit 9 = 0x2000 (curse), bit 10 = 0x4000 (poison). Godot `flags_of` uses the builder table (check FU-H3).
- **Row mapping CONFIRMED** by the child request id 0x12 (row 18). Damage = category 1 formula 12 .. 72 + INT term; the sparks carry the bomb's power and re-hit.
- **Breakable shots**: the bomb bursts on a breakable enemy shot (its hurt bit 8 = body contact `vt+0x44`); the sparks break it and fly on (`0x84912038` returns for a spark). A guard region (`vt+0x40`) bursts the bomb and ends a spark (state 2).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table (vtable located 2026-11-16, hit slots above): every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. Closing table above (2026-11-16).
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10: MP 10, slot pick, poses 0xef / 0xf0 for row 0x12, crouch rewrite, no held type (fuma.md 2); built and tested.**
- [x] 3. Cast state: the shared Belmont throw (shared/subweapon-shot.md 1; Fuma Enters `0x83641358` / `0x83641518` / `0x83641738`), pose 0xef / 0xf0 (15 t), push at the Enter. Built.
- [x] 4. Spawn: the owner's body-rect middle (host `0x8246fb18`, CONFIRMED 2026-11-16) plus the init offsets in the facts.
- [x] 5. Object state machine: bomb 149.85 / 119.88 px/s with the four point probes (no push-out), burst at 1.0 s / ceiling / wall / first body, breakable shot or guard; sparks 0.4 s, pierce bodies and breakable shots, end on a guard region, pass walls.
- [x] 6. Boxes: OPD 32 / 33 boxes (-4, -4) 8 x 8; flags 0x80022102; re-hit 12 f.
- [x] 7. Damage: category 1 row 18 (proven by the child request id 0x12), 12 .. 72 + INT term, sparks = bomb power. Built.
- [x] 8. Effects and draw: OPD 32 / 33 looping, layer 5, no explosion effect object (the burst draws only the sparks), no scale.
- [x] 9. Sounds: every SE / voice with its trigger. **Done 2026-11-10: the only sound calls in `curseexpl` are SE 0xb4 (launch) and 0x37 (burst), played in Godot.**
- [x] 10. Edge cases: push at Enter, bomb and sparks outlive the thrower, freeze byte pause only.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md Fuma line extended; INFERRED items have roadmap lines.**
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed. Built 2026-11-16 (Sonnet): `godot/tests/characters/fuma_shots_test.gd` + render `godot/tests/tools/fuma_shots_render.gd`. FU-H1 / H2 / H3 built (guard bursts, point probes without push-out, flags 0x22100).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: the matched INFERRED hit is the generic checklist step 11 line (items have roadmap lines, 2026-11-10); no open INFERRED value tag. Shot DLL `curseexpl` init `0x84911aa8` / `0x84911ce8` read; its Xenon vtable was not located.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `Shot_Dll_FCcurseexpl` is the DLC shot-DLL class (`ReleaseShot`, `SetCreateShotParamList`, `Initialize`, `PostInitLoading`, `Update` / `UpdateSerial` / `UpdateParallel`, `Draw`, `OnHitObject`, `OnHitCallback`, `OnHitShild`, `OnHitVictim`, `OnDamage`, `OnDead`, `Finish`, `Destroy`) = the Fuma curseexpl shot DLL with parent bomb plus star children; no mismatch. Values Xenon-CONFIRMED.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `Shot_Dll_FCcurseexpl` (also names the DLL slot layout, which fills the doc's gap that the Xenon vtable was not located). Sibling `Shot_Dll_FCgshuriken`, `Shot_Dll_FCmdaiko` for the other Fuma DLLs.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

## Launch clearance (2026-12-15)

V observed a low cast rolling partly underground. The DLL has no push-out. As a deliberate Godot correction the bomb checks its bottom before moving and again on landing. A negative floor result within the bottom half places the centre eight pixels above the first solid row. Deeper hits stay available to the wall probes. The signed result ends one pixel above solid, so add one. The same setup runs for replayed bombs. `fuma_shots_test` compares airborne landings with low casts in both directions.
