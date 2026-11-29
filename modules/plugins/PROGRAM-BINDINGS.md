# Named input bindings

The optional `programBindings` in a `simforge.authoring/1` view uses `simforge.program-bindings/1`. It associates an existing operation's string input with a named collection. Scopes contain zero paths for project-wide choices, or exact source/graph paths for local choices. A scope declares collections of `{value,label}` pairs; the value is the code binding, while the label is editable display text. Local values shadow identical global values without changing their identity.

The platform validates the operation/input against the current registry, bounded scopes and collections, and literal identities. It offers named string literals in Blockly, node/flow properties, and searchable node presets. Dynamic expressions remain valid input connections. Missing values remain visible with their original identity; the editor must never silently replace them with another choice. There is no platform knowledge of stage APIs, actor names, GPIOs or variable semantics.

Metadata belongs to the verified target and captured authoring result. It is cleared when a project is accepted and refreshed from its plugin-owned documents. Changing labels does not change program literals. Creating, renaming, changing scope or deleting declarations is the plugin's responsibility, including source/graph reference validation and an atomic unsaved proposal.

Authoring actions may declare a form of at most 16 existing scalar fields. An inspector can declare a bounded scalar sequence with set/add/remove/move/clear action IDs. The host renders the form or paginated rows, submits bounded scalar arguments, and applies only the checked plugin proposal. A failed or stale operation preserves current files. Explicit Save remains required.
