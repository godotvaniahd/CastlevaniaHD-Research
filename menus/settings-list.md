# Settings list
Menu checklist copy (METHOD.md "Menu checklist"). Exe page inventory: [PAGE_INVENTORY.md](PAGE_INVENTORY.md). Ticks are HONEST (2026-11-22): [x] only if the Godot UI reproduces the step from exe data; [~] = identified or partly built (what is missing is written in the line); [ ] = not read or not built. Nothing here has had its Opus RE pass yet. Opus RE pass 1: 2026-11-28.

| Field | Value |
|---|---|
| Page id(s) | 0x38 |
| Ctor / vtable (exe) | 0x82428b20 (vt 0x821e8fbc); layout 0x82429270, input 0x82428e28, draw-prep 0x82429070, cursor 0x82429460 |
| Godot today | `HelpOptions` in SETTINGS mode (`godot/godot/ui/menus/help_options.gd`), its own page opened from Help & Options row 2; Controller, Sound and Camera Settings enabled; Window / Screen greyed until their pages exist (M3/08) |
| Test | tests/ui/control_remap_test.gd (entry points) |
| M3 task file | M3/08 |
| Built from guesswork | none (title x 816 CONFIRMED 2026-12-03: static init `0x82812d78` = [`0x82926950`] = (1168 + 464) / 2) |

## Checklist
- [x] 1. Page and class: ctor 0x82428b20, data 0x50 (+0x38 pen, +0x3c player, +0x44 cursor, +0x48 shown, +0x4a leaving); the same widget system as page 0x34
- [x] 2. Layout: the page 0x34 table with title 16/236 "Settings" at (816, 570) (x 0 in the PE table, set by the static init `0x82812d78`; CONFIRMED 2026-12-03), rows at (1300, 470 + 64 k) scale 1.2 x 1.4, red copies at (-1, -1), OK / Back at (1354, 840) / (1594, 840) (widget table 0x821cc1ec / 0x828fc748 / 0x828fc7b8); pictures play1_L0 / play1_R0 (book +0x2b0 / +0x2b4)
- [x] 3. Texts and fonts: rows 16/435 Controller, 16/162 Sound, 12/36 Window, 16/437 Screen, 16/332 Camera Settings; hints 12/45, 12/42, 16/329, 16/354, 16/333; mlscv
- [x] 4. Cursor and input: up / down with repeat, wrap 0 <-> 4, SE kind 1; start row from the previous page 0x17 -> 0, 0x15 -> 1, 0x16 -> 2, 0x39 -> 3, 0x3a -> 4
- [x] 5. Transitions and timings: page turns (shared book)
- [x] 6. Sounds: A kind 4 (+ 6 after the turn), B kind 0 + 6
- [x] 7. Data shown and source: static texts
- [x] 8. Actions, popups and sub-pages: A -> Controller Settings 0x17 (built), Sound 0x15, Window 0x16, Screen 0x39, Camera 0x3a (built 2026-11-29; Window / Screen not built: greyed, M3/08); B -> page 0x34 (backward turn)
- [x] 9. Online, co-op, DLC and trial variants: none
- [x] 10. Glyphs and help bar: A / B cells + OK / Back; frame hint per row
- [x] 11. Docs: this file, FACTS (Help & Options line)
- [x] 12. Render + test: control_remap_test; render looked at 2026-11-28 (matches the menus_help_settings_01.jpg layout)
- [x] 13. **PS3 demo audit** (CLAUDE.md rule 3, roadmap M8/04): this item checked against its PS3 twin, shipped parts included
  - [x] a. INFERRED / INFERRED items here listed, each with what we shipped **Audit 2026-12-12:** INFERRED / guesswork: none listed (title x 816 CONFIRMED 2026-12-03). Shipped: `HelpOptions` in SETTINGS mode, row set and greyed Window / Screen as in the exe layout.
  - [x] b. Shipped behaviour cross-checked against the PS3 class (vtable map: methods, overrides, states, child / effect objects; Ghidra structure or compiled data where needed): agrees, or each mismatch listed as a fix **Audit 2026-12-12:** page class `OptionMenu_Setting`, 8-slot vtable per the shared-widgets map (0/1 dtors, 2 SetPos, 3 SetColor, 4 onSelect = Xenon input, 5 onUpdate, 6 onDrawPaper, 7 onDrawFront); methods match `Internal::Initialize / createText / createCursor / setCursor / updateCursor / Select / Update / DrawPaper / DrawFront / drawCursorPaper / destroy*` = Xenon layout `0x82429270`, input `0x82428e28`, draw-prep `0x82429070`, cursor `0x82429460`; plain cursor list, no slider / picker (none used by us either). CLEAN (nothing the page lacks).
  - [x] c. More the demo can give for this file (names, structure, shader / data), or "none" with why **Audit 2026-12-12:** more from the demo: names only, `OptionMenu_Setting::onSelect` `0x00468c30`, `onUpdate` `0x0049070c`, `onDrawPaper` `0x004822a8`, `onDrawFront` `0x00442af0`; the row-to-page switch is in `CampMenu::Internal::setNewMenu` (unread, M8/03). No values.
  - [x] d. INFERRED items the demo settles marked CONFIRMED here and in FACTS.md once the Xenon routine agrees (CONFIRMED [PS3] only for directly-read compiled data); the rest left open with a reason **Audit 2026-12-12:** no INFERRED item here; nothing to settle. Twin is matched by name and role (INFERRED until the `setNewMenu` id table is read).

## Fix list
(none: read and built 2026-11-28; Window / Screen Settings pages built 2026-11-29)
