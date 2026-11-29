# Package-owned WASM providers

Every verified Store ZIP may declare `manifest.providers`. Provider names,
protocols, command names and their implementations belong to the plugin. The
platform's WAMR executor knows only module bytes, a checksum and a JSON boundary.

```json
{
  "providers": {
    "example.calculate": {
      "engine": "wamr",
      "abi": "simforge.wasm-json/1",
      "entry": "providers/calculate.wasm",
      "protocol": "example.calculate/1",
      "commands": ["calculate"],
      "timeMs": 3000
    }
  }
}
```

The entry must be an ordinary listed `.wasm` member with the bundle's exact byte
count and SHA-256. Provider declarations are checked while verifying the bundle;
an absent engine, provider or command cannot select an implementation in the
executable. The requesting capability adapter must check its protocol and the
declared command before calling the generic executor.

The `simforge.wasm-json/1` memory ABI has exactly these callable functions:

```c
uint32_t sf_alloc(uint32_t bytes);
uint64_t sf_call(uint32_t pointer, uint32_t bytes);
void sf_free(uint32_t pointer);
```

Use `__attribute__((export_name("sf_alloc")))` (and the corresponding names) when
compiling with clang. The result packs its pointer into the low 32 bits and its
UTF-8 JSON byte length into the high 32 bits. Both regions must be inside the
module's memory. The host copies the response before releasing both allocations;
an echo provider may return the original input allocation. No trailing NUL is
required. Duplicate JSON keys, excessive nesting or an invalid response fail the
call. A capability protocol defines the request, response and diagnostic schema.

The module must declare one non-shared 32-bit memory with a maximum no greater
than 64 MiB. JSON requests and responses are limited to 2 MiB each, modules to
8 MiB (also subject to the 8 MiB transport frame after base64 encoding). No host
imports are available: no files, network, native pointers, environment variables,
threads or implicit WASI descriptor table. Plugin-local libc shims cannot grant
host access. A worker owns one module instance and is discarded on a trap or
transport failure. The default call deadline is 3000 ms; a declaration may request
10–30000 ms. The default remains 3000 ms. A provider must explicitly declare a
larger budget for expensive work; the host caps it and enforces an outer process
deadline and cancellation too.

The hardware conversion adapter captures the application's `wasmTimeoutSeconds`
from the application-level `settings.json` for each new conversion, overriding
the provider's declared request budget for this capability only. Its default is
60 seconds and the user can select 1–3600 seconds. Other WASM capabilities keep
their declared budgets. Editor IPC deadlines include the complete conversion
pipeline; cancellation does not wait for the configured budget to expire.

Start sections and the implicit initializer exports `__post_instantiate` and
`__wasm_call_ctors` are rejected. A C++ provider initializes its private runtime
once inside `sf_alloc` or `sf_call`, where the deadline is active. There is no
initialization path that runs unbounded before cancellation becomes available.

The exact bundle, profile, extension locks and composed registry are captured
before hardware conversion. Later calls use those bytes; replacing a ZIP cannot
change an existing capture. New captures revalidate the installed bundle. Results
include the provider's package, manifest and module digests plus the registry
digest. The platform does not choose a board by name or interpret its Python API.

The compatibility provider in `plugin-sources/python-compat` demonstrates a full
C++ converter, including its Python parser and helper source. Its build recipe
rebuilds libc++/libc++abi/libunwind for WAMR's legacy exception proposal. Those
sources are built into the plugin module, never linked into product executables.
The Native copies exist only in test targets for comparison. The independent C
fixtures additionally verify unfamiliar domains and commands, ZIP replacement,
missing packages, invalid declarations, traps and execution limits.

The pinned WAMR build applies the reviewed patches listed in `deps/wamr.lock.json`:
switch-interpreter exception dispatch must leave the handler-search loop, and a
rethrow must copy the saved payload after its tag. Nested catch/rethrow fixtures
exercise both paths. Windows diagnostic builds can enable `SF_WAMR_DIAGNOSTICS`;
release builds keep it off.

`simforge.program-conversion/2` captures the complete composed registry on the
first request to an instance, together with its SHA-256 `registryId`. Subsequent
requests send that identifier. Replacing the captured registry, referencing an
unknown identifier or using an identifier from another instance is rejected.
Protocol 1 continues to carry the full registry on each call; it cannot mutate
an instance's protocol 2 context. This is a transport optimization, with no
language or board rules in the host. The example provider also keeps one bounded
successful generation keyed by exact document, registry, output path, mode and
captured file bytes, including binary inputs. Different inputs are validated
again; failed generations are not cached.

Desktop source import uses `program.importStart`, `program.importResult` and
`program.importCancel`. A session owns one preview and the service owns at most
four. The worker receives immutable inputs and its own registry/provider scope;
it cannot access a mutable editor session or write project files. Polling leaves
the service available while a plugin executes. Cancelling or replacing a preview
interrupts the isolated process's I/O, confirms its termination and joins the
background work. Existing per-call WASM time and memory limits still apply.
Cancellation uses the platform's shared `sf/cancellation.h` token and callback
contract, implemented with existing threads, mutexes and atomic state. It does
not require `std::stop_token` or `std::jthread`, which are absent from the current
Linux standard library. Callback unregistration waits for an in-flight signal;
callbacks are bounded pipe interruptions and must not reenter the same source.

A completed result includes `previewToken`. `program.importApply` accepts that
receipt after checking ownership, preview identity, explicit loss acceptance,
the current revision, exact installed package/extension locks and the entire
captured file map. Even an added optional dependency invalidates the receipt.
Application returns an unsaved, undoable proposal without rerunning conversion;
it never saves files automatically. Project close and `program.importClose`
discard the receipt. The synchronous preview/apply APIs remain for older Native
callers; desktop clients use the cancellable flow for both WASM providers and
results produced by a separately selected encoder.

For protocol 2, the platform first requests the provider's declared
`program.operations` catalog when available, capturing the immutable registry
before source work. Each request keeps its existing deadline and cancellation
checks. Policy loading and parsing a complete program therefore use separate,
bounded operations. Providers without that command keep their original capture
path. The module borrows its private immutable registry during a request;
protocol 1 still uses that request's own registry and cannot replace protocol 2
state. Generation reuses the exact serialized registry for provenance hashing.
