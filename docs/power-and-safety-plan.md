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

- Auto-shutdown after print + cooldown is the current priority; it should cut mains. Manual turn-on is fine. User named TP-Link Tapo P110 (energy monitoring) as the plug. Untested: python-kasa control and a plug-side delayed off (needed so the host can shut down first). Fallback: off-delay/on-delay timer relay + contactor.
- Panic (E-stop) and shutdown buttons: discussed, set aside by the user for now.
- Suggested: 16 A C MCB, 25 A contactor for E-stop (48 V PSU + bed), NC thermal cutoff on bed, earth bonding, bed max_power 0.6 to start (inverter).
- Bed SSR: user is looking at SSR-25DA / SSR-40DA modules; Omron G3NA-225B was recommended as safer.
- Wire sizes suggested: mains/bed 1.5 mm2, PSU inputs 1.0 mm2, 48 V motor feed 1.5 mm2, toolhead 18 AWG, CAN twisted pair 22-24 AWG, signals 24-26 AWG.
- Unverified: Octopus Pro / TMC5160T Pro rating for 48 V motor power (check BTT docs before connecting).

Related: [printer-hardware](printer-hardware.md), [klipper-host-setup](klipper-host-setup.md).
