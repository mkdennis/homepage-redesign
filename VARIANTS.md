# Key Actions on Homepage — Prototype Variants

Switcher lives bottom-right (the dark "Variant N" pill). State is a single
`data-variant` attribute on `<main id="main">`; CSS keys off it to control where
the seller-performance metrics live and how they render. Deep-link any variant
with a hash, e.g. `index.html#4`. The sidebar collapse is independent: `#collapsed`.
Variant 1 (tiles) is the default. Legacy letter hashes still resolve: `#3a`→1,
`#3b`→4, `#3c`→5, `#v2`→3.

| Variant | Switcher label | Metrics placement | Metrics rendering |
|---------|----------------|-------------------|-------------------|
| **1**   | Tiles + status icon | Separate section, **no** grey fill; each metric outlined in light-gray (`#ddd`) | 2×2 grid of tiles: label + ✓/! status icon, big value, thin bar (coaching copy → hover tooltip) |
| **2**   | Metrics in bio card (original) | Inside the beige (`#f6f3eb`) bio card | Stacked (label → value → bar → note) |
| **3**   | Metrics in grey section | Separate section below the bio card, grey `#F3F3F3` card | Stacked |
| **4**   | Radial rings | Same outlined treatment as Variant 1 | 2×2 grid of donut rings: value in center, fill = value, color = health |
| **5**   | Accent cells | Same outlined treatment as Variant 1 | 2×2 grid: colored 4px left accent (green/orange) + label + value + status word |

## Notes / history
- V1 was originally "current homepage"; later the metrics were moved into a grey
  section. On **2026-06-29** the user re-mapped: V1 = metrics in beige bio card
  (original), V2 = metrics in grey section.
- On **2026-06-30** the switcher was renumbered into a flat 1–5 sequence with the
  tiles layout promoted to default: **1 = tiles (was 3a), 2 = bio card (was 1),
  3 = grey section (was 2), 4 = rings (was 3b), 5 = accent cells (was 3c).** The
  "Compact metrics" group divider was dropped since the compact grids (1/4/5) are
  no longer contiguous.
- The compact grids (1/4/5) drop the grey section fill and outline each metric
  cell with a light-gray stroke.
- A "Variant 2 = Key Actions layout" (Figma node `4111-4890`) placeholder was
  **removed** from the switcher when V2 was re-assigned to the grey-metrics layout.
  Pull it back in as its own variant once Figma access is available
  (file `GLw4SW9GOU1Tx5290KPtN1`, currently blocked by MCP rate limit).

## Implementation
- One homepage in the DOM; no page duplication. The stacked metrics exist twice
  (inline copy in `.welcome`, and `.metrics--stack` in `.metrics-card`); the three
  compact grids live in `.metrics-card`. CSS shows the right one per variant.
- Switcher markup/logic: `.proto` block + inline `<script>` at the bottom of `index.html`.
