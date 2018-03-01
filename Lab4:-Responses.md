# Part A. Revisiting Blink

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

```

```