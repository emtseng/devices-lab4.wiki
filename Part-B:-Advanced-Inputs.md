## 1. Potentiometer
### [Video](https://vimeo.com/259612384)
### Photos
<img src="https://dl.dropboxusercontent.com/s/q2neqokhhcyvfmh/AnalogInput_1.png?dl=0" width=170px alt="Image of potentiometer controlling LED intensity, part 1/4">
<img src="https://dl.dropboxusercontent.com/s/fjrfkdnbttd48ao/AnalogInput_2.png?dl=0" width=170px alt="Image of potentiometer controlling LED intensity, part 2/4">
<img src="https://dl.dropboxusercontent.com/s/lclhqfbwu8e1edg/AnalogInput_3.png?dl=0" width=170px alt="Image of potentiometer controlling LED intensity, part 3/4">
<img src="https://dl.dropboxusercontent.com/s/fi7crh5yqizsymm/AnalogInput_4.png?dl=0" width=170px alt="Image of potentiometer controlling LED intensity, part 4/4">

### Code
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

## 2. Force Sensitive Sensor

### [Video](https://drive.google.com/file/d/19nZW2bdBCBNxnbzg1YS0S9K18mx7wE_R/view?usp=sharing)


### Questions

**a. What resistance values do you see from your force sensor?**

The resistance values range from 0 to 1023. When there is no force applied, the circuit is open. As force increases, resistance decreases.

**b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)**

The relationship appears to be linear, but it is actually logarithmic.

**c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?**

Yes, but the FSR range has to be mapped to the LED values, so the sensorValue has to be divided by 4.