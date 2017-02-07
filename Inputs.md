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