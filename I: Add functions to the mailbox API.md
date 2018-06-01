## Description

Add three functions to the Mailbox API.
- `path_get_parent()`
- `path_make_pretty()`
- `path_make_canonical()`

`mx.c` contains a lot of code that should live in the respective mailbox
backends.  Each part has the same tasks:

- Add the function to `MxOps`
- Copy the mailbox specific code to the mailbox backends
- Factor out the code in `mx.c`, `browser.c`, etc

### Part 1: `path_get_parent()`

This will get the parent of given folder.
The parent of the root folder is the root folder.

### Part 2: `path_make_pretty()`

This will shorten a folder name, e.g.
- Filesystem: `/home/user/mail/folder` -\> `~/mail/folder`
- Maildir: `$folder=/home/user/mail` + `/home/user/mail/folder` -\> `=folder`

### Part 3: `path_make_canonical()`

This will expand a folder name, e.g.

- Filesystem: `~/mail/folder`-\> `/home/user/mail/folder` 
- Maildir: `$folder=/home/user/mail` + `=folder`-\> `/home/user/mail/folder` 

For local paths, this will optionally follow symlinks.

