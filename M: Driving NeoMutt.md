## Description

Allow NeoMutt to be controlled (driven) from the outside.

Some programs allow the user to send a signal `SIGHUP` or `SIGUSR1` to make the
program re-read its config file.  This can be useful, but it's quite limited.

Creating a named pipe means that a user could send commands to NeoMutt

### Part 1: Find a place to work

The simplest places to work are `mutt_index_menu()` and `mutt_pager()`.
However many commands won't work if you're in one or the other.

In the pager, to select the next email neomutt quits `mutt_pager()` changes the
selection and returns to `mutt_pager()`.  It may be possible to do the same for
incoming events so that they are performed in the context of the index.

### Part 2: Create the pipe

- Add a config item for the pipe
- On startup, create the pipe if necessary
- Read from the pipe and perform the commands

