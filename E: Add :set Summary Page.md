## Description

We'd like to add a set of summary pages to NeoMutt.  See neomutt/neomutt#162 for our ideas.

Much of the work has already been done in the [sample/summary](https://github.com/neomutt/neomutt/tree/sample/summary) branch.
This code has the infrastructure to support `:` commands.

### Part 1:  :set

Show all the config variables on a page.

Create a page and format all of the config variables onto it.

### Part 2:  :set all

Change the  set  command to only display the config that the user has changed.
This means comparing all the values against the initial values.

Only show **all** the config if the user runs `:set all`

