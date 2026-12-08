<p align="center"><img src="images/becsa-logo.png" alt="BECSA" width="220"></p>

# Solar Panel Cleaning Robot: Controller, Remote & Firmware

**Aseem Jain · Hardware & Firmware Engineer · BECSA Energy**

I design the electronics and firmware for BECSA's solar panel cleaning robots: the controller board that sits inside every robot, the handheld LoRa remote that runs a whole site with two buttons, and the firmware and phone dashboards on both. This repository explains what the system does and how it is built.

> **Documentation only.** This repository contains no source code, schematics, Gerber files, BOMs, passwords or site data. The dashboard screenshots were made from the real dashboard pages filled with sample data (serial numbers, IP addresses and WiFi names are made up).

## In plain words

Dust on solar panels cuts their output, and on a large site nobody can wash every row by hand every day. So each row of panels gets its own robot. It rides along the row between two end stops, called **HOME** and **END**, and brushes the panels as it goes. The robot comes in two lengths, **4 m** and **2 m**, for wider and narrower rows.

In the morning the site staff switch the robots on and press **START** on the remote. Every robot blinks its warning light, drives HOME → END → HOME (one cleaning cycle), and stops. If something is wrong, **E‑STOP** stops all of them at once. The remote's screen lists every robot: is it online, how strong is its signal, is it running, how many cycles has it done, and is it stuck.

New to the system? Start with **[How a cleaning day works →](how-it-works.md)**

## The robots

<img src="images/robots/robot-4m-install.webp" alt="Two technicians placing a 4 m robot on a rooftop row of solar panels" width="100%">

*Two technicians placing a 4 m robot on its row.*

Both lengths carry the same controller board, firmware, 90 W motor and 24 V battery. Only the frame is shorter on the 2 m robot. The remote, the dashboards and everything in this repository work the same for both.

| 4 m robot | 2 m robot |
|---|---|
| <img src="images/robots/robot-4m-on-roof.webp" alt="4 m robot parked on its row of solar panels" width="400"><br><img src="images/robots/robot-4m-render.webp" alt="Render of the 4 m robot with the brush under the frame" width="400"> | <img src="images/robots/robot-2m-on-roof.webp" alt="2 m robot on its row of solar panels" width="400"> |
| On its row (top), and a render showing the brush under the frame (bottom) | The same controller, motor and battery on a shorter frame |

## The system

| Part | What it does | Status |
|---|---|---|
| [Robot controller (RX)](rx-robot-controller/) | ESP32 board inside each robot, 4 m or 2 m. Drives the 90 W motor, treats HOME and END as hard stops, gets past obstacles or calls for help, counts cycles, talks to the remote over LoRa, has its own WiFi dashboard and firmware updates over the air | Production board designed · firmware `rxp-1.0.0` in bench testing |
| [Handheld remote (TX)](tx-remote/) | START and E‑STOP buttons plus a touch screen with every robot on the site. Two versions: 2.8" and 3.5" screen | Firmware `txp-1.0.0` running on both screens · link tests with robots next |
| [LoRa link](lora-link.md) | The radio protocol between the remote and up to 32 robots: commands, confirmations, status, robot scan | Designed · identical on both sides |
| [Bench testing](testing.md) | 13 test programs on the robot test board, 4 on Remote V1, plus display and touch tests | Done for the test boards · production tests running |
| [Hardware](hardware/) | Five PCB designs: the robot test board and production board, and three generations of the remote | 3D renders and layout views of every board |

## How it fits together

```mermaid
flowchart LR
    TX["Handheld remote<br/>START · E-STOP<br/>touch screen list"]
    R1["Robot 1<br/>controller board"]
    R2["Robot 2<br/>controller board"]
    RN["Robot N<br/>up to 32"]
    PH["Engineer's phone<br/>or laptop"]
    TX -- "LoRa 433 MHz<br/>commands + status" --- R1
    TX --- R2
    TX --- RN
    PH -. "WiFi dashboard<br/>(only when switched on)" .- TX
    PH -. "WiFi dashboard<br/>firmware update" .- R1
```

- **One remote, many robots.** The remote asks each robot for its status in turn. Robots only ever answer, so their radios never talk over each other.
- **WiFi stays off in normal use.** An engineer turns it on from the remote when needed: to open a robot's dashboard, send it the site WiFi, read its log or update its firmware.

## What makes it work

- **E‑STOP never waits.** The E‑STOP button wakes the radio task through an interrupt. That task runs on its own processor core, so a busy screen can never delay it. The stop is sent to every robot three times, then each robot is asked until it confirms. Any robot that does not confirm is shown in red.
- **The end stops always win.** HOME and END are checked by an interrupt and again every millisecond, in every mode. The robot never drives toward an end stop that is pressed, not even briefly, because that can bend the frame.
- **It deals with obstacles by itself.** A current spike stops the motor and it tries again. After 3 trips it goes back the way it came. If it trips 3 more times on the way back, it stops where it is, turns on its warning light and raises a STUCK alarm on the remote.
- **Built for a robot that is switched off every evening.** Serial number, batch, settings, the lifetime cycle count and a 1,000‑row event log live in flash. The robot gets the date and time from the remote, so its log has real dates.
- **Updates without opening the robot.** Once a robot is bolted in place there is no USB access. New firmware goes over WiFi into a second slot. It must pass a self‑test before it is kept, otherwise the robot rolls back to the old firmware.
- **Cool and quiet in a rooftop box.** The processor runs at 80 MHz, WiFi is on only when asked for, and the robot sleeps after its cycle.

## By the numbers

| | |
|---|---|
| 4 m · 2 m | two robot lengths, same controller, motor and battery |
| 90 W · 24 V | brushed DC gearmotor, 24 V LiFePO4 battery |
| 0.6–0.7 A / ~3.5 A | measured motor current on the 4 m robot, running free / on constant load. The 2 m robot has less load |
| 15 h | endurance run on the test board with the 4 m robot: 5 h each direction, then 5 h of 20 s reversals, with no heating |
| 32 | robots one remote can list. New robots are found with a 16‑slot radio scan |
| 3 + 5 | E‑STOP: 3 broadcasts, then up to 5 confirmation tries per robot |
| 1,000 rows | event log kept in each robot's flash, with CSV download |
| 13 + 9 | bench test programs: 13 for the robot board, 9 for the remote (board bring-up, displays and touch) |
| ~4,400 / ~6,600 | lines of firmware (with comments) on the robot / on the remote |

## Gallery

| | |
|---|---|
| <img src="tx-remote/images/dashboard-overview.png" alt="Remote dashboard: robots" width="420"> | <img src="tx-remote/images/dashboard-robot-panel.png" alt="Remote dashboard: one robot" width="420"> |
| Remote dashboard: START result, a STUCK alarm and every robot's state | Remote dashboard: one robot opened for engineer controls |
| <img src="rx-robot-controller/images/dashboard-status.png" alt="Robot dashboard: running" width="320"> | <img src="rx-robot-controller/images/dashboard-stuck.png" alt="Robot dashboard: stuck" width="320"> |
| Robot dashboard on a phone: cleaning loop running | The same robot after it gave up on an obstacle |
| <img src="hardware/rx-pcb/final/production-top-3d.png" alt="Robot controller production board" width="420"> | <img src="hardware/rx-pcb/earlier/test-board-top-3d.png" alt="Robot controller test board" width="420"> |
| Robot controller production board: INA240 current sensing, GSM header, pluggable terminals | Robot controller test board: both current sensors on one board, worked first time |
| <img src="hardware/tx-pcb/final/remote-front-3.5in.png" alt="2-button touch remote" width="200"> &nbsp; <img src="hardware/tx-pcb/final/remote-back.webp" alt="2-button touch remote, back" width="200"> | <img src="hardware/tx-pcb/earlier/v1-oled-remote-top-3d.png" alt="Remote V1 with 8 buttons" width="420"> |
| 2‑button touch remote, front and back | Remote V1: 8 buttons and an OLED, built and tested |

Photos of the robots are under [The robots](#the-robots). Photos of the remote's screens running will be added.

## Timeline

| When | Milestone |
|---|---|
| Sep 2026 | Robot test board designed, built and working first time. First remote design laid out (7 Sep), then the simpler Remote V1 (8 buttons, OLED) built and tested. Pin maps, safety rules and protocol requirements written down |
| Sep – Oct 2026 | Bench test campaign on the robot: motor driver, soft start, two current sensors compared, LoRa, relay light, GSM, load and endurance runs, unattended runs, battery and cycle logging |
| Oct 2026 | First remote board brought up: OLED, buttons, battery gauge, LoRa control of a robot |
| Nov 2026 | Robot production board: INA240 finalized, GSM header, pluggable terminals. Remote redesigned around two buttons, a touch screen and a fuel gauge. Robot production firmware `rxp-1.0.0` |
| Dec 2026 | Remote firmware `txp-1.0.0` for the 2.8" and 3.5" screens. Robot and remote link matched packet for packet |

## Skills shown here

| Area | Tools and techniques |
|---|---|
| Embedded firmware | ESP32 with the Arduino core 3.x and ESP‑IDF APIs · FreeRTOS tasks pinned to cores · interrupts · LEDC PWM · ADC with factory calibration · NVS and LittleFS · light and deep sleep · watchdog · reset‑reason reporting |
| Motor control & safety | H‑bridge from two Infineon IFX007T half‑bridges · soft start · current‑based trip detection with an INA240 · end‑stop interrupts · release‑to‑arm switches · fault state machine |
| Wireless | LoRa (SX1278) with RadioLib · own packet protocol with CRC‑16, sequence numbers, broadcast plus confirmation rounds and time‑slot discovery · WiFi station and hotspot · mDNS · UDP discovery · internet time |
| Field updates | OTA with two app slots, a self‑test and automatic rollback |
| User interface | Touch UI on ST7789 and ST7796 panels · off‑screen strip drawing so nothing flickers · kinetic scrolling · capacitive touch drivers (CST328, CST3530, FT6336U) with calibration |
| Power | Li‑ion charger status (BQ25185) · fuel gauge (MAX17048) · backlight PWM · idle dimming and sleep |
| Web | Single‑page phone dashboards served from flash by the ESP‑IDF web server · JSON status API · CSV export |
| Hardware | Five PCB designs: a 24 V, 90 W motor controller with three buck converters and an H‑bridge, and a handheld Li‑ion remote with power‑path charging, a fuel gauge and a touch LCD |
| Testing | Bench test programs with built‑in WiFi test pages · endurance and unattended runs · data logging to flash |

## Repository map

```
README.md                 ← you are here
how-it-works.md           ← a cleaning day, START and E-STOP, in plain words
lora-link.md              ← how the remote and the robots talk
testing.md                ← bench test campaign and measured results
rx-robot-controller/      ← the board in each robot: behaviour, safety, dashboard, code structure
tx-remote/                ← the handheld remote: screens, START / E-STOP, dashboard, code structure
hardware/
  rx-pcb/                 ← robot controller PCB (final and earlier designs)
  tx-pcb/                 ← remote PCB (final and earlier designs)
images/                   ← logo and shared pictures
  robots/                 ← photos of the 4 m and 2 m robots
```
