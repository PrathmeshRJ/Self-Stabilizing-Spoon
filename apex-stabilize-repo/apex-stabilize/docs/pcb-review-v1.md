# PCB V1 engineering review

Review of the V1 board, written as feedback for the PCB designer. Layout itself was done by the designer; this review covers requirements and design correctness.

## Critical issues

1. **No GND stitching vias.** Ground planes/pours on the two layers are not tied together.
2. **Missing BOOT0 pulldown** on the STM32. Boot behavior would be undefined.
3. **IMU interface unverified (SPI vs I2C).** The schematic and wiring must match the interface the firmware actually uses (SPI).
4. **Undersized SW trace on the boost converter.** The switching node carries high current and needs a wider, shorter trace.

## Serious issues

- MCU and LDO decoupling capacitors placed too far from their ICs
- GND traces too thin
- Inductor placement on the boost converter

## Takeaway

Passing DRC/ERC does not mean the circuit works. Those checks only verify connectivity and physical design rules, not circuit behavior.

## Status

The designer is implementing the fixes; a revised board is expected.
