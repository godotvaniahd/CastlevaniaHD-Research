# Chimyriad (soulset DLC package 7 row 12, local 0x59)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 12: MP o2a 12, ATK o22 12 .. o24 96, cap o34 9, re-hit o2e 20 f, element o12 130 (bits 1, 7), knock o10 +100. Game text: "Summon a Chimyriad.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-39**.

## Source: `dllshotSoulFumaRyukibi` (registry (0, 0x59))
Registry (0, 0x59) = `dllshotSoulFumaRyukibi` (base `0x85300000`, decompile `re/dllshotSoulFumaRyukibi_decompiled.c`, vtable `0x85301e38`; descriptor 0x40000102, 10.0, 0.0), sprite lists 0 `DLL_ryukibi/p_ryukibi.opd`, 1 `DLL_fumacom/p_fumacom.opd`, 2 `DLL_mbossoul/p_mbossoul.opd`: the seven-mode shot DLL of DLL_FuRyukibi / FuKyokotsu / FuDokugan / Ryukotsu ([DLC_ENEMIES.md](../../DLC_ENEMIES.md) "Shot (0, 0x59)"; enemy side built as `DllShotFumaSoul`, its header = the full mode description). Cast object = host shell with the soul row: flags **0x80001042** (element bits 1, 7 -> 0x40 | 0x1000, knock +100), knock 100, power 12 .. 96, re-hit 20 f; rank = level - 1 and the children carry the row values (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Mode = child index `+0x284` & 0xf (bits 4..7 sub, bit 8 = vertical accel +460, bit 9 = fragment speed 300): a cast is **mode 0, the head**.

## Player cast
- **Head** (mode 0, init `0x85311b18`): dir from the facing flag; player owner: position += (**25 dir, -50**); v = 0, **hit off**; part = **p_ryukibi anim 5** ("ryutoukibi") looped, flip 2 when dir > 0. Post-init `0x85311f90`: palette row 1, jet timer `+0x31c` = 0 (an enemy owner: 1.0 s). Update `0x85312160`: common life 4 s (`0x853129c0`); the shown byte toggles every update (flicker). **State 0**: count = table `0x85301d2c`[min(rank, 8)] = **1 (levels 1..4), 2 (levels 5..9)**; timer -= dt; at <= 0 (at once for a player): timer += **2.0 / count**, two jet specs (id (0, 0x59), velocity **(dir, 0)**, facing word, the row power / flags / re-hit, life word 5): jet A at (x, y + **36**) with mode **0x111** on even pushes / 0x11 on odd ones, jet B at (x + **8 dir**, y - **32**) with mode **0x21** on even pushes / 0x121 on odd ones; counter + 1; at the count -> **state 1**: **1.0 s**, then 9 -> 10 -> removed.
- **Jets** (mode 1, enemy-side code `0x853124b8`, `DllShotFumaSoul`): v = unit x **170**, hit on, p_fumacom anim 9; vertical accel **+460** (bit 8: curves down) or **-460** (curves up) each frame; the palette cycle (rows 9..15 by `0x85301d80`, step per update) runs only for a non-player owner; **a player's jets keep palette row 0** (corrected 2026-11-21, gap pass 2: the post-init `0x85311f90` sets row 1 only in mode 0, the head; mode 1 returns at once, so the jet part keeps the part ctor's row 0 (`0x853131dc`); the build's row 0 is right); tile contact: **sub 1** (jet A) two mode-2 fragments at +-18 deg around the normal (250 px/s, flags |= 8), **sub 2** (jet B) two mode-3 sparks along the tangent (200 px/s, flags |= 8); then it stops. The first pair spreads (lower down, upper up), the second (level 5+) crosses.
- **Rule 9 (reverse)**: the jets' row flags have no hurt bit: enemy attacks cannot break them; fragments / sparks OR bit 3, breakable only by regions passing the team test (co-op partners).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x59) -> shell + DLL init `0x85311b18`, post-init `0x85311f90`, update `0x85312010` -> head `0x85312160` (jets / fragments / sparks as the enemy side, built in `DllShotFumaSoul`; player head built 2026-11-21: SO-B2-39, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: head at cast point + (25 dir, -50); jet pairs at once, then (level 5+) a second pair 1 s later.
- [x] 5. Object state machine: head flickers until 1 s after its last pair; jets 170 px/s with +-460 vertical accel, burst on tiles into fragments / sparks; 4 s life.
- [x] 6. Boxes: jet / fragment / spark frame boxes with the row flags 0x80001042 (| 8 for the pieces), knock 100; the head has none.
- [x] 7. Damage: soul formula on package 7 row 12 (12 .. 96), re-hit 20 f.
- [x] 8. Effects and draw: head flicker, palette row 1, fumacom jets (enemy-side draw).
- [x] 9. Sounds: as the enemy-side modes (DllShotFumaSoul).
- [x] 10. Edge cases: independent of Soma; 1 or 2 pairs by level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-39.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-39): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [ ] 13. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
