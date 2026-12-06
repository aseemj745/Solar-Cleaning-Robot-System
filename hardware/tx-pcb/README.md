# Remote PCB (TX)

[← Back to hardware](../README.md) · [Remote firmware](../../tx-remote/)

Three generations of the handheld remote: a first design that was laid out but not built, the 8‑button V1 that was built and tested, and the 2‑button touch remote the final firmware runs on.

## 2-button touch remote

**Board:** Solar Cleaner Robot Remote V1.0 · **When:** November 2026 · **Status:** latest design, the final remote firmware is written for it

<table>
<tr>
<td align="center"><img src="final/remote-front-2.8in.webp" alt="Front with the 2.8 inch screen" width="200"><br>Front, 2.8" screen</td>
<td align="center"><img src="final/remote-front-3.5in.png" alt="Front with the 3.5 inch screen" width="200"><br>Front, 3.5" screen</td>
<td align="center"><img src="final/remote-front-no-screen.webp" alt="Front without the screen" width="200"><br>Front, screen removed</td>
<td align="center"><img src="final/remote-back.webp" alt="Back" width="200"><br>Back</td>
</tr>
</table>

- **Shape:** a long, narrow board for one hand. The screen sits at the top, START and E‑STOP (12 × 12 mm switches with large caps) below it where the thumb rests.
- **Two buttons:** START and EMR_STOP, with RC debounce, on pins that can wake the processor from sleep.
- **Screen:** capacitive touch LCD, 2.8" or 3.5", on the same board. Hirose FH12 FPC connector with a JST GH connector wired in parallel as a backup.
- **Battery and charging:** 18650 holder on the back or a Li‑Po on a screw terminal (one fitted at a time), behind a P‑MOSFET reverse‑polarity stage. TI BQ25185 charger with USB power‑path management, charged over USB‑C. A small F_Mode button puts the charger into ship mode for storage. A charge LED is driven straight from the charger.
- **Load cutoff switch:** a slide switch between the charger's system output and the converters. Off means the electronics have no power, but the battery still charges.
- **Rails:** two TI TPS63020 buck‑boost converters for 3.3 V and 5 V, steady over the whole battery range.
- **Battery stats:** Analog Devices MAX17048 fuel gauge on the battery side, always powered, so the percentage keeps tracking while the remote is off.
- **Back side:** ESP32 DevKit, LoRa module headers with antenna output, the screen connectors and the battery holder, so the front stays clean.

Photos of the real hardware with the screens running will be added.

## Remote V1: 8 buttons and OLED

**Board:** Solar Panel Cleaner Robot TX Test Board Rev 1.0 · **When:** September 2026 · **Status:** fabricated and tested, worked as designed

<img src="earlier/v1-oled-remote-top-3d.png" alt="Remote V1, 3D top view" width="100%">

| | |
|---|---|
| <img src="earlier/v1-oled-remote-top.png" alt="Remote V1, top layout" width="420"> | <img src="earlier/v1-oled-remote-bottom.png" alt="Remote V1, bottom layout" width="420"> |
| Top side layout | Bottom side |

- **Eight buttons:** three for robot control (ROBOT_LEFT, OVERRIDE, ROBOT_RIGHT) and five for screen navigation (UP, DOWN, LEFT, RIGHT, OK/SELECT), read through a 74HC165 shift register.
- **Screen:** header for an SPI OLED module.
- **Battery:** 18650 holder or Li‑Po connector, BQ25185 charger with USB‑C and jumpers for the charge and input current. Battery voltage through a divider for the low‑battery warning.
- **Rails:** two TPS63020 converters for 3.3 V and 5 V, each with enable jumpers, power‑good and test points for bring‑up.
- ESP32 DevKit and LoRa module headers on the top side.
- Used for the remote's first test programs (TX0 – TX3): see [testing](../../testing.md).

## First remote design

**Board:** Cleaner Robot TX Test Board Rev 1.0 · **When:** 7 September 2026 · **Status:** layout complete, not fabricated

<img src="earlier/first-design-top-3d.png" alt="First remote design, 3D top view" width="100%">

| | |
|---|---|
| <img src="earlier/first-design-top.png" alt="First design, top layout" width="420"> | <img src="earlier/first-design-bottom.png" alt="First design, bottom layout" width="420"> |
| Top side layout | Bottom side |

- **ESP32 module on the board** with EN and BOOT buttons, and a CP2101 USB‑to‑UART bridge on the USB‑C port for programming.
- **INA240** for current measurement, plus battery voltage measurement.
- **Battery:** connections for both a 1S Li‑Po and a 1S Li‑ion (18650) cell.
- **Rails:** 3.3 V and 5 V from TPS63020 converters.
- Eight buttons, OLED module header, LoRa module headers and a free GPIO header.
- V1 kept the 3.3 V and 5 V rails and simplified the rest: a plug‑in DevKit instead of the module and USB bridge, and a divider instead of the INA240.
