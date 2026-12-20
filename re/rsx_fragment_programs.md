# PS3 RSX fragment programs (`.fpo`): format and disassembler

The PS3 dev demo (see [ps3_demo_symbols.md](ps3_demo_symbols.md)) ships every pixel shader of the game as compiled RSX
(NV40-class) microcode: `USRDIR/data/shader/*.fpo` (vertex programs `.vpo`). The Xbox 360 copies in `data/arc/shader.arc`
(`.gsp`) are Xenos microcode (since 2026-12-12 a minimal pixel-shader disassembler exists: `tools/xenos_ps_dis.py`, used for the
OPD cross-check below; Xenia's own compiler is still not built), so the PS3 files are the readable copy of the same Cg
source (same file names, same parameter names). Decoded 2026-12-07 (Opus).

Tool: `tools/rsx_fp_dis.py` (pure stdlib):
```
tools_ext/py/python.exe -I tools/ps3demo_syms.py extract "<NPUB30505 .pkg>" data/shader/dchd <scratch dir>
tools_ext/py/python.exe -I tools/rsx_fp_dis.py <scratch dir>/dchd_normalmap.fpo
```
Never commit the extracted `.fpo` / `.vpo` (game files).

## Format (CONFIRMED on all 22 `dchd_*.fpo` in the NPUB30505 extraction)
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
The demo has 39 fragment files and Xbox has 39 shader containers. There are 38 shared basenames.
Only PS3 has dchd_default.hlsl and only Xbox has transparent_primitive.
See the [engine and debug table](rsx_engine_programs.md) for all 17 non-game-specific pairs and the Xbox extra.

- `dchd_normalmap` (cell types 3..5, viscera): [gimmicks/viscera.md](../gimmicks/viscera.md) "Shader".
- `dchd_opd_*` (OPD sprite palette shaders): read 2026-12-12 below, **CONFIRMED [PS3]** (Xbox cross-checked).

## Other `dchd_*` fragment programs (M8/05 B.2, 2026-12-12)

**CONFIRMED [PS3]** from `rsx_fp_dis.py`. The table gives hex microcode byte offsets and decimal Xbox
`_1.ps.ucode` slots from `gsp_split.mjs` and `xenos_ps_dis.py` on the same basename in `shader.arc`.
The 12 files below, `normalmap` above and nine OPD files account for the 22 PS3 files.
`V` is interpolated COLOR0, `T` is Material_0 at UV0, `B = T * V`, and `Pn` is MaterialParams[n]
(Xbox c3+n). Formulas describe fragment output before blending. Arithmetic precision can differ.

| Suffix after `dchd_` | Fragment output | PS3 offsets | Xbox check |
|---|---|---|---|
| `constant_color`, `notex` | `V` including alpha, no sampler or uniform | 000 MOVH H0, f[COL0] | 1 max(r0,r0) exports RGBA |
| `default`, `default.hlsl` | `B` | 000–010 TEX, MUL in both | 2–3 fetch and multiply for default. No separate .hlsl entry |
| `captured` | `(B.rgb, V.a)` | 000–050 replace sampled alpha with 1 | 2–3 fetch xyz1, multiply |
| `dm` | `(B.rgb * (1 - V.g), V.a)` | 020–040 MAD, MOVH, MUL | 2–5 subtract green from 1, two multiplies, copy alpha |
| `font` | `(B.rgb, min(1, T.r * V.a * P0.x))` | 010–060 xyzx swizzle, MUL, MIN | 2–6 fetch yxz_, use r0.y for coverage, undo RGB swap |
| `grayscale` | Replicate `dot(B.rgb, (0.299072, 0.586914, 0.114014))` to RGB, keep B.a | 020–050 MUL, DP3H, MOVH | 2–4 c255 = (0.299, 0.587, 0.114, 0), MUL and DP3. Parallel scalar alpha prints as muls_prev, so only RGB independently checked |
| `negaposi` | `(1 - B.rgb, B.a)` | 020–050 MUL, ADDH, MOVH | 2–4 alpha MUL and RGB MAD |
| `addspot` | `d = UV0 * P0.zw - P0.xy`, add `P1.rgb * max(0, 1 - dot(d,d)/P1.w)` to B.rgb, keep B.a | 010–0e0 DP2, DIV, MAX, MAD | 2–10 reciprocal c4.w, dp2add, max, MAD |
| `mask` | `M = Material_1(UV1)`. If M.a is zero return `M * V` (zero alpha), else B | 000–050 TEX1, MOVXC on R2.w, conditional MUL | 2–7 predicate on tf1 alpha selects tinted tf1 or tf0 |
| `optcam` | For T.a nonzero, mix T.rgb with Material_1 at the distorted UV below by P1.z, keep T.a. No vertex tint | 000–150 SIN, LG2, EX2, 190–260 TEX1 and MAD | 3–25 test tf0 alpha, sin/log/exp, fetch tf1, RGB MAD |

For `optcam`, let `q = (WPOS.xy - P0.xy) / P0.zw`. Xbox slots 8–21 reduce the angle, take
`pow(abs(sin(q)), P3.w)` componentwise and form `UV = (P0.xy + P0.zw * q * pow(abs(sin(q)), P3.w)) * P1.xy`.
RSX uses SIN then LG2 directly. The RSX output starts at zero (160) and the nonzero-alpha path enables
the blend. The Xbox zero-alpha scalar export at slot 5 is only partially decoded, so exact RGB on
fully transparent pixels remains unchecked.

The `constant_color` result preserves the [sluice](../gimmicks/sluice.md) quad's packed alpha
(`0x82474098`, low byte of `0x0044804c` = 76) and the Xenon [snow](../gimmicks/snow.md) vertex fade
(`0x823a69e0`). White comes from the vertex data. The fragment program supplies no colour of its own.

## `dchd_opd_*` OPD sprite palette shaders (read 2026-12-12, Opus; CONFIRMED [PS3] + Xbox cross-check)
Nine programs in `data/shader/` (PS3 `.fpo`, Xbox `shader.arc` `.gsp`; sprite `+0x5c` index -> name table at `0x823d1938`,
FACTS "OPD sprite pixel shader"): `dchd_opd_default` 4656 B (index 0), `grayscale` 4704 (1), `negaposi` 4704 (2),
`constcolor` 4672 (3), `addspot` 4896 (4), `optcam` 5376 (5), `mask` 4912 (6), `edge` 1600 (7), `normalmap` 4912 (not in the
name table: no sprite index selects it). All but `edge` share one **palette resolver** (about 176 instructions, two IFE
branches); they differ only in the inputs they use and the last 2 - 15 instructions. Inputs: TEXCOORD0, COLOR0 (not
`normalmap` / `optcam`), `Material_0` (sprite index texture), `Material_1` (palette), `Material_2` (only mask / optcam /
normalmap), `MaterialParams[0..3]` (float4 uniforms, patched at draw).

**Resolver** (default, read from `dchd_opd_default.fpo`; `P0..P3` = MaterialParams[0..3], `K` = 15.9998 = 0x417fff00 = 65535 / 4096):
```
resolve(uv):
  e = tex2D(Material_0, uv).a                  // alpha of the index texture = the 16-bit entry code e16 / 65535 (e16 = 16 * bank + v, 12 bit)
  if e == 0: return (0, 0, 0, 0)               // gate: transparent
  idx = e * K + 0.00012207 + P0.y              // = (e16 + 0.5) / 4096 + P0.y: palette texel centre; P0.y = shift row * 16 / 4096
  if P0.z >= 0 and P0.z <= idx < P0.z + 1/256: // palette roll window = one 16-entry bank (1/256 of the 4096-wide palette)
      s = idx + P0.w                           //   rotate the bank by P0.w (entries / 4096), one wrap only
      idx = (s >= P0.z + 1/256) ? s - 1/256 : s
  c = tex(Material_1, idx)                     // 4096 x 1 A8R8G8B8 palette (v unused: height 1)
  if c.a == 0: c.rgb = 0
  return c
main:
  if P0.x == 1:  out = resolve(uv)                                           // one tap
  else:          out = bilinear of the four resolved taps resolve(uv), resolve(uv + (0, P1.w)), resolve(uv + (P1.z, 0)),
                 resolve(uv + (P1.z, P1.w)) with fx = frac(uv.x * P1.x), fy = frac(uv.y * P1.y)   // P1 = (w, h, 1/w, 1/h)
  COLOR = out * COLOR0                                                       // default tail
```
- **Palette alpha is the output alpha** (not the index texture's alpha, which only gates e == 0): `out.a = palette.a`, and
  rgb is zeroed where `palette.a == 0`. The palette texture's alpha comes from the `.col` A byte (below): `a = 255 - 17 A`.
  Blend modes 0 / 1 / 2 (EFFECTS.md "Blend modes") all multiply by the source alpha, so palette alpha is visible.
- **Bilinear filters the resolved RGBA** (colour and alpha, non-premultiplied; a transparent tap contributes (0, 0, 0, 0)), taps
  at the texel containing `uv` and its +x / +y neighbours with weights `frac(uv * size)` (no half-texel shift).
- **Host side (Xenon, CONFIRMED, `0x823d1938`, listing read 2026-12-12)**: P0 = (**1.0** unless `0x823d1fe8` returns non-zero
  = sprite `+0x9e` set, or `+0x9c` set while the sprite's scale / position or the camera zoom `[0x8291d9b8 + 0x298]` is not
  integral -> 0.0 = bilinear; **palette base** from `0x823d7170` = sprite byte `+0x55` x 16 x `0x821df924` (= 1/4096 = 0x39800000),
  0 without a palette; **window lo** = -1.0 (off) or, with sprite `+0x8e` != 0, byte `+0x91` x 16 / 4096; **roll** = 0 or ushort `+0x92` / 4096),
  P1 = (texture width, height, 1 / width, 1 / height) of the sprite's texture (`+0xc` -> `+0x60` / `+0x68`, else the
  caller's). Shader indices 0..3, 6, 7 pass these two vec4 (`+0x48` = 2); index 4 four, index 5 four plus the screen capture
  (`0x823d1c30`). PS3 twins (INFERRED names): `MagicOPD::setMaterial(gs::Packet*, TextureData*, TextureData*, VECTOR2 const&,
  VECTOR2 const&, bool)`, `MagicOPD::GetPaletteTexAndOfs(float&)` (= `0x823d7170`), `OPDPatternData::SetPaletteRoll(bool, ushort, float)`
  (the `+0x8e` / `+0x91` / `+0x92` roll).
- **`.col` -> palette texture (Xenon `Function_823CBD10` = PS3 `magic::Resource::Col::createPaletteTexture`, texture stored at
  Col `+0x28` on both; per entry `0x823cbc30` = PS3 `Col::getColor`, both read)**: 4096 x 1 `A8R8G8B8` (Xenon format
  `0x18280186`), channels from the file bytes [B, G, R, A]: header byte `0x1f` = 2 -> `c * 255 / 31`, 1 -> `c * 255 / 63`
  (integer division), 0 -> raw, > 2 -> all 0; **alpha = 255 - (17 A & 0xff)** = `-1 - A * 255 / 15` (PS3 `~(17 A)`), i.e. A in 0..15 gives
  opacity `1 - A / 15` (A = 15 fully transparent). Xenon and PS3 agree on all of it.
- **Xbox cross-check (done with `tools/xenos_ps_dis.py`, a new Xenos pixel-shader disassembler, `.gsp` split by `tools/gsp_split.mjs`)**:
  `dchd_opd_default` Xbox ucode (1312 B, 104 slots) has the same structure: `seq c3.x, 1` + predicate (the IFE), tex0 fetch -> `* 15.9998`
  (literal block c252..c255 holds 0.00390625, -0.00378418 = -(1/256 - 1/8192), 15.9997559, 0.000122070312), the window compares
  against `c3.z` / `c3.z + 1/256` and `c3.w`, `tfetch1D` of Material_1 (tf1), `cndeq` zeroing rgb where the palette alpha is 0 and alpha where the
  index texel is 0, four taps at `uv`, `(uv.x + c4.z, v)`, `(u, v + c4.w)`, `(u + c4.z, v + c4.w)` with `frc(uv * c4.xy)` weights,
  last instruction `oC0 = r3 * r1` (COLOR0). The Xbox constant tables (`MaterialParameters` c3 x N, `Material` samplers x M) match the
  PS3 *referenced* parameter counts for all nine shaders (default / grayscale / negaposi / constcolor 2 + 2; addspot 4 + 2; optcam 4 + 3;
  mask / normalmap 3 + 3; edge 2 + 1). The host constants above are the same slots the shader reads (`c3.x` mode, `c3.y` palette base,
  `c3.z` / `c3.w` window / roll, `c4` size).
- Differences that do not matter: PS3 mixes fp16 / fp32 (`H` / `R`) and keeps three dead conditional moves; the Xbox compiler folds
  the +1/8192 into `c254.x`. One PS3 `MOVH H2, H0 (NE0.wwww)` early in the single-tap branch reads an unwritten register and is overwritten by the
  later write (dead code).

**Per-shader tails (PS3 and Xbox pixel programs)**
| program | what it does after the resolver | source |
|---|---|---|
| `default` | `out = resolved * COLOR0` | PS3 + Xbox |
| `grayscale` | `rgb = dot((resolved * COLOR0).rgb, (0.299, 0.587, 0.114))` (PS3 fp16 0.299072 / 0.586914 / 0.114014; Xbox exact floats), alpha = (resolved * COLOR0).a | PS3 + Xbox |
| `negaposi` | `rgb = 1 - (resolved * COLOR0).rgb`, alpha unchanged | PS3 + Xbox |
| `constcolor` | `out = resolved.a != 0 ? COLOR0 : resolved` (the tested alpha is the *resolved* alpha: index texel non-zero AND palette alpha non-zero; under bilinear any pixel with a fractional alpha > 0 gets the full vertex colour) | PS3 + Xbox |
| `addspot` | `r = resolved * COLOR0; d = uv * P2.zw - P2.xy; r.rgb += max(1 - dot(d, d) / P3.w, 0) * P3.xyz` (radial additive spot), alpha = r.a | Xbox slots 102–109 reciprocal c6.w, dot2, spot colour and RGB MAD, separate alpha |
| `optcam` | resolver (no COLOR0), then where `resolved.a != 0`: `q = (WPOS - centre) / half`, `p' = centre + half q abs(sin q)^power`, `out.rgb = mix(resolved.rgb, Material_2(p').rgb, amount)`, alpha = resolved.a; alpha 0 -> 0 | PS3 (matches the Godot port decoded from `.gsp`, docs/enemies/imp.md) |
| `mask` | first: `m = tex(Material_2, P2.xz + uv1 * (P2.yw - P2.xz))`; **`m.a == 0` -> return 0**; else `default` | Xbox 10–16 remaps UV between c5 endpoints, tests tf2 alpha against zero and gates tf0 |
| `edge` | no palette: 4 taps of `Material_0.a` at `uv +- (P1.z, 0)`, `uv +- (0, P1.w)` (P1 = (.., .., 1/w, 1/h) like the resolver); output `COLOR0` where the centre index is 0 and a neighbour is not (a one-texel outline in the vertex colour), else 0 | PS3 000–320 and Xbox 4–39 |
| `normalmap` | resolver (no COLOR0), then `N = tex(Material_2, uv1).xyz * 2 - 1`, `L = normalize(P2.xyz)`, `out.rgb = resolved.rgb * dot(L, N) / L.z`, alpha = resolved.a (same lighting form as the non-OPD `dchd_normalmap`, [viscera.md](../gimmicks/viscera.md)) | Xbox 104–113 tf2, normalize c5, dot and reciprocal z. Not selected by any sprite index, unused by the game's sprite draw |

**Operand checks (2026-12-20).** These formulas describe pixel shader inputs. Values uploaded by individual draws are a separate question.

- **Spot.** RSX ed0 writes z and w, selecting P2.zw as the multiplier. Xbox 104 multiplies UV0 by c5.zw and subtracts c5.xy. Slots 102–103 take the reciprocal of c6.w and export tinted alpha. Slots 105–109 add the falloff to RGB only.
- **Mask.** RSX 000 puts (w−z, y−x) in R0.zw. The wzzz swizzle at 020 reverses that pair for UV1. Xbox 10–12 computes (y−x, w−z) directly and adds (x, z) after scaling UV1. Thus (x, y) are the U endpoints and (z, w) are the V endpoints.
- **Edge.** RSX 0e0 tests the centre for zero. Tests at 060, 090, 1b0 and 230 cover −U, +U, −V and +V. Xbox 4–5 gates on a zero centre, then 7, 14, 21 and 28 sample +U, −U, +V and −V. Each successful branch exports r1 and clears the predicate. A diagonal alone cannot produce an outline.
- **Normal map.** RSX ed0–f80 and Xbox 104–113 agree. Xbox 106 uses c254.z = 2 and c255.y = −1. Both dot operands rotate to zxy, so the reciprocal of the first normalized component at 109 divides by L.z.

**Not settled by the shader**: (1) which sprites turn the filter flag `+0x9c` / `+0x9e` on (host data, M8 / M4); (2) whether the
index texture holds `e = 0` or `16 * bank` for transparent pixels in bank > 0 (the compositor `0x823d42b0`, not read: Godot's `A = 0 where
v = 0` assumes 0).

## Godot pixel checks (2026-12-20)

CanvasItem fragment COLOR already includes its texture. A varying preserves the original vertex colour when the shader samples a texture itself. The following probes in `tests/tools` passed on both Vulkan and OpenGL.

| Program | Compiled operation and test |
|---|---|
| `dchd_normalmap` | 0x000 reads base, 0x030 reads normal, 0x060 keeps base alpha and 0x0c0–0d0 applies COL0. `normalmap_tint_probe.gd` checks two colours at two opacities, including a half-cycle scroll (4/4). |
| `dchd_dm` | The MAD subtracts base RGB times COL0.g, then MUL applies COL0.rgb. The alpha comes from COL0.w. `megiddo_dome_render.gd` varies texture alpha independently of tint (6/6). |
| `dchd_opd_constcolor` | 0xed0 tests resolved H2.w and 0xef0 selects COL0 for nonzero alpha. `constcolor_render.gd` checks transparent index, transparent palette, fractional and opaque samples (4/4). |
| `dchd_mask` and `dchd_opd_mask` | [Both mirror layers](../gimmicks/warpMirror.md#mask-clipping-2026-12-20) discard only zero mask alpha. `warp_mirror_mask_probe.gd` checks six pixels plus a half-weight reflection at mask alpha 1/255. |
