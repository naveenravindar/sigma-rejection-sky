# Sigma Rejection Breakdown Sky

**[Open the interactive maps](https://naveenravindar.github.io/sigma-rejection-sky/)** · **[Vera Rubin Observatory version](https://naveenravindar.github.io/sigma-rejection-sky/rubin/)**

All-sky maps of when pixel rejection (sigma clipping) stops removing satellite trails, if SpaceX's proposed 1,000,000 orbital data centers are launched. The maps are for a dark site at about 31.5° N, through the nights of the solstices and equinoxes (Dec 21, Mar 20, Jun 21, Sep 22). Dec 21 is the worst case there.

- **Part 1:** the constellation size at which 5-minute subs stop rejecting cleanly, across the sky.
- **Part 2:** with 1M satellites, the longest sub length that still rejects cleanly, and the depth it costs. Depth is shown for a 102 mm f/7 refractor and as a worst case for any scope.

The **Rubin page** applies the same satellite model at Cerro Pachón (30° S, right at the 30° shells' densest latitude). Rubin finds transients by subtracting a template from single 30-second visits, so trails are masked rather than rejected. The page maps trails per visit, the share of the focal plane masked, and the chance a near-Earth object loses the detections it needs for discovery. A switch compares the 1M constellation with today's satellites.

Both pages show an example image at any point you click: trail count, directions and brightness come from the model, and the star field is illustrative.

## Method in brief

Trails arrive at a fixed rate per unit of sky, so the chance that a given pixel is hit in one sub grows with sub length. Adding more subs doesn't change it. A per-pixel Monte Carlo finds the hit fraction at which winsorized and classic sigma clipping start leaking trails into the stack. A satellite-shell model (filed shells, Earth's shadow, dawn-dusk sun-synchronous planes, resolved 30 × 75 m panels) gives the hit fraction for every direction and time. The sky model is Bortle 1 with twilight glow and airmass.

The page lists its assumptions. It is a model, not an observation; the shell split, brightness and dawn-dusk spread are assumptions.

## Files

- `index.html`: the dark-site page (no build step)
- `sky4n.json`: precomputed sky grids for the four nights (alt-az, every 30 min)
- `dirs_v2.json`: trail directions and today's-satellite trail rates for the example images
- `pstar_table.json`: rejection breakdown thresholds from the Monte Carlo
- `rubin/index.html`: the Rubin page
- `rubin/rubindata.json`: Rubin sky grids (trails per visit, masked area, NEO losses; 1M and today's satellites)
- `rubin/rubindirs.json`: trail directions for the Rubin example images
