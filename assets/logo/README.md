# Celadon / Soft Facets

Original vector reconstruction of the selected concept. Three solid ceramic pieces, curved transparent seams, rounded vessel proportions. All logo files are standalone SVG paths; no fonts or raster data required.

## Choose by background

| File | Use |
| --- | --- |
| `celadon-light.svg` | White, ivory, and similarly light surfaces |
| `celadon-dark.svg` | Dark charcoal and forest surfaces |
| `celadon-mono-dark.svg` | Single dark ink on light backgrounds |
| `celadon-mono-light.svg` | Single light ink on dark backgrounds |
| `favicon.svg` | Browser favicon; follows system color scheme |
| `favicon.ico` | Legacy fallback, fixed ivory background |
| `favicon-light.svg`, `favicon-dark.svg` | Explicit favicon palettes with fixed backgrounds |

The logo backgrounds and seams are transparent. Favicon variants include a background tile and slightly wider seams for small sizes. PNG exports include 1024px marks and 16/32/48/180/192/512px icons.

Each colored piece exceeds a practical 3:1 contrast target against its tested backgrounds: white and #F4F3EA for light mode; #17251E and #202124 for dark mode. Exact colors and measured ratios are in palette.json. This is a visibility target, not a claim that logos require WCAG contrast. On arbitrary medium-tone colors or photos, use a favicon-style background tile. Distinct fills are separated by transparent seams; the 3:1 measurement is against the background, not between fills.

For website logos, explicitly select the palette based on the actual surface. System dark mode alone cannot identify the background of every component.

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/favicon-light-180.png">
```

preview.png shows the exact SVG geometry and actual-size favicon samples. The wordmark remains a separate future typography decision; this package contains the symbol.
