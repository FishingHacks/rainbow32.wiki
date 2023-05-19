# Text escape codes

How escape codes look: `\f<character><number>;`

Parts:
- `\f`: The escape character that starts the escape series
- `<character>`: The character that defines the type of change
- `<number>`: The number that changes configures the type of change
- `;`: The character ending the escape squence

## Valid changes:

### `c` (Color Changes)

This changes the color of the text. The number defines the color. If the color is invalid or 255, nothing happens.

### `b` (Background Change)

This changes the background of the text. The number defines the color. If the color is invalid, nothing happens.

### `v` (Vertical Move)

This moves vertical in pixels. The number determines the amount of pixels. Can be negative.

### `h` (Horizontal Move)

This moves horizontal in pixels. The number determines the amount of pixels. Can be negative.

### `y` (Set y)

This sets the y coordinate in pixels

### `x` (Set x)

This sets the x coordinate in pixels

### `s` (Skip Characters)

This skips the number amount of characters.

### Examples

- `\fc15;`: Sets the color to 15 (green)
- `\fb26;`: Sets the background to 26 (red)
- `\fv-25;`: Moves up 25 pixels
- `\fv25;`: Moves down 25 pixels
- `\fh-25;`: Moves left 25 pixels
- `\fh25;`: Moves right 25 pixels
- `\fx0;`: Resets the x position back to 0
- `\fy0;`: Resets the y position back to 0
- `\fs12;`: Skips 12 characters

# NULL Character (`\0`)

The NULL Character (`\0`) stops the printing