# TODO

Master task list, grouped by area. Phase context is in [`ROADMAP.md`](ROADMAP.md).

## Design

- [ ] Select a round AMOLED panel + driver (confirm Zephyr/LVGL support).
      Leading candidate: 1.2" 390×390 (RM69090/CO5300) — see
      [`docs/display-selection.md`](docs/display-selection.md).
- [ ] Fix the OLED outer diameter → final NFC turn count.
- [ ] Adapt the ZSWatch `.step` case → aluminium body (bezel, crown/buttons,
      LED aperture, antenna + ferrite pocket).
- [ ] Decide PCB strategy: modify `Watch-HW` vs. a separate carrier board.
- [ ] Pick a ferrite sheet (µ, thickness); re-estimate the antenna inductance.

## Electronics

- [ ] Integrate the ST25R3916 + EMC filter + matching network.
- [ ] Build the NFC coil, measure L/R, run AN5990 matching, tune on a VNA.
- [ ] Flashlight: LED + MOSFET + GPIO (optional PWM dimming).
- [ ] Power budget: LED + NFC active draw vs. LiPo capacity.
- [ ] Lay out and manufacture the board(s).

## Firmware

- [ ] Get the base ZSWatch Zephyr build running on the chosen hardware.
- [ ] OLED driver bring-up (replace the stock LCD path).
- [ ] NFC stack: reader + card emulation.
- [ ] Flashlight app + UI entry.

## Mechanical

- [ ] CNC the aluminium body; resin-print back/inserts.
- [ ] Glass, gaskets, strap mount, sealing.
- [ ] Test-fit electronics + antenna + ferrite stack.

## Integration & test

- [ ] Full assembly bring-up.
- [ ] Final NFC tuning in the metal case (use the AAT).
- [ ] Field tests: own-tag read/write/emulate, flashlight runtime, power draw.

## Stretch

- [ ] HR via `Extension-HW` (MAX86141) + a back optical window.
- [ ] Custom watchfaces / themed UI.

## Done

- [x] Concept, feature set, and the NFC-in-metal approach.
- [x] Design decisions doc (`docs/hardware-design.md`).
- [x] Concept renders + prompts (`vision/`).
- [x] Upstream references (`docs/references.md`).
- [x] First-pass NFC antenna sizing (`docs/nfc-antenna.md`).
