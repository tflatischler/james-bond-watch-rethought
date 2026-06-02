# Hardware Design

Design decisions and rationale for the watch. This is a living document — it
captures *why* choices were made, not just what they are.

## Electronics base: ZSWatch

The build reuses the [ZSWatch](https://github.com/ZSWatch/ZSWatch) platform
(created by [jakkra](https://github.com/jakkra/ZSWatch)) rather than designing
from scratch. Firmware + app live in the main repo; the hardware is split into
separate KiCad repos (see [`references.md`](references.md)).

- **Module / MCU:** u-blox NORA-B10 (Nordic nRF5340, 128 MHz dual-core, 512 KB
  RAM, 1 MB flash).
- **Display (stock):** [1.28" 240×240 round IPS TFT LCD, cap-touch](https://www.buydisplay.com/catalog/product/view/id/1849/s/240x240-round-ips-tft-lcd-display-1-28-capacitive-touch-circle-screen/),
  30 MHz SPI.
- **Sensors (stock):** Bosch BMI270 IMU, Bosch BMP581 pressure, ST LIS2MDL
  magnetometer, Broadcom APDS-9306 light sensor, Knowles SPK0641HT4H I2S mic,
  Micro Crystal RV-8263-C8 RTC. **No optical heart-rate sensor on the base watch.**
- **Power:** Nordic nPM1300 PMIC; Macronix MX25U512 64 MB external flash.
- **PCB:** [Watch-HW](https://github.com/ZSWatch/Watch-HW) — 38 mm diameter,
  KiCad sources.
- **Case (stock):** 3D-printed, with an official CNC metal option (v4 was a
  CNC'd stainless-steel case). `.step` files available.

The `.step` case file is the starting geometry for the custom aluminium body —
and since CNC metal is already a supported option upstream, the approach is
de-risked.

## Case: CNC aluminium body

The stock case is reskinned as a CNC-machined aluminium body in a tactical
dive-watch style (knurled bezel, recessed crown/buttons).

**Machining note:** watch cases have thin walls, tight internal pockets and
sealing grooves — harder to mill than a flat plate. Inner contours (bezel seat,
glass shelf) need small end mills (1–2 mm) and likely two-sided fixturing. A
hybrid approach (alloy body via CNC, inserts/back via resin) is an option.

## The NFC-in-a-metal-case problem

A metal case is hostile to NFC: aluminium behind the antenna coil induces eddy
currents that detune the antenna and kill range. This drove two of the biggest
decisions below.

### Decision: front-mounted ring antenna (not behind the back cover)

Worn on the wrist, the back faces the skin and is awkward to present to a reader;
the **front** is the natural surface to tap. So the antenna goes on the front,
routed as a **ring/perimeter loop around the display** (not a flat coil behind it),
with a **ferrite shield** between antenna and the PCB ground plane to stop the
internal copper from damping the coil.

### Decision: OLED instead of the stock LCD

A flat coil behind a typical round LCD barely works — the backlight reflector and
metal shield-can attenuate the field just like the case does. **OLED panels have
no backlight and far less metal**, so a front ring antenna becomes viable.

**Cost of this decision:** not a drop-in. Round AMOLEDs are QSPI and
higher-resolution with **no in-tree Zephyr driver**, so a custom display driver +
partial-render framebuffer strategy is required. Candidate panels and the full
guideline trade-off are in [`display-selection.md`](display-selection.md).
Accepted as the price of front-side NFC.

## Feature decisions

| Feature      | Priority    | Notes |
|--------------|-------------|-------|
| Flashlight   | Must-have   | High-CRI LED, switched via MOSFET from a GPIO, optional PWM dimming. Needs a light-exit aperture in the body. Watch battery drains fast under a bright LED — keep an eye on current. |
| NFC / RFID   | Must-have   | ST25R3916 (reader **and** card emulation, compact). Antenna = front ring loop + ferrite (see above). Resonance cap tuned to coil geometry for 13.56 MHz — the fiddly part, still TODO. |
| Heart rate   | Nice-to-have| Deferred. There is an official [HR Extension board](https://github.com/ZSWatch/Extension-HW) (~16.8 mm, WIP) using a MAX86141 optical AFE + ams OSRAM SFH 7016 LED + Vishay VEMD8082 photodiodes + MAX32664 biometric hub — the realistic path if added later. Any optical HR still needs a skin-facing window on the back, which was the only reason to cut the back cover; deferring it simplifies the build. |

## NFC chip: ST25R3916

Chosen over the popular but bulky PN532 for size and because it supports both
reader and card-emulation modes — good for reading/writing/emulating one's own
tags and learning the protocols. (A Proxmark-class tool is the reference for
deeper RFID research but won't fit in a watch.)

## Open TODOs

- [ ] NFC ring-antenna sizing: turns, loop area, and resonance capacitor for
      13.56 MHz in the available space around the OLED.
      First-pass estimates in [`nfc-antenna.md`](nfc-antenna.md).
- [ ] Select a specific round AMOLED panel + driver; check Zephyr support.
- [ ] Adapt the ZSWatch `.step` case to the aluminium body + LED aperture.
- [ ] Confirm ferrite shield thickness / placement vs. PCB ground plane.
- [ ] Power budget: LED + NFC active draw vs. watch LiPo capacity.

## Upstream references

All ZSWatch upstream links (repos, hardware, docs, key parts) are collected in
[`references.md`](references.md).
