The colour depth of this device is 2 bit. This means there are four different colours that you can achieve. I considered connecting D7 to Red and Green and D6 to Blue. This results in having the colours:

**Black (`00`), Yellow (`10`), Blue (`01`), White (`11`)**

In my code I defined them like the following example in order to make them easy to use.

```c
#define COLOUR_BLACK   0
#define COLOUR_BLUE    1
#define COLOUR_YELLOW  2
#define COLOUR_WHITE   3
```

All drawing functions are provided by the VGAX library, you can take a look at all possible functions [here](https://github.com/smaffer/vgax#library-usage)

