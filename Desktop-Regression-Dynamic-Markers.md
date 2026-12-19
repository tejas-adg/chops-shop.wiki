# Dynamic markers

**Status · Synthetic placement, visibility and updates exercised. Actual marker types and visibility rules are unmeasured.**

## Inputs and actions

Use a stable globe view, UTC and lighting. Obtain a blank-field capture at the same instant when the boundary permits. Supply fake identities and sample positions with an offline feed. Exercise empty, add, move, overlap, hidden, limb, removal and reappearance states. Include a visibility switch, selection, out-of-order update or expiry only after it is documented. Never assume which object should be visible without a reference observation.

## What to measure

Compare each full field and edge patch with the matched Cage image. Against the blank field, report changed-pixel count, position bounds and centroid for each state. Against the preceding state, check the update region and the absence of an old marker where it should disappear. For hidden or removed states, require equality with the corresponding blank region only when supported by the evidence. An overlap’s centroid describes the combined changed area. It cannot establish individual identities.

Zero pixel and RGB drift are permitted. A changing background invalidates isolated centroid attribution. Preserve a whole-scene comparison and request synchronized clean frames before making placement claims.

```sh
python3 -B -m parity selftest --suite dynamic-markers --out runs/markers
python3 -B -m parity selftest --suite dynamic-markers --fault marker --out runs/markers-offset
python3 -B -m parity selftest --suite dynamic-markers --fault visibility --out runs/markers-visible
```

Both deliberate faults returned 1, for a one-pixel placement shift and an object that remained visible. Inspect `offline-dynamic-markers` in `paired/results/report.json`, including the transition records. To run the product plan, obtain marker controls, timing, occlusion examples and approved reference frames. Follow the overview for audit and comparison.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
