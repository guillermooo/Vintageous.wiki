### How to map <kbd>jj</kbd> to <kbd>Esc</kbd> in insert mode

Add the following key binding to *Packages/User/Default.sublime-keymap*:

```json
{ "keys": ["j", "j"], "command": "set_action", "args": {"action": "vi_esc"}, "context": [{"key": "vi_must_change_mode"}, {"key": "vi_is_buffer"}, {"key": "vi_mode_insert"}] }
```

Remapping keys in Vintageous is unsupported at present.
