# Zhu Que (Maria beast 1)

Kind: spell. Used by: [Maria](../../characters/maria.md).
Migrated 2026-11-01 from `docs/MARIA.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Row | Beast (global id) | MP o24 | ATK L1 o1c | Max o1e | Re-hit o28 (f) | o08 | o0a | o0c | o26 | Item id |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Zhu Que (139) | 10 | 11 | 88 | 24 | -150 | 9 | 9 | 2 | 2212 |

## Facts (verbatim)
- **Zhu Que (CONFIRMED structure and thresholds 20 / 100 px (`0x820f8cdc`, `0x821c4464`); `0x8254a390`, `0x8254a5d0`, `0x8254a818`, `0x8254ab60`, `0x8254b1d0`)**: the main object is invisible: its Start creates **two bird objects** (flag 1 and flag 0) at the cast point and it ends when both
  are gone (lifetime cap 20 s). A bird: speed 300 (`0x821d9470`) + 50 per second, angle from pi at **2 pi rad/s** (`0x8292e05c` static init), velocity (speed cos a, speed sin a) with the x sign +1 for flag 1 and -1 for flag 0, so flag 1 flies
  **left** first and flag 0 **right**; the angle runs to 270 deg (straight up, sprite turns) and is clamped at **400 deg** (0.61 s; 40 deg below horizontal, heading back inward). State 1 flies on until within 20 px of the spawn height, state 2
  turns the speed into the vertical speed (x sin 400 deg) and slows it by 750 px/s^2 until it is more than 100 px from the spawn height (state 3: the hit flag goes off and the 0.2 s fade starts, **the velocity is kept**: MEASURED, 3c). A solid object (+0x90) stops it (hit flag off, fade); an enemy does not;
  it ignores tiles. Sound 0x1eb every 0.2 s; a ribbon trail effect (visual) follows it. Two birds per cast.
  **Measured first (`maria_zhu`, main object only, 3 casts; superseded by 3c, which followed the birds)**: the invisible main object's timer (+0x170) ends at 2.12-2.16 s, so the birds are both gone after about **2.15 s**; the birds are a different class (vtable `0x821f0468`), followed in `maria_zhu2` (3c).
- **Zhu Que bird (5 birds, 3 casts, both flags)**: state 0 (angle pi -> 400 deg, speed 300 + 50 t) leaves **vx = +-253.46** (= 330.9 x cos 400 deg; flag 1 ends moving right, flag 0 left; the pair is exactly mirrored about the cast x). State 2 starts when the bird comes back down to within **20 px above** the cast height
  (vy +212.5 = speed x sin 400 deg at that moment; the entry heights back-computed from the logged (y, vy) pairs with v0 = |vx| tan 40 deg are 20.0 / 16.2 / 16.7 px above it, i.e. the first
  3.5 px step inside the code's 20 px; the bird then dips about 10 px below the cast height before it turns up); **vy then falls by 12.5 per tick = 750 px/s^2**, so the bird is thrown UP and outward, to **vy = -425.5**. State 3 starts when the bird is more than 100 px above the cast height (log: 101.6 and 105.2 px): the hit flag (byte +0xc0) goes off,
  the **velocity is not cleared** (the bird flies on at (+-253, -425.5) while it fades; the old code zeroed it), the fade timer +0x174 runs 0.2 s (alpha 1275 / s), the state word +0x19c goes 2 -> 3 -> 4, the object is gone at life **2.07 .. 2.10 s**. A simulation of the traced formulas reproduces the 5 birds' positions
  with 6 px RMS (re-check 2026-10-29: the state 1 -> 2 distance is the code's 20, `0x820f8cdc`; the earlier 21 px position fit was replaced). Sound / trail were not logged.
- **Zhu Que's damage is the Axe's** (category 1, id 1 in both of its ctors; the Axe record o0a 8 / o0c 64, re-hit o14 25 f, Brilliant Mail factor, INT term; the shot base reads category 1 as in characters/jonathan.md 4): CONFIRMED code, so the `beast4set` ATK 11 / 88 and re-hit 24 of row 1 are
  not used by the object. Godot follows the code; V's play check can overrule (roadmap question).

## Routines table (checklist step 1, Opus 2026-11-15)
Main object `0x8254a390` (invisible, makes the two birds, ends when both are gone, 20 s cap); bird class `0x8254a818` (base category 1 id 1 = the Axe record), vtable `0x821f0468`.
| Slot (bird) | Address | Role | Status | Godot |
|---|---|---|---|---|
| ctor | `0x8254a818` | flag 1 flies left first, flag 0 right; speed 300, angle pi, turn 2 pi rad/s | FAITHFUL | `MariaZhuQue` |
| +0x08 / +0x60 | `0x8254aad8` / `0x8254ab20` | sprite, depth / flip | FAITHFUL | `_start` |
| +0x14 pre-step | `0x8254a708` | lifetime | FAITHFUL | - |
| +0x68 update | `0x8254ab60` | states 0..4 as in Facts (MEASURED path); SE 0x1eb every 0.2 s; state 0: the sprite flips at the top of the turn, at the clamp state 1 + anim 4; state 2: **the sprite turns 2 rad/s** (vt+0x64 += dir x 2 dt); **afterimage trail**: `AfterimageTrail` (`0x82250a78` + `0x82233d28(life 0.3, scale0 1.0, interval 0.03)`), layer 3, depth = the bird's, mirrored like the bird, created on the first update; **for the flag-0 bird the trail's spawn flags are cleared every state-0 update (as coded: only the flag-1 bird, the one that flies left first, leaves afterimages)** | FAITHFUL path; trail built (ZQ-T1, `maria_fix_test`) | `_update` |
| +0x90 guard / solid | `0x8254b1d0` | hit off, fade | FAITHFUL | `_on_solid` |
| +0x6c / +0x94 | stubs | ignores tiles; pierces enemies and breakable shots | FAITHFUL | - |

**Hit flags (shared builder `0x82533088`, read 2026-11-15)**: element word and knock value per damage category: category 0 (souls) element `+0x12`, knock `+0x10`; category 1 (subweapons) element u32 `+4`, knock `+8`; categories 2..9 (Charlotte / Yoko / Maria / Shanoa ... records) element u16 `+0x0c` (o0c), knock `+8` (o08); category 10 (weapon table) element u32 `rec+8`, knock `rec+0x0c`. Element bits 0..7 -> 0x20 << i, 9 / 10 / 11 / 12 -> 0x2000 / 0x4000 / 0x8000 / 0x800000; a negative knock ORs 0x20000 and |knock| goes to the shot `+0x18`; owner part 0x80000002 for a player. **Zhu Que birds (category 1 row 1 = Axe)**: element o06 1 -> 0x20, o08 -300 -> **0x20000**: flags **0x80020022** (the beast4set row 1 values are not used). Godot: no flags (M-F1).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`+0x94` blr). Godot: CC-MA-1; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: above (2026-11-15).
- [x] 2. Costs and gates: MP o24 10 (row 1) at the press; built.
- [x] 3. Cast state: as Qing Long (anim 0xef / 0xf0, push at the Enter, SE 0x20); built.
- [x] 4. Spawn: two birds at the cast point (flags 1 / 0); built.
- [x] 5. Object state machine: MEASURED path + code thresholds (20 / 100 px), velocity kept in the fade; built.
- [x] 6. Boxes: pierce, breaks bit-8 shots, guard stop, flags 0x80020022. Built (closing pass 2026-11-21): M-F1 `MariaZhuQue.exe_flags` (`maria_fix_test` "M-F1 flags"), breakable shots by `CharacterSpells.hit_bones`, guard -> `_on_solid`; tori frames have pivot (0, 0), so M-P1 does not apply.
- [x] 7. Damage: the Axe record (category 1 id 1), CONFIRMED code; built.
- [x] 8. Effects and draw: afterimage trail read 2026-11-15 (0.3 / 1.0 / 0.03, flag-1 bird only), state-2 spin 2 rad/s, anim 4 at the clamp. Built (closing pass 2026-11-21): ZQ-T1 `maria_zhu_que.gd` (flag-1 trail, `maria_fix_test` "ZQ-T1 ..."; frees itself, `maria_yoko_attacks_free_test`), ZQ-S1 (spin 2 rad/s, anim 4).
- [x] 9. Sounds: SE 0x1eb every 0.2 s; cast SE 0x20; **SE 0x1ed `SE_PL_SUZAKU` once per cast** (start slot +0x60 `0x8254a6d0` of the invisible main object, vtable `0x821f03d0`; found and built 2026-12-25, it was missing); built.
- [x] 10. Edge cases: main object waits for both birds; 20 s cap; co-op per owner.
- [x] 11. Docs: FACTS Zhu Que lines 2026-11-15.
- [x] 12. Render + test (Sonnet 2026-11-19): `godot/tests/tools/maria_yoko_attacks_render.gd -- maria` (Doves, the four beasts, Hymn, Xuan Wu: level 5, both facings, a hit dummy, snapshots 0.1 s .. 3 s, leftover nodes after 8 s = 0, looked at) + `maria_yoko_attacks_free_test.gd` (level 1 / 9 / air, both facings, caster removed mid-flight: nothing left; Xuan Wu = state, no object; its half damage / no flinch stay in `maria_fix_test`). Fixes: Zhu Que afterimage trail never freed (now stops with the bird and frees itself), Hymn notes called a freed spell host after the caster was removed (bound method).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - None: no INFERRED, INFERRED, GAP or by-eye tag in the doc, and no hedged reading found
  - [x] b. agrees (triage 2026-12-11, name level + ELF call lists, INFERRED until the PS3 bodies are read): `CShot_Suzaku` = the invisible main object (Initialize 1856 B constructs **two** `CShot_SuzakuChild`; UpdateParallel 340 B only `GetObject` / `IsValidHandle` = ends when both birds are gone; UpdateSerial 52 B). `CShot_SuzakuChild` = the bird (ctor takes a `bool` = flag 1 / 0): own overrides Initialize (72 B, `AddAnimation`), UpdateSerial 52 B (= pre-step `0x8254a708`), PostInitLoading 56 B, UpdateParallel 2380 B (= update `0x8254ab60`), OnHitObject 4 B stub (= +0x6c stub), OnShieldHitCallback 200 B (= +0x90 guard / solid), inherited `OnNoneShieldHitCallback` stub (= +0x94 stub: pierces enemies). UpdateParallel calls: `Effect::BlurBase::StartBlur` once + `StopBlur` + `Effect::Manager::Register` / `Remove` = exactly one afterimage trail (Xenon `AfterimageTrail`, ZQ-T1), `StgSound::PlayPos` (SE 0x1eb), `_FSin` x5 + `FAbs` x2 (the 2 pi rad/s turn, sin 400 deg), `SetAnime` once (anim 4 at the clamp). Two bird objects + one trail = the shipped structure; no PS3 effect / child class without a Godot counterpart.
  - [x] c. more from the demo: names `CShot_Suzaku` / `CShot_SuzakuChild`, `Effect::BlurBase::StartBlur` / `StopBlur` (the real class behind the afterimage trail `0x82250a78`), `OnShieldHitCallback` = the guard / solid slot +0x90. No shader / data.
  - [x] d. none: step a lists no INFERRED item, and the demo has nothing to settle. (Whether only the flag-1 bird starts the blur is a Xenon-confirmed branch the names cannot show; no need.)

## Sonnet fix list (Zhu Que)
1. [x] **ZQ-T1** `AfterimageTrail.start(0.3, 1.0, 0.03)` on the flag-1 bird (the one that flies left first), fed every frame, mirrored with the bird; none for the flag-0 bird (exe clears its spawn flags).
2. [x] **ZQ-S1** in state 2 rotate the sprite by dir x 2 rad/s (exe angle += side x 2 dt, counter-clockwise: the rising bird lifts its head; Godot had it the other way until 2026-12-25); flip the sprite at the top of the turn and switch to anim 4 at the angle clamp (state 1).
3. [x] M-F1 flags 0x80020022.
