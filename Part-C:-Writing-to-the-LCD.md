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

[VIDEO](https://vimeo.com/259711377)
![](https://dl.dropboxusercontent.com/s/kr88y4x5ah18zku/Multimeter-clip.png?dl=0)

```
#include <LiquidCrystal.h>

const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int sensorPin = A0;    // select the input pin for the potentiometer
int sensorValue = 0;  // variable to store the value coming from the sensor

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  lcd.print("Sensor val: ");
  pinMode(sensorPin, INPUT);
}

void loop() {
  lcd.setCursor(0,1);
  // read the value from the sensor:
  sensorValue = analogRead(sensorPin);
  // transmit that value to the LCD, scaled for analogWrite (1023 -> 255)
  lcd.print(sensorValue / 4);
  lcd.print(" ");
}
```


**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**

[VIDEO](https://vimeo.com/259711366)
![](https://dl.dropboxusercontent.com/s/rgsi9swc58c4f52/Wrestling-clip.png?dl=0)

```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int wrestler1 = A0;   // Wrestler 1 lives on A0
int wrestler2 = A1;   // Wrestler 2 lives on A1

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  pinMode(wrestler1, INPUT);
  pinMode(wrestler2, INPUT);
}

void loop() {
  // read the value from the wrestlers:
  int w1 = analogRead(wrestler1);
  int w2 = analogRead(wrestler2);
  if (w2 > w1) {
    lcd.setCursor(0,0);
    lcd.print("W2 is winning by:");
    lcd.setCursor(0,1);
    lcd.print((w2 - w1) / 4);
  } else if (w1 > w2) {
    lcd.setCursor(0,0);
    lcd.print("W1 is winning by:");
    lcd.setCursor(0,1);
    lcd.print((w1 - w2) / 4);
  } else {
    lcd.setCursor(0,1);
    lcd.print("                ");
    lcd.setCursor(0,0);
    lcd.print("Wrestlers, go!  ");
  }
}
```
