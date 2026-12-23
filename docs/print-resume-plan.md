---
name: print-resume-plan
description: Plan for resuming prints after power loss; inverter plus mains-sense pause, gantry sag handling
metadata:
  type: project
---

State as of 2026-12-17. Idea stage, no macros written or tested.

- Klipper has no built-in power-loss recovery.
- Plan: mains fails, inverter carries the printer, mains-sense input triggers PAUSE (lift Z about 20 mm, park) and SAVE_VARIABLE (file name, file position, XYZ, temps, fan, E mode). RESUME if power returns in time.
- If the battery runs out: heat, lift Z, home X/Y (safe once lifted), restore saved Z (no Z homing or gantry leveling), touch off by hand if the gantry sagged, then M23 / M26 / M24.
- Gantry may sag unpowered. Options: higher two-stage Z reduction (needs detent torque measurement and gantry weight), brake motors. Power-off drop test at all four corners decides how automatic resume can be.

Related: [wiring-layout](wiring-layout.md), [printer-hardware](printer-hardware.md).

Z drive: [z-drive-mod](z-drive-mod.md).
