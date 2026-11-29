# Plugin-owned operation editing

An operation registry target definition can provide `operationUI`, keyed by an
operation available to that target. The host compiles these declarations into
Blockly blocks, node and flow properties, creation menus, defaults and choice
labels. The registry operation ID, value types, codecs and runtime remain
authoritative. This presentation cannot add execution permissions or an API.

```json
{
  "operationUI": {
    "plugin.instrument.read": {
      "message": "Read channel %1 with gain %2",
      "category": "Instrument",
      "colour": "#39a088",
      "fields": [
        {"key":"channel","label":"Channel","kind":"choice","initial":"warm",
         "options":[{"value":"warm","label":"Warm"},{"value":"cool","label":"Cool"}]},
        {"key":"gain","label":"Gain","kind":"expression","type":"int","initial":7}
      ]
    }
  }
}
```

This example describes a graph shape; a plugin still needs a codec and a runtime
that accept its exact fields. Older scalar-call codecs expect expression
arguments and do not gain scalar choice arguments from a UI declaration.

The message uses each `%1` … `%N` placeholder exactly once. Fields are ordered;
their original keys, including camel case, are retained in the graph. Keys must
be distinct identifiers, also distinct after uppercasing for Blockly. Choice
values are stable IDs and labels are display text. A choice can provide
`initials` for expression fields, for example a text-output choice can initialize
its value with a string. Changing such a choice explicitly replaces the affected
defaults. Other fields and expression identities remain unchanged.

Expression types are `int`, `float`, `bool`, `string`, `list`, `value`, `number`
or `any`. Integer defaults are signed 32-bit; numeric defaults are finite. A list
default contains at most 256 scalar values. `value` and `any` defaults are scalar;
their accepted connections follow the normal graph type rules. Optional
`colourChannels` names exactly three integer expression fields and enables the
shared RGB picker without requiring specific field names or an operation ID.

Native validates declarations before granting a graph workbench. Unknown fields,
bad placeholders, missing/duplicate keys, unavailable operations, invalid choice
IDs/defaults and over-quota data are rejected. Rejected packages never borrow
another target's defaults. The browser also preserves original graph data when
a declared field or choice cannot be represented.

An optional `programTemplate` is an array of graph statements without identities.
It is used only by the explicit starter-example action. The host allocates fresh
IDs for the entire graph; ordinary graph creation still starts with an empty
entry. Templates have no filesystem paths or executable callbacks and cannot
refer to an operation outside the declaring target. Native imposes depth/node
quotas; normal graph validation and Native codec validation still apply when a
template is used.

Hardware maintainers author shared layouts under `hardware/authoring/`, then
resolve sensor/output choices and templates into each package's `data/ir.json`.
Those development recipes are not a product fallback. Removing a package removes
its target definitions as well as its visible controls and examples. Existing
operation/IR identities and code conversion semantics are unchanged by this
presentation migration.

An expression with no ordinary inputs may declare `sequence` alongside an empty
`fields` array. It supplies `label`, `type`, scalar `initial`, integer
`minimum`/`maximum` (2 through 64), `separatorLabel`, `initialSeparator`, and
unique `{value,label}` options. Graph instances store ordered expression
`items` and `separators` with one fewer separator. Blockly renders inline
inputs with separator dropdowns and bounded add/remove controls; node and
flow properties use a window-level draft dialog. Applying a dialog is one
undoable change and preserves retained input identities. This declaration
does not authorize calls or determine evaluation semantics: the package codec
and exact IR semantic profile still own execution and validation.


Expression fields may declare `optional: true` when the operation input is
`optional-<type>`. Absence means the expression is omitted, and is not equivalent
to a zero-valued expression. `initial` supplies the value when the user enables
that input. Blockly exposes an inline add/remove action and serializes enabled
keys in its mutation state. The node/flow expression inspector uses the same
fields. Removing an input preserves its expression as a loose editable item;
manual save and the ordinary file history still apply. Choices cannot carry
`optional`, and the host rejects optional fields whose declared type differs.
