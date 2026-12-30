---
name: linux-app-icon-designer
description: Design, critique, specify, and package Linux desktop app icons and logos following official Human Interface Guidelines for GNOME (Adwaita), KDE Plasma (Breeze), elementary OS, and Ubuntu (Yaru/Suru), plus the freedesktop.org Icon Theme Specification. Use when creating, reviewing, or exporting Linux app icons, SVG assets, symbolic icons, hicolor directories, Meson/CMake install rules, or Flathub/AppStream icon metadata.
license: Apache-2.0
metadata:
  author: "shrey457"
  version: "1.0.0"
---
# Linux App Icon Designer

Guide the design, SVG construction, critique, and freedesktop.org packaging of Linux desktop application icons across GNOME, KDE Plasma, elementary OS, and Ubuntu.

## When to Use

- The user asks to design, review, or generate a Linux app icon, logo, or symbolic icon.
- The user wants SVG specs, palettes, grids, or checklists tailored to GNOME (Adwaita), KDE Plasma (Breeze), elementary OS, or Ubuntu (Yaru/Suru).
- The user needs freedesktop.org `hicolor` directory layouts, Meson/CMake install snippets, or `.desktop` file icon entries.

## Step 1: Identify Target Environment

Ask or infer which desktop environment the icon targets. If the app is cross-desktop (for example, distributed via Flathub), default to **GNOME Adwaita 128x128 scalable SVG** paired with a **16x16 symbolic SVG**, because it renders cleanly on GNOME, KDE, XFCE, and Cinnamon without breaking aspect ratios.

## Step 2: Apply Desktop-Specific Design Rules

### GNOME (Adwaita)
References:
- App Icons HIG: https://developer.gnome.org/hig/guidelines/app-icons.html
- UI / Symbolic Icons HIG: https://developer.gnome.org/hig/guidelines/ui-icons.html

- **Metaphor**: Use a direct physical object, an analog counterpart, or a clear domain symbol. Avoid unrelated characters, mascots, or text logos.
- **Canvas & Grid**: Define full-color app icons at `128x128px` on a `2px` grid. Avoid extreme narrow or wide aspect ratios, and align the bottom edge to the template baseline.
- **Perspective & Depth**: Combine a "top" surface with a darker shaded "front" profile at the bottom, typically no taller than 2 detail units (`4px` nominal).
- **Material & Lighting**: Light comes straight down from above. Keep flat surfaces solid and reserve gradients for curved surfaces. Use skeuomorphic textures (wood, metal, glass) sparingly.
- **Shadows**: Do not draw outer drop shadows outside the silhouette; GNOME Shell renders them programmatically. Use subtle internal shadows only when needed for contrast.
- **Symbolic & Nightly Variants**: Pair every full-color icon with a monochrome `16x16px` symbolic icon (`2px` strokes, orthogonal view, no perspective, avoids `1px` strokes) drawn in the same SVG template. Use GNOME App Icon Preview to export both variants and generate a nightly variant automatically.

### elementary OS
References:
- Iconography HIG: https://docs.elementary.io/hig/reference/iconography
- Packaging Icons: https://docs.elementary.io/develop/writing-apps/our-first-app/icons
- Brand Palette: https://elementary.io/brand

- **Shape**: Use a distinctive silhouette matching the metaphor rather than placing a shape inside a generic circle or square.
- **Pixel-Fitting (6 Mandatory Sizes)**: Do not resize one SVG across sizes. Provide 6 individually hinted SVGs: `16.svg`, `24.svg`, `32.svg`, `48.svg`, `64.svg`, and `128.svg`.
- **Composition**: Align every size to its baseline (bottom), mean line height (vertical center), and x-height (overall height).
- **Outlines & Contrast**: Apply a `1px` outer stroke at every size, colored ~30% darker than the primary fill and set semi-transparent so it stays legible on light and dark backgrounds. Add a `1px` inner edge highlight.
- **Pictogram Shadows**: Duplicate internal glyphs in solid black at 15% opacity shifted `1px` down below the glyph, plus an optional copy with a `1px` black stroke at 7% opacity.
- **Color Palette (elementary Brand Palette)**:
  - Strawberry: `#c6262e` (500) / `#ff8c82` (100) / `#7a0000` (900)
  - Orange: `#f37329` (500) / `#ffc27d` (100) / `#a62100` (900)
  - Banana: `#f9c440` (500) / `#fff394` (100) / `#ad5f00` (900)
  - Lime: `#68b723` (500) / `#d1ff82` (100) / `#206b00` (900)
  - Mint: `#28bca3` (500) / `#89ffdd` (100) / `#007367` (900)
  - Blueberry: `#3689e6` (500) / `#8cd5ff` (100) / `#002e99` (900)
  - Grape: `#a56de2` (500) / `#e4c6fa` (100) / `#452981` (900)
  - Bubblegum: `#de3e80` (500) / `#fe9ab8` (100) / `#910e38` (900)
  - Latte: `#cfa25e` (500) / `#efdfc4` (100) / `#804b00` (900)
  - Cocoa: `#715344` (500) / `#a3907c` (100) / `#3d211b` (900)
  - Silver: `#abacae` (500) / `#fafafa` (100) / `#555761` (900)
  - Slate: `#485a6c` (500) / `#95a3ab` (100) / `#0e141f` (900)
  - Black: `#333333` (500) / `#666666` (100) / `#000000` (900)
- **Materials**: Add gloss only for reflective surfaces (glass, plastic), never matte surfaces (paper).

### Ubuntu (Yaru / Suru)
Reference:
- Yaru Icon Creation Wiki: https://github.com/ubuntu/yaru/wiki/%234-Help-for-creating-yaru-icons

- **Baseplate Shapes**: Build icons on one of four standard backplates: circle, square, portrait oblong, or landscape oblong.
- **Golden Rule**: Reuse existing baseplates, drop shadows, highlights, and common props (such as pencils or documents) from existing Yaru SVGs rather than drawing from scratch.
- **Gradients & Palette**: Keep gradients subtle by pairing two adjacent shades from the same column in the Suru palette. Use warm Suru greys or cooler device greys as needed.
- **Geometry Editing**: To resize a backplate, move corner nodes on the pixel grid (preserving corner radii) rather than scaling the shape. Reposition the pale top-edge highlight and dark bottom-edge lowlight precisely onto the baseplate.

### KDE Plasma (Breeze)
Reference:
- Breeze Icons Docs: https://develop.kde.org/frameworks/breeze-icons/

- **Standard**: Strictly follow the freedesktop.org Icon Theme Specification so icons theme consistently across Plasma and KDE Frameworks.
- **Style**: Keep vector geometry clean with deliberate spacing. Use color to highlight primary functions and maintain clear hierarchy.
- **Licensing & Tooling**: Breeze icons are licensed under GNU LGPL v3+. Align shapes to the pixel grid, optimize SVGs before shipping, and inspect both full-color and monochrome action variants in Plasma SDK Icon Explorer.

## Step 3: Package Using freedesktop.org Layout

Reference:
- freedesktop.org Icon Theme Specification: https://specifications.freedesktop.org/icon-theme/latest

Install icons under the `hicolor` fallback theme using your reverse-DNS App ID (e.g., `com.example.App`):

- **Scalable + Symbolic (GNOME / KDE / Flathub)**:
  - `data/icons/hicolor/scalable/apps/com.example.App.svg`
  - `data/icons/hicolor/symbolic/apps/com.example.App-symbolic.svg`
- **Multi-Size Pixel-Fitted (elementary OS)**:
  - `data/icons/hicolor/{16x16,24x24,32x32,48x48,64x64,128x128}@2/apps/com.example.App.svg`
- **Desktop Entry**: Set `Icon=com.example.App` (omit file extension and path) in `com.example.App.desktop`.

### Meson Snippet

```meson
icon_sizes = ['16', '24', '32', '48', '64', '128']
foreach i : icon_sizes
  install_data(
    'data' / i + '.svg',
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / i + 'x' + i + '@2' / 'apps',
    rename: meson.project_name() + '.svg',
  )
endforeach
```

Refresh the local icon cache after installation:

```bash
sudo update-icon-caches /usr/share/icons/*
```

## Gotchas

- Never embed raster PNGs inside an SVG wrapper; draw pure vector paths aligned to the grid.
- Never bake OS-rendered outer drop shadows into GNOME app icons; they double up in GNOME Shell.
- Never scale a `128px` SVG down blindly for elementary OS `16px` or `24px` slots; details blur into mud.
- Always include a monochrome `-symbolic` icon so the app displays cleanly in high-contrast themes and top-bar indicators.