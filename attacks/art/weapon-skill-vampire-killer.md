# Weapon skill (QCF + X) and the Vampire Killer shot

Kind: art. Used by: [Simon](../../characters/simon.md).
Migrated 2026-11-01 from `docs/SIMON.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
- Start (CONFIRMED code): the matcher of section 1 -> host `0x82449a40` kind 9 -> `0x82451cb0`: the weapon of the pressed hand (X = slot 0, Y = slot
  1; Simon's Y hand is empty) must have a weapon skill column **`o2a` != 0** (row 143: 26 -> skill index 25; the base Vampire Killer has 0, so only
  the DLC whip can do it) and the DLL accepts the id (vt+0x17c `0x835b1320`: id == 25). Cost = WSKL `o22` = **5 MP**; RequestAction buffers it and
  the shared ground take (Jonathan's `0x8313cce0` copy) starts state 0x25 and pays.
- `weaponskillset_dlc15` row 25 (CONFIRMED data): o02 / o06 = 129, **o08 -200** (knock-back class), o0a 17, **o0c 72** (element bits), **o1c 100**
  (ATK %), **o22 5** (MP), o24 1, **o26 1** (re-hit frames), o2a 512 (owner mask bit 9 = char id 10), o30 1.
- State 0x25 Enter `0x835b16c8`: posture 0, art id `obj+0x16c` must be 25, anim **0xbb** (the lash pose, OPD 16, 21 t), velocity cleared. Update
  `0x835b17a8`: hurt -> hurt state (`0x835bc760`), no floor -> fall (`0x835bc8b0`); **at 0.1835 s** (`0x835d0ccc` = 11 frames at 59.94) it pushes
  once `(skill 25, kind 9, whip level obj+0x2f0, 0, obj+0x17c)`. End at the anim end (the shared anim-end path, routines table below) ->
  Exit `0x835b18b8` -> idle 1.
- **Shot** (`dllshotFCvkshot`, object 0x32c B, factory `0x83c918e8`, CONFIRMED code): draws from **`p_simon.opd`**. Init `0x83c91aa0`: a given
  velocity is normalised to **150 px/s**; none -> **150 forward by the facing**; spawn **x + facing x {50, 60, 78}** for whip level 0 / 1 / 2 and
  **y - 1**; anim **26 `fireball`** (frame 32, 16 x 16, box -3,-3 7x6) and the second part anim 27 hidden; knock direction by facing; a 50 %
  random flag (`+0xb4` = part 1 flip, resolved in step 8 below); vt+0x404(0x70) at the spawn = **SE 0x70** (routines table). Update `0x83c91cf0`: age += dt; after
  **1.0 s** the shot stops (v = 0), the hit goes off, vt+0x404(0x37) and anim **27 `fire end`** (4 + 4 + 5 + 3 + 3 = 19 t) plays; at its end the
  shot is removed. The update does not end it on a hit, but the shell slots do: it burns out on the first enemy / tile / guard (routines table, 2026-11-16).
- Damage and spawn base: read 2026-11-16 (routines table): power = weapon formula `0x824519c8` x WSKL o1c x 0.01 (`0x824516b8`); spawn at the
  owner's body-rect middle (`0x8246fb18`). Godot matches.

## Routines table (Opus 2026-11-16)
| Routine | Address | Role | Status | Godot |
|---|---|---|---|---|
| DLL state 0x25 | vtable `0x835a2da8` (+8 Enter `0x835b16c8`, +0xc Update `0x835b17a8`, +0x10 Exit `0x835b18b8`, +0x14 `0x835b9da0` = return 0) | lash pose 0xbb, push at 0.1835 s (section above); ends through the shared anim-end path (PLAYER_PHYSICS.md "Anim end -> state change") | FAITHFUL | `SimonSkill` |
| host spawn | `0x8246fb18` -> `0x824881c8` | object kind 9 -> category 4 (weapon skill) -> `0x824899f8` (row < 0x19; row 25 falls back to the DLL-shot path `0x82486ab0(4, 25)` = vkshot); position = the owner's body-rect middle | CONFIRMED | `CharacterSpells.cast_origin` |
| power | `0x82533878(4, ..)` -> `0x824516b8` | **power = weapon formula `0x824519c8`(the DLL's art hand vt+0x174) x WSKL `o1c` x 0.01** (`0x821c8af0`) = 100 % of the X-hand weapon power for row 25; the region takes it as int | CONFIRMED | `SimonSkill.skill_power` (same value: Y hand empty) |
| vkshot +0x10 init | `0x83c91aa0` | 150 px/s, x + facing x {50, 60, 78} by whip level, y - 1, anim 26, **SE 0x70** (vt+0x404) | FAITHFUL | `SimonFireball.setup_fireball` |
| vkshot +0x24 update | `0x83c91cf0` | age > **1.0 s** (`0x83c81d18`) or the end flag `+0x328`: hit off, state 1: v = 0, **SE 0x37**, anim 27 `fire end`, removed at its end | FAITHFUL | `SimonFireball` |
| vkshot +0x38 / +0x40 / +0x44 / +0x48 | `0x83c91e50` (all four, vtable `0x83c81d50`) | tile / guard region / its attack hit a body / it was hit: once (`+0x329`), sets the end flag `+0x328` and hit off -> the same stop + `fire end` as the timeout | FAITHFUL (built SI-F1: `_burn()` on enemy / tile / solid; `simon_fireball_test`) | `SimonFireball._on_enemy` / `_on_tile` / `_on_solid` |
So the fireball **stops and burns out on the first enemy it hits, on a solid tile at its point and on a guard region**; it does not pierce (the old "pierces" guess was wrong).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: QCF + X, weapon skill column o2a != 0 (DLC Vampire Killer row 143 only), DLL id 25, 5 MP.
- [x] 3. Cast state: 0x25, anim 0xbb, push at 0.1835 s, hurt / no floor exits, anim-end end.
- [x] 4. Spawn: body-rect middle + (facing x {50, 60, 78}, -1).
- [x] 5. Object state machine: 150 px/s, 1.0 s, ends on the first hit / tile / guard region with the fire-end anim.
- [x] 6. Boxes: anim 26 frame box (-3, -3, 7 x 6); flags (category 4, builder `0x82533088`: u16 o0c / o08) = 0x80000002 | 0x100 | 0x800 (o0c 72 = bits 3, 6) | **0x20000** (o08 -200 < 0), |200| -> shot `+0x18`; re-hit o26 = 1 f. Godot `SimonSkill.skill_flags` gives the same bits (2026-11-16 check). Breakable enemy shots: hurt bit 8 = body contact (`vt+0x44`): the fireball breaks one and burns out there.
- [x] 7. Damage: weapon power of the art hand x o1c %.
- [x] 8. Effects and draw: anims 26 / 27 from p_simon.opd (the only sprite path in the DLL), both parts layer 5 (part `+0x18`), DLC sprite file (`+0x2a`). **Resolved 2026-11-16**: the part records are 0x84 B, so `+0xb4` = part 1's `+0x30` **flip**: the `fire end` part is mirrored at random (rand(0, 1000) < 500 -> 2 = mirrored, else 0; `vt+0x4cc`), and part 0 (`fireball`) has flip 2 when it flies right (the art faces left), 0 when left; part 1 starts hidden (`+0xad` = visible 0), not looping. Godot fix SI-D1 (simon.md).
- [x] 9. Sounds: SE 0x70 (`SE_EN_HONEBASHIRA_KAENDAN`, the Bone Pillar fireball cue) at the spawn, SE 0x37 (`SE_UNI_BOMB_S`) at the end.
- [x] 10. Edge cases: the shot is not tied to Simon after the spawn; hurt / fall end the pose before 0.1835 s (no shot).
- [x] 11. Docs: FACTS row 2026-11-16.
- [x] 12. Render + test: `godot/tests/characters/simon_fireball_test.gd` (end rules, mirror, breakable shot, outlives the owner) + render `godot/tests/tools/simon_attack_render.gd`. Built 2026-11-16 (Sonnet, SI-F1 / S1 / D1).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag in this doc.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees: action twin `SimonAction_WeaponSkill` (Simon; vtable `Initialize`, `Update`, `onFinishAnime`), data twin `PLAYER::WeaponSkillSet` (see art/weapon-art-00-claimh-solais.md b); object = the Vampire Killer shot `dllshotFCvkshot` (Xenon object 0x32c B, factory `0x83c918e8`) = PS3 `Shot_Dll_FCvkshot` (module `dllshotfcvkshot.ppu.sprx`: `Initialize`, `PostInitLoading`, `GetResourcePath`, `ReleaseShot`, `ShotDLL_CreateShot`); same module name, so the mapping is direct. Gate twin: `DllSimon::IsEnableWeaponSkill(unsigned int)` (dllsimon.ppu.sprx) = our `0x835b1320` (id == 25). Only the module-level names exist for the shot (the symbols carry no per-method body), values Xenon-CONFIRMED.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `SimonAction_WeaponSkill`, `DllSimon::IsEnableWeaponSkill`, `Shot_Dll_FCvkshot`. No values from the demo; cast-object cross-ref: none.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item is open here. All values Xenon-CONFIRMED, FACTS.md unchanged; no INFERRED item left for the demo to settle.

## Sonnet fix list (attacks, 2026-11-16)
1. **SI-F1** `SimonFireball`: end like the timeout (stop, SE 0x37, anim 27, free at its end) on the first enemy hit, on a solid tile at its point and on a guard region (flag 0x10); keep the 1.0 s timeout. Today it pierces.
2. **SI-S1** play SE 0x70 at the spawn and SE 0x37 at the end if not already (vt+0x404 ids, CONFIRMED). (2026-11-16: `SimonFireball` plays neither today.)
3. **SI-D1** (2026-11-16) fireball mirror: the exe sets part 0 flip = 2 (mirrored) when the shot flies **right** and 0 when left (the `fireball` art faces left); `BelmontShot` sets `flip_h = dir < 0`, the opposite: invert it for `SimonFireball` (check the frame in the render). The `fire end` anim is mirrored at random (50 %: `randi_range(0, 999) < 500`), independent of the direction. Also take the facing from the velocity sign when a velocity is given (init `0x83c91aa0`; Godot always passes the facing, same result).
