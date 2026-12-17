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
- Octopus flashed over DFU with USB-serial Klipper (25 MHz, no bootloader, USB PA11/PA12). The EBB36 needs it reflashed as USB-to-CAN bridge (not done). Board has not been detected on USB since the t430 rebooted on 2026-12-15.
- printer.cfg is only a stub (mcu + kinematics none).
- Boot splash: Plymouth theme `nowhere3d` (white, Nowhere 3D logo), GRUB hidden with timeout 0, initramfs MODULES=dep (backup *.bak-full). Drop-ins make HelixScreen run `plymouth quit` itself; plymouth-quit and quit-wait run /bin/true. Working.

Hardware: [printer-hardware](printer-hardware.md).
