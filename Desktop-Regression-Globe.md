# Globe

**Status · Five artificial viewpoint states exercised. No real orientation, projection or rendering has been observed.**

## Inputs and observation

Request a fixed UTC, a confirmed initial view and the public controls to change and restore it. Hold markers and unrelated input constant. If supported, include an initial view, date-line view, northern and southern high-latitude views and a return to the initial state. The synthetic tokens test route handling only.

Capture the complete globe, limb, visible landmarks, labels and any documented orientation feedback. Keep a separate scene for moving objects and a separate UTC sweep for lighting. Record user inputs, presentations and any visible clipping during transitions. A reset must return to the same observable view when all relevant inputs match.

## Acceptance and replay

Compare each assigned region with zero pixel or channel drift. Check declared changes and the reset pair. A different camera or incompatible output transform prevents scoring. No internal coordinate conversion or ephemeris is part of this comparison.

```sh
python3 -B -m parity selftest --suite globe --out runs/globe
python3 -B -m parity selftest --suite globe --fault globe --out runs/globe-wrong-view
```

The second run deliberately repeated the wrong viewpoint and returned 1. Inspect `paired/results/report.json` under `offline-globe` and `faults/globe-globe.png`. The actual viewpoint catalog, user actions, reset boundary, visibility rules and sanitized captures are still needed. Prepare the real plan from those observations and run the overview commands.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
