# v2 Desktop Benchmark

Chop’s Shop v2 moves from a Cage kiosk to a labwc desktop session. The goal is to keep the room, instruments, and small movements recognizable while letting normal windows live above them. Opening GIMP and Terminal is a useful smoke test, not a substitute for testing the room itself.

The [native v2 session stack](Native-v2-Stack) is C/C++; Cage remains the existing Python/GTK reference. The portable app and tmux dashboard are separate. The Python test comparator is not part of the shipped session.

## How we write a test

1. **Name one thing a person can observe.** Pick a clear region, label, transition, or response to an action. Write what passes and what fails before looking at the held-back reference examples.
2. **Freeze the inputs that matter.** Record the reference build, output dimensions and scale, rendering environment, and, where supported, the clock, animation seed, logical frame ticks and synthetic data. Run in an isolated session. Never change the clock, feeds, or private Workbench history on the working machine.
3. **Keep the reference independent.** The test author receives recorded Cage output, sanitized screenshots, lossless frames, and documented test controls, not the app implementation, formulas or pseudocode. Keep an extra reference case out of the development set. If an exact replay cannot be captured on Cage, report it as not measured.
4. **Compare output and check behavior.** Use exact comparison for repeatability in the same pinned environment. For cross-session image comparisons, record any justified tolerances before evaluating the result. Supplement image diffs with behavior checks: for example, a seeded twinkle should replay, but a frozen frame must fail.
5. **Record the result.** Save the run command, applied inputs, expected observation, actual output, and evidence. A harness self-test is not a desktop parity pass. Do not replace an approved Cage reference with new labwc output to clear a failure.

## Feature checks being prepared

| Feature | First observable check |
| --- | --- |
| Background color | Sample unobstructed areas of the room and compare the measured violet. |
| Starfield | Reset and replay a seeded section frame by frame; prove the sequence actually moves. |
| Weather | Use offline feed fixtures to distinguish fresh, stale and unavailable observations. |
| Maps and GPS | Move between synthetic locations and check map placement and transitions. |
| Globe | Verify framing, visible geography, and interactions in controlled views. |
| Dynamic markers | Check placement, visibility and updates as inputs and views change. |
| Globe illumination | Sweep a full simulated calendar year and inspect detailed seasonal and day/night checkpoints. |
| Solar instrument | Exercise each supported view and configuration, including switching between them. |
| Chop’s Corner | Inventory visible states and interactions; check timing and continuity with references. |
| Boot-up | Reveal from bottom-left to top-right directly into live data; test the first visible content for stale values and catch-up animation. |
| Shutdown | Start from the visible live desktop and verify Workbench progress remains visible until covered. |

The startup and shutdown scenes may preserve the old style while intentionally changing the handoff to live data. Test with distinctly different old and current values and with late or unavailable sources. Progress rows appearing during the transitions does not require restoring private history across reboots.

## What a pass means

**First worked example · 19 December 2026.** The [independent Sky comparison](v2-Progress-Two-Skies-One-Room#what-independent-qa-saw) separated appearance, custom-world repeatability and timing. An exact restored image can coexist with a timing miss. The [exploratory search across eight tiles](v2-Progress-Two-Skies-One-Room#could-a-custom-seed-find-the-original) asked a different question and supplied no acceptance threshold.

Report three results separately: **Cage parity**, **external correctness** where a public reference applies, and **actual boot/shutdown on spare hardware**. A simulated session cannot prove HDMI or physical shutdown. At kickoff the harness had been verified on synthetic inputs. No real Cage-to-labwc parity or hardware pass had been recorded at that point. See the [individual feature pages and reproduction commands](Desktop-Regression) for the checks and their evidence.

[Back to the v2 roadmap](Roadmap-to-v2)
