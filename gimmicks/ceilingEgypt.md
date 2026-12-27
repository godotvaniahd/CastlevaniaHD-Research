# ceilingEgypt (level object): falling stone ceiling block on two ropes (foot-switch trap)

Gimmick class `ceilingEgypt` of the exe object factory (`0x82377770`, class table `0x821d7ac8`, exe 0.0.2.4): create fn `0x8239d6d0`, name fn `0x8239d6c0`. **RE complete (Opus, 2026-11-13)**, built 2026-11-14 (fix list below). It is a subclass of the **ceiling base class** described in [ceilingGuillotine.md](ceilingGuillotine.md) "Ceiling base class" (Init, modes, states, region, dust, online): read that first. Index row: [INDEX.md](INDEX.md).

## Placement (set.json `objects[].name`, stage ids; counts per stage)
- Normal sets: 00_04 (7). Hard sets: 00_04 (7, identical). Survival sets: -.
- All seven: **p0 = 0 (message mode)**, each the child of its own `footSwitch` (p0 = 1): objects 52 / 57 / 61 / 65 at y 2016 (x 1776 / 1872 / 1968 / 2064, switches 51 / 56 / 60 / 64), 70 / 74 / 78 at y 2208 (x 3728 / 3824 / 3920, switches 69 / 73 / 77). Stepping on the switch sends 0x20a byte 1 ([footSwitch.md](footSwitch.md), SearchLight uses the same message) -> the block drops; the release (byte 0) is ignored.

## Godot
Built 2026-11-14 (Sonnet): `godot/gimmicks/gimmick_ceiling.gd` (base) + `gimmick_ceiling_egypt.gd`, registered in `stage_objects.gd` (footSwitch child link for the message mode); test `tests/gimmicks/ceiling_test.gd` (00_04 Normal / Hard waits, cycle timing, boxes, SE, dust, messages), render `tests/tools/ceiling_render.gd`. snapCeil / snapFloor with limit 0 = no search limit (read from `0x82377208` / `0x82377178`); the surface is the exe snap helpers' (CONFIRMED 2026-12-06, ceilingGuillotine.md "Reads of 2026-12-06"), and Godot uses them (`snap_ceil` / `snap_floor`, fix 7 built 2026-12-06). Not seen in play.

## RE (Opus, 2026-11-13)
CONFIRMED from `re/xe_decompiled.c` and `ppcd.py` / `vmx128.mjs` listings (exe 0.0.2.4).

**Routines** (vtable `0x821e6cb0`, alloc 0x16c, create `0x8239d6d0` -> base ctor `0x8239cde8` + two texture slots `+0x14c` / `+0x15c`): +0x00 dtor `0x8239d770`; +0x08 Load `0x8239d838` (`dchd_default` -> `+0x148`; `data/gimmick/needleCeil/tenjo/tenjyo00_00.dds` -> `+0x14c`, `tenjyo00_01.dds` -> `+0x15c`); +0x24 Draw `0x8239d8b8` (layer 2); +0x7c fall start `0x8239e080`; +0x80 first landing `0x8239e118`; +0x84 second landing `0x8239e2c0`; +0x98 loaded `0x8239ec30`; +0x9c `0x8239ec80` (rope sampler -> wrap); +0xa0 pose `0x8239df68`; +0xa4 `0x8239ede8`; +0xac top offset `0x8239e078` = **32**; flags = base **0x30081**; every other slot = base (ceilingGuillotine.md).

**Region box (`0x8239df68`)**: **x - 48 .. x + 48, (top + drop - 24) .. (top + drop + 4)** (`0x821c0324` = 48), top = y + 32: the block's lower edge, 96 px wide. Neutral, 10 % max HP, 0.5 s re-hit (base); not breakable; no solid box (the block does not carry or stop anyone).

**Sounds** (at (x, floor)): fall start **0x113 `SE_GM_TENJO_FALL`**; first landing **0x112 `SE_GM_TENJO_CHAKUTI`**; second landing 0x112 again.

**Dust**: first landing, **8 puffs from (x - 40, floor - 4) to (x + 40, floor - 4)** (base dust rule).

**Draw `0x8239d8b8`** (all quads translated to (x, top + drop), render y up; white; half-texel UV inset; layer 2, flags `|= 4 | 0x1c0`, blend `0x82931b4c`, shader `+0x148`):
1. One 8-vertex item, depth `+0x110`: **two ropes** of `tenjyo00_00` (3 x 16, wrapped) at **x -26 .. -23 and 25.5 .. 28.5** (`0x821c0990` = -26, `0x821d63d0` = 25.5, + texture width 3), each from the **ceiling** (`+0x120`) down to **21 px above the reference point** (static `0x82922c94` = 37 - 16, initialiser `0x827f1520`); v from -drop / 16 to 1 (the rope texture rides with the block).
2. **Block** `tenjyo00_01` (110 x 48): x -55 .. 55, world top + drop - 40 .. top + drop + 8, full texture, depth `+0x110` + 32.768 (in front of the ropes).
No flip.

**Effects**: landing dust only.

### Open (roadmap M4/09)
- None in the class.

### Godot fix list (Sonnet; subclass of the shared `gimmick_ceiling.gd`, ceilingGuillotine.md fix list 1-3)
1. Offset 32, mode 0 child of its footSwitch (0x20a byte 1 = trigger), box x +-48 / y -24..+4, flags 0x30081.
2. SE 0x113 on the fall start, 0x112 on both landings, at (x, floor); dust 8 over x +-40 at floor - 4.
3. Draw: two 3 px ropes at -26 / +25.5 from the ceiling to ref - 21 (texture rides along), block 110 x 48 at ref - 40 .. ref + 8 in front; layer 2 band.
4. Tests: a footSwitch press drops it, release does nothing, a press during the fall is lost, one during the 1 s top wait drops it at once after re-arm; box and SE; render: top, falling, floor, rising.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (built 2026-11-14): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (snap surface = exe helpers, fix 7 built 2026-12-06; was open: snap surface height (read 2026-12-06: the exe snap helpers with limit 0; Sonnet fix 7 in ceilingGuillotine.md open)) (built 2026-11-14): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (built 2026-11-14): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (built 2026-11-14): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (built 2026-11-14): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (built 2026-11-14): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (built 2026-11-14)
- [x] 8. Draw (built 2026-11-14)
- [x] 9. Sounds (built 2026-11-14)
- [x] 10. Save / persistence (built 2026-11-14)
- [x] 11. Docs (this doc + FACTS line)
- [x] 12. Render + test (built 2026-11-14: `ceiling_test.gd` green, `ceiling_render.gd` looked at; not seen in play)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None INFERRED / INFERRED. The one former stand-in, the ceiling / floor snap surface, is now the exe helpers `snap_ceil(x, y, 0)` / `snap_floor(x, y + 16, 0)` (CONFIRMED 2026-12-06, built as fix 7); built as fix 7 2026-12-06.
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::NeedleCeilingEgypt`** (`_ZTVN5Gimic18NeedleCeilingEgyptE`, 17 own rows incl. 2 dtors) on `Gimic::NeedleCeiling` (base slots below). `vtables.tsv` rows 3 `Initialize` / 4 `Terminate` / 8 `PostUpdate` / 10 `Draw` / 19 `SetParameter` / 32 `onStepFall` / 33 `onStepBound` / 34 `onStepLanding` / 35 `onStepRollUp` / 36 `onStepAfter` / 39 `isLoadComplete` / 40 `initSetting` / 41 `updateHitRect` / 42 `releaseResource` / 44 `getReviseY` map one-to-one to Xenon Load `0x8239d838` / Unload (base `0x8239f1b8`) / Update stub `0x8239d8b0` / Draw `0x8239d8b8` / Init stub `0x8239d830` / fall start `0x8239e080` / first landing `0x8239e118` / second landing `0x8239e2c0` / rise start / rise end / loaded `0x8239ec30` / after load `0x8239ec80` / pose `0x8239df68` / unload `0x8239ede8` / top offset `0x8239e078` = 32 (Egypt is the only one of the three that overrides `getReviseY`, as the doc's "Egypt 32, Guillotine 40, Pocky 0" shows; Egypt's `onGoSign` / `dataLoadUpdate` are base, matching the doc).
    - Destructor shift (as PushBox.md): Xenon slot N = PS3 slot N + 1 for N >= 1. PS3 base `Gimic::NeedleCeiling` (own vtable `_ZTVN5Gimic13NeedleCeilingE`, shared by Egypt / Guillotine / Pocky = the doc's "ceiling base class") owns `PreUpdate` (5 = Xenon +0x10 region slot `0x8239d138`), `ReceiveMessage` (17 = +0x40 `0x8239d640`, 0x209 / 0x20a byte), `onGoSign` (31 = +0x78 armed), `onStepIdle` (37 = +0x90 re-armed), `dataLoadUpdate` (38 = +0x94 load step), `getBoundRate` (43 = +0xa8, 0.5), `getAttackAttr` (45 = +0xb0, 0x30081), `getAttackPower` (46 = +0xb4, 10), `getAttackSec` (47 = +0xb8, 0.5 s). `PostUpdate` (8) is the per-subclass 4-byte stub = Xenon `b 0x8239d2b8`; `SetParameter` (19) = Xenon `b 0x8239cf58` (Init). No `NetReceiveMessage` override = the Xenon online slot stub (no sync, as the doc says). No child / effect classes (dust is the shared `0x82372ef0` helper).
  - [x] c. More the demo can give for this file: none beyond optional naming: a Ghidra read of `Gimic::NeedleCeiling::PostUpdate` (`Gimic::NeedleCeiling::` has 32 named symbols) would give a named cross-check of the 8-state machine and modes 0 / 1 / 2, but every state, constant and message is already CONFIRMED from Xenon; no shader / data file is involved.
  - [x] d. Settled here: (1) PS3 class + method names for all 15 non-dtor own overrides and the `NeedleCeiling` base slots (INFERRED PS3 names matched by slot - 1, each agreed by the already-read Xenon routine; recorded in b). Left open: no INFERRED item remains in this doc, nothing for the demo to settle; "not seen in play" is V's check, not a demo item.

Read against the original side by side 2026-12-27 (M8/06): shared region slot `0x8239d138` and update `0x8239d2b8` (all eight states) plus the own draw in raw code: same as ours.
