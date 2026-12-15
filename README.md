# SVG Subset Renderer

A lightweight vector graphics renderer in Python. It parses a simplified SVG file with `xml.etree.ElementTree` and rasterizes the supported shapes to a PNG using Pillow, with no external SVG library involved.

![Output](Output.png)

## How it works

```
Demo.svg → XML parsing → attribute extraction → Pillow drawing → Output.png
```

1. Reads `width` and `height` from the root `<svg>` tag and creates a white canvas of that size.
2. Loops over the child elements and reads each one's attributes (position, size, fill, stroke).
3. Converts colors (`rgb(...)`, HEX, named) into values Pillow understands.
4. Draws each shape with `ImageDraw` and saves the result.

## Supported features

| Element | Attributes |
|---|---|
| `<rect>` | `x`, `y`, `width`, `height`, `fill`, `stroke`, `stroke-width` |
| `<circle>` | `cx`, `cy`, `r`, `fill`, `stroke`, `stroke-width` |
| `<ellipse>` | `cx`, `cy`, `rx`, `ry`, `fill`, `stroke`, `stroke-width` |
| `<line>` | `x1`, `y1`, `x2`, `y2`, `stroke`, `stroke-width` |
| `<text>` | `x`, `y`, `font-size`, `fill` |

Colors: named (`orange`), HEX (`#FF6B6B`), and `rgb(80, 160, 255)`.

## Project structure

```
├── Project.py   # parser + renderer
├── Demo.svg     # sample input
├── Output.png   # sample output
└── README.md
```

## Known limitations

- Text uses `arial.ttf`, which is available on Windows by default. On Linux/macOS, point the font path to an installed `.ttf` file.
- Not supported yet: `path`, `polygon`, `polyline`, `transform`, gradients, opacity, groups (`<g>`), and unit suffixes like `px`.
- Only top-level elements are drawn (nested elements are skipped).

## Tech

Python · Pillow · ElementTree
