# EBB36 over CAN

The Octopus Pro acts as the USB-to-CAN bridge. Pins assume EBB36 V1.1/V1.2 (STM32G0B1); check the board silkscreen.

## 1. Wiring (power off)
- CANH to CANH, CANL to CANL, twisted pair. Check the Octopus CAN socket pinout before crimping.
- 24 V and GND to the EBB36, 18 AWG, fused. Check polarity with a meter.
- 120 ohm termination at the two ends only: jumper fitted on Octopus and EBB36.
- With power off, CANH to CANL should read about 60 ohm.

## 2. Flash the Octopus (bridge firmware)
On the host, BOOT0 jumper fitted, reset:

    cd ~/klipper
    make KCONFIG_CONFIG=config.octopus menuconfig

STM32H723, no bootloader, 25 MHz crystal, "USB to CAN bus bridge (USB on PA11/PA12)", CAN bus on PD0/PD1, speed 1000000.

    make KCONFIG_CONFIG=config.octopus clean
    make KCONFIG_CONFIG=config.octopus
    sudo dfu-util -a 0 -s 0x08000000:leave -D out/klipper.bin -d 0483:df11

Remove the BOOT0 jumper, reset.

## 3. Flash the EBB36 (over USB, once)
Fit the VUSB jumper, hold BOOT, tap RESET, release BOOT.

    make KCONFIG_CONFIG=config.ebb36 menuconfig

STM32G0B1, no bootloader, 8 MHz crystal, "CAN bus (on PB0/PB1)", speed 1000000.
Enable extra low-level options and set the startup GPIO pins to `!PB9`, otherwise the part fan runs at 100% until Klipper connects.

    make KCONFIG_CONFIG=config.ebb36 clean
    make KCONFIG_CONFIG=config.ebb36
    sudo dfu-util -a 0 -s 0x08000000:leave -D out/klipper.bin -d 0483:df11

Unplug USB and remove the VUSB jumper.

## 4. Bring up can0
`/etc/network/interfaces.d/can0`:

    allow-hotplug can0
    iface can0 can static
        bitrate 1000000
        up ip link set $IFACE txqueuelen 128

Reboot, then:

    ip -s -d link show can0
    ~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0

## 5. Config
- In `[mcu]`, replace `serial:` with `canbus_uuid:` (the Octopus).
- Uncomment the EBB36 block and set its UUID.
- To tell the two UUIDs apart, query once with the EBB36 unpowered.

## 6. Check before heating
- Hotend and EBB36 temperatures read room temperature.
- `M106 S128` spins the part fan.
- Heat to 50 C: hotend fan starts.

## Pinout

EBB36 CAN V1.1/V1.2, from the [BTT EBB repo](https://github.com/bigtreetech/EBB).

![EBB36 pinout](ebb36-v1.2-pinout.png)
