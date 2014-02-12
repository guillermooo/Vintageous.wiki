Select mode is a non-standard mode that exposes a distinctive feature of Sublime Text: multitple selections.

Select mode in Vintageous is not the same as select mode in Vim, and should probably get a new name to avoid confusion.

### Select Mode Commands


| Key Sequence    | Command                                                   |
|-----------------|-----------------------------------------------------------|
| <kbd>gh</kbd>   | Enter select mode (from normal or visual mode)            |
| <kbd>j</kbd>    | Add selection                                             |
| <kbd>k</kbd>    | Remove selection                                          |
| <kbd>l</kbd>    | Skip current selection                                    |
| <kbd>A</kbd>    | Select all instances                                      |
| <kbd>i</kbd>    | Enter visual mode (preserving selections)                 |

### Using Select Mode

Select mode is unlike other modes in Vintageous.

Once you've created visual selections in select mode, you must return to insert mode by pressing <kbd>i</kbd> in order to edit text.

If you press <kbd>Esc</kbd> while in select mode, you will return to normal mode.

Actions performed in select mode cannot be repeated with <kbd>.</kbd>.
