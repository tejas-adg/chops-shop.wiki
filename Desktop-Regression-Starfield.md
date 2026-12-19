# Seeded star twinkle

**19 December 2026 · [Independent observations of the native Sky](v2-Progress-Two-Skies-One-Room#what-independent-qa-saw).** Each of two public custom seeds replayed at all 41 requested times, and the two seeds differed at every time. The original and restored default matched the sampled Cage images. A matching seed, reset and tick on Cage remain unmeasured. The artificial checks below document the original method.

## Inputs

Require one fixed star-only rectangle, a confirmed reset, an applied seed, frozen or stepped animation time, the logical tick and presentation acknowledgements. Use two independent resets at development seed 1729. The proposed grid covers 0–2000 ms every 50 ms inclusive. Review the actual tick mapping before any comparison. Reserve a second seed separately, with two repeats and a 1729 control. Do not fit to its outputs.

## Assertions

Compare every same-seed frame against its corresponding repeat on each side. Compare the entire aligned region and each signed RGB transition between sides. Require at least two distinct frames and at least one changing interval per run. Adjacent duplicates are allowed. Each challenged seed must change at least one aligned frame when compared with the control. Record changed-pixel counts, locations and signed motion evidence. Tolerances are zero logical ticks and zero differing pixels in equality checks.

Reject missing frames, reused reset acknowledgements and mismatched settings. A frozen, unstable or seed-insensitive Cage capture cannot qualify. A corresponding candidate fault fails against a qualified trace. The real-time cadence check is separate.

## Reproduce and inspect

```sh
python3 -B -m parity selftest --suite starfield --out runs/twinkle
python3 -B -m parity selftest --suite starfield --fault frozen --out runs/twinkle-frozen
python3 -B -m parity prepare --suite sky --layout incoming/layout.json --out runs/sky.json
```

The second run intentionally returns 1. Audit the real plan before comparing it. In the synthetic result, all 41 frames repeated after reset. Each run had 32 changing intervals and eight unchanged intervals. Both synthetic seeds used different values from the reserved benchmark. The stopped, phase-shifted, single-pixel, unstable and ignored-seed examples were detected. Inspect `paired/results/frames.csv` and `faults/starfield-frozen.png`.

If the actual legacy build cannot reproduce a seed, reset or frame time, list that control as unavailable. Never substitute a synthetic frame or a candidate capture.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
