# Smart Traffic Light (Bluetooth Controlled)

An Arduino traffic light that works automatically with a car-detection sensor and can also be controlled manually from a phone over Bluetooth. Built as a wireless communication course project.

## Features
- **Auto mode**: stays red until the IR sensor detects a car, then switches to green with a buzzer, goes through yellow, and returns to red
- **Manual mode**: force the light to red, green, or yellow from a Bluetooth app
- **Buzzer alert** when the light turns green

## Hardware
- Arduino board
- IR obstacle sensor (car detection)
- Red, yellow, and green LEDs (with resistors)
- Buzzer
- Bluetooth module (HC-05 or similar)

## Pin Connections
| Component | Pin |
|-----------|-----|
| IR sensor | 9 |
| Red LED | 10 |
| Yellow LED | 11 |
| Green LED | 12 |
| Buzzer | 3 |
| Bluetooth module | 4, 5 (SoftwareSerial) |

## Bluetooth Commands
Send a single character from any Bluetooth serial terminal app:

| Command | Action |
|---------|--------|
| `A` | Auto mode (sensor controlled) |
| `R` | Red light |
| `G` | Green light (with buzzer) |
| `Y` | Yellow light |

## How to Run
1. Wire the components using the table above.
2. Open `Smart_Traffic_Lights.ino` in the Arduino IDE.
3. Upload it to your Arduino.
4. Pair your phone with the Bluetooth module and send a command with a Bluetooth terminal app.

## What I Learned
- Using sensors and digital outputs with Arduino
- Wireless control with Bluetooth and SoftwareSerial
- Building a simple state-based control system

## Author
Saad Almoosa
