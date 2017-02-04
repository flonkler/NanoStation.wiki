### `byte getWidth(const char* text, boolean progmem)`
Returns the width of a string. Set `progmem` to true if you want to `text` originates from _PROGMEM_ otherwise choose false.

**Example:**
```c
//Draws string "SCORE" centered horizontally.
const char str_score[] PROGMEM = "SCORE";
byte width_score = getWidth(str_score, true);
drawTextPROGMEM(str_score, (VGAX_WIDTH - width_score) / 2, 0, COLOR_YELLOW);
```


***


### `byte charWidth(char c)`

Returns width of a single char. Used by `getWidth()`.


***


### `void drawTextPROGMEM(const char* text, byte x, byte y, byte color)`

Draws text from _PROGMEM_

**Example:**
```c
const char str_title[] PROGMEM = "MY GAME";
drawTextPROGMEM(str_title, 5, 5, COLOR_WHITE);
```


***


### `void drawText(const char* text, byte x, byte y, byte color)`

Draws string. Avoid using this function except for variable texts like score points.

**Example:**
```c
char scoreStr[] = {0, 0, 0}; //fixed array
char *scrptr = &scoreStr[2]; //create pointer starting at index 2
byte s = score; //copy score
byte sl = 3;
while (sl--) {
    //We need to fill the array scoreStr with the all digits from the score
    //e. g.: score = 1 5 7
    //               | | |
    //               +-|-|----[ + 48 ]--->               { 49,
    //                 +-|----[ + 48 ]--->  scoreStr[] =   53,
    //                   +----[ + 48 ]--->                 55 }
    *scrptr = (s % 10) + 48; //+ 48 because '0' has char code 48, '1' has 49, '2' has 50 etc.
    s /= 10; //jump to next decimal place
    scrptr--; //decrease pointer
}

drawText(scoreStr, 5, 5, COLOR_WHITE); //draw result
```
