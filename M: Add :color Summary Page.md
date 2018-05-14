## Description

We'd like to add a set of summary pages to NeoMutt.  See [#162](https://github.com/neomutt/neomutt/issues/162) for our ideas.

Much of the work has already been in the
[sample/summary](https://github.com/neomutt/neomutt/tree/sample/summary)
branch.  This code has the infrastructure to support `:` commands.

### Part 1: Investigation

The config commands are parsed and stored in structs within NeoMutt.
Do we have all the information we need to turn this data back into config
commands?

What extra do we need to store to do this?

### Part 2: `:color`

Create a command `:color`

List all of the objects which can be coloured.
Show the results as a config line, e.g.

- `color index white red "~F" # Sample`

where `Sample` is displayed in the selected colours.

Sort the list by object name.
