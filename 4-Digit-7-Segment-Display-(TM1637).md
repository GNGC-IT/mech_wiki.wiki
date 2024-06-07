4 Digit 7 Segment displays are really useful components in robotics! However, most of the time the wiring for them out of the box is a bit of nightmare. The part you have in your kit for example is very annoying to use and uses a lot of your pins.

This tutorial is for the 4 Digit 7 Segment display with the TM1637 chip backpack, which condenses the pins down to two digital pins (plus 5V and GND).


<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/7Seg/7Seg.jpg">

## Wiring

When wiring up a HC-SR04 there are a few elements to note:

- With less than 5v, the sensor won't work, so you need to ensure you're supplying 5v to the voltage pin.

- The rest of the wiring is fairly simple, and you can use any pins to connect the Echo and Trigger pins.

<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/Ultrasonic/US_wiring.png">
        

## Code

The easiest way to use this sensor is by using the [HCSR04 library by Martinsos](https://github.com/Martinsos/arduino-lib-hc-sr04)

I do not recommend using this sensor without a library, but there are some instances, like in TinkerCAD, where importing libraries is not an option. I've provided code that works without a library further below if you need it.

**Using the HC-SR04 Library** - Simply reading values from the ultrasonic sensor.

```c++
#include <HCSR04.h>

// Initialize sensor that uses digital pins 13 and 12.
const byte triggerPin = 13;
const byte echoPin = 12;
UltraSonicDistanceSensor distanceSensor(triggerPin, echoPin);

void setup () {
    Serial.begin(9600);  // We initialize serial connection so that we could print values from sensor.
}

void loop () {
    // Every 500 miliseconds, do a measurement using the sensor and print the distance in centimeters.
    float distance = distanceSensor.measureDistanceCm();
    Serial.println(distance);
    delay(500);
}
```


**Without using a library** - Hopefully you can see why I don't recommend it!

```c++
/*
  Ultrasonic Sensor HC-SR04 and Arduino Tutorial

  by Dejan Nedelkovski,
  www.HowToMechatronics.com

*/
// defines pins numbers
const int trigPin = 13;
const int echoPin = 12;
// defines variables
long duration;
int distance;
void setup() {
  pinMode(trigPin, OUTPUT); // Sets the trigPin as an Output
  pinMode(echoPin, INPUT); // Sets the echoPin as an Input
  Serial.begin(9600); // Starts the serial communication
}
void loop() {
  // Clears the trigPin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  // Sets the trigPin on HIGH state for 10 micro seconds
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  // Reads the echoPin, returns the sound wave travel time in microseconds
  duration = pulseIn(echoPin, HIGH);
  // Calculating the distance
  distance = duration * 0.034 / 2;
  // Prints the distance on the Serial Monitor
  Serial.print("Distance: ");
  Serial.println(distance);
}
```