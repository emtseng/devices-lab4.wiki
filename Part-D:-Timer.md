Our timer uses a potentiometer scaled to 0-60 seconds as input. The user can increase or decrease the time left at any point in the countdown. When the time is up, it displays the message "Time's up!".

### [Video](https://vimeo.com/259724698)

### Photos
<img src="https://dl.dropboxusercontent.com/s/5zjrchdlawwm8yy/Timer-1.jpg?dl=0" height=400px />
<img src="https://dl.dropboxusercontent.com/s/wpac6v0oe2ajb8h/Timer-2.jpg?dl=0" height=400px />
<img src="https://dl.dropboxusercontent.com/s/17bs45oonbtbrhp/Timer-3.jpg?dl=0" height=400px />

### Code
```
// include the library code:
#include <LiquidCrystal.h>

// initialize the library by associating any needed LCD interface pin
// with the arduino pin number it is connected to
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

int setter = A0;   // The potentiometer used as a time setter set on A0
int timeSet = 0;   // We store the time set on an external int,
int timeCounting = 0;   // and the time counting on an external int as well

void setup() {
  // set up the LCD's number of columns and rows:
  lcd.begin(16, 2);
  pinMode(setter, INPUT);
}

void loop() {
  // Read the value from the setter, scaled from 0-60 seconds
  int timeVal = (60 * analogRead(setter)) / 1023;
  if (timeVal != timeSet) { //If the set time has changed...
    timeSet = timeVal;
    timeCounting = timeSet;     //Reset the timeCounting to the new value
  }
  if (timeSet == 0) {
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("Set a time!");
  } else {
    if (timeCounting == 0) {
      lcd.setCursor(0,0);
      lcd.print("Time's up!");
      lcd.setCursor(0,1);
      lcd.print("          ");
    } else if (timeCounting > 0) {
      // Print the current time counting
      lcd.setCursor(0,0);
      lcd.print("Time left: ");
      lcd.setCursor(0,1);
      lcd.print("           ");
      lcd.setCursor(0,1);
      lcd.print(timeCounting);
      // Decrement for the next one
      timeCounting--;
    } 
  }
  delay(1000); //wait a second
}
```