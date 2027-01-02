---
name: z-drive-mod
description: Double gear ratio Z mod (movable pulley, spherical bearings) chosen for the Z drive; config change, BOM, caveats
metadata:
  type: project
---

State as of 2026-12-22. The user is using this mod: [Double_GEAR_ratio_Z](https://github.com/VoronDesign/VoronUsers/tree/8e5067f4f6457da8a552983dd210ec48c40be2ca/printer_mods/ZZP8202/Double_GEAR_ratio_Z) (VoronUsers, ZZP8202, pinned commit 8e5067f, V2.4 only).

## What it does
- A movable pulley in each Z belt run doubles the reduction. The README says "4:1 to 8:1", so the gantry holds against gravity with the motors off.
- GE5C spherical bearings join the linear rails to the gantry.
- Author's claims, not tested by us: gantry stays put after a power cut, one leveling pass after an outage instead of 3-4. The author also changed `M84` so the Z motors are never released except on E-stop or power loss.

## Config change
Double `gear_ratio` on `stepper_z`, `stepper_z1`, `stepper_z2`, `stepper_z3`. The README states 4:1 to 8:1. My recollection of the stock Voron 2.4 sample is `80:16` (5:1), which does not match, so set the new value to 2x the printer's real stock ratio and do not copy 8:1 blindly.
Optional: lower `horizontal_move_z` to about 10 in `[quad_gantry_level]` and `[bed_mesh]` for speed.

## Parts (from the README, 4 Z corners)
- Printed: 4 Adapter, 4 Pulley_Holder, 4 Z_Bearing_Block_Top, 8 Bottom_With_Pulley blocks (left/right A and B, 2 each), 8 Z_Belt_Clamp_Bottom, 8 Z_Belt_Clamp_Upper, 1 XY_Cable_Chain_Bridge.
- Fasteners: M3x15 SHCS x4, M3x20 SHCS x16, M5x25 BHCS x12 (M5x27 better), M5x15 BHCS x24, M5x15 SHCS x8, M5 nut x8, M5 12x8 nut x4, M5 washer x8, M5 T-nut x16.
- Motion: F605zz bearing x16, GE5C spherical bearing x4, 9 mm GT2 open belt (LL-2GT-9), 50% more than stock.
- Assembly: replace Z0-Z3 one at a time with the gantry secured (mod linked in the README: mods.vorondesign.com/details/p80KEQX34UKwVvovF0ig).

## Open items
- Stock tooth counts and the real final `gear_ratio` are not yet known. The "12:1" in earlier chat was only an example.
- Not verified that the mod's belt geometry and part sizes suit a 600 mm build. Check belt length.
- [printer-hardware](printer-hardware.md): `config/printer.cfg` has a test `manual_stepper z1` on MOTOR5 with `rotation_distance: 40` and `gear_ratio: 8:1` as the README says (set 2026-12-22). Verify against the real tooth counts before building the Z axis; if stock is 80:16 the doubled value is 160:16.
- Still worth measuring: gantry weight and motor detent torque, see [print-resume-plan](print-resume-plan.md).

## Gear ratio set (2027-01-02)
User reports stock Voron Z (80T) plus the mod. Config is `gear_ratio: 80:16, 2:1` (10:1), assuming a 16T motor pulley. The 8:1 above was wrong. Ruler check: 5 mm commanded rose 5 mm, so 10:1 is confirmed.
