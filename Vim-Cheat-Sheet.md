Command mode:

:

:wq - write and quit

:wq! - write and quit no matter what. (! forces the command)

:w - writes the file

:q! - quits without writing

:[line number] - takes you to specific line number

:split [filename] - work on multiple files at the same time

:hide - close the file your cursor is on in split mode

:only - makes you only see the window your cursor is on in split mode

Line:

$ - takes you straight to the end of a line

0 - takes you straight to the start of a line

dd - deletes line the cursor is on

File:

gg - move to top of file

G - move to bottom of file (or type :$)

u - undo

CTRL+WW - switch between split files

Working on multiple files at once:

:split

*to move between windows CTRL+WW or CTRL+W CTRL+W
:hide gets rid of window (you'll be prompted to save changes before you exit)

Search:

/[word] - searches for a word inside a file (press n to go to the next instance of a particular word)

Modes:

i - insert

ESC - return to command mode