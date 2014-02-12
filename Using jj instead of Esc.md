### How to map <kbd>jj</kbd> to <kbd>Esc</kbd> in insert mode

Add the following key binding to *Packages/User/Default.sublime-keymap*:

```json
{ "keys": ["j", "j"], "command": "set_action", "args": {"action": "_enter_normal_mode"}, "args": {"mode": "mode_insert"}, "context": [{"key": "vi_mode_insert"}, {"key": "vi_is_buffer"}] }
```

Remapping keys in Vintageous is unsupported at present.
