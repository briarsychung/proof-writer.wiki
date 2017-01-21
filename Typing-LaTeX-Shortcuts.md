**[Home](https://github.com/Nichodon/proof-writer/wiki)**

Note: in this article, all grave accents will be represented by `'`.
# Math mode
The shortcut always starts with a grave accent which is followed directly by the code of the shortcut. After the code there must be one of the following characters, called stops: ` ` (space), `'` (another grave accent which specifies the start of another shortcut), `.`, `,`, `;`, `$`, `@`, or `{`. Inputting a shortcut will result in a LaTeX command:

`$'a ABC'c'a DEF$` `->` `$\angle ABC\cong\angle DEF$`

Most shortcuts are independent symbols. However, `'s`, `'r` and `'l` are not. These shortcuts will take the next string of characters before the next stop as an inset. For example:

`$'s AB'c's CD$` `->` `$\overline{AB}\cong\overline{CD}`
# Normal Mode
In normal mode (no dollar signs), shortcuts work much the same, except instead of outputting LaTeX commands, they will output normal text names:

`Definition of 'c` `->` `Definition of congruent`

All shortcuts in normal mode are independent.
## Command Modifiers
Command modifiers are represented by at signs (`@`). They append the following string to the shortcut, so `parallelogram` can be notated as `'par@ogram`, and `Corresponding parts of congruent triangles` can be notated as `Corresponding parts of 'c 't@s are 'c`.
## Uppercase Command
Shortcuts will output words with the first letter capitalized if the first letter of the shortcut is capitalized, which can be useful for theorem and postulate names (`The 'A Addition Postulate` `->` `The Angle Addition Postulate`).

See also: **[List of shortcuts](https://github.com/Nichodon/proof-writer/wiki/Recognized-Shortcuts)**