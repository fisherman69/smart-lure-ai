# Architecture

**Status: early stage, not yet functional.** This document is a target design. Blocks marked planned are not in the repository as hardware or as working code. The firmware skeleton has the same names as the software blocks and does not implement them.

## Block diagram

```mermaid
flowchart TB
  subgraph capsule ["Lure capsule, planned hardware"]
    temp["Water temperature"]
    depth["Pressure and depth"]
    light["Ambient light"]
    imu["IMU accel and gyro"]
    mcu["MCU, ESP32-C3 or nRF52"]
    led["LED pattern"]
    vibe["Vibration, optional"]
    cell["Battery and protection"]
    temp --> mcu
    depth --> mcu
    light --> mcu
    imu --> mcu
    mcu --> led
    mcu --> vibe
    cell --> mcu
    cell --> led
    cell --> vibe
  end

  subgraph phone ["Phone, planned software"]
    link["BLE client"]
    log["Session and catch log"]
    rules["Rules, later a model"]
    ui["Angler controls"]
    link --> log
    log --> rules
    rules --> ui
    ui --> link
  end

  mcu <-->|"BLE, planned"| link
```

The capsule is one physical object. The phone is the angler's own phone. There is no server in the plan for the first logging version.

## Data flow

```mermaid
sequenceDiagram
  participant Sensors
  participant MCU
  participant Phone
  participant Angler
  Sensors->>MCU: Sample temperature, depth, light, IMU
  Note over Sensors,MCU: Not implemented. Snapshot stays invalid.
  MCU->>Phone: Telemetry notify over BLE
  Note over MCU,Phone: Planned. No radio is started.
  Angler->>Phone: Mark a catch, or confirm or reject a strike
  Phone->>Phone: Append a row to the local log
  Phone->>Phone: Rule or, later, a model reads the log
  Phone->>MCU: Pattern name, retrieve note, depth note
  MCU->>MCU: Attractant state machine steps LED and optional motor
  Note over MCU: Stub only. No pin is driven.
```

Two paths share that pipe.

**Logging path.** Sensors, then the microcontroller, then the phone, then a row the angler can correct. The angler's mark is the label. The lure does not decide that a fish was caught.

**Suggestion path.** The phone reads the log and the latest conditions and sends back three hints: which named pattern to play, how the angler might retrieve, and a depth to try. Early on those hints are hand-written rules. A model is a later replacement for the rules, trained off the lure. The microcontroller only plays the pattern it was given and, eventually, may raise a strike candidate from motion. A candidate is not a label until the angler confirms it.

## Responsibilities

| Piece | Does | Does not |
| --- | --- | --- |
| Sensors | Report one sample with a valid flag | Calibrate themselves, filter strikes |
| MCU | Sample, packetize, play a pattern, maybe a tiny strike check later | Train, store the catch history, pick the strategy |
| BLE | Short packets, reconnect after a dropout | Stream raw audio or video |
| Phone log | Persist sessions on the device | Require an account |
| Suggestion code | Turn conditions and labels into a hint | Invent labels the angler did not confirm |
| Body | Keep the cell dry, accept a pressure port, swim | Count as done because the electronics fit |

## Firmware shape

`firmware/src/main.cpp` is the skeleton of the MCU column:

- `readSensorsStub` returns a snapshot with `valid == false`.
- `stepAttractant` is a timing state machine for four placeholder pattern names. It returns a desired LED and vibration level and writes no GPIO.
- `bleLinkSetup` / `bleLinkPoll` record that the radio was not started.

A future split is one translation unit per block once a block does real work. Doing that split now would only move the TODOs.

## Draft BLE layout

Not implemented. UUIDs are unassigned. This table is a discussion starter for Phase 3.

| Characteristic | Direction | Payload sketch |
| --- | --- | --- |
| Telemetry | Notify, lure to phone | Schema version, millis, valid flags, temp, depth, light, a short accel window or a summary |
| Pattern command | Write, phone to lure | Pattern id, optional on-time scale |
| Strike candidate | Notify, lure to phone | Time, a few features, a confidence the angler can ignore |
| Hint echo | Read | Last pattern, retrieve note, and depth note the lure accepted |

Packets should carry a schema version so a later phone can refuse a firmware it does not understand. Bytes are unspecified until a Phase 3 issue freezes them. The session-log row the phone stores is defined in [Session log](session-log.md).

## Strike detection, as a goal

The IMU sees the lure's own motion: the retrieve, current, and a hit. Separating those is the experiment. A credible first approach, still only a plan:

1. Window the accel and gyro at a fixed rate.
2. Hand-label windows from sessions where the angler felt a hit or set the hook.
3. Start with a threshold or a small classifier trained off-device.
4. Report precision against the angler's labels, including sessions with no fish, and keep the raw windows.

No window has been recorded. No threshold has been chosen.

## Failure boundaries

- If BLE drops, the lure keeps the last pattern until a timeout returns it to off. The timeout value is not chosen.
- If a sensor read fails, that field's valid flag is clear. Downstream code must not treat zero as a real temperature or a real depth.
- If the shell is breached, the design goal is a dead, protected cell, not a firmware retry. That is a hardware problem.

## Related documents

- [Roadmap](ROADMAP.md)
- [Draft bill of materials](../hardware/BOM.md)
- [Firmware skeleton](../firmware/README.md)
- [Phone app placeholder](../app/README.md)
