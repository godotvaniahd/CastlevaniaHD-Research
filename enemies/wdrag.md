# White Dragon (`wdrag`)

Source: patched `default.xex` 0.0.2.4, Ghidra decompile (scalar flow, tween calls) + `ppcd.py` / `vmx128.mjs` listings for the vector maths (Init `0x823684b0`, neck `0x8236ad18`, wander `0x8236ba48`, strike `0x8236b5d8`, lunge `0x82369d90`), float constants read from the PE image; 2026-10-29. Lanes audit row 9 (2026-10-30, regenerated decompile + listing): oscillation lanes, breath aim origin, lunge tween lengths and the neck quad layout re-read. Tags as in ENEMY_AI.md. Godot (built 2026-10-29): `godot/enemies/white_dragon/enemy_white_dragon.gd`, test `tests/enemies/white_dragon_test.gd`; breath = `EnemySpray` (Spittle Bone emitter, `lifetime` INF for this owner).

## Class
- Factory `0x82368228` (0xfd60), ctor `0x82367ea8`, dtor `0x82368168`, vtable `0x821e5418`. Seen slots / helpers: load `0x82368428` (part kinds 5 and 0, a 0x48-quad sprite batch `0x8236c058` for the neck, texture by name `0x821e5144`), Init `0x823684b0`, attack hook `0x823689c8` (vt+0x6c), Think `0x82368b60`, draw `0x82368ea0`, hitboxes `0x823690c0`, OnDeath `0x82369488`, part-contact hook vt+0xa4 `0x823694e8` (SE 0x72 + contact counter `+0xfcf8`; corrected 2026-12-03: not a damaged hook, vt+0x84 is the base stub; ENEMY_AI.md "Part integrator and the part-contact hook vt+0xa4"). Class code to `0x8236cbc0` (19.7 KB). CONFIRMED.
- EnemyParam row 20 (HP 27). OPD `wdrag`: 10 frames, 2 anims: **0 WDRAG00** = neck segment (frames 6, 7, 8, 4 ticks each; 16x16, box 16x16), **1 WDRAG01** = head (frames 0..4: 5,5,5,5 then a 1-tick 4/3 flutter = mouth; 32x32, box 22x22). Frame 5 (8x12 box) and 9 (no box) unused by the anims (frame 5 INFERRED: the neck root).
- Parts: `+0x108[0]` head, `+0xf8[0..]` neck segments. **19 neck nodes** at `+0xf3c0 + 0x50 i` (i = 0..18), each: position vector, offset vector, angle `+0xf3f0`, **weight `+0xf3f4` = 0.01 i for i < 3, else 0.0030247 i^2 + 0.02** (`0x821c8af0`, `0x821df99c`, `0x821c2cb4`; CONFIRMED, Init loop), visible flag `+0xf3f8`, an 8-entry velocity history (vector, `0x8236c8d8` inserts at the front, the 9th entry is dropped).
- Base point `+0xf960` (vector; Init: node 12's position; room `+0xf3b0` from it), oscillation offset `+0xf970`, head offset tween `+0xfa2c` (value, start `+0xfa34`, target `+0xfa3c`, t `+0xfa44`, length `+0xfa48`), head angle tween `+0xfa18`, head velocity `+0xf980` = (new - old) / dt with its own history `+0xf99c`. Init also reads two box sizes from the head frame (`+0xfa54/58`, `+0xfa5c = +0xfa58 x 0.65 x 18`).

## Tweens (CONFIRMED)
- Start `0x8236b868(a, b, length, this, ch)`: ch.start = ch.value; ch.target = frand(a, b) when |a - b| > 1e-5, else a; t 0; length.
- Step `0x8236b8f0(dt, ch)`: t += dt; f = clamp(t / length, 0, 1) (f = 1 at once when length is ~0); value = start + (target - start) f (2-D for the head offset); returns t >= length. `0x822b8160` = the 1-D form (INFERRED, same layout).

## Node layout and neck follow (CONFIRMED from the listings)
- Init `0x823684b0`: node i rest position = (x + dir x i x w5 x 0.5, y), w5 = width of OPD frame 5 (16 -> 8 px apart, head node 18 at 144 px); node displacement 0. The root x first snaps to the wall behind the facing (`0x82368278`, tile search in 16 px steps; `+0xfd08` = +1 facing right, -1 left). Node 12 is the wander centre (`+0xfa4c`) and its room is the attack room (`+0xf3b0`). The head tween starts at node 18's rest position.
- Node 18 is the head: its rest position is the head tween value (`+0xfa2c` -> `+0xf960` lanes x, y) and its displacement is the oscillation `+0xf970` = (**amp B x sin(phase B)**, **amp A x sin(-phase A)**, amp A x cos(phase A) = draw depth, -); `0x822d2870` = sin. Lanes from the listing `0x8236ad48..0x8236aee8` (lvsr + vsel inserts at byte 0 / 4 / 8): base x, y = head tween `+0xfa2c` / `+0xfa30`; osc lane 0 = `+0xfa04` x sin(`+0xf9e8`), lane 1 = `+0xf9d4` x sin(-`+0xf9b8`), lane 2 = `+0xf9d4` x sin(pi/2 - `+0xf9b8`). CONFIRMED
- Neck update `0x8236ad18` (every frame in states 2 and 4 unless `+0xfce4`): head velocity = (new - old head) / dt pushed at the front of node 18's history (8 entries); with k = 3 x clamp((1 / 59.94) / dt, 0, 1) (`+0xf9b4` = 3, `0x821d4848`), each node i = 17..0 takes v = lerp(next.history[floor k], next.history[floor k + 1], frac k) (skipped while the history is too short), **displacement += v x weight_i x dt**, pushes v into its own history, angle = signed angle from the facing to (next - this) wrapped to [0, 2 pi). So node i ends up at its rest point + weight_i x the head's motion, 3 frames later per node: node 0 (weight 0) never moves.

## Idle oscillators (state 2, `0x82369548`, CONFIRMED values)
- Two phases: **A** `+0xf9b8` advances by speed `+0xf9c0` = frand(1.2 pi, 1.6 pi) rad/s with amplitude `+0xf9d4` = frand(**50, 75**); **B** `+0xf9e8` by `+0xf9f0` = frand(pi / 2, pi) with amplitude `+0xfa04` = frand(**15, 25**); each tween over 0.5 s; phases wrap at 2 pi. Each pair is re-rolled after its phase has run a full 2 pi cycle (`+0xf9bc` / `+0xf9ec`).
- Head wander `0x8236ba48`: 2.0 s after the head reached its target (`0x821d8f38`) a new target = node 12's rest point + r (cos a, sin a), r = frand(0, 40) (`0x821d8f34`), a = frand(0, pi) when the player is below node 18's rest y, else frand(pi, 2 pi); moved over 1.0 s.

## Think `0x82368b60` (state `+0xf3a4`, sub `+0xf3a8`)
- 0 -> 1. **1**: start the four oscillator tweens, first head target, -> 2.
- **2 idle**: oscillators + neck update; when the player is in the base room (`0x8236bcb8`: room of the player == `+0xf3b0`) the timer `+0xfa70` counts; at **2.0 s** pick `0x8236bd68`: weight `+0xfa60` += 30 (cap 100); if frand(0, 100) <= weight: choose 0 or 1 from a 50 / 50 table (`0x821d8168`), lowered for a repeat (the repeated entry is divided by repeats + 1 and the rest raised), weight back to 0. **0 -> state 3 (breath)**, **1 -> state 4 (lunge)**; no pick -> keep waiting.
- **3 breath** (`0x823697a8`; the neck does not move meanwhile): sub 0: aim `+0xfa7c` = player `+0x60` - head, head = base `+0xf960` + oscillation `+0xf970` (lanes x, y; listing `0x82369b4c..`, CONFIRMED), turn limited to 1.2217 rad (70 deg, `0x821dfe74`) from the facing, then normalized; the head angle tween `+0xfa18` turns to it in 0.5 s (`0x82103838`); head anim 1 forward from 0 (mouth opens), **SE 0x73**; sub 1: the mouth flutter loops from 0.3337 s; after **1.0 s** the mouth holds at 0.2669 s and the fire emitter (`+0xfce8`, created by vt+0x6c at state 0: **Spittle Bone spray emitter `0x8249a4c8`**, spread 0.4363 rad (25 deg), range 130, `0x821dffdc` / `0x821c9014`, default 2-frame interval) is placed at the head (same base + oscillation) + unit aim x 10 (vector `0x821f89d0`, all lanes 10; listing `0x823699a8..`), aimed, `+0x18c` = 100 (`0x821c4464`, meaning not traced) and switched on; the emitter's 1 s life limit only applies to player owners (`0x8249a9f8`), so it stays on; sub 2: after **1.5 s** (`0x821c67c8`) off, the mouth closes (anim backward), angle tween back to 0 over 0.5 s, -> state 2 with the pick timer at -1 s (`0x821030c8`: the next pick comes 3 s later).
- **4 lunge** (`0x82369d90` + neck update while `+0xfce4` is clear): sub 0: amplitude A -> 60 (`0x821c3000`), speed A -> pi, amplitude B -> 0 over 0.3 s, head anim 1; sub 1 / 2: three head anim loops (frame time >= 0.2669 s `0x821dfe70`); then aim from node 0 at the player (turn limit 0.8727 rad = 50 deg `0x821dfa00`), **head target = node 0 + aim x 10** over 1.0 s (the head coils back to the wall), angle tween to the aim, amplitude A to 50 (`0x821c4524`) and speed A to pi / 2 (`0x829395a8`), **all over 1.0 s** (f3 = `0x82102fdc` reloaded at `0x8236a5ac` / `0x8236a6a4` / `0x8236a750`, CONFIRMED); sub 3: head arrived -> 4; sub 4: after 0.3 s `+0xfce4` = 1 (neck update off), **strike** `0x8236b5d8`: every node i tweens in **0.2 s** from where it is to **node 0 + aim x i x w5 x 0.65** (10.4 px apart, head 187.2 px out: a straight spear along the aim), oscillators and phases to 0, mouth opens; sub 5: the mouth holds open, nodes follow their tweens (`0x8236b2e0`) -> 6 when done; sub 6: after **0.5 s** the nodes' displacements and histories are cleared (the inline node reset at `0x8236a0a8..0x8236a170` (NOT `0x8236bc18`, which is the ctor reset of all 19 nodes): strike displacement and history cleared), `+0xfce4` = 0, the mouth closes, the head tween restarts from the strike point toward a new wander target (1.0 s), the angle tween back to 0 over **1.0 s** (f3 at `0x8236a210`), oscillators re-rolled (0.5 s), -> done (state 2, pick timer -1 s).
- **5 death** (`0x8236a858`, entered when OnDeath set `+0xfcec`; OnDeath also kills the fire emitter): sub 0: head and segment parts scatter (`0x82247d00` per part, angle frand(-2 pi, ..), speed 0.6), node counter 17; every 0.05 s (`0x821bfa40`) one node from the end gets a small explosion `0x8236bf18` (SE 0x38, effect class `0x8222b568`, scale 0.1) and is hidden; when all are gone (sub 1, `+0xf3f8` count >= 2) a last explosion at the head x 1.5, removed.

## Hitboxes `0x823690c0`
Head part boxes via the base rule (`0x82245af8`); plus every other neck node (alternating odd / even each frame, `+0xfd0c` ^= 1) registers the neck segment box with flags 0x40000001 and **ATK x 0.5** (`0x82103838`). So the neck hurts on touch at half power; the head at full ATK.

## Draw
Head (`0x82368ea0`): part `+0x108[0]` at node 18, rotated by the head angle `+0xf990` (= the tween `+0xfa18`), depth from lane 2. Neck (`0x8236c1d8`, listing): nodes 0..17 (`li r23, 0x12`) each write **one quad** (4 vertices, 72 in all) of **OPD frame 5**: corners (ox, oy), (ox + w, oy), (ox + w, oy + h), (ox, oy + h) (offset from `0x823d7000(opd, 5, ..)`, w / h = record +8 / +0xa), UVs (0,0)..(1,1), rotated by the node angle x -`+0xfd08` (`0x82239170`) about the node point, then **x mirrored by the facing** (vertex x = facing x vx + node x; y not mirrored); CONFIRMED. Drawn in depth order (`0x82369d90` sorts the node indices `+0xfd10` by z = lane 2 of node position + displacement, largest first, each frame except in state 4; the batch is one packet at base + id x 0.001 in layer 5, `0x8236c058`).

## Shots
- **Breath fire particles: not breakable.** The spray particle init `0x8249af70` sets its hit flags `+0xb0` = `0x82533088(8, 4, ..)` without the target bit 8 (the Acidic Bubble adds `| 8` explicitly, grasha.md), and the box registration `0x8249bd68` uses those flags; the emitter has no hit region. CONFIRMED flags. Godot `EnemySpray` particles have no `take_player_hit` (test).
- No integer `rand` in the class (only `frand`), so no rand(0, n) off-by-one.

## INFERRED / gaps (Godot)
- Neck: one frame-5 sprite per node at its OPD offset, rotated along the neck, holder mirrored by the facing (= the exe quad; 2026-10-30 fix: a left-facing neck used to be turned 180 deg, i.e. upside down). Draw depth (2026-11-15): z lane carried through the chain, head in front only while z < 0 or in state 4, neck quads drawn back to front by z (`_depth_order`).
- Emitter field `+0x18c` = 100 not modelled.
- Strike end: the nodes snap back to their rest line when the displacements are cleared (as read; a V look check would confirm it).
- Death (built 2026-10-30, EFFECTS.md): explosions `0x8236bf18` and the `+0xfcf8` wait; the head part is flung straight up at 150 px/s with spin frand(-2 pi, 2 pi) (CONFIRMED 2026-11-09; gravity 0 INFERRED) and the lethal hit is assumed to count for `+0xfcf8` (3 s cap).
- Wall snap per pixel (the exe steps 16 px tiles via `0x823c2468`).

## Enemy checklist
Steps from METHOD.md "Enemy checklist" (CLAUDE.md rule 11): each step reverse engineered from the exe, ticked only when read and replicated; name what is still unread after the step.

- [x] 1. Routines table (every row has a status; 2026-11-02)
- [x] 2. Spawn: set.dat param `0x82368278` (wall snap behind the facing, +0xfd08 = facing), Init `0x823684b0` (19 nodes 8 px apart, node 12 = room / wander centre, no floor drop: the root is fixed on the wall), load `0x82368428` (parts 5 and 0, neck batch, texture `0x821e5144`); sound group: none beyond the SEs in step 9. Wall snap = the exe procedure (16 px steps + edge probes, built 2026-11-15)
- [x] 3. State machine: states 0..5 and every sub-step in "Think" above (picks, timers, tween lengths, turn limits read from the listings)
- [x] 4. Draw: head part at node 18 with the head angle, neck = 18 frame-5 quads rotated by the node angle, x mirrored by the facing (read from `0x8236c1d8`); **draw depth read 2026-11-15 (Opus)**: the head part is layer 5 at depth base (`0x829213b0`) - z + id x 0.001 (z = lane 2 = amp A x cos(phase A); base + 1.8 in state 4), the neck batch one packet in layer 5 at base + id x 0.001 (`0x8236c058`, submitted after the head, so it wins a tie): the head is in front of the neck only while z < 0 or in state 4; the 18 quads are drawn in the order `+0xfd10` = node indices sorted by z (lane 2 of position + displacement; the neck vectors carry z like x / y), largest first, every frame except state 4 (`0x82369d90`, plain index order there). Godot `zdisp` / `zhist` (z through the same delayed-velocity chain), `_depth_order`, `white_dragon_test`
- [x] 5. Boxes (2026-11-02, `0x823690c0` re-read): base rule `0x82245af8` for the head, then if the neck part's boxes exist, every node n = 0, 2, .., 16 whose (n >> 1) parity equals `+0xfd0c` (flipped every call) registers the 16 x 16 frame-6..8 box (centred on the node, OPD box = whole frame) with flags 0x40000001 and power int(ATK x 0.5). Godot `neck_boxes` = that (power not truncated to int: sub-1-point difference)
- [x] 6. Shots and child objects: only the breath spray (emitter 0x8249a4c8); **not breakable** (flags without bit 8; "Shots")
- [x] 7. Effects: breath spray particles (EnemySpray), death node explosions `0x8236bf18` (EFFECTS.md), flung head; all free themselves (test)
- [x] 8. Hit and death: part-contact hook vt+0xa4 `0x823694e8` (SE 0x72, +0xfcf8 += 1 per terrain contact of a flung head piece; built 2026-12-04 as the part-contact hook of the head slot, PH-2), OnDeath `0x82369488` (emitter off, +0xfcec = 1), death state 5 read and built; the head fling read 2026-11-09 (`0x8236a858` listing `0x8236abbc..0x8236ac30`: every part of the head frame `+0xf8[1]` goes through `0x82247d00(spin frand(-2 pi, 2 pi) (`0x828f7200`), restitution 0.6 (`0x821c5144`), launch vector (0, -150) (`0x821f93e0`))`: straight up at 150 px/s; the integrator gravity `+0xf354` is never written by this class (INFERRED: the object is allocated zeroed, so no gravity); built as one afterimage piece (parts spin separately in the exe)
- [x] 9. Sounds: SE 0x72 hit, 0x73 breath start, 0x38 each death explosion, 0x6c spray (emitter, boosk.md); no other SE call in the class range (grep of the decompile)
- [x] 10. Docs: values tagged here; INFERRED items have roadmap lines in M4/ENEMY_ROUTINES.md "White Dragon"
- [x] 11. Render `godot/tests/tools/wdrag_render.gd` (idle, breath / lunge frames, both facings, death + 5 s; nothing left) looked at 2026-11-02; effects-free-themselves test is in `white_dragon_test`
- [x] 12. Tests pass (`white_dragon_test` 19 PASS)
- [x] 13. Terrain and base hooks (RE 2026-12-04, Opus, [ENEMY_AI](../ENEMY_AI.md) base terrain table: no probe registration, no flag store; the root is fixed on the wall by the wall snap `0x82368278` (`_snap_to_wall`, built), no drop; vt+0xa4 `0x823694e8` built (PH-2): nothing to change)
- [ ] 14. PS3 demo pass: used the demo for this item’s unfinished / INFERRED parts, or said why it is not plausible (CLAUDE.md rule 3, roadmap M8)
- Breath sound (2026-10-31, boosk.md "Routines"): the spray emitter is kind 0 (r9 = 0 at `0x82368b38`), so it plays SE 0x6c `SE_EN_ARUTIBA_FIRE_BLAST` on its first update and every 100 frames (`0x8249a9f8`); built in `EnemySpray`.

## Routines (checklist, FAITHFUL (read + replicated, `white_dragon_test`) yet)
From `node tools/enemy_routines.mjs _scratch/rebuild/default.pe wdrag --doc <this doc> --godot godot/enemies/<dir>` (2026-10-31, citations taken before this section was added). Every row is still **FAITHFUL (read + replicated, `white_dragon_test`)**: set each to FAITHFUL (read + replicated + tested) / INFERRED (built, name the guessed part) / NOT BUILT (why), add the Godot function, and record what was tried in ENEMY_ROUTINES.md; done example: [dula00.md](dula00.md) "Routines". "- / -" = cited by neither this doc nor the Godot code: read those first. Shots / effects whose constructor is reached indirectly are missing from the child list: compare with the doc's shot / effect list and run the tool on their vtables.

Class: class `wdrag`, factory 0x82368228, ctor 0x82367ea8, vtable 0x821e5418 (44 slots; base 0x821e1500 = enemy base).

Vtable slots that differ from the base:

| slot | role | function | size | cited (doc / godot) | status |
|---|---|---|---|---|---|
| +0x0 | Destructor | 0x82368168 | 0xbc | doc / - | FAITHFUL (dtor frees the emitter and the batch; Godot `_exit_tree`) |
| +0x8 | Load (sprites, sound groups) | 0x82368428 | 0x88 | doc / - | FAITHFUL (parts 5 and 0 + neck batch; Godot: per-node frame-5 sprites) |
| +0x24 | Draw | 0x82368ea0 | 0x220 | doc / enemy_white_dragon._place | FAITHFUL (read + replicated, `white_dragon_test`) |
| +0x4c | Set.dat param | 0x82368278 | 0x1ac | doc / enemy_white_dragon._init_state enemy_white_dragon._snap_to_wall | CONFIRMED (16 px steps + edge_l / edge_r, built; per-pixel fallback only without a StageHit) |
| +0x68 | Init | 0x823684b0 | 0x514 | doc / enemy_white_dragon._init_state | FAITHFUL (read + replicated, `white_dragon_test`) |
| +0x6c | Aux update (shots, parts) | 0x823689c8 | 0x194 | doc / - | FAITHFUL (state 0 only: spray emitter 0x8249a4c8 created, spread 25 deg, range 130; Godot `_spray_on`; the +0xf378 flag copy of the head point is not used by any traced code) |
| +0x70 | Think | 0x82368b60 | 0x340 | doc / enemy_white_dragon | FAITHFUL (read + replicated, `white_dragon_test`) |
| +0x88 | OnDeath | 0x82369488 | 0x5c | doc / enemy_white_dragon._on_death | FAITHFUL (read + replicated, `white_dragon_test`) |
| +0x9c | Register boxes | 0x823690c0 | 0x3c4 | doc / enemy_white_dragon enemy_white_dragon.neck_boxes | FAITHFUL (read + replicated, `white_dragon_test`) |
| +0xa4 | slot a4 | 0x823694e8 | 0x60 | doc / enemy_white_dragon enemy_white_dragon._on_hit_alive | built 2026-12-04 (PH-2): `_on_part_contact` (SE 0x72 + `+0xfcf8` per head-piece terrain contact) |

Class-private functions reached from the slots (26; each to check):

| function | size | first reached from slot | calls private | cited (doc / godot) | status |
|---|---|---|---|---|---|
| 0x82368168 | 0xbc | +0x0 |  | doc / - | FAITHFUL (dtor frees the emitter and the batch; Godot `_exit_tree`) |
| 0x82368278 | 0x1ac | +0x4c |  | doc / enemy_white_dragon._init_state enemy_white_dragon._snap_to_wall | CONFIRMED (16 px steps + edge_l / edge_r, built; per-pixel fallback only without a StageHit) |
| 0x82368428 | 0x88 | +0x8 | 0x8236c058 | doc / - | FAITHFUL (72-vertex batch = 18 quads; Godot: 18 sprites) |
| 0x823684b0 | 0x514 | +0x68 |  | doc / enemy_white_dragon._init_state | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x823689c8 | 0x194 | +0x6c |  | doc / - | FAITHFUL (state 0 only: spray emitter 0x8249a4c8 created, spread 25 deg, range 130; Godot `_spray_on`; the +0xf378 flag copy of the head point is not used by any traced code) |
| 0x82368b60 | 0x340 | +0x70 | 0x8236a858 0x82369d90 0x8236ad18 0x823697a8 0x82369548 0x8236bcb8 ... | doc / enemy_white_dragon | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x82368ea0 | 0x220 | +0x24 | 0x8236c1d8 | doc / enemy_white_dragon._place, _depth_order | FAITHFUL (2026-11-15: head depth base - z, neck batch base, quads sorted by z) |
| 0x823690c0 | 0x3c4 | +0x9c |  | doc / enemy_white_dragon enemy_white_dragon.neck_boxes | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x82369488 | 0x5c | +0x88 |  | doc / enemy_white_dragon._on_death | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x823694e8 | 0x60 | +0xa4 |  | doc / enemy_white_dragon enemy_white_dragon._on_hit_alive | built 2026-12-04 (PH-2): `_on_part_contact` (SE 0x72 + `+0xfcf8` per head-piece terrain contact) |
| 0x82369548 | 0x260 | +0x70 | 0x8236ba48 | doc / enemy_white_dragon enemy_white_dragon._idle | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x823697a8 | 0x5e4 | +0x70 |  | doc / enemy_white_dragon enemy_white_dragon._breath | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x82369d90 | 0xac8 | +0x70 | 0x8236ba48 0x8236b2e0 0x8236b5d8 | doc / enemy_white_dragon enemy_white_dragon._lunge | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236a858 | 0x4c0 | +0x70 | 0x8236bf18 | doc / enemy_white_dragon enemy_white_dragon._death | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236ad18 | 0x5c8 | +0x70 | 0x8236c8d8 0x8236c838 | doc / enemy_white_dragon enemy_white_dragon._neck | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236b2e0 | 0x2f8 | +0x70 |  | doc / enemy_white_dragon._strike_step | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236b5d8 | 0x290 | +0x70 |  | doc / enemy_white_dragon enemy_white_dragon._strike_setup | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236ba48 | 0x1cc | +0x70 |  | doc / enemy_white_dragon enemy_white_dragon._wander_target | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236bcb8 | 0xac | +0x70 |  | doc / enemy_white_dragon._room_ok | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236bd68 | 0x1b0 | +0x70 |  | doc / enemy_white_dragon enemy_white_dragon.pick | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236bf18 | 0x13c | +0x70 |  | doc / enemy_white_dragon._death | FAITHFUL (read + replicated, `white_dragon_test`) |
| 0x8236c058 | 0x17c | +0x8 |  | doc / - | FAITHFUL (72-vertex batch = 18 quads; Godot: 18 sprites) |
| 0x8236c1d8 | 0x590 | +0x24 | 0x8236c768 | doc / enemy_white_dragon._fling_head enemy_white_dragon._place | FAITHFUL (screen-space helper of the neck batch; Godot draws in world space) |
| 0x8236c768 | 0xcc | +0x24 |  | - / - | FAITHFUL (screen-space helper of the neck batch; Godot draws in world space) |
| 0x8236c838 | 0x9c | +0x70 |  | - / - | FAITHFUL (bounds-checked node accessor, error path only) |
| 0x8236c8d8 | 0x2e8 | +0x70 |  | doc / enemy_white_dragon | FAITHFUL (read + replicated, `white_dragon_test`) |

Child objects (vtables constructed or referenced by the private code):

| vtable | how | ctor(s) | own slots | from | cited vtable; ctor (doc / godot) | status |
|---|---|---|---|---|---|---|
| 0x821e06a8 | ref | 0x822269f0 0x82227098 0x82754d88 | +0 0x82227098 | 0x8236c8d8 0x8236c838 | - / -; - / - | FAITHFUL (error-path exception object of 0x8236c838, no behaviour) |
| 0x821e0810 | ctor | 0x82228780 0x822d8398 0x82325a28 | +3c 0x8222a730 | 0x8236bf18 | - / -; - / enemy_white_dragon._death | FAITHFUL (death explosion emitter, `_explode` / FxBurst) |
| 0x821e10ac | ref | 0x82250650 0x82382ed8 0x823c6648 | +4 0x823c65b0, +c 0x82239208 | 0x823690c0 | - / -; - / - | FAITHFUL (hit-box objects registered by 0x823690c0 for the neck, Godot `neck_boxes`) |
| 0x821e10c0 | ref | 0x82382ed8 0x823c6648 0x8244b4a8 | +4 0x823c6610, +8 0x823c6648, +c 0x823c66d8, +10 0x823c67e8 | 0x823690c0 | - / -; - / - | FAITHFUL (hit-box objects registered by 0x823690c0 for the neck, Godot `neck_boxes`) |

## Bug 2026-11-02: head floated away from the neck after a lunge
Cause: lunge sub 6 restarted the head tween at the strike tip (head_world) while the nodes were reset to their rest line, so the head stayed ~60 px off the chain for good (the neck only moves by weight x head motion). The exe restarts the head tween at `+0xf960` (the coil point, oscillation folded in at sub 5, `f970` zeroed), not at the tip. Literal use of that leaves a 130 px gap, so the reset also seeds each node at weight x (head offset from its rest point) = the invariant the neck update maintains (INFERRED: the node position vectors the exe rewrites in that loop were not decoded; roadmap line). Regression: `tests/enemies/white_dragon_detach_test.gd` (head <-> node 17 gap < 40 px over 2400 frames, both facings; was 66-72).

## Aim point (homing target `+0xf37c`, Opus 2026-11-22)
- own (`+0xf378` = 1; Init `0x823684b0` seeds `+0xfa2c / +0xfa30`), updated by vt+0x6c `0x823689c8` (listing read 2026-11-22, CONFIRMED: lvsl 4 / lvsl 0 + vspltw splat the y / x lanes) = **(`+0xf960`.x + `+0xf970`.x, `+0xf960`.y + `+0xf970`.y)** = head base + oscillation = the head point the breath aims from (Godot `head_world()`); written every update while active, also while dying (the base update `0x82241300` runs vt+0x6c with no dead test); build AIM-7 (M2/22). Rule: M2/22 "EnemyAimPoint", FACTS "Enemy aim point".
