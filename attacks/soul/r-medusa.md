# R. Medusa (soulset DLC row 7, local 0x43)

Kind: soul (RB hold in the air, class o0c 10; DLC package 4). Used by: [Soma](../../characters/soma.md). Data row: `assets/json/soulset_dlc_named.json` id 7: MP o2a **8 per second**, ATK 0, cap o34 9, re-hit 0. Game text: "Gain the ability to hover in one location.". **Opus pass 2026-11-21 (souls batch 2)**: CONFIRMED from the exe. Build item: SO-B2-7 (shared with Medusa Head).

## Source
Same as [Medusa Head](medusa-head.md): no dispatcher case, no DLC shot registry entry (the registry has no row for local 0x43); dllSoma's RB gate `0x830a3060` accepts RB soul `P+0x2f8` == 0x2f **or 0x43** with motion mode 2 / 3 and enters state 0x26 (hover, velocity 0, attacks allowed, MP drain `P+0x2fc` x dt = 8 x dt while RB is held, fall state 0xf on release / MP out / soul change). The level (cap 9) changes nothing in the state: it only reads the MP cost. The only difference to Medusa Head is the cost (8 instead of 10 MP per second).

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: as Medusa Head (gate `0x830a3060`, state 0x26 `0x830a2ce0` / `0x830a2d10` / `0x830a2b60`) (built 2026-11-21: SO-B2-7, soma_souls_b2_test).
- [x] 2. Costs and gates: 8 MP per second while RB is held, min 1 MP; air only; not as a skeleton.
- [x] 3. Cast state: DLL state 0x26 (hover, anim 0x22 when idle).
- [x] 4. Spawn: none.
- [x] 5. Object state machine: none.
- [x] 6. Boxes: none.
- [x] 7. Damage: none.
- [x] 8. Effects and draw: anim 0x22 only.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: as Medusa Head.
- [x] 11. Docs: FACTS "Medusa Head soul" line covers 0x43; build item SO-B2-7.
- [x] 12. Render + test: built 2026-11-21 (SO-B2-7): test `soma_souls_b2_test`, free test: none separate (inline free checks in the test; the render's 5 s empty world leaves 0 nodes), render `soma_souls_b2_state_render.gd` (hover pose, both facings) looked at 2026-11-21 (both facings).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; NO-TWIN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped: no INFERRED/INFERRED item open (grep INFERRED|INFERRED|GAP|by eye finds none; shipped values read from the Xenon DLL / soul tables)
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix: NO-TWIN: no PS3 shot class; hover state on the player (RB hold, MP drain per second), no DLC shot registry row, value Xenon-CONFIRMED; grepped vtables.tsv for Medusa / hover shot classes: only `Shot_Dll_SoulFCmedusa` (the Queen Medusa soul, a different soul) exists
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why: none: no PS3 class to name; the hover is a dllSoma player state, not a shot
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason: nothing settled: no INFERRED item open; Xenon routines stay the source of truth
