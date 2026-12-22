# White Dragon (soulset row 58, local 0x2b)

Kind: soul (RB familiar, class o0c 5: toggle). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 58: MP o2a **2 per second**, ATK o22 6 .. o24 48, cap o34 9, re-hit o2e 15 f, element o12 1 (0x20), knock o10 -200. Game text: "Summon a White Dragon.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-5**.

## Source: own class (not the enemy White Dragon)
RB driver (`SomaGuardian`, class 5 as the Bat / Ghost summons) -> dispatcher case 0x2b -> ctor `0x825525f0(obj 0x230 B, owner, cast point, facing flag, type, slot kind)`: shot base `0x82534a18(obj, "es02", owner, 0, 0x2b, 3, type)`, vtable `0x821f0d68` (slots up to +0x94; `0x821f0e00` is the next class). The enemy `wdrag` breathes with `0x8249a***`: nothing shared.

## Shape
A skull head (`+0x1a4 / +0x1a8`) and **16 bone segments** (`+0x1ac + 8i`, i = 0..15) laid on a **quadratic Bezier** `0x825c1e60(t, out, P0, P1, P2)` = (1 - t)^2 P0 + 2 t (1 - t) P1 + t^2 P2 that starts at Soma's body centre C (`+0x198`, refreshed every update from `0x82448730`). d = +1 facing right, -1 facing left (`+0x180` = owner DLL vt+0x288 != 0 = facing left, read in states 0 / 1).
- **Rest curve**: P0 = C, P1 = C + (**-64 d, -32**) (behind and above, `0x821d61ac` -64, `0x821f8d20` -32), P2 = C + (**0, -80**) (`0x821f8d30`). Head = B(t), segment i = B(t x i / 16) (`0x821d6564` = 1/16): segment 0 sits on C.

## Routines (vtable `0x821f0d68`)
| slot | address | what it does |
|---|---|---|
| ctor | `0x825525f0` | flags `+0x195` / `+0x196` = 0; `+0x174 / +0x178 / +0x17c` = 0; `+0x184` = +1 (-1 facing left); facing left byte `+0x180`; cast point kept `+0x198`; state `+0x1a0` = 0; t `+0x22c` = 0 |
| +0x08 start | `0x825526b0` | two **static-frame** parts of `p_es02` (`0x824838c8` = 0x48-byte static sprite `0x8223f810`): part 0 = **frame 0** (head), part 1 = **frame 5** (bone) |
| +0x24 draw | `0x82552d28` | (loaded or `+0x195`) part 1 drawn at each segment i = 0..15 with depth = its depth + 0.001 x i, layer 3; then part 0 at the head with depth + 0.016, layer 3 (head in front of the bones, later bones in front of earlier ones) |
| +0x60 activation | `0x825526f0` | `+0x195` = 1; facing right -> part 0 flip 2 (the head faces left by default) |
| +0x68 update | `0x82552728` | states below |
| +0x78 regions | `0x82552ee8` | attack only, below |

## Update `0x82552728`
- Owner lookup fails -> **state 4** (removed). Else C = owner body centre; in states 0 / 1 the facing byte follows the owner. In state 1: owner dead (DLL vt+0x9c) -> **state 3**; else owner DLL vt+0x1f0 (= dllSoma `+0x28d`, set to 1 when a **weapon attack** is accepted: attack states 0x17 / 0x18 / 0x19 with kind 0 / 1 incl. the no-swing weapons, `0x830a19f8` / `0x830aa868`; cleared at the end of the DLL update `0x830a4168`) -> **state 2**. Removal flag `+0x16d` (RB off / MP out) in state 1 -> state 3.
- **State 0 (rise)**: t += dt to **1.0** (1 s) -> state 1; rest curve.
- **State 1 (hover)**: rest curve at t = 1, then the sway `0x825534a8`: phase `+0x17c` += **4** dt; head.y += **8 sin(phase)**; segment i.y += 8 x (i / 16) x sin(phase - (16 - i) x **0.1**) (a wave running up the neck; segment 0 still; the loop also adds 0 to t `+0x22c` and writes 4 bytes past the object, harmless as compiled).
- **State 2 (bite)** `0x825539f8`: clock `+0x178` += dt; hit flag `+0x196` = 0, sprite flip by facing.
  - **clock < 0.5 s** (`0x82103838`): hit flag **1**; k = min(2 clock, 1); target curve P0 = C, P1 = k x (C + (0, -80)) + (1 - k) x (C + (64 d, -32)), **P2 = C + (80 d, 0)** (`0x821d64d0`: 80 px in front at the centre height); segment i and the head move toward B(i k / 16) / B(k) on that curve with weight k (per-update blend of the current point and the target, lanes partly lost in the decompile: see "Not read"); head frame = min(int(10 clock), **3**) (frames 0..3: the jaw opens over 0.3 s; part 0 vt+4).
  - **0.5 .. 1.5 s** (`0x821c67c8`): no hits; k' = max(0, 1 - (clock - 0.5)); back toward the rest curve (P1 = C + (-64 d, -32), P2 = C + (0, -80)) with weight from k'; head frame = clamp(int((1.5 - 2 clock) x 10), 0, 3) (`0x82103b00` = 10: the jaw closes between 0.6 and 0.75 s).
  - **>= 1.5 s**: facing value `+0x184` re-synced (flip), clock 0, **state 1** (an attack while the flag is still set bites again).
- **State 3 (return)**: t -= dt to 0 (rest curve), then **state 4** (removed next update).
- **Turning** `0x82553638` (every state but 2): when the facing changes, the turn clock `+0x174` runs; k = min(4 x clock, 1): the rest curve's P1 swings from the old side to the new one, P1 = k x (C + (-64 d, -32)) + (1 - k) x (C + (64 d, -32)) (d = the new facing), P2 = C + (0, -80); the head flips once k passes **0.25**; after **0.25 s** (`0x82103a2c`) the facing value `+0x184` takes the new sign (clock set 0.5, then 0 on the next steady update).

## Regions `0x82552ee8` (+0x78)
- Only in **state 2 with the hit flag** (the first 0.5 s of each bite).
- **Bones**: part 1's frame boxes (vt+0x84 box j of the bone frame, `0x82552ee8` loop) at every **odd** segment (i = 1, 3, .. 15: eight bones), unmirrored, room from the segment point.
- **Head**: part 0's current frame boxes (frames 0..3), x mirrored by d, at the head point.
- Flags `+0xb0`, power `+0x110`, re-hit `+0x114`. Pierces (no contact slot of its own).
- **Rule 9**: no HP, no hurt box, no flag 8: enemy attacks cannot break it; its boxes break breakable enemy shots.

## Damage
Power `0x82533878(0, 0x2b, owner, type)` = soul formula (6 .. 48); flags 0x80000002 | 0x20 | 0x20000 = **0x80020022**, knock **200**; re-hit 15 f.

## Read later (was "Not read"; both items read, see each)
- **Blend form of the bite** (state 2; read 2026-11-21, gap pass 2, CONFIRMED from the decompile of `0x825539f8`, the weights are splatted scalars, so the lanes that matter survive): every update (not dt-scaled), for the 16 neck points (`+0x1a4` + 8 + 8 i, i = 0..15) and the head (`+0x1a4`): **bite (clock < 0.5)**: point_i = **(1 - k) x point_i + k x B(i k / 16)**, head = (1 - k) x head + k x B(k) (k = min(2 clock, 1); curve `0x825c1e60` with P0 = C, P1 = k (C + (0, -80)) + (1 - k)(C + (64 d, -32)), P2 = C + (80 d, 0) as above; the per-point parameter is i x k x 0.0625, `0x821d6564`); **back (0.5 .. 1.5 s)**: point_i = **w x point_i + (1 - w) x B'(i / 16)**, head = w x head + (1 - w) x B'(1) with w = max(0, 1 - (clock - 0.5)) and the rest curve B' (P1 = C + (-64 d, -32), P2 = C + (0, -80)): the neck eases toward the curve, slowly at first (w near 1) and fully by 1.5 s. Build: SO-G16. **Built 2026-11-21 (SO-G16, `soma_souls_g7_test`).**
- **Frame order of the trigger (read 2026-11-22, souls pass 7, CONFIRMED)**: dllSoma sets `+0x28d` in its state machine **vt+0xc** (`0x830a11b8` -> `0x830a42e8`: state Enter / Update objects, e.g. `0x830a15d8` -> `0x830a19f8`), which the host runs from player vt+0x14 `0x824470b8` -> `0x82447d40`; it clears it in **vt+0x8** `0x830a4168` (anim step + per-frame flags), which the host runs from player vt+0x10 `0x82446ad8` (after DLL vt+0x1c). Frame phases (FACTS "Frame phase order"): all vt+0x10, then all vt+0x14 (UpdateSerial), then every tick vt+0x1c (PostUpdate); the dragon reads the flag in its vt+0x68 `0x82552728`, called by its tick `0x824823a0`. So the flag is set in UpdateSerial, seen by the dragon in the same frame's PostUpdate and cleared in the next frame's UpdateSerial: **every accepted weapon attack bites exactly once, in its own frame** (as built).

- **Candle contact (2026-11-23, CONFIRMED)**: nothing: it flies on (shot base contact `0x82534be0` -> `+0x94` = blr `0x825f4170`). Godot: CC-SO-6; [shared/subweapon-shot.md](../shared/subweapon-shot.md) 3 "Candle contact, every player shot".

The [three-peer regression](../../SURVIVAL.md#dragon-guardian-bites) follows the owner swing through the replayed bite to victim HP and the 15-frame cooldown.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: ctor `0x825525f0`, start `0x825526b0`, activation `0x825526f0`, update `0x82552728`, sway `0x825534a8`, turn `0x82553638`, bite `0x825539f8`, draw `0x82552d28`, regions `0x82552ee8`, curve `0x825c1e60` (built 2026-11-21: SO-B2-5, soma_souls_b2_test).
- [x] 2. Costs and gates: RB toggle, 2 MP per second (`SomaGuardian` class 5); level 1..9.
- [x] 3. Cast state: none of its own; bites when Soma's weapon attack starts.
- [x] 4. Spawn: one dragon rooted at Soma's body centre, rises along the rest curve in 1 s.
- [x] 5. Object state machine: states 0..4, sway, turn and bite timings read; the bite's per-update blend read 2026-11-21 (gap pass 2, above; SO-G16).
- [x] 6. Boxes: bone frame boxes on the 8 odd segments + mirrored head frame boxes, first 0.5 s of a bite only.
- [x] 7. Damage: soul row 58 (6 .. 48), flags 0x80020022 knock 200, re-hit 15 f.
- [x] 8. Effects and draw: p_es02 frame 5 x 16 bones + head frames 0..3, layer 3, depth stepping 0.001, flip 2 facing right.
- [x] 9. Sounds: none in the class (no SE call in any slot).
- [x] 10. Edge cases: owner gone -> removed at once; owner dead -> returns (1 s) and is removed; RB off mid-bite: the removal flag only acts in state 1 (the bite finishes first); co-op: one per player.
- [x] 11. Docs: FACTS "White Dragon soul" line (2026-11-21); build item SO-B2-5; roadmap line for the bite blend lanes.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-5): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_render.gd` looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (every value CONFIRMED from the exe / DLL; the only INFERRED line is a cost cross-check, not a shipped value)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees: PS3 `CShot_WhiteDragon` (a `CShot_PlayerShot` subclass, separate from the enemy `WhiteDragon`, matching the doc's 'own class, nothing shared with enemy wdrag') own overrides: `Initialize`, `PostInitLoading`, `UpdateSerial` (= the state machine / Bezier update), `UpdateParallel`, `Draw` (skull head + 16 bone segments), `SetAttackCollision` (= the moving hit boxes along the curve), `OnShieldHitCallback`; remaining slots inherited from `CShot_PlayerShot` / `Shot`. Matches the shipped structure (draw and hit-region overrides, no extra child object). No mismatch (see enemies/wdrag.md (enemy `WhiteDragon` is a different class, as the doc says); vtable map + method names, no Ghidra)
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: names only (the PS3 class and override names above); no data / shader in this class
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle, no INFERRED item open; name-level matches stay INFERRED and the Xenon values stay CONFIRMED [name-only pairing, no value depends; closed for C.3]
