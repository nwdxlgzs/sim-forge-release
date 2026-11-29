# Package-owned firmware runtime models

WAMR is embedded as the `simforge.wasm-json/1` executor described in
`WASM-PROVIDERS.md`. A plugin can build its algorithms from C/C++ to WASM and
ship that module with its provider declaration. No board or language identity
selects an implementation in the executor. Python firmware compatibility models
run in the already embedded MicroPython VM; a host CPython install is not used.

Hardware catalogs can select a `runtimeRoot`, for example
`runtime/profiles/current/`. This must be a portable directory inside the verified
package's `runtime/` tree. Only Python modules below that root are mounted under
the VM's private runtime import directory. A missing selection uses `runtime/`
for existing packages. Parent and extension loading use the same loader; an
extension cannot replace a selected parent module. Roots are bounded to 128
modules, 1 MiB per member and 8 MiB total. File integrity remains checked by the
Store ZIP manifest. A selected root cannot be empty or traverse directories.

An optional `_sf_bootstrap.py` in the selected root runs before user code, inside
the run's exception boundary. It initializes firmware objects and model sampling
before the first user import. A startup exception fails the run. Neither an
unselected Profile directory nor a built-in board implementation is substituted.
Models are newly initialized for every run and replay.

The `simforge.io/4` module `_sfio` provides typed channel reads, JSON scalar
writes, full fixed-size byte writes and declared-output queries. Firmware display,
RGB, brightness and audio APIs live in the selected package wrappers. Stateless text, geometry and byte image
decoding use the interfaces in `DISPLAY-PRIMITIVES.md`, with dimensions supplied
by the plugin. Model lifecycle primitives include:

```python
io.poll(callback)                 # callback(), at most 8 distinct subscriptions
io.unpoll(callback)               # removes this exact subscription
io.schedule(callback, argument)   # bounded MicroPython soft callback queue
io.event_reader(callback)         # optional legacy event reader(kind, selector)
```

Poll hooks execute once per virtual time boundary, without reentering themselves.
They are held as GC roots. Registration during a poll takes effect at a later
poll; the current callback snapshot remains rooted. A caught hook exception
releases the reentry guard. Hook bookkeeping does not manufacture virtual time;
explicit delays still advance time. VM cancellation checks continue during hook
execution, including an infinite Python loop. Hooks should do short sampling and
schedule user callbacks rather than block. The legacy event reader must return a
bool; its input meaning and validation belong to the package. New graph event
programs can supply input readers directly through `_sfevents.run_inputs`.

`_sfraster` is a stateless RGB565 primitive module. `draw(buffer, spec, op,
coordinates, color[, fill])` draws a point, line, rectangle or circle (op 0..3).
`text(buffer, spec, text, x, y, size, color)` uses the bundled Unicode font.
`spec` contains physical width, height, rotation 0..3 and pen width 1..16. Buffers
and arguments are checked on every call (at most 1 MiB, dimensions at most 1024).
The caller owns the buffer, palette, defaults, background, publication timing and
firmware method names. There is no K10 screen object or fixed K10 framebuffer in
the host.

The main-board packages now own their motion range/offset/quantization,
magnetometer signs and calibration limitations, touch thresholds/history and
callbacks, K10 cached sampling and vendor API signatures. `runtimeKind` no longer
selects a VM implementation. Existing World compatibility input/output and
observation channels still have historical constraints; this
migration does not claim every platform boundary has been generalized.

The Python conversion provider's request protocol carries captured files in
`args.filesBase64`. PNG and other binary project resources must not be dumped as
UTF-8 JSON strings. The plugin decodes the file map before invoking its own
converter; it also accepts the earlier text-only `files` map for existing direct
clients, and rejects an ambiguous request containing both. Generic WAMR memory,
JSON and deadline limits remain unchanged. Execution failures return a conversion
diagnostic with captured provider provenance instead of a generic project I/O
error. Neither errors nor missing providers invoke a Native fallback.
