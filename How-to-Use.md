# Installing
First, download the code from [here](https://github.com/Nichodon/proof-writer/blob/master/interface.py). Make sure it is saved as a .py file (for example, `interface.py`). Run it.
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