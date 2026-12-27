# drawBridge

Class index 45, create `0x823afe58` (0x104 bytes), vtable `0x821e79b0` (exe 0.0.2.4). Load `0x823affc0` (20 x `data/gimmick/bridge/p_bridge.opd` parts), collider `0x823b0048` (+ shape `0x823b0f48`), update `0x823b0188`, draw `0x823b0530`, message `0x823b0d80`, done-notify `0x823b0ea8`. CONFIRMED unless tagged.

## Placement and links
- No params; x/y unused: **hinge hard-coded at (0x567, 0x4a8) = (1383, 1192)** (room lookup and sounds). Only fits chapter 1.
- Chapter 1: `switch` 55 at (1488,1152) (p1 0 = reusable, w 48, h 64) -> `+drawBridge` 56.

## Behaviour
- Raise amount +0xec: 1 = up (closed), 0 = down (walkable). **Starts raised** (ctor: +0xec = 1, state value +0xf0 = 2).
- Collider: one solid (type 3) rotated box built from angle = +0xec x pi/2 around the hinge (`0x823b0f48`), so the deck is solid at every angle.
- Message 0x209 or 0x20a (any byte) while idle (+0xf4 = 0): request = the other end (2 -> 1, else 2), sender kept (+0xf8).
- **Lower** (raised -> down): state 3, 0.4 s: amount = 0.977 + 0.023 x (1 - t) (small release jerk); state 4: 0.05 s pause, then `SE_GM_HANEBASHI_FALL` (0xfc); state 5, 0.6 s: amount = 0.977 x cos(t x pi/2) (falls faster and faster); end: `SE_GM_HANEBASHI_CHAKUTI` (0xfb); state 6, 0.25 s bounce: amount = 0.08 x triangle(t) (peak 0.04 at mid, RE 2026-11-15); done: value 1, message 0x20c to the switch.
- **Raise** (down -> up): state 2, 1.3 s (t x 0.769), amount = t, sound 0xfc (loop handle, stopped at the end); done: value 2, message 0x20c to the switch.
- 0x20b is sent to the switch when a move starts (if a sender is known).

## Player view (INFERRED; V to confirm)
The bridge hangs up; using the switch drops it with a thud and a small bounce in about 1.1 s; using it again lifts it in 1.3 s.

## Co-op
- Switch messages replicated (switch side); animation runs per peer.

## RE (Opus, 2026-11-15, gimmick checklist)
CONFIRMED from `re/xe_decompiled.c` and the listing (exe 0.0.2.4); the notes above checked (state timings 0.4 / 0.05 / 0.6 / 0.25 / 1.3 s and the amounts are right).

| slot | routine | what it does | Godot | status |
|---|---|---|---|---|
| +0x00 | dtor `0x823aff10` | base | node free | FAITHFUL |
| +0x08 | Load `0x823affc0` | 20 instances of `p_bridge.opd` (deck, hinge cap, pulley, 17 chain links) | `build` (20 parts) | FAITHFUL (fix 4 done) |
| +0x0c | Unload `0x823afff8` | frees the room object | - | FAITHFUL |
| +0x10 | region slot `0x823b0048` | once: one **kind 3 (solid)** quad room object (shape class `0x821e1948`) in the room at the hinge (0x567, 0x4a8); every frame the quad is rebuilt (`0x823b0f48`) and enabled by vt+0x4c | `contains` / `rect` | FAITHFUL after fix 6 (corners read 2026-11-16) |
| +0x1c | Update `0x823b0188` | state 0: load step `0x823b0dd0` (layers / depths), Init vt+0x60, -> 1; states 1..6 below | `step` | FAITHFUL (fix 2, 3 done) |
| +0x24 | Draw `0x823b0530` | deck, hinge cap, pulley, chain (below) | `_apply` (deck, cap, pulley, chain) | FAITHFUL (fix 4 done) |
| +0x40 | message `0x823b0d80` | 0x209 or 0x20a (any byte) while no request (`+0xf4` == 0): sender -> `+0xf8`, request `+0xf4` = 1 when at the top (`+0xf0` == 2), else 2; else base | `message` | FAITHFUL |
| +0x30 / +0x44 / +0x48 | stub `0x825f4170` | no hit reaction, no online slot, no Init params | - | n/a |
| - | done-notify `0x823b0ea8` | request cleared; 0x20c to the sender (if any), sender cleared | `_done` (signal `finished`) | FAITHFUL (fix 3 done) |

**Ctor** (`0x823afe58`, 0x104 bytes): amount `+0xec` = 1.0 (raised), `+0xf0` = 2 (at the top), request / sender 0, flag `+0xc` bit 1 cleared. No set.dat params; the hinge is the literal (0x567, 0x4a8) = (1383, 1192) in the region slot, the draw and every sound.

**Update** (state `+0xe4`, timer `+0xe8`): **1** idle: amount = 1 at the top, 0 at the bottom; when a request differs from `+0xf0`: timer 0, state 3 (lower) from the top, else state 2 (raise) with the loop SE **0xfc** started at the hinge (handle `+0x100`); then 0x20b to the sender (if known). **2** raise: amount = t / 1.3 (`0x821dfcc0` = 0.769); at 1: loop SE stopped, done-notify, `+0xf0` = 2, state 1. **3** 0.4 s (`0x821d4ac4` = 2.5): amount = 0.977 + 0.023 (1 - t / 0.4). **4** 0.05 s (`0x821bfa40`), then SE **0xfc** (handle). **5** 0.6 s (`0x821df980` = 1.667): amount = 0.977 x sin(pi/2 x f + pi/2) = 0.977 cos(f pi/2); at 1: loop SE stopped, SE **0xfb** at the hinge, state 6. **6** 0.25 s (x 4): amount = 0.08 x (f <= 0.5 ? f : 1 - f) (peak 0.04 at the middle; the doc's "up to 0.08" is the factor); at 1: done-notify, `+0xf0` = 1, state 1.

**Collider shape** (`0x823b0f48`): a = amount x pi/2; tip T = (1383 - 96 cos a, 1192 - 96 sin a) (`0x821d0cc4` = 96: **the deck is 96 px long**, not 120); the quad is built on the unit axis n = normalize(T - H) (`0x82454930`) and p = (-n.y, n.x) (the `vslw` sign mask flips n.y): **c0 = H + 122 n + 8 p, c1 = H + 122 n - 4 p, c2 = H - 10 n - 4 p, c3 = H - 10 n + 8 p** (written to `+0x08 / +0x10 / +0x18 / +0x20` of the shape; add `0x824d3cb8`, sub `0x82340028`; constants `0x821f9100` = 122, `0x821f8980` = 8, `0x821f8ae0` = 4, `0x821f89d0` = 10, all splats; also scalars at `0x821d5374..7c`). CONFIRMED from the listing with the `vmx128.mjs` overlay (Opus 2026-11-16). So the solid deck reaches **122 px** from the hinge (26 px past the 96 px picture tip), 10 px behind the hinge, and is **12 px thick, 8 px on the p side** (lowered, a = 0: n = (-1, 0), p = (0, -1): x 1261..1393, y 1184..1196, top 8 px above the hinge line; this covers the stage gap from x 1264). Correction: the batch 3 note "lanes 864/864/122/122 and 4/4/64/64" was a misread of the decompile's lane names (the 864 / 1383 / 1192 splats are the hinge, 122 / 4 are the extents).

**Load step** (`0x823b0dd0`): every instance **layer 3**; depths (static initialiser `0x827f8e18..0x827f8ee8`): deck 5131.072, hinge cap 5196.608, pulley 5196.608; chain links alternate 5065.536 (even) / 5000 (odd). All below the players (15000 + slot) and enemies (10000): the bridge draws **behind** everyone.

**Draw** (`0x823b0530`, while vt+0x4c and vt+0x54): instance 0 frame 0 (deck) at the hinge, rotation `+0x38` = -(amount x pi/2) (y-up render space = clockwise on screen: raised points up); instance 1 **frame 4** (hinge cap) at the hinge, no rotation; instance 2 **frame 1** (pulley) at (0x58f, 0x41e) = (1423, 1054); the **chain**: from the tip T toward A = (1399, 1078), then from A toward B = (1423, 1054), one link every 11.3137 px (`0x821d5370` = 8 sqrt 2) along each segment while length remains, at most 17 links in all (instances 3..19), link i = frame **2 + (i & 1)** at the link point **truncated to whole pixels** (`(int)` before `0x823d2648`), rotation -(atan2 of the segment + pi/4) (`0x821d536c` = 0.7854, `0x825c0408` = atan2). Godot draws all of it (2026-11-15, fix 4): the 17-link pool, deck, cap, pulley in one layer-3 z with child order = depth order.

**Chain walk** (`0x823b0530`, read 2026-11-16): segment 1 starts at T, direction normalize(A - T), distance d = 0 (`0x821030c4`); while d < |A - T| and fewer than 17 links: link at the current point P, P += dir x 8 sqrt 2, d += 8 sqrt 2. **Segment 2 starts at the point P where segment 1 stopped (past A, not A itself)**: direction normalize(B - P), length |B - P|, d reset to 0, same step, the link index (frame parity) continues, stop at 17 links in all. Link rotation per segment: -(atan2(dir.y, dir.x) + pi/4). CONFIRMED.

**Sounds**: 0xfc `SE_GM_HANEBASHI_FALL` as a loop during the raise and during the fall (stopped at each end), 0xfb `SE_GM_HANEBASHI_CHAKUTI` on the landing; all at the hinge.

**Interaction**: only the parent lever's 0x209 / 0x20a; a request while moving is ignored; the lever is locked by 0x20b at the start and unlocked by 0x20c at the end (lever.gd `lock` / `unlock`). Riders: the deck is a solid room object, so a player standing on it is carried by the 0x204 / 0x205 rider path only if the class handles 0x204 (it does not: the message handler passes everything but 0x209 / 0x20a to the base) = **no rider carry**: players on a moving deck are pushed by the solid quad only (Godot matches).

**Hit and break (rule 9)**: not breakable: no hit region, no HP, vt+0x30 stub. **Effects**: none. **Save / online**: nothing saved; no online slot (the lever relays its message).

### Open (roadmap M4/09)
- None (collider corners and the chain walk read 2026-11-16, see "Collider shape" and "Chain walk").

### Godot fix list (Sonnet; `godot/gimmicks/gimmick_draw_bridge.gd`, test `tests/gimmicks/draw_bridge_test.gd`) — DONE 2026-11-15 (1-5); the 10 px end term and the chain walk were read 2026-11-16 (fix list 2, built)
1. Deck length 96 (`LEN`), half thickness 8 (superseded by fix 6: the exe quad, 10 px behind the hinge, 122 ahead, +8 / -4 across).
2. Bounce: amount = 0.08 x tri(f) with tri peaking at 0.5 (today 0.08 x (1 - |2f - 1|) = twice the exe height: use 0.08 x (f <= 0.5 ? f : 1 - f)).
3. Lever lock: 0x20b (`lock()`) at the move start and 0x20c (`unlock()`) at the end to the lever that sent the message (keep the sender); SE 0xfc loop during raise / fall (stop at the ends), 0xfb on landing, at the hinge.
4. Draw: hinge cap frame 4 at the hinge, pulley frame 1 at (1423, 1054), chain links (frames 2 / 3 alternating) along T -> (1399, 1078) -> (1423, 1054) every 8 sqrt 2 px, max 17, rotated by -(atan2 + pi/4); all layer 3 with the depths above via `DrawOrder.layer_depth` (behind the players).
5. Test + render: request ignored while moving, lock / unlock pair, bounce peak 0.04, collider tip at 96 px for amount 0 / 1, link count for both ends; render raised, falling, landed (chain visible).

### Godot fix list 2 (Sonnet, Opus read 2026-11-16)
6. Collider = the exe quad: `contains(p)`: u = (p - H) . n with n = (-cos a, -sin a), w = (p - H) . p_axis with p_axis = (-n.y, n.x) = (sin a, -cos a); solid when -10 <= u <= 122 and -4 <= w <= 8 (drop `END_TERM` / symmetric `HALF_T`; constants `0x821f9100` 122, `0x821f89d0` 10, `0x821f8980` 8, `0x821f8ae0` 4); `rect()` = AABB of the four corners. Test: lowered (amount 0) the box spans x 1261..1393, y 1184..1196 (the stage gap from x 1264 is closed); raised (amount 1: n = (0, -1), p_axis = (1, 0)) x 1379..1391, y 1070..1202.
7. Chain walk: segment 2 starts at the point where segment 1 stopped (P after the last step, past A), direction normalize(B - P), length |B - P|, d from 0; link points truncated to whole pixels (`int()`); rotation per segment unchanged. Test: the first link of segment 2 sits on the T -> A line extended, not on A.

### Reads of 2026-12-06 (Opus, gimmick INFERRED batch)
- **10 px end term** (CONFIRMED 2026-11-16, see "Collider shape"; the INFERRED lines were stale): `0x821f89d0` = 10 is the extent **behind the hinge** (c2 / c3 = H - 10 n), not a term at both ends; the tip end reaches 122 (`0x821f9100`). Built (fix 6, `AHEAD` / `corners()`).
- **Chain link walk** (CONFIRMED, re-checked in the decompile of `0x823b0530`): per segment `d = 0`; loop: **break when |segment| <= d**, draw link `i` (frame `(i & 1) | 2`, rotation -(atan2 + pi/4), point truncated by `(int)`), P += dir x 8 sqrt 2 (`0x824d3cb8`), d += 8 sqrt 2 (`0x821d5370`); the instance index runs 3..19 across both segments (`v` 0xc..0x4c step 4 = 17 links in all). So the link **at the segment start is drawn** (T for segment 1, the overshoot point for segment 2). Built (fix 7).

### Godot fix list 3 (BUILT 2026-12-06, godot 0d9aa9d; Sonnet, comments only; Opus read 2026-12-06)
8. `godot/godot/gimmicks/gimmick_draw_bridge.gd`: the header lines 3-4 ("widened by 8 px to each side ... INFERRED: the quad corner order is not decoded, the 10 px term is applied along the axis at both ends") and the chain comment lines 174-175 ("the link at the segment start included, INFERRED") are stale: replace with "corners c0..c3 = H + 122 n + 8 p, H + 122 n - 4 p, H - 10 n - 4 p, H - 10 n + 8 p (0x823b0f48, CONFIRMED)" and "the link at each segment start is drawn (0x823b0530: break when |segment| <= d before the draw, CONFIRMED 2026-12-06)". No behaviour change, no test change.

## Gimmick checklist
Steps from METHOD.md "Gimmick / level object checklist" (V 2026-11-01, roadmap M4/09): each step read from the exe, none guessed; ticked only as far as it was read, name what is still unread after the step.

- [x] 1. Routines table (2026-11-15): every vtable routine of the class and its child objects, each FAITHFUL / INFERRED / NOT BUILT with its Godot function
- [x] 2. Spawn and data (2026-11-15: no params, hinge literal, starts raised; built): set.dat fields (type, p1..p3, pairs / links), Init, facing, mode filter (N / H / S), what each param value does
- [x] 3. State machine (read 2026-11-15; 10 px term = behind-hinge extent of the collider, read 2026-11-16, re-checked 2026-12-06; built, fix 2, 3): every state, timings, speeds, triggers, messages sent and received (switch -> gate links)
- [x] 4. Collision (read 2026-11-15; corners read 2026-11-16 (+122 / -10 along the axis, +8 / -4 across); built, fix 6): solid / one-way / mover boxes, flags, room registration, what it blocks and for whom (players, enemies, shots)
- [x] 5. Interaction (read 2026-11-15: lever only, no rider carry; lock built, fix 3): what activates it (stand, attack, kick, item, enemy, message), re-trigger and reset rules, N-player / co-op behaviour
- [x] 6. Hit and break (2026-11-15: not breakable; nothing to build): breakable yes / no (CLAUDE.md rule 9), HP, break states, drops, reaction to each attack type
- [x] 7. Effects (2026-11-15: none): every emitter / particle / palette effect with the exe values; each frees itself
- [x] 8. Draw (read 2026-11-15; chain walk re-checked 2026-12-06; built, fix 4; chain walk read 2026-11-16: link at the start included CONFIRMED, segment 2 starts at the overshoot point, whole-pixel link points: built, fix 7): parts, pivots, z order, animation ids, both facings
- [x] 9. Sounds (read 2026-11-15; built, fix 3): every SE with its trigger
- [x] 10. Save / persistence (2026-11-15: none, no online slot): what survives a room change, death or restart; what is synced online
- [x] 11. Docs (2026-11-15: RE section, FACTS line, roadmap build line): values tagged and in FACTS.md; no INFERRED value without a roadmap line
- [x] 12. Render + test (fix 5; `tests/gimmicks/draw_bridge_test.gd`, `tests/tools/draw_bridge_render.gd`): a render of every state, a test per rule, effects free themselves when the object is removed
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped:
    - "Player view (INFERRED; V to confirm)": the bridge hangs up, the switch drops it with a thud and a small bounce in about 1.1 s, a second use lifts it in 1.3 s. This is only the prose summary of the CONFIRMED timings (0.4 / 0.05 / 0.6 / 0.25 s lower, 1.3 s raise); shipped `gimmick_draw_bridge.gd` uses the read values.
    - Co-op: "animation runs per peer" (the switch messages are replicated on the switch side): shipped as is, no bridge relay.
    - (The 10 px end term and the chain-link-at-segment-start INFERRED notes were stale; CONFIRMED 2026-11-16 / 2026-12-06 and built, fix 6 / 7 / 8. No `INFERRED` items.)
  - [x] b. Shipped behaviour cross-checked against the PS3 class: **agrees, no mismatch.**
    - PS3 twin: **`Gimic::DrawBridge`**. Own overrides: Initialize 3, Terminate 4, PreUpdate 5, PostUpdate 8, Draw 10, ReceiveMessage 17, SetParameter 19. Slot map (PS3 slot N = Xenon slot N - 1, dtor shift as in PushBox.md): Initialize 3 = +0x08 Load, Terminate 4 = +0x0c Unload, PreUpdate 5 = +0x10, UpdateSerial 6 = +0x14, PostUpdate 8 = +0x1c Update, Draw 10 = +0x24, ReceiveMessage 17 = +0x40, SetParameter 19 = +0x48 Init, NetReceiveMessage 30 = +0x74. That is Xenon +0x08 Load (20 `p_bridge.opd` parts, PS3 `initOpdSetting` 1084 B), +0x0c Unload, **+0x10 region slot = PreUpdate** (kind-3 solid quad; PS3 `setQuad(Hit::HitQuad&)` 1500 B = shape `0x823b0f48`), +0x1c Update, +0x24 Draw, +0x40 message (0x209 / 0x20a). **SetParameter is a 4-byte stub on PS3** (`0x00321418`, size 4) = the Xenon stub `0x825f4170` ("no Init params"), agreeing. No UpdateSerial / NetReceiveMessage = no move slot, no online slot (agrees).
    - Helpers match the doc: `setValue(unsigned)` (52 B) / `isChangeStatus` (48 B) = value 1 / 2 and the idle gate `+0xf4`; `lockActionObject` / `unlockActionObject` = 0x20b / 0x20c to the switch; `stopLoopSE` = the 0xfc loop stop. No child or effect class (sounds only).
  - [x] c. More the demo can give for this file: names only. `setQuad` (`0x0038bf54`) is a named cross-check of the quad corner order `0x823b0f48` (already CONFIRMED); `initOpdSetting` of the part list. No shader or compiled data.
  - [x] d. Settled here: no INFERRED exe value remains. The player-view prose and the per-peer animation are descriptions, not values; the demo cannot add to them (PS3 has no net override either, agreeing with Xenon having no online slot). Nothing to promote in FACTS.md.

Read against the original side by side 2026-12-27 (M8/06): update `0x823b0188` (all eight states, sounds 0xfc / 0xfb at the hinge), draw `0x823b0530`, region slot `0x823b0048` in raw code: same as ours.
