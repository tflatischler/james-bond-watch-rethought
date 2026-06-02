# Upstream References (ZSWatch)

This project builds on **ZSWatch**, the open-source Zephyr-based smartwatch.
The links below point to the upstream project, its hardware repos, documentation,
and the key off-the-shelf parts referenced in the design.

> **License note:** ZSWatch is **GPL-3.0**. A derivative based on its hardware or
> firmware that you distribute generally has to be GPL-3.0 as well, with your
> changes shared back. Make sure this repo's own `LICENSE` matches that intent
> before publishing.

## Main project

- **Upstream repo:** <https://github.com/ZSWatch/ZSWatch>
- **Creator's repo (fork):** <https://github.com/jakkra/ZSWatch>
- **Website / docs:** <https://zswatch.dev>
- **Discord:** <https://discord.gg/8XfNBmDfbY>

## Hardware repos (KiCad)

- **Watch PCB** (38 mm watch board): <https://github.com/ZSWatch/Watch-HW>
- **DevKit PCB** (breakout + debug): <https://github.com/ZSWatch/Watch-DevKit-HW>
- **Extension PCB** (health + audio addon): <https://github.com/ZSWatch/Extension-HW>
- **Dock / Breakout PCB** (USB-C, debugger, UART): <https://github.com/ZSWatch/Dock-HW>

## Documentation

- **Hardware design:** <https://zswatch.dev/docs/hardware-design>
- **Toolchain & building:** <https://zswatch.dev/docs/development/toolchain>
- **Writing apps:** <https://zswatch.dev/docs/development/writing_apps>
- **WatchDK quick start:** <https://zswatch.dev/docs/getting-started/watchdk-quickstart>

## Firmware / app code

- **App source tree:** <https://github.com/jakkra/ZSWatch/tree/main/app>
- Example apps:
  [Settings](https://github.com/jakkra/ZSWatch/blob/main/app/src/applications/settings),
  [Music control](https://github.com/jakkra/ZSWatch/blob/main/app/src/applications/music_control),
  [Compass](https://github.com/jakkra/ZSWatch/blob/main/app/src/applications/compass)

## Key off-the-shelf parts (stock watch)

- **Display:** [1.28" 240×240 round IPS TFT LCD, cap-touch](https://www.buydisplay.com/catalog/product/view/id/1849/s/240x240-round-ips-tft-lcd-display-1-28-capacitive-touch-circle-screen/)
  *(this project replaces it with an OLED — see `hardware-design.md`)*
- **MCU module:** u-blox NORA-B10 (Nordic nRF5340)
- **IMU:** Bosch BMI270
- **Pressure:** Bosch BMP581
- **Magnetometer:** ST LIS2MDL
- **Light sensor:** Broadcom APDS-9306-065
- **RTC:** Micro Crystal RV-8263-C8
- **Microphone:** Knowles SPK0641HT4H-1
- **PMIC:** Nordic nPM1300

## HR Extension board (for the deferred heart-rate feature)

- **Repo:** <https://github.com/ZSWatch/Extension-HW>
- Optical AFE MAX86141 + ams OSRAM SFH 7016 LED + Vishay VEMD8082 photodiodes +
  MAX32664 biometric hub. Status: WIP.
- Progress write-up: <https://zswatch.dev/blog/dk-and-hr-integration>

## Dev hardware

- **WatchDK** dev kit (same nRF5340 + sensors, larger form factor, USB-C):
  <https://zswatch.dev/docs/getting-started/watchdk-quickstart>
- Order from Elecrow: <https://www.elecrow.com/zswatch-development-kit.html>
