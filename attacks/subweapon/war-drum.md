# War Drum (Fuma, `mdaiko`)

Kind: subweapon. Used by: [Fuma](../../characters/fuma.md).
Migrated 2026-11-01 from `docs/FUMA.md`: facts copied verbatim, tags kept.

## Facts (verbatim)
- **`mdaiko` = War Drum** (`0x84891aa8`): one shot; spawn `x + dir x 6, y - 4`; **vx = dir x 209.79** (3.5 px/tick), vy 0; anim **OPD 30** (frame 53,
  16 x 16, box -7,-7 14x14); lives **0.7 s**, then hidden and removed. Sound 499 (`SE_PL_ICENEEDLE_01`) at the spawn. At the owner's top level (`vt+0x1c8 == 8`,
  i.e. level 9) the shot is created with a factor 2.0 (`vt+0x264` = part scale x / y, and `vt+0x178(1)` makes the box follow the scale: sprite 32 x 32, box 28 x 28; CONFIRMED 2026-11-16), otherwise 1.0.

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Fuma shot DLLs (DLC package 05 (no title-update version); decompiles `re/dllFc{Mdaiko,Gshuriken,Curseexpl}_decompiled.c`, base 0x84880000 / 0x84980000 / 0x84900000). The shot objects are DLL classes; their vtables were not located (the init address is not stored in a plain vtable scan of the DLL image), so only the routines the docs name are listed, the rest are NOT READ.

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| init | `0x84891aa8` (356 b) | spawn `x + dir x 6, y - 4`; vx = dir x 209.79 (`0x84881cf0` / `84881d10` = +-1 times `UNK_848b10a0`); anim OPD 30; `vt+0x2cc(0x1e, 1, 0)`, `vt+0x264(factor)` (2.0 at level 9: `vt+0x1c8 == 8`), `vt+0x178(1)`, `vt+0x19c(1)`; **`vt+0x404(499, pos, 0)`** = SE 499 | FAITHFUL (decompile re-read 2026-11-10); factor 2.0 built (FU-D1, `fuma_shots_test`) | `FumaDrum.setup_fuma` / `_start` |
| `84891a20` / `84891c10` / `84891cc8` / `84891d18` | sizes 136 / 180 / 80 / 272 | neighbouring shot-class routines (ctor, update, hit / death) | NOT READ | `FumaDrum._update` (life 0.7 s) |
| hit / tile slots | - | read 2026-11-16 (closing table below): +0x38 / +0x44 / +0x48 `blr` (passes walls, pierces), +0x40 guard region ends it | FAITHFUL | no `_on_enemy` / `_on_tile` |

### Godot implementation
Host `FumaSubweapons` (`godot/characters/fuma/attacks/fuma_subweapons.gd`, extends `BelmontSubweapons`: `_request`, `_push`, pose 0xde/0xdf for the War Drum, 0xef/0xf0 others, 15 ticks); object **`FumaDrum`** (`godot/characters/fuma/attacks/fuma_drum.gd`, extends `BelmontShot`, draws from `assets/players/fuma` OPD). Test `godot/tests/characters/fuma_test.gd`; render `godot/tests/tools/fuma_render.gd` shows the body anims only, not the shots.

### Mismatches found (Godot against the documented exe values)
- **M-W1:** at level 9 (`vt+0x1c8 == 8`) the init calls `vt+0x264(2.0)` (factor) instead of 1.0; `FumaDrum` ignores it (known). Whether it scales the sprite, the box or the speed is unread.
- **M-W2 (data):** SE 499 maps in `godot/assets/audio/se.json` to `SE_PL_ICENEEDLE_01` (neighbours: 498 `SE_PL_MAGNET`, 500 `SE_PL_ICENEEDLE_02`), so "cue unmapped" in fuma.md / war-drum.md is wrong: it is mapped by the base id table, but a War Drum playing an ice-needle sound is suspect (the DLC may bring its own bank / table). Godot plays it (`SePlayer.play(499)`) with whatever the table gives.
- Spawn base point: the host spawner `0x8246fb18` puts every cast / subweapon object at the owner's body-rect middle (CONFIRMED 2026-11-16, below).

### Data closed 2026-11-10
- OPD p_fuma anim 30 = frame 53 only (19 ticks, looped by Godot): 16 x 16, origin (-8,-8), box (-7,-7) 14 x 14 (matches the doc).
- Hit flags `flags_of(1568)` = 66 -> 0x40 | 0x800 | 0x20000 = 0x20840 (strike + holy). Row 17: L1 11 .. L9 88, MP 10, re-hit 24 f, `o08` 150. Pose OPD 25 (stand, 0xde) / 26 (air, 0xdf), 15 t.
- SE 499 = `SE_PL_ICENEEDLE_01` in the base table (M-W2).

### Rule 9 (does the attack break shots / breakables)
Doc: no enemy / tile slot, so the drum pierces. Wave vs breakable enemy shots: not wired for any Fuma shot (Fuma uses `FumaSubweapons` = `BelmontSubweapons` host: same C2 gap). The original region flags are `0x80000042` (parent request struct in `gshuriken`: player | 2 | element 0x40) which include the attacker bits that qualify; whether the **drum wave breaks shots** is an open RE item.

### Opus RE briefs (one per open step)
- **Step 1.** Locate the shot class vtable (use `tools/ghidra/shot_registry.py` / `xref.py` on the DLL image; the plain scan for the init address found nothing): list every slot (init, update, hit / enemy slot, tile slot, destructor) with its role.
- **Step 3.** Fuma throw Enter `0x83641518` (stand) / `0x83641668` (crouch, rewrites to 0x17) / `0x83641730` (air): movement during the pose, cancels, the push call `0x8364cca0(this, row, 2, 0, 0)` timing (Godot pushes at Enter as the Belmonts); anim 0xde / 0xdf for row 0x11 only. Same list as shared brief S1.
- **Step 4.** The spawn base: what the host puts into `+0x5c/+0x60` of the DLL shot (the cast point? the body centre `0x82448730`?), the facing flag `obj+0x21c`, `x + dir x 6, y - 4` offsets. Expected: CONFIRMED base point.
- **Step 5.** Life 0.7 s, hidden then removed, the vt+0x264 factor (M-W1), the enemy-hit / tile behaviour (all read 2026-11-16 below).
- **Step 6.** Box closed from data. Open: the factor, flag bits 0x80000042 vs Godot `0x20840`, breakable shots. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 7.** Which shot-base category / id the Fuma DLC shots use for the damage (`0x82533878`); whether row 17 = `mdaiko` is by the host's DLC factory table (closed 2026-11-16: proven through the sibling child requests, below). Expected: CONFIRMED row -> DLL mapping and damage inputs.
- **Step 8.** Wave draw: additive / palette / layer, scale at level 9, both facings (render).
- **Step 9.** SE 499: find which cue the DLC means (own bank / table?) and map it; the single call is `vt+0x404(499, ...)` at the end of the init.
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Exe findings (Opus 2026-11-16)
- **DLL vtables and hit slots (Opus 2026-11-16, from the DLL images)**: vtables hadouken `0x84a01d48`, gshuriken `0x84981d40`, mdaiko `0x84881d38`, curseexpl `0x84901d58`. Shell slots (DLC_ENEMIES.md "Shot hit slots": vt+0x38 tile, +0x40 guard region (flag 0x10), +0x44 the shot's attack hit a body, +0x48 the shot was hit): **pulse (hadouken `0x84a11e38`) and star (gshuriken `0x84991e80`) end on all four** (hit off via vt+0x19c(0), removed next update): they stop at the first enemy they hit and at solid tiles, they do NOT pierce or pass walls; **War Drum (mdaiko)**: only +0x40 (`0x84891cc8`) ends it, tile / contact / hit are `blr`: it pierces and passes walls; **Hexplosives (curseexpl)**: tile `blr` (the bomb uses its own probes), +0x40 -> burst `0x84911fd0`, +0x44 / +0x48 -> burst only for the bomb (`+0x328` = 1 for the parent, 0 for the sparks, `0x84911af8`): the bomb bursts on the first enemy, the sparks pierce.
- **Spawn point (CONFIRMED 2026-11-16)**: the host request spawner `0x8246fb18` places every cast / subweapon object of a player at the owner's **body-rect middle** (`0x82448730`: position + rect centre), + (0, 8) only for Axe Armor (DLL vt+0x240 char id 0x10, `0x821f8980`), and passes it to the factory `0x82487ef8` (`0x824881c8`). Godot `CharacterSpells.cast_origin()` = `Player.target_point()` = the same point.
- **Level 9 factor**: the child init calls DLL vt+0x264(2.0, part 0) when the level byte (vt+0x1c8) == 8, else 1.0: vt+0x264 = `0x84890858` writes part 0 scale x and y (`+0x38 / +0x3c` of the 0x84-byte part record): the drum is **drawn at scale 2.0 at level 9** (CONFIRMED). Whether the box grows with it (host part flag, the DLL sets part byte `+0x2a` = 1) is not read.

## Exe findings, closing pass (Opus 2026-11-16)
Read from `re/dllFcMdaiko_decompiled.c`, the DLL image `_scratch/dllshot/all/dllshotFCmdaiko.pe` (base 0x84880000, `tools/ghidra/ppcd.py`) and the host shell (`re/xe_decompiled.c`). Class vtable `0x84881d38`.
| Slot | Address | Role | Status | Godot |
|---|---|---|---|---|
| +0x10 init | `0x84891aa8` | dir = -1 if facing flag `+0x21c` else +1; x += 6 dir, **y -= 4**; vx = dir x 209.79 (`0x848b10a0`), vy 0; scale f = **2.0 when the level byte vt+0x1c8 == 8** (level 9), else 1.0; part 0 = anim 0x1e (OPD 30) looping (`vt+0x2cc(0x1e, 1, 0)`), part byte `+0x2a` = 1 (sprite file from the DLC package, host `0x8248ecec`), **layer 5** (`vt+0x278(0, 5)` = part `+0x18`), `vt+0x264(f, 0)` = part scale x / y, **`vt+0x178(1)` = DLL `+0x206` -> host `+0x15a` "box follows the sprite scale"** (shell sync-in `0x824920e0`, category 0x10000, copies DLL vt+0x1e8 = byte `+0x206` into host `+0x15a`), hit on (`vt+0x19c(1)`), SE 499 at the position | FAITHFUL including scale + box scale (built, FU-D1) | `FumaDrum.setup_fuma` / `_start` |
| +0x24 update | `0x84891c10` | skip while DLL `+0x1f0` (host freeze byte, vt+0x1c0); life `+0x31c` += dt; past **0.7 s** (`0x84881ce4`): hit off, state 1, removed in the same update (`vt+0x158`) | FAITHFUL | `FumaDrum._update` |
| +0x38 tile / +0x44 body contact / +0x48 was hit | `blr` | nothing: passes walls (the shell tile path only computes a contact normal, `0x82490b28` -> DLL vt+0x118, no push-out), pierces bodies and breakable shots | FAITHFUL (Godot pierces, ignores tiles) | - |
| +0x40 guard region | `0x84891cc8` | hit off, state 1 (removed next update) | BUILT (FU-D1, `FumaDrum` guard end) | - |
- **Level 9 box**: with host `+0x15a` = 1 the box query passes the part position to `0x823d3700`, which scales the OPD box about it by the sprite scale (paper-airplane.md "+0x15a"): at level 9 the drum box is **(-14, -14) 28 x 28** (OPD box (-7, -7) 14 x 14 x 2), the sprite 32 x 32. CONFIRMED (code path; the War Drum is the second writer of `+0x15a` = 1 after the Paper Airplane, through the DLL sync).
- **Row mapping**: rows 18 / 19 are proven by their child requests (category 1, id 0x12 / 0x13 in curseexpl / gshuriken); row 17 = `mdaiko` follows (three rows, three subweapon DLLs). Damage = category 1 formula (FACTS "Subweapon shot damage": d = o0a + (o0c - o0a) x 0.125 x (level - 1), x Brilliant Mail, + (d / 64 + 0.25) x INT): 11 .. 88, re-hit o14 = 24 f.
- **Flags**: builder `0x82533088` from o06 = 66 (bits 1, 6) -> 0x80000002 | 0x40 | 0x800 = **0x80000842**; o08 = +150 (positive: **no 0x20000**). Godot `flags_of` already follows G-F1 (0x20000 only for o08 < 0).
- **SE 499**: the DLC package 16 (`dlcpk/05`) ships no sound bank (only `data/player`), so `vt+0x404(499)` plays the base-table cue **`SE_PL_ICENEEDLE_01`** (the patched exe's name slot table, AUDIO.md). CONFIRMED (code path + package contents).
- **Edge cases**: pushed at the Enter of 0x17 / 0x19 (shared/subweapon-shot.md 1 and 5): hurt / death after the Enter frame keep the drum; the drum is owned by the object list and outlives its thrower; the only pause is the host freeze byte `+0x1f0`.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above). Prepared 2026-11-10 (Sonnet); the open steps are for an Opus RE pass.

- [x] 1. Routines table (vtable located 2026-11-16, hit slots above): every vtable routine of the attack's object / DLL state, each FAITHFUL / INFERRED / NOT BUILT with its Godot function. Closing table above (2026-11-16).
- [x] 2. Costs and gates: MP / hearts / soul cost, cooldown, level scaling, what blocks the cast (state, air, crouch, held button, other soul active). **Done 2026-11-10: MP 10 (`o10`), slot pick, pose 0xde / 0xdf for row 0x11, crouch throw stands him up (as Simon), no held type; CONFIRMED code (fuma.md 2), built (`FumaSubweapons._request`) and tested (`fuma_test`).**
- [x] 3. Cast state: Fuma's throw = the shared Belmont throw code (shared/subweapon-shot.md 1; Fuma Enters stand `0x83641358`, crouch `0x83641518` (rewrites to 0x17 and runs its Enter), air `0x83641738`): pose **0xde stand / 0xdf air for row 0x11** (OPD 25 / 26, 3 steps x 5 t = 15 t), push `0x8364cca0(row, 2, 0, 0)` at the Enter, stand stops him unless from a back-dash, air keeps the arc; no held type. Built (`FumaSubweapons`).
- [x] 4. Spawn: the owner's body-rect middle (host `0x8246fb18`, CONFIRMED 2026-11-16) plus the init offsets in the facts.
- [x] 5. Object state machine: 209.79 px/s, no gravity, 0.7 s, passes walls, pierces bodies and breakable shots, ends on a guard region; re-hit 24 f.
- [x] 6. Boxes: OPD 30 box (-7, -7) 14 x 14, **x 2 at level 9 (box follows the scale)**; flags 0x80000842; breaks breakable enemy shots and flies on.
- [x] 7. Damage: category 1 row 17 (row mapping proven through the sibling child requests), 11 .. 88 + INT term. Built (`BelmontSubweapons.damage_of`).
- [x] 8. Effects and draw: OPD 30 looping, layer 5, sprite scale 2.0 at level 9, no effect object, mirrored by the facing.
- [x] 9. Sounds: SE 499 = `SE_PL_ICENEEDLE_01` (no DLC bank exists; the base cue plays). Built (`SePlayer.play(499)`).
- [x] 10. Edge cases: push at Enter (hurt after it keeps the drum), outlives the thrower, freeze byte pause only; co-op: per-thrower object.
- [x] 11. Docs: values tagged and in FACTS.md; no INFERRED value without a roadmap line. **Done 2026-11-10: FACTS.md Fuma line extended (SE 499 mapping, init calls); INFERRED items have roadmap lines.**
- [x] 12. Render + test: a render (`godot/tests/tools/*_render.gd`), a test, effects free themselves when the owner is removed. Built 2026-11-16 (Sonnet): `godot/tests/characters/fuma_shots_test.gd` + render `godot/tests/tools/fuma_shots_render.gd`. FU-D1 built (guard end, level 9 scale 2.0 + box 28 x 28).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **CLEAN**: none open; the neighbouring routines marked NOT READ in the doc stay open (Ghidra/Xenon read, not a demo-name question).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **CLEAN (names only, no Ghidra body)**: agrees: PS3 `Shot_Dll_FCmdaiko` (Fuma DLC shot DLL (our dllFcMdaiko, vtable 0x84881d38)); values Xenon-CONFIRMED in this doc, no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why Names only: the class name and its vtable slot names (no new values; the PS3 symbol index carries no data tables). None further.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason No INFERRED item settled by the demo; nothing to mark CONFIRMED. none open; the neighbouring routines marked NOT READ in the doc stay open (Ghidra/Xenon read, not a demo-name question).
