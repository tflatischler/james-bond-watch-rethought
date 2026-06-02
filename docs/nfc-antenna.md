# NFC Ring Antenna — First-Pass Sizing

Sizing notes for the 13.56 MHz NFC ring antenna routed around the OLED, driven by
the **ST25R3916**. These are **first-pass estimates** to start from, not final
values — see the tuning caveats at the bottom.

## Geometry assumptions

- Antenna sits as a ring around the ~32 mm OLED.
- Coil outer diameter `d_out ≈ 34 mm`, PCB trace+gap pitch ≈ 0.6 mm.
- Front-mounted, with a ferrite shield between coil and the PCB ground plane.

## Inductance formula

Modified Wheeler approximation for a round planar coil:

```
L = 2.34 · μ0 · N² · d_avg / (1 + 2.75·ρ)

  d_avg = (d_out + d_in) / 2
  ρ     = (d_out − d_in) / (d_out + d_in)
  μ0    = 4π × 10⁻⁷ H/m
```

Resonance capacitor for a target frequency `f`:

```
C = 1 / ( (2π f)² · L )      with f = 13.56 MHz
```

## Bare-coil estimates

| Turns N | ~d_in | d_avg | L (est.) | Resonance C @ 13.56 MHz |
|--------:|------:|------:|---------:|------------------------:|
| 3 | ~30.4 mm | ~32.2 mm | ~0.74 µH | ~180 pF |
| 4 | ~29.0 mm | ~31.5 mm | ~1.20 µH | ~115 pF |

**3 turns is the recommended starting point** — lower inductance is generally
easier to match on the ST25R3916.

## Ferrite correction (3 turns)

A ferrite backing increases inductance (and usefully raises Q + shields the metal
case). The exact rise depends on the ferrite's permeability, thickness and
coverage; expect roughly **+20 % to +50 %**. So plan the resonance cap *lower*
than the bare value:

| Assumed L rise | L (with ferrite) | Resonance C @ 13.56 MHz |
|---------------:|-----------------:|------------------------:|
| +20 % | ~0.89 µH | ~155 pF |
| +35 % | ~1.00 µH | ~138 pF |
| +50 % | ~1.11 µH | ~124 pF |

Practical takeaway: with the ferrite in place, budget for **~125–155 pF** of
total resonance capacitance for the 3-turn coil (vs ~180 pF bare), then trim by
measurement. The nearby aluminium body pulls in the opposite direction (lowers L,
damps Q), so the real value lands somewhere in this band and must be measured.

## Reality check: the ST25R3916 doesn't use simple LC resonance

The numbers above estimate the coil and its naive self-resonance. The ST25R3916
drives a **differential matching network** — the coil is one element in a network
that transforms the antenna impedance to the IC's target differential load and
sets the bandwidth/Q. The actual capacitor values come from ST's RF-matching
procedure, **application note AN5990** ("RF matching for ST25R products") and
ST's matching spreadsheets/tools.

Helpful for this build specifically: the ST25R3916 has **Automatic Antenna
Tuning (AAT)** — an on-chip tunable capacitor bank that compensates detuning at
runtime (e.g. from the metal case or a hand near the antenna). That's a real
advantage for a metal-bodied watch.

## Tuning checklist (AN5990 workflow)

1. Fix the target: mode (reader / card emulation), antenna size, desired Q
   (typically ~20–35 for enough data bandwidth).
2. Measure the **bare antenna** L and series resistance R at 13.56 MHz (VNA or
   impedance analyzer).
3. Design the **EMC / low-pass filter** stage (L0, C0) — sets global resonance
   and filters harmonics.
4. Compute the **matching caps** (series + parallel) to hit the IC's target
   differential impedance per AN5990.
5. If Q is too high, add a **damping resistor**; let AAT cover residual detuning.
6. Build, measure on the IC's antenna pins with a VNA, **iterate** the caps.
7. Verify field strength, load modulation, and EMC.

> Without a VNA this is guesswork. If you don't have one, the WatchDK + ST's
> reference matching for a similar coil is the safer starting point.

## TODO

- [ ] Decide final turn count once OLED outer diameter is fixed.
- [ ] Pick a specific ferrite sheet (µ, thickness) and re-estimate L.
- [ ] Run the AN5990 matching with measured L/R; record final cap values here.
