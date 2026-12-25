# Guard (martial art 10, RB)

Kind: art. Used by: [Jonathan](../../characters/jonathan.md).
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 10 | Guard | 0 | 0 | Jonathan | 0x29 / 0x2a | RB |

## Section copy (verbatim)
- **Start** (`0x8313cba8(this, 0x29)` from idle, walk, turn, crouch, stand-up, back-dash, landings; `0x2a` from the jump / fall states
  0xb..0xe): RB **pressed** this frame (pressed word bit 8), controlled, not busy, room to stand, MP >= `obj+0x2fc` (Guard: 0) -> pay
  once, ChangeState. No MP drain while held (no vt+0x94 in the updates). CONFIRMED.
- **Ground 0x29**: anim **0xea OPD 57** (26 t, loop), velocity zeroed (kept when coming from air guard); **guard factor `obj+0x2bc` = 0.5**;
  voice art 10 with a 30 % roll (`0x8313cfe8`). Holds while RB is held; floor lost -> 0x2a; release -> idle, factor 0.
- **Air 0x2a**: anim **0xeb OPD 71** (26 t, loop), mode 3, vx 0, vy kept (>= 0), gravity from `obj+0x2c4`; landing -> 0x29; release -> fall 0xf.
- **Effect** (host, CONFIRMED): damage taken `0x82452198` x **(1 - factor) = half damage** (then the other cuts, minimum 1). While the
  factor is > 0 the hurt dispatch `0x8313bd08` **does not flinch**: only hit types 0xb / 0xc still go to hurt state 0x1e; every other
  hit leaves Jonathan guarding (corrected 2026-11-10: hit types 5 / 6 / 9 / 10 push him, 128 / 96 px/s, braked at 480 on the ground; see the finding below). The host also registers an extra player box while
  the factor is > 0 (`0x8244b5c8`; **meaning settled 2026-12-13 from Xenon**: it is a **guard region**, a body-rect-shaped collision box, not an attack box — see "Guard box 0x8244b5c8" below).
- Guarding does not stop him from being hit; there is no front/back check (whole-body cut). CONFIRMED (no facing test in the path).
- **Built 2026-10-26 (J6):** `BelmontGuard` + `PlayerDamage` (CHARACTERS.md "Belmont parts"). The start is allowed from every air state except the dive kick (the 0xf / 0x10 fall updates call the same start with 0x2a, `0x83132410` / `0x83132498`); the air guard Enter raises a negative vy to 0 (`0x83132748`). Corrected 2026-12-25: a guarded hit, contact or shot, leaves the re-hit entry of **1.0 s** (COMBAT.md "Protection after a hit"). **Read 2026-12-13 (M8/05 C.4 item 8): the exe has no post-guard timer.** A guarded hit takes the normal damaging path of the resolver `0x8244bf10` (the guard factor is applied inside `0x82452198`): it sets the invincible flag `+0x9a0` and enters the attacker in the victim re-hit list `+0xb34` (`0x8224aea0`, time = the attack region's `+0x1c` re-hit, clamped < 0 -> 0.25, > 2 -> 2.0; also entered by the filter `0x8224e4e8` at contact) exactly as for an unguarded hit. But the guard Updates (`0x831325f8` ground, `0x83132848` air) zero the hit type `obj+0x2b4` every frame after the push, and the host update clears `+0x9a0` as soon as the hit type is 0 outside states 0x1a..0x1c (`0x82447fac`), i.e. on the next update. So after a guarded hit only that one attacker is held off, for its own re-hit time (0 for most enemy bodies, the shot's time for shots); any other attack can hit at once. Fix PS3-characters-6 below.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried. RE pass 2026-11-10 (Opus): dllJonathan decompile (`0x831324f0..0x83132a78`, knock-back helper `0x8313c0e8`) + `_scratch/mx/Jonathan.pe`. `[~]` = read from the exe, Godot still differs (see "Godot fix list").

**Finding 2026-11-10 (CONFIRMED, code): the guard is pushed back by knock-back hits.** The old reading "hit types 7 / 8 keep his velocity, others zero it" was wrong. Both guard Updates consume the pending hit (`obj+0x2b4` = 0 after) and, for hit types **5, 6, 9, 10** (not 7 / 8, nothing for 1..4), call the knock-back helper `0x8313c0e8`: types 5 / 6 -> v = (128, -128), types 7..10 -> (96, -64) (7 / 8 are excluded by the caller), gravity `obj+0x2c4`; x sign: types 5 / 9 push **away from his facing**, 6 / 10 **toward it**. The ground guard then zeroes vy / gravity (a slide, no hop) and brakes vx at **480 px/s^2** (`0x83122234`, -480 for vx > 0) to 0; the air guard keeps the hop (only when vx is 0 at that moment). The damage cut (x 0.5) and the no-flinch rule are host / hurt-dispatch side as before.

### Routines table (step 1)
| Slot | Address | What it does | Status | Godot |
|---|---|---|---|---|
| ground 0x29 Enter | `0x831324f0` | anim 0xea; posture 0; velocity zeroed **unless the previous state was the air guard 0x2a** (then kept: a pushed landing slides on); guard factor `obj+0x2bc` = 0.5; voice vt+0x45c(10, 10) = **0x25 `VX_JON_WAZA18`** with the 30 % roll (`0x8313cfe8`), not when coming from 0x2a | FAITHFUL (built 2026-11-10) | `BelmontGuard._enter` |
| ground 0x29 Update | `0x831325f8` | hurt dispatch (with factor > 0 only hit types 0xb / 0xc go to petrify 0x1e, `0x8313bd08`); pending hit type 5 / 6 / 9 / 10 -> push (above), vy = gravity = 0; hit consumed; floor gone -> air guard 0x2a; vx != 0: brake 480 toward 0 (ax set when 0), stop at 0; controlled and RB not held (held word bit 8) -> idle 1, factor 0 | FAITHFUL (built 2026-11-10) | `BelmontGuard._skill_update` / `_stop`, `keeps_velocity` |
| air 0x2a Enter | `0x83132748` | anim 0xeb; posture 3; vy = max(vy, 0); vx = ax = 0; gravity `obj+0x2c4`; factor 0.5; voice 0x25 with the 30 % roll (always, also from the ground guard) | FAITHFUL (built 2026-11-10) | `_stop_air` |
| air 0x2a Update | `0x83132848` | hurt dispatch; vx == 0 and pending hit type 5 / 6 / 9 / 10 -> push with the hop; hit consumed; touch-down (`0x8313ceb8`) -> vy = gravity = 0, ground guard 0x29 (velocity kept), landing SE `0x8313d118(0)`; else controlled and RB not held -> fall 0xf, factor 0 | FAITHFUL (built 2026-11-10) | `_skill_update` |
| start | `0x8313cba8(this, 0x29)` from idle, walk, turn, crouch, stand-up, back-dash, landings; `0x2a` from the jump / fall states (via `0x83132970..0x83132a78` wrappers) | RB pressed, controlled, not busy, room to stand, MP >= `obj+0x2fc` (0) | FAITHFUL | `can_start` |

- [x] 1. Routines table: above.
- [x] 2. Costs and gates: 0 MP, no drain, art 10 = the RB start item; RB pressed from the ground and air states listed (not the dive kick, not a lash / slide / hurt state). Godot matches.
- [x] 3. Cast state: anims 0xea OPD 57 / 0xeb OPD 71 (26 t loops); hold while RB is held; floor lost -> air guard; air landing -> ground guard keeping vx; release -> idle / fall. Godot misses the kept velocity and the push slide (fix 1). Built 2026-11-10 (M2/22 build session).
- [x] 4. Spawn: none (DLL state).
- [x] 5. Object state machine: n/a.
- [x] 6. Boxes: no attack box (`o1c` 0); while the factor is > 0 the host registers an extra player box (`0x8244b5c8`, **read 2026-12-13**: a body-rect-shaped guard region, no attack flags — see "Guard box 0x8244b5c8" below). Rule 9: the guard hits nothing.
- [x] 7. Damage: none dealt; damage taken x (1 - 0.5) (host `0x82452198`, min 1).
- [x] 8. Effects and draw: no events (no trail, no dust); both facings = sprite mirror. Godot matches.
- [x] 9. Sounds: voice `VX_JON_WAZA18` with the 30 % roll at the ground Enter (not from the air guard) and at every air Enter (fix 2); landing SE by floor kind on the air -> ground landing (fix 3). Built 2026-11-10 (M2/22 build session).
- [x] 10. Edge cases: petrify (0xb / 0xc) still goes through; knock-back types push as above (fix 1); no front / back check. Built 2026-11-10 (M2/22 build session).
- [x] 11. Docs: guard.md section copy corrected below; FACTS.md Guard line corrected.
- [x] 12. Render + test (2026-11-10, Sonnet build session): render `godot/tests/tools/belmont_arts_render.gd` scene(s) `guard` (both facings, the whole move incl. trail / dust, last column 5 s after) looked at; headless test `godot/tests/characters/belmont_arts_fx_test.gd` (Guard (push 128 / 96 by hit type 5 / 6 / 9 / 10 with the sign rule, ground brake 480, types 1..4 / 7 / 8 no push, air push only at vx 0 with the hop, 30 % voice roll, air touch-down SE 8 and kept velocity)), plus the existing richter / jonathan / julius / guard tests re-run green.
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    Was: the meaning of the extra player box the host registers while the guard factor is > 0 (`0x8244b5c8`, "guard box"). **Settled 2026-12-13 from Xenon** (host routine, no PS3 twin): it is a body-rect-shaped **guard region**, carrying no attack flags — see "Guard box 0x8244b5c8" below. Shipped as the BelmontGuard region + `PlayerDamage` factor; rule 9 holds (the guard hits nothing). Correct as shipped, no fix.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twins: `JonathanAction_GuardStand` and `JonathanAction_GuardAir` (vtables in `dlljonathan.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`, `IsEnableAttack`, `CancelAttack`) = our ground and air guard starts (the air start from every air state except the dive kick). The guard-box and damage factor live in the host (`PlayerDamage`), not in a guard object class. No mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: `JonathanAction_GuardStand` / `GuardAir`. The demo index has no data tables, so it gives nothing on the host box.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    The demo gives no name (host routine, no PS3 class), so it was settled 2026-12-13 by reading the Xenon routine `0x8244b5c8` directly (M8/05 C.3): the "guard box" is a body-rect-shaped guard region with no attack flags; now CONFIRMED in "Guard box 0x8244b5c8" below. Shipped behaviour (BelmontGuard region + damage factor) agrees; no fix.

### Guard box `0x8244b5c8` (read 2026-12-13, Opus, M8/05 C.3; CONFIRMED from Xenon)
Host routine `Function_8244B5C8(player)`, called once per player update (right after the body-box builder `0x8244a450`, gated on `player+0xb74 == 0`). Each frame it:
- clears the guard-box id `player+0x99c` = -1 and, if a box handle `player+0x998` is already held, frees it (its vt+0x0, arg 1) and clears `+0x998`;
- reads the DLL guard factor through **vt+0x21c** (= `obj+0x2bc`, 0.5 while guarding); if it is **> 0.0** it registers a box via `Function_8244B558(player, &desc)`.
- The box shape is the **default body rect**: top-left `(obj+0x8d4 + obj+0x980, obj+0x8d8 + obj+0x984)`, bottom-right `(obj+0x8d4 + obj+0x988, obj+0x8d8 + obj+0x98c)` — the same body-rect fields `0x8244a450` uses. Descriptor `PTR_Function_821e10c0`, tag 1; **no attack / hurt flag bits are assembled here** (unlike `0x8244a450`, which ORs `0x80000008` / `| 4`).
- The player's collision-commit routine (`~0x8244b060`) inserts this box (`+0x99c`) into the collision grid under layer **0x14 / 0x15** (chosen by DLL vt+0x148(2) / facing), separate from the body box (`+0x994`). (2026-12-24: `+0x99c` is filled only by Charlotte's Bound Spells field, `0x8244b4a8` <- `0x82467828`; not by the shield or this guard.)

So the "guard box" is a **body-rect-shaped guard region**, present only while the guard factor is > 0, used so the hit system recognises the guard; it carries no attack flags and deals no damage (rule 9: the guard hits nothing). The damage reduction itself is applied in the hurt resolver `0x82452198` by the factor, not by this box. Host routine with no PS3 twin — settled from Xenon alone. Shipped Godot (BelmontGuard region + `PlayerDamage` factor) matches; no behaviour change.

### Godot fix list (BUILT 2026-11-10, M2/22 build session)
1. **Push instead of keep / zero**: replace `KEEP_VEL_TYPES` / `keeps_velocity` with the exe push: on a guarded hit of type 5 / 6 / 9 / 10 set vx = +-128 (5 / 6) or +-96 (9 / 10), sign = -facing for 5 / 9 and +facing for 6 / 10; on the ground vy = 0 and brake vx toward 0 at 480 px/s^2 while guarding (`_stop` must stop zeroing `player.vel` on the ground); in the air (only if vx is 0) also vy = -128 (5 / 6) or -64 (9 / 10) with the normal gravity. Types 1..4, 7, 8: no push. Air guard landing keeps vx into the ground guard (brake 480).
2. **Voice**: `SePlayer.voice(0x25, ...)` with a 30 % chance (`randi() % 100 < 30`, exe `0x8313cfe8` roll on bits of the host random) at the ground guard start (not when it comes from the air guard) and at every air guard start (`_enter`, the floor-lost switch).
3. **Landing SE**: air guard touch-down plays SE 8 + floor kind (default `SE_PL_LAND_1`).

### Fix list PS3-characters (M8/05 C.4, 2026-12-13)
6. [x] **PS3-characters-6 No extra invincibility after a guarded hit.** Built 2026-12-13 in Godot `079ae4c`. Superseded 2026-12-25: the re-hit entry (1.0 s) protects after every guarded hit; Dual Crush the same.
