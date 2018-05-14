## Description

We'd like to add a set of summary pages to NeoMutt.  See [#162](https://github.com/neomutt/neomutt/issues/162) for our ideas.

Much of the work has already been in the
[sample/summary](https://github.com/neomutt/neomutt/tree/sample/summary)
branch.  This code has the infrastructure to support `:` commands.

### Part 1: Investigation

The key binding commands `bind` and `macro` are parsed and stored in structs
within NeoMutt.  Do we have all the information we need to turn this data back
into config commands?

What extra do we need to store to do this?

### Part 2: `:bind`

Create a command `:bind` (and a synonym `:macro`)

- List all of the functions that can be bound and their mappings.
- List all of the user macros.

Some functions might have multiple keys bound to them.

Sort the list by function name.
