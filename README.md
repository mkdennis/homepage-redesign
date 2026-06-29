# 1stDibs Seller Homepage Redesign — Prototype

A static, browser-runnable prototype of the 1stDibs **seller "Home" dashboard**
("Key Actions on Homepage"). Built with plain HTML + CSS using the
[1stDibs Seller Design System](https://github.com/mkdennis/1stdibs-seller-design-system)
tokens (colors, spacing, Proxima Nova / Cardinal Classic type) and design-to-code
output from Figma.

## Run it

No build step — it's static. Serve the folder and open it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

(Opening `index.html` directly via `file://` also works; a server just keeps
relative asset paths and fonts happy.)

## Prototype variants

A floating **variant switcher** (bottom-right pill) flips the seller-performance
metrics module between layouts. Deep-link any variant with a URL hash:

| Hash | Variant | Metrics treatment |
|------|---------|-------------------|
| `#1`  | Variant 1  | Metrics inside the beige bio card (original) |
| `#2`  | Variant 2  | Metrics in a separate grey `#F3F3F3` section |
| `#3a` | Variant 3a | Compact 2×2 grid — tiles + status icon |
| `#3b` | Variant 3b | Compact 2×2 grid — radial rings |
| `#3c` | Variant 3c | Compact 2×2 grid — accent cells |

`#collapsed` opens with the side navigation collapsed to its icon rail.

See [`VARIANTS.md`](./VARIANTS.md) for the full mapping and implementation notes.

## Structure

```
index.html     # the page + variant-switcher script
styles.css     # all styles (design tokens at top)
assets/        # icons (SVG), seller/listing imagery, product photos
VARIANTS.md    # variant catalog + history
```

## Notes

- Product imagery is sourced from 1stdibs.com listings for realism in the
  mockup; replace with owned/licensed assets before any external use.
- Proprietary faces (Proxima Nova, Cardinal Classic Short) fall back to
  Montserrat / Playfair Display via Google Fonts when unavailable.
