# Part A. Revisiting Blink

1. Blinking

**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**

loop() needed to be added to the setup function:

```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  loop();
}
```

**b. What line(s) of code do you need to change to change the rate of blinking?**

The delays between blinks in the loop() function needed to be adjusted.
```
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(3000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

**c. What circuit element would you want to add to protect the board and LED?**

2. Digitally toggling LEDs

**a. Which lines do you need to modify to correspond with your button and LED pins?**

The consts corresponding to buttonPin and ledPin.
```
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  9;      // the number of the LED pin
```

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**

To switch the lights, I changed the constants passed in the loop() conditional.
```
void loop() {
  buttonState = digitalRead(buttonPin);
  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  } else {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  }
}
```
