# Robot controller PCB (RX)

[← Back to hardware](../README.md) · [Robot controller firmware](../../rx-robot-controller/)

## Production board

**Board:** Solar Cleaner Robot V1.0 · **When:** November 2026 · **Status:** final production design

<img src="final/production-top-3d.png" alt="Production board, 3D top view" width="100%">

| | |
|---|---|
| <img src="final/production-top.png" alt="Production board, top layout" width="420"> | <img src="final/production-bottom.png" alt="Production board, bottom layout" width="420"> |
| Top side layout | Bottom side: the high‑current tracks are left without solder mask so they can be tinned for extra current capacity if ever needed |

**What changed from the test board**

- **INA240 finalized** as the motor current sensor, after both sensor options were tested on the test board.
- **GSM module header** added, for an optional 4G modem carrier board.
- **Pluggable screw terminals** for every field connection: the robot can be re‑wired or the board swapped without unscrewing each wire from the board.
- **Exposed back tracks** on the motor and battery paths, ready for tinning.

**The board**

- **Power terminals:** solar input (PV) through a blocking diode to the battery, battery, power switch, and the motor outputs (MA / MB) on large copper areas stitched with vias on both sides.
- **Power entry:** reverse‑polarity protection with a P‑MOSFET, then a star point with a TVS clamp. Separate branches for the motor, the logic and battery sensing, so motor current never flows through the logic ground path.
- **Logic supplies:** three TI LMR51430 buck converters (12 V, 5 V, 3.3 V), each with its own LC input filter. The ESP32 DevKit runs from the board's 3.3 V through a removable jumper, so it can be flashed over USB on the bench without back‑feeding the board.
- **Motor stage:** two Infineon IFX007T half‑bridges as an H‑bridge for the 90 W, 24 V motor, with bulk capacitors and a TVS at the driver supply and a bidirectional TVS across the motor outputs. A pull‑down keeps the driver off from power‑up until the firmware enables it.
- **Current sensing:** TI INA240A2 on a 1 mΩ Kelvin‑connected shunt in the motor branch.
- **Field connectors (pluggable):** FAULT_LED (2‑pin), REV, FWD and MANUAL switches (3‑pin: switch, 12 V, GND), HOME and END sensors (4‑pin: 5 V, 12 V, GND, signal) for a limit switch or a 12 V / 5 V proximity sensor. Every input reaches the processor through a protection diode with a pull‑up.
- **Warning light:** Omron 12 V relay driven through an optocoupler and a transistor, off by default at boot.
- **Radio:** headers for the Ai‑Thinker Ra‑02 LoRa module with an antenna output. The ESP32 module uses an external antenna (U.FL).

## Earlier: robot test board

**Board:** Solar Panel Cleaner Robot Test Board Rev 1.0 · **When:** September 2026 · **Status:** fabricated and tested, worked first time

<img src="earlier/test-board-top-3d.png" alt="Test board, 3D top view" width="100%">

| | |
|---|---|
| <img src="earlier/test-board-top.png" alt="Test board, top layout" width="420"> | <img src="earlier/test-board-bottom.png" alt="Test board, bottom layout" width="420"> |
| Top side layout | Bottom side |

- **Both current sensors on one board:** a jumper selects the INA240 shunt amplifier or a WCS Hall‑effect sensor. Both were tested on the robot (bench tests T4 and T5), and the INA240 went into the production board.
- Same power entry, three buck converters, IFX007T motor stage, relay light, ESP32 DevKit and LoRa module headers as the production board.
- Fixed screw terminals for the field wiring, plus 12 V, 5 V and 3.3 V output terminals.
- The board that carried every bench test of the robot: see [testing](../../testing.md).
