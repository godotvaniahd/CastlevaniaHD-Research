# Oxocutioner (soulset DLC package 7 row 11, local 0x58)

Kind: soul (bullet, DLC). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` package 7 id 11: MP o2a 12, ATK o22 7 .. o24 56, cap o34 9, re-hit o2e 20 f, element o12 133 (bits 0, 2, 7), knock o10 +100. Game text: "Wield an Oxocutioner's swords.". **Opus pass 2026-11-21 (souls batch 2, Part B)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2 Part B, 2026-11-21)" **SO-B2-40**.

## Source: `dllshotSoulFumaKyokotsu` (registry (0, 0x58))
Registry (0, 0x58) = `dllshotSoulFumaKyokotsu` (base `0x85280000`, decompile `re/dllshotSoulFumaKyokotsu_decompiled.c`, vtable `0x85281de0`; descriptor 0x22, 10.0, 1.0), sprite list 0 `DLL_kyokotsu/p_kyokotsu.opd` (anim 2 "katana kaiten" spinning katana, anim 1 "katana" straight blade): the katana DLL of DLL_FuKyokotsu ([DLL_FuKyokotsu.md](../../enemies/DLL_FuKyokotsu.md) "Shots"; enemy modes built as `DllShotFumaKatana`, header = the enemy-side description). Cast object = host shell with the soul row: flags **0x800010a2** (element bits 0, 2, 7 -> 0x20 | 0x80 | 0x1000, knock +100), knock 100, power 7 .. 56, re-hit 20 f; rank = level - 1 (DLC_ENEMIES.md "Shell <-> DLL sync phases"). Update vt+0x24 dispatches on the mode `+0x284`: a player owner always runs **mode 0** (`0x85291e78`, the player's soul; read from the decompile, which is usable for this function).

## The katanas (init `0x85291bd0`, post-init `0x85291d88`, mode 0 `0x85291e78`)
- **Init** (player owner): vt+0x558(1) (asks the host for the owner's feet point `0x82448998` through vt+0x55c / vt+0x560, DLC_ENEMIES "Owner point"; kept in `+0x300/+0x304` = P); the child index is moved to byte `+0x32c` (k) and `+0x284` = 0; dir = +1 for facing flag 0, else -1; **hit off**; part = **p_kyokotsu anim 2** looped, **hidden**, flip 2 when dir >= 0, layer 5, depth 25000 + 0.003 x serial (`0x852b144c`). Post-init: the row flags saved in `+0x328`.
- **Chain**: katana k (not yet spawned its next, k < table `0x85281d20`[rank] = **0, 0, 0, 1, 1, 1, 1, 1, 3**): after **0.1 s** it pushes katana k + 1 (id (0, 0x58), child index k + 1, facing word = (sign_k x dir < 0) with sign table `0x85281d34` = -1, -1, -1: **each next katana faces the other way**), the saved row flags, row power / re-hit, its depth and layer. So **1 katana (levels 1..3), 2 (4..8), 4 (level 9)**.
- **Update** (every frame: palette row 0, DLL flags = the saved row flags, tile-test offset 0): katana k is held at **P + (offs_k.x x dir, offs_k.y)** with offs (table `0x85281d40`) **(24, -16), (24, -16), (16, -48), (16, -48)** (k = 0..3; with the alternating dir: front, back, front-high, back-high of Soma's feet point).
  - **State 0**: anim 2 restarted (anim time `+0x350` x 0.05), position set, state 1.
  - **State 1 (materialise, 0.3 s)**: hit off; the shown byte toggles every update; at 0.3 s shown, **state 2**.
  - **State 2 (armed, 2.0 s)**: **hit on**; palette row cycles through the 7-entry table `0x85281d10` every update; DLL flags = row flags **| 0x10** (the katana also counts as a guard region while it spins); follows P; at 2.0 s: part **anim 1** (straight blade) restarted, **v = (300 dir, 0)**, **state 4**.
  - **State 4 (slash)**: tile-test offset `+0x6c` = **14 dir** (the shell's tile test 14 px ahead: the enemy-side doc's "acceleration 14" is this offset, DLC_ENEMIES / slogra.md "Orient"); after **1.0 s** -> stop (v = 0, end, hit off); a tile contact (vt+0x38 `0x85292ac0`, state 4) bursts it.
  - **State 7**: hit off, hidden, one OPD anim effect (record `0x85290000`, sprite [0] = 1, anim 5, depth part + 196.6, layer 5) -> state 8 -> removed.
- **Hit slots**: guard / contact / attack = stubs: **pierces** enemies. **Rule 9 (reverse)**: no hurt record: cannot be broken.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (no DLL filter; DLL vt+0x44 is the base stub). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
- [x] 1. Routines table: registry (0, 0x58) -> shell + DLL init `0x85291bd0`, post-init `0x85291d88`, update `0x85291e40` -> mode 0 `0x85291e78`, tile `0x85292ac0` (enemy modes built as `DllShotFumaKatana`; player mode built 2026-11-21: SO-B2-40, soma_souls_b2c_test).
- [x] 2. Costs and gates: MP 12; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast; no cast voice.
- [x] 4. Spawn: katana 0 at Soma's feet point + (24 dir, -16); the chain adds 1 / 3 more (levels 4..8 / 9) 0.1 s apart, alternating sides, the upper pair at (16, -48).
- [x] 5. Object state machine: blink in 0.3 s, spin 2 s around Soma (hits, guard bit), slash 300 px/s for 1 s, burst on a tile, puff.
- [x] 6. Boxes: p_kyokotsu anim 2 / 1 frame boxes in states 2 / 4, flags 0x800010a2 (| 0x10 while spinning), knock 100; pierces.
- [x] 7. Damage: soul formula on package 7 row 11 (7 .. 56), re-hit 20 f.
- [x] 8. Effects and draw: blink in, palette cycle (table `0x85281d10`), anim 2 -> anim 1, end puff.
- [x] 9. Sounds: none in the player mode.
- [x] 10. Edge cases: the katanas follow Soma's feet point until they slash; their count scales with the level.
- [x] 11. Docs: FACTS "DLC souls batch 2 Part B" line; build item SO-B2-40.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-40): test `soma_souls_b2c_test`, free test `soma_souls_b2c_free_test`, render `soma_souls_b2c_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep of the doc: none; read from the DLL decompile, CONFIRMED)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees (structure by vtable map + symbol sizes, no Ghidra; name-level matches stay INFERRED): PS3 `Shot_Dll_SoulFumaKyokotsu` (the same shot DLL as the enemy `DLL_FuKyokotsu`, enemies/DLL_FuKyokotsu.md b: agrees, no fix). Own overrides vs Xenon `dllshotSoulFumaKyokotsu`: `Initialize` 632 B = init `0x85291bd0`, `PostInitLoading` 76 B = post-init `0x85291d88`, `Update` 212 B + `checkState` 120 B = the state step, `updatePlayer` 1832 B = the player-owner katana chain (mode 0 `0x85291e78`: P + offsets, alternate facing, +0.1 s next katana) vs `updateKyokotsu` 1460 B / `updateKyokotsuLong` 796 B = the enemy modes (not used by the soul), `setFlip` x2 / `updatePalleteAnime` = flip + palette row, `broken` 100 B / `ReleaseShot` 68 B = end, `OnHitObject` 236 B = tile hook, `GetOpdPath` = p_kyokotsu. `OnHitShild` / `OnDamage` / `OnHitVictim` are 4-byte stubs = pierces and unbreakable (rule 9 agrees). [name-only pairing, no value depends; closed for C.3]
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names for the whole shot DLL (the `updatePlayer` vs `updateKyokotsu*` mode split); no data / shader.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item here; chain count by rank and offsets stay Xenon-CONFIRMED.
