To disable the arrow keys in insert mode, add the following to *Preferences* → *Key Bindings - User*:

```json
    { "keys": ["left"],  "command": "unbound", "args": { "mode": "mode_insert" }, "context": [ { "key": "vi_insert_mode_aware" } ] },
    { "keys": ["right"], "command": "unbound", "args": { "mode": "mode_insert" }, "context": [ { "key": "vi_insert_mode_aware" } ] },
    { "keys": ["up"],    "command": "unbound", "args": { "mode": "mode_insert" }, "context": [ { "key": "vi_insert_mode_aware" } ] },
    { "keys": ["down"],  "command": "unbound", "args": { "mode": "mode_insert" }, "context": [ { "key": "vi_insert_mode_aware" } ] },

```