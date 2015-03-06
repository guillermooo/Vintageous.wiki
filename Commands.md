This list is incomplete, if you find additions to make, please contribute by editing it.

## Keywords
| Key       |  Symbol   |
|:----------|:----------|
| Count     | `{n}`     |
| Character | `{x}`     |
| Motion    | `{m}`     |
| Enter     | `{ENTER}` |
| Escape    | `{ESC}`   |


# Vintageous Commands

| Description                                           | Command  |
|:----------------------------------------------------- |:-----------------|
| Move around in NORMAL and VISUAL modes                | `{n} h, j, k, l` |
| Go to n+1 line from top of screen                     | `{n} H` |
| Go to n-1 line from bottom of screen                  | `{n} L` |
| Go to middle line of screen                           | `{n} M` |
| Find n next char x ahead of cursor                    | `{n} f {x}` |
| Find n char x behind cursor                           | `{n} F {x}` |
| Find n-1 char x ahead of cursor                       | `{n} t {x}` |
| Find n+1 char x behind cursor                         | `{n} T {x}` |
| Repeat latest _f, F, t, or T_ in opposite direction   | `{n} ,` |
| Repeat latest _f, F, t, or T_                         | `{n} ;` |
| Search pattern                                        | `/` |
| Search pattern forward                                | `#` |
| Search pattern backward                               | `*` |
| Go to next instance of searched pattern               | `n` |
| Go to previous instance of searched pattern           | `N` |
| Go to first char of line                              | `^` |
| Go n lines downward to 1st non-blank char             | `{n} _` |
| Go to end of line                                     | `$` |
| Go to beginning of line                               | `0` |
| Go to beginning of n+1 words ahead                    | `{n} w` |
| Go to end of n words ahead                            | `{n} e` |
| Go to beginning of -n-1 words                         | `{n} b` |
| Same as lowercase                                     | `{n} W` |
| Same as lowercase                                     | `{n} E` |
| Same as lowercase                                     | `{n} B` |
| Go to beginning of file, then n lines down            | `{n} gg` |
| Go to end of file                                     | `G` |
| Go to matching bracket or parenthesis                 | `%` |
| Go to global declaration of variable in file          | `gD` |

# Vintageous Actions

| Description                                           | Command  |
|:----------------------------------------------------- |:-----------------|
| Switch to NORMAL mode                                 | `{ESC}` |
| Switch to INSERT mode before cursor                   | `i` |
| Switch to INSERT mode at the beginning of line        | `I` |
| Switch to INSERT mode at the end of line              | `A` |
| Switch to INSERT mode after cursor                    | `a` |
| Switch to INSERT mode on line below cursor            | `o` |
| Switch to INSERT mode on line above cursor            | `O` |
| Switch to VISUAL mode                                 | `v` |
| Switch to VISUAL LINE mode                            | `V` |
| Switch to REPLACE mode                                | `R` |
| __???__                                               | `ctrl+r, = (enter expression; uses Python eval())` |
| __???__                                               | `{n} i (repeat insert mode)` |
| Delete char in cursor                                 | `{n} x` |
| Delete char behind cursor                             | `{n} X` |
| Repeat last change                                    | `.` |
| Undo last n changes                                   | `{n} u` |
| Delete n lines or chars, depending on motion          | `{n} d {m}` |
| Delete from cursor to rest of line ahead              | `D` |
| Delete n chars and start INSERT mode                  | `s` |
| Delete entire line and start INSERT mode              | `S` |
| Delete n lines or chars, depending on motion, and start INSERT mode | `{n} c {m}` |
| Delete from cursor to rest of line and start INSERT mode | `C` |
| Delete entire line                                    | `dd` |
| __???__ useless?                                      | `ss` |
| __???__ useless?                                      | `CC` |
| Combine previous line to current one                  | `J` |
| Change n lines or chars to lowercase, depending on motion | `{n} gu {m}` |
| Change n lines or chars to uppercase, depending on motion | `{n} gU {m}` |
| Yank n lines or chars, depending on motion            | `{n} y {m}` |
| Yank n entire lines down from cursor                  | `{n} yy` or `{n} Y` |
| Paste n times from register after the cursor          | `{n} p` |
| Paste n times from register before the cursor         | `{n} P` |
| Replace n times with char from cursor forward         | `{n} r` |
| Delete n chars from cursor forward                    | `{n} x` |
| __???__                                               | `{n} < (VISUAL)` |
| __???__                                               | `{n} > (VISUAL)` |
| Indent backward on NORMAL mode                        | `{n} <<` |
| Indent forward on NORMAL mode                         | `{n} >>` |
| Place active line at the top of screen                | `z {ENTER}` or `zt` |
| Place active line at the middle of screen             | `zz` |
| __???__                                               | `z-` |
| Place active line at the bottom of screen             | `zb` |