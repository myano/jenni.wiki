Most IRC clients will accept [Caret Notation](https://en.wikipedia.org/wiki/Caret_notation) for formatting IRC text.

## Colors

The general formula for colors are ^CN,M.

^C is \x03, N will be the text (foreground) color, M a background color. A background color is not always included. If no background color is set the receiving client uses a default background color (white). Additionally you can use color 99 to indicate a transparent color.

## Color Codes
* 00 white
* 01 black
* 02 blue (navy)
* 03 green
* 04 red
* 05 brown (maroon)
* 06 purple
* 07 orange (olive)
* 08 yellow
* 09 light green (lime)
* 10 teal (a green/blue cyan)
* 11 light cyan (cyan) (aqua)
* 12 light blue (royal)
* 13 pink (light purple) (fuchsia)
* 14 grey
* 15 light grey (silver)

Example:
Red writing on a blue background would be:

    jenni.reply("\x0304,02Example\x03")


## Other Formatting
* \x02 -- bold
* \x03 -- coloured text
* \x1D -- italic text
* \x0F -- reset all formatting
* \x16 -- reverse colour
* \x1F -- underlined text

## Help?
[Contact us here.](https://github.com/myano/jenni/wiki/Need-help%3F)

### Keywords
control characters, IRC colors, IRC colours, caret notation