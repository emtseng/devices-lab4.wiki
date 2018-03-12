## 1. Potentiometer
**Change the code so that the LED fades and brightens with the analog value of the potentiometer, like a dimmer. (Save this code! We'll be using it again soon...)**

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
  // transmit that value to the LED, scaled for analogWrite (1023 -> 255)
  analogWrite(ledPin, sensorValue / 4);
}
```

[Video](https://vimeo.com/259612384)

![Image of potentiometer controlling LED intensity, part 1/4][https://dl.dropboxusercontent.com/s/q2neqokhhcyvfmh/AnalogInput_1.png?dl=0]
![Image of potentiometer controlling LED intensity, part 2/4][https://dl.dropboxusercontent.com/s/fjrfkdnbttd48ao/AnalogInput_2.png?dl=0]
![Image of potentiometer controlling LED intensity, part 3/4][https://dl.dropboxusercontent.com/s/lclhqfbwu8e1edg/AnalogInput_3.png?dl=0]
![Image of potentiometer controlling LED intensity, part 4/4][https://dl.dropboxusercontent.com/s/fi7crh5yqizsymm/AnalogInput_4.png?dl=0]