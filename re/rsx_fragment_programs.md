# PS3 RSX fragment programs (`.fpo`): format and disassembler

The PS3 dev demo (see [ps3_demo_symbols.md](ps3_demo_symbols.md)) ships every pixel shader of the game as compiled RSX
(NV40-class) microcode: `USRDIR/data/shader/*.fpo` (vertex programs `.vpo`). The Xbox 360 copies in `data/arc/shader.arc`
(`.gsp`) are Xenos microcode with no disassembler in the toolchain, so the PS3 files are the readable copy of the same Cg
source (same file names, same parameter names). Decoded 2026-12-07 (Opus).

Tool: `tools/rsx_fp_dis.py` (pure stdlib):
```
tools_ext/py/python.exe -I tools/ps3demo_syms.py extract "<NPUB30505 .pkg>" data/shader/dchd <scratch dir>
tools_ext/py/python.exe -I tools/rsx_fp_dis.py <scratch dir>/dchd_normalmap.fpo
```
Never commit the extracted `.fpo` / `.vpo` (game files).

## Format (CONFIRMED on all 23 `dchd_*.fpo`)
- sce-cgc `CgBinaryProgram`, big-endian header words: profile (`0x1b5c` fragment, `0x1b5b` vertex), revision 6,
  totalSize, parameterCount, parameterArray, program, ucodeSize, ucode.
- Parameters: 12 words each: type (`0x416` float2, `0x418` float4, `0x42a` sampler2D), resource (`0xc94+n` TEXCOORDn,
  `0x800+n` TEXUNITn, `0xac5` COLOR0, `0x882` C0), variability (`0x1005` varying, `0x1006` uniform), resIndex, name,
  default, embeddedConst, semantic, direction, paramno, **isReferenced**, isShared. `embeddedConst` -> `{count, offsets[]}`:
  the 16-byte ucode slots the driver overwrites with the uniform's float4 at draw time (zero in the file). A parameter with
  isReferenced 0 is declared in the Cg source but never read by the compiled code.
- `CgBinaryFragmentProgram` at `program`: instructionCount (16-byte slots, constants included), attributeInputMask,
  partialTexType, texCoordsInputMask, texCoords2D, texCoordsCentroid, registerCount, **outputFromH0**, depthReplace, pixelKill.
- Microcode: 16-byte slots, 4 words each, **each word stored with its two 16-bit halves swapped** (word = bytes 2 3 0 1).
  A source with register type 2 reads an inline float4 from the next slot, which is not an instruction.
- Field layout: RPCS3 `rpcs3/Emu/RSX/Program/RSXFragmentProgram.h` (OPDEST / SRC0 / SRC1 / SRC2, opcode names;
  opcode = dest bits 24..29 + src1 bit 31 x 64); op semantics `FragmentProgramDecompiler.cpp` (DIV = src0 / src1.x,
  DIVSQ = src0 / sqrt(src1.x)); flow-control offsets (IFE else / end, LOOP / REP end) are in 32-bit words from the ucode start
  (`CgBinaryFragmentProgram.cpp`).
- Validation: `dchd_default` = `TEX R0, TEX0; MUL H0, R0, COL0` (texture x vertex colour), `dchd_grayscale` = the
  0.299 / 0.587 / 0.114 luma dot: both as expected, so the swap and the field layout are right.

## Decoded shaders
- `dchd_normalmap` (cell types 3..5, viscera): [gimmicks/viscera.md](../gimmicks/viscera.md) "Shader".
- `dchd_opd_*` (OPD sprite palette shaders, 4.6 - 5.4 KB, with IFE branches): disassemble with the same tool; not read yet
  (roadmap README M8 "Shader bodies").
