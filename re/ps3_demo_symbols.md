# PS3 debug demo: symbol reference

A PlayStation 3 **dev demo** of Harmony of Despair (title id `NPUB30505`, content id `UP0101-NPUB30505_00-CASTHARMONYOFDES`, from hiddenpalace.org) is a non-finalized (debug) PKG. Its `EBOOT.BIN` and all 118 `.ppu.sprx` modules are **debug SELFs stored unencrypted with their full ELF symbol tables**. The PS3 build is the same per-DLL game source as our Xbox 360 target, so it gives us the **real C++ names and signatures** for code that our `re/*_decompiled.c` (stripped Xenon, every function `FUN_xxxxxxxx`) only knows by address.

Tool: `tools/ps3demo_syms.py` (pure stdlib Python). Outputs: `game/ps3demo/` (git-ignored, never commit).

## Platform caveat: a Rosetta stone, not a drop-in

- PS3 is Cell PPU: **64-bit big-endian PowerPC ELF** (`e_machine` 21 PPC64, OSABI 0x66 CELL_LV2), compiler GNU C++ 4.1.1 (SDK 3.5.0). Our target is Xenon (Xbox 360 XEX, 32-bit pointers, MSVC-style code). **Addresses, register use, inlining and code layout do not transfer.**
- What transfers: class names, method names, **parameter types**, nested enum/struct type names (e.g. `DLL_FcDracula::ACTION_STEP`, `DLL_FcDracula::FORM_TYPE`, `DLL_FcDracula::Canon::MODE`), the method set per class, string literals and float/int constants used by each method.
- Struct *layouts* do **not** come for free: see "DWARF" below.
- It is a demo build. Behaviour may differ from the shipped Xbox 360 game or its title update; values read in PS3 code are a cross-check, never CONFIRMED for Xenon by themselves (docs/METHOD.md: tag them INFERRED until the Xbox 360 routine is read).

## What is inside (CONFIRMED, read from the carved ELFs 2026-12-07)

| | |
|---|---|
| Modules carved | **119** (EBOOT.BIN + 118 `.ppu.sprx`), 0 failures |
| Functions indexed | **150,800** (code entry points, incl. import stubs and the statically linked runtime in every module) |
| of which game-side `.text` (no `std::`, `_`/`__` runtime, C library) | ~84,000 (EBOOT ~23,600; each sprx ~450-1,250) |
| Not demangled by the built-in demangler | 869 (template-expression and virtual-thunk corner cases; mangled name kept) |
| Modules with `.debug_*` sections | 119 / 119, but **0 with game DWARF** (see below) |

Module census (paths under `USRDIR/`):

| Group | Count | Notes |
|---|---|---|
| `EBOOT.BIN` | 1 | the whole base game: base-game enemies and bosses, players' shared code, gimmicks, menus, effects, net |
| `dynamic/player/` | 6 | alucard, axearmor, charlotte, jonathan, shanoa, soma |
| `dynamic/enemy/` | 1 | dllskeleton |
| `dynamic/shot/` | 2 | dllbyakko, dllshotfcvkshot |
| `dlc/*/dll/dllenemy/` | 42 | DLC 02, 03 (`dllps*`), 04 Famicom (`dllfc*`), 07 Getsu Fuma (`dllfu*`, `dllryukotsu`) |
| `dlc/*/dll/dllshot/` | 61 | enemy shots, soul / glyph / sub-weapon shots |
| `dlc/*/dll/dllplayer/` | 6 | julius, maria, richter, yoko, simon, fuma |

Base-game enemies are **classes in EBOOT**, not DLLs: e.g. `Brau`, `Death`, `Dracula01`, `Dracula02`, `Dullahan`, `Fafni`, `Puppet`, `Skelton`, `Frank`, `Asyu`, `Last`, the `StdEnemy_*` family (DiscArmer, Evil, Merman, SkeletonGunman, Sniper, Specter, Witch), `ENEMY::Manager` / `Generator` / `EnemyParam` / `InvincibleTimer`, ~1,440 `Gimic::*` functions, ~1,500 `PLAYER::*` functions. 811 distinct top-level class / namespace prefixes in EBOOT.

### Generic DLL framework

- **`EnemyDll_DllBase`** (statically linked into each enemy DLL; 363 functions in dllfcdracula): `RequestCreateShot(DraHD_Dll::_tag_RequestCreateShotParam&)`, `EntryHitRect/Circle/Quad(DraHD_Dll::_tag_HitRect/HitCircle/HitQuad&)` and `GetEntryHit*`, `RequestCreateEffectCommon`, `RequestCreatePointBlur / LineBlur / OpdBlur / OpdPatternBlur` (+ `RequestUpdate*`, `RequestRelease*`), `RequestSoundCall / RequestSoundStop`, `ClearHit`, `Clear*Sound`.
- **Host side in EBOOT:** `Enemy_Dll::*` (77 functions: `CreateEffect*`, `EntryHitCollision`, `GetEnemyPosition`, `CheckDistanceToWall`, `GetAdjust?Wrap`, ...) and `Shot_Dll::*` (61), the EBOOT halves of the DLL calls.
- **`DraHD_Dll` tag structs** seen in signatures: `_tag_HitRect`, `_tag_HitCircle`, `_tag_HitQuad`, `_tag_HitResult`, `_tag_RequestCreateShotParam`, `_tag_EffectCommonParam`, `_tag_EffectPointBlurParam`, `_tag_EffectLineBlurParam`, `_tag_EffectOpdBlurParam`, `_tag_EffectOpdPatternBlurParam`, `_tag_EffectOpdAnimParam`, `_tag_EffectVanishOpdPatternParam`, `_tag_SoundCallParam`, `_tag_VoiceSoundCallParam`, `_tag_PlayerInfo`, `_tag_PacketDrawData`, `_tag_DllVertex`; plus `DraHD_Dll::Vector`.
- Every enemy DLL exports `EnemyDLL_CreateEnemy` and `GetCreateEnemyCallback()`.

Example, `dllfcdracula.ppu.sprx` (63 `DLL_FcDracula::` methods; the Xbox 360 `re/dllFcDracula_decompiled.c` has 91 `FUN_` definitions incl. base-class code): `Initialize()`, `PreUpdate(float)`, `Update(float)`, `updateThink(float)`, `think_InitForm/1stForm/2ndForm(float)`, `act_1stShot`, `act_2ndCharge`, `act_2ndShot`, `act_2ndJumpLarge/Small`, `act_2ndChange`, `act_2ndAngry`, `act_Dead`, `createFireShot(DraHD_Dll::Vector const&, DraHD_Dll::Vector const&, bool, float)`, `createFireShotAll`, `createMakuShot`, `updateCanon`, `updateHeadParts / BodyParts / SubParts`, `changeActionStep(ACTION_STEP, bool)`, `setFlip(bool, FORM_TYPE)`, `sendActionPacket`, `packetThink`, `isSingleOrHost`, `isMultiAndHost`, `enableHitCore(bool, unsigned int)`.

### DWARF: present, but SDK runtime only

Every module has `.debug_info/_abbrev/_line/_str/_frame/_loc/_ranges/_aranges/_pubnames`, but the compile units are only the prebuilt SDK runtime: `gcc-4.1.1-sdk3.5.0/gcc/libsupcxx/{pure,tinfo,eh_*}.cc`, `unwind-dw2*.c`, `gthr-lv2.c`, `padfilter.c` (EBOOT 12 CUs, each sprx 2). **No game source file has DWARF**, so there are no struct member layouts, local variable names or line tables for game code (`tools/ps3demo_syms.py dwarf <elf>` lists the CUs; `modules.tsv` column `game_cus` is empty for all 119). The value is the symbol table: names + full typed signatures.

## Regenerate

```
tools_ext/py/python.exe -I tools/ps3demo_syms.py carve-all "<path to the NPUB30505 .pkg>" game/ps3demo
```

About 6 s. Writes:
- `game/ps3demo/elf/USRDIR/...` : one ELF per module, same path and file name as in the PKG (e.g. `elf/USRDIR/dlc/dlc04_stage_famicom/dll/dllenemy/dllfcdracula.ppu.sprx`).
- `game/ps3demo/index/<module>.syms.txt` : `code_addr  size  section  demangled  mangled`, sorted by address.
- `game/ps3demo/index/all_symbols.tsv` : the same for all modules with a `module` column (grep this first).
- `game/ps3demo/index/modules.tsv` : `module  funcs  has_dwarf  dwarf_cus  game_cus  elf_bytes`.

Other commands: `list <pkg>`, `extract <pkg> <substr> <outdir>`, `unself <self> <elf>`, `syms <elf> [--mangled]`, `sections <elf>`, `dwarf <elf>`, `vocab <elf>` (identifiers in `.debug_str`), `demangle <name>...`.

## How it works

- **PKG** (RPCS3 `rpcs3/Crypto/unpkg.cpp`, debug branch): header big-endian, `release_type` u16 @0x04 = 0 (debug), `file_count` @0x14 (5486), `data_offset` @0x20 (0x180), QA digest 16 bytes @0x60. Keystream per 16-byte block = `SHA1(qa[0:8] qa[0:8] qa[8:16] qa[8:16] + 24 zero bytes + u64 BE block index)[:16]`, XOR. The 0x20-byte entry table at data offset 0 is encrypted too (name_off, name_sz, file_off, file_sz, type).
- **SELF -> ELF** (RPCS3 `unself.cpp` `SELFDecrypter::LoadMetadata` / `DecryptData` / `WriteElf` / `MakeElf`, the `se_flags & 0x8000` debug path): `se_flags` = 0x8000, no metadata keys. Segments come from the `segment_ext_header` array (offset, size, compression 1 plain / 2 zlib); ELF, program and section headers are copied from `ehdr_offset` / `phdr_offset` / `shdr_offset`, and the non-loadable bytes (`.symtab`, `.strtab`, `.debug_*`) are gap-copied from the SELF after `se_hsize`. In this demo every segment is plain and the full ELF sits verbatim at `se_hsize` (length `se_esize`); the tool's output is byte-identical to that embedded copy for EBOOT and dllfcdracula.
- **Symbols**: PPC64 ELFv1. The FUNC dot-symbol `.name` (in `.text` / `.sceStub.text`) is the code entry and `name` (in `.opd`) its descriptor; the index lists dot-symbols. EBOOT (`ET_EXEC`) symbol values are absolute; sprx (`e_type 0xffa4`, PRX, `.text` at vaddr 0) values are section-relative, the tool adds the section address. EBOOT functions that only have an `.opd` symbol are resolved through the descriptor (u32 code address).

## Verification (2026-12-07)

- `dllfcdracula.ppu.sprx`: ELF64 MSB, OSABI 0x66, machine 21, `e_type 0xffa4`, 54 sections, `.symtab` 2,714 entries, `.debug_info` 0x1ab2, `.debug_str` 0xd71; 1,079 functions. `DLL_FcDracula::think_1stForm(float)` at `.text`+0x1938, 776 bytes, first words `f821ff61 7c0802a6 f80100b0 fbe10098` = `stdu r1,-160(r1); mflr r0; std r0,0xb0(r1); std r31,0x98(r1)`: a normal PPC64 prologue.
- `EBOOT.BIN`: ELF64 MSB, OSABI 0x66, machine 21, `ET_EXEC`, 44 sections, `.symtab` 67,784 entries, `.debug_info` 0x8ea1, `.debug_str` 0x37bd; 27,144 functions. `main` at 0x007753bc, 1,816 bytes, first words `f821fe01 7d4802a6 f8810158 f9410210` (`stdu r1,-512(r1); mflr r10; std r4,..; std r10,..`).

## Vtable / class-method map (M8/02, 2026-12-10)

```
tools_ext/node-v22.11.0-win-x64/node.exe tools/ps3demo_vtables.mjs game/ps3demo/elf
```

About a minute. Reads every `_ZTV` symbol in the carved ELFs (EBOOT + all sprx) straight from `.data.rel.ro`, so no Ghidra ctor reading is needed. Writes (git-ignored) into `game/ps3demo/index/`:
- `vtables.tsv`: `module  vtable_symbol  class  slot_index  slot_ps3_off  kind  value  func_addr  demangled  section  note`, one row per slot. `kind` is FUNC, OFFSET_TO_TOP or RTTI (headers have slot -2 / -1).
- `vtables_hierarchy.tsv`: `module  class  class_mangled  kind  bases  bases_mangled  source  match_slots`. `source` = `zti` when a `_ZTI` names the base (SDK classes), else `slots` (base guessed from the longest identical inherited slot run, INFERRED).

First run: 119 modules, 8,270 class vtables, 184,464 function slots, 0 unresolved.

Layout (CONFIRMED from the ELFs): the `_ZTV` value is the start of the group: u32 offset-to-top, u32 RTTI (0: the game is built `-fno-rtti`), then u32 `.opd` descriptor pointers. Slot i = `_ZTV + 8 + 4*i`; the ctor stores `_ZTV + 8`. Multiple inheritance adds secondary `[offset-to-top][RTTI][slots]` groups after the primary slots, and they are labelled in the file. Every DLL module repeats the shared `EnemyDll_DllBase` / `DraHD_Dll` classes, so per-module class counts overlap.

Using it to name a Xenon vtable:
1. Find the Xenon vftable (the address the ctor stores at `this+0`). MSVC slot i = `vt + 4*i` (there's no header in front). It lines up with the PS3 index, apart from the destructor shift in step 3.
2. `grep -P "\t_ZTV\d+<Class>\t" game/ps3demo/index/vtables.tsv`: slot i's `demangled` names the Xenon function at `vt + 4*i`. The `<Class>::` prefix marks an override; a base prefix (`Enemy::`, `EnemyDll_DllBase::`, `agcs::GameObject::`) marks an inherited slot.
3. Check two or three slots by shared strings, constants or call shape (Workflow step 4). **Destructor shift (CONFIRMED 2026-12-11 on `CShot_AuraBlast` / `CShotAuraBlastChild`, M8/04):** GCC PS3 puts two destructors in slots 0-1 (`D1Ev` complete-object dtor in slot 0, `D0Ev` deleting dtor in slot 1); MSVC Xenon has ONE scalar deleting destructor in slot 0 (e.g. `0x8250a060`: calls the dtor body `0x8250a0b8`, then `operator delete` when `flags & 1`). So **Xenon slot N = PS3 slot N + 1 for every N >= 1** (Xenon slot 0 = PS3 slots 0+1 merged). Verified on all six parent / ray overrides (Load/Initialize, spawn/UpdateSerial, Draw, Init/PostInitLoading, Update/UpdateParallel, Region/SetAttackCollision). **+1 is the minimum, not a universal delta (CONFIRMED [PS3] on the player DLLs, M8/05 A5):** some classes add a further GCC-only early slot, so the net shift is larger — the player vtables (`DllSoma` etc.) run **+2** across the shared getter region (Xenon dtor thunk `0x830a00d8` tail-calls slot 0x468 with the delete flag; PS3 slots 0/1 = D1/D0; see [CHARACTERS.md](../CHARACTERS.md#ps3-slot-mapping)). Always confirm with 2-3 named anchors and watch for MSVC reversing adjacent / overloaded virtual declarations (local +-1 jitter); and the Xenon contiguous `_ZTV`-value run can sweep in a secondary multiple-inheritance / adjustor-thunk vtable, so match the *primary* slot range only.
4. Names stay **INFERRED (PS3 demo vtable slot N)** until the Xenon routine is read and agrees.

## Workflow: naming a stripped Xbox 360 DLL

1. Find the PS3 twin: `grep -i dllfcdeath game/ps3demo/index/modules.tsv` (Xbox `re/dllFCdeath_decompiled.c` <-> `elf/.../dllenemy/dllfcdeath.ppu.sprx`). Base-game enemies: grep the class name in `index/EBOOT.BIN.syms.txt`.
2. Read the PS3 method list: `index/<module>.syms.txt` (sorted by address; GCC usually emits a file's functions in source order, INFERRED).
3. For a body comparison, follow the [PS3 ELF import and structural cross-check](../GHIDRA.md#ps3-elf-import-and-structural-cross-check). Confirm the module and code address against `all_symbols.tsv`. The ELF symbol table supplies names. Verify field types and offsets against the actual loads and stores in both listings.
4. Match each Xenon `FUN_` to its PS3 method by: vtable slot order (the PS3 ctor stores the same vtable), shared string literals and float constants, call shape (which `EnemyDll_DllBase::Request*` / `EntryHit*` it calls), function order and relative size.
5. Record a name in the topic doc as **INFERRED (PS3 demo symbol, matched by <vtable slot / string / constant>)**; it becomes CONFIRMED only when the Xenon routine itself is read and agrees. Values still come from the Xenon code (docs/METHOD.md).

## Further uses (standard accuracy steps; tracked in roadmap M8)

Checking the PS3 twin is a default RE step, not optional (CLAUDE.md rule 3). Beyond naming a single `FUN_`:

- **Vtable / class-method map (roadmap M8/02, built: see "Vtable / class-method map" above).** Every enemy / object is a C++ class; the stripped Xbox binary holds the vtables as unnamed address arrays. The PS3 ctor stores the same vtable, so matching slot order names every Xenon virtual method at once (Initialize / Update / think_* / OnHit / Draw / death) and shows which methods a class overrides — a fast key for the 13-step enemy / boss checklist.
- **Structural cross-check in Ghidra (M8/03).** Compare what each branch selects. In the [Camp menu factory](../menus/shared-widgets.md), PS3 `CampMenu::Internal::setNewMenu` at `0x001d5a30` and Xenon `0x82417e48` dispatch to different pages for ID `0x1f`. The named demo routine identifies the switch. The Xenon listing establishes which page to open.
- **Shaders / compiled data read directly (roadmap M8/01).** The Xbox `.gsp` shaders are Xenos microcode with no in-toolchain disassembler, but the demo ships the *same Cg shaders* compiled to RSX `.fpo` / `.vpo`, which `tools/rsx_fp_dis.py` decodes (see [rsx_fragment_programs.md](rsx_fragment_programs.md)). A directly-read compiled program, cross-checked against its Xbox counterpart, is **CONFIRMED [PS3]** (METHOD.md exception) — not merely INFERRED. `dchd_normalmap` was recovered this way (2026-12-07); the OPD palette shaders followed 2026-12-12 (re/rsx_fragment_programs.md).
