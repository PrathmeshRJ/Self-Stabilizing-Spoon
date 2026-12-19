# ApexStabilize

A self-stabilizing assistive spoon for people with hand tremors.

ApexStabilize uses an IMU and a 2-axis servo gimbal to keep the bowl of a spoon level in real time. It targets the **4-12 Hz tremor band** and deliberately leaves slow, intentional hand movement alone.

> **Status:** active prototype (V2 hardware and firmware). PCB V1 has been reviewed and a revised board is in progress.
> **Not a medical device.** Not clinically validated. Do not use it as one.

---

## Project at a glance

| | |
|---|---|
| Goal | Reduce spoon shake for users with hand tremor |
| Method | Active 2-axis (roll + pitch) gimbal stabilization |
| Target tremor range | 4-12 Hz |
| Current prototype | Arduino Nano + ICM-42688-P (SPI) + EMAX ES08MD II servos |
| Production target | STM32G431KBU6 + ICM-42688-P + EMAX ES08D II |
| Power | 1S LiPo, USB-C charging (TP4056), 5 V boost (TPS61023), 3.3 V LDO (TLV75533) |
| PCB tooling | KiCad, 2-layer for V1 |
| Next big step | Brushless motors with FOC (Rev 2) |

---

## How it works

Simply holding the spoon level would fight the user every time they move their hand on purpose. So the firmware separates the two:

1. The IMU measures the spoon's orientation (roll and pitch, computed with `atan2()`).
2. A low-pass filter (**4.0 Hz cutoff**) extracts the slow, deliberate motion - the "baseline".
3. Whatever is left (angle minus baseline) is treated as tremor.
4. The servos drive against only that residual, so the spoon follows the user's intended movement and cancels the shake.
5. A second low-pass filter (**12 Hz**) and a small deadband smooth the servo output so the servos are never asked to move faster than they physically can.

More detail: [docs/firmware-design.md](docs/firmware-design.md)

---

## Hardware evolution

| Version | MCU | IMU | Actuators | Notes |
|---|---|---|---|---|
| V1 | Arduino Nano | MPU-6050 | SG90 servos | Bulky; only two non-real-time motions |
| V2 (current) | Arduino Nano | ICM-42688-P | EMAX ES08MD II | Real-time stabilization target; firmware rewritten |
| Production target | STM32G431KBU6 | ICM-42688-P | EMAX ES08D II | Custom PCB; HRTIM/FOC support leaves room for a BLDC upgrade |

Full parts list, reasons for each change and sourcing notes: [docs/hardware.md](docs/hardware.md)

---

## Current status

- [x] V1 prototype built (Arduino + MPU-6050 + SG90)
- [x] V2 firmware rewrite (atan2 angles, fixed-rate loop, microsecond servo control, tremor/intent separation)
- [x] Filter tuned offline against a public Parkinson's IMU dataset (stress test only, see [analysis/](analysis/))
- [x] V1 PCB engineering review completed ([docs/pcb-review-v1.md](docs/pcb-review-v1.md))
- [ ] Servo grinding noise resolved
- [ ] PCB fixes implemented by the PCB designer / revised board
- [ ] Mechanical flaw in the gimbal frame fixed
- [ ] Production firmware on STM32G431
- [ ] Rev 2: brushless motors with FOC

## Known issues

- **Servo grinding noise** at low motion. Suspected causes: power rail sag under load (not yet verified with a multimeter) and servos being commanded faster than they can follow (addressed in firmware).
- **Mechanical:** the gimbal frame pivots freely on a long rod joining it to the rear handle section, so no motor drives that axis. Fix pending.
- **PCB V1:** several critical and serious layout issues found in review. See the review doc.

Full list and roadmap: [docs/known-issues-and-roadmap.md](docs/known-issues-and-roadmap.md)

---

## Repository structure

```
apex-stabilize/
├── README.md
├── docs/
│   ├── hardware.md                 # parts list, version history, sourcing
│   ├── firmware-design.md          # tremor-separation algorithm and parameters
│   ├── pcb-review-v1.md            # engineering review of the V1 board
│   ├── known-issues-and-roadmap.md
│   ├── lessons-learned.md
│   └── images/                     # photos, diagrams, renders
├── firmware/
│   ├── v1_arduino_mpu6050/         # first prototype
│   ├── v2_arduino_icm42688/        # current prototype firmware
│   └── production_stm32/           # planned STM32G431 firmware
├── hardware/
│   ├── pcb/                        # KiCad project
│   └── cad/                        # mechanical CAD
└── analysis/                       # offline tremor filter validation (Python)
```

---

## Getting started (V2 prototype)

1. Install the Arduino IDE.
2. Install the `finani/ICM42688` library (`DFRobot_ICM42688` is a tested-by-name fallback if you hit AVR toolchain header errors).
3. Wire the ICM-42688-P over **SPI** through a 3.3 V <-> 5 V logic-level shifter. Pin mapping: see [firmware/v2_arduino_icm42688/README.md](firmware/v2_arduino_icm42688/README.md).
4. Power the servos from a rail that holds up under load (see Known issues).
5. Open the sketch, upload, and start with the conservative servo pulse range before widening it.

---

## Team

- **Prathmesh Bansod** - project lead; system requirements, component selection, firmware, PCB design review
- **Prathamesh Mulje**
- **Tanish Nagar**
- **Raviraj Bhosale**
- **Rohan Shinde** - mentor

PCB layout and CAD were done by external designers.

## Disclaimer

ApexStabilize is a research and learning prototype. It has not been clinically validated or certified for medical use. The offline dataset analysis was done to stress-test the filter, not to prove clinical effectiveness.

## License

TODO - add a `LICENSE` file (firmware and hardware can be licensed separately).
