# Arduino

Arduino projects, libraries, and reference materials.

## Repository Structure

```
arduino/
├── libraries/                  # Arduino libraries
│   ├── Adafruit_Circuit_Playground/
│   └── DHT/
└── starter_kit/                # ELEGOO Super Starter Kit (UNO R3)
    ├── Datasheet/              # Component datasheets (PDFs)
    └── English/
        ├── code/               # Lesson example sketches
        └── Libraries/          # Library source (extracted)
```

## Libraries

| Library | Description |
|---------|-------------|
| `Adafruit_Circuit_Playground` | Adafruit Circuit Playground board support |
| `DHT` | DHT11/DHT22 temperature & humidity sensor (non-blocking) |

## Starter Kit Lessons

| Lesson | Topic |
|--------|-------|
| 4  | RGB LED |
| 5  | Digital Inputs (Button) |
| 6  | Making Sounds (Active Buzzer) |
| 7  | Passive Buzzer |
| 8  | Ball Switch |
| 9  | Servo Motor |
| 10 | Ultrasonic Sensor (HC-SR04) |
| 11 | DHT11 Temperature & Humidity Sensor |
| 12 | Analog Joystick Module |
| 13 | IR Receiver Module |
| 14 | LCD Display (LiquidCrystal) |
| 15 | Thermometer |
| 16 | Eight LEDs with 74HC595 |
| 17 | The Serial Monitor |
| 18 | Photocell |
| 19 | 74HC595 and Segment Display |
| 20 | Four-Digit Seven-Segment Display |
| 21 | DC Motors |
| 22 | Relay |
| 23 | Stepper Motor |
| 24 | Controlling Stepper Motor with IR Remote |

## Setup

1. Install [Arduino IDE](https://www.arduino.cc/en/software)
2. Copy the folders in `libraries/` to your Arduino libraries directory:
   - macOS: `~/Documents/Arduino/libraries/`
