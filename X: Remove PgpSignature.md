## Description

This issue has been repurposed (the original is below).

The PgpSignature is only used by the pgpring tool.  
The pgpring tool is only needed by users of PGP2 and PGP5.  
PGP5 is over twenty years old.  
What needs to change in NeoMutt?

New goals:

- remove PgpSignature from ncrypt/pgplib.[ch]
- remove pgppubring.c
- update Makefile.autosetup
- remove contrib/pgp2.rc
- remove contrib/pgp5.rc
- remove contrib/pgp6.rc
- update contrib/Makefile.autosetup

--------------------------------------------------------------------------------

# Convert PgpSignature to use STAILQ.md

## Description

Many NeoMutt structures implement their own linked-list type.
The PgpSignatures are simply stored as a long linked list.

`STAILQ` is a singly-linked list with pointers to both the head and the tail.
It's defined in [mutt/queue.h](https://github.com/neomutt/neomutt/blob/master/mutt/queue.h),

### Part 1: Change `struct PgpSignature` to use STAILQ

### Part 2: Change all users to match

There are plenty of examples in NeoMutt's code of how to iterate through a list.
For example: [tags.c](https://github.com/neomutt/neomutt/blob/master/tags.c), [tags.h](https://github.com/neomutt/neomutt/blob/master/tags.h)

**Note**: When deleting items, use `STAILQ_FOREACH_SAFE()`

