# Plugin runtime scalar inputs

A target can optionally declare runtime.inputs with protocol simforge.scalar-inputs/1, channels and mediaInputs. A channel has an arbitrary id, label, type boolean/integer/number and initial value. Numeric channels also declare finite minimum/maximum within ±1000000, optional positive step and unit; integer metadata and values stay integral. At most32 unique channels are accepted. No declaration means no implicit capability.

mediaInputs optionally maps a numeric channel to audio-level or image-luminance using distinct zero/fullScale values within bounds. Camera calibration accepts a positive reference. Mapping and units belong to the plugin; the host never chooses a domain API by name. Acquisition uses the shared explicit local media controls and Native grants. Installing a plugin grants no media permissions.

Native validates declarations before exposing a target. Each tick returns inputValues with exactly the declared typed channels. run.input accepts {kind:"channel",channel,value,sequence}, where sequence is a positive decimal int63 per channel. run.observe returns channelSequences; zero means no accepted sample yet. Matching cursor+content is idempotent, smaller cursors are stale, matching cursor with different content conflicts. Values remain scoped to the captured task/run/session.

Only immediately adjacent samples of the same channel coalesce. Keyboard, pointer, inspector, execution and other-channel messages are ordering barriers. Continuous samples do not consume the discrete4096 identity allowance; queue size remains64 and each plugin tick remains bounded. Sample cursors are transport state, not editable file history. This does not add hardware trace replay or arbitrary host access.

The Web client serializes writes, carries exact BigInt cursors, discards stale queued operations across runs, and shows plugin-declared inputs. AI input_scene omits sequence; Native reads this captured run cursor and supplies the next value. Sensor meaning, sampling effects, pause/clone semantics and reset behavior belong entirely to the plugin.
