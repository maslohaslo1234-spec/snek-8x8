# Snek 8x8

A pocket-sized arcade console powered by an ESP32. It runs Snake on an 8x8 LED matrix and Flappy Bird on a 128x64 OLED display, with button controls, sound, and saved high scores.

<img width="4032" height="3024" alt="ob" src="https://github.com/user-attachments/assets/14e4fd29-3b6c-466e-807a-b1c4a9afb4c7" />

Built for [Hack Club Half Life](https://halflife.hackclub.com/).

## Features

- Snake and Flappy Bird
- Three difficulty levels
- Optional walls in Snake, bonus food, and a high-score table
- High scores and settings saved between reboots
- English and Polish interface with a saved language preference
- Menu and in-game music, sound effects, and an idle screensaver

## Hardware & PCB status

- ESP32 development board
- 8x8 LED matrix driven by two 74HC595 shift registers (hand-soldered from a DIY kit)
- SSD1306 128x64 I2C OLED display
- Five push buttons (`SW1–SW5`); current firmware uses three for game and menu controls
- Buzzer driven through a BC547 NPN transistor with a 1 kOhm base resistor
- Li-Po battery (3.7V 1400mAh), TP4056 USB-C charger module, slide switch, 5V step-up converter, and a Schottky diode on the step-up output feeding `VIN`

**PCB and CAD status :** I’ve changed my plans regarding what I wrote in the logs. I haven't made the PCB and 3d models. Right now the repo only has the schematic draft (`hardware/snek_pcb_kicad.kicad_sch` and `hardware/exports/snek_pcb_kicad.pdf`) because I first want to make it on a prototype board. Once the wired prototype is good, I plan to finish the `.kicad_pro` / `.kicad_pcb` layout andd make a proper cad desing.

[Schematic (PDF)](hardware/exports/snek_pcb_kicad.pdf)

<img width="1097" height="899" alt="image" src="https://github.com/user-attachments/assets/a210c179-9c99-4f4d-a6c8-8cbaebf9ea78" />

### Pin connections

| Part | ESP32 pin |
| --- | --- |
| 74HC595 data | GPIO 23 |
| 74HC595 latch | GPIO 16 |
| 74HC595 clock | GPIO 18 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| SW1 (Up) | GPIO 33 |
| SW2 (Down) | GPIO 27 |
| SW3 (Left) | GPIO 14 |
| SW4 (Right) | GPIO 13 |
| SW5 (Action) | GPIO 26 |
| Buzzer control | GPIO 25 |

Button pins use `INPUT_PULLUP` to `GND` (LOW = pressed). `SW1` and `SW2` are sampled for activity/screensaver wake rather than gameplay. Check your exact ESP32 pinout before wiring, and keep `GND` common across the ESP32, displays, shift registers, and power stage.

| Switch | GPIO | Planned function | Used by current firmware |
| --- | --- | --- | --- |
| SW1 | GPIO 33 | Reserved (Up/Down) | No (activity/wake only) |
| SW2 | GPIO 27 | Reserved (Up/Down) | No (activity/wake only) |
| SW3 | GPIO 14 | Left | Yes |
| SW4 | GPIO 13 | Right | Yes |
| SW5 | GPIO 26 | Action | Yes |

## Bill of materials (BOM)

Full machine-readable list is in [`BOM.csv`](BOM.csv) (totals reflect the submitted tier 1 BOM, including tax/shipping and already-owned parts):

| Part | QTY | Unit | Total | Vendor | Notes |
| --- | --- | --- | --- | --- | --- |
| 3.7V 1400mAh Li-Po Battery | 1 | $6.50 | $6.50 | Botland | Main power source |
| Li-Po Charger Module TP4056 USB-C | 1 | $1.42 | $1.42 | Botland | Charging & protection |
| Slide Switch 2-position | 1 | $1.01 | $1.01 | Botland | Power ON/OFF |
| Female Pin Headers | 1 | $2.55 | $2.55 | Botland | Sockets for modular prototyping |
| 5V Step-Up Voltage Regulator | 1 | $1.34 | $1.34 | Botland | 3.7V -> 5V |
| Tact switches | 1 | $2.53 | $2.53 | Botland | Pack entry matching BOM.csv |
| Buzzer | 1 | $1.45 | $1.45 | Botland | Audio |
| 1k ohm resistor | 1 | $0.98 | $0.98 | Botland | BC547 base limiter |
| BC547 transistor | 1 | $1.50 | $1.50 | Botland | Buzzer driver |
| 1N5819 diode | 1 | $3.00 | $3.00 | Botland | Backflow protection (kit entry) |
| ESP32 | 1 | $0.01 | $0.01 | Botland | Already owned |
| 0.96 inch OLED display | 1 | $0.01 | $0.01 | Botland | Already owned |
| LED matrix | 1 | $0.01 | $0.01 | Amazon | Already owned |
| Tax & shipping | - | - | $7.00 | - | Whole order |

## Controls

| Button | Snake | Flappy Bird |
| --- | --- | --- |
| Left | Turn left | Pause |
| Right | Turn right | Not used |
| Action | Pause (hold ~1s to exit to menu) | Flap |

In menus, Left/Right navigate and Action confirms. Language preference is stored across reboots.

## Build and upload

1. Install Arduino IDE with the Espressif ESP32 core (3.x timer API: `timerBegin`, `timerAttachInterrupt`, `timerAlarm`).
2. Install **Adafruit SSD1306** and **Adafruit GFX Library**.
3. Open `firmware/esp32_snake/esp32_snake.ino` with all sibling `.ino` files and `pins.h` intact.
4. Pick your board and port, then flash.

## Repository layout

- `firmware/esp32_snake/` — current ESP32 firmware (`esp32_snake.ino`, `Flappy.ino`, `Game.ino`, `Input.ino`, `Matrix.ino`, `Music.ino`, `OLED.ino`, `pins.h`)
- `hardware/` — `snek_pcb_kicad.kicad_sch`, `README.md`, and `exports/snek_pcb_kicad.pdf` (no finished PCB layout yet)
- `legacy/arduino_snake/` — earlier Arduino reference firmware
- `BOM.csv` — bill of materials
- `JOURNAL.md` — build notes and progress log

## Project log

Picked this back up after a long gap. The firmware is already there, the schematic v0.1 is in `hardware/`, and instead of making a PCB I'm going to build it on a prototype board first and tackle the PCB layout after that works. 
