# Declared output channels

Migration target for PLAN 13.132: the simulation world has no implicit lights,
primary display, brightness control or speaker. Every captured plugin declares
its output identities, write indices, types, limits, initial/disconnected values
and stop policy. The package owns firmware APIs and the mapping to visual and
audio primitives. Missing plugins and obsolete I/O ABI versions fail explicitly.

The common channel kinds are boolean, integer, number, UTF-8 string, fixed-size
binary buffer and timestamped scalar signal. Binary buffers carry no assumed
pixel dimensions or colour count; layout belongs to the package's presentation
declaration. A signal has an explicit scalar value type and retains its last
256 transitions with a per-channel sequence and virtual timestamp. The platform
assigns sequence numbers; plugins supply values, never history records.

`onStop` is `retain` or `disconnect`. Stops release transient outputs without
running plugin finalizers. Disconnecting an output uses its declared value and
disabled writes are validated but ignored. Changing one channel cannot reset a
different display, light strip, scalar output or signal.

The World/VM use only declared scalar and byte writes, observation v3 and
`simforge.io/4`. Current packages provide firmware wrappers and explicit visual
bindings. A foreign package exercises five lights, two surfaces and two signals
without default board channels. Conversions, save/reopen, switch-off,
stop/reset/replay, Agent observations and strict malformed-state rejection are
required before calling the migration complete. `OutputChannels` alone does not
prove that existing runtime and presentation paths have migrated.
