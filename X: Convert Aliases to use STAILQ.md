- **Completed** [issue](https://github.com/neomutt/neomutt/issues/1153) [pull](https://github.com/neomutt/neomutt/issues/1174)

## Description

Many NeoMutt structures implement their own linked-list type.
The Aliases are simply stored as a long linked list.

TAILQ  is a doubly-linked list with pointers to both the head and the tail.
It's defined in  mutt/queue.h

### Part 1: Change  struct Alias  to use TAILQ

### Part 2: Change all users to match

There are plenty of examples in NeoMutt's code of how to iterate through a list.
~**Note**: When deleting items, use  STAILQ_FOREACH_SAFE() ~

