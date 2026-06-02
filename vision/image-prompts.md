# Concept Render Prompts

Text-to-image prompts for generating concept renders (e.g. DALL-E). Written in
English for best results. Generated images go in `renders/`.

**Caveats:** an image model produces *concept art*, not CAD-accurate sections —
the cutaway layer order will be illustrative, not millimetre-accurate. Embedded
text/labels usually render poorly; add labels afterwards. Brand names (Omega,
Bond) are intentionally avoided ("tactical dive watch" gives the same look without
tripping content filters).

For a CAD-accurate section later, screenshot a Fusion section view and run it
through an image-to-image tool instead of text-to-image.

---

## Prompt 1 — Hero render

```
Photorealistic studio product render of a custom-built rugged smartwatch,
CNC-machined brushed aluminum body with a knurled rotating bezel, tactical
dive-watch aesthetic, dark gunmetal anodized finish. Round AMOLED display on
the front showing a minimalist watch face with glowing teal accents. Knurled
crown and two side push-buttons, a small recessed LED flashlight at the
12 o'clock edge. Black textured rubber strap. Three-quarter top-down angle,
dramatic studio lighting with soft reflections on the metal, dark charcoal
gradient background, shallow depth of field, ultra-detailed, 4K, premium
industrial design, octane render.
```

## Prompt 2 — Slice / cutaway view

```
Technical cutaway cross-section render of the same rugged CNC aluminum
smartwatch, sliced vertically to reveal its internal layer stack. From top to
bottom: a sapphire cover glass, a round AMOLED display panel, a thin copper
NFC ring antenna coiled around the display edge, a dark ferrite shielding
layer, a green circular printed circuit board with small black microchips and
components, a flat cylindrical lithium-polymer battery, and a solid aluminum
caseback. A small LED visible near the rim. Clean engineering visualization
style, layers slightly separated for clarity, neutral studio lighting, light
grey background, isometric angle, ultra-detailed, CAD-style product
illustration.
```

## Tuning tips

- Cutaway too "exploded"? Replace *layers slightly separated* with
  *tightly stacked, solid cross-section*.
- Render too clean/artificial? Add *with subtle machining marks and
  micro-scratches* for realism.
