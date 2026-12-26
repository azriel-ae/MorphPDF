# MorphPDF — UI/UX Redesign v2.0 ("Paper & Ink")

Total visual redesign. Zero functional changes: every tool, handler, ID,
validation and processing pipeline works exactly as before.

## Design direction

The old UI was a "warm liquid glass" look (cream ground, blurred glass
panels, floating decorative document card, gradient washes). This redesign
replaces it with a calm, precise **document-tool aesthetic**:

- **Ground**: porcelain `#F5F4F1` + pure white surfaces
- **Structure**: 1px hairlines instead of shadows and glass blur
- **Primary action**: solid ink buttons (`#22211E`) — the "pro tool" signal
- **Accent**: one amber `#B8823C` (inherited from the logo's apricot mark),
  used only where it means something: active states, focus rings, key icons
- **Metadata**: IBM Plex Mono for file names, sizes, stats, breadcrumbs,
  badges — the "engineering instrument" character
- **Radii**: 6px controls/panels, 8px menus/dialogs (down from 5–16px chaos)
- **Elevation**: real shadows only on overlays (menus, dialogs, toasts)

## What changed per surface

| Surface | Change |
|---|---|
| Header | Solid white, hairline bottom; nav underline active indicator; white dropdowns with hairlines |
| Hero | New flat "morph diagram" visual (source sheet → arrow → output sheet) replacing the glass document mockup; eyebrow and meta in mono |
| Tool directory | Bordered hairline cells with hover-wash; category headers with mono counts |
| Feature/privacy | Typography-forward quiet sections, no peach/gradient cards |
| Workspaces (converter/pdf/excel) | Unified tool chrome: back crumb, icon tile, consistent field system (`.mp-field/.mp-label/.mp-input/.mp-select`), ink CTA, mono file rows in hairline rows, stat grid results |
| Photo editor | Same tokens: hairline toolbar, segmented controls, underline tabs, mono dimension badge |
| Toast | White surface + amber left bar (was a black block) |
| Dialog cetak | White panel, sharp radius, no glass |
| Mobile | **New bottom tab bar** (Tools/Photo/Convert/Excel, 44px+ touch targets, safe-area aware); offline banner lifts above it |
| PWA bits | iOS install modal, offline banner, offline page re-skinned; manifest + theme-color updated |
| Service worker | Cache version bumped to `v2.0.0` so installed users get the new UI |

## Engineering notes

- The three-layer styling hack (Tailwind `bg-red-600` markup + palette remap
  in `config.js` + CSS overrides) was reduced to one system: semantic classes
  in `style.css`, with `config.js` remaps kept only as a safety net.
- `syncNavActiveState()` now toggles a clean `is-active` class (visual-only).
- All JS-bound hooks preserved: `hidden`, `hidden-dropdown/visible-dropdown`,
  `is-over`, `tool-card[data-search]`, `[data-tool-group]`, `pe-*`, IDs of
  every input/button/panel.
- ~30 scattered hardcoded hexes consolidated into CSS custom properties.
- `prefers-reduced-motion` respected; focus-visible rings everywhere.

## Verified after redesign

- No console errors / page errors on any view.
- No horizontal overflow at 360, 390, 430, 768, 1024, 1280, 1440, 1920.
- End-to-end: Image Converter (real WEBP downloads), Image→PDF, Merge PDF,
  Split PDF, Compress PDF (honest "ineffective" feedback intact), PDF→Image
  (valid ZIP), CSV→Excel (valid .xlsx), Photo Editor upload/crop/print dialog,
  tool search, dropdowns, mobile menu, tab bar state sync.
