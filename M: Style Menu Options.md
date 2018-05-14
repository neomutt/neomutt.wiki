## Description

When NeoMutt asks a question, the menu options are usually given with
parenthesised letters or "number-colon", e.g.

- (R)eject, accept (O)nce, (A)ccept always, (S)kip
- 1: RC2-40, 2: RC2-64, 3: RC2-128

Add a 'color' object to allow the user to style (color) the menu, e.g.

- **R**eject, accept **O**nce, **A**ccept always, **S**kip
- **1** RC2-40, **2** RC2-64, **3** RC2-128

### Part 1: Create a color object for menu options

Create two color objects, one for the base message and one for the highlighed option
character.

### Part 2: Style the menu options

Change the display of menus to use the colors and hide the parentheses or colon.

If the option color isn't set, then the message shouldn't be abbreviated.

