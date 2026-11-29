# Package-owned C/C++ analysis configuration

A hardware catalog entry or a general target definition may declare
`languageServices.cpp`:

```json
{
  "engine": "clangd",
  "target": "wasm32-unknown-unknown",
  "cStandard": "c11",
  "cppStandard": "c++20",
  "defines": {"EXAMPLE_COMPONENT": "73"}
}
```

`cpu` is optional. The target and CPU are bounded argument values, not host
paths or command lines. Defines are bounded C identifiers and printable macro
values. The platform provides the shipped compiler, private snapshot directory,
builtin include directory and fixed freestanding flags. A package cannot inject
compiler arguments, driver paths, executables, clang plugins or project config.
Clangd performs analysis; it does not run the compiler described by the command.
An absent declaration produces an explicit unavailable diagnostic. Board names
and declaration-directory names cannot select a target, CPU or default macro.

The language worker resolves the exact plugin target and package locks. Its sync
response records the selected configuration and manifest digest. Queries after a
package changes require synchronizing the current target again. Plugin removal
does not select another board's configuration. The Native toolchain remains a
lazy shared cache and is not copied into each plugin or project.

Hardware catalog entries may separately declare `authoring` with `editors`,
`conversion`, `eventTypes`, `eventInputs` and `eventPresentation`. These use the
same event presentation contract as general target definitions. Input event kinds
must have explicit input lists; there is no implicit A/B or touch alphabet. The
platform does not derive event availability from an operation's spelling.

Absent authoring metadata leaves a code-only workspace, empty event choices and
no advertised conversion direction. This affects discovery and editor controls;
execution and conversion requests still pass their independent registry,
provider, snapshot and semantic validators. Existing source and graph data are
retained when capabilities become unavailable.
