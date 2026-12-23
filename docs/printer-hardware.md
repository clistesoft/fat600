---
name: printer-hardware
description: "User's printer (large Voron 2.4r2 build) - frame, electronics, motors, heaters, PSUs, inverter"
metadata:
  node_type: memory
  type: project
  originSessionId: c74aac5a-2d44-47f6-96cc-e13f288baf30
  modified: 2026-12-17T08:14:02.006Z
---

Stated by the user (as of 2026-12-17):

- Voron 2.4r2, flying gantry, CoreXY. Build volume 610x610x600 mm.
- Bed: 600x600 mm aluminium, 8 mm thick; 550x550 mm silicone heater, 1200 W, 220 V AC.
- Board: BTT Octopus Pro (STM32H723). Drivers: TMC5160T Pro (need SPI jumpers).
- Toolhead: BTT EBB36 (CAN), ~100 W hotend heater, dual 5010 fans.
- PSUs, only two: Mean Well LRS-350-48 (motors) and LRS-350-24 (board + EBB36).
- Screen: BTT HDMI5 800x480. Host: see [[klipper-host-setup]].
- Home has a 2400 VA inverter (watt rating and waveform not yet given).
- Z motors: Rhino RMCS-1020 (Robokits), NEMA17, 1.8 deg, 7 kg.cm holding, 1.7 A rated, 1.5 ohm, 2.8 mH, 60 mm body, 5 mm D-shaft 24 mm, 450 g. Detent torque not listed. Datasheet: https://download.robokits.co.in/downloads/RMCS-1020_Data%20Sheet.pdf
- Considering a dual-ratio (two-stage) Z reduction so the gantry holds position unpowered. Tooth counts and gantry weight unknown.

Still unknown: motor slot mapping, probe type, extruder model, thermistor types, mains-side inverter specs.

Electrical plan: [[power-and-safety-plan]].

## Probe decision (2026-12-18)
User owns both a Tap and a BTT Eddy Duo (CAN, toolhead). Plan: use **Eddy for everything** (homing, z-offset, bed mesh); Tap kept as spare. Reason: Klipper's `[probe]` and `[probe_eddy_current]` both claim the `probe` object (confirmed in Klipper source, probe_eddy_current.py add_object("probe")). User will revisit once the Octopus is back on USB. Calibrate Eddy hot on the 8 mm aluminium bed (`PROBE_EDDY_CURRENT_CALIBRATE`).

## Z1 motor test notes (2026-12-24)
- Motor test is `manual_stepper z1` on the MOTOR5 socket (step PC13, dir PF0, enable !PF1, cs PE4). The MOTOR7 socket (PE6, PA14, !PE0, PD3) gave the same driver reading earlier.
- RMCS-1020 coil pairs found by the shaft-brake test are BLU-GRN and RED-YLW, which disagrees with the datasheet drawing (BLU-YLW, GRN-RED). The RMCS-1024 follows the datasheet pairs.
- TMC5160 open-load flags (`ola`, `olb`) at standstill are unreliable here: they showed on the working 1020 at rest and cleared after a move. Judge by whether the shaft moves.
- An older Rhino motor or cable gave a repeatable short-to-supply on phase B (`s2vsb`); a different motor on the same driver did not.
