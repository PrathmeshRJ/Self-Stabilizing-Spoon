# Firmware design

## The core problem

Leveling the spoon is easy. Leveling it **without fighting the user** is the hard part. If the firmware just forces the spoon level, it fights every deliberate hand movement. The fix is to separate slow intentional motion from tremor and only correct the tremor.

## Approach

1. Read the IMU at a fixed rate.
2. Compute roll and pitch from the sensor data with `atan2()`.
3. Low-pass filter the angle at **4.0 Hz**. The output is the baseline (what the user means to do).
4. Residual = angle - baseline. This is the tremor component (target band 4-12 Hz).
5. Command the servos against the residual only.
6. Low-pass the servo command at **12 Hz**, apply a **3 us deadband**, and clamp the pulse width.

Simplified illustration (not the actual sketch):

```
every dt (fixed rate, timed with micros()):
    read IMU
    roll  = atan2(ay, az)
    pitch = atan2(-ax, sqrt(ay*ay + az*az))

    baseline = lowpass(angle, fc = 4.0 Hz)
    tremor   = angle - baseline

    cmd = lowpass(-tremor * gain, fc = 12 Hz)
    if |cmd - last_cmd| < 3 us: cmd = last_cmd      # deadband
    cmd = clamp(center + cmd, 1300, 1700)           # placeholder range

    servo.writeMicroseconds(cmd)
```

## V2 improvements over V1

- `atan2()` for correct angle computation
- `micros()`-based fixed-rate loop so `dt` is accurate
- `writeMicroseconds()` for finer servo resolution
- Servo output low-pass so servos are not commanded faster than they can follow

## Parameters

| Parameter | Value | Notes |
|---|---|---|
| Tremor/intent separation cutoff | 4.0 Hz | Raised from 2.5 Hz after offline testing |
| Servo output low-pass | 12 Hz | |
| Servo deadband | 3 us | |
| Servo pulse range | 1300-1700 us | Conservative placeholder, not final |

## Filter tuning

The original 2.5 Hz cutoff let a lot of slow, intentional motion leak into the tremor channel (roughly 12% band-power concentration in the 4-12 Hz band was measured). Raising the cutoff to 4.0 Hz meaningfully improved this. Tuning was done offline in Python against a public Parkinson's IMU tremor dataset. See [../analysis/](../analysis/).

**Important:** this was stress-testing the filter on recorded data. It is not clinical validation.

## Libraries and toolchain

- Arduino IDE
- `finani/ICM42688` (needed a fix for an AVR `cstdint` compile error)
- `DFRobot_ICM42688` as a fallback
- `STM32duino` for the production path

## Production firmware (planned)

STM32G431 with a full Madgwick AHRS at 1 kHz, interrupt-driven. Not started yet.
