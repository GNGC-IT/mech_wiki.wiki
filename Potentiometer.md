Potentiometers, or variable resistors, are the simplest kind of analog input to use.

They use a wiper that moves across resistive material to change the resistance. We can read the amount of resistance that it is registering.

<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/Potentiometer/typesOfPots.png">
<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/Potentiometer/howPot.jpg" height="200px">

## Wiring

Wiring up a pot is fairly simple:

- Plug the middle pin into an analog pin on your microcontroller, and plug the other two wires into voltage and ground
    - Depending on which side you plug into voltage and ground, it will change the way you turn the knob to increase the value


        
<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/Potentiometer/pot_wiring.png">

## Code

**Reading Values** - Simply reading values from the LDR's connected pin.

```c++
int pot = A0;

// the setup function runs once when you press reset or power the board
void setup() {  
  Serial.begin(9600);
}

// the loop function runs over and over again forever
void loop() {
  int value = analogRead(pot);
  Serial.println(value);
}
```
