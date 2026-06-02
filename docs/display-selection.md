# Display Selection — OLED Candidates

Research notes for replacing the stock display with a round OLED, measured against
the ZSWatch design guidelines.

## The constraint from ZSWatch

ZSWatch's display design: **round, 240×240, 30 MHz 4-wire SPI (MIPI-DBI), an
in-tree Zephyr driver (GC9A01-class), LVGL UI, and no binary blobs.** Any OLED
swap is judged against this baseline.

## The core tension

Round AMOLEDs on the market are almost all **QSPI** and higher-resolution
(390–466 px). Zephyr *does* have an in-tree CO5300 driver
(`drivers/display/display_co5300.c`), but it's written for **NXP MIPI-DSI hosts**
(it pulls in `fsl_mipi_dsi.h` and the MCUX DSI host). The nRF5340 has **no MIPI-DSI**
and drives displays over SPI/QSPI, so that driver does **not** drop in — though it
is an excellent reference for the panel init sequence. Net: going OLED still means
writing a QSPI display driver for the nRF5340, just not from scratch. (SH8601 has
no in-tree driver at all; CO5300 is better positioned reference-wise.)

## Candidates

| Panel | Size | Res | Interface | Controller | Touch | Fit vs ZSWatch |
|-------|------|-----|-----------|-----------|-------|----------------|
| **Stock (reference)** GC9A01 LCD | 1.28" | 240×240 | 4-wire SPI | GC9A01 | cap. (CST816) | ✅ fully compliant — but it's LCD, not OLED |
| **1.2" round AMOLED** | 1.19–1.2" | 390×390 | QSPI (some FPCs offer 4-wire SPI/DBI) | RM69090 / CO5300 | on-cell cap. | ◑ closest OLED; ~305 KB framebuffer |
| 1.32"/1.43" round AMOLED | 1.32–1.43" | 466×466 | QSPI | CO5300 / SH8601 | on-cell cap. (CST816/CST9217) | ✗ too big for a 38 mm case; ~434 KB framebuffer |

## Friction points vs. the guidelines

1. **Interface — QSPI vs. 4-wire SPI.** The nRF5340 QSPI peripheral is intended
   for external flash, not a display, and Zephyr has no display path for these
   QSPI AMOLED controllers. *Mitigation:* pick a panel whose FPC exposes a
   MIPI-DBI / 4-wire SPI mode, so you stay on the ZSWatch SPI display
   architecture (slower refresh, but compatible).
2. **The in-tree driver doesn't fit the nRF5340.** Zephyr's `display_co5300.c`
   targets NXP MIPI-DSI hosts; the nRF5340 uses QSPI. You'll write a QSPI driver,
   lifting the init/DCS sequence from the in-tree driver + ESPHome references,
   written against the MIPI-DBI / QSPI pattern. Keep it open and ideally upstream
   a QSPI variant (the community wants it — Zephyr issue #102333). This is the
   real cost of the OLED swap.
3. **RAM / bandwidth.** Framebuffers: 240²×2 ≈ 115 KB, 390²×2 ≈ 305 KB,
   466²×2 ≈ 434 KB — against 512 KB total RAM and **no PSRAM**. 466×466 nearly
   fills RAM, so partial/striped LVGL rendering is mandatory. The in-tree CO5300
   driver even places its full framebuffer in *optional external RAM* (PSRAM) —
   which the nRF5340 doesn't have. Reinforces 390×390 over 466×466.
4. **Touch.** On-cell capacitive touch (CST816-class over I2C) matches ZSWatch's
   capacitive touch and Zephyr's input support — this part ports cleanly.

## Recommendation

- **Final watch:** a **1.2" 390×390 round AMOLED** (RM69090 / CO5300), preferably
  with a 4-wire-SPI/MIPI-DBI-capable FPC. Closest to the stock 1.28"/SPI form
  factor and far easier on RAM than 466×466.
- **Prototyping / learning:** a Waveshare ESP32-S3-Touch-AMOLED-1.43 (466×466,
  LVGL, even an optional CNC metal case) is a cheap way to learn the panel init
  sequence + LVGL before committing — but it's ESP32, so the Zephyr/nRF5340
  driver work is separate.
- **If the firmware cost is unacceptable:** the guideline-pure path is to keep the
  GC9A01 LCD. There is no round AMOLED today that satisfies *all* of
  round + 240×240 + 4-wire SPI + in-tree Zephyr driver.

## TODO

- [ ] Source a 1.2" 390×390 AMOLED with a documented FPC pinout and (ideally) a
      4-wire SPI mode.
- [ ] Prototype the panel (ESP32 or WatchDK) to validate the init sequence + LVGL.
- [ ] Write/port the Zephyr display driver (MIPI-DBI / QSPI); plan to upstream it.
- [ ] Re-check the framebuffer strategy (partial rendering) for the chosen
      resolution.
- [ ] Re-confirm the NFC turn count once the OLED outer diameter is fixed.
