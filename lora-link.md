# LoRa link: how the remote and the robots talk

[← Back to overview](README.md)

**In one sentence:** the remote asks, the robots answer. Every packet carries an address, a sequence number and a CRC, and START and E‑STOP are confirmed robot by robot.

## Radio

| Setting | Value |
|---|---|
| Module | Ai‑Thinker Ra‑02 (Semtech SX1278) on both boards, driven by RadioLib |
| Band | 433 MHz |
| Spreading factor / bandwidth / coding rate | SF7 · 125 kHz · 4/5. Fast enough that a question and its answer take about 100 ms |
| Transmit power | 17 dBm |
| Network | Private sync word, so other LoRa radios are ignored |
| Target range | 350 m or more across a site |

- The radio settings and the packet layouts live in **two shared header files**. They are identical, byte for byte, in the robot and the remote projects.
- Received packets are signalled by the radio's DIO0 interrupt. Nothing polls the radio in a busy loop.

## Rules

- **Addresses:** each robot's serial number is its radio address. One extra address means "all robots".
- **Only the remote talks first:** robots never transmit on their own. They answer packets sent to their address. A broadcast to all robots is never answered. That way two robots never transmit at the same time.
- **Every packet is checked:** CRC‑16/CCITT on every byte. Packets of the wrong length or type are counted and dropped.
- **Repeats are safe:** a command may arrive several times, so the robot remembers the type and sequence number of the last command for 30 s. A repeat is answered but not acted on twice. STOP is the exception: it is always acted on, because stopping twice is harmless.
- **Shared time:** START, status requests and scans carry the remote's clock. Robots set their clock from it, so their event logs have real dates without a clock chip.

## Packets

| From the remote | Purpose |
|---|---|
| STATUS_REQ | "How are you?" Also carries the time |
| START | Start the cleaning loop (also the time) |
| STOP | E‑STOP |
| MANUAL | Engineer drive: manual on/off, run to an end, jog, speed |
| WIFI_SET | Site WiFi name and password for the robot |
| WIFI_ONOFF | Turn the robot's WiFi dashboard on or off |
| DISCOVER | Scan: every robot that hears it answers in its own time slot |

| From a robot | Purpose |
|---|---|
| STATUS | Mode and phase, direction of motion, switch and end‑stop states, battery voltage, motor current, PWM duty, manual speed, lifetime cycles, trips, alert counter and code, how well it heard the remote (RSSI and SNR), WiFi address, batch and firmware version |

## START and E‑STOP rounds

```mermaid
sequenceDiagram
    participant B as Button
    participant T as Remote
    participant R as Each robot
    B->>T: E-STOP pressed (interrupt)
    T->>R: STOP to all robots (3 times, no answers)
    loop every robot that has answered since power-on
        T->>R: STOP to this robot's address
        R-->>T: STATUS (stopped? not moving?)
        Note over T: confirmed, or ask again (up to 5 tries)
    end
    Note over T: robots that never confirm are shown in red
```

- **START** works the same way, with up to 3 tries per robot.
- Each robot ends in one of three states: **confirmed**, **refused** (it answered but did not start, for example its MANUAL switch is on or its battery is low) or **NOT confirmed** (no answer).
- The remote waits up to 300 ms for each answer.

## Keeping the list fresh

| Robot | Asked every |
|---|---|
| Online | 3 s |
| Open on the remote's detail screen | 1 s |
| Not answering | 10 s |

- A robot is shown **offline** after 12 s without an answer.
- **Alerts:** each robot counts its alerts (trip, going back, stuck, battery low ...). When the counter in a status answer changes, the remote logs the new alert with the date, battery voltage, current and cycle count. The counter starts at a random value at every power‑on. Robots are switched off every day, so starting from zero could look like an old alert and be missed.
- **Signal bars:** the remote takes the weaker of two numbers: how well it heard the robot, and how well the robot heard the remote. A link is only as good as its worse direction. Four bars start at −85 dBm, then −95 and −105. One bar means the robot still answers. The thresholds will be tuned from field tests.

## Finding new robots

- **Scan for robots** (debug mode) sends DISCOVER to everyone.
- Each robot answers in its own slot (serial number mod 16, 150 ms per slot, plus a little random delay). Even a full site answers in under 3 s without collisions.
- While a robot waits for its slot, it keeps listening. An E‑STOP sent during a scan is acted on at once and cancels the scan answer.
- New robots are added to the list and the list is saved in the remote's flash.
