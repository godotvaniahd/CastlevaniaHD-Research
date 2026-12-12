# Buer (soulset row 52, local 0x25)

Kind: soul (RB guardian, class o0c 14: toggle). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 52: MP o2a **2 per second**, ATK o22 4 .. o24 32, cap o34 3, re-hit o2e 40 f, element o12 8 (bit 3 -> 0x100), knock 0. Game text: "Wear a cloak of tumbling fire.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-4**.

## Source: own class (not the enemy Buer)
RB driver (`SomaGuardian`) -> dispatcher `0x82488ae8` case 0x25 (jump table entry -> `0x82488c10`) -> ctor `0x82516b28(obj 0x1e0 B, owner, cast point, facing flag, type, slot kind)`; shot base `0x82534a18(obj, "gs0f", owner, category 0, **row 0xd**, 0xb, type)`, vtable `0x821ee4c0`.
- **Row quirk (as compiled)**: the base takes power / flags / re-hit from soul local **0xd = Une** (`0x82533878(0, 0xd, ..)`, `0x82533088(0, 0xd)`, `0x82533c60(0, 0xd)`), not from Buer's own row 0x25. Une's row: ATK 4 .. 32 cap 3 (the same numbers as Buer's), element 2 (bit 1 -> **0x40**), knock 0, re-hit **30 f**. So the fire ring hits with flags **0x80000042** and a 30 f re-hit, not fire 0x100 / 40 f. No later write of `+0xb0` / `+0x110` / `+0x114` in the class. CONFIRMED (code); a play check could show it (fire-weak or fire-immune enemy): Questions for V.

## Routines (vtable `0x821ee4c0`)
| slot | address | what it does |
|---|---|---|
| ctor | `0x82516b28` | `+0x9e` = type; fireball count **n = (type >> 1) + 2** (`+0x1d4`: 2 / 2 / 3 at levels 1 / 2 / 3); spacing `+0x1d8` = **2 pi / n** (`0x82900900`); spin speed `+0x184` = **pi/2 + type x pi/8 rad/s** (`0x8292c93c` / `0x8292c940`, static initialisers); turn sign `+0x190` = -1; facing flag `+0x198`; mirrored byte `+0x194` = (facing flag != 0); position = cast point (also kept in `+0x1cc`); life `+0x170`, angle `+0x178`, tilt `+0x17c`, grow phase `+0x180`, radius `+0x188`, `+0x18c`, state `+0x1dc` all 0 |
| +0x00 dtor | `0x82516ca0` / `0x82516cf8` | base cleanup |
| +0x08 start | `0x82516d48` | animated part `data/opd/skill/gs/p_gs0f.opd` **anim 0** (`0x82483720(.., 0)`); load failure -> removed |
| +0x14 pre-step | `0x825170b8` | life += dt, **> 600 s** -> state 4 (`0x821c6d4c`); with an owner: position += (owner body centre - position) x **0.3** per update (`0x821f8a30`, not dt-scaled); owner facing (DLL vt+0x288, 1 when no DLL) differs from `+0x198` -> store it, **turn sign `+0x190` x= -1**, part flip = 2 when the facing value != 0, else 0 |
| +0x1c object update | `0x824823a0` (base) | |
| +0x24 draw | `0x82517510` | part colour = (255, 255, 255, **255 x `+0x18c`**) (`-0x100 - int(s x -255)`, `0x821df7cc`); for each fireball i: part position = position + offset i, draw (one part drawn n times) |
| +0x60 activation | `0x82516d90` | part depth = u16 `+6` x 0.001 + **14934.464** (`0x8292c8a4` 15000 - `0x829008e0` 65.536); flip 2 when mirrored; hit on; **SE 0x6c** (`SE_EN_ARUTIBA_FIRE_BLAST`) at the position |
| +0x68 update | `0x82517348` | below |
| +0x78 regions | `0x82516e70` | below |

## Update `0x82517348`
- Angle `+0x178` += spin speed x dt.
- Tilt `+0x17c` += turn sign x **2 pi** x dt, clamped to **[0, pi]** (`0x82103530`): the turn sign starts at -1, so the tilt stays 0 until Soma turns round; each facing change flips the sign and the ring rotates through pi in **0.5 s** (x offsets go through 0 to mirrored: a 3D turn about the vertical axis).
- Fireball i offset: **x = r cos(tilt) cos(i x spacing + angle)**, **y = r sin(i x spacing + angle)** (`0x82755460` cos, `0x82755380` sin; `+0x19c + 8i` / `+0x1a0 + 8i`).
- Removal flag `+0x16d` (RB release / MP out) while state < 3 -> state 3.
- **State 0 (open)**: grow phase += **pi** x dt up to **pi/2** (`0x82900904`) -> state 1 (0.5 s). **State 1**: nothing. **State 3 (close)**: phase -= pi x dt; at <= 0 -> state 4. **State 4**: removed.
- Every update: `+0x18c` = sin(phase); **radius r = 50 x sin(phase)** (`0x821c4524`). The ring opens from Soma's centre to 50 px in 0.5 s and closes back on release, fading with the same sine.

## Regions `0x82516e70` (+0x78)
- First the part's own frame boxes at the object position (`0x824844b8`, shared; p_gs0f anim 0 frames).
- Then per fireball i one rect at P = position + offset i: **x from P.x - 5 to P.x + 5, y from P.y - 12 to P.y + 6** (**10 x 18**; vectors `0x821f8a10` = 5, `0x821f8960` = 6, `0x821f8a00` = 12, read from the VMX listing with `vmx128.mjs`: max = (X + 5, Y + 6), min = (X - 5, Y - 12)); flags `+0xb0`, power `+0x110`, re-hit `+0x114`; room 0 (the call passes room 0), zero region velocity. Registered in every state (also while opening / closing).
- Pierces (no contact slot of its own: base `0x82534be0` with no-op +0x90 / +0x94).
- **Rule 9**: no HP, no hurt box, no flag 8: enemy attacks cannot break it; it breaks breakable enemy shots it touches (their hurt test) and stays.

## Damage
Through the row quirk above: power `0x82533878(0, 0xd, owner, type)` (4 .. 32 by level, Une's row = the same numbers), flags **0x80000042**, knock 0, re-hit **30 f**.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: ctor `0x82516b28`, dtor `0x82516cf8`, start `0x82516d48`, pre-step `0x825170b8`, draw `0x82517510`, activation `0x82516d90`, update `0x82517348`, regions `0x82516e70` (built 2026-11-21: SO-B2-4, soma_souls_b2_test).
- [x] 2. Costs and gates: RB toggle, 2 MP per second (`SomaGuardian`); level 1..3.
- [x] 3. Cast state: none of its own (RB guardian driver).
- [x] 4. Spawn: one ring object at the cast point, follows Soma's body centre (0.3 per update); 2 / 2 / 3 fireballs.
- [x] 5. Object state machine: open 0.5 s (r 0 -> 50), spin pi/2 + type pi/8 rad/s, turn 0.5 s on a facing change, close 0.5 s on release, 600 s cap.
- [x] 6. Boxes: one 10 x 18 rect per fireball (y -12 .. +6) + the frame boxes; every state; pierces.
- [x] 7. Damage: Une's row by the base call (4 .. 32, flags 0x80000042, re-hit 30 f).
- [x] 8. Effects and draw: p_gs0f anim 0 drawn n times, alpha 255 sin(phase), flip 2 facing left / after a turn, depth 14934.464.
- [x] 9. Sounds: SE 0x6c at activation.
- [x] 10. Edge cases: owner gone -> the ring stays where it is (no follow) until released by the driver or 600 s; co-op: one ring per player; facing turns flip the ring through 0.5 s.
- [x] 11. Docs: FACTS "Buer soul" line (2026-11-21); build item SO-B2-4; Questions for V: the Une-row element.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-4): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: (1) no INFERRED tag open; (2) the Une-row quirk (power / flags / re-hit read from soul row 0xd, flags 0x80000042, re-hit 30 f, not Buer's own fire row) is CONFIRMED as compiled and shipped, with a Questions-for-V entry on the element.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: agrees: PS3 `CShot_Buer` (a `CShot_PlayerShot` subclass, the player's soul; enemies/buer.md b already lined its six own overrides up with this vtable `0x821ee4c0`): `Initialize` 72 B = start `0x82516d48`, `UpdateSerial` 572 B = pre-step `0x825170b8`, `Draw` 512 B = `0x82517510`, `PostInitLoading` 416 B = activation `0x82516d90`, `UpdateParallel` 556 B = update `0x82517348`, `SetAttackCollision` 508 B = regions `0x82516e70`; `Preload` = the p_gs0f asset; ctor (owner, Point2, DIR, int type, ...) = our cast args. No mismatch found; bodies not read.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names `CShot_Buer` (+ `Create`, `Preload`), base `CShot_PlayerShot`; no data or shader. The Une-row quirk is not visible in names (PS3 body not read).
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED value; the Une-row quirk stays Xenon-CONFIRMED (reading the PS3 constructor's row argument would show whether PS3 shares it, a curiosity only).
