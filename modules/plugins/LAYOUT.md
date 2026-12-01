# Installed plugin layout

All plugin domains use the same executable-relative root:

```text
plugins/
  <manifest-id>/
    <main-package>.zip
    extensions/
      <extension>.zip
```

The parent name is the exact lowercase manifest ID, using a portable ordinary
directory. There must be one main ZIP per parent. More than one disables that
parent; the loader does not choose by filename, version, or modification time.
Discovery is bounded to one directory level. ZIPs at the root, nested main
plugins, mismatched parents, and links do not become executable plugins.
Non-ZIP notes and settings are not package candidates.

Discovery memoizes verified domain classifications per process using ordinary
file metadata, so stage ticks do not repeatedly hash unrelated hardware ZIPs.
This is only a scan hint: each domain adapter reopens current package bytes,
checks its parent identity again and validates integrity and exact locks before
use. A same-size/same-time domain change may stay hidden until restart; cached
classifications never grant permission to execute changed bytes. Invalid or
missing candidates are not reused as verified execution snapshots.

Both general and hardware adapters consume `installed_bundles` and retain their
domain contract validation. A valid package from the other domain is ignored by
that adapter, rather than reported as a broken package. The service's common
inventory combines both validated domains. Capability-specific APIs remain
separate; sharing a directory does not turn hardware into a stage runtime.

An extension catalog is scoped to the exact primary package ID. Compatible ABI
values do not grant access to another parent's directory. Project locks remain
`{id, version, digest}` and are independent of ZIP filenames, so moving an
unchanged package into its parent directory does not change project identity.
Selected extension locks are exact and follow the primary lock; missing,
changed, duplicate or incompatible extensions disable the captured capability.
Native imports write into that parent's `extensions/` only.

The existing `simforge.components/1` adapter supports bounded synchronous pure
scalar expressions in plugins that explicitly declare its ABI. Hardware packages
now have the same installation and parent boundary, but hardware driver and
device extension protocols still require domain adapters. Merely copying a
driver ZIP does not advertise unimplemented operations, buses or capabilities.

Development output uses the same layout under repository `plugins/`. Hardware
references remain in `hardware/`; plugin sources remain in `plugin-sources/`.
Private board references and device-specific backup directories are not exported.
Only complete Flash recovery images explicitly selected by the hardware firmware
inventory may enter a hardware ZIP after chip, size and digest validation. This
does not include photographs, ROM/eFuse dumps or later user backups. New application
backups live under `plugins/<manifest-id>/hardware-firmware-backup/<backup-id>/`;
the legacy root-level `hardware-firmware-backup/` remains readable. Neither location
is retired or moved by plugin publication. Linux deb uses its user-writable
application data root rather than `/usr/lib/sim-forge` for these mutable files.

`scripts/plugin_layout.mjs` preflights every destination before writing. Export
and each target runtime have independent captured inventories. Only known old
generated ZIPs whose bytes match that inventory are retired from legacy flat
`plugin-packages/`, `hardware-plugins/`, runtime `hardware/` and global extensions.
Unknown, modified, linked or cleanup-blocked paths are retained. No installed
product fallback reads those legacy roots. Manually installed old packages can
be moved unchanged to the correct parent; do not merge two main ZIPs in one
parent. Existing release archives remain immutable.
