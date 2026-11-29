# Lua plugin backend

The C++ workers embed Lua 5.5.1 from `deps/lua.lock.json`. No external Lua
executable, Node.js or host Python is needed. A plugin may declare
`cli: {runtime: "lua", entry: "cli/main.lua", protocol: "simforge.plugin-cli/1"}`.
Hardware packages use `simforge.hardware-cli/1`; component extensions may declare
a `.lua` runtime member. Existing JavaScript and WAMR providers remain supported.

Define synchronous `handleRequest(request)` (or the declared codec handler).
Return JSON tables; empty tables are objects. `sfJson.array(table)` explicitly
marks arrays, including empty arrays. `sfJson.null` preserves null values.
`sfJson.decode(text)` and `sfJson.encode(value)` provide bounded JSON conversion.
Sparse/mixed arrays, cycles, functions, custom metatables, non-finite numbers,
nil results and integers outside signed 64-bit range are rejected.

The same captured-package capabilities as JavaScript are available:
`sfReadPackageText`, `sfParsePython`, `sfValidatePortableIR`,
`sfExtensionCatalog`, `sfCallExtension`; import handlers additionally receive
`sfReadImportText` and `sfPrepareImportMedia`. Only immutable locked resources
are reachable. File paths supplied by scripts never become host paths.

Each request has a shared one-second deadline and 64 MiB allocator budget.
JSON input/output is limited to 1 MiB and depth 192; parser/IR call quotas match
JavaScript. Instruction hooks stop loops. No io, os, package, debug, coroutine,
dynamic loader, binary chunks, protected-call loop or manual GC control is
exposed. Component calls respect their parent's wall-clock deadline.
Workers still support termination by their calling task; process isolation alone
is not presented as a sandbox for arbitrary Native code.

These are plugin-authoring engines. Lua user-project execution on a physical
board still requires that board's matching Lua firmware and bindings.
