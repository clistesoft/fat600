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

- Voron 2.4r2, flying gantry, CoreXY. Frame built for 610x610x600 mm; usable XY with the Monolith AWD CNC gantry is 600x610 mm.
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

## Drivers, AWD and cooling update (2026-12-27)
- **Z drivers:** the four Z sockets (z0 MOTOR4, z1 MOTOR5, z2 MOTOR6, z3 MOTOR7) now use generic TMC5160A-WA modules (sense resistors R075 = 0.075 ohm, small pink heatsink, no printed voltage rating), run from the board's **24 V** with the voltage jumper on VIN. Config uses `sense_resistor: 0.075`.
- **AWD gantry (planned):** four TMC5160T Pro drivers on the 48 V motor supply (HV-VM jumper left) for the four XY motors: front-right = MOTOR0, front-left = MOTOR1, rear-right = MOTOR2 (connector 2_1 of the parallel pair), rear-left = MOTOR3. Which diagonal pair is `stepper_x`/`stepper_x1` versus `stepper_y`/`stepper_y1` is not decided yet.
- **TMC5160T Pro V1.0 (verified on BTT's wiki 2026-12-27):** sense resistance **0.075 ohm** (factory resistors, keep them), motor supply VM 8-56 V, 3.1 A RMS, SPI. The 0.022 value used in early tests was wrong (that is the T Plus). Early Z tests with the T Pro therefore ran at about 0.23 A real current instead of 0.8 A.
- **Cooling (changed 2026-12-27):** motherboard fan moved from FAN7 to **FAN5** (PD15), `output_pin board_fan` at 75% always on while Klipper runs.
- **Part cooling fan (2027-01-02):** Sanyo 9GAX0412P3S001, 12 V. Power from Octopus FAN7 (always on, 12 V jumper), PWM from EBB36 PB9, capped at 60%. EBB36 firmware sets `!PB9` at startup so it stays off during boot (see [ebb36-can.md](ebb36-can.md)).
- 48 V drivers ran hot at idle in earlier tests; moving the Z drivers to 24 V was partly to cut that.

## AWD motor-to-axis mapping (2026-12-27, from the Monolith V2 manual p.100 belt diagrams)
Gantry is a Monolith CNC gantry (LDO kit manual says the kits are meant for 250-350 mm beds; user's printer is 600 mm, not reconciled). The manual has no Klipper config and does not name X/Y.
- Belt path (flipped vs stock): lower belt = front-left + rear-right motors, upper belt = front-right + rear-left motors. Diagonal pairs share a belt.
- Proposed mapping, assuming stock Voron `stepper_x` = rear-left (B) and `stepper_y` = rear-right (A): `stepper_x` = MOTOR3 (rear-left), `stepper_x1` = MOTOR0 (front-right), `stepper_y` = MOTOR2 (rear-right), `stepper_y1` = MOTOR1 (front-left).
- Each motor's direction must be buzz-tested, then a real X and a real Y move checked for axis and direction. Monolith home order: Y before X (gantry-side X endstop on the Y extrusion).

## XY manual steppers written (2026-12-27)
`config/printer.cfg` has `manual_stepper` x (MOTOR3, rear-left), x1 (MOTOR0, front-right), y (MOTOR2, rear-right), y1 (MOTOR1, front-left) with TMC5160T Pro sections commented out until the drivers are fitted. They become stepper_x, x1, y, y1 at the corexy conversion. Bench-tested 2026-12-27 without belts: all four turn CW (seen from above) on a positive move, no driver faults, so each belt pair matches. +X / +Y to be checked with belts on. Pins from Klipper's Octopus Pro v1.1 sample (MOTOR3: PG4, PC1, !PA2, cs PC7).

## Gantry motors (photo, 2026-12-27)
All four AWD gantry motors are **LDO-42STH48-2804AH(S55) "Super Power HT"** (NEMA17, 1.8 degree, 48 mm body). The klipper_tmc_autotune database has `ldo-42sth48-2804ah`: 0.7 ohm, 0.6 mH, 0.42 N*m holding torque, 2.8 A max. Units there are N*m, matching the Rhino conversion (7 kg*cm = 0.69 N*m). Starting `run_current` for the XY drivers is 1.0 A (TMC5160T Pro is rated 3.1 A RMS); raise gradually with cooling.

## CoreXY config (2026-12-27)
`config/printer.cfg` is now `kinematics: corexy` with stepper_x/x1/y/y1/z..z3 (no more manual_stepper). Endstops are placeholders (X PG6, Y PG9, Z PG10, all read triggered when unconnected). Motor directions with belts, Z corner mapping, travel limits, Eddy probe and QGL are still open.

## XY mapping corrected (2027-01-02)
Belts-on test: +X went right but +Y went front, so the X and Y motors were swapped in `config/motion-xy.cfg`: `stepper_x` = MOTOR2 (rear-right), `stepper_x1` = MOTOR1 (front-left), `stepper_y` = MOTOR3 (rear-left), `stepper_y1` = MOTOR0 (front-right). Directions unchanged. Retest passed: +X goes right, +Y goes back.
