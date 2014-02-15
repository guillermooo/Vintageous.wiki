Bug reports are always welcome. Having said that, they come in useful and
less useful flavors. The summary line often suffices to make a good guess.
Here are examples of rather unactionable summary lines:

* Vintageous broke everything in my life
* The end is nigh
* 2.9 ruined my marriage
* Nothing works

You get the idea. Those assertions are too vague and, even if they were true,
they don't help at all in diagnosing the issue. If you take the time to write
a bug report because you want a problem fixed, so you might as well provide
as much useful information as possible to pin it down.

If you're posting a feature request, try to link to the relevant Vim
documentation pages.

Without question, Vintageous may be at fault many times and severly so, but a
poor bug report won't improve the situation.

A few tips to writing useful bug reports, if you're in the mood:


#### Check the debugging topic

It's [[here|Basic Debugging]].


#### Don't -- Fix it yourself!

Vintageous is open source. If you hit a bug, you can send a pull request
and kill two birds with one stone.

If you can't for whatever reason, a bug report is great too.


#### Make sure that Vintageous is indeed the source of the problem

Sublime Text is extremely extensible and you might be using a dozen plugins
that don't necessarily play well with each other.

Vintageous tries its best to be non-intrusive, but by nature uses nearly *all*
of the keys in your keyboard, so it's pretty intrusive no matter what.


#### Make sure again that Vintageous is the source of the problem

It's best to repeat ad lib until some certainty starts to form around the
issue's origin.


#### One separate report for each separate problem

Simple as that.


#### Use the summary line to describe the essence of the problem

*Cursor keys won't work after update (OS X)* is better than *Update breaks
Vintageous for OS X*. Different people use Vintageous in different ways, so
don't assume the way you use Vintageous is the only one -- be precise.


####  Give details and exact steps to replicate the problem in the body

Some pieces of useful info you can give:

- Platform
- Sublime Text 3 version
- Vintageous version
- Installed via Package Control or manually?

Try to explain step by step what you are doing first (*every* step), then
explain what happens that is wrong and what you'd expected instead. Don't
simply say that you can't move a line down. Say that pressing the <kbd>j</kbd> key
won't move a line down in visual mode, if that's the case.

Include logs if possible.

Also, there's nothing wrong with short or even one line bug reports if it's
enough to convey all necessary information.

Lastly, and above all, thank you for helping make Vintageous better!
