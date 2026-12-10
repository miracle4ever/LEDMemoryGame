# LEDMemoryGame
A simple 5-LED and 5-button memory game on Arduino with a buzzer.

## Demo Video
YouTube: https://youtube.com/shorts/OnEFQ7So6ew?feature=share

## How to Run It
1. Wire the 5 LEDs (with resistors) to pins `2, 4, 6, 8, 10`, the 5 buttons to pins `3, 5, 7, 9, 11` and `GND`, and the buzzer to pin `12`.
2. Open the project folder (`MemoryGame/`) in **Arduino IDE**, select your board and port, and click **Upload**.

## How To Play
  1. The game will flash all LEDS and plays a tone at the start. It will then add two random LEDs to the sequence each round and plays them back with different buzzer notes.
  2. Press the matching (color) in order. If wrong button is pressed, it will flash all the LEDs, sounds the buzzer to signal FAIL, and restarts.

## Pins
- LEDs: Red (`2`), Yellow (`4`), Green (`6`), Blue (`8`), White (`10`)
- Buttons (`INPUT_PULLUP`): Red (`3`), Yellow (`5`), Green (`7`), Blue (`9`), White (`11`)
- Buzzer: pin `12`
