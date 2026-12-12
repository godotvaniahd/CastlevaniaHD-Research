# Medusa Head (soulset row 62, local 0x2f)

Kind: soul (RB hold in the air, class o0c 10). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_named.json` id 62: MP o2a **10 per second**, ATK 0, cap 1, re-hit 10 f. Game text: "Gain the ability to hover in one location.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe unless tagged. Build item: soma.md "Sonnet fix list (souls batch 2, 2026-11-21)" **SO-B2-7**. The DLC soul R. Medusa (local 0x43, MP 8 per second) takes the same path ([r-medusa.md](r-medusa.md)).

## Source: dllSoma state 0x26 only
No dispatcher case (jump table entry 0x2f returns 0) and no DLC shot registry entry: there is **no object**. The guardian driver ignores class 10. Everything is in dllSoma.

## Entry gate `0x830a3060` (shared with Final Guard, final-guard.md)
- Called from the idle / walk / air state updates when no request is pending and `P+0x22c` == 1; not a skeleton (vt+0xa8), `P+0x254` != 0, RB slot kind `P+0x2f4` == 6.
- RB soul `P+0x2f8` == **0x2f** (Medusa Head) or **0x43** (R. Medusa) and motion mode `P+0x134` **2 or 3** (in the air) -> state 0x26.
- cost = `P+0x2fc` (10, or 8 for R. Medusa) x dt; MP >= max(cost, **1.0**) and **RB held** (pad word bit 8). The current state's exit (vt+0x10) runs only when no attack is in progress (`P+0x25c` != 6 and `P+0x260` == 6 means a new attack is queued with none running): **an attack already running (a B soul cast, a weapon swing in the air) carries on into the hover**. Then ChangeState(0x26), MP -= cost.

## State 0x26 (dllSoma Enter `0x830a2ce0` (listing), Update `0x830a2d10`, Exit `0x830a2b60` (listing))
- **Enter**: motion mode `P+0x134` = **3**; velocity and accel (`+0x150..+0x15c`) = 0: Soma **stops dead in the air** (no gravity in mode 3).
- **Update**: hurt check first (`0x830ab1b0`: a hit flinches him out of the hover as in any state). A new attack request (`P+0x25c` != 6) is moved to `P+0x260` and its handler (the attack sub-object `P+0xc0`) is started; with no attack running (`P+0x260` == 6) the pose is anim **0x22** (hover pose); with one running its update runs and the state returns while the attack anim plays. Then each frame (`P+0x22c` == 1): RB released, MP < cost x dt, or the RB soul is no longer 0x2f / 0x43 -> ChangeState(**0xf**) (fall); else MP -= cost x dt.
- **Exit**: a running attack's end slot (vt+8 of `P+0xc0`) is called.
- So Medusa Head = hover in place for as long as RB is held and MP lasts, **attacking freely** (weapon and B souls) while hovering; no movement input in the state.

## Rule 9 / boxes / damage
No object, no region, no damage: nothing to break. Soma's own hurt box stays as usual.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: gate `0x830a3060`, state 0x26 Enter `0x830a2ce0`, Update `0x830a2d10`, Exit `0x830a2b60` (built 2026-11-21: SO-B2-7, soma_souls_b2_test).
- [x] 2. Costs and gates: 10 MP per second while RB is held (R. Medusa 8), min 1 MP; air only (mode 2 / 3); not as a skeleton.
- [x] 3. Cast state: DLL state 0x26, anim 0x22 when idle, motion mode 3 (hover, velocity 0); attacks run inside the state; ends to 0xf (fall).
- [x] 4. Spawn: none (no object).
- [x] 5. Object state machine: none; the hover holds position exactly.
- [x] 6. Boxes: none.
- [x] 7. Damage: none.
- [x] 8. Effects and draw: anim 0x22 only (no effect object).
- [x] 9. Sounds: none in the state.
- [x] 10. Edge cases: a hit ends the hover (hurt state); MP out -> fall; switching the RB soul -> fall; co-op per player.
- [x] 11. Docs: FACTS "Medusa Head soul" line; build item SO-B2-7.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-7): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_state_render.gd` (hover pose, both facings) looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (the INFERRED heading only records `RangeSoma2.cs` has `lvlMedusahead` and no hover code to compare)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): NO-TWIN: no PS3 shot class; a hover state of the player DLL (dllSoma state 0x26, no object, no region, no damage), values Xenon-CONFIRMED. Grepped `all_symbols.tsv` for Hover / Levitat / MedusaHead (no hit) and `vtables.tsv`: the only Medusa classes are the enemies `Medusa` / `MedusaGenerator`, `DLL_FCmedusa` and `Shot_Dll_SoulFCmedusa` (a Famicom enemy shot), none the player's hover.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: nothing player-side to read; the PS3 player DLL is not in the vtable map for this state.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing to settle: no INFERRED item.
