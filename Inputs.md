You can connect several input parts to your Arduino Nano. For my console I've chosen two simple push buttons (on/off) and a Joystick.

## Push buttons

It's very simple to connect and use a push button. One side needs to be connected with 5V. The other side needs to be connected to Ground and a pin of the Arduino. Take care that you'll connect a resistor between the push button and Ground (I used 10 kOhm) to prevent a short circuit and damage to the chip when the button is pressed.

Once you wired it correctly the Arduino will be able to read the state of the button with `digitalRead(...)`.

```c
#define PIN_BUTTON_A D11
...
if (digitalRead(PIN_BUTTON_A) == HIGH) {
  //button is pressed
} else {
  //button is NOT pressed
}
```

## Joysticks

Basically joysticks consist of two potentiometers which are resistors with changeable resistance. While rotating it's changing the resistance which leads to lower or higher output voltage. The Arduino is capable of reading those changes as numbers into our program in 10 bit (0 = high(est) resistance / 1024 = low(est) resistance).
Since there are two of them we can comprehend the horizontal and vertical position of the stick. 

Potentiometers have three pins where the outer pins need to be connected to Ground and 5V (order is not important) and the pin in the center to an analog pin on the Arduino board (like A1, A2, A3...). Don't forget that A0 is already taken by VGAX and can't be used!

If you've connected the joystick successfully you can start reading in values like that:

```c
#define PIN_STICK_X         A1
#define PIN_STICK_Y         A2

#define TOLERANCE           70

int sx = analogRead(PIN_STICK_X);
int sy = analogRead(PIN_STICK_Y);

//Please note that the directions may differ according to how you've wired your potentiometers
if (sx < TOLERANCE) //left
if (sx > 1024 - TOLERANCE) //right

if (sy < TOLERANCE) //up
if (sy > 1024 - TOLERANCE) //down
```