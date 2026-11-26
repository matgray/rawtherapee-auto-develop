# rawtherapee-auto-develop

A reusable [RawTherapee](https://www.rawtherapee.com/) `Auto-Levels.pp3` base profile and [Google Antigravity (`agy`)](https://antigravity.google/) skill for scene-aware RAW photo development.

## What's Included

- `SKILL.md` — Antigravity skill that renders a fast JPEG preview, visually inspects the scene (backlit, bright sky/snow, low-key, portrait, flat/hazy), generates a tailored per-image `.pp3` override, and exports a full-resolution PNG/JPEG.
- `resources/Auto-Levels.pp3` — Reusable RawTherapee partial profile combining `Auto=true` (`Clip=0.002`) with a `FilmLike` S-curve, black point, contrast, and saturation.

## Setup

1. **Install RawTherapee** (Flatpak v5.13+ recommended for newer camera support):
   ```bash
   flatpak install flathub com.rawtherapee.RawTherapee
   ```
2. **Install the RawTherapee profile:**
   ```bash
   mkdir -p ~/.config/RawTherapee/profiles
   cp resources/Auto-Levels.pp3 ~/.config/RawTherapee/profiles/
   ```
3. **Install the Antigravity skill:**
   ```bash
   mkdir -p ~/.gemini/config/skills/rawtherapee-auto-develop
   cp -r SKILL.md resources ~/.gemini/config/skills/rawtherapee-auto-develop/
   ```

## Standalone CLI Usage (without `agy`)

```bash
flatpak run --command=rawtherapee-cli com.rawtherapee.RawTherapee \
  -o output.png -d \
  -p ~/.config/RawTherapee/profiles/Auto-Levels.pp3 \
  -n -Y -c input.ARW
```
