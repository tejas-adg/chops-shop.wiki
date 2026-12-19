# Desktop regression testing

**19 December 2026 · Real Sky observations are in.** [Two Skies, One Room](v2-Progress-Two-Skies-One-Room#what-independent-qa-saw) reports the independent comparison of an earlier frozen preview. The default and restored default each matched in 164 of 164 full-screen Sky comparisons. Custom seeds repeated, one variation timing check missed, and Cage could not attest a matched seeded replay. These results cover the sampled sky, with desktop-wide and physical checks still open.

The [native session target](Native-v2-Stack) is C/C++ with labwc as a separate compositor. The Python commands below exercise an independent comparator, not a deployed v2 dependency. Native build and launch checks are an additional gate.

## Find a feature

| Group | Test pages |
| --- | --- |
| Start here | [Inventory and evidence gaps](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory) · [Startup](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Startup) · [Interactions](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Interactions) · [Motion](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Motion) |
| Sky | [Background color](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Background-Color) · [Starfield](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Starfield) |
| Data and location | [Weather](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Weather) · [Maps and GPS](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Maps-and-GPS) |
| Globe and instruments | [Globe](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Globe) · [Dynamic markers](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Dynamic-Markers) · [Illumination](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Illumination) · [Solar instrument](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Solar-Instrument) |
| Desktop surfaces | [Chop’s Corner](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Chops-Corner) · [Panel](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Panel) · [Workbench](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Workbench) |
| Transitions | [Boot-up](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-up) · [Boot-down](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-down) |
| Application handoffs | [GIMP](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-GIMP) · [Terminal](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Terminal) |
| Separate evidence | [External correctness](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-External-Correctness) |

## Write a black-box test

1. Identify a visible state and a user action from sanitized material. List unknowns explicitly. Request a clean recording or an observation contract for each gap. Never inspect application source, old commits or implementation notes to derive an answer.
2. Record the isolated entry point, build ID, physical display geometry, output scale and rotation, colors, render and font profiles, input fixture IDs, UTC, seed and supported frame controls. Name each relevant rectangle in physical pixels from the top left. Keep the exact inputs, acceptance rules, region choices, tolerances and reserved outputs fixed before comparison.
3. Capture native sRGB8 PNGs immediately after presentation acknowledgements. Keep monotonic input and visible timestamps distinct from simulated time. Record every presentation for continuity tests. Never infer a pass from a movie. Approve and independently pin the Cage manifest and its ordered frame hashes.
4. Qualify the reference first. Use the normal isolated entry for both sessions when available. Compare each aligned region and named action outcome. A missing Cage control makes that exact replay unmeasured. Do not substitute a new-session image or synthetic fixture.
5. Log environmental differences, capture gaps, known Cage issues and deliberate v2 changes separately. Retain the original finding even if a reviewer accepts a change. Use new approved packs for future revisions. Never silently replace a baseline.

## Reproduce offline

From the root of the independent observation kit, use Python 3.12 with the supplied NumPy and Pillow versions. Choose a fresh output directory for every run.

```sh
python3 -B -W error -m unittest discover -v
python3 -B -m parity selftest --suite all --out runs/paired
python3 -B -m parity selftest --suite live --out runs/live
```

The paired self-test exercised 14 cases and 844 artificial frames per side. The v2 data self-test exercised ten scenarios and 211 artificial frames. All 56 automated harness tests succeeded, and all 32 deliberate faults were detected in the independent rerun. The evidence is in `evidence/self-tests/verification.json`, `paired/results/index.html` and `live/results/report.json` under the same evidence directory. The separate `evidence/readback.json` check revalidated the paired PNGs and all 211 live-data frames. Seven stale pixels and three timing slips were detected in independent follow-up trials. Three missing presentations correctly blocked scoring. At that synthetic checkpoint no real product or hardware pass had been recorded.

For a reviewed feature plan, set `PLAN`, `CAGE`, `CAGE_PIN` and `LABWC` to the approved local plan, reference folder, independent digest and isolated comparison folder. Use new output names per feature.

```sh
python3 -B -m parity validate --plan "$PLAN"
python3 -B -m parity audit --plan "$PLAN" --reference "$CAGE" --pin "$CAGE_PIN" --out runs/audit
python3 -B -m parity compare --plan "$PLAN" --reference "$CAGE" --pin "$CAGE_PIN" --candidate "$LABWC" --out runs/paired-observations
```

Inspect `report.json` and `frames.csv`. PNG strips show the two crops, absolute difference and 8× display-only amplification. Exact native RGB matching permits zero wrong pixels. Timed routes allow one display period rounded up in milliseconds per latency or interval. Report only named, measured states. A renderer, scale or font mismatch requires a matched rerun before scoring.

## Evidence boundaries

Keep four independent results for Cage parity, v2-only behavior, external correctness and physical hardware. A simulated boot cannot certify an image boot or power-off on a Pi. Use disposable profiles with synthetic notes, fake coordinates and offline inputs. Real Workbench history stays in RAM. No private images, real routes, credentials or personalized feeds belong on this wiki.

See [upstream test integration](Upstream-Test-Integration) for version-matched dependency controls and the first VirtualBox run.

The native test add-on passed 71 synthetic harness checks. See [native session acceptance](Desktop-Regression-Native-Session), [portable and dashboard isolation](Desktop-Regression-Portable-Isolation) and [upstream evidence and paired launches](Desktop-Regression-Upstream-Evidence). These do not constitute real compositor, desktop parity, or hardware passes.
