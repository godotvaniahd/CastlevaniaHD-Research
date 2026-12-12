# Snake Sword (weapon type 7)

Kind: weapon-type. Used by: [Soma](../../characters/soma.md) only (every type-7 row has equip mask 1).
Shared swing rules (steps 2..10 common to every type): [shared/weapon-swing.md](../shared/weapon-swing.md). RE 2026-11-16 (Opus, M2/22): dllSoma Enters `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` and Updates read for this type, Alucard groups from [sword-alucard.md](sword-alucard.md), rows from `weaponset_named.json` (CONFIRMED data).

## Rows (weaponset)
| row | name | rec+8 | hit flags | rec+0x0c | re-hit b0 / b1 | busy rec+0x27 | art o2a | SE | ATK | who | Soma wp / Alucard ar | landing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 72 (0x48) | Nebula | 0x4 | 0x20080 | 150 | 30 / - | 0 | - | 27 | 48 | Soma | a4 / - | rooted |
| 73 (0x49) | Garian Sword | 0x4 | 0x20080 | 150 | 30 / - | 0 | - | 27 | 18 | Soma | 35 / - | rooted |
| 74 (0x4a) | Whip Sword | 0x4 | 0x20080 | 150 | 30 / - | 0 | - | 27 | 8 | Soma | 34 / - | rooted |
Columns: hit flags = `rec+8` bits 0..11 through `0x821ca1e4` | 0x20000 when `rec+0x0c` != 0; re-hit in frames (/ 59.94 s; b1 is Alucard's when not 0xff); busy byte = Alucard's busy count (0 = weapon anim length); art = weapon skill row + 1 (weapon arts: no attack docs yet, roadmap M2/22); landing = `rec+8 & 0x4000` (cut at landing) or clear (an air swing that lands becomes a rooted stand swing; Soma only, Alucard's vt+0x418 = 1 skips the helper); 2H = two-handed (`rec+8 & 0x2000`, voice class 5).

## Soma
- Group 0xbb: stand 0xbb -> OPD 44 `tuki`, crouch 0xbc -> 46, air 0xbd -> 45 (**the rapier body anims**, 33 ticks); recovery 0xbf -> OPD 47 / crouch 0xc0 -> 17. The whip type 0x11 shares this group. Crouch weapon y 16. All rows rec+8 = 0x4 (element 2, no 0x4000: rooted on landing). Rows Garian Sword 0x49 / Whip Sword 0x4a: plain swing.
- **Nebula 0x48**: the Enters (stand, crouch, air) push the chain cast `0x830ab720(0x48, mode 1, 0, 4, 0xbb, 0, 6)` on top of the swing -> host `0x82585b48` (pool 0x1bc). Nebula's own section below (RE 2026-11-16, Survival pass) holds its routines and the fix list NEB-1..6 (built: `WeaponNebula`). Soma vt+0x41c is 0 for row 0x48 (the cast plays its own SE).

## Alucard
- Cannot equip a snake sword (mask 1 only).

## Routines (type-specific; shared routines: weapon-swing.md)
| Routine | Address | What | Godot | Tag |
|---|---|---|---|---|
| Soma Enter case 7 | `0x830a15d8` / `0x830a1bc8` / `0x830a1ff0` | group 0xbb, recovery 0xbf; row 0x48 pushes the Nebula chain | `SomaWeaponTable`, `SomaAttack._on_swing_start` | FAITHFUL |
| Nebula chain | exe `0x82585b48` | see below | `WeaponNebula` | FAITHFUL (NEB-1..6) |

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above + weapon-swing.md.
- [x] 2. Costs and gates: MP 0 on every row; no cooldown.
- [x] 3. Cast state: group 0xbb (33 ticks) + recovery 0xbf; rooted on landing.
- [x] 4. Spawn: weapon object at the feet + the stance offset (stand / air (0, 0), crouch (0, 16); Nebula chain from its own anchor (below)).
- [x] 5. Object state machine: weapon anim of the row's OPD; re-hit 30 f; Nebula below.
- [x] 6. Boxes: weapon OPD frame boxes of the row's sprite, flags / rec+0x0c / re-hit per row (table).
- [x] 7. Damage: weapon formula `0x824519c8` (ATK of the hand); rec+0x0c 150.
- [x] 8. Effects and draw: `wp34`, `wp35`, `wpa4` (Nebula).
- [x] 9. Sounds: SE 27 at the hit-object spawn (not for Nebula 0x48: vt+0x41c = 0).
- [x] 10. Edge cases: shared (back-dash / hurt cancel, Y hand, landing rule per row).
- [x] 11. Docs: values here, FACTS rows (weapon swing groups, cast rows).
- [x] 12. Render + test (2026-11-17): render `godot/tests/tools/weapon_types_render.gd` (sheet `wt_soma_snake_sword`; cases soma_snake_sword / soma_nebula: stand / crouch / air x both facings, mid swing to recovery and the shot / cast in flight up to 5 s after; looked at); test `godot/tests/characters/nebula_test.gd`; the cast objects free themselves when the owner is gone (their own life caps, tested in the same files).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    One INFERRED bullet (line "INFERRED in the build", all read pass 8, 2026-11-23): the Nebula draw (frame 0 links, frame 1 tip, tip unmirrored, normal blend), the enemy scan region test (mask `0x40000008` = enemy-side body regions = our hurt boxes, first box wins), the swing-end release, and the Alucard row (none: type 7 is Soma-only). Shipped as built; the build already follows the exe. Whip Sword (0x4a) etc. are plain swing rows.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Plain type-7 rows = the shared swing (Soma: the swing state machine is the shared PS3 path `*Action_AttackStand` / `AttackSit` / `AttackAir` -> `Player::ReqMainWeaponAtk(bool)` -> `WeaponNormal` / `PlayerWeapon` (audited once in [shared/weapon-swing.md](../shared/weapon-swing.md)); data rows Xenon-CONFIRMED from `weaponset_named.json`.). The Nebula row 0x48 chain cast = PS3 `Wp_Nebula` (`Initialize`, `UpdateSerial` / `UpdateParallel`, `GetNearEnemyPos` = our aim scan at 0.1 s over the enemy boxes, `SetAttackColPoint` = the per-link attack points, `SetAttackCollision`, `Draw` = links + tip), matching our `SomaNebula` (host `0x82585b48`, extend 0.1 s, hold 0.2 s). No PS3 projectile for snake rows: reach is the swing / chain state. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `GetNearEnemyPos` / `SetAttackColPoint` confirm the aim-then-link structure of the Nebula section. The INFERRED region-test mask and draw choices are values the PS3 symbol index cannot give (no data).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    The INFERRED bullet stays as is: all points were already read from the exe (pass 8) and the PS3 names agree structurally; nothing the demo can mark CONFIRMED [PS3] (no compiled-data read). FACTS.md unchanged.
## Nebula (weapon row 0x48 = 72) cast object (read 2026-11-16, Opus; CONFIRMED from `re/xe_decompiled.c` + PE constants unless tagged)
Soma's Nebula is a normal snake-sword swing **plus a cast object on top** (PLAYER_SYSTEMS.md "swing plus a cast"): a curved chain of 30 links that aims at the nearest target in front, shoots out over 0.1 s and holds for 0.2 s. The swing itself is the type-7 swing of the weapon tables (not part of this section).

**Routines (class vtable `0x821f33a0`, object 0x1bc B, factory `0x8248a0e0` row 0x48 -> ctor `0x82585b48`)**
| slot | routine | role |
|---|---|---|
| ctor | `0x82585b48` | base `0x82534a18(obj, 0, owner, category 10, row 0x48, 0xc, level 0)`; dir `+0x174` = -1 when the facing flag is set, else +1; `+0x8 \|= 0x20`; attack flags `+0xb0` = `0x82533088(10, 0x48, owner)` with the low two bits forced to 1; aim box steps `+0x194` = 16, `+0x198` = 8; default aim angle `+0x180` = -10 deg (`0x829024c4`); position = cast point + (12 dir, -3 crouching (owner `vt+0x28c == 1`) / -5 standing); `+0x178` = position - owner body point (`0x82448730`), so the object follows the owner; no valid player owner -> state 2 at once |
| +0x8 Init | `0x82586198` | loads `weapon/wp/p_wpa4.opd` twice as **static frames** (`0x82483918`, third argument = frame index; pass 8 2026-11-23): part 0 = **frame 0** (link), part 1 = **frame 1** (tip); a failed load removes the object |
| +0x60 first update | `0x82586500` | both parts hidden (`vt+0x20(0)`), **normal blend** (`vt+0xb8(0)` = the blend setter `0x8225c658`, sprite `+0x8c`; not an anim), depth = id x 0.001 (+0.001 for part 1); mirror 2 when dir < 0 else 0 written **twice to part 0 and never to part 1** (listing `0x8258663c..0x82586664`: the second vt+0x70 call loads `lwz r3, 0(r11)` = part 0 again), so **the tip is never mirrored** (pass 8, CONFIRMED); plays the weapon record's sound `0x8246c9c0(row)` at the position |
| +0x14 pre-update | `0x825866b8` | state 0 only: timer `+0x170` += dt; on the frame it reaches **0.1 s**: aim (`0x82587160`); found -> angle = atan2(target.y - anchor.y, dir x (target.x - anchor.x)), clamped to **+-60 deg** (`0x829024c8`); none -> **-10 deg** |
| +0x68 update | `0x82586828` | follow, chain build, extend / hold / end, tip sparks (below) |
| +0x78 regions | `0x82587a00` | boxes at sampled links (below) |
| +0x24 draw | `0x82586208` | links + tip (below) |
| +0x1c region slot | `0x824823a0` (shared) | player-shot region query, Survival mask `0xc -> 0xf` (SURVIVAL.md) |
| +0x5c release | `0x8249c260` | `+0x16d = 1` -> removed on the next update |

**Cast (dllSoma)**: the swing Enters push the cast at the **start of the swing**: stand `0x830a15d8` (anim 0xbb), crouch `0x830a1bc8` (0xbc), air `0x830a1ff0` (0xbd), each `0x830ab720(0x48, type 1, kind 0, release mode 4, anim 0xbb / 0xbc / 0xbd, air also 0xbb)`. Mode 4 = the host releases the object (vt+0x5c) when Soma's anim leaves the given anims (`0x8244ce88`, slot `+0xa14`, anims stored `+0xa44 / +0xa48` by `0x8244ca98`). **Compare read pass 8 (CONFIRMED, decompile of `0x8244ce88`)**: each update it reads the DLL anim id (vt+0x368 = `+0x248`); with `+0xa48` = 0 the slot is released when the id != `+0xa44`, else when the id is neither `+0xa44` nor `+0xa48` (`0x82487e28`). The chain's own life (0.1 + 0.1 + 0.2 = 0.4 s) is shorter than the 33-tick swing anim, so the release only matters for a cut (hurt, back-dash), which also ends `CharacterAttack.attacking`: the build's gate is equivalent. So the chain ends at the end of the swing anim or after its own 0.4 s, whichever comes first; a hit or cancel that changes the anim removes it.

**Update `0x82586828` (state `+0x1b8`)**
- Every frame: position = owner body point + `+0x178`; anchor `+0x18c` = position.x + 12 dir, `+0x190` = position.y - 3 (owner crouching) / - 5; each built link = anchor + its stored offset (the chain moves with Soma).
- **State 0 -> build** (the frame the aim ran, timer >= 0.1): 30 links, u = 0 .. 29, `w = clamp(|angle| / 10 deg, 0, 1)` (`0x829024d4`), `c_u = clamp(u / 30, 0, 1)`, **a_u = (sin(u^2 x 2 pi / 450) x w x 50 deg + 2 x angle) x c_u** (`0x829024b0` 2 pi, `0x821e001c` 1/450, `0x829024cc` 50 deg, `0x821d8f38` 2, `0x821df820` 1/30); link u = link u-1 + (cos(a_u) x dir x 3, sin(a_u) x 3) (`0x821be748` = 3 px; the sum starts at the anchor); each entry {abs x, abs y, offset x, offset y, a_u} (0x14 B). Both parts shown; timer 0; state 1.
- **State 1 (extend)**: timer += dt; tip index `+0x1ac` = min(29, int(clamp(t x 10, 0, 1) x 30)); at **t >= 0.1 s**: tip 29 (0x1d), timer 0, state 2.
- **State 2 (hold)**: timer += dt; at **0.2 s** (`0x82103d38`) removed.
- **Sparks**: in states 1 / 2, timer `+0x1b4` += dt; every **0.04 s** (`0x821d5368`) one p_com00 effect (`0x8222db70` kind 4 -> anim 0x1c) at the tip link, depth -0.001, alpha fade 1 -> 0 over **0.27 s** (`0x822338e0(0.27, eff, 1)`), byte `+0x5b` = 1.
- `+0x1b0` cycles 0 .. 6 every frame (box sampling, below).
- Released (`+0x16d`) -> removed.

**Aim `0x82587160`** (from the anchor `+0x18c / +0x190`):
- Enemy scan (skipped when the owner is possessed `+0x93c`): for k = 1 .. 10 a box from (x, y - 8k) to (x + 16k dir, y + 8k) (up to 160 px ahead, +-80 px), region query mask `0x40000008`, side 0x80000000, in the anchor's room, up to 10 hits per box: skip regions owned by the Nebula's owner (handle or linked owner); a shot-type object (flags & 0x18 or bit 5) is replaced by its owner; accepted when that object is an enemy (flag bit 2) or bit 6 and not removed (`+0x1d2`); target point = its `+0xf37c` (enemy target point). The first box with a hit wins (nearest box, not nearest enemy).
- **Survival (or possessed owner): players**: every roster member except the owner whose body point (`0x82448730`) is **in front** (dx x dir > 0) and nearer than **160 px** (`0x821be488`); the nearest wins. Both found -> the nearer of the two (enemy distance = |target - anchor|; a tie goes to the player). Possessed owner: players only.
- Line check: when the target's room differs from the Nebula position's room, a line probe `0x823c37d0` mode 3 from the position to the target must be clear, else no target (default -10 deg).

**Boxes `0x82587a00` / `0x82587ad8`**: only while the chain exists (state 1 / 2): one **4 x 4 box (+-2 px, `0x821f8940`)** at the tip link and one at every 7th link from `+0x1b0` (links `+0x1b0`, `+0x1b0 + 7`, ... below the tip), registered in the Nebula position's room with flags `+0xb0`, power `+0x110` = `0x82533878(10, 0x48, owner, 0)`, re-hit `+0x114` = `0x82533c60(10, 0x48, owner)`, re-hit key byte `+0x9f`. So each link carries a box once every 7 frames and the tip every frame. State 0: the base region routine `0x824844b8` (no chain boxes).

**Draw `0x82586208`** (states 1 / 2; nothing in state 0; re-read pass 8, CONFIRMED): part 0 (**p_wpa4 frame 0**) drawn once per link **0 .. tip - 1** at the link point, sprite angle `-(a_u x dir)` (Godot rotation = +a_u x dir), depth + 0.001 per link (larger depth = in front, so later links on top); part 1 (**frame 1**) at link `tip` with sprite angle `-(a_tip x dir)`, depth one step further (on top); depths reset after the draw. Part 0 mirrored by dir (first update); **part 1 never mirrored** (first update writes part 0's flip twice). Build fix SO-P8-3.

**Breakable (rule 9)**: not a breakable object (no hurt box, no HP); its boxes are player attack boxes.

**Godot fix list (Sonnet; NEB-1..6)**
1. NEB-1 cast: Soma's swing Enter with weapon row 0x48 (stand / crouch / air) spawns `SomaNebula` at the cast point; removed when Soma's anim leaves the swing anim (0xbb / 0xbc / 0xbd, air also 0xbb), on owner removal, or by itself.
2. NEB-2 follow + aim: offset to the owner body point kept; anchor = pos + (12 dir, -3 crouch / -5 stand); at 0.1 s aim once (enemy box scan k = 1..10, 16k ahead x +-8k, first box hit, enemy target point; Survival / possessed: other players in front within 160 px, nearer wins; other-room target needs a clear line); angle clamp +-60 deg, default -10 deg.
3. NEB-3 chain: 30 links of 3 px with the a_u formula above; extend 0.1 s (tip index = int(clamp(10 t) x 30) <= 29), hold 0.2 s, then free.
4. NEB-4 boxes: 4 x 4 at the tip every frame + every 7th link from a frame counter 0..6; weapon-category power / flags / re-hit of row 0x48 (`0x82533878(10, 0x48)`); hits other players in Survival through the shared player-shot mask.
5. NEB-5 draw: `p_wpa4` part 0 per link rotated by -(a dir), part 1 at the tip; mirrored by facing; tip sparks every 0.04 s (p_com00 anim 0x1c, fade 0.27 s); weapon record SE at spawn.
6. NEB-6 tests: chain length 90 px at angle 0, angle clamp, default -10 deg without targets, ends after 0.4 s or at the anim change, Survival player target in front only; render (both facings, angles -60 / 0 / +60).

## Godot build (2026-11-16, Sonnet; NEB-1..6)
Built: `WeaponNebula` (`godot/characters/common/weapons/weapon_nebula.gd`), started by `SomaAttack._on_swing_start` for weapon row 0x48 and driven through the `WeaponCasts` hit loop (meta "casts" + "snap"): 30 links with the a_u formula, aim at 0.1 s (box scan k = 1..10; Survival / possessed players in front within 160 px, a tie to the player; other-room line probe), clamp +-60 deg, default -10 deg, extend 0.1 s, hold 0.2 s, 4 x 4 boxes at the tip every frame and every 7th link from a 0..6 counter, tip sparks every 0.04 s (p_com00 anim 0x1c, fade 0.27 s), released when the swing ends or the owner leaves. Survival players are hit through `all_enemies()` / `PvpTarget` like every other weapon box. Rule 9: not breakable. Test `tests/characters/nebula_test.gd`.
- **Question (ambiguous doc, built literally):** the ctor places the object at cast point + (12 dir, -3 / -5) and the update anchor adds (12 dir, -3 / -5) again, so the chain starts 24 px in front of the body point and 10 px up. Is the ctor's "cast point" the body point (double offset) or the feet / a different point? Please read once more. **Answer (pass 8, CONFIRMED)**: the cast point is the body-rect middle (`0x8246fb18` -> `0x82448730`, FACTS "Player cast / subweapon spawn point"); the ctor `0x82585b48` sets position = cast + (12 dir (`0x821bf80c`), -3 crouch / -5 stand (`0x821f91d0` / `0x821f9130`)) and `+0x178` = position - body point, and the update `0x82586828` sets position = body point + `+0x178`, then anchor `+0x18c` = position.x + 12 dir, `+0x190` = position.y - 3 / -5. So the double offset is the exe's: anchor = body point + (24 dir, -6 / -10). (The ctor's own first anchor (cast + (21 dir, -40), `0x821c4518` / `0x821f8e80`) is overwritten by the first update before any use.) As built.
- INFERRED in the build (all read pass 8, 2026-11-23): the draw (build now = exe: frame 0 links, frame 1 tip, tip unmirrored, normal blend, fixed SO-P8-3; the rotation sign `a * dir` is right); the enemy scan region test (the aim's region query mask `0x40000008` = enemy-side body regions = Godot hurt boxes, first box wins: as built); the swing-end release (equivalent, see "Cast (dllSoma)"); the Alucard row (every type-7 row has equip mask 1: Soma only, nothing to build).
