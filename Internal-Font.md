The RA8875 has a fixed-width 8x16 font built in, available in four ISO Latin character encodings.

You can select this font by calling selectInternalFont():

    // Select 8x16 internal font with Latin 1 encoding
    tft.selectInternalFont();

If you don't provide any arguments, as in the example above, you will get the default character encoding of Latin 1.

## Character Encodings

The four available 8-bit character encodings are:

| Encoding | Constant | Description |
|---|---|---|
| [ISO Latin 1](https://en.wikipedia.org/wiki/ISO/IEC_8859-1) | RA8875_FONT_ENCODING_8859_1 | Western Europe / America / Oceania |
| [ISO Latin 2](https://en.wikipedia.org/wiki/ISO/IEC_8859-2) | RA8875_FONT_ENCODING_8859_2 | Eastern Europe |
| [ISO Latin 3](https://en.wikipedia.org/wiki/ISO/IEC_8859-3) | RA8875_FONT_ENCODING_8859_3 | Southern European |
| [ISO Latin 4](https://en.wikipedia.org/wiki/ISO/IEC_8859-4) | RA8875_FONT_ENCODING_8859_4 | Northern European |

You can select an encoding by passing the constant from the table above to selectInternalFont():

    // Select 8x16 internal font with Latin 2 (Eastern Europe) encoding
    tft.selectInternalFont(RA8875_FONT_ENCODING_8859_2);

The above encodings do not define any glyphs for chracters in the range 0-31 (0x0-0x1f), due to them being control characters, but Raio has placed the first 32 symbols from the [IBM BIOS character set](https://en.wikipedia.org/wiki/Code_page_437) in those locations. Note that the `print` and `println` methods will interpret some of these characters, like CR/LF, as control characters. If you really want to display them, you can use the `putChar` or `putChars` methods.

Also, the ISO Latin 1 encoding makes the extra characters from [Windows code page 1252](https://en.wikipedia.org/wiki/Windows-1252) available in the normally-empty 128-159 (0x80-0x9f) range.

## Scaling

Although the internal font is only available in one size, fonts can be scaled by a factor of 1 to 4. Scaling the font up will make it larger, but blockier. You can also control the scaling in the horizontal and vertical directions independently.
