# Yorick (soulset row 35, local 0x14)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 35: MP o2a 10, ATK o22 4 .. o24 20, cap o34 9, re-hit o2e 60 f (1.0 s), element o12 2, knock o10 +300. Game text: "Kick a skull like a ball.". **Opus pass 2026-11-21** (CONFIRMED from the exe unless tagged).

## Source: the Yorick skull class
Dispatcher `0x82488ae8` case 0x14 -> `0x824f7a30(obj 0x204 B, owner, cast point, facing flag, slot kind)` (vtable `0x821ed4d8`, base shot `0x82481d60`, name "succ"); the dispatcher writes `+0x9e` = type. This is the skull of the enemy Yorick ([succ.md](../../enemies/succ.md) "Skull"), built as `EnemyYorickSkull`; the ctor sets `+0x1e0` = 1 when the owner is a player (object flag bit 1), and that byte selects every player branch below.

## Player-owned branches (succ.md "Skull" + this pass)
- **Spawn**: position = the cast point itself (`+0x2c/+0x30` = the passed point, no offset); `+0x1a0` = the facing flag.
- **Launch** (Think `0x824f7eb8` state 0, player-owned only): v = (dir x **60**, **-150**) (dir = +1 for flag 0, -1 when `+0x1a0` != 0; 0.6 x 100, -1.5 x 100), **SE 0x19b** at the skull; then state 1. (An enemy-owned skull waits for Yorick's toss / kick instead.)
- **Flight**: shared skull physics: gravity 300 px/s^2, spin = vx x 0.003 damped x 0.96, wall test 8 px ahead (vx x -0.7), floor bounces (SE 0xa9, x 0.7 / x -0.7 for the first 4, then -0.7 vy / bounces), slope pushes; body mover `0x82484eb0` (5 x 5 box).
- **Hurts while moving**: the box (pos +- 3) keeps the damage flag 0x02 while a player-owned skull moves (|v| >= 10 px/s) (`0x824f8e28`); the enemy's skull hurts only in kick modes.
- **Re-kick**: an after-hit from a player in DLL state **0xa (slide)** or **0x16 (dive kick)** (vt+0x3c0) kicks it: v = normalize(hit direction) x **150**, bounces 0, `+0x1ae` = 1 (state 0xa also adds (0, -50)); a skull kicked by a player hits with **power x 5** (hit box `0x824f8e28`). A contact whose info has bit 0x10 knocks it back (vx x -0.5, `0x824f9758`).
- **Life**: a player-owned skull ends **5 s** after the launch (`0x821d8700` = 5, timer `+0x1b0`): vt+0x88 `0x824f8c78`: SE 0xab, puff `0x8222d4d0`, boxes off, debris `0x824f93c8`, removed next tick. (HP 10 / breakable applies to the enemy-owned skull only: it is loaded for that owner.)
- **Damage**: power `+0x110` = `0x82533878(0, 0x14, owner, type)` = soul formula (4 .. 20); flags `0x82533088(0, 0x14)` = element o12 2 -> 0x40, knock +300 -> **0x80000042**, knock 300; re-hit 60 f.
- **Breakable enemy shots** (rule 9 reverse): the skull's region is a player shot; contacts with flag 0x10 regions bounce it (above); no breaking of enemy shots of its own beyond the shared host contact.

- **Candle contact (2026-11-23, CONFIRMED)**: nothing (`0x824f9ae0`: message 2 reacts only to a flag-0x10 region). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: case 0x14 -> ctor `0x824f7a30`, load `0x824f7cd0`, Think `0x824f7eb8`, tick `0x824f8af0`, box `0x824f8e28`, floor `0x824f9100`, launch `0x824f95d8`, after-hit `0x824f9ae0`, end `0x824f8c78` (succ.md; FAITHFUL in `EnemyYorickSkull`, player branch built 2026-11-21).
- [x] 2. Costs and gates: MP 10; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s); no cast voice (vt+0x45c(3, 0x14) = 0).
- [x] 4. Spawn: cast point, launch (60 dir, -150), SE 0x19b.
- [x] 5. Object state machine: as above (gravity 300, bounces, slopes, 5 s life, re-kick by slide / dive kick).
- [x] 6. Boxes: pos +- 3 (6 x 6), hurts while moving; x 5 power after a player kick.
- [x] 7. Damage: soul row 35 (4 .. 20), flags 0x80000042 knock 300, re-hit 60 f.
- [x] 8. Effects and draw: OPD frame 19 of `p_succ` turned by the spin angle; ribbon trail in modes 1 / 2 (succ.md "Skull trail"); end puff.
- [x] 9. Sounds: SE 0x19b at the launch, 0xa9 per bounce, 0xab at the end.
- [x] 10. Edge cases: the skull lives on if Soma dies (no owner removal); any player in slide / dive kick can re-kick it (co-op partners too: the test is on the hitting player); one skull per cast.
- [x] 11. Docs: FACTS "Yorick soul" line (2026-11-21); build item SO-E1.
- [x] 12. Render + test: Built 2026-11-21 (SO-E1): test `godot/tests/characters/soma_souls_1121_test.gd`; render `godot/tests/tools/soma_souls_render.gd` (phase `yorick`: both facings, level 1 / 9, tick 22 / 60 / 110, looked at); free test `godot/tests/characters/soma_souls_1121_free_test.gd` (every object ends once Soma is removed).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (every value CONFIRMED from the exe / DLL; the only INFERRED line is a cost cross-check, not a shipped value)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `ShotScc` (the Yorick skull class `succ`; enemy-side audit enemies/succ.md b, which also compared `Succ::Update` calling `ShotScc::Kick`) own overrides: `Initialize`, `UpdateSerial`, `PostUpdate`, `Draw`, `OnHitCallback`, `UpdateParallel`, `OnHitObject`, `SetAttackCollision` (= the damage flag 0x02 while moving, `0x824f8e28`), `OnHitShild`, `OnDead`; matches the Xenon skull routines (launch, flight physics, hurt-while-moving, break) and the player-owned branch is one class with the enemy skull, as shipped (`EnemyYorickSkull`). No mismatch (see enemies/succ.md b; vtable map + method names, no Ghidra)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the PS3 class and override names above); no data / shader in this class
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle, no INFERRED item open; name-level matches stay INFERRED and the Xenon values stay CONFIRMED [name-only pairing, no value depends; closed for C.3]
