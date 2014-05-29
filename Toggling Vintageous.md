### Command to Toggle Vintageous

Put this command in *Packages/User/vintageous_toggler.py*:

```python
import sublime
import sublime_plugin


class ToggleVintageous(sublime_plugin.WindowCommand):
    def run(self):
        setts = sublime.load_settings('Preferences.sublime-settings')
        ignored = setts.get('ignored_packages')

        if 'Vintageous' in ignored:
            ignored.remove('Vintageous')
        else:
            ignored.append('Vintageous')

        setts.set('ignored_packages', ignored)
        sublime.save_settings('Preferences.sublime-settings')
```

Then create *Packages/User/Default.sublime-commands* and add this:

```json
[
    { "caption": "Vintageous: Toggle", "command": "toggle_vintageous" }
]
```

This way, you'll be able to toggle Vintageous on and off easily from the
Command Palette (<kbd>Ctrl+Shift+P</kbd>).
