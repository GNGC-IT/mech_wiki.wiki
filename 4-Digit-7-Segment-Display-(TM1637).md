4 Digit 7 Segment displays are really useful components in robotics! However, most of the time the wiring for them out of the box is a bit of nightmare. The part you have in your kit for example is very annoying to use and uses a lot of your pins.

This tutorial is for the 4 Digit 7 Segment display with the TM1637 chip backpack, which condenses the pins down to two digital pins (plus 5V and GND).


<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/7Seg/7seg.jpg" width="400px">

## Wiring

Thankfully the wiring for these is incredibly simple. You can just connect the voltage and ground pins, and then the other two pins to digital pins of your choice. Here, they are connected as : Clock - Pin 2, DIO - Pin 3

<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/7Seg/7Seg_wiring.png">

## Code

This component requires a library to use, so you will need to download the library first to use it. [Here is the library's documentation.](https://github.com/avishorp/TM1637)

This example code moves and gives examples of various different ways to use the display, going from simple to complex. Check the comments next to each.

**Full Example Code** - Demonstrates a range of abilities of the library and component.

```c++
// Include the library
#include <TM1637Display.h>

// Define the connections pins
#define CLK 2
#define DIO 3

// Create a display object of type TM1637Display
TM1637Display display = TM1637Display(CLK, DIO);

// Create an array that turns all segments ON
const uint8_t allON[] = {0xff, 0xff, 0xff, 0xff};

// Create an array that turns all segments OFF
const uint8_t allOFF[] = {0x00, 0x00, 0x00, 0x00};

// Create an array that sets individual segments per digit to display the word "dOnE"
const uint8_t done[] = {
  SEG_B | SEG_C | SEG_D | SEG_E | SEG_G,           // d
  SEG_A | SEG_B | SEG_C | SEG_D | SEG_E | SEG_F,   // O
  SEG_C | SEG_E | SEG_G,                           // n
  SEG_A | SEG_D | SEG_E | SEG_F | SEG_G            // E
};

// Create degree celsius symbol
const uint8_t celsius[] = {
  SEG_A | SEG_B | SEG_F | SEG_G,  // Degree symbol
  SEG_A | SEG_D | SEG_E | SEG_F   // C
};

void setup() {

}

void loop() {
	// Set the brightness to 5 (0=dimmest 7=brightest)
	display.setBrightness(5);

	// Set all segments ON
	display.setSegments(allON);

	delay(2000);
	display.clear();

	// Show counter 0-9
	int i;
	for (i = 0; i < 10; i++) {
		display.showNumberDec(i);
		delay(50);
	}

	delay(2000);
	display.clear();

	display.showNumberDec(-12);			// Prints _-12
	delay(2000);
	display.clear();
	
	display.showNumberDec(-999);		// Prints -999
	delay(2000);
	display.clear();
	
	display.showNumberDec(31, false);	// Prints __31
	delay(2000);
	display.clear();
	
	display.showNumberDec(31, true);	// Prints 0031
	delay(2000);
	display.clear();
	
	display.showNumberDec(14, false, 2, 1);	// Prints _14_
	delay(2000);
	display.clear();
	
	display.showNumberDec(-5, false, 3, 0);	// Prints _-5_
	delay(2000);
	display.clear();

	// Prints 12:34
	display.showNumberDecEx(1234, 0b11100000, false, 4, 0);

	delay(2000);
	display.clear();

	// Prints 15°C
	int temperature = 15;
	display.showNumberDec(temperature, false, 2, 0);
	display.setSegments(celsius, 2, 2);

	delay(2000);
	display.clear();
	
	// Prints dOnE
	display.setSegments(done);

	while(1);
}
```