---
name: power-and-safety-plan
description: "Proposed wiring, safety and auto-shutdown plan for the printer; what is chosen and what is only suggested"
metadata:
  node_type: memory
  type: project
  originSessionId: c74aac5a-2d44-47f6-96cc-e13f288baf30
  modified: 2026-12-17T08:14:08.806Z
---

State as of 2026-12-17. Nothing is wired or tested yet.

- Auto-shutdown after print + cooldown is the current priority; it should cut mains. Manual turn-on is fine. Tapo P110 plug was considered first; user asked for a way without it (below).
- Panic (E-stop) and shutdown buttons: discussed, set aside by the user for now.
- MCBs: user already has two 2-pole MCBs (stated 2026-12-28): MCB1 for both PSUs + t430 adapter (also feeds contactor coil), MCB2 for bed SSR + heater. Both are C16, 10 kA. User chose two separate switched AC inlets, one per MCB, with 1.5 mm2 mains wire (2026-12-28). Fit a 1 A fuse on the thin contactor coil wire. Bond both inlet earths to the frame.
- Auto power-off without a smart plug (proposed 2026-12-28, replaces the Tapo plan unless the user goes back): t430 adapter always powered from MCB1; t430 USB 5 V drives a 5 V relay (250 V AC contacts) that feeds the 230 V coil of a 2-pole 25 A contactor. Pole 1 switches the PSUs, pole 2 the bed. t430 button = printer on/off. Untested: USB 5 V must go off at shutdown and stay on through a reboot.
- Also suggested: NC thermal cutoff on bed, earth bonding, bed max_power 0.6 to start (inverter).
- Bed SSR: user is looking at SSR-25DA / SSR-40DA modules; Omron G3NA-225B was recommended as safer.
- Wire sizes suggested: mains/bed 1.5 mm2, PSU inputs 1.5 mm2, 48 V motor feed 1.5 mm2, toolhead 18 AWG, CAN twisted pair 22-24 AWG, signals 24-26 AWG.
- Unverified: Octopus Pro / TMC5160T Pro rating for 48 V motor power (check BTT docs before connecting).

Related: [printer-hardware](printer-hardware.md), [klipper-host-setup](klipper-host-setup.md).
