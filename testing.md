# Bench testing

[← Back to overview](README.md)

Before writing the production firmware, every block of the robot board was proven on its own with a small test program. The robot board cannot be watched over USB once it sits in a robot, so every test program has its own **WiFi test page**. It starts a hotspot, also joins the workshop WiFi at a fixed address, and shows live values and buttons on a phone.

## Robot board: test programs T1 – T13

| Test | What it proved | What we learned |
|---|---|---|
| **T1** Motor driver | Both directions, PWM speed control and brake on the IFX007T H‑bridge | 2 kHz PWM drives the motor smoothly. 16 kHz stuttered at low duty, so 2 kHz became the default |
| **T2** Soft start | Ramp from a low duty to full speed | The duty where the robot really moves (not just hums) depends on the robot length (4 m or 2 m) and load, so the start duty and ramp time are settings |
| **T3** Buttons + auto cycle | Robot switches and the first HOME → END → HOME cycle | All three robot switches are latching: their position is the mode |
| **T4** INA240 current | Shunt current sensing on the motor branch | The ESP32 ADC reads nothing below about 75 mV, so small currents are invisible with this sensor wiring. The motor PWM makes the current a pulse train, so the sampling is offset by a fraction of a period to measure the true average. Stall and trip detection, the sensor's real job, read fine |
| **T5** WCS1600 current | A Hall‑effect sensor as the alternative | Compared with T4. The INA240 was chosen for the production board |
| **T6** LoRa control | First radio control of the robot, with a matching remote test program | Its radio settings (433 MHz, SF7, 125 kHz) became the production settings |
| **T7** GSM | 4G modem on its header, AT commands | Kept as an option behind a build switch. Not in the first production version |
| **T8** Relay light | Warning light through the relay: on, off, blink | Light patterns used in production: 5 blinks before moving, steady when it needs help |
| **T9** Motor load test | Repeated runs END ↔ HOME under load, with over‑current stop | The page shows why the ESP last restarted, to catch supply dips under load |
| **T10** Current and PWM live | Duty, PWM frequency and trip level changed while running | Used to tune the trip level and trip time against the real load |
| **T11** Unattended timed run | Hours of cycles with nobody watching, then deep sleep | Battery and current log in flash (LittleFS) with CSV download. Used to run the battery down under real load and see how it behaves |
| **T12** Battery charge monitor | Battery voltage logged over many hours of solar charging | One DevKit variant read 3.4 % low. Battery calibration is now one simple "the meter shows → SET" box |
| **T13** Continuous loop | Endless HOME → END → HOME with cycle counting and the robot switches | Cycle log in flash. The robot must never drive toward a pressed end stop, not even briefly: that rule went straight into the production firmware |

## Measured results

Measured on the 4 m robot. The 2 m robot uses the same motor and battery with less load.

| Measurement | Result |
|---|---|
| Motor running free, no load | 0.6 – 0.7 A (INA240 matched a calibrated multimeter) |
| Constant load on the robot | about 3.5 A |
| Full stall | Parts warmed up but stayed within limits. Over‑current protection worked |
| Endurance | 5 h in one direction, 5 h in the other, then 5 h of 20 s direction reversals. No board heating, no current spikes, no damage |
| Battery voltage reading | 0.8 % error using the ESP32's factory ADC calibration, against 8.3 % when assuming a plain 3.3 V scale |

## Lessons that shaped the production design

- **The motor loop must never wait for WiFi.** The test pages first used the standard web server, which serves one connection at a time and could stall for seconds. The fix was a non‑blocking web server on the other processor core, and the production firmware keeps all WiFi work on core 0.
- **Phones and `.local` names do not mix well.** Some Android phones could not open `robot.local`. Test boards got a fixed IP address. In production, each robot's dashboard lists every other robot on the site WiFi with a direct link.
- **Heat comes from the radio.** WiFi was the main heat source in the closed box. The production robot runs at 80 MHz and turns WiFi on only when asked for.
- **Unexplained restarts are reported, not hidden.** Touching the board near the motor driver while it ran could reset the ESP. Rather than switching the watchdog off, the firmware now shows the exact reset reason, so an electrical cause can be tracked down.
- **End‑stop wiring polarity is a setting.** The switches on the robot close to ground when pressed. Both polarities are a build setting, so normally‑closed wiring can be used where a broken wire must read as "stop".

## Remote: test programs

TX0 – TX3 ran on the [Remote V1 board](hardware/tx-pcb/#remote-v1-8-buttons-and-oled) (8 buttons, OLED). The display and touch tests prepared the [2‑button touch remote](hardware/tx-pcb/#2-button-touch-remote).

| Test | What it proved |
|---|---|
| **TX0** OLED wiring check | Pin‑by‑pin check of the OLED wiring and the display at several SPI speeds |
| **TX1** LoRa robot control | Remote buttons driving a robot over LoRa |
| **TX2** OLED UI + battery | Robot list, battery percentage and charging state with simulated robots |
| **TX3** Combined | TX1 and TX2 together: the full first remote |
| **Display tests** | 1.69", 2.8" and 3.5" SPI displays: orientation, colour order, SPI speed over a long flat cable |
| **Touch tests** | 2.8" and 3.5" capacitive touch, touch calibration, MAX17048 fuel gauge on the shared I2C bus |

## Production firmware testing

Both production firmwares compile with no warnings. The remote firmware runs on both screens. Next come the link tests with real robots: START and E‑STOP confirmation times, signal bars at distance, and running and stopping seen correctly on the remote. Results will be added here.
