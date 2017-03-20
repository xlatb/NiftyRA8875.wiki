The RA8875 directly supports optional external font ROM chips which are manufactured by a company called Genitop. It talks to these chips over an SPI interface.

These RA8875 can only use fonts that are 16, 24, or 32 pixels tall. Other fonts are ignored.

## ROM chips

The supported font ROM chips are:

| Chip | Constant | ER part no |
|---|---|---|
| [GT21L16T1W](Font ROM GT21L16T1W) | RA8875_FONT_ROM_GT21L16T1W | [ER3300-1](http://www.buydisplay.com/default/font-chip-font-ic-er3300-1-supports-gb12345-big5-ascii-unicode-sop8) |
| [GT30L16U2W](Font ROM GT30L16U2W) | RA8875_FONT_ROM_GT30L16U2W | [ER3301-1](http://www.buydisplay.com/default/font-chip-ic-er3301-1-contains-chinese-ascii-150-countries-character) |
| [GT30L24T3Y](Font ROM GT30L24T3Y) | RA8875_FONT_ROM_GT30L24T3Y | [ER3303-1](http://www.buydisplay.com/default/font-chip-ic-er3303-1-contains-gb2312-gb12345-big-5-chinese-ascii) |
| [GT30L24M1Z](Font ROM GT30L24M1Z) | RA8875_FONT_ROM_GT30L24M1Z | ER3302-1 |
| [GT30L32S4W](Font ROM GT30L32S4W) | RA8875_FONT_ROM_GT30L32S4W | [ER3304-1](http://www.buydisplay.com/default/font-chip-ic-er3304-1-supports-varifed-dot-matrix-chinese-font-ascii) |

## Font families

The supported fonts in the external ROM chips fall into 4 families:

| Constant | Family |
|---|---|
| RA8875_FONT_FAMILY_FIXED | Fixed width |
| RA8875_FONT_FAMILY_FIXED_BOLD | Fixed width bold |
| RA8875_FONT_FAMILY_ARIAL | Arial (Sans serif) |
| RA8875_FONT_FAMILY_TIMES | Times New Roman (Serif) |

## Encodings

List of font encodings:

| Family | Constant | Encoding |
|---|---|---|
| ASCII | RA8875_FONT_ENCODING_ASCII | ASCII |
| Unicode | RA8875_FONT_ENCODING_UNICODE | Unicode |
|Chinese| RA8875_FONT_ENCODING_GB2312 | GB2312 (Simplified Chinese) |
| | RA8875_FONT_ENCODING_GB18030 | GB12345/GB18030 (Chinese) |
| | RA8875_FONT_ENCODING_BIG5 | Big5 (Traditional Chinese) |
|Japanese| RA8875_FONT_ENCODING_UNIJAPAN | "Uni-Japanese" |
| | RA8875_FONT_ENCODING_JIS0208 | JIS X 0208 |
|Other| RA8875_FONT_ENCODING_LGCA | Latin / Greek / Cyrillic / Arabic |


