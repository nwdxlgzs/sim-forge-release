# Plugin function presentation capabilities

A target registry entry may declare `functionTypes` (unique subset of int, float, bool, string, list, value), `functionLabels` (boolean) and `functionScheduling` (unique subset containing run-to-yield). Legacy targets keep their original five value types and no label/scheduling controls. These generic capabilities never identify a board, stage or source language.

When declared, graph functions and parameters may carry a bounded optional `label`, independent of their stable identity and valid source `name`. Functions may declare `scheduling: "run-to-yield"`. Codecs own the representation in their source dialect and runtime behavior. The host renders labels and editing controls, preserves IDs and argument mappings, and refuses undeclared features. Typed scalar `value` is mapped by the stage adapter to portable IR `scalar`; lists and objects remain distinct.

Portable structured IR v2 permits optional symbol/function labels and function scheduling. Binding identities, source symbols and declaration order remain authoritative. A decoder must either preserve these fields and re-lower identically or reject conversion; silently dropping scheduling is invalid. Timing, yielding and quotas remain part of the exact package semantics profile, not an implicit guarantee by the host.
