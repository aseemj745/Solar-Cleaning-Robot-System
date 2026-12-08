# How a cleaning day works

[← Back to overview](README.md)

This page explains the system without electronics words. For the details, see the [robot controller](rx-robot-controller/), the [remote](tx-remote/) and the [LoRa link](lora-link.md).

## The robot

- A frame that rides along one row of solar panels, with a brush underneath. It comes in two lengths, **4 m** and **2 m**, for wider and narrower rows. Everything else on this page is the same for both.
- One 24 V gear motor moves it forward and back.
- At each end of the row sits an **end stop** (a switch or a proximity sensor). The start end is called **HOME**, the far end **END**.
- A 24 V LiFePO4 battery powers it. A solar input charges the battery.
- On top there is a **warning light**. It blinks when the robot is about to move and stays on when the robot needs help.
- On the robot itself there are three switches for the site technician: **MANUAL**, **FWD** and **REV**.

| | |
|---|---|
| <img src="images/robots/robot-4m-on-roof.webp" alt="4 m robot on its row" width="400"> | <img src="images/robots/robot-2m-on-roof.webp" alt="2 m robot on its row" width="230"> |
| The 4 m robot | The 2 m robot |

## A normal day

```mermaid
flowchart TD
    A["Staff switch the robot on"] --> B["Robot starts and checks<br/>its radio module"]
    B --> C["Waits for START<br/>from the remote"]
    C --> D["START pressed:<br/>light blinks 5 times"]
    D --> E{"At HOME?"}
    E -- no --> F["Drives to HOME first"]
    F --> G
    E -- yes --> G["HOME → END,<br/>short pause"]
    G --> H["END → HOME"]
    H --> I["Cycle counted,<br/>robot stops"]
    I --> J["Sleeps until it is<br/>switched off"]
```

1. **Switch on.** The staff switch the robots on. Each robot checks for its radio module. If one is fitted, the robot waits for the remote. A robot without a radio starts cleaning by itself.
2. **START.** One press on the remote reaches every robot. Each one blinks its light 5 times as a warning, then starts moving.
3. **One cycle.** HOME → END → HOME is one cleaning cycle. A robot that was not at HOME drives there first, and that trip does not count. Each robot remembers its lifetime cycle count, even with the power off.
4. **Done.** The robot stops at HOME, saves its log and goes to sleep. The staff switch it off.

## When something is in the way

The motor takes more current when the robot pushes against something. The robot watches that current all the time:

| What happens | What the robot does | What the remote shows |
|---|---|---|
| Current too high (a "trip") | Stops, waits 2 s, tries again | An alert for that robot |
| 3 trips on one run | Gives up and goes **back** the way it came, light on | GOING BACK |
| 3 more trips on the way back | Stops where it is. Light stays on | **STUCK**, with that robot's row flashing red |
| A run takes far too long | Stops. Something is wrong with an end stop or the drive | STUCK, with the reason |
| Battery too low at START | Does not start | START refused, battery low |

## E‑STOP

- One press stops **every** robot at once.
- The robots stay stopped until the next START.
- The remote then checks every robot one by one. Each robot that confirms it stopped is ticked off. A robot that does not answer is shown in **red** as "not confirmed", so the staff know exactly which robot to walk to.

## Manual driving

- **On the robot:** with MANUAL on, FWD or REV drives the robot all the way to that end. The robot's own switches always beat the remote, because the person at the robot can see it. The remote can still stop it.
- **From the remote or a phone:** engineers can drive a robot from the remote's hidden debug mode or from the robot's dashboard. That needs a code or password.
- **End stops always win:** in every mode the robot stops at HOME and END and never drives further into them.

## What the remote shows

- A list with **All Robots** and then one row per robot.
- Each row shows the robot's name, its **signal bars**, a **turning wheel** while it runs, and its **cycle count**.
- A stuck robot's row flashes red, and the top bar shows a flashing STUCK tag.
- The top bar also shows the remote's own battery and a charging bolt.
- In normal use the list only scrolls. Site staff look, they do not configure anything. Engineers unlock more screens with a 6‑digit code.

## WiFi and updates

- WiFi is **off** in normal use. That saves power and heat.
- An engineer can turn on a robot's WiFi from the remote and send it the site WiFi name and password over the radio. Then the robot's dashboard opens on a phone.
- From the dashboard the engineer can watch live values, read the event log, change settings and upload new firmware.
- If a new firmware does not pass its self‑test, the robot goes back to the old one by itself.
