= Design Overview =

**THIS DOCUMENT IS A DRAFT**

== Introduction ==

Vintageous provides a Vim emulation layer on top of the Sublime text api.

== Vim commands in Vintageous ==

Vintageous keeps collecting user input via key strokes until it builds a
runnable command. When it has built a runnable command, it passes the data to
a different command. Collecting the input and running the data are the main
tasks inside Vintageous, but there's other supporting steps we'll talk about
later.

== The three cornerstones ==

The current design has three core components:

`VintageState` (located in *state.py*): Collects user input and evaluates its completeness.
`CmdData` (located in *cmd_data.py*): A Sublime Text-friendly representation of a command's data.
`ViRun` (located in *run.py*): Runs the Vim command in Sublime Text.

At a very high level, this is the life-cycle of a command starting from a clean state:

1. User presses `d` (to request Vim delete command).

VintageState captures this first piece of data in its .action property.

2. User presses `2` (to request a count on the following motion).

Vintage captures the count in its .count property.

Note that after these two key presses, we still don't have a runnable command.

3. User presses `w` (to request a 'move by words' motion).

VintageState captures the motion in its .motion property.

At this point, VintageState holds a runnable command: `d2w`.

How does `VintageState` know it must run the command now? After some critical
steps above, `VintageState.eval()` has been called by two supporting commands,
namely `SetAction` and `SetMotion`, whose only purpose is to update
`VintageState` and run its `.eval()` method.

In each call, if `.eval()` finds `VintageState` needs further user input, it
does nothing. Otherwise, it delegates the running of the command to `ViRun`,
passing it all collected data as a dictionary containing JSON-valid values
only, as Sublime Text commands expect.

Therefore, a more accurate description of the program's flow is conceptually as follows:

[key press: d] => SetAction('d') => [key press: 2] => ViPushDigit('2') => [key press: w] => SetAction('w') => ViRun(CmdData('d2w'))

== How is 'd2w' translated to 'delete 2 words'? ==

Parsing `VintageState`'s captured input is `VintageState.eval()`'s job.
`.eval()` will create a `CmdData` instance and update it with parsed action
and motion data. The motion and action parsers can be found in *vi/actions.py*
and *vi/motions.py*, respectively.

== How does Vintageous run a ready `CmdData` instance? ==

That's where `ViRun` comes in. It takes a `CmdData` instance (a dictionary
subclass) and inspects its values to drive the running of the command.

== Warning ==

We've left out quite a few details, and Sublime Text imposes some rigid
restrictions that Vintageous must work around. While the above should enable
you to grasp the inner workings of Vintageous, it isn't the full story.

== How do I implement a new command? ==

Most commands are pretty straight-forward to implement in three steps:

1. Update *Default.sublime-keymap* as needed (keep in mind that order matters to a certain extent)
2. Update *vi/actions.py* and/or *vi/motions.py*
3. Write the actual implementation of the command (in *visual_transformers.py*, *action_cmds.py* or *motion_cmds.py*)

The key points one must keep in mind when implementing a new command are these:

1. Sublime Text has multiple selections
2. Vim has multiple modes

Some of the work has been abstracted out for you, so make sure to use `regions_transformer` and
follow the same pattern as existing commands to deal with modes.