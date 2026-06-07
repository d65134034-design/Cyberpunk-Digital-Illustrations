# Neon Veil — Krita Cyberpunk Concept Art Portfolio

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Krita](https://img.shields.io/badge/Krita-5.x-blue.svg)](https://krita.org/)

**Artist:** Dylan Heinkel  
**Tool:** Krita 5.x (open-source digital painting)  
**Series:** Neon Veil — Cyberpunk Sci-Fi Concept Art

---

## Overview

A cyberpunk concept art series exploring a near-future megacity through the eyes of a netrunner protagonist. The work demonstrates Krita's strengths in digital painting: custom brush textures, layered color glazing, and atmospheric lighting work that takes advantage of Krita's blending engines.

The portfolio includes:

- 🎨 **Master color palette** (.gpl format, 64 swatches, organized for cyberpunk workflows)
- 🌃 **Key art composition** — "First Light" rooftop dawn scene
- 👤 **Character design turnaround** — 3-pose reference for the protagonist
- 📖 **Brush guide & workflow documentation**

---

## Repository Structure

```
portfolio-dylan-krita/
├── palettes/
│   └── neon_veil_master_palette.gpl    # 64-color palette, 8 themed groups
├── concept_sketches/
│   ├── key_art_first_light.svg         # Composition planning (pre-paint)
│   └── character_anya_turnaround.svg   # 3-pose character reference
├── README.md
└── LICENSE
```

### A Note on SVG Files

The SVG files in this portfolio represent the **composition/planning stage** that precedes the actual Krita painting. They show:

- Color blocking & value studies
- Compositional planning (rule of thirds, focal points)
- Character pose references
- Annotations for the final paint stage

The final paintings in Krita are **raster works** (.kra files, exported as PNG) that develop these compositions across 25-40 hours per piece with custom brush textures, glazing layers, and detailed rendering work. Including .kra files in this text-based portfolio repository wasn't practical — the SVG sketches show the design intent that drives the painted work.

---

## The Series: "Neon Veil"

A cyberpunk world where the boundary between organic and synthetic is dissolving. The series follows **Anya, "The Netrunner"** — a freelance hacker navigating the megacorps and underground of a sprawling, rain-soaked city.

### Visual Themes

- **Color identity:** Cyan + magenta as protagonist colors against cool desaturated city
- **Atmosphere:** Heavy fog, neon-tinted rain, dawn/dusk lighting
- **Scale contrast:** Tiny figures against vast vertical architecture
- **Light language:** Holographic ads as primary light sources, casting colored shadows

### Mood Board

| Element | Reference |
|---------|-----------|
| Architecture | Blade Runner 2049, Akira (city scale), Ghost in the Shell |
| Color palette | Cyberpunk 2077, Mute (2018 film) |
| Character design | Cyberpunk: Edgerunners, Carbon Black aesthetic |
| Atmosphere | Tokyo at night (real reference), Hong Kong night markets |

---

## Krita Workflow

### Software Setup

- **Krita 5.x** (latest stable)
- **Wacom Intuos Pro** (or similar pressure-sensitive tablet)
- **Calibrated monitor** (sRGB or wider gamut)
- **Final canvas:** Various, typically 3000-4000 pixels long edge @ 300dpi

### Layer Workflow (Painting Stage)

A typical Neon Veil painting uses ~25 layers organized as:

```
Top of layer stack:
  └ FINAL ADJUSTMENTS (curves, color grade)
  └ POST-PROCESSING (grain, chromatic aberration)
  └ ATMOSPHERIC FX
      └ Rain layer (custom brush, Linear Dodge)
      └ Fog/mist (soft brush, Multiply)
      └ Particles (small dots, Add)
  └ NEON GLOWS
      └ Magenta glow layer (Linear Dodge + 4px blur)
      └ Cyan glow layer (Linear Dodge + 4px blur)
  └ DETAIL RENDERING
      └ Highlights (Color Dodge)
      └ Reflected lights
      └ Edge highlights
  └ CHARACTER LAYERS (separate folder)
      └ Hair detail
      └ Skin tones
      └ Cybernetic implants
      └ Clothing detail
      └ Character base
  └ ENVIRONMENT MIDGROUND
  └ ENVIRONMENT BACKGROUND
      └ Distant city silhouette
      └ Sky gradient
  └ BASE COLOR BLOCK
  └ VALUE STUDY (greyscale, often hidden in final)
  └ COMPOSITION SKETCH (the SVG-equivalent)
```

### Custom Brush Presets Used

While Krita ships with excellent default brushes, the Neon Veil series uses several custom presets:

1. **"NV_Neon_Glow"** — Modified Airbrush_Pressure with HSV adjustments for saturated glow
2. **"NV_Rain_Streaks"** — Custom brush tip with directional jitter for rain
3. **"NV_Wet_Mix"** — Tweaked Wet_Mix brush with reduced wetness for controlled blending
4. **"NV_Hard_Detail"** — Pencil-like brush for fine cyberware details
5. **"NV_Atmosphere"** — Large soft brush with low opacity for fog layers

### Blending Modes Reference

| Effect | Mode | Use |
|--------|------|-----|
| Neon glow | Linear Dodge (Add) | Pure light addition |
| Soft glow | Screen | Gentler than Linear Dodge |
| Shadows | Multiply | Color-tinted shadows |
| Color grade | Color | Apply hue without changing values |
| Highlights | Color Dodge | Brightest highlights only |
| Atmospheric haze | Soft Light | Subtle color shifts |

---

## Color Palette: "Neon Veil Master"

The included `.gpl` palette organizes 64 colors into 8 themed groups:

1. **Neon Accents** — Signature glow colors (magenta, cyan, yellow)
2. **Shadows** — Deep atmospheric darks
3. **Skin Tones** — Cyberpunk-lit skin (cool + warm variants)
4. **Metals** — Gunmetal, brass, chrome
5. **Glass & Plastic** — Tinted glass, UV plastic, holographic
6. **Atmospheric FX** — Rain, smoke, sodium glow
7. **Prop Colors** — Med-tech, warning, faction colors
8. **Specialty FX** — Pure highlights for glow layers

### Loading the Palette in Krita

```
1. Open Krita
2. Settings → Resources → Open Resource Folder
3. Copy neon_veil_master_palette.gpl to the "palettes/" folder
4. Restart Krita
5. Settings → Dockers → Palette docker
6. Select "Neon Veil - Cyberpunk Master Palette" from dropdown
```

---

## Workflow Notes for Each Piece

### Key Art: "First Light"

- **Canvas:** 4096 × 6144 px @ 300dpi (portrait, magazine spread ratio)
- **Time:** ~40 hours over 3 weeks
- **Focus:** Atmospheric perspective, dawn light interaction with neon
- **Challenge:** Balance warm dawn against cool neon without muddying

### Character Design: Anya

- **Canvas per pose:** 3000 × 4000 px @ 300dpi
- **Time:** ~30 hours per pose (90 hours total turnaround)
- **Focus:** Consistent design language across angles
- **Challenge:** Reading the cybernetic implants clearly in all 3 views

---

## What This Portfolio Demonstrates

### Krita-Specific Skills

✅ **Custom brush creation** — Beyond default presets  
✅ **Layer mode mastery** — Knowing when Linear Dodge vs Screen vs Add  
✅ **Painter's workflow** — Value study → color block → detail render  
✅ **Glazing techniques** — Translucent color layers for atmosphere  
✅ **Light language** — Multiple coherent light sources with color  

### General Concept Art Skills

✅ **Composition planning** — Rule of thirds, focal points, leading lines  
✅ **Color theory** — Restricted palette with deliberate accent contrast  
✅ **Character design language** — Silhouette readability across poses  
✅ **World-building consistency** — Same visual rules across all pieces  
✅ **Production-ready output** — Layered, exportable for printing/digital use  

---

## Why Krita?

For digital painting, Krita has specific advantages:

| Feature | Krita | Photoshop | Procreate |
|---------|-------|-----------|-----------|
| Cost | Free | $$$ subscription | One-time iPad |
| Brush engine | Excellent (multi-engine) | Excellent | Excellent |
| Animation | Yes (timeline) | Limited | Limited |
| Color management | Wide gamut, LUTs | Yes | Limited |
| Pop-up palette | Yes (great for tablets) | No | N/A |
| Open file format | .kra (open) | .psd (open spec) | .procreate |
| Platform | Linux/Mac/Win/Android | Mac/Win | iPad only |
| Best for | Digital painting, comics | All-around | iPad tablet painting |

Krita is purpose-built for digital painters. Its brush engines (Pixel, Color Smudge, Filter, Sketch, Particle, etc.) give unmatched flexibility for creating textured, painterly work.

---

## License

The artwork, palettes, and documentation are licensed under **Creative Commons Attribution-ShareAlike 4.0** (CC BY-SA 4.0) — see [LICENSE](LICENSE).

You are free to:
- ✅ Share — copy and redistribute
- ✅ Adapt — remix, transform, build upon

Under these terms:
- 📝 **Attribution** — Credit Dylan Heinkel
- 🔄 **ShareAlike** — Distribute derivatives under same license

---

**Dylan Heinkel**  
*Concept Artist & Digital Painter*
