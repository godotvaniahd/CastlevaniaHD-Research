# Doves (weapon type 20, Misc): Maria's X cast

Kind: weapon-type. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Section copy (verbatim)
Request kind `obj+0x260`: 0 = X hand (the weapon), 2..5 = the B-slot casts, 6 skipped, 1 (Y) not handled (her slot 1 is disabled, slot mask 0x4ffc).
- **Kind 0** (weapon): stand Enter `0x834914d8` plays **0x49 -> OPD 29 `SHOT`** (3 steps 5 + 5 + 9 = **19 t**), crouch `0x83491690` **0x4a -> OPD 30 `SHOT_LOW`**
  (5 + 6 + 7 + 2 = **20 t**), air `0x834917f8` **0x4b -> OPD 31 `SHOT`** (19 t, same frames as 29). **No recovery anim** (0x4d / 0x4e unmapped), no swing box: her OPD
  frames carry 15 of 124 boxes, none on the SHOT frames. At the Enter she **pushes at once** a host queue entry `(weapon id obj+0x138, type 1, 0, 0)`
  (`0x8349a7d8`: 0x2c-byte entries at `obj+0x1a8`, the same list as Charlotte / Fuma): the Doves come out at frame 0, not at a later frame. Hold: the state ends with the anim.
- **Weapon row 77 Doves** (weaponset, global id 128; CONFIRMED data): item type o06 = 20, flags o0a 1, o0c 50, **ATK o1c / o1e = 1 / 38**, o28 = 0x14ff (first byte **20 f** re-hit, second 0xff, as characters/fuma.md reads
  0x0fff = 15 f; for the Doves CONFIRMED 2026-11-15, re-hit = o28 byte 0 through `0x8246c910`, see FACTS "Maria Doves object"), o2c 80, sound o2e 66, **o36 = 256 = owner mask bit 8 = char id 9**. The weapon-sprite list for char id 9 (`rec+0x4c + 4 x 9`) is
  `FF FF FF A5` = **one set, `wpa5`** (index 3; 4 frames, 2 anims: 2 steps 8 t and 2 steps 7 t, the dove sprites). **Correction 2026-10-29:** item type 20 is NOT the host class
  `0x824f7a30` (that is Soma's Yorick soul skull, soul-dispatcher case 0x14 = soulset record 0x14 Yorick; corrected 2026-11-21: Legion is case 6, a DLL soul, damage category 0 id 0x14). The Doves are the object of **section 3b**.
- A crouch cast of kinds 2..5 rewrites itself into the stand state 0x17 (she stands up), as Shanoa / Charlotte; the Enter clears the busy flags and sets `obj+0x23c = 0x17`.

## Section copy (verbatim)
The host's per-weapon preload `0x8248b3f0` maps weapon row 77 (0x4d) to `p_wpa5.opd` (row 76 to wpa4); the class with the wpa5 path is this one (base ctor `0x82534a18(this, 0, owner, category 10, id 0x4d, 0xc, 0)`: category 10 = the weapon table
(record size 0x96), damage = the owner's hand-weapon ATK `0x824519c8` (STR term included), re-hit = the weapon record's re-hit `0x8246c910`). **One bird per cast.** It is anchored to the caster (`0x82448998` point + (0, -24)) and flies by an offset:
- Phase 0 (0.4 s, `0x821f8930`): velocity (dir x 360, 0), acceleration (**-900 dir**, **-300**) (= -vx0 / 0.4), anim 0 of wpa5 (frames 0, 1: 2 x 8 t, box 16 x 16). The forward speed hits 0 after 72 px; 24 px up.
- Phase 1 (0.4 s): vx = 0, vy = -300 x 0.4 = -120, acceleration (-800 dir, +900 = 2 (24 - dy) / 0.16 with dy = -48), anim 1 (frames 2, 3: 2 x 7 t, box 16 x 16 / 12 x 16). It returns toward the caster (8 px ahead at the anchor height at 0.8 s). Removed at 0.8 s.
- The offset's x is clamped to the facing side (never behind the caster). When the caster crouches the anchor sinks by up to 16 px at 60 px/s. No tile or enemy slot (+0x6c / +0x94 empty): it flies through walls and **pierces** enemies. Hit flag on from the Start; sound =
  the weapon's o2e 66 (effect call `0x82250ad8` at the Start). Re-hit 20 f = o28 byte 0 (CONFIRMED 2026-11-15 through `0x8246c910`, FACTS "Maria Doves object"; the shared re-hit reader is FACTS "re-hit list line" / PLAYER_SYSTEMS.md 2).

## Routines table (checklist step 1, Opus 2026-11-15)
Class `0x82588a88` (base `0x82534a18(this, 0, owner, category 10, id 0x4d, 0xc, 0)`), vtable `0x821f3510`; DLL side: dllMaria states 0x17 / 0x18 / 0x19 (Enters `0x834914d8` / `0x83491690` / `0x834917f8`).
| Slot | Address | Role (read 2026-11-15 unless noted) | Status | Godot |
|---|---|---|---|---|
| DLL 0x17 / 0x18 / 0x19 Enter, kind 0 | `0x834914d8` / `0x83491690` / `0x834917f8` | anims 0x49 / 0x4a / 0x4b (19 / 20 / 19 t), push `(weapon id, type 1, 0, 0)` at the Enter, no recovery | FAITHFUL | `MariaAttack`, `MariaSpells` (kind 0) |
| ctor | `0x82588a88` | facing sign `+0x174` (-1 left), crouch sink limit 16 when the owner posture is 1, start = anchor `0x82448998` + (0, -24) | FAITHFUL except the anchor (DV-A1) | `MariaDoves.setup_doves` |
| anchor helper | `0x82448998` | **(host x + (x1 + x2) / 2, host y + y2) of the owner's body rect (DLL vt+0x290)**, plus an offset vector when DLL vt+0x3b8 is true: for Maria (rect y2 = 21, host 22 px above the feet) = **feet - 1** | Godot uses the feet (1 px low) | `MariaDoves._anchor` |
| +0x08 init | `0x82588d28` | anim 0 of p_wpa5 (`0x82483720(.., 0x821f34f0, 0)`), no sprite -> removed | FAITHFUL | `_start` |
| +0x14 pre-step | stub | **no lifetime cap** (the update ends it at 0.8 s) | FAITHFUL | - |
| +0x60 activation | `0x82588d70` | depth id x 0.001 + global, shown, layer 0, **flip 2 when facing left**, phase-0 velocity (360 dir, 0) and acceleration (-900 dir, -300), hit flag on, **weapon sound o2e (66) at the start** (`0x8246c9c0` -> `0x82250ad8`) | FAITHFUL | `_start`, `MariaSpells` SE 66 |
| +0x68 update | `0x82588f40` | crouch sink +-60 px/s within 0..16; phase 0 -> 1 at 0.4 s: velocity (0, -120), acceleration (-800 dir, 2 (24 - dy) / 0.16), anim 1 and **the sprite flip toggles (the dove turns round)**; removed after phase 1 (0.8 s); the offset x never crosses behind the caster | FAITHFUL except the flip toggle (DV-F1) | `_update` |
| +0x6c / +0x90 / +0x94 | stubs | no tile, guard or enemy reaction: flies through walls, pierces enemies and breakable shots | FAITHFUL | - |
| re-hit `0x82533c60` (category 10) -> `0x8246c910` | | weapon record `o28` byte 0 = **20 f = 0.3337 s** (byte 1 0xff = -1 is used only when the owner's DLL vt+0x200 is non-zero and it is >= 0) | FAITHFUL | `DOVES_REHIT` |

**Hit flags (shared builder `0x82533088`, read 2026-11-15)**: element word and knock value per damage category: category 0 (souls) element `+0x12`, knock `+0x10`; category 1 (subweapons) element u32 `+4`, knock `+8`; categories 2..9 (Charlotte / Yoko / Maria / Shanoa ... records) element u16 `+0x0c` (o0c), knock `+8` (o08); category 10 (weapon table) element u32 `rec+8`, knock `rec+0x0c`. Element bits 0..7 -> 0x20 << i, 9 / 10 / 11 / 12 -> 0x2000 / 0x4000 / 0x8000 / 0x800000; a negative knock ORs 0x20000 and |knock| goes to the shot `+0x18`; owner part 0x80000002 for a player. **Doves (category 10, row 77)**: element `rec+8` = 1 -> **0x20**, knock `rec+0x0c` = +50 -> no 0x20000: flags **0x80000002 | 0x20**. Godot's Maria shots carry no hit flags (`hit_flags` meta unset): M-F1.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP 0 (weapon o24 0); X only (Y disabled, slot mask 0x4ffc); stand / crouch / air; a crouch cast of kinds 2..5 stands her up (beasts only). Built.
- [x] 3. Cast state: anims 0x49 / 0x4a / 0x4b, push at the Enter, no recovery, ends with the anim; built.
- [x] 4. Spawn: one bird per cast at the anchor + (0, -24); anchor = body-rect bottom = feet - 1 (`0x82448998`). Built (closing pass 2026-11-21): DV-A1 `MariaDoves.ANCHOR` (0, -25), `maria_fix_test` "DV-A1 anchor feet - 1 - 24".
- [x] 5. Object state machine: phases 0 / 1, crouch sink, x clamp, 0.8 s end, no cap; flip toggle at phase 1. Built (closing pass 2026-11-21): DV-F1 `MariaDoves._update` `face(-dir)` at the phase change, `maria_fix_test` "DV-F1 ..."; path in `maria_test` `_doves_path`.
- [x] 6. Boxes: wpa5 frame boxes 16 x 16 / 12 x 16, pierces everything, breaks bit-8 shots; flags 0x80000002 | 0x20. Built (closing pass 2026-11-21): M-F1 `MariaDoves.exe_flags` 0x80000022 (`maria_fix_test` "M-F1 flags"); breakable shots through `CharacterSpells.hit_bones` (BelmontShot -> `_on_enemy`, empty = flies on).
- [x] 7. Damage: category 10 = the hand weapon ATK `0x824519c8` (STR term), re-hit 20 f (read 2026-11-15); built.
- [x] 8. Effects and draw: wpa5 anims 0 / 1, depth / layer 0, flip by facing and the phase-1 toggle (DV-F1 is in step 5); no particles.
- [x] 9. Sounds: weapon o2e = 66 at the start (activation); no voice (Maria's attack voice is the shared roll); built.
- [x] 10. Edge cases: the bird follows its owner and is removed when the owner is gone (`0x8245cd58` null -> state 2); co-op: per owner. Built (`_update` removes without a thrower).
- [x] 11. Docs: FACTS Doves lines updated 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP / by-eye tag. Shipped: the cast (state `0x8349…` stand 20 t / air 19 t, no swing box), one dove per cast (class `0x82588f40` update: sink, phase 0 -> 1 at 0.4 s with the sprite flip, DV-F1 done), re-hit 20 f, ATK 1 / 38.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. The dove = PS3 `Wp_Pigeon` (`Create`, `Initialize`, `PostInitLoading`, `Preload`, `UpdateSerial` / `UpdateParallel`; a pure mover, no own `OnHitObject` override, matching our base-class hit with the owner's weapon ATK / re-hit), spawned from Maria's `MariaAction_AttackStand` / `AttackSit` / `AttackAir` (request kind 0 = X hand). Our exe class (base ctor `0x82534a18`, category 10, id 0x4d, `p_wpa5`) is that twin. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the class name `Wp_Pigeon` (the exe class is anonymous); no data tables on PS3.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item; FACTS.md unchanged.

## Sonnet fix list (Doves)
1. [x] **DV-A1** `MariaDoves._anchor`: thrower feet + (0, -1) + (0, -24) (body-rect bottom centre, exe `0x82448998`).
2. [x] **DV-F1** at the phase 0 -> 1 switch toggle the sprite flip (the dove turns round), exe `0x82588f40`.
3. [x] **M-F1** (all Maria shots): set `hit_flags` = 0x80000002 | element bits from the record (Doves 0x20).
