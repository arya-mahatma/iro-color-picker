# 色 Iro Color Picker — Three Ways to Pick a Color

An interactive, single-file color picker exploring three color systems side by side — one American, two Japanese — that each describe the same color space in a completely different way: the **Practical Color Co-ordinate System (PCCS)**, **Kobayashi's Color Image Scale**, and the **Munsell color system** both of them grew from.

"Iro" (色) is simply Japanese for "color." No build step, no dependencies to install — it's one HTML file with everything inlined.

## [Live Demo](#) — replace this link with your GitHub Pages URL once deployed

## What's inside

### Hue × Tone Grid (PCCS)
24 hues across 12 named tones (vivid, pale, dull, grayish, and so on), plus an achromatic gray scale. Click any swatch for its PCCS-style notation, hex code, and the mood each tone carries.

Includes a **palette generator** built on PCCS's own method for building color schemes — choose a Tone Relationship (Similar / Contrasting) and a Hue Relationship (Similar / Contrasting / Complementary), and it generates a 5-color palette outward from whatever you've selected.

### Image Scale (Kobayashi)
A simplified version of Shigenobu Kobayashi's 1966 Color Image Scale. Drag or click anywhere on the warm↔cool / hard↔soft pad for a continuously blended color, or click a word (Pretty, Dynamic, Elegant, Rustic, Sharp, and more) to jump to a curated preset.

Its **palette generator** holds the current position's "feel" fixed and spreads it evenly across the hue wheel (3, 5, or 7 colors) — Kobayashi's own technique for expressing one mood across many hues.

### Munsell System
The 1905 American root both systems above grew from. A clickable/draggable **hue wheel** plus Value and Chroma sliders place a color in Munsell's original 3D color space and show its proper notation (e.g. `5R 5/14`).

Its **palette generator** computes classic color-wheel harmonies (Analogous, Complementary, Triadic, Monochrome) directly on Munsell's 40-step hue circle.

## Shared features across all three tabs
- **Type in a hex code** — every tab has a `#RRGGBB` input box that jumps to the closest matching color the system can represent
- **Click any hex value to copy it** to your clipboard
- Every palette generator **auto-refreshes** as you change your selection, so nothing ever goes stale
- Responsive down to mobile

## Running locally

No installation needed — just open the file in a browser:

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

## Deploying to GitHub Pages

1. Push this repo to GitHub (make sure the picker file is named `index.html`)
2. Go to **Settings → Pages**
3. Under **Build and deployment → Source**, choose **Deploy from a branch**
4. Branch: `main`, folder: `/ (root)` → **Save**
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

## A note on accuracy

Hue positions and tone values here are a practical on-screen approximation for exploring these systems, not official Munsell/PCCS colorimetric notation. A few real details worth knowing:

- PCCS was adopted as Japan's official national color standard in 1958.
- PCCS deliberately treats every hue's tone plane as the same schematic shape, even though real chroma and lightness peak at very different points for different hues (yellow peaks high, purple peaks low) — this app follows that same simplification, on purpose.
- Kobayashi's scale started from Munsell's hues too, but dropped lightness and chroma entirely in favor of two purely psychological axes: warm↔cool and hard↔soft.

## Credits

- Concept inspired by Color Nerd's video ["What Japan Did With Munsell That the West Didn't"](https://www.youtube.com/live/IkMsZ5YFEyo)
- PCCS developed by the Japan Color Research Institute (1964)
- Color Image Scale developed by Shigenobu Kobayashi at the Nippon Color & Design Research Institute (1966)
- Munsell color system developed by Albert H. Munsell (1905)

## License

MIT — see [LICENSE](LICENSE).
