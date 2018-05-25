- **Completed** [issue](https://github.com/neomutt/neomutt/issues/1154) [pull](https://github.com/neomutt/neomutt/issues/1158)

## Description

Many NeoMutt structures implement their own linked-list type.
The Myvars are simply stored as a long linked list.

`STAILQ` is a singly-linked list with pointers to both the head and the tail.
It's defined in `mutt/queue.h`

### Part 1: Change `struct Myvar` to use STAILQ

### Part 2: Change all users to match

There are plenty of examples in NeoMutt's code of how to iterate through a list.
**Note**: When deleting items, use `STAILQ_FOREACH_SAFE()`

