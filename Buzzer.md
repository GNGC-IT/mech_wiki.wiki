A Piezo Buzzer is a component that can make rudimentary beeping sounds at different pitches.

There are both Active and Passive buzzers, and generally they have different purposes:

* Active buzzers are slightly simpler to work with, but aren't particularly good for trying to make specific pitches.
* Passive buzzers are a little harder to use, but are great to use when making simple songs and melodies

Arduino has a built-in function called Tone() that we can use to make sounds at different pitches.

We usually use the HC-SR04 model of US sensor, but there are others available.


## Wiring

When wiring up a HC-SR04 there are a few elements to note:

- With less than 5v, the sensor won't work, so you need to ensure you're supplying 5v to the voltage pin.

- The rest of the wiring is fairly simple, and you can use any pins to connect the Echo and Trigger pins.

<img src="https://github.com/GNGC-IT/mech_wiki/blob/main/Images/Ultrasonic/US_wiring.png">
        

## Code



**Making Basic Sounds** - Just making a couple of basic notes to demonstrate

```c++
#define NOTE_C4  262
#define NOTE_E4  330
#define NOTE_G4  392

int buzzer = 8;

void setup() {
  tone(buzzer, NOTE_C4);
  delay(250);
  tone(buzzer, NOTE_E4);
  delay(250);
  tone(buzzer, NOTE_G4);
  delay(500);
  noTone(buzzer);
}

void loop() {

}
```


**Simple Melody** - I don't know what it's called but it goes "da dada da da. da da!"
```c++
#define NOTE_C4  262
#define NOTE_G3  196
#define NOTE_A3  220
#define NOTE_B3  247
#define NOTE_C4  262


// notes in the melody:
int melody[] = {
  NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4
};

// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {
  4, 8, 8, 4, 4, 4, 4, 4
};

void setup() {
  // iterate over the notes of the melody:
  playMelody();
}

void loop() {
  // no need to repeat the melody.
}

void playMelody(){
  for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second
    // divided by the note type.
    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(8, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(8);
  }
```

**Brooklyn Nine-Nine Theme** - I made it a while ago for fun ¯\_(ツ)_/¯
```c++
#define NOTE_E2  82
#define NOTE_G2  98
#define NOTE_A2  110
#define NOTE_AS2 117
#define NOTE_B2  123
#define NOTE_D3  147
#define NOTE_E3  165

// notes in the melody:
int melody[] = {
  NOTE_E2, NOTE_G2, NOTE_A2, NOTE_AS2, NOTE_B2, NOTE_D3, NOTE_A2, NOTE_AS2, NOTE_B2, NOTE_D3, NOTE_E3
};

// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {
  3, 3, 3, 3, 4, 4, 3, 3, 3, 3, 2
};

void setup() {
  playMelody();
}

void loop() {
  // no need to repeat the melody.
}

void playMelody() {
  int melodyLength = sizeof(melody) / sizeof(melody[0]);
  for (int thisNote = 0; thisNote < melodyLength; thisNote++) {
    // to calculate the note duration, take one second
    // divided by the note type.
    // e.g., quarter note = 1000 / 4, eighth note = 1000 / 8, etc.
    int noteDuration = 1000 / noteDurations[thisNote];
    tone(8, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.
    // the note's duration + 30% seems to work well:
    int pauseBetweenNotes = noteDuration * 1.30;
    delay(pauseBetweenNotes);
    // stop the tone playing:
    noTone(8);
  }
}
```

**Zelda Chest Opening Theme** - Great for when a box opens!
```c++

int speakerPin = 8;
const int switchPin = 1;

char notes[] = "gabygabyxzCDxzCDabywabywzCDEzCDEbywFCDEqywFGDEqi        azbC"; // a space represents a rest
int length = sizeof(notes); // the number of notes
int beats[] = { 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 1,1,1,1, 2,3,3,16,};
int tempo = 75;

void playTone(int tone, int duration) {
  for (long i = 0; i < duration * 1000L; i += tone * 2) {
    digitalWrite(speakerPin, HIGH);
    delayMicroseconds(tone);
    digitalWrite(speakerPin, LOW);
    delayMicroseconds(tone);
  }
}

void playNote(char note, int duration) {
  char names[] = { 'c', 'd', 'e', 'f', 'g', 'x', 'a', 'z', 'b', 'C', 'y', 'D', 'w', 'E', 'F', 'q', 'G', 'i' };
  // c=C4, C = C5. These values have been tuned.
  int tones[] = { 1898, 1690, 1500, 1420, 1265, 1194, 1126, 1063, 1001, 947, 893, 843, 795, 749, 710, 668, 630, 594 };
   
  // play the tone corresponding to the note name
  for (int i = 0; i < 18; i++) {
    if (names[i] == note) {
      playTone(tones[i], duration);
    }
  }
}

void setup() {
pinMode(switchPin, INPUT);
digitalWrite(switchPin, HIGH);
}

void loop() {
  pinMode(speakerPin, OUTPUT);
  if (digitalRead(switchPin) == 1) {
    for (int i = 0; i < length; i++) {
    if (notes[i] == ' ') {
      delay(beats[i] * tempo); // rest
    } else {
      playNote(notes[i], beats[i] * tempo);
    }
    
    // pause between notes
    delay(tempo / 2); 
  }
  }
  delay(100);
}

```

If you have any requests, let us know!