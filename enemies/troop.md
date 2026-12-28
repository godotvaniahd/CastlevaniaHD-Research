# Gurkha Master (`troop`)

Source: patched `default.xex` 0.0.2.4, decompile + `ppcd.py` / `vmx128.mjs` listings (self point `0x82364338`, hand-out wall probe `0x82365d9c`, probes `0x82367848`, piece spin `0x82366b00`). Tags as in METHOD.md; CONFIRMED unless tagged. Godot: `godot/enemies/gurkha_master/enemy_gurkha_master.gd` (`EnemyGurkhaMaster`), test `tests/enemies/gurkha_master_test.gd`, render `tests/tools/troop_render.gd`. Placed by `StageObjects.STATIC_CLASSES` (00_05 has 8; 00_07 3, 00_08 2, 00_01 Hard 2).

Its pick weights (15 / 15 / 30 / 20 / 20 %) and timers differ from the exe's rand % 5 and 2 s idle; nothing taken from it.

## Class
- Factory `0x82363fe0` (0xf414 B), ctor `0x82363ce8` (base `0x8223fbb0`), vtable `0x821e5368`. Own slots: +0x00 dtor `0x82363ed0`, +0x08 load `0x82364030`, +0x0c free `0x82364248` (pieces), +0x10 driver `0x823642d8` (base update `0x82240cb0`, skeleton tick while not ready), +0x24 draw `0x823646a8` (skeleton draw `0x823d01a0`), +0x30 hit `0x82366ca8`, +0x6c self point `0x82364338`, +0x70 Think `0x823643d8`, +0x84 damaged `0x82364718`, +0x88 OnDeath `0x82364730`, +0x9c boxes `0x82367268`. +0x4c set.dat param, +0x58, +0x68 Init: stubs (`0x825f4170`).
- Fields: skeleton `+0xf3a4` (`0x823cecc0`, 0xe0 B), region list `+0xf3a8`, state timer `+0xf3b4`, facing `+0xf3b8` (float +-1), last anchor `+0xf3bc`, awake `+0xf3c0`, near `+0xf3c1`, broad region `+0xf3c4`, state function `+0xf3c8`, entry flag `+0xf3cc`, sub `+0xf3d0`, flight time T `+0xf3d4`, hand start `+0xf3dc`, angle field `+0xf3e4`, hand pos `+0xf3e8`, v `+0xf3f0`, a `+0xf3f8`, spin `+0xf400`, away `+0xf404`, landed `+0xf405`, fade `+0xf408`, parity `+0xf40c`, pieces `+0xf410`.
- **Colour (corrected 2026-12-28):** the palette holds five sets of three rows (red, green, teal, silver, gold); the joints of `j_guru00.jnt2` ask for row **3**, so his armour is **green**; the head (joint 2, frame 0x10, raw `01 10 03 00`) keeps row 0 and is orange. Ours was red all over. The press picture `vgm2` (2010, before release) shows the green armour, there with a green head. Soma's soul knife is a static frame without a row (`0x825285b8`): unchanged.
- EnemyParam row 31 (HP 38). Art: jnt2 `enemy/troop/j_guru00.jnt2` (25 joints, 34 poses, 7 anims, 13 pts8; every pose anchors joint 18 or 22 (the feet), anchorY 9) over the 22 OPD frames of `p_troop` (each drawn by its frame pivot).
- Anims: 0 idle (flags 0x62), 1 walk forward (0x62), 2 slash (0x60), 3 walk back (0x62), 4 hand up (0x60), 5 hand out (0x60), 6 death (0x60). 0x60 = x and y anchored (root motion), bit 1 = loop.

## Spawn (checklist 2)
- No set.dat param (vt+0x4c stub), Init vt+0x68 stub. Load `0x82364030`: facing `+0xf3b8` = +1 when the set.dat facing x (`+0x78`) >= 0, else -1; skeleton at the integer set.dat point, mirrored (`+0x28`) when facing >= 0 (the art faces left); depth = id x `0x821de404` + `0x82921344`; play anim 0 (0x62); `+0xf378` = 1 (the class keeps its own self point); state `0x82364c60`. No sound group.
- **No first-frame drop:** the base update `0x82240cb0` drops only when the probe count `+0x1b0` != 0 on the first update, and the troop registers its probes in Think (`0x82367848`), after that. The set.dat y is the floor surface for 11 of the 13 placements (gap 0..2 px); 00_05 x 1116 / 1416 y 1342 stand 34 px above the floor (no gimmick there): the base collision (below) lets them fall. Godot: no snap (`_init_state`), `_floor`.
- Base collision `0x82243ea8` runs after Think when probes are registered (`+0x125`, `0x822417e0`): `0x82367848` registers every Think 3 floor probes at the anchor foot (`0x823cf748`) - 1 px, x 0 / +8 / -8 (relative to the position), and while |vel.x| > 1e-5 (`0x8210378c`) 5 wall probes (8, -16), (8, -32), (8, -48), (8, -64), (8, -72) (`0x821d8270`). The collision response itself is not read (shared with the Axe Knight): Godot (BT-6, built 2026-12-04): `_register_probes` registers them on `exe_terrain` every Think (raw wall x 8: the base step mirrors it as (x + 1) x s) and `EnemyBase._terrain_frame` runs the base collision after Think: fall, landing (1..2 px into the floor row), wall push-out; no own floor / wall code.

## Think (`0x823643d8`, checklist 3)
- Order per update: skeleton moved by (position - skeleton point) (`0x823cef60`), near flag (`0x82367100`), state function, skeleton update (`0x823ceea0`: play request, tick, root motion `0x823d0e48`), then **position = skeleton point unless the pose anchor joint changed since the last update** (`0x823cf6f8` vs `+0xf3bc`: that update's root motion is undone), probes, dead hand. Base Move (vt+0x74 `0x82241f10`) adds vel x dt every update: the states set vel = (+-1, 0) px/s.
- `0x82364788` sets the state: nothing when the function is the same, else timer 0 and the **entry flag**: the entry block (anim request, velocity, sub = 0) runs on the state's next update, so a new anim starts one update late (Godot `_entry` / `_do_entry`).
- **Self point** (vt+0x6c `0x82364338`, listing): `+0xf37c` = position + **(0, -40)** (`0x821f8e80`) every update. Corrects the old "self = body position".
- `0x82364c60` waits for the skeleton, then idle with its first update at once. **Idle** `0x82364cf0`: anim 0, vel 0; when the timer is >= **2 s** the decider, else timer += dt (the decider runs every update while not awake).
- **Decider** `0x82364808` (loop): when not awake and the self point and the target point `+0x60` (the player's body middle) are in the same room (`0x823c3150`): distance < **250** -> awake. Not awake -> idle. d = (target x - self x) x facing: d > **128** -> walk forward if the path ahead is clear, else throw out; d <= 0 -> turn (facing and mirror flag) and test again (d = 0 loops forever in the exe; Godot stops after one turn); else **(rand >> 3) % 5**: 0 slash (path ahead, else throw out), 1 hand up, 2 throw out, 3 walk forward (path ahead, else throw out), 4 walk back (path behind, else throw out).
- **Path** `0x82366fa8(side)`: point = position + (0, -10) + (side x facing x **64**, 0); tile type 3 there -> blocked; the tile **12 px** lower must be type 3.
- **Walk** forward `0x82364dc8` / back `0x82364ee0`: anim 1 / 3 looping, vel (+-1, 0) along / against the facing; at each loop wrap (obj+0x48 bit 2) the decider.
- **Slash** `0x82364ff8`: anim 2, vel (facing, 0), **SE 0xcb** when step 4 begins, finished -> idle.
- **Hand up** `0x823651a8`: anim 4, vel (facing, 0), T = 0; when step 2 begins: T = (dur step 2 + dur step 3) / (60 x speed) = **0.533 s**, joint **24** detached (`0x823cf568`), start = its integer world point, angle field = its angle, v = (facing x **0**, **-300**), a = **-2 v / T** (`0x82583368`), spin = **2 pi / T**, **SE 0xcc** at the hand; sub 1 while (y - start y) <= 0: pos += v dt, v += a dt, **field += spin x facing x dt** (fmadds `0x823655d4`), wrapped by trunc(x / 2 pi); else re-attach (`0x823cf638`), anim 4 from step 4, sub 2: **SE 0xcb** at the hand when step 5 begins, finished -> idle. The hand rises 40 px.
- **Hand out** `0x82365880`: anim 5, vel (facing, 0); when step 6 begins: T = steps 6 + 7 = **1.0 s**, v = (facing x **500**, **16**), a = -2 v / T, spin = 2 pi / T x **6**; sub 1: back behind the start x ((x - start x) x facing < 0) -> re-attach, anim 5 from step 8, sub 2 (finished -> idle); else pos += v dt, v += a dt, **field -= spin x facing x dt** (fnmsubs) with **SE 0xcb** at each turn (left: new < old, right: new > old); while going out (v.x x facing > 0) the tile **10 px** ahead along v (`0x821f89d0`, listing) with flags & 3 and not a pure one-way cell (0x20 without 0xc4) -> **hit effect** `0x82228d38` mode 1 there (generic spark anim 0x3f + **SE 0x2a**) and v = -v. The hand travels 125 px out.
- **Spin as drawn** (Godot keeps the exe field and draws -field when facing right, the JntPlayer mirror convention): the boomerang and the dead hand turn one way for both facings, the hand-up throw the other way (was: both the same way).
- **Damaged** vt+0x84 `0x82364718`: awake = 1 (a hit wakes him).

## Draw (checklist 4)
- vt+0x24 `0x823646a8`: the skeleton draw `0x823d01a0` while ready and shown. Every joint frame is drawn with its OPD frame pivot on the joint point (`0x823d2648`, as the Fire Demon); Godot `jp.use_pivot` (the troop assets must be baked with px / py: `tools/opd2godot.mjs` writes them; an older bake drew the parts 4..19 px off their joints). Mirror: x and angles negated when facing right. Depth by object id. The detached hand is drawn at its own world point and angle field; pieces keep their joint sprite; the dead hand fades by its joint colour (alpha 255 x (1 - t)).

## Boxes (vt+0x9c `0x82367268`, checklist 5)
- Clears the region list; **nothing is registered from the killing hit on** (`+0x1d2` is set by the hit itself, `0x82246df0`; corrected 2026-12-24). Broad rect **0x40000000** about the skeleton root R: x R.x +- 90, y R.y - 120 .. R.y + 30, room at R.y - 16. Near `+0xf3c1` (`0x82367100`, Think start) = the touch switch (ENEMY_AI.md "Touch switch"). Not near: one thin **0x40000008** column, x R.x +- 8 (`0x821f8980`), from joint 2 y - 12 (`0x821f8a00`) down to the anchor contact (`0x823cf748`); it was read as a foot rect before.
- pts8 records (JNT2.md) from index `+0xf40c` in steps of 2, `+0xf40c` ^= 1 each update (**even records one update, odd the next**): type 1 (kukri, joint 24) -> **0x40000021** (attack, power ATK) when near or during the boomerang; type 2 -> 0x40000008, type 3 -> **0x40000009** (hurt + contact) when near. troop: 11 type 3 on the body joints, 2 type 1 on joint 24, which follow the thrown hand.
- Godot (2026-12-24): parity, near switch, column and death gating built (`_reg_boxes`, `EnemyBase.touch_switch`).

## Shots and child objects (checklist 6)
- No shot object: the thrown hand is joint 24 detached from the skeleton (above). **Rule 9: not breakable.** Its only regions are the 2 type-1 attack records (0x40000021, no bit 3, no HP); player attacks cannot hurt or stop it. Clash: the hit hook below reverses it on a guard-type region (flag 0x10).
- Pieces (`0x82366808`): 16 objects of class `0x821e5798` (0x34 B, update `0x823679b8`), below.

## Hit and death (checklist 8)
- vt+0x30 `0x82366ca8`: base hit `0x82246df0`, then, only as the attacker (arg bit 1), in the boomerang's sub 1 going out, when its own region has flag 1 and not 8 and the other has flag **0x10** (guard type, e.g. Charlotte's Bound Spells field `0x8244b5c8`): hit effect `0x82228d38` mode 1 at the hand + 10 x the direction (`0x821f89d0`, corrected 2026-12-26) and v = -v. BUILT 2026-11-22 (AL-P2-2: `PlayerDamage._guard_query` calls `on_guarded(guard_rect)`, `EnemyGurkhaMaster.on_guarded`); was AL-P2-2 in [characters/alucard.md](../characters/alucard.md) "Sonnet fix list (attacks, 2026-11-22 pass 2)" (this is the only enemy class that reacts to a guard region: shield.md "Enemy bodies / melee boxes on the guard"; Charlotte's Bound Spells field would need its own guard-region query). Going out = `v.x x facing > 0` (2026-12-24). The guard query comes only from Bound Spells' field, never from Alucard's shield (SHIELD-1).
- vt+0x58: base. OnDeath vt+0x88 `0x82364730`: base OnDeath `0x82247990`, state `0x82366698`: anim 6, vel 0, **SE 0x55** at the position when step 3 begins; finished: skeleton paused, state `0x82366808`.
- `0x82366808` entry: vel 0, every joint detached (the hand stays as it is when away), 16 pieces for the joints `0x821d82d0` (0, 1, 2, 4, 6, 8, 10, 12, 14, 16, 17, 18, 20, 21, 22, 24; 24 only when attached): start = the joint's world point, v = (**frand(-50, 50)**, **frand(-120, 120)**), a = (0, **500**), spin **frand(-2 pi, 2 pi)** (listing `0x82366b24`; was INFERRED), hold **1 s**. Piece update `0x823679b8`: t += dt; after the hold: v += a dt, pos += v dt, angle += spin dt; a tile of **any** collision type under the point (`0x823c31d8` != 0) -> first time: p_com00 effect `0x8222d4d0` with anim **(rand >> 3) % 6** from table `0x821e5350` (anims 0..5) + **SE 0xab**, t = 0; v = 0 on every such update (gravity still sinks it 500 dt^2 per update); landed: alpha 255 x (1 - 3.33 t), off at **0.3 s**. All pieces off -> pieces freed, `+0x15` = 0, removed (vt+0x44).
- **Dead hand** `0x823661e0` (end of Think): from the killing hit on (`+0x1d2`) while the hand is away: a = (0, **500**), pos += v dt, v += a dt, field -= spin x facing x dt with SE 0xcb per turn, the tile 10 px ahead with flags & 3 -> hit effect mode 1 + landed; landed: fade 1 s. It falls at once, during the death anim (corrected 2026-12-24).

## Effects (checklist 7)
- Hit effect `0x82228d38` mode 1 (generic spark p_com00 anim 0x3f + SE 0x2a): boomerang wall bounce, dead hand landing (Godot `HitSpark.spawn(.., 0)`).
- Piece landing: p_com00 `0x8222d4d0` anims 0..5 (additive spark: `FxSprite.spark(.., (rand >> 3) % 6, .., 5, 5)`, `enemy_gurkha_master.gd:438`), depth 65535, layer 5.
- All free themselves (test "effects free themselves", render: nothing left 5 s after).

## Sounds (checklist 9)
| trigger | id | cue |
|---|---|---|
| slash step 4 (position) | 0xcb | SE_EN_GURUKA_KAITEN_NAGE |
| hand up release (hand) | 0xcc | SE_EN_GURUKA_KAITEN_TEMOTO |
| hand up step 5 (hand) | 0xcb | SE_EN_GURUKA_KAITEN_NAGE |
| boomerang / dead hand, each turn (hand) | 0xcb | SE_EN_GURUKA_KAITEN_NAGE |
| hand hits a tile (hit effect mode 1) | 0x2a | SE_HIT_NL |
| death step 3 (position) | 0x55 | SE_EN_YOROI_SMALL_OUT |
| piece lands (piece) | 0xab | SE_EN_FIRE_OUT |

## Open
- Everything listed here before (broad rect, near switch, death gating, clash direction) was read and built 2026-12-24.

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status) (2026-11-01, table below)
- [x] 2. Spawn: set.dat param, Init, floor drop, facing, sound group (2026-11-01: param / Init stubs, load facing + mirror + anim 0, no first-frame drop (probes come from Think; Godot snap removed), probes of 0x82367848 + base fall (response INFERRED: 0x82243ea8 unread), no sound group) (roadmap ENEMY_ROUTINES.md "Base collision wiring" [BUILD])
- [x] 3. State machine: every state, timings, speeds, triggers, picks (2026-11-01: entry flag (one update late), self point (0, -40), wake room test, idle decider order, vel (+-1, 0) in every moving / attack state, anchor-switch rule, hand-up spin sign, a hit wakes; unread: the base collision response) (roadmap ENEMY_ROUTINES.md "Base collision wiring" [BUILD])
- [x] 4. Draw: parts, pivots, z order, alpha / angle, both facings (2026-11-01: joint frames by their OPD pivot (assets rebaked with px / py), hand field mirrored, pieces / dead hand fades)
- [x] 5. Boxes: hurt / contact / attack per frame, flags, power (2026-11-01: pts8 parity even / odd, flags 0x21 / 8 / 9; near switch + hurt column built 2026-12-24) (roadmap ENEMY_ROUTINES.md "Gurkha Master" [BUILD])
- [x] 6. Shots and child objects built; breakable yes / no (rule 9) (2026-11-01: thrown hand = detached joint 24, not breakable (attack records only); pieces class 0x821e5798)
- [x] 7. Effects: every emitter / particle with the exe values, frees itself (2026-11-01: hit effect mode 1 on hand bounce / landing (spark + SE 0x2a), piece landing p_com00 anims 0..5; all free themselves (test + render))
- [x] 8. Hit and death: vt+0x30 / 0x84 / 0x58 / 0x88, death states, death effects, removal (2026-11-01: +0x84 wakes, death anim + SE 0x55, pieces any-type landing, frand(-2 pi, 2 pi) spin, removal, dead hand from the killing hit, guard clash built) (roadmap ENEMY_ROUTINES.md "Gurkha Master" [BUILD])
- [x] 9. Sounds: every SE / voice id and its trigger (2026-11-01: table above; 0x2a of the hit effect and the dead hand's 0xcb added)
- [x] 10. Docs: values tagged in this doc and FACTS.md, every INFERRED value has a roadmap line (2026-11-01: FACTS troop line, ENEMY_ROUTINES open items)
- [x] 11. Render looked at (all anims, both facings, shots, death + 5 s) + effects-free-themselves test (2026-11-01: `troop_render.gd`: anims 0..6 both facings, hand up, boomerang + wall bounce spark, slash, death with the hand hanging, fire pieces, dead hand fall / fade, nothing left 5 s after; `gurkha_master_test` "effects free themselves")
- [x] 12. Tests pass (2026-11-01: `gurkha_master_test`, `chapter2_sprites_test`, `stage_00_05_load_test`)
- [x] 13. Terrain and base hooks: **BUILT 2026-12-04 (BT-6)**: `exe_terrain` (exe point = the position = the ground contact), 3 feet (0 / +-8, -1) + 5 walls (8, -16..-72) while moving registered at the end of every Think, base fall / landing / walls, own `_floor` / wall refusal and `fall_on` removed; tests `enemy_bt6b_troop_test`, `gurkha_master_test` (now on a StageHit floor); render `troop_render.gd`
- [x] 14. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-11, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / unread items and what we ship: (1) the broad rect's lane layout and the "near" gate (`0x82367100`): settled and built 2026-12-24; (2) the base death gating of the body records (settled 2026-12-24: nothing from the killing hit on); (3) d = 0 in the decider (the exe loops forever, Godot turns once); (4) the collision response of the shared base `0x82243ea8` (now built, BT-6). No INFERRED value used.
  - [x] b. Cross-checked against the PS3 classes `Troop`, `TroopDisjointPart` (vtable map + call lists read from the ELF): **agrees, no fix**. Own overrides vs Xenon vtable `0x821e5368` (Xenon N = PS3 N+1): 3 `Initialize` = +0x08 load; 4 `Terminate` (1424 B) = +0x0c free (pieces); 5 `PreUpdate` (132) = +0x10 driver; 10 `Draw` = +0x24; 13 `OnHitCallback` (940, calls `Damage::HitEffect::Create`) = +0x30 `0x82366ca8` (the guard clash spark); 27 `PostInitLoading` (4 B) = +0x68 Init stub `0x825f4170`; 28 `Update` (124, `SetHomingTargetPos`) = +0x6c self point `0x82364338`; 29 `UpdateParallel` (636) = +0x70 Think; 34 `OnDamage` (16) = +0x84; 35 `OnDead` (200) = +0x88; 40 `SetHitRect` (2596) = +0x9c. State tasks `TaskInit / Wait / Walk / Back / Hack (slash, 720 B) / Tilt (hand up, 2184) / Throw (hand out, 2940) / Dead / DeadAfter (pieces, 2056)`, `ThrownKnifeDead` (1892) = the dead hand `0x823661e0`: all in the doc, none missing. `UpdateBGCol` calls `SetBGColPointSideData` x5 and `SetBGColPointFootData` x3 = the 5 wall + 3 floor probes (`0x82367848`); `CheckCollision` (two `Hit::Manager::TestCollision`) = the near flag `0x82367100`. `TroopDisjointPart::Update` (1448 B) = piece update `0x823679b8`: `Hit::Manager::GetKind` (tile type under it), `Rand`, `Effect::SmallFire(KIND, float)` + `Effect::OpdBase::SetPaletteOffset` + `Effect::Manager::Register` = the p_com00 `0x8222d4d0` landing burst with palette row 5, `StgSound::PlayPos` (SE 0xab): the **additive** spark, and Godot already uses `FxSprite.spark(.., 5, 5)` (`enemy_gurkha_master.gd:438`; the doc text said `FxSprite.spawn`, fixed). The hand bounce / dead-hand landing = `Damage::HitEffect::Create` x1 in Throw and ThrownKnifeDead = hit effect `0x82228d38` mode 1 (Godot `HitSpark.spawn`). Rule 9 unchanged: no shot object, the hand is a joint (no HP, no bit 3). No part blend or `vt+0xec` use (joint skeleton, no sprite parts). Not checked: the PS3 `SetHitRect` body.
  - [x] c. more from the demo: names (`UpdateBGCol`, `CheckCollision`, `CanIMove`, `ChangeDirection`, `Task*`, `ThrownKnifeDead`, `TroopDisjointPart`, `Effect::SmallFire`) and the confirmation that the piece landing is the SmallFire class. No shader / data.
  - [x] d. INFERRED items the demo cannot settle: the near gate / broad rect lanes (PS3 `CheckCollision` = two `TestCollision` calls, so the region queries exist; lanes need the Xenon listing `0x82367100`), the base death gating of the body records (PS3 `SetHitRect` calls `Enemy::IsBusy`: unread), the d = 0 loop (cosmetic). Newly CONFIRMED: the piece landing effect is additive SmallFire (Xenon ctor `0x8222d4d0` + PS3 `SmallFire` + palette offset). No FACTS.md change needed.

## Routines (coverage, 2026-11-01)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe troop` (vtable `0x821e5368`: 11 own slots, 28 class-private functions, 2 host region vtables, the piece class). **FAITHFUL** = read + replicated + tested; **INFERRED** = built, the named part guessed; **NOT BUILT** = why. Godot = `enemy_gurkha_master.gd` unless named.

| routine | role | Godot | status |
|---|---|---|---|
| +0x00 `0x82363ed0` | destructor: skeleton, pieces, region list freed | (node freed) | FAITHFUL |
| +0x08 `0x82364030` | load: facing, skeleton at the set.dat point, mirror, depth, anim 0, `+0xf378` = 1, state wait | `setup`, `_place_sprite`, `_init_state` | FAITHFUL |
| +0x0c `0x82364248` | free the 16 pieces | `_pieces_think` (queue_free) | FAITHFUL |
| +0x10 `0x823642d8` | driver: base update `0x82240cb0` (no drop: `+0x1b0` = 0), skeleton tick while not ready | EnemyBase, `_init_state` | FAITHFUL |
| +0x24 `0x823646a8` | skeleton draw `0x823d01a0` (frame pivots) | JntPlayer (`use_pivot`) | FAITHFUL |
| +0x30 `0x82366ca8` | hit: base, then boomerang clash with a 0x10 guard region (spark, v = -v) | EnemyBase.receive_hit | FAITHFUL base part; clash built 2026-11-22 (AL-P2-2) |
| +0x6c `0x82364338` | self point `+0xf37c` = position + (0, -40) | `self_point` | FAITHFUL |
| +0x70 `0x823643d8` | Think: skeleton sync, state, tick, anchor rule, probes, dead hand | `_think`, `_root_move` | FAITHFUL |
| +0x84 `0x82364718` | damaged: awake = 1 | `_on_hit_alive` | FAITHFUL |
| +0x88 `0x82364730` | OnDeath: base, death state | `_on_death` | FAITHFUL |
| +0x9c `0x82367268` | pts8 records, parity, broad rect, hurt column | `_reg_boxes`, `_pts_box`, `hurt_boxes`, `contact_boxes` | FAITHFUL (2026-12-24) |
| `0x82364788` | set state: same -> nothing, timer 0, entry flag | `_enter`, `_do_entry` | FAITHFUL |
| `0x82364808` | decider: wake (room, 250 px from the self point), 128 px ahead, turn, (rand >> 3) % 5 | `_decide` | FAITHFUL (d = 0: one turn, the exe never ends) |
| `0x82364c60` | wait for the skeleton, idle at once | `_think` S_WAIT | FAITHFUL |
| `0x82364cf0` | idle: anim 0, 2 s, decider | `_idle` | FAITHFUL |
| `0x82364dc8` / `0x82364ee0` | walk forward / back: anim 1 / 3, vel (+-1, 0), decider at each wrap | `_do_entry`, `_think` | FAITHFUL |
| `0x82364ff8` | slash: anim 2, vel, SE 0xcb step 4 | `_think` S_SLASH | FAITHFUL |
| `0x823651a8` | hand up: release, flight (field +=), re-attach, SE 0xcc / 0xcb | `_throw_up`, `_release`, `_fly_hand` | FAITHFUL |
| `0x82365880` | hand out: release, flight (field -=, SE per turn), wall probe 10 px + hit effect, return | `_throw_out`, `_release`, `_fly_hand`, `_spark` | FAITHFUL |
| `0x823661e0` | dead hand from the killing hit: fall, spin, land + hit effect, fade 1 s | `_dead_hand` | FAITHFUL |
| `0x82366698` | death: anim 6, SE 0x55 step 3, pieces at the end | `_think` S_DEATH | FAITHFUL |
| `0x82366808` | pieces: detach all, 16 pieces, removal when all off | `_start_pieces`, `_pieces_think` | FAITHFUL |
| `0x823679b8` | piece update: hold, fly, any-type tile, landing effect + SE 0xab, fade 0.3 s | `_pieces_think` | FAITHFUL |
| `0x82366fa8` | path probe: 64 px, type 3 / floor 12 px lower | `_path_ok`, `_type` | FAITHFUL |
| `0x82367100` | near flag (region queries) | `EnemyBase.touch_switch` | FAITHFUL (2026-12-24) |
| `0x82367848` | probes: 3 floor at the anchor foot - 1 (0 / +-8), 5 wall (8, -16..-72) while moving | `_register_probes` + `EnemyTerrain.resolve` | FAITHFUL (BT-6 built 2026-12-04) |
| `0x823cf568` / `0x823cf638` | joint detach / re-attach (children follow) | `JntPlayer.detached` | FAITHFUL |
| `0x82367e00` | 2D vector add in place | `_fly_hand`, `_pieces_think` | FAITHFUL |
| `0x821e10ac`, `0x821e10c0` | host region classes | - | n/a |
| piece class `0x821e5798` (ctor inline in `0x82366808`) | piece object: joint pointer, pos, v, a, flags, t, hold, spin | `_pieces` | FAITHFUL |

Child objects: none spawned besides the pieces; effects: hit effect `0x82228d38` mode 1, p_com00 `0x8222d4d0` anims 0..5.

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1): the self point P + (0, -40) (vt+0x6c `0x82364338`, CONFIRMED); built AIM-2 (`enemy_aim_box_test`) (Godot `self_point` as `aim_point`). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".

Read against the original side by side 2026-12-27 (M8/06): decider `0x82364808`, idle, walks, slash `0x82364ff8`, both throws `0x823651a8` / `0x82365880` and the dead hand `0x823661e0` in the raw code: same as ours.
