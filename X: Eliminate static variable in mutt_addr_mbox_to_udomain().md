## Description

 mutt_addr_mbox_to_udomain()  returns pointers into a static buffer.

### Part 1: Change  mutt_addr_mbox_to_udomain()  to allocate the strings

### Part 2: Change the callers to  free()  the strings

There are three callers, all in  mutt/address.c  which will need changing.

