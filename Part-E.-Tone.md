### Questions

**a. How would you change the code to make the song play twice as fast?**

Change the note duration calculation to divide 500 milliseconds (1s / 2) by the note type.

```
void setup() {
  // iterate over the notes of the melody:
  for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second divided by the note type.
    //e.g. quarter note = 500 / 4, eighth note = 1000/8, etc.
    int noteDuration = 500 / noteDurations[thisNote]; #calculated with 500 seconds to play 2x as fast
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

**b. What song is playing?**

The Star Wars theme!