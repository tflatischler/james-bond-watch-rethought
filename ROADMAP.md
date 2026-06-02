# Roadmap

High-level phases for the build, ordered by dependency rather than by deadline
(this is a hobby project). Concrete task tracking lives in [`TODO.md`](TODO.md);
the technical reasoning behind each choice is in [`docs/`](docs/).

## Phase 0 — Concept & documentation ✅ (largely done)

- Core concept, feature set, and the NFC-in-a-metal-case approach captured.
- Design decisions documented ([`docs/hardware-design.md`](docs/hardware-design.md)).
- Concept renders + image prompts ([`vision/`](vision/)).
- Upstream references + first-pass NFC antenna sizing ([`docs/`](docs/)).

## Phase 1 — Design finalization

Goal: lock the parts and geometry so nothing downstream is blocked.

- Select a specific round AMOLED panel + driver; confirm Zephyr/LVGL support
  (candidates + guideline trade-offs in
  [`docs/display-selection.md`](docs/display-selection.md)).
- Fix the OLED outer diameter → finalize the NFC turn count.
- Adapt the ZSWatch `.step` case into the aluminium body (bezel, crown/buttons,
  LED aperture, antenna + ferrite pocket).
- Rough power budget (LED + NFC vs. LiPo capacity).
- Decide PCB strategy: modify ZSWatch `Watch-HW` vs. a separate carrier board.

## Phase 2 — Electronics design

- Integrate the ST25R3916 + EMC filter + matching network.
- Build the NFC coil, measure L/R, run the AN5990 matching, tune on a VNA.
- Flashlight: LED + MOSFET + GPIO (optional PWM).
- Lay out the board(s) and manufacture (PCBWay is the ZSWatch-recommended fab).

## Phase 3 — Firmware

- Get the base ZSWatch Zephyr build running on the chosen hardware.
- Bring up the OLED driver (replacing the stock LCD path).
- NFC stack: reader + card-emulation modes via the ST25R3916.
- Flashlight app + UI entry.

## Phase 4 — Mechanical

- CNC the aluminium body; resin-print the back/inserts as needed.
- Glass, gaskets, strap mount, sealing.
- Test-fit the electronics + antenna + ferrite stack.

## Phase 5 — Integration & test

- Full assembly bring-up.
- Final NFC tuning in the real metal case (lean on the ST25R3916 AAT).
- Field tests: read/write/emulate own tags; flashlight runtime; power draw.

## Phase 6 — Stretch / polish

- HR via the official [`Extension-HW`](https://github.com/ZSWatch/Extension-HW)
  board (MAX86141) — needs a back optical window.
- Custom watchfaces / themed UI.
- Enclosure refinement, second revision.

## Key risks & dependencies

- **VNA access** gates proper NFC tuning (Phases 2 & 5).
- **OLED selection** gates the antenna turn count, case geometry, and firmware —
  it's the first real blocker to clear.
- **Metal case + NFC** is the central technical risk — mitigated by the front
  ring antenna + ferrite + the ST25R3916's automatic antenna tuning.
