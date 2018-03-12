**a. What voltage level do you need to power your display? What voltage level do you need to power the display backlight?**

The display is powered at 5V, and the backlight at 3.3V.

**b. What was one mistake you made when wiring up the display? How did you fix it?**

Soldering was a challenge. At one point, the solder melted over two pins. To fix this, I re-melted the solder, wicked a little bit away, and beaded the solder over the two pins into more distinct blobs.

**c. What line of code do you need to change to make it flash your name instead of "Hello World"?**

The lcd.print() line in setup().

```
void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  // Print a message to the LCD.
  lcd.print("Hello, Emily!");
}

```

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**



**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**

