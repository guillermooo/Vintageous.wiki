Select mode is a non-standard mode that exposes a distinctive feature of Sublime Text: adding and subtracting selections.

### Select Mode Commands


| Key Sequence    | Command                                                   |
|-----------------|-----------------------------------------------------------|
| gh              | Enter select mode                                         |
| j               | Add selection                                             |
| k               | Remove selection                                          |
| l               | Skip current selection                                    |
| A               | Select all instances                                      |

### Using Select Mode

Select mode is unlike other modes in Vintageous.

Once you've created visual selections with it, you can issue actions without changing modes. Vintageous will assume you are operating in visual mode.

If you press *Esc* once after having created select mode selections, you will switch to normal mode, but the visual selections will remain. If you press *Esc* a second time, the visual selections will be collapsed, but multiple carets won't be destroyed. It takes three presses of *Esc* to collapse visual selections created in select mode and destroy the corresponding multiple carets. This behavior is more useful than it appears to be.

Actions performed in select mode cannot be repeated (.).