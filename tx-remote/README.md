# Handheld remote (TX)

[← Back to overview](../README.md)

**In one sentence:** a one‑hand LoRa remote with only two buttons, START and E‑STOP, and a touch screen that lists every robot on the site with its signal, its running state, its cycle count and any alarm.

<img src="images/dashboard-overview.png" alt="Remote dashboard: robots" width="720">

*The remote's own WiFi dashboard (sample data): the result of the last START, a STUCK alarm, and every robot's signal, state, running gear, cycles, battery and current.*

| | |
|---|---|
| Status | Firmware `txp-1.0.0` running on both screen versions. Link tests with real robots next |
| Versions | 2.8" (240 × 320) and 3.5" (320 × 480) capacitive touch screens. One firmware: only the screen driver, layout sizes and logo differ |
| Built with | ESP32 (Arduino core 3.x + ESP‑IDF APIs) · FreeRTOS · RadioLib · Adafruit GFX · LittleFS · NVS · ESP‑IDF web server |
| Size | ~6,600 lines of C/C++ with comments. 60 % of the app partition |
| Powered | Single‑cell Li‑ion, charged over USB‑C |

## The hardware

| Block | Part |
|---|---|
| Processor | ESP32‑DevKitC‑32E |
| Battery | 18650 cell or Li‑Po pack, 4.2 V full, reverse‑polarity protected |
| Charger | TI BQ25185 linear charger with power path. Its status pins tell the firmware "charging", "done" or "fault" |
| Fuel gauge | Analog Devices MAX17048, always powered from the battery, so the percentage keeps tracking while the remote is off |
| Supplies | Two TI TPS63020 buck‑boost converters: 3.3 V and 5 V |
| Power switch | Slide switch that cuts the load. The battery still charges with it off |
| Screen | Waveshare 2.8" (ST7789T3) or 3.5" (ST7796S) SPI panel, 40 MHz over a long flat cable, PWM backlight |
| Touch | Capacitive, on the screen module: CST328, CST3530 or FT6336U, found automatically at start‑up |
| Radio | Ai‑Thinker Ra‑02 LoRa module (SX1278, 433 MHz) with an external antenna |
| Buttons | START and E‑STOP, 12 × 12 mm tactile switches with hardware debounce |

<table>
<tr>
<td align="center"><img src="../hardware/tx-pcb/final/remote-front-2.8in.webp" alt="Remote with the 2.8 inch screen" width="180"><br>2.8" screen</td>
<td align="center"><img src="../hardware/tx-pcb/final/remote-front-3.5in.png" alt="Remote with the 3.5 inch screen" width="180"><br>3.5" screen</td>
<td align="center"><img src="../hardware/tx-pcb/final/remote-back.webp" alt="Remote, back" width="180"><br>Back: DevKit, LoRa, 18650</td>
</tr>
</table>

*The 2‑button remote board (3D renders). The earlier remote designs: [hardware/tx-pcb](../hardware/tx-pcb/).*

## START and E‑STOP

- **Both buttons always go to all robots.** No robot has to be selected first.
- **E‑STOP has priority over everything.** The button interrupt wakes the LoRa task on core 0 at once. The screen runs on core 1, so drawing can never delay a stop.
- **Every robot is confirmed.** The command is broadcast 3 times, then each robot is asked by its own address until it confirms. The result appears on the screen and the dashboard: confirmed, refused (with the reason) or NOT confirmed. Details: [LoRa link](../lora-link.md).

## The screens

**For site staff (normal mode)**

- **Main list:** a status bar with the logo, a flashing STUCK tag when needed and the battery icon with a charging bolt. Below it: All Robots, then one row per robot with its name, signal bars, a turning wheel while it runs and its cycle count. A stuck robot's row flashes red, and a robot that did not confirm an E‑STOP gets a red outline. The footer shows only the time and a settings gear.
- In normal mode the list **only scrolls**. Nothing can be opened or changed by accident.
- **Settings** (the gear): screen brightness. The same gear inside Settings opens the code pad.

**For engineers (debug mode, 6‑digit code)**

| Screen | What it does |
|---|---|
| Robot | One robot in detail: battery, current, state, cycles, signal both ways, switches. Manual control: run to an end, hold to jog, speed slider. Robot WiFi on/off and WiFi details |
| All Robots | Summary, send WiFi details to every robot, all robots' WiFi on/off |
| Remote stats | The remote itself: time, battery, charge rate and current estimate, LoRa counters, serial and batch, its own WiFi, touch setup, fuel‑gauge check |
| Robot alerts | Every alert from every robot (trip, going back, STUCK, battery low ...) with date and time |
| Scan for robots | Finds robots that are not in the list yet and adds them |
| WiFi form | Name and password with an on‑screen keyboard and a show‑password eye |

The code pad locks for a minute after 5 wrong codes in a row.

## Making a small screen feel smooth

- **No flicker.** A screen is drawn in full once when it opens. After that only what changed is redrawn, through a small off‑screen strip that is copied to the panel in one go.
- **One copy of the robots every 100 ms.** The screen draws from that snapshot, so it never waits on the radio task.
- **Kinetic scrolling** with flick and slow‑down. Taps act on finger lift, with exact button edges, to avoid double presses.
- **Animated running wheel** at 25 frames per second. Its angle comes from the clock, so it turns at an even speed. Only the small square around the wheel is redrawn, and it keeps turning while the list is touched or scrolled.
- **Backlight PWM at 20 kHz**, because the 3.5" panel flickered at 5 kHz. WiFi transmit power is lowered to reduce supply dips while WiFi starts.

## Power and time

- **Battery:** percentage from the fuel gauge, charging state from the charger pins. A red icon and a warning below 15 %. Below 3 % (not charging) a message, then the remote sleeps.
- **Sleep:** the backlight dims after 60 s without use and the remote sleeps after 120 s. START, E‑STOP or a touch wakes it. It does not sleep while WiFi is on.
- **Time without a clock chip:** at power‑on the remote joins the remembered WiFi just long enough to get internet time, then turns WiFi off again. Robots take their time from the remote.

## Dashboard

The remote serves its own page when its WiFi is on. Every button except E‑STOP needs the debug code.

| | |
|---|---|
| <img src="images/dashboard-robot-panel.png" alt="One robot opened" width="420"> | <img src="images/dashboard-all-robots-remote.png" alt="All robots and the remote" width="420"> |
| Tap a robot: its state, switches, signal both ways and WiFi address, manual drive and speed, its WiFi on/off and a link to its own dashboard | Site WiFi for every robot, all robots' WiFi on/off, robot scan. Below: the remote's battery, charger, discharge rate, clock, WiFi, LoRa counters, firmware, identity and firmware upload |
| <img src="images/dashboard-alerts.png" alt="Robot alerts" width="420"> | |
| The robot alert log kept by the remote, with CSV download | |

## Code structure

```mermaid
flowchart TB
    subgraph C1["Core 1: the screen"]
        UI["UI loop<br/>touch, drawing, battery, sleep"]
    end
    subgraph C0["Core 0: radio and network"]
        LK["LoRa task (high priority)<br/>buttons, START / E-STOP rounds, polling, scan"]
        NT["Net task<br/>WiFi, dashboard, flash writes, internet time"]
    end
    BTN["START / E-STOP<br/>interrupt"] --> LK
    UI -- "requests" --> LK
    LK -- "robot table" --> UI
    LK -- "robot table" --> NT
```

| Module | Job |
|---|---|
| `main` | Every editable value and the start‑up order |
| `tx` | The one shared header |
| `ui` | All screens, touch gestures, the list, debug screens, keyboard, code pad |
| `display` | Panel driver, sizes and fonts for this screen, icons, logo drawing. Together with the logo data and a few values in `main`, **the only code that differs between the 2.8" and 3.5" builds** |
| `touch` | Touch chip detection (CST328 / CST3530 / FT6336U), I2C bus, touch setup |
| `battery` | MAX17048 fuel gauge, charger status pins, backup voltage divider |
| `radio` | SX1278 driver (RadioLib) |
| `link` | The LoRa conversation: polling, START / E‑STOP with confirmation, manual drive, WiFi details, scan |
| `robots` | The robot list and everything known about each robot: online, signal bars, running, stuck, alerts |
| `buttons` | START and E‑STOP |
| `storage` | Flash: identity, robot list, cycle counts, WiFi, alert log |
| `clock` | Internet time, or the phone's time from the dashboard |
| `wifi_net` | WiFi on demand and the net task |
| `web` + page | Dashboard server, JSON status, commands, alert log, upload |
| `ota` | Firmware update with rollback |
| `power` | Idle timer, dimming, sleep |
| `lora_protocol`, `lora_settings` | Packet layouts and radio settings, shared unchanged with the robot |
