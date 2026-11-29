# Typed plugin input channels

Hardware packages declare `simforge.io/4` consistently in the catalog and
manifest. Observation schema 3 carries every runtime input in `state.inputs`.
There are no mandatory button names, light channel or separate sensor slots.
An empty input list produces an empty map. Uninstalled packages provide no
implicit input implementations.

```json
{"inputs":[
  {"id":"latch","type":"boolean","readIndex":42,"initial":false,
   "disconnected":false,"pressedValue":true,"releasedValue":false},
  {"id":"count","type":"integer","readIndex":91,"minimum":-20,
   "maximum":20,"initial":-9,"disconnected":0},
  {"id":"probe","type":"number","readIndex":92,"minimum":-2,
   "maximum":2,"initial":1.25,"disconnected":0}
]}
```

IDs and read indices are unique within a Profile. At most 1024 inputs and
indices 0..65535 are allowed. Boolean values remain booleans; integers cannot be
floats or booleans. Bounds are finite; integer channels support signed values
within ±4294967295 and engineering numbers within ±1000000. Initial,
disconnected and optional distinct press/release values satisfy the same type
and range checks. Boolean channels do not declare numeric limits. Labels and
units belong to the plugin. Numeric `sensors` are optional editor views whose
identity, index, range and initial value must match a canonical input.

`_sfio.input(index)` returns bool, int or float according to the captured channel
and current value. It rejects unknown or out-of-range indices before narrowing
to a Native int. `_sfio.sensor` remains a numeric-only primitive. Native stores
values, orders input events and applies declared disconnected values; it does
not invert button polarity, count presses or select a light API.

The package-owned `_sfboard.py` bridge supplies the supported firmware's read
conventions and button objects, history, counter saturation and soft callbacks.
It uses the generic poll/schedule/model primitives, resets on each run, and can
be replaced with another implementation. The host no longer registers this
module or contains its two-button callback state. Firmware wrappers may retain
their public names independently of the platform ABI.

Agent definitions and control bindings refer to declared channels, including
boolean channels with arbitrary names and initial states. Switches refer to the
same inputs; disconnected values are explicit plugin data. Observation guards
check the complete input map against the captured Profile, rejecting missing,
extra, mistyped and out-of-range values. Snapshot inputs and replay preserve
the canonical values.

Versions 1 and 2 require rebuilt runtime wrappers and declarations. Merely
changing the manifest string is insufficient. New observations include
`schemaVersion:3`; consumers read `state.inputs` rather than the removed
`state.buttons`, `state.light` and `state.sensors` aliases. User project files
are retained. RGB and primary display/audio output channels still have older
constraints tracked by PLAN 13.132; this input migration does not finish those
output boundaries.
