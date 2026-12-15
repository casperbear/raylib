# casperbear/raylib fork

Fork of raysan5/raylib (`upstream` remote) used by MixMage (`D:\backup\projects\MixMage`).
Public repo (github.com/casperbear/raylib): keep this file and everything committed here free of personal information
(people's names, family, e-mail addresses, user-profile paths such as `C:\Users\...`).
Upstream is merged periodically via GitHub "Merge branch 'raysan5:master' into master".
After a merge, `src/raylib.h`, `src/raymath.h`, `src/rlgl.h` and the built `raylib.lib` are copied
into `MixMage/RayLib/include` and `MixMage/RayLib/lib`.

To see everything the fork changes: `git diff upstream/master master -- src`.

## Checklist after merging upstream

1. Check whether upstream changed the originals of the fork's copied functions (table below).
   `git diff <previous merged upstream commit> <new upstream commit> -- src/rlgl.h src/rtextures.c src/rmodels.c`
2. Grep for new positional `Texture` initializers, e.g. `(Texture2D){ id, 1, 1, 1, FORMAT }`.
   `slices` is deliberately the LAST field of `Texture` so such initializers keep working (slices = 0).
   Never move it before `format`.
3. Rebuild `raylib.lib`, copy the three headers and the lib into MixMage.
   Claude's build (2026-10-08): `MSBuild.exe projects\VS2022\raylib\raylib.vcxproj /p:Configuration=Release
   /p:Platform=x64` (VS2019 MSBuild); built alone, the project writes to `projects\VS2022\raylib\build\raylib\bin\x64\Release`
   (gitignored; the human's .sln build uses `projects\VS2022\build`). Runtime: /MT (LIBCMT), as before.
4. `projects\VS2022\raylib\raylib.vcxproj` defines `GRAPHICS_API_OPENGL_43` in every configuration (fork, 2026-10-27;
   upstream: `_33`): keep it if upstream touches those lines. MixMage's own project defines it too.

## Fork-only API (texture arrays and mipmap control)

`Texture.slices`: 0 = ordinary 2D texture, > 0 = `GL_TEXTURE_2D_ARRAY` with that many layers.
Requires GL 3.3 / ES 3; the functions warn and return 0 on GL 1.1 / 2.1 (compressed arrays: GL 4.3 build).

| Fork function | File | Copied/derived from upstream |
|---|---|---|
| `rlEnableTextureArray(id)` / `rlDisableTextureArray()` | rlgl.h | `rlEnableTexture` / `rlDisableTexture` |
| `rlTextureArrayParameters(id, param, value)` | rlgl.h | `rlTextureParameters` |
| `rlLoadTextureArray(data[], w, h, format, slices)` | rlgl.h | `rlLoadTexture` (uncompressed only, level 0 only, NEAREST + REPEAT) |
| `rlLoadTextureArrayFromAtlas(data, w, h, format, columns, rows)` | rlgl.h | `rlLoadTexture`; slices read row by row, left to right, via `GL_UNPACK_ROW_LENGTH/SKIP_*` |
| `rlGenTextureArrayMipmaps(id, w, h, format, *mipmaps)` | rlgl.h | `rlGenTextureMipmaps` |
| `rlGenTextureMipmapsEx(..., mipmapsDesired)` | rlgl.h | `rlGenTextureMipmaps`, caps `GL_TEXTURE_MAX_LEVEL` |
| `rlGenTextureArrayMipmapsEx(..., mipmapsDesired)` | rlgl.h | `rlGenTextureMipmaps`, caps `GL_TEXTURE_MAX_LEVEL` |
| `ImageMipmapsEx(image, mipmapsDesired)` | rtextures.c | `ImageMipmaps`; first half of levels use `ImageResize`, the rest `ImageResizeNN` |
| `LoadTextureArrayFromImages(images, count)` | rtextures.c | `LoadTextureFromImage`; all images must match size/format/mipmaps; source mipmaps ignored (level 0 only) |
| `LoadTextureArrayFromAtlasImage(atlas, columns, rows)` | rtextures.c | `LoadTextureFromImage`; width/height = one slice |
| `GenTextureArrayMipmaps`, `GenTextureMipmapsEx`, `GenTextureArrayMipmapsEx` | rtextures.c | `GenTextureMipmaps` |
| `SetTextureArrayFilter(texture, filter)` | rtextures.c | `SetTextureFilter` |
| `SetTextureArrayWrap(texture, wrap)` | rtextures.c | `SetTextureWrap` |
| `rlLoadTextureArrayCompressed(data, w, h, format, slices, mipmapCount)` | rlgl.h | new (2026-10-27): `glTexStorage3D` (immutable, exactly mipmapCount levels) + `glCompressedTexSubImage3D` per slice and level; data = the slices one after another, each with all its levels (DDS array layout); GL 4.3 build only |
| `LoadTextureArrayFromDDS(fileName)`, `LoadTextureArrayFromDDSMemory(data, size)` | rtextures.c | new (2026-10-27): DDS with a DX10 header, `DXGI_FORMAT_BC7_UNORM` (98) 2D arrays only, the file's mip levels; size and level count validated |

`PIXELFORMAT_COMPRESSED_BPTC_RGBA` / `RL_PIXELFORMAT_COMPRESSED_BPTC_RGBA` (BC7, 2026-10-27) is appended LAST to both pixel
format enums, so upstream values and the `>= COMPRESSED_DXT1_RGB` "compressed" checks keep working. Upstream functions that
learned it: `rlGetGlTextureFormats` (`GL_COMPRESSED_RGBA_BPTC_UNORM`, `GRAPHICS_API_OPENGL_43` only), `rlGetPixelFormatName`,
`rlGetPixelDataSize` (16-byte blocks; `GetPixelDataSize` only calls it since upstream 8122b664). rltexgpu.h (raylib's
compressed-texture file loaders) knows nothing of DX10 headers or BC7.

## Fork-only API (kerning, 2026-10-08)

`Font.kerningCount` / `Font.kernings` (`KerningPair { first, second, amount }`: glyph indices into `Font.glyphs`, whole
pixels at the loaded size (drawn at `baseSize`), sorted by first then second): the LAST fields of `Font`, so positional initializers keep working.
Filled in `LoadFontFromMemory` (TTF/OTF only) by static `LoadFontKerningData` (rtext.c): glyphCount^2 lookups through
`stbtt_GetGlyphKernAdvance` (~0.2-3 ms per font for ASCII; skipped above `FONT_KERNING_MAX_GLYPHS` 1024 or without kern / GPOS
tables), amounts rounded, zero pairs dropped. `GetGlyphKerning(font, codepoint, nextCodepoint)` (public) and static
`GetKerningByIndex` (binary search). Not exported by `ExportFontAsCode`; BMFont / image / BDF / default fonts have none.

## Fork-only API (exact refresh rate, 2026-10-11)

`GetFloatMonitorRefreshRate(monitor)` (rcore_desktop_glfw.c; GLFW platform only, the other platform files don't define
it): Windows only, 0 elsewhere or on failure. Static `Win32GetDisplayRefreshRate`: `QueryDisplayConfig` active paths, the
one whose source GDI name (`DisplayConfigGetDeviceInfo`) equals `glfwGetWin32Adapter` ("\\.\DISPLAY1"); rate = target
mode vSyncFreq, else the path's refreshRate. Windows may round them (the human's 1920x1200 monitor: 60/1 in both for
154 MHz / (2080 x 1235) = 59.950 Hz). The real rate, pixelRate / (totalWidth x totalHeight), stays commented out: as
MixMage's frame cap (2026-10-11, V-Sync, 5 s average in the F11 overlay; on an AMD RX 460, the human's GPU until 2026-11:
AMD and NVIDIA drivers seem to behave differently, not rechecked on the RTX 3060 since) 59.950 gave 59.5-59.9 fps (0-2 dropped frames
per 5 s), the rounded 60 a steady 59.95 with an occasional single drop (59.77 = one per 5 s window). The
Win32 structs are hand-declared with plain C types (no windows.h, as in win32_clipboard.h); sizes and offsets were
checked against the SDK with a compile-time sizeof / offsetof test (2026-10-11).

## Fork changes inside upstream functions / settings

- Kerning (rtext.c unless noted): `LoadFontFromMemory` (calls `LoadFontKerningData`, its TRACELOG line shows the pair
  count), `UnloadFont` (frees `kernings`), `DrawTextEx`, `DrawTextCodepoints`, `MeasureTextEx`, `MeasureTextCodepoints`
  (a `previousIndex` per line adds the pair amount before each glyph, reset at '\n'), `ImageTextEx` (rtextures.c, via
  `GetGlyphKerning`, must stay in step with `MeasureTextEx`, which sizes its image). After an upstream merge, check
  these functions for upstream changes and for new text loops over `advanceX` that should kern too.
- `LoadFontData` (rtext.c): glyph `advanceX` rounded to the nearest pixel (`+ 0.5f`, both branches) instead of upstream's
  truncation (2026-10-08; upstream master still truncates). Measured on a 44-character pangram: truncation made it 18-30
  px narrower than the exact sum (7-12% at sizes 16-20), rounding within +-5 px.

- `rlGetPixelDataSize` (rlgl.h; public since upstream 8122b664, which also made `GetPixelDataSize` call it): the fork only
  adds `RL_PIXELFORMAT_COMPRESSED_BPTC_RGBA` to the 16-byte case. Compressed sizes must stay whole 4x4 blocks:
  `rlLoadTextureArrayCompressed` steps through the DDS data by them (a bpp formula undercounts levels with a side not a
  multiple of 4, e.g. BC7 8x10 or 4x5 mips, and misreads every later level and slice). 8122b664 had put a bpp formula back;
  the fork kept the blocks until upstream restored them in ca159bac (2026-12-02, after the fork's report on PR #6457).
- rltexgpu.h (not changed by the fork; raylib's compressed-texture file loaders, LoadImage's .dds / .ktx / .pvr path, unused
  by MixMage): since upstream 463568d7 (#6461, the human's PR, 2026-12-02) the DDS / KTX / PVR loaders copy the whole mip
  chain as `rlLoadTexture` reads it, and its own `get_pixel_data_size` mirrors ca159bac. Left upstream (named in #6461's
  description): ASTC 8x8 counted as 4 bytes per 4x4 block (right only for sides that are multiples of 8; the ASTC loader's
  own size line likewise) and PVRTC levels below 8x8 (stored as 8x8 = 32 bytes, counted as 8).
- WAV loading (raudio.c, 2026-11-30): upstream c2874104 made `LoadWaveFromMemory` keep the file's `bitsPerSample` and read
  raw frames, but a Wave's sampleSize means u8 / s16 / f32 to `LoadSoundFromWave`, `WaveFormat` and `LoadWaveSamples`:
  24 / 32-bit integer PCM and 64-bit float became noise (24-bit over-read its buffer), A-law / mu-law / ADPCM were never
  decoded. The fork reads raw frames only for 8 / 16-bit PCM and 32-bit float (by `translatedFormatTag`) and has dr_wav
  convert the rest: to f32 above 16 bits, else to s16. Streamed music (`LoadMusicStream`, `LoadMusicStreamFromMemory`):
  `UpdateMusicStream` reads WAV only as s16 or f32, so sampleSize = f32 above 24 bits, else s16 (upstream: the file's size,
  24 -> 16; 8-bit, A-law and mu-law streamed noise, ADPCM silence, 64-bit float corrupted the heap). Checked with a probe
  DLL (all of those encodings, mono and 24-bit stereo; ADPCM bit-exact against its encoder; 2026-12-03 also streamed,
  heard through an audio stream processor). Proposed upstream in #6463, not merged.
- `DrawMesh`, `DrawMeshInstanced` (rmodels.c): bind a material map with `slices > 0` as a texture array.
  Convention: per-vertex slice in `texcoords2.x` (DrawMesh), per-instance slice in `transforms[i].m3` (DrawMeshInstanced).
- `CameraMoveToTarget` (rcamera.h): early return when `delta == 0`.
- `rlEnd` (rlgl.h): depth increment `1/10000` instead of `1/20000`.
- raymath.h: `RAYMATH_USE_SIMD_INTRINSICS` defaults to 1.
- config.h: `RL_CULL_DISTANCE_NEAR 0.125`, `RL_CULL_DISTANCE_FAR 2000.0`, `SUPPORT_SCREEN_CAPTURE 0` (no F12 screenshots).
- external/stb_truetype.h (v1.28, 2026-11-12, merged 2026-11-29), `stbtt__GetGlyphGPOSInfoAdvance` + new static
  `stbtt__IsGPOSKernLookup` (2026-10-10, "Fork" comments): only lookups of 'kern' features (any script), the first
  applying subtable of each lookup summed over the lookups (upstream: the first subtable covering glyph1 in any pair
  lookup, an unsupported one aborts with 0). Since v1.27 / 1.28 upstream itself follows extension lookups (type 9; the
  fork's own version was replaced by upstream's in the merge), accepts GPOS 1.1, value format 68 (XAdvance +
  XAdvDevice) and falls back to 'kern' when GPOS gives 0 for a pair (`stbtt_GetGlyphKernAdvance`). Still unsupported:
  other value formats. If upstream stb updates this function again, re-apply by hand. v1.26 fork vs v1.28 fork
  (2026-11-29, probe DLL): identical glyph indices, metrics, 24 px bitmaps and all ASCII kerning pairs on the 30 MixMage
  candidate fonts.
- raylib.h: `InitWindow` comment notes that 0 width/height opens fullscreen.
- `SetTargetFPS` (rcore.c, raylib.h): `float fps` instead of `int` (2026-10-11; `CORE.Time.target` was already a double),
  for fractional rates and MixMage's planned adaptive frame cap. `fps < 1` still means no limit; int callers (examples,
  automation event playback) convert implicitly.
- `LoadFontEx`, `LoadFontFromMemory`, `LoadFontData` (rtext.c, raylib.h): `float fontSize` instead of `int` (2026-10-18;
  stb_truetype's scale was already a float), for fractional sizes: stb_truetype does not hint, so MixMage picks the size
  whose x-height is a whole number of pixels. Glyphs and kerning (`LoadFontKerningData`, float too) use the exact size;
  `Font.baseSize` = the size rounded (`+ 0.5f`), also used inside `LoadFontData` for the space glyph images and the
  "glyph height is bigger" warning; `GenImageFontAtlas` keeps `int` and gets baseSize. Drawn at baseSize the atlas is
  1:1. Integer sizes behave as before; int callers convert implicitly.

## Known upstream bugs not affecting MixMage

Left unfixed in the fork; recheck after each merge whether MixMage now uses the code or upstream fixed it.

- `ImageDrawImagePro` (rtextures.c, rework 6177b477 of 2026-12-09, marked WIP). MixMage calls none of its users (2026-12-10).
  The human's PR #6484 (717d1cc1, merged 2026-12-15) fixed the unrotated path's rows stopping at their first transparent
  pixel and the rotated path's `imSrcMod` leak at its early `return`; its description names the rest:
  - Rotated path: samples `src` with the resized copy's srcRec / stride (scale + rotation wrong); the axis-aligned
    destination crop runs first (shifts / stretches near the edges).
  - Unrotated path: without blending (opaque source format, tint alpha 255) the tint's RGB is ignored (memcpy and
    `colBlend = colSrc`); the rotated path applies it.
- rltexgpu ASTC 8x8 / PVRTC small levels: see rltexgpu under "Fork changes inside upstream functions / settings".
