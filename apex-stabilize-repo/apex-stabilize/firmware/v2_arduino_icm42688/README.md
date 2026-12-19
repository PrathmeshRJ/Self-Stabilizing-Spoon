# V2 firmware (Arduino Nano + ICM-42688-P + EMAX ES08MD II)

Current prototype firmware.

## What it does

- Fixed-rate loop timed with `micros()`
- Roll/pitch from `atan2()`
- Tremor vs intentional motion separation (4.0 Hz low-pass)
- Servo output low-pass (12 Hz), 3 us deadband, `writeMicroseconds()`
- Conservative pulse range 1300-1700 us (placeholder)

## Dependencies

- Arduino IDE
- `finani/ICM42688` (fallback: `DFRobot_ICM42688`)
- Note: the library needed a fix for an AVR `cstdint` compile error. TODO: document the exact fix here.

## Wiring

IMU on SPI through a 3.3 V <-> 5 V logic-level shifter.

TODO: add the pin mapping table (SCK, MOSI, MISO, CS, servo roll, servo pitch).

## Files

TODO: add the `.ino` sketch here.
