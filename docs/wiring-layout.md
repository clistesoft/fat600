---
name: wiring-layout
description: Physical layout (mains/PSUs below, board/host/LCD on top), wire sizes per run, mains-sense wiring
metadata:
  type: project
---

State as of 2026-12-17. Nothing is wired or tested.

User's layout: all 230 V wiring, PSUs and the t430 adapter under the printer; Octopus board, t430 and HDMI LCD on top.

```
TOP:    t430  -USB-  Octopus Pro  -  HDMI LCD (+ touch USB)
                        ^ 24 V, 48 V, SSR control, mains-sense, Z motor cables
BOTTOM: 2x MCB, contactor/relays, PSUs, SSR, t430 adapter, mains-sense charger + module, bed wiring
```

Mains circuits (two separate switched AC inlets, each to its own 2-pole C16 MCB; contactor switches both live feeds; each load returns to its own MCB's neutral):

```
inlet 1 (switch) - MCB1 -+- t430 adapter (always on)
                         +- USB relay contact - contactor coil - N1
                         +- contactor pole 1 - PSUs - N1
inlet 2 (switch) - MCB2 --- contactor pole 2 - thermal cutoff - bed heater - SSR - N2

t430 USB 5 V - 5 V relay module
```

Suggested sizes (rules of thumb, check the wire's rating; runs going up assumed about 2 m):

| Run | Size |
|---|---|
| Mains inlet, MCBs, contactor, bed line, earth | 1.5 mm2 |
| PSU mains inputs | 1.5 mm2 |
| Contactor coil (1 A fuse) | 0.75-1.0 mm2 |
| 48 V motor power | 1.5 mm2 |
| 24 V board power | 2.5 mm2 (1.5 if current stays low) |
| 24 V toolhead feed, fused at bottom | 18 AWG, high-flex |
| CAN | twisted pair 22-24 AWG |
| Stepper motors, Z extensions | 20-22 AWG |
| SSR control, mains-sense signal | 22-24 AWG pair |
| Fans, endstops, probe, thermistors | 24-26 AWG |

Mount board and host outside the heated chamber with airflow; run AC and low voltage in separate ducts.

Mains-sense (not yet chosen): 5 V charger on a non-inverter socket driving a 5 V relay/opto module (recommended, no extra mains wiring), or a 230 V coil relay (e.g. Omron MY2N + PYF08A) with 1 A fuse. Either way the NO contact goes between a spare Octopus input and GND; with `pin: ^<PIN>` a mains failure is a button *press*.

Related: [power-and-safety-plan](power-and-safety-plan.md), [print-resume-plan](print-resume-plan.md).
