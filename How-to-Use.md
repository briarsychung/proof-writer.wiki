**[Home](https://github.com/Nichodon/proof-writer/wiki)**
# Installing
First, download the code from [here](https://github.com/Nichodon/proof-writer/blob/master/interface.py). Make sure it is saved as a .py file (for example, `interface.py`). Now run it. On Mac, you might need to use terminal. Save it to the desktop, then run these lines: `cd Desktop`, `python interface.py`.
# The Interface
* The number box at the top left is the proof number.
* The two blank spaces at the top are for givens and reasons.
* After those, there are the lines for statements and reasons.
* Line references are on the right.

# Syntax

If enclosed by dollar signs, the code will output a math command:

`$'a ABC'c'a DEF$` -> `$\angle ABC\cong\angle DEF$`

If not, the code will output regular text:

`Any two right angles are 'c` -> `Any two right angles are congruent`

# Known Bugs
Hopefully this list will be kept short!
* `.proof` will not save givens or proves
* Removing lines that don't exist is possible
* Tab order is messed up after inserting