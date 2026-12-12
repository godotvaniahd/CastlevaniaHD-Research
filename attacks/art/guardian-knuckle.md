# Guardian Knuckle (martial art 3)

Kind: art. Used by: [Maria](../../characters/maria.md). Owner Maria per the arts table of the Jonathan doc; no Maria-specific section exists yet.
Migrated 2026-11-01 from `docs/JONATHAN.md`: facts copied verbatim, tags kept.

## Table rows (from the character doc)
| Idx | Art | MP `o22` | ATK % `o1c` | Owner | Jonathan state | Command (from the DLL) |
|---|---|---|---|---|---|---|
| 3 | Guardian Knuckle | 10 | 175 | Maria (9) | | |

## Finding (Opus 2026-11-15)
**Not usable in the game (CONFIRMED by absence).** The martial-arts row 3 names Maria (char id 9) as its owner, but dllMaria has no way to start an art: her base ctor `0x834927a8` leaves the command table `obj+0x14c..` and the ability bits `obj+0x210` at 0 (characters/maria.md 1), so the shared command matcher (vt+0x42c `0x83495250`) never matches; her art-value slot vt+0x45c `0x83495500` is `li r3, 0`; and her state table has no art state (above 0x24 only Xuan Wu 0x25..0x27). No host path starts an art for her. The row is unused data (the guide does not mention it either). Nothing to build.

## Player attack checklist
Steps from METHOD.md; ticked only when read from the exe and replicated, the rest named with what was tried.

- [x] 1. Routines table: no routine exists (above).
- [x] 2. Costs and gates: row data only (MP 10, ATK 175 %); never reachable.
- [x] 3. Cast state: none.
- [x] 4. Spawn: none.
- [x] 5. Object state machine: none.
- [x] 6. Boxes: none.
- [x] 7. Damage: none.
- [x] 8. Effects and draw: none.
- [x] 9. Sounds: none.
- [x] 10. Edge cases: none.
- [x] 11. Docs: FACTS line 2026-11-15.
- [x] 12. Render + test: nothing to render (no behaviour).
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included (a/b/c/d done 2026-12-12, Sonnet; CLEAN, no fix)
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped
    None open: no INFERRED / INFERRED / GAP tag; the doc's finding (not usable in the game, CONFIRMED by absence) is Xenon-read.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix
    **CLEAN (names only, no Ghidra body)**: agrees. Action twin: `MariaAction_GuardianKnuckle` (vtable in `dllmaria.ppu.sprx`: `Initialize`, `Update`, `onFinishAnime`, `IsEnableAttack`, `CancelAttack`): the state exists in the source, matching the Xenon state that has no way to start (dllMaria base ctor never wires the art); the PS3 name does not contradict "not usable", it only shows the action was written and left unreachable. No behaviour shipped, nothing to mismatch.
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why
    Names only: the `MariaAction_GuardianKnuckle` method set (confirms the state exists in the source). No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason
    Nothing to settle: no INFERRED item, FACTS.md unchanged.
