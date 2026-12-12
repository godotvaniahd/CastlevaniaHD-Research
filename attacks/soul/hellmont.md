# Hellmont (soulset DLC package 7 row 3, local 0x51)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 3: MP o2a 12, ATK o22 8 .. o24 64, cap o34 9, re-hit o2e 20 f, element o12 6 (bits 1, 2), knock o10 +150. Game text: "Summon a Hellmont.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-33**.

## Source: `dllshotSoulFumaSimon` (registry (0, 0x51))
Registry (0, 0x51) = `dllshotSoulFumaSimon` (base `0x84f80000`, decompile `re/dllshotSoulFumaSimon_decompiled.c`, vtable `0x84f81d98`; descriptor 0x42, 10.0, 1.0), sprite lists 0 `data/enemy/DLL_sklsimon/p_sklsimon.opd` (the Fuma skeleton whipper), 1 `data/enemy/DLL_fumacom/p_fumacom.opd`. Cast object = host shell with the soul row: flags **0x800000c2** (element bits 1, 2 -> 0x40 | 0x80, knock +150), knock 150, power 8 .. 64, re-hit 20 f; rank = level - 1 and the shell <-> DLL sync as in DLC_ENEMIES.md "Shell <-> DLL sync phases". Second base-library layout ([killer-fish.md](killer-fish.md)); probes as in [fish-head.md](fish-head.md).

## The body does not hurt; the whip does
- **Init** `0x84f91ad8`: dir = +1 for facing flag 0, else -1; the row flags (vt+0x1c4, after the shell push) are saved in `+0x334`, then the DLL flags are set to **0x80000000** (player owner; 0x40000000 for an enemy) through vt+0x164: the shell pulls them, so the **body region has no attack bits** (no damage, no element). Player owner: y += **24**. Probes floor (0, **8**), left (**-2, -14**), right (**2, -14**). Hit on; part 0 = **p_sklsimon anim 0** looped, flip 2 when dir >= 0, layer 3, depth 10000 (`0x84fb1428`), palette row 1. v = 0; life `+0x32c` = 3 + 0.25 (level - 1) = **3 .. 5 s**.
- **Post-init** `0x84f91cd8` and every update: the shell target search armed **without** the room test (vt+0x4e4(1), vt+0x4fc(1): the byte is room-test-OFF; corrected 2026-11-21 gap pass, DLC_ENEMIES.md "Shell target search") at **position + (14 dir, -16)**, range **16** (one ring: an enemy right in front of the whip hand; player owner -> enemies).

## The Hellmont (update `0x84f91d98`)
- Life past the life (state < 4) -> stop (v = 0, end request, hit off) -> state 4.
- **State 0**: floor probe (0, 0), state 1.
- **State 1 (fall)**: search off (vt+0x4e4(0)); vy += **640 dt**; falling onto the floor -> snap (y += probe y + floor distance), vy = 0, floor probe (0, 8), search on, **state 2**.
- **State 2 (walk)**: vx = **60 dir**. Floor found: byte `+0x330` = 1; a wall ahead -> **turn** (dir flips, flip 0 facing left / 2 right), vx = 60 dir; else the search reported an enemy (busy byte clear, vt+0x4e8) -> **state 3**, vx = 0, part anim **1** restarted. No floor: the first frame off a ledge (`+0x330` set) -> turn back; a second frame -> state 1 (fall). y follows the floor (y += 8 + floor distance).
- **State 3 (whip)**: while the part's frame (`+8`) is **4** (= the **OPD frame id** of the current step: the shell's part pull `0x82491a68` hands DLL vt+0x22c the value of `0x823d4098(sprite, anim)`, which returns the frame id of the running step, into part record `+8`; read 2026-11-21, gap pass 2; the build's "OPD frame 4" is right), one box record through vt+0x434: rect from (x + **48 dir**, y - **22**) to (x + **8 dir**, y - **16**) (40 x 6 px ahead of the hand), flags = the saved row flags (`+0x334`, 0x800000c2), power vt+0x1cc (row power), re-hit vt+0x1d0 (20 f): registered by the shell's DLL box path `0x824932b0` with the record's own values (r-fireball.md "Which flags hit"). No floor -> anim 0, state 1. Anim ended (part `+0x28`) -> search on, anim 0, **state 2**.
- **State 4 (vanish)**: v = 0, part hidden, probes off; one OPD anim effect (vt+0x4ac: sprite list 1 = **p_fumacom anim 5**, at position - (0, 8), colour 0xffffffff, depth 25000, layer 5); state 5 -> removed.
- **Hit slots**: all stubs. **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x51) -> shell + DLL init `0x84f91ad8`, post-init `0x84f91cd8`, update `0x84f91d98` (built 2026-11-21: SO-B2-33, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: cast point + (0, 24), falls to the floor.
- [x] 5. Object state machine: fall, walk 60 px/s (turns at walls and once at a ledge), whip (anim 1) when an enemy is within the 16 px ring at (14 dir, -16), life 3 .. 5 s, p_fumacom anim 5 puff.
- [x] 6. Boxes: body region with flags 0x80000000 (no damage); whip rect 40 x 6 on anim 1 frame 4 with the row values.
- [x] 7. Damage: soul formula on package 7 row 3 (8 .. 64), re-hit 20 f, whip only.
- [x] 8. Effects and draw: palette row 1, layer 3 depth 10000, vanish puff.
- [x] 9. Sounds: none (no vt+0x404 call).
- [x] 10. Edge cases: independent of Soma; life scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-33.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-33): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED / INFERRED item open: walk / whip / vanish states, body flags 0x80000000 with whip box flags, search at (14 dir, -16) range 16 are CONFIRMED from the DLL and built (SO-B2-33).
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (vtable map + symbol sizes, no Ghidra): PS3 `Shot_Dll_SoulFumaSimon` (the soul shot DLL = `dllshotSoulFumaSimon`; enemy twin DLL_FuSimon.md b agrees) own methods: `Initialize` 732 B = init `0x84f91ad8` (probes `setCheckFloor` (0, 8), `setCheckWall` (+-2, -14), `setCheckFloorAerial`), `PostInitLoading` 256 B = post-init `0x84f91cd8` (target search arming), `UpdateParallel` 1936 B = update `0x84f91d98` with `checkState`, `isOnFloor` / `adjustPosFloor` = fall -> snap to floor, `isTouchWall` / `switchFlip` / `setFlip` = turn, `updateDeadTimer` + `broken` = state 4 vanish, `OnHitShild` **4 B** stub = "hit slots: all stubs" in the doc. Godot agrees. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `Shot_Dll_SoulFumaSimon` + helpers (`adjustPosFloor`, `isOnFloor`, `setCheckFloorAerial`, `checkState`); no data or shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item here.
