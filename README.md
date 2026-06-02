# james-bond-watch-rethought

A James-Bond-inspired smartwatch — but with *real, buildable* functions instead of
movie-prop gadgets. No wrist lasers, no grappling hooks. Instead: an open-source
smartwatch core, reskinned in a CNC-machined aluminium dive-watch body, with a few
genuinely useful features built in.

## Concept

Bond's on-screen Omega Seamaster hides lasers and magnets that don't exist in any
watch you can actually buy. This project takes the *aesthetic* and gives it
functions that are real and self-buildable in 2026:

- **Flashlight** — a small high-CRI LED for quick light at the wrist.
- **NFC / RFID** — read, write and emulate 13.56 MHz tags (own cards, access
  experiments, protocol learning — see the note below).
- **Heart rate** *(nice-to-have)* — optical PPG, deferred for now (see design doc).

## Approach

Rather than designing a watch from scratch, the build reuses the
[ZSWatch](https://github.com/jakkra/ZSWatch) open-source platform (nRF5340, Zephyr
RTOS) as the electronics base, and replaces its 3D-printed case with a custom
CNC-machined aluminium body in a tactical dive-watch style.

The key engineering challenge is making NFC work inside a metal case — solved by
switching to an OLED display and routing a ring antenna around the panel on the
front. The full reasoning lives in [`docs/hardware-design.md`](docs/hardware-design.md).

## Repository structure

```
.
├── README.md                  # this file
├── LICENSE
├── docs/
│   └── hardware-design.md     # design decisions, BOM, antenna notes
└── vision/
    ├── image-prompts.md       # text-to-image prompts for concept renders
    └── renders/               # generated concept renders go here
```

## Status

**Design phase.** Decisions are being captured in `docs/`; no hardware built yet.
Next steps: NFC ring-antenna sizing (turns / area / resonance cap for 13.56 MHz),
OLED selection, and adapting the ZSWatch case geometry in CAD.

## Credits & licensing

- Electronics base: [ZSWatch](https://github.com/jakkra/ZSWatch) by jakkra
  (hardware + firmware, open source — check its repo for exact license terms).
- This repo's own files: see [`LICENSE`](LICENSE).

## Note on NFC / RFID

The NFC capability is intended for legitimate use: reading, writing and emulating
*your own* tags and cards, learning the 13.56 MHz protocols, and security
self-education. Don't use it against systems or credentials you don't own or have
explicit permission to test.
