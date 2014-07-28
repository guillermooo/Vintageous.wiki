#### Standard Way of Running Tests

1. Clone this repository
2. [[Build from Source|Building from Source]]
3. Show console in Sublime Text (<kbd>Control-`</kbd>)
4. From the command palette (<kbd>Ctrl+Shift+P</kbd>), run one of:
   - **Build: Vintageous - Test (All)**
   - **Build: Vintageous - Test (This File Only)**

#### Advanced Options

Alternatively, you can invoke the tests directly from ST's console:

```python
window.run_command('run_vintageous_tests', {'working_dir': '/path/to/Vintageous'})
```

If you want to run a subset of tests, use this invocation:

```python
window.run_command('run_vintageous_tests', {'working_dir': '/path/to/Vintageous', 'loader_pattern': 'test*reverse.py'})
```