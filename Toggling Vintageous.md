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

Then assign it a key binding, like this:

´´´json
	{ "keys": ["ctrl+k", "ctrl+o"], "command": "toggle_vintageous", "context": [{"key": "vi_is_cmdline", "operand": false}] },
´´´

This way, you'll be able to toggle Vintageous on and off easily.
