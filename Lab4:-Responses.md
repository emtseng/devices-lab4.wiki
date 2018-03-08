# Part A. Revisiting Blink

## 1. Blinking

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

A resistor!

## 2. Digitally toggling LEDs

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
## 3. Fading

**a) Which line(s) of code do you need to modify to correspond with your LED pin?**

My LED is actually already on pin 9, so I did not need to modify the code.

**b) How would you change the rate of fading?**
Change the milliseconds the LED delays in loop().

```
void loop() {
  // set the brightness of pin 9:
  analogWrite(led, brightness);

  // change the brightness for next time through the loop:
  brightness = brightness + fadeAmount;

  // reverse the direction of the fading at the ends of the fade:
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  // wait for __ milliseconds to see the dimming effect
  delay(15);
}
```

**c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?**


# Part B: Advanced Inputs

## 1. Potentiometer
Change the code so that the LED fades and brightens with the analog value of the potentiometer, like a dimmer. (Save this code! We'll be using it again soon...)

```
int sensorPin = A0;    // select the input pin for the potentiometer
int ledPin = 9;      // select the pin for the LED
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // declare the ledPin as an OUTPUT:
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // transmit that value to the LED, caled for analogWrite (1023 -> 255)
  analogWrite(ledPin, sensorValue / 4);
}
```