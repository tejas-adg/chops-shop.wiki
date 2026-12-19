# Maps and GPS

**Status · Eight synthetic states exercised. Position, tile and interaction parity are unmeasured.**

## Inputs and observations

Use synthetic coordinates only. The artificial route includes no fix, an equatorial fix, two points on opposite sides of the date line, a high-latitude fix, a stale fix, an unavailable tile and recovery. Give each fix and offline tile set a unique identifier. Lock the viewpoint, zoom, orientation, UTC and locale when supported. Never use a real journey.

Capture the visible map, position indicator, labels, status and edge regions. Observe the response to each fix change. Add pan, zoom, follow, reset or other interactions only if confirmed in a clean tour. Use the observed Cage route to decide whether the center, marker or viewport moves. Do not derive a position from application geometry.

Reserve the extra UTC/location pair as a separate input. Keep it sealed through development and require both a named location patch and a dependent visible result. It cannot stand in for the rest of the route.

## Acceptance and replay

Require exact native pixel placement and RGB on every selected region. Compare the transition bounds for each changed position and the observed behavior for stale inputs, missing tiles and recovery. A render-profile difference is reported separately. Geographic accuracy needs an independent, matched external observation.

```sh
python3 -B -m parity selftest --suite maps-gps --out runs/maps
python3 -B -m parity selftest --suite maps-gps --fault map --out runs/maps-stuck
```

The wrong tile at a boundary crossing returned 1. See `paired/results/frames.csv` under `offline-maps-gps` and `faults/maps-gps-map.png`. Run a reviewed map plan through the overview once the synthetic GPS boundary, tile set, orientation, user gestures and clean screenshots are supplied.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
