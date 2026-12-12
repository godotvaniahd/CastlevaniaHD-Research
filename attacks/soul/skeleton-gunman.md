# Skeleton Gunman (soulset row 39, local 0x18)

Kind: soul (bullet). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 39: MP o2a 8, ATK o22 9 .. o24 72, cap o34 9, re-hit o2e 1 f, element o12 4 (bit 2 -> 0x80), knock o10 -300. Game text: "Fire bullets from your finger.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-2**.

## Source: own class on the shot base (not the enemy's bullet)
Dispatcher `0x82488ae8` case 0x18 -> `0x8248bcf8(owner, cast point, facing flag, type, slot kind)`: allocates 0x18c B, shot base `0x82481d60(obj, "com00", owner, 2)`, vtable `0x821ecd40`. The enemy Skeleton Gunman (`fu_sg`, [fu_sg.md](../../enemies/fu_sg.md)) fires `0x824efb68` (500 px/s, 20 s): a different class, nothing shared but the SE.

## Routines (vtable `0x821ecd40`)
| slot | address | what it does |
|---|---|---|
| ctor | `0x8248bcf8` | dir = +1 unless facing flag 1 (-1); muzzle `+0x168 / +0x16c` = position = cast point + (**7 dir, -6**) (`0x821d87bc` = 7, `0x821f9360` = -6); trail handle `+0x164` = -1; state `+0x170` = 0; `+0x174` = 0; flip `+0x180` = **2 when facing flag 0** (right), else 0; delay clock `+0x188` = 0; `+0x9e` = type, `+0x9f` = slot kind; `+0x118` = **0x746** (global attack id) |
| +0x00 dtor | `0x824eef08` | base cleanup |
| +0x08 start | `0x824ef090` | sprite = **p_com00 anim 0xc** (`hit_normal`, 6 steps x 2 ticks) via `0x824836d0(this, 0xc)`; sprite `+0x8c` = 1 = **additive** (vt+0x98); sprite **hidden** (vt+0x20(0)); flags `0x82533088(0, 0x18, owner, id)`, power `0x82533878(0, 0x18, owner, type)`, re-hit `0x82533c60(0, 0x18, 0)` |
| +0x14 pre-step | `0x824822b8` (base) | no gravity (`+0x106` = 0) |
| +0x1c object update | `0x824823a0` (base) | moves by v x dt, then the update, then the tile probe at position + `+0x34` |
| +0x30 contact | `0x824d7780` (shared with Charlotte's Featherblades) | contact filter `0x8224fdd0(event, record, owner, 0, 0)`: the other region has flag 0x10 (guard), or belongs to another object and has flag **8 or 0x10** (enemy body, breakable enemy shot, guard) -> vt+0x84 |
| +0x60 activation | `0x824eef60` | every part depth = u16 `+6` x 0.001 + **25000** (`0x8292b73c`, static chain `0x8283d4f0`); object layer 5 (`0x82485f88(this, 5)`) |
| +0x68 update | `0x824ef140` | states below |
| +0x6c tile | `0x824ef7e8` | tile byte **1 or 8 -> ignored**; any other byte in state 2 -> state 3, hit off (`+0xc0` = 0), `+0x184` = 0, v = 0 |
| +0x78 regions | `0x824ef5b0` | state 2 only, below |
| +0x84 stop | `0x824ef7c0` | state 3, hit off, `+0x184` = 0, v = 0 (any state) |

## Update `0x824ef140`
dir = +1 when flip `+0x180` != 0, else -1.
- **State 0** (first update): part depth 65.536 + 25000 (`0x82900028`), part layer 5 (vt+0xb0); position = muzzle + (**16 dir, -10**) (`0x821bdd38` = 16, `0x821f89d0` = 10) = **cast point + (23 dir, -16)**; `+0x184` = 1; hit on; **SE 0x6d** (`SE_EN_S_GUNMAN_RIFLE`) at the position; state 1.
- **State 1**: delay clock += dt; at **0.1 s** (`0x821037d8`) -> state 2. The bullet waits 0.1 s at the muzzle, invisible, with no region (the region slot is gated on state 2).
- **State 2, flight**: first update makes a **line trail** (class `0x82235320`, 0x5c B, same effect as the Knife / Death eye trail, knife.md; depth 65.536 + 25000): new colour `+0x3c` = **0xffff30ff** (yellow, opaque), old `+0x40` = **0xffffff00** (white, alpha 0), hold `+0x48` = **0.05 s** (`0x821bfa40`), fade `+0x4c` = **0.1 s** (points dropped after 0.15 s); handle in `+0x164` (invalid handle -> the trail is deleted); every later update adds the bullet position (`0x82235518`). Probe offset `+0x34` = normalize(v) x **-10** (`0x821f8a60`: 10 px **behind** the bullet, as compiled; zero on the first flight frame, v still 0); then v = (**750 dir, 0**) (`0x821ecd38`). The `+0x174 > 10 s` end test reads a field nothing writes (ctor 0, no other store in the class or the shot base): **no life limit**; the bullet flies until a tile, a contact or the map edge (the tile read returns solid outside the map).
- **State 3, impact**: v = 0; sprite shown (vt+0x20(1)) at part offset `+0x34` (10 px back along the flight); once the anim has ended (vt+0x24) and is not looping (`+0x4a` == 0): sprite hidden, state 4.
- **State 4**: removed (`+0x17` = 1).
- Base tile probe (`0x82482ac0`, `+0x15e` = 0): a tile byte at position + `+0x34` reaches the tile slot when it has slope bits 0xc0 or neither 0x10 nor 0x20 (one-way ledges pass); before that the base runs the element wall-break test `0x82482d38` (`+0x15b` = 1; the strike bit 0x80 of this bullet's flags counts there, as for every shot on this base). Then the class ignores bytes 1 and 8.

## Region `0x824ef5b0` (+0x78)
- State 2 only. One rect: x from x - 3 (+ **-5** when dir < 0) to x + 3 (+ **5** when dir > 0), y from y - 3 to y + 3 (`0x821f8a40` = 3, `0x821d8f54` = -5, `0x821d8700` = 5): **11 x 6**, the 5 px extension in front. Flags `+0xb0`, power `+0x110`, re-hit `+0x114`; room = the tile room at the position.
- Ends on its **first** enemy body, breakable enemy shot or guard region (contact filter above -> state 3; the victim still takes the hit). Not piercing.
- **Rule 9**: a player shot without HP or hurt box: enemy attacks cannot break it. It breaks a breakable enemy shot it touches (that shot's own hurt test) and stops there itself.

## Damage
Power `0x82533878(0, 0x18, owner, type)` = soul formula (9 .. 72); flags = 0x80000002 | element bit 2 -> **0x80** | o10 < 0 -> **0x20000** = **0x80020082**, knock speed **300**; re-hit 1 f (irrelevant: it stops on the first hit).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: ctor `0x8248bcf8`, dtor `0x824eef08`, start `0x824ef090`, activation `0x824eef60`, update `0x824ef140`, tile `0x824ef7e8`, regions `0x824ef5b0`, stop `0x824ef7c0`, contact `0x824d7780` (built 2026-11-21: SO-B2-2, soma_souls_b2_test).
- [x] 2. Costs and gates: MP 8; bullet slots; shared soul cast gates; level 1..9.
- [x] 3. Cast state: shared bullet-soul cast (0xef / 0xf0, push at 0.1835 s); no cast voice (vt+0x45c(3, 0x18) = 0: 0x18 is not in the voice table).
- [x] 4. Spawn: one bullet; cast point + (7 dir, -6) for one tick, then + (23 dir, -16); 0.1 s delay before the flight.
- [x] 5. Object state machine: 750 px/s straight, no gravity, no life limit; ends on a tile (except bytes 1 / 8 and one-way ledges) or the first enemy / breakable shot / guard contact, then the hit_normal anim once.
- [x] 6. Boxes: 11 x 6 rect, 5 px forward extension, state 2 only.
- [x] 7. Damage: soul row 39 (9 .. 72), flags 0x80020082 knock 300.
- [x] 8. Effects and draw: no sprite in flight, only the yellow line trail (0.05 s hold + 0.1 s fade); additive p_com00 anim 0xc impact at 10 px back; depth 25000, layer 5.
- [x] 9. Sounds: SE 0x6d at the muzzle (state 0); no cast voice.
- [x] 10. Edge cases: the bullet does not depend on Soma after the push (no owner check), so it lives on if he dies or leaves; the trail effect outlives the bullet until its points expire (effect list, never culled); co-op: one bullet per cast per player.
- [x] 11. Docs: FACTS "Skeleton Gunman soul" line (2026-11-21); build item SO-B2-2.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-2): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_SkeletonGunmanRifle` / `CShot_SkeletonGunmanRifle_Bullet` (CShot_PlayerShot family; summon side `SmnGunman`, see spell/summon-gunman.md b: bullet id 0x746, stop by `OnHitObject` for tiles and vt+0x84 `OnDamage` for a victim / shield, no HP so not breakable, rule 9 as shipped); own overrides Initialize / UpdateSerial vs the Xenon vtable `0x821ecd40` start `0x824ef090` / update `0x824ef140`; pairing of the soul to the Rifle class is by name and shared attack id 0x746 (INFERRED), the Xenon routines stay authoritative; no mismatch with the shipped build
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only: `CShot_SkeletonGunmanRifle` and `_Bullet` method names for the routines table (soul path `Soul::CreateSkeletonGunman`); no values (PS3 != Xenon), no shader / compiled data
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
