The font definition is pretty important to display characters and numbers for score, title or so. Unlike to standard computer fonts, we'll only define the pixels not the paths, where each glyph will take 32 bits (4 Byte) of space.
This means all uppercase letters and numbers summed up need 36 * 4 Byte of space which are 144 Byte.

## Font data

First of all we need to define how much space one glyph needs and how many we'll define in general
```
#define FNT_SYMBOLS_COUNT   36
#define FNT_HEIGHT          5
#define FNT_BYTE_LENGTH     4
```
- `SYMBOLS_COUNT` defines that the list will contain 36 characters (0-9, A-Z)
- `HEIGHT` represents the height of one character and is fixed to 5 pixel
- `BYTE_LENGTH` tells us that, as already mentioned, each character will take 4 byte of memory space

Generally we're lacking memory space so we **definitely need to** save the pixel information into the _PROGMEM_. Our font data will be saved in this way:

```c
const byte fnt_data[FNT_SYMBOLS_COUNT][FNT_BYTE_LENGTH] PROGMEM = {
  {0b00000000, 0b00111101, 0b10110111, 0b10000011}, //glyph 0
  {0b00000000, 0b00010110, 0b01001011, 0b10000011}, //glyph 1
  {0b00000000, 0b00111001, 0b11110011, 0b10000011}, //glyph 2
  {0b00000000, 0b00111001, 0b11100111, 0b10000011}, //glyph 3
  {0b00000000, 0b00101101, 0b11100100, 0b10000011}, //glyph 4
  {0b00000000, 0b00111100, 0b11100111, 0b10000011}, //glyph 5
  {0b00000000, 0b00111100, 0b11110111, 0b10000011}, //glyph 6
  {0b00000000, 0b00111001, 0b00100100, 0b10000011}, //glyph 7
  {0b00000000, 0b00111101, 0b11110111, 0b10000011}, //glyph 8
  {0b00000000, 0b00111101, 0b11100111, 0b10000011}, //glyph 9
  {0b00000011, 0b01001111, 0b11001100, 0b10000100}, //glyph A
  {0b00000111, 0b01001111, 0b01001111, 0b00000100}, //glyph B
  {0b00000011, 0b01001100, 0b01001011, 0b00000100}, //glyph C
  {0b00000111, 0b01001100, 0b11001111, 0b00000100}, //glyph D
  {0b00000000, 0b00111100, 0b11010011, 0b10000011}, //glyph E
  {0b00000000, 0b00111100, 0b11010010, 0b00000011}, //glyph F
  {0b00000011, 0b01000101, 0b11001011, 0b00000100}, //glyph G
  {0b00000100, 0b11001111, 0b11001100, 0b10000100}, //glyph H
  {0b00000000, 0b00111010, 0b01001011, 0b10000011}, //glyph I
  {0b00000000, 0b10001000, 0b11001011, 0b00000100}, //glyph J
  {0b00000100, 0b11010110, 0b01010100, 0b10000100}, //glyph K
  {0b00000000, 0b00100100, 0b10010011, 0b10000011}, //glyph L
  {0b10001110, 0b11101011, 0b00011000, 0b10000101}, //glyph M
  {0b10001110, 0b01101011, 0b00111000, 0b10000101}, //glyph N
  {0b00000011, 0b01001100, 0b11001011, 0b00000100}, //glyph O
  {0b00000111, 0b01001111, 0b01000100, 0b00000100}, //glyph P
  {0b00000011, 0b01001100, 0b11011011, 0b10000100}, //glyph Q
  {0b00000111, 0b01001111, 0b01001100, 0b10000100}, //glpyh R
  {0b00000011, 0b11000011, 0b00001111, 0b00000100}, //glpyh S
  {0b00000000, 0b00111010, 0b01001001, 0b00000011}, //glyph T
  {0b00000100, 0b11001100, 0b11001011, 0b00000100}, //glyph U
  {0b00000000, 0b00101101, 0b10110101, 0b00000011}, //glyph V
  {0b10001100, 0b01101011, 0b01010101, 0b00000101}, //glyph W
  {0b00000100, 0b11001011, 0b01001100, 0b10000100}, //glpyh X
  {0b00000000, 0b00101101, 0b10101001, 0b00000011}, //glyph Y
  {0b00000000, 0b00111001, 0b01010011, 0b10000011}, //glyph Z
};
```

## Font protocol

As I've already mentioned each character consists of 32 bits. Since their width is different, for example `W` needs more space than `I`, they need to contain their specific width.

```
[        PIXEL INFORMATION      ] [     WIDTH     ]
[             25 bit            ] [     7 bit     ] 
[ 10001.11011.10101.10001.10001 ] [ 0000101 (= 5) ] = glyph M
  |     |     |     |     |
  +-----|-----|-----|-----|----->  X  -  -  -  X
        +-----|-----|-----|----->  X  X  -  X  X
              +-----|-----|----->  X  -  X  -  X
                    +-----|----->  X  -  -  -  X
                          +----->  X  -  -  -  X

================================================
[ 0000000000.111.010.010.010.111 ] [ 0000011 (= 3) ] = glyph I
   ^^^^^^^^ |   |   |   |   |         
      |     +---|---|---|---|--->  X  X  X
      |         +---|---|---|--->  -  X  -
    unused          +---|---|--->  -  X  -
                        +---|--->  -  X  -
                            +--->  X  X  X

===============================================
[ 00000.1001.1010.1100.1010.1001 ] [ 0000100 (= 4) ] = glyph K
   ^^^ |    |    |    |    |
    |  +----|----|----|----|---->  X  -  -  X
    |       +----|----|----|---->  X  -  X  -
  unused         +----|----|---->  X  X  -  -
                      +----|---->  X  -  X  -
                           +---->  X  -  -  X
```

**Lower case letters:**

The maximum width of a character is limited to 5 because the height is fixed to 5 and the space for pixel information are 25 bits. So it's possible to split the 7 bit long WIDTH field to 3 bit for the actual width and 4 bit for the _OFFSET_.

This allows us to draw lower case characters like `q`, whose lowest pixel is below the one of the others or special characters like `"`, which are above usual glyphs. I plan to add this feature and according pixel information of lower case letters to `fnt_data`.

If you want you can even submit your own `fnt_data` so that I can add it to the project and make it usable for other developers.








