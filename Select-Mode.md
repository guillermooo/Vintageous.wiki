Select mode is a non-standard mode that exposes a distinctive feature of Sublime Text: multitple selections.

### Select Mode Commands


| Key Sequence    | Command                                                   |
|-----------------|-----------------------------------------------------------|
| <kbd>gh</kbd>   | Enter select mode                                         |
| <kbd>j</kbd>    | Add selection                                             |
| <kbd>k</kbd>    | Remove selection                                          |
| <kbd>l</kbd>    | Skip current selection                                    |
| <kbd>A</kbd>    | Select all instances                                      |

### Using Select Mode

Select mode is unlike other modes in Vintageous.

Once you've created visual selections in select mode, you can issue actions without changing modes; Vintageous will assume you are operating in visual mode.

If you press <kbd>Esc</kbd> once after having created select mode selections, you will switch to normal mode, but the visual selections will remain. If you press <kbd>Esc</kbd> a second time, the visual selections will be collapsed, but multiple carets won't be destroyed. It takes three presses of <kbd>Esc</kbd> to collapse visual selections created in select mode and destroy the corresponding multiple carets. This behavior is more useful than it appears to be.

Actions performed in select mode cannot be repeated with <kbd>.</kbd>.
