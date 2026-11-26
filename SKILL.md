---
name: rawtherapee-auto-develop
description: >-
  Scene-aware RAW photo development using RawTherapee CLI and a reusable
  Auto-Levels base profile. Use when the user asks to develop, auto-level,
  color/tone-adjust, or convert RAW photos (.ARW, .CR2, .CR3, .NEF, .DNG, etc.)
  to PNG or JPEG with RawTherapee.
---

# RawTherapee Scene-Aware Auto-Develop

Use this workflow to mimic scene-aware "AI Auto" RAW development by pairing
`rawtherapee-cli` with visual inspection of a fast preview before rendering the
full-resolution output.

## Prerequisites

- **CLI binary**: Prefer Flatpak RawTherapee (`flatpak run --command=rawtherapee-cli com.rawtherapee.RawTherapee`, v5.13+) so newer camera bodies (such as Sony `ILCE-7RM6`) are supported. Fall back to system `rawtherapee-cli` only if Flatpak is unavailable.
- **Base profile**: `~/.config/RawTherapee/profiles/Auto-Levels.pp3` (or [resources/Auto-Levels.pp3](./resources/Auto-Levels.pp3) if not installed in `~/.config/RawTherapee/profiles/`; enables `Auto=true`, `Clip=0.002`, `FilmLike` tone curve, `Contrast=10`, `Saturation=10`, `Black=100`).

## Workflow

### 1. Render a Fast Baseline Preview
Export a quick JPEG preview using the base profile:

```bash
flatpak run --command=rawtherapee-cli com.rawtherapee.RawTherapee \
  -o /tmp/rt_preview.jpg -j70 -d \
  -p ~/.config/RawTherapee/profiles/Auto-Levels.pp3 \
  -Y -c "<INPUT_RAW>"
```

### 2. Inspect the Preview Visually
Call `read_file` on `/tmp/rt_preview.jpg` to evaluate the scene:
- Lighting balance (underexposed, overexposed, backlit, high-contrast, low-key/night, snow/bright sky)
- Highlight clipping, shadow detail, black point, and color saturation (especially skin tones)

### 3. Create a Per-Image Override (If Needed)
If the baseline preview needs adjustment, write `/tmp/rt_override.pp3` with only the sections/keys to override on top of `Auto-Levels.pp3`. Common scene presets:

- **Backlit / dark subject**:
  ```ini
  [Exposure]
  Compensation=0.4
  HighlightCompr=45
  ShadowCompr=65
  ```
- **Bright sky / snow / clipped highlights**:
  ```ini
  [Exposure]
  Clip=0.001
  Compensation=-0.25
  HighlightCompr=70
  ```
- **Low-key / night / moody (prevent over-brightening)**:
  ```ini
  [Exposure]
  Auto=false
  Compensation=0
  Black=150
  ShadowCompr=30
  ```
- **Flat / hazy scene**:
  ```ini
  [Exposure]
  Contrast=18
  Saturation=15
  Black=150
  ```
- **Portrait / skin tones**:
  ```ini
  [Exposure]
  Saturation=5
  CurveMode=SatAndValueBlending
  ```

### 4. Export Final Output & Verify
Render the full-resolution PNG (add `-b16` before `-c` for 16-bit PNG, or omit `-n` and use `-j95` for JPEG), layering `/tmp/rt_override.pp3` if created:

```bash
flatpak run --command=rawtherapee-cli com.rawtherapee.RawTherapee \
  -o "<OUTPUT_PNG>" -d \
  -p ~/.config/RawTherapee/profiles/Auto-Levels.pp3 \
  -p /tmp/rt_override.pp3 \
  -n -Y -c "<INPUT_RAW>"
```

Then verify the output file (`ls -lh` / `file`) and remove `/tmp/rt_preview.jpg` and `/tmp/rt_override.pp3`.
