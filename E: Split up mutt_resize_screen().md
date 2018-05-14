## Description

This function has both ncurses and slang code in it.
As only one can be used at a time, this would be better as two functions surrounded by  #ifdef .

### Part 1: Create ncurses version

Also, rename all the strange variables.

### Part 2: Create slang version

The variables here are globals from slang, so they need to keep their names.

