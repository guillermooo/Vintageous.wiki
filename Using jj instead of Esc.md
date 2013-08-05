### How to use `j, j` in insert mode instead of `Esc`

Add the following key binding to *Packages/User/Default.sublime-keymap*:

```json
{ "keys": ["j", "j"], "command": "set_action", "args": {"action": "vi_esc"}, "context": [{"key": "vi_mode_insert"}, {"key": "vi_is_buffer"}] }
```
