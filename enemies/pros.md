# Persephone (`pros`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile of Think `0x82343830` (keeps its `switch`; body runs to `0x82345750`) and helpers, float constants read from the PE image, box function `0x82346420` from the `ppcd.py` listing; 2026-10-29. Tags as in ENEMY_AI.md. Godot (built 2026-10-29): `godot/enemies/persephone/enemy_persephone.gd`, suction lists `godot/stage/suction_points.gd`, test `tests/enemies/persephone_test.gd`.

It has the same pieces (vacuum, cleaner, being sucked in) but different triggers and values: not used.

## Class
- Factory `0x82342e08` (0x128b8), ctor `0x82342b28`, vtable `0x821e4be0`. Own slots: +0x08 load `0x82342e78`, +0x10 driver `0x82343490`, +0x24 draw `0x82345750`, +0x4c param `0x82342e58`, +0x68 Init `0x82343068`, +0x6c `0x823435e8`, +0x70 Think `0x82343830`, +0x80 net message `0x82347138`, +0x84 damaged `0x82346138`, +0x88 OnDeath `0x82346150`, +0x9c hitboxes `0x82345818`. Class code `0x82342b28..0x82347450` (18.7 KB). CONFIRMED.
- Fields: state `+0x127dc`, speed `+0x127f0`, dir `+0x127e8` (x, from the facing), timer `+0x12800`, attack kind `+0x12804`, **cloaked `+0x12809` (ctor sets 1, but the set.dat param vt+0x4c `0x82342e58` overwrites it with (param & 0xf) != 0: param 1 = spawns with her vacuum cleaner (all 00_01 ones), param 0 = on foot (three of the 00_05 ones))**, **woke `+0x12818`** (damaged `0x82346138` sets it; state 1 then skips the room and box tests), gravity g `+0xe8` = 0.5 (load `0x82342e78`: base 1.0 x `0x82103838`), hold `+0x1280a`, sucked `+0x12810`, sucked time `+0x12814` (solo 1.0 s), cleaner dropped `+0x127e3` + its world position `+0x127f4`, dust shown `+0x127e4`, cleaner SE handle `+0x12824`, afterimage object `+0x1281c`. Co-op branches (`0x8243f6d0` online, `0x82441b00` / `0x82441f48`, net messages via vt+0x80) are not built (solo only).
- EnemyParam row 16 (HP 18). Parts `+0x108`: [0] body, [1] attack effect (anim 7), [2] effect 2 (anim 19), [3] the cleaner (anim 14 "soujiki die", drawn at `+0x127f4`, not turned with her), [4] dust (anim 20 "mokumoku"). Init `0x82343068` hides parts 1..4, dir = facing.

## OPD anims (`pros/object.json`, ticks)
0 wait, 1 wellcome, 2 to walk, 3 walk, 4 ojigi (bow), 5 wark2, 6 attack (66; box 1 on frames 24..28 = ticks 32..54+), 7 attack effect, 8 hirumi, 9 iya-n, 10 die, 11 s wait, 12 s walk, 13 s sukomi (vacuuming), 14 soujiki die (cleaner), 15 attack2 tame, 16 attack2 start, 17 attack2 hit, 18 attack2 modori, 19 effect2, 20 mokumoku. Anim call `0x8225cec0(start, part, anim, loop, ?, ?)`: arg 4 = loop (die 0, dust 1, cleaner 0). "Anim end" = body `+0x4a` clear (end of a one-shot anim, or the wrap of a looping one).

## Helpers (CONFIRMED)
- **Box `0x82346420(left, right, up, down)`**: target in [x - left, x + right] x [y - up, y + down]; every call passes down = 0. Used: (300, 300, 100) see, (120, 120, 150) bow, (180, 180, 150) near, (60, 60, 150) attack, (80, 80, 150) cloaked close.
- **Face `0x82346618`**: turns toward the target (or when `+0x12808` forces it), flips parts 0..4 except the cleaner and the afterimage object, tests `my x < target x`: yes -> side 2 (right), dir +1, offset `0x821c123c` = **-10**; no (equal x too) -> side 0 (left), dir -1, offset `0x82103b00` = **+10**; on a turn the **dust part 4** gets the local offset (offset, 0) (`0x82281500` -> `0x82240070`, part index 4 read from the listing); returns whether it turned. CONFIRMED 2026-10-30 (lanes of the new decompile + `ppcd.py`). A turn re-sets vel.x = dir x speed in the states that check it.
- **Attack pick `0x82346870(|dx|)`**: f = clamp(|dx| / 60, 0.5, 1.5); v = rand(0, 100) x f; v <= 35 -> **k 0** swing; v <= 70 -> **k 2** short charge; else rand(0, 100) <= 50 and hold clear -> **k 1** quick swing, else **k 3** long charge.

## States (`+0x127dc`)
- Think head: when not removed, not already 17, and sucked is set: if cloaked drop the cleaner (part 3 anim 14 at her position); vel.x 0, anim 9 "iya-n", `VX_PROS_SKIRT`, timer 0, -> **17**.
- **0**: anim 11 (cloaked) / 0, -> 1. **1 wait**: needs a target in the spawn room (`+0xe4` vs `0x823c3150` at the target) and in box (300, 300, 100); face; cloaked: speed 60, anim 12 "s walk", dust part anim 20, -> **9**; else anim 1 + `VX_PROS_WELCOME`, -> 4. **2 re-acquire**: same without the room test.
- **4** at the end: face, anim 2, -> 5. **5** at the end: face, speed **50** (`0x821c4524`), anim 3, -> 6.
- **6 walk** (each loop end): lost target -> 2; face; in box (120, 120, 150): vel.x 0, anim 4 bow + `VX_PROS_LETSGO`, -> 7. **7** at the end: face, speed 30, -> 8.
- **8 approach**: anim 5 "wark2" (started if not playing); vel.x 0 until tick 36, then dir x **30** (`0x821bfa84`). At each loop end (every frame while hold is set): lost -> 2; face; outside (180, 180, 150): speed 50, anim 3, -> 6; inside (60, 60, 150): vel.x 0, k = pick(|dx|): k 0 anim 6 (loop) -> 10; k 1 `VX_PROS_ATK`, speed 120, **vel = 120 x (dir sin(2.87979), -sin(1.30900)) = (31.06 dir, -115.91) px/s: a hop** (listing `0x823445b4..0x823446a8`; `0x822d2870` is an inline sin; 165 / 75 deg from `0x821dfe88` / `0x821dfe8c`), timer 0, anim 6 one-shot at **1.5x** (vt+0xec(1.5)) -> 10 (state 10 waits for the anim end on the floor, so the base fall brings her down); k 2 speed **40** (`0x821d8f34`), k 3 speed **200** (`0x821d7aa4`) and anim speed 0.5; both anim 15 -> 11.
- **9 cloaked walk** (each anim 12 loop end): lost -> anim 11, 2; face; in box (80, 80, 150): dust off; rand(0, 100) > **15** (`0x821c4528`): vel.x 0, timer 0, anim 13 "s sukomi", **SE 0x49 `SE_EN_PUROS_CLEANER` held as a loop**, -> **15**; else drop the cleaner, speed 30, -> 8.
- **10 swing / 14 return**: state 10 after anim 6 tick 54: `VX_PROS_ATK` + **SE 0x4a `SE_EN_PUROS_KICK`**, anim speed 1.0, part 1 anim 7 (once). At the anim end, on the floor (`0x82240348`): lost -> 2; k 1: **0.2 s still** first (`0x82103d38`); then face; k 1 or rand(0, 100) > 40: hold off, speed 30; else vel.x 0, hold on; -> 8.
- **11 charge wind-up** at the end of anim 15: afterimage object on (`0x82233d28(0.3, 1, 0.05)`), anim speed 1.0, **vel.x = dir x speed** (40 / 200), anim 16, `VX_PROS_ATK`, -> 12. **12** at the end: vel.x 0, afterimage off, part 2 placed at the centre of frame 70 box 1 (`vt+0xe4(70, 1)`, x 0.5 = (-36, -33)), part 2 anim 19, anim 17, -> 13. **13** at the end: anim 18, -> 14.
- **15 vacuum**: timer += dt; at an anim end with timer >= **2.5 s** (`0x821d4ac4`): lost -> SE off, 2; face; rand(0, 100) <= 50: drop the cleaner, speed 30, SE off, -> 8; else speed 60, anim 12, dust on, SE off, -> 9. Hitboxes `0x82345818` register a **suction point at (x + 48.5 dir, y - 22)** each frame (`0x823c3668`, `0x821f92d0` / `0x821f92e0` / `0x821f92f0`).
- **17 sucked**: parts 1, 2, 4 off; solo: after 1.0 s vel.x 0, sucked off, face, -> 8.
- **OnDeath `0x82346150`**: cleaner SE off, `VX_PROS_OUT` + **SE 0x4b `SE_EN_PUROS_OUT`**, vel 0, afterimage off, object `+0x12820` removed, anim 10 one-shot, cloaked and not dropped: drop the cleaner; parts 1, 2, 4 off; starts the piece effect (`+0xf3a4`); -> **18**. **18** at the anim end: alpha 255, -> **19**: alpha -= 255 / s (`0x821ddf30`), at 0 -> 20 (gone).

## Suction (read 2026-10-29)
- The stage keeps two point lists (`0x823c5680` adds {owner, x, y, 16 = `0x821bdd38`}): enemy owners -> `+0x1c`, player owners (owner flags bit 1 / 3) -> `+0x2c`; `0x823c5780(p, mask)` tests list `+0x1c` with mask 0x40000000, `+0x2c` with 0x80000000.
- Persephone's vacuum adds to the enemy list. **Player side (read 2026-11-15, Opus)**: host `0x8244b018` every frame: unless `0x82451df8` (untouchable `0x82451e70`, or any running entry in the victim re-hit list `+0xb34`), the target point (`0x82448730`) lies in an enemy suction point (`0x823c3718`, mask 0x40000000), DLL vt+0x248 = 1 (**Charlotte, Yoko, Maria, Shanoa**), `0x82455910` finds room to stand (tile column from the rect top `+0x984` up to the standing rect top of vt+0x290(.., 1), 16 px steps: a solid non-slope tile fails, a slope or empty tile needs the ceiling probe `0x823c29c8` to be 0) and the motion mode vt+0x28c (`obj+0x134`) is 0 or 1 (ground, crouch / slide): DLL vt+0x214(0xd) (hit type `+0x2b4` = 0xd; the running state's hurt check `0x831caa40` maps 0xd to state 0x1d) and `0x8244d438` (zeroes `+0x70..+0x84` of the two hand weapon objects, table `0x821ca4f0`; field meaning not traced, Godot cancels the swing / cast). Enter `0x831c85b0`: hurt voice `0x831c8018` (type 0xd -> variant vt+0x478: Charlotte 0x48 `VX_CHA_ETC3`, Yoko 0x4a `VX_YOK_ETC5`, Maria 0x46 `VX_MAR_ETC1`, Shanoa 0 = none; cue tables read), motion mode 0, anim 0xfd, speeds and accelerations 0. Update `0x831c8680`: HP 0 -> death (0xf); player-controlled (`+0x22c` = 1): hit type 0 -> idle; 0xd -> cleared (stay); another type -> the hurt dispatch. **The release**: nobody clears it from outside: the Update clears the host's 0xd and the host sends it again every frame while the point is covered, so the player leaves one update after the vacuum stops covering her. **No pull and no damage** of its own (velocities 0; Persephone's box 1 has no contact bit during the vacuum anim 13). Shanoa's Update also tries Magnes. The player-owned suction points that suck Persephone (state 17) come from **Soma's Persephone soul** (Magic Vacuum, dispatcher `0x82488ae8` case 0x29, class vtable `0x821ef458`, ctor `0x8252c978`, update `0x8252cc90` with looped SE 0x49, hit `0x8252d0d8`): a soul task (attacks/soul/persephone.md), not part of her checklist.
- vt+0x6c `0x823435e8` (solo) sets sucked when **(x, y - 32)** (`0x821f8ec0`) lies in a player-owned point: those come from the player shot `0x8252d0d8` (plays SE 0x49 too; which character / item it is was not traced).
- Godot: `SuctionPoints` (per-frame lists; the circle shape of `0x823c5920` is INFERRED).

## Hitboxes `0x82345818`
The first visible part with boxes (the loop over parts 0..4 ends after it; parts 1..4 have none): box 0 registered with ATK and flags **0x40000009 always** (body and contact, also in 2-box frames), box 1 (frame has 2+ boxes, not anim 13) with 0x40000001: the swing's hand box (frames 24..28) and the charge's nozzle box (67..70). Godot `contact_boxes` = box 0 and box 1 (box 1 dropped in anim 13); hurt box = box 0.

## INFERRED / gaps (Godot)
- Facing `0x82346618` is built as read (sign, tie to the left, dust offset -+10). The force flag `+0x12808` (re-flip without a change) is not built: who sets it is not traced.
- **Afterimage** `+0x1281c` (built 2026-10-31, `AfterimageTrail`): the load makes a 124-byte sprite effect `0x82250a78` from her own set with type **0x10 = anim 16**; state 11 sets its position and starts it with `0x82233d28(0.3, 1.0, 0.05)` (life, scale0, interval); state 12 follows her, then hides it (`+0x54` = 0); OnDeath hides it. Trail rule (`0x82233de8`, CONFIRMED): ghosts at clock - k x 0.05 s within 0.3 s, interpolated along the recorded path, colour = 0xffffff80 x age fraction f (rgb and alpha), scale 1. INFERRED: the trail's mirror (her facing at each sample; the face helper skips the object, so the exe may keep the start facing).
- **Death pieces** (built 2026-10-31, `FxPieces`): the base piece emitter `+0xf3a4` (update `0x82346980`, draw `0x82346c20`, spawn `0x82346d28`) set up by the load `0x82342e78`: 2.5 s, every 0.2 s (timer starts at 0.21: first spawn at once), rand(1, 4) = 1..3 pieces of frames **42..45** (table `0x821d90e4`, part sprites +0xf8) at body + (rand(-12, 13), rand(-5, 1)), direction (0, -1) with speed 0 + 100 px/s^2, spin rand(-180, 181) deg/s, alpha 255 to 0.5 s then linear to 0 at 1.0 s. Godot runs it as a stage node that frees itself.
- The player side of the suction (DLL state 0x1d) is built (2026-11-15, `Player._vacuum_step`). Soma's Persephone soul (the player suction point that sucks her) is not built yet (attacks/soul/persephone.md), so nothing sucks her in Godot.
- `+0x1280b` and the co-op paths (net messages 1..5) not built.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn (2026-11-02): set.dat param `0x82342e58`: cloaked `+0x12809` = (param & 0xf) != 0 (ctor default 1; stage 00_01 pros all param 1, 00_05 has param 0 = on foot); load `0x82342e78` (effect parts anims 7 / 19 / 14 / 20, piece sprites, **+0xe8 gravity g = 1.0 x 0.5 = 0.5**, piece emitter); Init `0x82343068` (facing = flip, parts 1..4 hidden, afterimage object); floor drop = base first-frame drop (chapter2_spawn_drop_test); EnemyParam row 16; sound group none beyond step 9
- [x] 3. State machine: every state in "States" above, read from the decompile; new 2026-11-02: damaged latch `+0x12818` (state 1 wakes without the room / box test), g 0.5 on the base fall (also the k 1 hop)
- [x] 4. Draw `0x82345750`: piece emitter drawn first, then parts 0..4 in index order, part 3 at `+0x127f4` when dropped; facing flip as in "Face"; per-part depth read 2026-11-09: Init sets depth = `0x82920ebc` + id x 0.001 for every part and `0x82920f58` + id x 0.001 for the cleaner; static initializers `0x827e1218` / `0x827e1788` make them 10000 (5000 + 5000) and 10000.002, so equal parts keep the list order (body, 1, 2, 4) and the cleaner draws on top (larger depth = later); Godot `_sort_parts`, test
- [x] 5. Boxes (2026-11-02, `0x82345818` listing `0x82345bd4..0x82345f24`): loop over parts 0..4, **the first part with boxes registers and ends the loop** (effect parts 1..4 have no boxes in their frames: only the body registers); box 0 = flags **0x40000009 always** (body + contact, also in 2-box frames, unlike the generic rule), box 1 = 0x40000001 only when the frame has 2+ boxes and the anim is not 13; power ATK, knockback `+0x208`; then state 15 adds the suction point. Godot `contact_boxes`
- [x] 6. Shots and child objects: none with a body. Parts 1 (anim 7), 2 (anim 19), 3 (cleaner, anim 14), 4 (dust, anim 20) are drawn sprites without boxes (frames 30..32, 58..60, 77..87 have none): **not breakable**, nothing to hit. The suction point is a player-side lookup, not an object. `+0x12820` is only read by OnDeath, never written in the class
- [x] 7. Effects: death piece emitter (FxPieces), afterimage trail (AfterimageTrail), dust and cleaner parts; the piece node frees itself (persephone_fx_test)
- [x] 8. Hit and death: damaged `0x82346138` (latch `+0x12818`), OnDeath `0x82346150` (state 18 -> 19 fade 255 / s -> 20), no custom hit SE; **the vacuum's player side read and built 2026-11-15 (Opus)** (section Suction): Godot `Player._vacuum_step` / `_vacuum_catch` / `_enter_vacuum`, test `vacuum_catch_test`
- [x] 9. Sounds (grep of the class range 2026-11-02): cues SKIRT (Think head), WELCOME, LETSGO, ATK (k 1, swing, state 11), OUT; SE 0x49 (state 15 loop), 0x4a (swing), 0x4b (death); no other SE call
- [x] 10. Docs: values tagged here and in FACTS.md; INFERRED items (draw depth, afterimage mirror, suction circle) have lines in M4/ENEMY_ROUTINES.md "Persephone"
- [x] 11. Render `godot/tests/tools/pros_render.gd` (dash trail, death + 0.3 / 1.2 / 2.4 / 5 s; `-- <prefix> sheet`: every anim 0..20 at its middle frame, both facings) looked at 2026-11-02; effects free themselves (`persephone_fx_test`)
- [x] 12. Tests pass (`persephone_test`, `persephone_fx_test`, chapter2_spawn_drop, enemy_flip, enemy_first_frame_place, all_enemy_sprites)
- [x] 13. Terrain and base hooks (backfill 2026-12-04): BT-2, built 2026-12-04: Init `0x82343068` (`0x82243b08(0)`), g 0.5, on `exe_terrain`; `enemy_bt2_terrain_test`
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
## Routines (checklist, checked 2026-11-02)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe pros --doc <this doc> --godot godot/enemies/<dir>` (2026-10-31, citations taken before this section was added); Every row now has a status (set each to FAITHFUL (read + replicated + tested) / INFERRED (built, name the guessed part) / NOT BUILT (why), add the Godot function, and record what was tried in ENEMY_ROUTINES.md; done example: [dula00.md](dula00.md) "Routines". "- / -" = cited by neither this doc nor the Godot code: read those first. Shots / effects whose constructor is reached indirectly are missing from the child list: compare with the doc's shot / effect list and run the tool on their vtables.

Class: class `pros`, factory 0x82342e08, ctor 0x82342b28, vtable 0x821e4be0 (44 slots; base 0x821e1500 = enemy base).

Vtable slots that differ from the base:

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82342d28 | 0xe0 | doc(range) / - | FAITHFUL (dtor frees the cleaner SE handle and the afterimage object; Godot _exit_tree, trail child) |
| +0x8 | Load (sprites, sound groups) | 0x82342e78 | 0x1f0 | doc / enemy_persephone enemy_persephone._on_death | FAITHFUL (effect parts 7 / 0x13 / 0xe / 0x14, piece sprites, g = 1.0 x 0.5, piece emitter settings; Godot `G`, `_spawn_pieces`, `_part`) |
| +0x10 | Driver (first frame: stats + Init; boxes) | 0x82343490 | 0x158 | doc / - | FAITHFUL (base driver, cleaner SE off when removed, target = player +0x2c in solo; Godot `_exit_tree`, `has_target`) |
| +0x24 | Draw | 0x82345750 | 0xc8 | doc / - | FAITHFUL (parts 0..4 drawn in index order after the piece emitter, cleaner part 3 at +0x127f4; Godot `_place_part`, FxPieces). Per-part depth INFERRED (see Init) |
| +0x4c | Set.dat param | 0x82342e58 | ~0x20 | doc / - | FAITHFUL (cloaked = (param & 0xf) != 0; Godot `param`, `_init_state`; level 2 all param 1, 00_05 has param 0) |
| +0x68 | Init | 0x82343068 | 0x428 | doc / - | FAITHFUL (facing = set.dat flip, parts 1..4 hidden, afterimage object; Godot `_init_state`). Depth per part (globals 0x82920ebc / 0x82920f58, runtime values, not in the image) not read: parts draw in front of the body |
| +0x6c | Aux update (shots, parts) | 0x823435e8 | 0x248 | doc / enemy_persephone enemy_persephone._think | FAITHFUL (solo: sucked when (x, y - 32) lies in a player suction point; Godot `_think`; co-op branch not built) |
| +0x70 | Think | 0x82343830 | 0x1f1c | doc / enemy_persephone | FAITHFUL (every state read, `_states`; the player side of the vacuum, state 0x1d, built 2026-11-15 in `Player`) |
| +0x80 | Net sync | 0x82347138 | 0x294 | doc / - | NOT BUILT (co-op net sync) |
| +0x84 | Damaged but alive | 0x82346138 | ~0x14 | doc / - | FAITHFUL (+0x12818 = 1: state 1 skips room and box tests; Godot `_on_hit_alive`, `woke`) |
| +0x88 | OnDeath | 0x82346150 | 0x2cc | doc / enemy_persephone enemy_persephone._on_death | FAITHFUL (Godot `_on_death`) |
| +0x9c | Register boxes | 0x82345818 | 0x91c | doc / enemy_persephone._think | FAITHFUL (first part with boxes: box 0 flags 0x40000009 always, box 1 0x40000001 unless anim 13, then the state 15 suction point; Godot `contact_boxes`, `SuctionPoints.add`) |

Class-private functions reached from the slots (20; each to check):

| function | size | first reached from slot | calls private | cited (doc / godot) | status |
|---|---|---|---|---|---|
| 0x82342d28 | 0xe0 | +0x0 |  | doc(range) / - | FAITHFUL (dtor frees the cleaner SE handle and the afterimage object; Godot _exit_tree, trail child) |
| 0x82342e58 | ~0x20 | +0x4c |  | doc / - | FAITHFUL (cloaked = (param & 0xf) != 0; Godot `param`, `_init_state`; level 2 all param 1, 00_05 has param 0) |
| 0x82342e78 | 0x1f0 | +0x8 |  | doc / enemy_persephone enemy_persephone._on_death | FAITHFUL (effect parts 7 / 0x13 / 0xe / 0x14, piece sprites, g = 1.0 x 0.5, piece emitter settings; Godot `G`, `_spawn_pieces`, `_part`) |
| 0x82343068 | 0x428 | +0x68 |  | doc / - | FAITHFUL (facing = set.dat flip, parts 1..4 hidden, afterimage object; Godot `_init_state`). Depth per part (globals 0x82920ebc / 0x82920f58, runtime values, not in the image) not read: parts draw in front of the body |
| 0x82343490 | 0x158 | +0x10 |  | doc / - | FAITHFUL (base driver, cleaner SE off when removed, target = player +0x2c in solo; Godot `_exit_tree`, `has_target`) |
| 0x823435e8 | 0x248 | +0x6c | 0x82346fc8 | doc / enemy_persephone enemy_persephone._think | FAITHFUL (solo: sucked when (x, y - 32) lies in a player suction point; Godot `_think`; co-op branch not built) |
| 0x82343830 | 0x1f1c | +0x70 | 0x82346420 0x82346618 0x82346870 0x823473d0 0x82346980 | doc / enemy_persephone | FAITHFUL (every state read, `_states`; the player side of the vacuum, state 0x1d, built 2026-11-15 in `Player`) |
| 0x82345750 | 0xc8 | +0x24 | 0x82346c20 | doc / - | FAITHFUL (parts 0..4 drawn in index order after the piece emitter, cleaner part 3 at +0x127f4; Godot `_place_part`, FxPieces). Per-part depth INFERRED (see Init) |
| 0x82345818 | 0x91c | +0x9c |  | doc / enemy_persephone._think | FAITHFUL (first part with boxes: box 0 flags 0x40000009 always, box 1 0x40000001 unless anim 13, then the state 15 suction point; Godot `contact_boxes`, `SuctionPoints.add`) |
| 0x82346138 | ~0x14 | +0x84 |  | doc / - | FAITHFUL (+0x12818 = 1: state 1 skips room and box tests; Godot `_on_hit_alive`, `woke`) |
| 0x82346150 | 0x2cc | +0x88 |  | doc / enemy_persephone enemy_persephone._on_death | FAITHFUL (Godot `_on_death`) |
| 0x82346420 | 0x1f8 | +0x70 |  | doc / enemy_persephone enemy_persephone.in_box | FAITHFUL (Godot `in_box`) |
| 0x82346618 | 0x254 | +0x70 |  | doc / enemy_persephone.face_player enemy_persephone._place_part | FAITHFUL (Godot `face_player`; force flag +0x12808 never set by traced code) |
| 0x82346870 | 0x110 | +0x70 |  | doc / enemy_persephone enemy_persephone.pick_attack | FAITHFUL (Godot `pick_attack`, `persephone_test`) |
| 0x82346980 | 0x2a0 | +0x70 | 0x82346d28 | doc / enemy_persephone._states | FAITHFUL (piece emitter update, FxPieces) |
| 0x82346c20 | 0x104 | +0x24 |  | doc(range) / - | FAITHFUL (piece emitter draw, FxPieces) |
| 0x82346d28 | 0x29c | +0x70 |  | doc / enemy_persephone._states | FAITHFUL (piece spawn, FxPieces) |
| 0x82346fc8 | 0x16c | +0x6c |  | doc(range) / - | NOT BUILT (co-op net message drain, solo only) |
| 0x82347138 | 0x294 | +0x80 |  | doc / - | NOT BUILT (co-op net sync) |
| 0x823473d0 | 0x80 | +0x70 |  | doc(range) / - | NOT BUILT (co-op net message 5) |

Child objects (vtables constructed or referenced by the private code):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x82345818 | - / -; - / - | FAITHFUL (hit-region class used by the box registrar, not an object: Godot boxes / HitCheck) |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x82345818 | - / -; - / - | FAITHFUL (hit-region class used by the box registrar, not an object: Godot boxes / HitCheck) |
