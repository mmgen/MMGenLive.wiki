### Using the Vim editor

To edit a file with the advanced file editor Vim, type `vim <filename>`, or
double-click the Vim desktop icon and type `:e <filename>` from within the
editor.

Vim is a mode-based editor, meaning that keys function differently depending on
which mode you’re in.  Vim starts up in command mode (also known as ’normal’
mode).  Commands in this mode are single-key mnemonics.  For example, `e` moves
the cursor to the end of the word, `b` moves the cursor to the beginning, and
`w` moves from word to word.  `yy` copies, or ’yanks’ a line of text, `dd`
deletes a line, and `p` pastes whatever’s been last deleted or copied.

`v` enters character-wise selection mode and another `v` exits it. `V` does the
same, only line-wise. Delete, yank (copy) and paste the selected text with the 
`d`, `y` and `p` commands.

To enter text insertion mode, type `i`.  When you’ve finished entering your
text, hit the `ESC` key to return to command (‘normal’) mode.  Typing `x` in
normal mode deletes the character under the cursor.  Undo any changes with `u`
and redo them again with `Ctrl-R`. 

Typing `:` puts you in command-line mode, where you type various commands
followed by `ENTER`, just as you would on any command line. Type `:write` and
`:quit` save your changes and quit the editor, respectively.  These can be
abbreviated to `:w` and `:q` and even combined, as `:wq`.

Just as with insertion mode, hitting `ESC` in command-line mode returns you to
Vim’s ’normal’ mode state.  Hitting `ENTER` after you've typed a command does
the same thing.

Search mode resembles command-line mode but is entered by typing `/`.  Here you
type your search word or phrase followed by `ENTER`.

Vim has a comprehensive internal help system, accessed by typing `:help`.
