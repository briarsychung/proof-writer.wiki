**[Home](https://github.com/Nichodon/proof-writer/wiki)**

> In this article, all grave accents will be represented by `'`.

# Math mode
The shortcut always starts with a grave accent which is followed directly by the code of the shortcut. After the code there must be one of the following characters, called stops: ` ` (space), `'` (another grave accent which specifies the start of another shortcut), `.`, `,`, `;`, `$`, `@`, or `{`. Inputting a shortcut will result in a LaTeX command:

`$'a ABC'c'a DEF$` `->` `$\angle ABC\cong\angle DEF$`

Most shortcuts are independent symbols. However, `'s`, `'r`, `'l`, and `'sq` are not. These shortcuts will take the next string of characters before the next stop as an inset. For example:

`$'s AB'c's CD$` `->` `$\overline{AB}\cong\overline{CD}$`

## Fractions
In the special case of fractions, use brackets (`{}`): `$'f{1}{2}='f{2}{4}='f{\pi}{\tau}$`
# Normal Mode
In normal mode (no dollar signs), shortcuts work much the same, except instead of outputting LaTeX commands, they will output normal text names:

`Definition of 'c` `->` `Definition of congruent`

All shortcuts in normal mode are independent. If a reason line is left blank, it will be filled with "Given."
## Command Modifiers
Command modifiers are represented by at signs (`@`). They append the following string to the shortcut, so `parallelogram` can be notated as `'par@ogram`, and `Corresponding parts of congruent triangles` can be notated as `Corresponding parts of 'c 't@s are 'c`.
## Uppercase Command
Shortcuts will output words with the first letter capitalized if the first letter of the shortcut is capitalized, which can be useful for theorem and postulate names (`The 'A Addition Postulate` `->` `The Angle Addition Postulate`).