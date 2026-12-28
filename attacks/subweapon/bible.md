# Bible (subweapon row 5)

Kind: subweapon. Used by: [Jonathan](../../characters/jonathan.md). Equip mask `o20`: see the "Row names" section of the Jonathan doc for which characters can equip the row.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Subweapon | Ctor (vtable) | Sprite | Hit end |
|---|---|---|---|---|
| 5 | Bible | `0x8250e3b0` (`0x821ee1e0`) | uy00 frame 13 (L9 14) | pierces |

| Subweapon | o0a (L1) | o0c (L9) | o14 re-hit | o06 element bits | o08 |
|---|---|---|---|---|---|
| Bible | 8 | 48 | 40 f | 0x40 | 150 |

## Facts (verbatim)
- **Bible** (row 5): spawn + (forward 15, -20); speed s = 100, heading a = 0; each update **a += 7.226 rad/s** (2.3 pi), phase p
  (same rate) wraps at 3pi/2; while p > pi/2, **s += 300 px/s^2**; vx = s cos(a) forward, vy = s sin(a): **an outward spiral**
  around the throw point (radius s / 7.226). After **5 + int((b + 1) / 3) phases** (5 at L1, 8 at L9; about 0.65 s each) it fades
  over 0.5 s (hit off) and is removed. **No tile or enemy response** (passes walls, pierces). **Looping sound 0x17 `SE_SW_BIBLE`**
  from spawn until the end. Page trail (visual).

## Audit and Opus brief (Sonnet preparation, 2026-11-10)
Method: docs + FACTS.md + the Godot code read; vtable slots read from the exe image `_scratch/xe_cur.pe` (base 0x82000000, CONFIRMED addresses); roles of slots come from the facts above unless marked NOT READ; sounds and sprite arguments of every function of the class range scanned in `re/xe_decompiled.c` (`Function_82599310(id, ..)`, `Function_82483918/720`). No Ghidra session, no Godot change. Cross-cutting items C1..C6 and the shared briefs S1..S7 are in roadmap M2/22 "Subweapons".

### 1. Routines table
Class vtable `0x821ee1e0` (ctor `0x8250e3b0`).

| Slot | Exe address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8250e3b0` | shot base (category 1, id 5); spawn cast + (15,-20) | FAITHFUL | `BelmontBible.SPAWN` |
| +0x08 | `0x8250e680` | init: uy00 frame 13 (L9 14), speed 100 | FAITHFUL | `BelmontBible._start` |
| +0x14 | `0x8250e7e0` | pre-step: age > 20 s -> removed (phase count / fade are in the update), read 2026-11-10 | FAITHFUL (no Godot cap, harmless) | `phase_count`, `_update` |
| +0x60 | `0x8250e740` | **SE 0x17 `SE_SW_BIBLE`: looping, handle `+0x18c`, started here** | FAITHFUL start; **loop built (M-B1, `jonathan_subweapons_all_test`)** | `BelmontBible._start` plays once |
| +0x68 | `0x8250e818` | update: heading += 7.226 rad/s, phase wraps at 3pi/2, s += 300 px/s^2 while phase > pi/2; v = s (cos, sin) x facing | FAITHFUL | `BelmontBible._update` |
| +0x6c / +0x90 / +0x94 | stubs | no tile or enemy response (passes walls, pierces) | FAITHFUL | - |
| +0x1c | `0x824823a0` | object update: pos += v dt (no blocking), one tile probe point (pos + `+0x34/+0x38`) -> +0x6c, registers the hit region (player owner -> channel mask 3, so candles break) | FAITHFUL (shared, doc CONFIRMED) | `BelmontShot.step`, `BelmontShot.contact_type`; candles: `BelmontSubweapons._break_candles` |
| +0x30 | `0x82534be0` | shot-base collision event (kind 2 touch): region flag 0x10 -> +0x90, hittable object (flag 8, object flags & 7) -> +0x94, use-counter gain via +0x2c `0x82534b38` | FAITHFUL for enemies (doc CONFIRMED); the flag-0x10 and shot-target branches are not wired (mismatch C1, C2) | `CharacterSpells._physics_process` hit walk, `BelmontSubweapons._on_shot_hit` / `add_points` |
| +0x78 | `0x824844b8` | hit-box registration: the OPD frame box(es) of the current frame | FAITHFUL (shared) | `BelmontShot.set_frame` / `hit_rects` / `world_box` |
| +0x5c | `0x8249c260` | base routine (for the Wrecking Ball it is the hold-release setter, doc: sets `+0x16d`); role for the other classes not read | NOT READ | `BelmontWreckingBall.release` (Wrecking Ball only) |

### Godot implementation
Host: `BelmontSubweapons` (`godot/characters/belmont/attacks/belmont_subweapons.gd`: `_request` MP + slot, `_begin` / `_push` spawn by record row, `damage_of`, `flags_of`, `level_of`, `_configure` re-hit, `add_points`) on `CharacterSpells` (`godot/characters/common/character_spells.gd`: cast state, hit walk, target re-hit list); object base `BelmontShot` (`godot/characters/belmont/attacks/belmont_shot.gd`); object class **`BelmontBible`** (`godot/characters/belmont/attacks/belmont_bible.gd`). Tests: `godot/tests/characters/jonathan_subweapons_all_test.gd` (all twelve), `jonathan_subweapon_test.gd`. No render tool.

### Mismatches found (Godot against the documented exe values)
- **M-B1:** the sound handle `+0x18c` shows `SE_SW_BIBLE` loops until the Bible ends (V Xenia: plays while it spins; loop vs one-shot unknown to V). `SePlayer.play` is a one-shot, so the sound ends early. Needs a looping cue player stopped at removal (an `SePlayer` loop API). The loop-vs-one-shot question is answered by the handle: Opus to read how `+0x18c` is stopped (`0x8250e7e0` end).
- The page trail is not drawn (known gap). C2 applies; C1 does not (no solid response in the exe).

### Data closed 2026-11-10
- OPD p_uy00: frame 13 is 24 x 24, box (-6,-9) 12 x 16; frame 14 (level 9) box (-7,-12) 16 x 20.
- Hit flags `flags_of(1556)` = 0x800 | 0x20000 = 0x20800 (holy). Row L1 8 .. L9 48, re-hit 40 f.

### Rule 9 (does the attack break shots / breakables)
Doc evidence (SHOT_FLAGS.md, FACTS "Enemy shots"): a player attack box that touches an enemy shot whose region flags carry bit 8 is a contact and the shot reacts (base after-hit `0x82484918` tests region flag 8 against the attacker flags & 7; subweapon flags are `0x80000002 | elements` so they qualify). **Godot: wired** (shared fix 2, built 2026-11-16 / 17: `CharacterSpells.hit_bones` walks `stage.bones` with every subweapon box). **The object's own reaction is CONFIRMED** (2026-11-23 sweep; shot base contact event `0x82534be0`, [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3): a breakable shot's region carries flag 8 as an enemy body does, so this class's slot +0x94 runs exactly as on an enemy (see the +0x94 row: end or pierce). A candle reaches the same slot (shared doc 3 "Candle contact", fix BS-I-1).

### Opus RE briefs (one per open step)
- **Step 1.** Read `0x8250e7e0` (pre-step, what ends the sound handle) and `0x8250e740`. Expected: slot list incl. the stop of handle `+0x18c`.
- **Step 3.** Shared brief S1 (throw cast state, Jonathan 0x17/0x18/0x19: Enter `0x83131aa8` / `0x83131c08` / `0x83131c68` / `0x83131cd0`): movement during the cast (is vx kept or zeroed, can the player turn / walk), the crouch throw (Godot keeps the crouch pose; the exe state 0x18 Enter with kind 2..5 is read for the anim only), air throw length (anim 0xf0 OPD 18, 18 t) and which inputs cancel the pose (jump, back-dash, B again), push timing (Godot pushes at Enter, `_push` in `_begin`).
- **Step 5.** The spiral constants are doc-CONFIRMED; check the phase wrap and the fade start against `0x8250e818` once (the phase count 5 + int((b+1)/3) has no test).
- **Step 6.** Boxes closed from data. Shared brief S2/S3: (a) flags bit values and `o08` magnitude: `flags_of` writes 0x20000 for any non-zero `o08`, the sign / size (Axe -300, Boomerang -200, Wrecking Ball -400, Grenade -400, others +50..+200) is "kept for the hit record" (jonathan.md) and never used: read what the victim does with it (enemy knock / flinch on a player hit, `0x823c4c40` record +0x1c, resolver `0x8244c6f8`); (b) subweapon boxes vs breakable enemy shots (C2) and the shot-side reaction; (c) region flag 0x10 objects (C1): which stage objects register it.
- **Step 8.** Page trail (class, sprite, interval) from `0x8250e818`; loop of SE 0x17 (M-B1). Shared brief S4 (draw): the exe draw depth of a subweapon object (the weapon object is player depth + 0.1, `0x8246fc70`; shots not read), additive / palette effects, layer. Godot uses `DrawOrder.WEAPON` for all.
- **Step 9.** SE 0x17 as a loop (M-B1): needs the stop rule and a looping cue in `SePlayer` (Godot change).
- **Step 10.** Shared brief S7 (edge cases): hit / death / petrify mid-cast in the exe (Godot: `_cast_step` ends the cast on hurt / knock / dead, objects already thrown keep flying, a held Wrecking Ball is released), co-op / N players (per-character use counters are built, `shot.thrower` is the owner; friendly fire in Survival = SURVIVAL.md "player shots hit other players", not wired for subweapons), target loss.
- **Step 12.** Shared brief S6: no subweapon render exists; write `godot/tests/tools/subweapon_render.gd` (every object, both facings, spawn -> end, 5 s after, level 1 / 5 / 9) and add a test that the shots free themselves when the thrower is removed. Existing tests: `jonathan_subweapons_all_test`, `jonathan_subweapon_test`, `jonathan_knife_test`, `retro_subweapons_test`.

## Opus RE pass, shared part (2026-11-10)
From [shared/subweapon-shot.md](../shared/subweapon-shot.md) (read in dllJonathan and the exe listing): step 3 (throw state) and step 10 (edge cases) are closed for every Jonathan subweapon; the class-specific bodies of this doc's other open steps were not re-read in this pass (briefs above stay valid).
- Contact event `0x82534be0` with this class's vtable (read from the image): slot **+0x90** empty: guard / shield regions do nothing to it (it passes); slot **+0x94** none (pierces enemies and breakable shots). Flag 8 = enemy bodies **and** breakable enemy shots, so rule 9 for the object's own reaction is the same as for an enemy.
- Hit flags: o08 = +150 -> **no 0x20000** in the exe; Godot `flags_of` sets it (shared **G-F1**).
- Map edge: the tile read is solid outside the stage map (no room cull); if this class probes tiles it treats the map border as a wall, else only its own life / the 60 s cap end it.

## Opus RE pass (2026-11-10, class-specific part)
Read: activation `0x8250e740`, pre-step `0x8250e7e0` (listing), update `0x8250e818`, dtor body `0x8250e5b8` (decompile).
- **Activation +0x60**: sprite depth id x 0.001 + `0x8292c670` + `0x821dc4f8`; **render layer 5** (`0x82485f88(this, 5)`, in front of the players as for other layer-5 objects); starts **SE 0x17** and keeps its handle in `+0x18c`.
- **Pre-step +0x14**: age `+0x174` > **20 s** -> removed (a cap; the table's "phase count / fade" belongs to the update).
- **Update**: spiral as documented (turn 7.2257 rad/s on heading `+0x178` and phase `+0x17c`; phase > pi/2 -> speed += 300 dt; phase > 3pi/2 -> phase 0, count += 1; v = speed x (cos h x facing, sin h)). Two effects, made on the first update and fed every update:
  1. **Afterimage trail of the Bible sprite**: sprite draw object (class `0x821e1a5c`, ctor `0x822509c0`, depth `0x8292c670`, the Bible's own part) with frame **13 (14 at level 9)**, layer 5, afterimage component started with **`0x82233d28(life 0.3, scale0 1.0, interval 0.02)`** (EFFECTS.md "Afterimage trail"), position = the Bible every update; handle `+0x194`.
  2. A second effect object (`0x8250ecf8`, 0x60 bytes, facing and level-9 flag passed; updated by `0x8250eee8(heading, pos)`); handle `+0x190`. **Body not read** (likely the page effect; roadmap).
- **End**: after 5 + int((b + 1) / 3) phases: hit off, alpha 255 - 510 t; at t > 0.5 s: `+0x15` = 0, `vt+0x44(0)`, **SE handle `+0x18c` stopped (`0x82591ab8(h, 0)`)**, effect 2 gets its end byte `+0x41`, the afterimage stops spawning (`+0x54` / `+0x55` = 0). The object is removed only when the afterimage has no ghost left (`+0x60` == 0). The dtor does the same clean-up. So **SE 0x17 runs from the activation until the fade end** (M-B1 confirmed: stop rule read).

### Godot fix list (Bible)
1. [x] **M-B1** (built 2026-11-16): play SE 0x17 as a held / looping cue started in `_start` and stopped when `fade_t > 0.5` (and on any early removal). Needs a stoppable cue handle in `SePlayer`.
2. [x] **BI-A1 afterimage** (built 2026-11-16): an `AfterimageTrail` on the Bible sprite (frame 13 / 14) with `start(0.3, 1.0, 0.02)`, fed every frame; at the fade end stop spawning and free the Bible node only after the last ghost has expired.
3. [x] **BI-L1** (built 2026-11-16): draw the Bible (and its afterimages) on layer 5 (`DrawOrder.FRONT` - 1 as other layer-5 objects, in front of the players), not `DrawOrder.WEAPON`.
4. 20 s cap (cosmetic safety).
5. Effect 2 (`0x8250ecf8` / `0x8250eee8`) not built until read (roadmap).

## Opus RE pass 2 (2026-11-15)
Read: effect 2 ctor `0x8250ecf8` / dtor `0x8250ee50` (listing), its feed `0x8250eee8` (listing + VMX overlay), update `0x8250f1d8` and draw `0x8250f528` (decompile; vtable `0x821ee278`). CONFIRMED unless tagged.
- **Effect 2 = flying pages**: a particle list drawn as textured quads with the separate texture **`data/opd/skill/uy/uy00_bp.dds`** (loaded by `0x82486648` with palette `dchd_default`); the effect waits until the texture is loaded. Facing flag `+0x42` and level-9 flag `+0x43` from the Bible.
- **Feed** (`0x8250eee8(heading h, Bible position P)`, every Bible update until the end flag `+0x41`): one page per call: speed s = **frand(40, 80)**; v = s x (f cos(h + pi/2), sin(h + pi/2)) (f = -1 facing left, else 1: perpendicular to the Bible's heading); start = P - v x frand(0.1, 0.3) (separate randoms for x and y); life = **frand(0.5, 1.0)** s; appended to the list (a capacity check on the list count; overflow pages are dropped).
- **Update** (`0x8250f1d8`): each live page: life -= dt; while > 0: **pos -= v dt** (it drifts on the side opposite to v, i.e. back across the spiral), angle a -= W dt with **W = pi rad/s** (`0x82900828` = 3.14159 in the image; its only reference is this update and no static init writes it: a constant, read 2026-11-17); at 0 it is marked dead. The start angle a = the Bible heading h passed to the feed (listing `0x8250ef08` / `0x8250f1c8`, page `+0x18`). After the Bible's end flag, the effect ends (state 3) when every page is dead.
- **Draw** (`0x8250f528`, read again 2026-11-17 with the VMX listing): one textured quad per live page (texture `uy00_bp`, 14 x 17), **corners (+-3.5, +-4.5) px** (`0x821ca2ac` / `0x821dfe10`, `0x821da284` / `0x821dfe14`), **x 2 when the level-9 flag `+0x43` is set** (so 7 x 9 px, 14 x 18 at level 9: the 14 x 17 texture is drawn at half size below level 9), turned by the 3D matrix `0x8228e288(f1 = a, f2 = 0.5 a, f3 = a)` = XNA a rotation by **pitch a, yaw 0.5 a, roll a** (corrected 2026-12-28; the yaw / pitch order written here before was wrong) (**changed 2026-11-22**, see "Page matrix axis order": the 2026-11-17 text read the arguments as rotations about x, y and z, which put the 0.5 a on the yaw), projected flat (a tumbling page), placed at the page position; colour 0xFFFFFF00 + alpha **255 x life**. The globals `0x8291cfb8` / `0x8291cfac` are the **screen width / height** (integers): -0.5 W / zoom and +0.5 H / zoom move the page position into a view-centred, y-up frame; they are not the page size (the 2026-11-15 text was wrong).
- **Rule 9 / step 6**: flags 0x80000002 | 0x800 (element 6), o08 +150 -> no 0x20000 (G-F1 built); |150| -> shot `+0x18` (enemy use = roadmap C4); **no +0x6c / +0x90 / +0x94**: passes walls and guard regions and **pierces enemies and breakable shots** (breaks bit-8 shots, flies on). Godot: shared fix 2 `stage.bones` walk.

### Godot fix list (Bible, pass 2; adds to the 2026-11-10 list)
6. [x] **BI-P1 pages** (built 2026-11-16: `BiblePages`, texture `godot/assets/fx/common/uy00_bp.png` from `rebuild_assets.mjs`, `bible_pages_test`; W and the quad size were read 2026-11-17: W = pi rad/s, quad (+-3.5, +-4.5) x 2 at level 9, BI-P2): extract `data/opd/skill/uy/uy00_bp.dds` in `tools/rebuild_assets.mjs` (with the `dchd_default` palette if it is indexed); a `BiblePages` node fed every Bible frame with (heading, position): one page per frame with the values above (speed frand(40, 80), perpendicular velocity, start back-offset frand(0.1, 0.3), life frand(0.5, 1.0)); pages move by -v, rotate (W: use 2 pi rad/s until read, roadmap), alpha 255 x life, quad = the texture size; the node frees itself when the Bible has ended and every page is dead.
6b. [x] (built 2026-11-17) **BI-P2** (2026-11-17, `godot/characters/belmont/attacks/bible_pages.gd`): `SPIN` = PI (not TAU); each page starts at angle a = the Bible heading h; draw each page as a Polygon2D / quad with the uy00_bp texture whose corners are (+-3.5, +-4.5) x (2 at level 9) rotated by Basis.from_euler(Vector3(a, 0.5 a, a)) (x, y, z; then use (x, -y) of each rotated corner for the screen: the exe works y-up) instead of the texture-size sprite; keep alpha 255 x life. Test: corner extent 7 x 9 / 14 x 18, spin pi rad/s.
7. Shared fix 2 remainder (`stage.bones` walk).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried (briefs above).

- [x] 1. Routines table: every slot read (activation, pre-step, update, dtor 2026-11-10; effect 2 ctor / feed / update / draw 2026-11-15; +0x5c = shared release setter, unused).
- [x] 2. Costs and gates: shared, CONFIRMED + built + tested.
- [x] 3. Cast state: shared throw state ([shared/subweapon-shot.md](../shared/subweapon-shot.md) 1); Godot matches (G-S1 air fallback only).
- [x] 4. Spawn: (15, -20), speed 100 at heading 0, frame by level; built.
- [x] 5. Object state machine: spiral, phases, fade and end order read from `0x8250e818`; Godot matches (20 s cap optional).
- [x] 6. Boxes: read 2026-11-15 (passes walls and guards, pierces, breaks bit-8 shots, flags); Godot built 2026-11-17 (all open IDs checked against the code): shared fix 2 `stage.bones` walk; enemy use of `+0x18` = roadmap C4.
- [x] 7. Damage: shared formula, row 5; built and tested.
- [x] 8. Effects and draw: afterimage trail, layer 5 and the page effect built (BI-A1, BI-L1, BI-P1, 2026-11-16). Page spin W = pi rad/s, start angle = heading, quad 7 x 9 (x 2 at level 9): read 2026-11-17, Godot BI-P2. **Re-opened 2026-11-22**: AT-P2-3, withdrawn 2026-12-28 (pitch a, yaw a / 2, roll a).
- [x] 9. Sounds: SE 0x17 from activation to the fade end (handle stopped by `0x82591ab8`); Godot built 2026-11-17 (all open IDs checked against the code): M-B1 (stoppable looping cue).
- [x] 10. Edge cases: push at Enter, shots outlive the cast, the Bible waits for its last afterimage before removal (shared doc 5); Godot matches except the wait (BI-A1).
- [x] 11. Docs: FACTS Bible line updated 2026-11-15; W and the quad size read 2026-11-17 (BI-P2).
- [x] 12. Render + test: `godot/tests/tools/subweapon_render.gd` (both facings, levels 1 / 5 / 9, spawn -> end -> 5 s after: 0 leftovers in all 102 runs, images looked at 2026-11-17) and `subweapon_free_test` (thrower removed mid-flight, L1 / L9, both facings: everything frees itself).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    1. None open: no INFERRED / INFERRED / GAP / by-eye tag in this doc; vtable `0x821ee1e0` / ctor `0x8250e3b0` read from the exe. Shipped as documented (orbit, pierce).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN**: agrees. PS3 `CShot_Bible` vtable = the shared game-object shot layout (`Initialize`, `PreUpdate`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallbackRoot` / `OnHitCallbackCommon` / `OnHitCallback`, `OnHitObject`-style hit hooks, `Destroy` / `Finish`, `GetRecoverHP`) = the Xenon vtable slots already tabulated in the routines table (init / pre-step / update / draw / hit events). Paper effect twin `CEffect_BiblePaper` exists (visual child); our doc's paper / sprite handling matches an effect object separate from the shot. Values Xenon-CONFIRMED; no mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names: `CShot_Bible`, `CEffect_BiblePaper`. No value source beyond Xenon.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing open to settle; no INFERRED item.

## Page matrix axis order (corrected 2026-12-28)
**The order below is wrong; the first version was right.** `0x8228e288(a, a / 2, a)` turns by a about x (pitch), a / 2 about y (yaw), a about z (roll): its own code was run in an emulator (EFFECTS.md "Three-angle rotation"). For a = 1 the corner (-3.5, +4.5) lands at (-5.1899, +0.2776) on screen. Built: `Vector3(angle, 0.5 * angle, angle)`, `bible_pages_test`. AT-P2-3 is withdrawn; old text:

Read: page draw `0x8250f528` listing at `0x8250f7d8..0x8250f7ec`, `0x8228e288` listing, constant `0x82103838`. The last open part of the M2/22 "page spin / size globals" item (spin W = pi and the quad size were already read 2026-11-17).
- The call: `lfs f1, 0x18(r30)` (page angle a), `fmr f3, f1`, `fmuls f2, f1, f26` with f26 = `lfs 0x774(r23)`, r23 = `0x82100000 + 12484` -> `0x82103838` = **0.5**. So f1 = a, f2 = 0.5 a, f3 = a.
- `0x8228e288` stores f1 / f2 / f3 to the vector lanes 0 / 1 / 2 and calls `0x8228e158` = XNA `CreateFromYawPitchRoll` with lane 0 = yaw, 1 = pitch, 2 = roll (term-by-term check in [weapon-art-18-masamune.md](../art/weapon-art-18-masamune.md) "Values"). So the page quad is turned by **yaw a (about the vertical axis), pitch 0.5 a (about the horizontal axis), roll a (in the screen plane)**, then projected flat (y up, FACTS "Sprite angle handedness").
- **Built 2026-11-22 (AT-P2-3, `bible_pages_test`)**; was: Godot (`bible_pages.gd` `corners`): `Basis.from_euler(Vector3(angle, 0.5 * angle, angle))` = (Godot YXZ order) pitch a, yaw 0.5 a, roll a: **yaw and pitch swapped**. Godot's default YXZ basis `Ry(y) Rx(x) Rz(z)` equals the XNA quaternion `qYaw qPitch qRoll`, so the fix is `Vector3(0.5 * angle, angle, angle)` (x = pitch, y = yaw, z = roll). Check value: page angle a = 1.0, below level 9, unrotated corner (-3.5, +4.5) (y up) -> (-3.2749, -0.4509, 4.6445) -> screen corner **(-3.2749, +0.4509)** (the current code gives (-5.1899, +0.2776)). Fix AT-P2-3.
