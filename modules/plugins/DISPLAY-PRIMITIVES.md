# Package display APIs and stateless primitives

These primitives were introduced with `simforge.io/2`. Current hardware packages
require `simforge.io/4` in both the catalog and manifest; versions 1, 2 and 3 are
rejected during discovery. Rebuild packages with their own firmware wrappers,
typed inputs and primitive calls; changing the version string alone is
insufficient. See `INPUT-CHANNELS.md` for the current input migration.

Firmware-facing display methods and defaults are plugin code. The application
does not register `gui.Image`, `_sfdisplay` or a Native global background color.
Packages choosing the current firmware subset ship `gui.py` and `_sfdisplay.py`
under their selected runtime root. Each run gets fresh module state. A missing
package cannot obtain these names from a host fallback.

The plugin wrapper checks its declared display capability, owns its matte color,
selects font sizes and passes explicit buffer dimensions to Native primitives.
`gui.Image.load` enforces the firmware subset's `resources/` path and reserved
invert behavior. It reads from the immutable snapshot stream, then hands captured
bytes and its chosen matte to the decoder. It cannot open an arbitrary host path.

The following low-level interfaces work independently of a hardware world:

```python
pixels, width, height = _sfimage.decode(png_bytes, matte_rgb565)
_sfgraphics.geometry(buffer, (width, height), kind, parameters, rgb565)
_sftext.mono(buffer, (width, height), text, x, y, mode, spacing=False)
_sftext.color(buffer, (width, height), text, x, y, rgb565, size, wrap)
```

PNG input is bytes or bytearray, at most 2 MiB; dimensions are bounded to
1024×1024 and inflate output to 8 MiB. The decoder validates CRC and format, returns
managed RGB565 little-endian storage, and receives its matte on every call. There
is no file name, current board, framebuffer or background state in the decoder.
Transparency compositing and grayscale/palette/16-bit/Adam7 support use the locked
LodePNG decoder. The plugin builds a firmware `FrameBuffer` from the returned
storage and dimensions.

Geometry uses an explicit writable RGB565 buffer, dimensions 1..1024 and at most
1 MiB of pixel storage. Kind 0 is a circle, 1 filled circle, 2 a masked quarter
circle, 3 triangle, 4 filled triangle and 5 rounded rectangle. Pixel construction,
clipping and integer division preserve the pinned existing primitive behavior;
the caller owns API names, defaults, capability checks and publication. Its
temporary canvas carries every buffer and dimension; interleaving different
surfaces cannot change another surface's geometry.

Text uses the bundled Unifont glyphs. Mono buffers use MONO_VLSB and heights that
are multiples of eight; text modes 1..4 are opaque, reverse, transparent and XOR.
The primitive returns its rendered width. Color text receives font size 8..64
and wrap explicitly. Both paths validate dimensions, buffer length, integer
ranges, UTF-8 and the bounded font repertoire. Firmware defaults such as a 128×64
mono screen, 24-pixel color font or spacing between glyphs are in the plugin.
The Native board I/O module contains no text implementation or vendor defaults.

Migration from version 1: replace `_sfio.mono_text(buffer, text, x, y, mode)`
with `_sftext.mono(buffer, dimensions, text, x, y, mode)`; the calling plugin must
pass its own dimensions and optional spacing. Replace `_sfio.color_text(buffer,
text, x, y, color, wrap)` with `_sftext.color(buffer, dimensions, text, x, y,
color, size, wrap)`, choosing the font size in the plugin. Ship `gui.py` and
`_sfdisplay.py` inside each selected runtime root if the firmware requires those
APIs. Native no longer supplies them, their background state or path policy.
Public firmware names and defaults can remain compatible through those wrappers.

Native generic primitives retain resource bounds. Other compatibility World
channels and renderer observation fields remain tracked separately; these APIs
do not claim every historical interface has been generalized.
