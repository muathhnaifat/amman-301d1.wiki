regex
 

Basically, a regular expression is a pattern describing a certain amount of text. Their name comes from the mathematical theory on which they are based. 

simply matching the literal text regex. A "match" is the piece of text, or sequence of bytes or characters that pattern was found to correspond to by the regex processing software

grid-column-start:

-specifies a grid item's start position on the horizontal axis grid-column-end: - will extend a grid item across multiple columns *Both of the above default to left to right for positive values, to change the direction to right to left simply input a negative value.

grid-column-end:

span - can be used to specify the desired column width (instead of using start and end positions) grid-column-start: span - can be used to specify the desired column width relative to it's end column *span only works with positive numbers!

grid-column: 

sets the column start and column end values at once

grid-row-start:

specified a grid item's start position on the vertical axis grid-row-end: - will extend a grid item across multiple rows *Both of the above default to top to bottom for positive values, to change the direction to bottom to top simply input a negative value.

grid-row:

 sets the row start and row end values at once

grid-area:

 sets the grid row start / grid column start / grid row end / grid column end

order:

 changes the order of grid items (all grid items are automatically set to 0)

grid-template-column: 

sets the width of the columns grid-template-row: - sets the width of the rows

grid-template-(column or row):

repeat (#, width) - will set the number of columns/rows and their width grid-template-column: (num)fr - 'fr' divides the columns or rows into fractions

grid-template :

allows you to set grid template column and grid-template row properties at once