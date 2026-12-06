# Hardware designs

[← Back to overview](../README.md)

Five boards, all designed by me: two generations of the controller inside each robot and three generations of the handheld remote.

No schematics, Gerber files, BOMs or design source files are published here, only 3D renders and 2D layout views. The repository's `.gitignore` blocks design and manufacturing files so they cannot be committed by accident.

| Board | Folder | Status |
|---|---|---|
| **Robot controller, production board** (Solar Cleaner Robot V1.0) | [rx-pcb/final](rx-pcb/#production-board) | Final production design |
| Robot controller, test board (Rev 1.0) | [rx-pcb/earlier](rx-pcb/#earlier-robot-test-board) | Fabricated and tested · worked first time · used for the T1 – T13 bench tests |
| **Remote, 2‑button touch board** (Solar Cleaner Robot Remote V1.0) | [tx-pcb/final](tx-pcb/#2-button-touch-remote) | Latest design · the final remote firmware is written for it |
| Remote V1, 8 buttons + OLED (TX Test Board Rev 1.0) | [tx-pcb/earlier](tx-pcb/#remote-v1-8-buttons-and-oled) | Fabricated and tested · used for the TX0 – TX3 tests |
| Remote, first design (Sep 2026) | [tx-pcb/earlier](tx-pcb/#first-remote-design) | Layout complete · not fabricated |

<table>
<tr>
<td align="center"><img src="rx-pcb/final/production-top-3d.png" alt="Robot controller production board" width="420"><br>Robot controller, production board</td>
<td align="center"><img src="tx-pcb/final/remote-front-3.5in.png" alt="2-button touch remote" width="170"><br>2‑button touch remote</td>
</tr>
</table>

## How the boards evolved

**Robot controller:** the test board carried both current‑sensor options (INA240 shunt amplifier and a WCS Hall‑effect sensor) so they could be compared on the real robot. It worked first time. The production board keeps the INA240, adds a header for a GSM module and pluggable screw terminals for every field connection, and exposes the high‑current tracks on the back so they can be tinned for extra current capacity.

**Remote:**
1. **First design:** an ESP32 module on the board with its own USB‑to‑UART bridge, an INA240 for current measurement, 3.3 V and 5 V rails, an OLED and eight buttons. Laid out, not built.
2. **V1:** simplified to a plug‑in ESP32 DevKit and a voltage divider for the battery. Built and tested with eight buttons: three for robot control and five for menu navigation.
3. **2‑button touch remote:** site staff need only START, E‑STOP and a clear robot list, so the buttons became two and the OLED became a capacitive touch LCD. A fuel gauge replaced the divider as the battery reading, and a slide switch cuts the load.
