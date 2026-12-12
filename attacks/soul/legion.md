# Legion (soulset row 20, local 6)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 20: MP o2a 20, ATK o22 13 .. o24 104, cap o34 9, re-hit o2e 30 f, element o12 0x48 (bits 3 + 6), knock o10 -300. Game text: "Fire a beam at enemies.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe / DLL unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-10**.

## Source: the Legion boss laser DLL, player branch
No dispatcher case (jump table entry 6 returns 0) -> DLC shot registry `0x82486ab0(0, 6)` = **`dllshotRegionLaser`** (the base-game Legion boss's laser, [DLL_Region.md](../../enemies/DLL_Region.md) "Laser"), built in the DLL shot shell `0x8248e1c8` with a player owner: flags `0x82533088(0, 6)`, power `0x82533878(0, 6, owner, type)`, re-hit `0x82533c60(0, 6)` from the soul row. The DLL code is `_scratch/dllpe/boss/shotRegionLaser.o.c` (+ `.pe`), base `0x83910000`.

## Player branch (`vt+0x57c` != 0 = player soul owner)
- **Init `0x83911b48`**: the three parts as for the boss (part 0 muzzle frames 0x5c.. (92), part 1 bar frame 100, part 2 head frames 0x65..0x67 (101..103), all additive, depths = the shell depth (vt+0x1d4) + 3 / 2 / 1 x 65.536); then, for a player owner, the boss struct pointer `+0x338` stays **0** and the satellite index `+0x3a8` = **6** when the facing-left flag `+0x21c` is 0, **2** when it is set (`(-(x != 0) & -4) + 6`).
- **Origin** (Update `0x83911e70`, every frame): O = base point `+0x48 / +0x4c` + (**+16** facing right / **-16** facing left, **-6**) (`0x83901d40` / `0x83901d44`, `0x83901d48`); the base point is Soma's **live body middle** (the shell pre-update `0x8248faf8` writes the owner's `0x82448730` point every frame through DLL vt+0x88): the beam moves with Soma.
- **Direction**: k x pi/4 + pi/2 = 2 pi (k 6: **right**) or pi (k 2: **left**): the beam is always **horizontal** in the facing direction. Part rotation = k x (-pi/4) (exe; 6 -> -3 pi/2, 2 -> -pi/2; Godot rotation = -exe), the damage quad and the wall ray use the same axis (sin / cos of k pi/4 + pi, `0x83918890` = sin, `0x83918970` = cos).
- **Timeline** (shared with the boss laser): state 0 charge: part 0 frame + 1 every **0.03 s** until 95 -> state 1 (parts 1 / 2 shown); state 1: **L += 1560 dt** (unless blocked), W timer += 3.2 dt -> state 2 at 1 (0.3125 s); state 2: **L += 260 dt**, W -= 7 dt (all three parts' scale x = W); at 0 -> state 3 (removed next update; the done byte only with a boss pointer). Bar = frame 100 at part offset (0, 3), scale (W, L / 6); head = frames 101 -> 102 -> 103 -> 102 ping-pong every 0.03 s at (0, L + 3), scale y min(L, 1); muzzle at O.
- **Wall**: ray from O to O + (L + 28) d each update (vt+0x3d4); blocked -> L = hit distance - 28, no growth, **SE 0xab** at O every 0.2 s, **5 p_com00 anim 7 puffs per update** (palette shift 5) at the hit point + (frand(-24, 24), frand(-24, 24)). No removal at walls.
- **Damage quad** (states 1 / 2, vt+0x43c): corners O +- 10 W1 n and O + (L + 36) d -+ 10 W1 n (d = the beam axis, n its normal, W1 = 1 in state 1, W in state 2): a **20 px band** from O to L + 36 px ahead. Unblocked reach 1560 x 0.3125 + 260 / 7 = **525 px**; whole beam about 0.09 + 0.3125 + 0.143 s.
- **SE 0x127** at the spawn (vt+0x14).
- **No boss stop**: the stop byte check needs `+0x338` != 0, so nothing but the timeline ends a player beam (Soma's death does not: the origin keeps following his body point; no owner -> the shell's own point).

## Damage
Shell (soul row 20): power 13 .. 104; flags 0x80000002 | element bits 3 (0x100) + 6 (0x800) | o10 < 0 (0x20000) = **0x80020902**, knock **300**; re-hit 30 f (the band hits each enemy once per 0.5 s, so a beam (~0.55 s) can hit twice).
- **Rule 9**: a beam has no HP / hurt box: enemy attacks cannot break it; it breaks breakable enemy shots in the band (their hurt test) and is not stopped by them.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: registry (0, 6) -> shell `0x8248e1c8` + DLL `dllshotRegionLaser` Init `0x83911b48`, pre-update `0x83911e20`, Update `0x83911e70`, spawn `0x83911e00`, tile `0x839125b0` (no-op), base point vt+0x88 `0x83910140` (built 2026-11-21 for a player owner: SO-B2-10, soma_souls_b2_test; the boss mode is built in `dll_shot_region_laser.gd`).
- [x] 2. Costs and gates: MP 20; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s); no cast voice (local 6 not in the vt+0x45c table).
- [x] 4. Spawn: one beam at Soma's body middle + (16 dir, -6), horizontal in the facing direction, following Soma.
- [x] 5. Object state machine: charge 3 steps x 0.03 s, shoot 0.3125 s at 1560 px/s, fade 1/7 s at 260 px/s, wall clamp L = hit - 28.
- [x] 6. Boxes: 20 px quad band to L + 36, states 1 / 2.
- [x] 7. Damage: soul row 20 (13 .. 104), flags 0x80020902 knock 300, re-hit 30 f.
- [x] 8. Effects and draw: additive muzzle 92..95, bar 100 (W, L / 6), head 101..103 ping-pong; wall puffs p_com00 anim 7 x 5 per update.
- [x] 9. Sounds: SE 0x127 at the spawn, 0xab every 0.2 s while blocked.
- [x] 10. Edge cases: follows Soma (live body point); Soma removed -> the shell's own point; turning does not turn a live beam (the index is fixed at Init); co-op per player.
- [x] 11. Docs: FACTS "Legion soul" line (2026-11-21); build item SO-B2-10.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-10): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `Shot_Dll_RegionLaser` (see enemies/DLL_Region.md b; Legion boss laser). Own overrides: ReleaseShot, GetResourceNum / GetResourcePath, Initialize (= Init `0x83911b48`), PostInitLoading, Update, UpdateParallel, DrawOpdVertex (the three additive parts), OnHitObject (tile `0x839125b0`), GetDllInfo, GetOpdPath; everything else is `Shot_DllBase` stubs (OnHitCallback / OnHitShild / OnHitVictim / OnDamage / OnDead): no burst, no hurt box, pierces, not stopped by shots (agrees with Rule 9: not breakable, no boss stop). The soul uses the boss laser class unchanged.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none beyond enemies/DLL_Region.md c: names only (Update / UpdateParallel / DrawOpdVertex / OnHitObject); no shader or data needed.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item; timeline, quad, wall ray values are Xenon DLL reads.
