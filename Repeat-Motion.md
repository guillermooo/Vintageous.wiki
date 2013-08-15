### Holding down a motion key like <kbd>j</kbd> does not repeat the motion

This is a feature of OS X Lion.

To make a key repeat a motion when holding it down, issue the following command at the terminal:

    defaults write com.sublimetext.3 ApplePressAndHoldEnabled -bool false
