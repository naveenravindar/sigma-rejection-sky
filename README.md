# Sigma Rejection Breakdown Sky

**[Open the interactive maps](https://naveenravindar.github.io/sigma-rejection-sky/)**

All-sky maps of when pixel rejection (sigma clipping) stops removing satellite trails, if SpaceX's proposed 1,000,000 orbital data centers are launched. The maps are for a dark site at about 31.5° N, through a November and a June night.

- **Part 1:** the constellation size at which 5-minute subs stop rejecting cleanly, across the sky.
- **Part 2:** with 1M satellites, the longest sub length that still rejects cleanly, and the depth it costs. Depth is shown for a 102 mm f/7 refractor and as a worst case for any scope.

## Method in brief

Trails arrive at a fixed rate per unit of sky, so the chance that a given pixel is hit in one sub grows with sub length. Adding more subs doesn't change it. A per-pixel Monte Carlo finds the hit fraction at which winsorized and classic sigma clipping start leaking trails into the stack. A satellite-shell model (filed shells, Earth's shadow, dawn-dusk sun-synchronous planes, resolved 30 × 75 m panels) gives the hit fraction for every direction and time. The sky model is Bortle 1 with twilight glow and airmass.

The page lists its assumptions. It is a model, not an observation; the shell split, brightness and dawn-dusk spread are assumptions.

## Files

- `index.html`: the page (no build step)
- `skydata.json`: precomputed sky grids (alt-az, every 30 min)
- `pstar_table.json`: rejection breakdown thresholds from the Monte Carlo
