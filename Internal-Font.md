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

## Scaling

Although the internal font is only available in one size, fonts can be scaled by a factor of 1 to 4. Scaling the font up will make it larger, but blockier. You can also control the scaling in the horizontal and vertical directions independently.
