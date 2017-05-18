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

$ - goes to the end of a line

0 - goes to the start of a line

dd - deletes line the cursor is on

File:

gg - go to top of file

G - go to bottom of file (or type :$)

u - undo

shif-u - undo

CTRL-W-W - move between windows

Working on multiple files at once:

:split

*to move between windows CTRL-W-W or CTRL-W-CTRL-W
:hide gets rid of window (you'll be prompted to save changes before you exit)

Search:

/[word] - searches for a word inside a file (press n to go to the next instance of a particular word)

Modes:

i - insert 

ESC - return to command mode

Search and Replace (the most obtuse of vim commands)

Example

:%/1/one/g


: - put us into command mode

%s - tells us to search and replace through he entire file 

/1 - is the thing we are searching for and replacing

/one - is the thing we are replacing /1 with

/g - means to it globally


* this command will turn 111 into someone or 102 into one02


:set paste  - allows you to paste and retain formatting


