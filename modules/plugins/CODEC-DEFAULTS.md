# Recommended hardware conversion routes

A hardware codec declaration may add `defaultFor`, a nonempty unique subset of
its `directions`, using `decode` for IR-to-source and `encode` for source-to-IR.
The exact firmware Profiles in that declaration determine its scope. At most
one codec can be recommended for each Profile and direction. The codec may be
recommended in one direction only. Two overlapping recommendations make the
package invalid; there is no order-based winner.

`program.codecs` exposes the validated recommendation with its exact origin,
including parent manifest, configuration, entry and Profile identity. The
desktop chooses the current plugin recommendation when a conversion editor
opens. Graph generation and source parsing use their own directions. It waits
for the current codec catalog before enabling generation/automatic analysis;
closing or switching projects cancels obsolete requests. A failed or missing
selected codec is an explicit error, never a request to run another codec.

Old packages without `defaultFor` retain the explicit built-in compatibility
route. A non-hardware target already owns its direct graph/source protocol and
does not acquire a hardware codec selection. Existing programmatic calls that
omit `codecId` keep their compatibility semantics; caller-specified IDs always
retain their exact behavior. UI recommendation does not silently change an
Agent's or another client's explicit request.

The user can explicitly choose a compatibility parser/generator in the desktop.
Generated helpers belong to a particular dialect. A compatibility preview
states that its matching parser should be selected for reimport; the app does
not claim arbitrary helper dialects can be decoded interchangeably. Both
directions retain source files, unsupported-region diagnostics and the explicit
apply/export steps. Defaults do not turn code and graph into synchronized files.

The shipped Python hardware codec includes pitch, note playback and stop in
addition to the existing scalar/list/function/event conversion subset. Its
ordinary calls block according to the API. In cooperative event functions the
plugin emits nonblocking music calls followed by the Native scheduler's exact
music-generation wait token. This lets other event handlers run while music is
pending, and preserves cancellation/replacement of a sound generation. The
encoder recognizes the complete paired form; modified or missing waits do not
silently become an equivalent graph.
