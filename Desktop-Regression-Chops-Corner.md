# Chop’s Corner

**Status · Mode inventory pending. Two artificial seven-step routes exercised reset, input, animation and continuity checks. No actual Corner mode or gesture has been confirmed.**

## Evidence request

Provide a clean Cage recording or behavior inventory from entry to exit. For each displayed mode, record the initial appearance, way to enter it, supported inputs, immediate visual feedback, idle or looping motion, change to the next mode, cancellation and return. Include any differences between first use, repeated use and a reset. Request examples whenever an event or state boundary is unclear. A recording can locate a transition. Lossless frames and presentation receipts are needed to score it.

| Inventory field | Current evidence |
| --- | --- |
| Displayed modes, labels and reachable routes | Awaiting a sanitized tour |
| Input bindings and visible reactions | Awaiting a behavior contract |
| Idle, entry, exit, interruption and repeatable motion | Awaiting controlled samples and a reset receipt |
| Timing, cadence, hold intervals and cycle boundary | Awaiting presentation timestamps |

## Build and replay the test

For each observed route, start in a documented state, reset using the supported boundary, apply the user actions and collect all presentations through the settled return. Repeat independently using the same settings and ticks. Use fixed regions for Corner content, animation edges and visible selection. Check that the same input produces the recorded reaction, that any motion evolves where observed and that intentional holds remain stable.

Compare every aligned frame and same-side repeat exactly. Require two distinct reset receipts, consecutive presentation IDs, and action latency and frame spacing within one rounded-up display period of the matched reference. Preserve first and final frames of each change. Record any legitimate nondeterminism as a control gap until the effect can be isolated.

```sh
python3 -B -m parity selftest --suite corner --out runs/corner
python3 -B -m parity selftest --suite corner --fault corner --out runs/corner-repeat
```

The second artificial route changed a repeated input outcome. The checker reported a repeat mismatch and returned 1. See `corner-route` in `paired/results/report.json` and `faults/corner-corner.png`. A follow-up check verified seven repeated presentations, detected an 18 ms slip and blocked a missing presentation. The blank `fixtures/corner-observations-template.csv` records evidence IDs, inputs, response times and reset support. Use the overview to audit an actual route only after receiving its evidence. The artificial labels have no relationship to the real mode list.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
