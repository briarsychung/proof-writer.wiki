**[Home](https://github.com/Nichodon/proof-writer/wiki)**
# Installing
First, download the code from [here](https://github.com/Nichodon/proof-writer/blob/master/interface.py) by clicking the "Raw" button, then pressing `Ctrl - S`. Make sure it is saved as a .py file (for example, `interface.py`). Now run it. On Mac, you might need to use terminal. Save it to the desktop, then run these lines: `cd Desktop`, `python interface.py`.
# The Interface
In the header, there are three boxes. The number box is used to select the enumeration index. The two text boxes are meant for the "given" line and "to prove" line.

In the body, there are five columns, three of them text boxes, to be used in the following fashion:

_|_|_|_|_
---|---|---|---|---
1.|Statement|Reason|Refs|<
2.|Statement|Reason|Refs|
3.|Statement|Reason|Refs|

The `<` is the line selector.

## Navigating
To insert lines, move the target selector to the desired line with `Ctrl - Up` and `Ctrl - Down`. Insert or remove with `Ctrl - Equals` and `Ctrl - Hyphen`. To insert a line at the end, use `Ctrl - Enter`.

# Known Bugs
Hopefully this list will be kept short!
* `.proof` will not save givens or proves
* Removing lines that don't exist is possible