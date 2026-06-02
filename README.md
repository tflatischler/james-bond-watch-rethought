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

## Concept renders

Early text-to-image concept renders (prompts in
[`vision/image-prompts.md`](vision/image-prompts.md)). These are illustrative
concept art, not CAD-accurate.

![Hero render of the watch — CNC aluminium body, round OLED face](vision/renders/watch_3_4.png)

*Three-quarter hero render.*

![Cutaway slice render showing the internal layer stack](vision/renders/watch_slice.png)

*Slice / cutaway view: cover glass, OLED, NFC ring antenna, ferrite, PCB,
battery, caseback.*

## Repository structure

```
.
├── README.md                  # this file
├── LICENSE
├── ROADMAP.md                 # phased plan, ordered by dependency
├── TODO.md                    # master task checklist
├── docs/
│   ├── display-selection.md   # round OLED candidates vs. ZSWatch guidelines
│   ├── hardware-design.md     # design decisions, BOM, antenna notes
│   ├── nfc-antenna.md         # 13.56 MHz ring-antenna sizing
│   └── references.md          # links to the ZSWatch upstream + key parts
└── vision/
    ├── image-prompts.md       # text-to-image prompts for concept renders
    └── renders/               # concept renders (watch_3_4.png, watch_slice.png)
```

## Status

**Design phase.** Concept, design decisions, renders and a first-pass NFC antenna
sizing are done; no hardware built yet. The plan is tracked in
[`ROADMAP.md`](ROADMAP.md) and the task list in [`TODO.md`](TODO.md).

The first blocker to clear: **selecting the OLED panel** — it gates the antenna
turn count, the case geometry, and the firmware display path.

## Contributions Welcome

The project is currently in **Phase 0 — Concept & Documentation**.

At this stage, contributions are focused on refining ideas, reviewing concepts, improving documentation, proposing features, discussing technical feasibility, and helping shape the overall direction of the project.

Contributors with experience in any of the following areas are especially welcome:

* Embedded systems and wearable technology
* Hardware design and electronics
* NFC, RFID, and wireless communication
* Industrial and product design
* User interface and user experience design
* Documentation and technical writing
* Open-source project planning

If you would like to contribute, share ideas, or discuss the project, please open an issue or contact the project creator directly.

**Contact:** t.flatischler@icloud.com

All constructive feedback, suggestions, and contributions are appreciated.

## Credits & licensing

- Electronics base: **ZSWatch** — upstream [ZSWatch/ZSWatch](https://github.com/ZSWatch/ZSWatch),
  created by [jakkra](https://github.com/jakkra/ZSWatch). Licensed **GPL-3.0**.
- Hardware (KiCad) lives in separate repos: [Watch-HW](https://github.com/ZSWatch/Watch-HW),
  [Extension-HW](https://github.com/ZSWatch/Extension-HW), and others —
  see [`docs/references.md`](docs/references.md) for the full list.
- This repo's own files: see [`LICENSE`](LICENSE). Note: a distributed
  derivative of ZSWatch generally needs to stay GPL-3.0.
- Full upstream link collection: [`docs/references.md`](docs/references.md).

## Note on NFC / RFID

The NFC capability is intended for legitimate use: reading, writing and emulating
*your own* tags and cards, learning the 13.56 MHz protocols, and security
self-education. Don't use it against systems or credentials you don't own or have
explicit permission to test.

## ⚠️ Disclaimer ⚠️

This project is an unofficial fan-made concept inspired by the design language, gadgets, and themes featured in various James Bond films, video games, and related media. It is intended solely as a creative and educational project.

This project is not affiliated with, endorsed by, sponsored by, or associated with EON Productions, Metro-Goldwyn-Mayer (MGM), Amazon MGM Studios, Ian Fleming Publications, or any other rights holders of the James Bond franchise.

The project was conceived and designed by Tim Flatischler and developed with the assistance of Claude Opus 4.6, an artificial intelligence model created by Anthropic.

"James Bond", "007", and all related names, characters, trademarks, and copyrighted elements are the property of their respective owners. All rights are reserved by those owners.

