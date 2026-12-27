# Water tank overflow detection and pump control (Arduino)

One of my university projects: an automatic water tank filler that stops the pump and sounds a buzzer when the tank is full, with a manual switch for when you want to run the pump yourself.

The full write-up is in `report/water-tank-overflow-detection-report.pdf`.

## What it does

- A **non-contact liquid level sensor** (XKC-Y25-T12V type) sits on the outside of the tank and detects water at the full level, so nothing goes into the water.
- When the tank is full, the Arduino **cuts the pump** and **sounds a buzzer**.
- A **push-button** lets you run the pump by hand regardless of the sensor, with debouncing so one press is one action.
- The pump is switched with a **transistor or MOSFET** (TIP120 / IRF540N) with a **flyback diode**, so the Arduino never carries the pump current.
- Serial output on the Arduino for debugging.

## Circuit

| Signal | Arduino pin |
| --- | --- |
| Level sensor output | D2 |
| Buzzer | D4 |
| Manual switch (with pull-down resistor) | D5 |
| Pump driver (transistor/MOSFET gate) | switching output, pump on its own supply |

## Parts

Arduino Uno, XKC-Y25-T12V non-contact level sensor, submersible pump with an external supply, TIP120 or IRF540N, 1N4007 flyback diode, buzzer, push button, 1 k and 10 k resistors, breadboard, jumper wires. Total cost as built: about Rs 5,558.

## How it works

The Arduino reads the sensor and the switch every loop. If the sensor reports full, the pump output goes low and the buzzer sounds. The manual switch toggles the pump state on its own, so the system is still usable if the sensor fails or the tank is being filled by hand. The sensor is calibrated by setting its height on the tank wall at the level you want the pump to stop.

## What I would add next

- More sensor points (low and medium level) so the pump starts on its own as well as stopping on its own.
- A WiFi or GSM notification instead of only a buzzer, so you hear about it anywhere in the house.
- A timer cut-off as a second safety, in case the sensor sticks.
- Dry-run detection so the pump does not run with the source tank empty.

## Repo layout

```
report/water-tank-overflow-detection-report.pdf   project report (4 pages)
```
