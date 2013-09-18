### Introduction

Vintageous provides a Vim emulation layer on top of the Sublime Text api.

### Lifecycle of Vim Commands under Vintageous

Vintageous keeps collecting user input via key bindings until it can build a
runnable command. When a runnable command is available, it is passed to a
command runner as a JSON dictionary.

Collecting command data from the user and running said command data are the
core tasks Vintageous performs, but there's other support steps (more on that
later).

### Key Components

The current design has three key components:

`VintageState` (living in *state.py*): Collects user input and evaluates its completeness.
`CmdData` (living in *vi/cmd_data.py*): A Sublime Text-friendly representation of a command's data.
`ViRun` (living in *run.py*): Executes runnable commands.

At a very high level,	 this would be the life-cycle of a command, starting from a clean state:

* User presses `d` (to request Vim delete command).
* [`VintageState` captures the action name in its `.action` property.]
* User presses `2` (to request a count on the following motion).
* [Vintage captures the (motion) count in its `.motion_count` property.]
* [At this point, our command is still incomplete.]
* User presses `w` (to request a 'move by words' motion).
* [`VintageState` captures the motion name in its `.motion` property.]

At this point, `VintageState` finally holds a runnable command: `d2w`. It's
now time to run it, but before we see how that's done, here's a couple of
important notes about `VintageState`:

The interaction between the user and `VintageState` has been possible thanks to
the key bindings defined in *./Default.sublime-keymap*. Contexts play a crucial
part here to provide commands with mode awareness (*./vi/contexts.py*).

Also, it's worth noting that the Sublime Text settings api is used to persist
the vast majority of `VintageState`'s data. The settings abstraction for
Vintage can be found in *./vi/settings.py*.

#### How does `VintageState` know now that it must stop accepting input and run the command?

In short, after some critical steps above, `VintageState.eval()` has been
called by two supporting commands, namely `SetAction` and `SetMotion`, whose
only purpose is to update `VintageState` and run its `.eval()` method.

In each call, if `.eval()` finds `VintageState` needs further user input, it
does nothing. By contrast, if it finds a runnable command, it delegates its
execution to `ViRun`, passing it all collected data as a JSON dictionary, as
required by Sublime Text commands.

Therefore, a more accurate description of the program's flow is conceptually
as follows (in pseudocode):

```
    [key press: d]
    SetAction('d')
    [key press: 2]
    ViPushDigit('2')
    [key press: w]
    SetMotion('w')
    ViRun(CmdData('d2w'))
````

Determining when a command is ready to be run is especially tricky for commands
accepting arbitrary input, such as `f` or `r`. In such cases, further processing
must be done, both in `VintageState` (managing input parsers and a state of
readiness to collect data) and the supporting code in *./vi/inputs.py*.

#### How is `d2w` translated into a command that deletes two words?

Parsing `VintageState`'s captured data is `VintageState.eval()`'s job.
`.eval()` will create a `CmdData` instance and update it with parsed count,
action and motion data. The motion and action parsers can be found in
*vi/actions.py* and *vi/motions.py*, respectively.

#### How does Vintageous run a complete `CmdData` instance?

Here's where `ViRun` comes in. It takes a `CmdData` instance (a dictionary
subclass) and inspects its values to drive the running of the command.

#### Warning

We've left out quite a few details, and Sublime Text imposes some rigid
restrictions that Vintageous must work around. While the above should enable
you to grasp the inner workings of Vintageous, it isn't the full story.

We have also not discussed how the command line works. Though similar in many
respects to the rest of Vintage, it bypasses `VintageState` most of the time.

### How do I implement a new command?

Many commands are pretty straight-forward to implement in three steps:

1. Update *Default.sublime-keymap* as needed (keep in mind that order matters to a certain extent)
2. Update *vi/actions.py* and/or *vi/motions.py*
3. Write the actual implementation of the command (in *visual_transformers.py*, *action_cmds.py* or *motion_cmds.py*)

(*visual_transformers.py* is deprecated.)

The key points one must keep in mind when implementing a new command are these:

1. Sublime Text has multiple selections
2. Vim has multiple modes

Some of the work has been abstracted out for you, so make sure to use `regions_transformer` and
follow the same pattern as existing commands to deal with modes. You should also checkout
*./vi/utils.py* if you're thinking about implementing a missing command.