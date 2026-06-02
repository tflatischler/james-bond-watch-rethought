# Hardware Design

Design decisions and rationale for the watch. This is a living document — it
captures *why* choices were made, not just what they are.

## Electronics base: ZSWatch

The build reuses the [ZSWatch](https://github.com/jakkra/ZSWatch) platform rather
than designing from scratch:

- **MCU:** Nordic nRF5340 (dual-core BLE).
- **Display (stock):** 240×240 round IPS LCD.
- **Sensors (stock):** IMU, environmental sensors, magnetometer, light sensor,
  microphone. **No optical heart-rate sensor.**
- **PCB:** 4-layer, ~38 mm diameter, KiCad sources available.
- **Case (stock):** designed for 3D printing; `.step` files available.

The `.step` case file is the starting geometry for the custom aluminium body.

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

**Cost of this decision:** not a drop-in. Different display driver, different
mounting, and firmware changes are required. Accepted as the price of front-side NFC.

## Feature decisions

| Feature      | Priority    | Notes |
|--------------|-------------|-------|
| Flashlight   | Must-have   | High-CRI LED, switched via MOSFET from a GPIO, optional PWM dimming. Needs a light-exit aperture in the body. Watch battery drains fast under a bright LED — keep an eye on current. |
| NFC / RFID   | Must-have   | ST25R3916 (reader **and** card emulation, compact). Antenna = front ring loop + ferrite (see above). Resonance cap tuned to coil geometry for 13.56 MHz — the fiddly part, still TODO. |
| Heart rate   | Nice-to-have| Dropped for now. Would need MAX30102 / MAX86150 on the **back** with a skin-facing optical window — and that window was the only reason to cut the back cover, so dropping it simplifies the build considerably. |

## NFC chip: ST25R3916

Chosen over the popular but bulky PN532 for size and because it supports both
reader and card-emulation modes — good for reading/writing/emulating one's own
tags and learning the protocols. (A Proxmark-class tool is the reference for
deeper RFID research but won't fit in a watch.)

## Open TODOs

- [ ] NFC ring-antenna sizing: turns, loop area, and resonance capacitor for
      13.56 MHz in the available space around the OLED.
- [ ] Select a specific round AMOLED panel + driver; check Zephyr support.
- [ ] Adapt the ZSWatch `.step` case to the aluminium body + LED aperture.
- [ ] Confirm ferrite shield thickness / placement vs. PCB ground plane.
- [ ] Power budget: LED + NFC active draw vs. watch LiPo capacity.
