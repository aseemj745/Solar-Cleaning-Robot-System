# Robot controller (RX)

[← Back to overview](../README.md)

**In one sentence:** an ESP32 board inside every robot drives the 90 W motor between the HOME and END end stops, gets past obstacles or calls for help, counts cleaning cycles, answers the remote over LoRa, and serves its own phone dashboard with firmware updates over WiFi.

<img src="images/dashboard-status.png" alt="Robot dashboard: cleaning loop running" width="360"> <img src="images/dashboard-stuck.png" alt="Robot dashboard: stuck after an obstacle" width="360">

*The robot's own dashboard on a phone (sample data). Left: the cleaning loop is running. Right: the robot gave up after obstacles on its way back.*

| | |
|---|---|
| Status | Production board designed. Firmware `rxp-1.0.0` complete and in bench testing |
| Built with | ESP32 (Arduino core 3.x + ESP‑IDF APIs) · FreeRTOS · RadioLib · LittleFS · NVS · ESP‑IDF web server |
| Size | ~4,400 lines of C with comments (one file per job). 81 % of one OTA app slot |
| Powered | 24 V LiFePO4 battery, switched on for a cleaning cycle and off afterwards |
| Robots | Both lengths, 4 m and 2 m: the same board, firmware, motor and battery |

## The hardware

| Block | Part |
|---|---|
| Processor | ESP32‑DevKitC‑32UE (external antenna) on headers. A jumper on its 3.3 V feed allows USB flashing on the bench |
| Battery | 24 V LiFePO4, 8 cells, 29.2 V full |
| Power | Reverse‑polarity protection, TVS clamp, three TI LMR51430 buck converters: 12 V, 5 V and 3.3 V |
| Motor driver | Two Infineon IFX007T half‑bridges as an H‑bridge, with bulk capacitors and TVS diodes on supply and motor |
| Motor | 90 W, 24 V brushed DC gearmotor (5.4 A rated) |
| Motor current | TI INA240A2 on a 1 mΩ shunt in the motor branch |
| Battery voltage | Resistor divider to the ADC, calibrated per board from the dashboard |
| Radio | Ai‑Thinker Ra‑02 LoRa module (SX1278, 433 MHz) |
| Warning light | 12 V relay through an optocoupler |
| Inputs | HOME and END (limit switch or 12 V / 5 V proximity sensor). MANUAL, FWD and REV illuminated latching switches. Every input is diode‑protected |
| Optional | 4G modem header (not used in the first firmware version) |

<img src="../hardware/rx-pcb/final/production-top-3d.png" alt="Robot controller production board" width="100%">

*The production board (3D render). Layout views and the earlier test board: [hardware/rx-pcb](../hardware/rx-pcb/).*

## Safety design

The robot is 2 m or 4 m of moving frame on a roof, so safety rules come before every feature:

- **End stops are absolute.** HOME and END stop the motor from an interrupt in microseconds and are checked again every millisecond in every mode. From a pressed end stop the robot may only move away from it.
- **Motor off until told otherwise.** A pull‑down keeps the motor driver disabled through power‑up and reset. The first line of the firmware holds it off, and it is enabled only for a valid command.
- **E‑STOP is latched.** After an E‑STOP the robot stays stopped until the next START.
- **The person at the robot wins.** While the robot's MANUAL switch is on, the remote and the dashboard can only stop it.
- **Switches must be released before they count.** After power‑up, a fault or a mode change, a switch that is already on does nothing until it has been turned off once. A jammed switch cannot drive the robot. FWD and REV on together means stop.
- **Watched by a watchdog.** If the control task or the sensor task stops for 5 s, the ESP restarts with the motor off.
- **Slow work cannot block it.** Radio, WiFi, the dashboard and firmware updates run on the other processor core. Flash writes wait until the motor has stopped, because a flash write pauses the chip.

## Behaviour

```mermaid
stateDiagram-v2
    [*] --> Waiting: power on
    Waiting --> Blink: START
    Blink --> GoHome: not at HOME
    Blink --> ToEnd: at HOME
    GoHome --> ToEnd: HOME reached
    ToEnd --> ToHome: END reached + pause
    ToHome --> Done: HOME reached, cycle counted
    Done --> Sleep: idle 2 min
    ToEnd --> GoingBack: 3 trips
    ToHome --> GoingBack: 3 trips
    GoingBack --> Waiting: back at the start
    GoingBack --> Stuck: 3 more trips
    Stuck --> Blink: next START
```

- **Power‑up:** the robot checks for its LoRa module three times. If it is fitted, the robot waits for START. A robot without one starts by itself, but only after a real power‑on (not after a firmware update or a crash restart).
- **Cleaning loop:** 5 blinks of the light, HOME first if needed, then HOME → END → HOME as one cycle. Speed, soft start, pause at each end and cycles per START are settings.
- **Obstacles:** an over‑current trip stops the motor and it tries again after a pause. The trip count clears after 10 s of free running. 3 trips sends the robot back the way it came. 3 more on the way back makes it STUCK: stopped where it is, light steady on, alarm on the remote. A run that takes far too long is also treated as stuck.
- **Battery:** START is refused below 24 V. The battery's own BMS cuts off at 22 V. Over‑voltage is reported.
- **Manual:** robot switch (MANUAL + FWD or REV drives to that end) or remote/dashboard control (run to an end, jog, speed).
- **Sleep:** after 2 minutes idle with the motor, light and WiFi off, the ESP sleeps. The LoRa radio wakes it.

## Dashboard

Each robot serves its own page when its WiFi is on. It joins the site WiFi, or opens its own hotspot if it cannot. Driving, settings and updates need a password. E‑STOP never does.

| | |
|---|---|
| <img src="images/dashboard-inputs-robots.png" alt="Inputs, status and all robots" width="420"> | <img src="images/dashboard-event-log.png" alt="Event log" width="420"> |
| Switch and end‑stop states, alert, radio, WiFi, clock, PWM and reset reason. Below: every robot on the same site WiFi, with a link to each one's page | The event log from flash, newest first, with CSV download |
| <img src="images/dashboard-settings.png" alt="Settings" width="320"> | <img src="images/dashboard-identity-wifi-ota.png" alt="Calibration, identity, WiFi, update" width="320"> |
| 22 settings saved in flash: PWM, speeds, soft start, trip level and time, pauses, trip counts, run time limit, cycles per START, battery limits, sleep and WiFi timeouts | Battery calibration from a multimeter reading, serial and batch number, site WiFi, and firmware upload |

- **Live status** every 0.8 s: mode and phase, battery, current with run peak, cycles, PWM duty and why the robot last changed state.
- **All robots on this WiFi:** robots on the same site WiFi find each other over UDP. An engineer opens any one robot and reaches the rest from there.
- **Event log:** 1,000 rows in flash, kept through power‑off: power‑ons, STARTs, cycles, trips with current and direction, going back, stuck, manual use, updates.
- **Time:** the robot takes its date from the remote, the internet or the phone that opens the page.
- **WiFi switches itself off** after 15 minutes without use.
- **Firmware update:** upload a `.bin` while the robot is stopped. The new firmware runs a self‑test (switches readable, motor held off, radio started) before it marks itself good. Otherwise the robot rolls back.

## Code structure

```mermaid
flowchart TB
    subgraph C1["Core 1: the robot (never waits)"]
        ISR["HOME / END interrupts"]
        CT["Control task, every 1 ms<br/>behaviour, motor, switches, light"]
        ST["Sensor task<br/>~1,000 current samples/s, trip, battery"]
    end
    subgraph C0["Core 0: communication"]
        LT["LoRa task"]
        WT["Web server task"]
        NT["Net task<br/>WiFi, flash writer, OTA check, robot list"]
    end
    LT -- "command queue" --> CT
    WT -- "command queue" --> CT
    CT -- "status snapshot" --> LT
    CT -- "status snapshot" --> WT
    ST -- "readings" --> CT
```

Tasks never share variables directly. Commands go through a queue, status goes out as copied snapshots, and flash writes go through one "flash gate".

| Module | Job |
|---|---|
| `main` | Start‑up order, control task, watchdog, reset reason, sleep decision |
| `config` | Every value an engineer may change: serial, batch, PWM, trip current, timings, pins |
| `robot` | The behaviour: auto loop, trips, going back, stuck, manual modes, alerts |
| `motor` | H‑bridge, PWM, soft start, HOME / END interrupts |
| `sensors` | Motor current and battery voltage, over‑current trip |
| `inputs` | MANUAL / FWD / REV switches: debounce, release‑to‑arm |
| `light` | Warning light relay: 5 blinks, steady |
| `storage` | Flash: settings, identity, cycle count, site WiFi, the flash gate |
| `evlog` | 1,000‑row event log file |
| `clock` | Date and time from the remote, the internet or a phone |
| `lora_radio` | SX1278 driver and the module presence check |
| `lora_link` | LoRa task: checks packets, acts, answers with the status |
| `lora_protocol`, `lora_settings` | Packet layouts and radio settings, shared unchanged with the remote |
| `wifi_net` | WiFi on demand, hotspot fallback, net task |
| `web` + page | Dashboard server, JSON status, commands, log, settings, upload |
| `discovery` | "All robots on this WiFi" list |
| `ota` | Firmware update with self‑test and rollback |
| `power` | Light sleep with radio wake, deep sleep without a radio |
