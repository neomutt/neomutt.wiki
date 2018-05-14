- **Completed** [issue](https://github.com/neomutt/neomutt/issues/1151) [pull](https://github.com/neomutt/neomutt/issues/1171)

## Description

 mutt_file_dirname()  returns pointers into a static buffer.

### Part 1: Change  mutt_file_dirname()  to allocate the string

### Part 2: Change the callers to  free()  the strings

There are two callers that will need to be changed.

