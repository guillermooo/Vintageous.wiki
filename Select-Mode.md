Select mode is a non-standard mode that exposes a distinctive feature of Sublime Text: multiple selections.

Select mode in Vintageous is not the same as [select mode in Vim](http://vimdoc.sourceforge.net/htmldoc/visual.html#Select-mode), and should probably get a new name to avoid confusion.

### Select Mode Commands


| Key Sequence    | Command                                                   |
|-----------------|-----------------------------------------------------------|
| <kbd>gh</kbd>   | Enter select mode (from normal or visual mode)            |
| <kbd>j</kbd>    | Add selection                                             |
| <kbd>k</kbd>    | Remove selection                                          |
| <kbd>l</kbd>    | Skip current selection                                    |
| <kbd>A</kbd>    | Select all instances                                      |
| <kbd>i</kbd>    | Enter visual mode (preserving selections)                 |
| <kbd>J</kbd>    | Clear multiple selections and enter normal mode           |
| <kbd>gH</kbd>   | After a search with `\` or `?`, select all matches.       |

### Using Select Mode

Select mode is unlike other modes in Vintageous.

Once you've created visual selections in select mode, you must return to insert mode by pressing <kbd>i</kbd> in order to edit text.
Once in insert mode, you can switch to normal mode, etc.

If you press <kbd>Esc</kbd> while in select mode, you will return to normal mode, but multiple carets won't be destroyed. If you press <kbd>Esc</kbd> a second time, you will be left with one single caret in normal mode.

Actions performed in select mode cannot be repeated with <kbd>.</kbd>. Or perhaps they can, I'm not sure.
