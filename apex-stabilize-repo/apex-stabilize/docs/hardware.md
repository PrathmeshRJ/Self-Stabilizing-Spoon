# Hardware

## Version history

| Version | MCU | IMU | Actuators | Why it changed |
|---|---|---|---|---|
| V1 | Arduino Nano | MPU-6050 | SG90 servos | Starting point. Bulky, limited to two non-real-time motions. |
| V2 | Arduino Nano | ICM-42688-P | EMAX ES08MD II (digital) | Better IMU and digital servos to enable real-time stabilization. |
| Production target | STM32G431KBU6 | ICM-42688-P | EMAX ES08D II (digital) | Custom PCB, smaller, faster MCU, HRTIM/FOC for a later brushless upgrade. |

The design went through several redesigns and component changes before settling, and no design was finalized before PCB planning started.

## Component list (finalized decisions)

| Function | Part | Notes |
|---|---|---|
| MCU (prototype) | Arduino Nano | V2 prototype |
| MCU (production) | STM32G431KBU6 | Built-in HRTIM/FOC support enables the planned Rev 2 brushless upgrade |
| IMU | ICM-42688-P | SPI interface; logic-level shifter for 3.3 V <-> 5 V on the Arduino build |
| Servos | EMAX ES08MD II (V2), ES08D II (production) | Digital servos |
| Boost converter | TPS61023 | 5 V rail for servos |
| LDO | TLV75533 | 3.3 V rail |
| Charger / protection | TP4056 | Li-ion charge and protection |
| Battery | 1S LiPo | USB-C charging |

## Sourcing

Component availability in India is a recurring constraint. Many recommended brushless gimbal motors are not available locally. Working strategy: **AliExpress for prototyping, Alibaba for production**.

## PCB

- Tool: KiCad (schematic + layout)
- V1: 2-layer board
- Production target: ENIG surface finish
- Layout was done by a separate PCB designer; V1 was reviewed against the issues in [pcb-review-v1.md](pcb-review-v1.md)

## Planned: Rev 2

Brushless (BLDC) motors with field-oriented control, using the STM32G431's HRTIM. Motor selection is blocked mainly by availability in India.
