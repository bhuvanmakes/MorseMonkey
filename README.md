# Morse Monkey

A USB Morse-code trainer shaped like a toy monkey, built around an ESP32-C3 SuperMini. There is no display on purpose: a printed cheatsheet comes with it, so you learn the sound and rhythm of the code rather than reading letters off a screen.

This is the canonical repository: [bhuvanmakes/MorseMonkey](https://github.com/bhuvanmakes/MorseMonkey). It replaces the retired `bhuvanbagwe/Morse_Monkey` URL.

## What is in this repository

- `morse_monkey_v1.ino` — V1 firmware for an ESP32-C3 SuperMini
- This README and an MIT license

The Instructables write-up also refers to 3D models and a PCB designed in an online EDA tool. **Those files are not in this repository.**

## Hardware (from the firmware comments and the Instructable)

| Part | Role | Pin (V1) |
|---|---|---|
| ESP32-C3 SuperMini | Controller (USB-C for power and programming) | — |
| BOOT button | User Morse key (active LOW) | GPIO 9 |
| Trainer LED | Plays the target Morse pattern | GPIO 4 |
| User LED | Lights while the button is held | GPIO 3 |
| Passive buzzer | Tones for symbols and right/wrong feedback | GPIO 2 |

GPIO 9 is a boot-strapping pin on the ESP32-C3. Do not hold the BOOT button while the board is powering on or resetting.

## How the firmware behaves

1. The trainer LED and buzzer play a target character from a short lesson (`ETANIMSOH` in V1).
2. You answer with the BOOT button: a short press is a dot, a long press is a dash (threshold 300 ms).
3. After a pause, the sketch checks the answer: a correct answer gets a chirp and the next character; a wrong answer gets an error chirp and the same character is replayed.

Open the sketch in Arduino IDE, select an ESP32-C3 board, and upload it. There are no extra libraries beyond the Arduino core.

## Links

- Instructable (published 26 Oct 2026): https://www.instructables.com/MorseMonkey-Why-Dont-You-Know-Morse-Code-a-Toy-Mon/
- Site: https://bhuvanmakes.github.io/projects/morse-monkey/

## License

[MIT License](LICENSE).
