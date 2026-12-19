# Known issues and roadmap

## Known issues

### Servo grinding noise
Servos make a gear/grinding noise while barely moving.
- Suspect 1: power rail sag under load. **Not yet verified.** First step is to measure the servo rail with a multimeter while the servos are moving.
- Suspect 2: servos commanded faster than they can physically follow. Addressed in V2 firmware with the 12 Hz output filter and deadband.

### Gimbal frame pivot (mechanical)
The CAD is mostly final, but the gimbal frame pivots freely on a long rod joining it to the rear handle section. No motor drives that axis, so that section of the spoon would simply hang. Fix pending.

### PCB V1
See [pcb-review-v1.md](pcb-review-v1.md).

### Library issue (fixed)
`finani/ICM42688` failed to compile on AVR because `cstdint` is not available. Diagnosed and fixed; `DFRobot_ICM42688` is the fallback if more header issues show up.

## Roadmap

- [x] V1 prototype
- [x] V2 firmware rewrite
- [x] Offline filter tuning (4.0 Hz cutoff)
- [x] V1 PCB review
- [ ] Verify servo rail under load and resolve grinding noise
- [ ] Revised PCB with review fixes
- [ ] Fix gimbal frame pivot / drive the missing axis
- [ ] Production firmware on STM32G431 (Madgwick AHRS at 1 kHz, interrupt-driven)
- [ ] Rev 2: BLDC motors with FOC (needs a motor that can actually be sourced)
- [ ] Add photos, wiring diagram and test results to `docs/images/`
