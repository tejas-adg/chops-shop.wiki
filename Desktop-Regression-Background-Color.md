# Background color

**Status · Synthetic checker exercised. Actual desktop color unmeasured.**

## Inputs and observation

Obtain a sanitized native RGB8 sRGB PNG and the physical capture profile. Mark two or more clean, nonoverlapping rectangles with no stars, pointer, shadows, decoration or text. Verify that the patches remain clear throughout a combined sky trace. Store coordinates as left, top, width and height.

Measure pixel count, per-channel minimum, maximum, mean and uniform RGB. Require one triplet throughout each patch and the same triplet across patches. Compare every selected pixel. The tolerance is zero channel codes and zero changed pixels. A contaminated or graded Cage patch is unsuitable for the flat-background assertion. Choose new evidence under review before a comparison. Do not average contamination away.

## Reproduce and inspect

```sh
python3 -B -m parity selftest --suite background --out runs/color
python3 -B -m parity selftest --suite background --fault color --out runs/color-fault
python3 -B -m parity probe-color --layout incoming/layout.json --png incoming/still.png --out runs/color-only.json
```

The second command intentionally returns 1. The third is for an approved still. To score paired observations, prepare the `background` plan from the same layout and follow the overview. A standalone reading never establishes parity.

The two artificial patches measured RGB 13, 23, 45. The one-code perturbation and a single contaminated pixel were detected. See `paired/results/report.json` and `faults/background-color.png` inside the synthetic evidence. No approved Cage triplet, final coordinates or matched candidate capture is available.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
