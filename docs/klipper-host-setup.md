---
name: klipper-host-setup
description: "HP t430 Klipper host - access, installed software, firmware state, boot splash changes"
metadata:
  node_type: memory
  type: project
  originSessionId: c74aac5a-2d44-47f6-96cc-e13f288baf30
  modified: 2026-12-17T08:14:05.279Z
---

State as of 2026-12-17:

- HP t430 Thin Client (AMI BIOS N41 v01.06), Debian 12, IP 192.168.1.38 (Wi-Fi wlp2s0, has dropped off the network several times). SSH user `klipper`; ask the user for the password (not stored here).
- Installed via KIAUH (~/kiauh): Klipper, Moonraker, Mainsail (port 80). HelixScreen 1.1.3 (~/helixscreen) is the touchscreen UI, chosen over KlipperScreen (~/KlipperScreen is an unused leftover clone).
- Octopus flashed 2026-12-27 as USB-to-CAN bridge (25 MHz, no bootloader, USB PA11/PA12, CAN PD0/PD1, 1 Mbit), canbus_uuid 84349ed82a19; can0 set in /etc/network/interfaces.d/can0; Klipper reports ready. EBB36 V1.2 flashed with CAN firmware, canbus_uuid 2d224355be3f, connected 2026-12-27 (extruder not yet enabled). Old USB-serial firmware and config backed up in ~/fw-backup.
- printer.cfg on the host is copied from config/printer.cfg in the repo.
- Boot splash: Plymouth theme `nowhere3d` (white, Nowhere 3D logo), GRUB hidden with timeout 0, initramfs MODULES=dep (backup *.bak-full). Drop-ins make HelixScreen run `plymouth quit` itself; plymouth-quit and quit-wait run /bin/true. Working.

Hardware: [printer-hardware](printer-hardware.md).

- 2026-12-27: klipper_tmc_autotune installed at ~/klipper_tmc_autotune (symlinks into Klipper, no moonraker update_manager entry); XY and Z autotune sections in printer.cfg.
