## Description

Many functions use temporary files as one-off storage space.

The old way of doing this was to call  mutt_mktemp() .  It would return a unique
filename, which the caller would then create, open, use, close and delete.

Now, there's a new library function:  mutt_file_mkstemp() .  It hides some of
the complexity.  The caller gets a  FILE*  pointer to use and they close it when
they're done.

A few examples of this change can be seen in commit e6cb06f38

There are a lot of calls to  mutt_mktemp() , so that's a lot of duplicated code.

### Part 1

Find ten simple-looking callers of  mutt_mktemp()

There are about 90 to choose from.  Most should be pretty simple.
If you find any that look complicated, put their details in a comment, below.

### Part 2

Convert each to use `mutt_file_mkstemp()`

