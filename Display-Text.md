**Displaying constant string:**

```c
const char str_score[] PROGMEM = "SCORE"; //define constant string (can't be changed)

//Draw yellow text at location 0, 0 (top left)
drawTextPROGMEM(str_score, 0, 0, COLOR_YELLOW); 

byte width_score = getWidth(str_score, true); //measure string width
//Draw yellow text centered horizontally
drawTextPROGMEM(str_score, (VGAX_WIDTH - width_score) / 2, 0, COLOR_YELLOW); 
```

Always consider storing constant strings to _PROGMEM_ to save SRAM memory space since strings use one Byte per character. Can be used for titles, captions or instructions for example.


***


**Display variable text:**

```c
byte score = 24; //score variable, will change during playing the game!
...

//We need to convert the score value (number) into an array of chars.
//I considered splitting the number by dividing and applying modulo (%) to it.
char scoreStr[] = {0, 0, 0};
char *scrptr = &scoreStr[2]; //create pointer starting at index 2
byte s = score;
byte sl = 3;
while (sl--) {
    //s % 10 returns the rest of the division (s / 10) which equals the right most digit of the number `s`
    //We'll need to add 48 to convert the number into the equivalent character
    //Key code of numbers starts at 48, see ASCII table
    *scrptr = (s % 10) + 48; 
    s /= 10; //jump to next decimal place
    scrptr--; //decrease pointer
}

//Draw to fixed point
drawText(scoreStr, 5, 5, COLOR_WHITE); 

//Or draw it centered horizontally
//Second parameter needs to be `false` because the string isn't in PROGMEM
byte width_score = getWidth(scoreStr, false); 
drawText(scoreStr, (VGAX_WIDTH - width_score) / 2, 10, COLOR_YELLOW);
```
