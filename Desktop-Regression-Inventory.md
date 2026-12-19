# Coverage inventory

**Coverage update · 19 December 2026.** The initial inventory began with every product row unmeasured. We now have [full-screen Sky comparisons and custom-world repeats](v2-Progress-Two-Skies-One-Room#what-independent-qa-saw). The table lists the evidence each check needs. It still takes a sanitized tour to establish complete desktop coverage.

| Priority | Visible target | Evidence required before scoring |
| --- | --- | --- |
| P0 | [Background color](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Background-Color) | One clean still and two disjoint flat patches |
| P0 | [Starfield](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Starfield) | Fixed star patch, independent resets, seed and tick control, lossless sequence |
| P0 | [Startup](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Startup) and [boot-up](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-up) | Entry, first output, matched neutral reveal and a separate live-data board |
| P0 | [Boot-down](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-down) | Last live frame, progress update and all cover frames through the final visible endpoint |
| P0 | [Panel](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Panel) and [Workbench](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Workbench) | Artificial live payloads, pending and recovery behavior, region and readiness witnesses |
| P1 | [Chop’s Corner](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Chops-Corner) | Observed modes, inputs, reset and transition inventory |
| P1 | [Weather](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Weather) and [maps/GPS](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Maps-and-GPS) | Offline payload and location controls, metadata, supported actions and tiles |
| P1 | [Globe](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Globe) and [markers](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Dynamic-Markers) | Stable viewpoints, synchronized blank field, individual and overlapping objects |
| P1 | [Illumination](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Illumination) | Complete simulated UTC year, detailed seasons and polar/day-night regions |
| P1 | [Solar instrument](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Solar-Instrument) | Enumerated view/configuration states, switch routes, timeline and restart contract |
| P1 | [Interactions](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Interactions) and [motion](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Motion) | Input traces, stop conditions, monotonic presentation evidence and a reset path |
| P2 | [GIMP](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-GIMP) and [Terminal](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Terminal) | Actual user-facing launch, focus, exit and return route on disposable profiles |
| Separate | [Independent correctness](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-External-Correctness) and physical power | Matching public facts and operator-reviewed evidence from authorized isolated hardware |

## Complete the inventory from sanitized observations

The kit includes `fixtures/observable-inventory.csv` for tracking the missing evidence. Request a clean cold-start recording followed by an idle interval, a tour of each labeled surface, every documented input route, temporary overlays, empty/error states, cancel/return and the end of the session. Select a non-personal fixture and keep the pointer away from measurement regions. Include a behavior inventory if a recording cannot be cleared. Do not inspect implementation pages.

For every newly visible feature, record the evidence ID and time range, label, state before input, action, visible outcome, dynamic dependencies, reset, timing source, relevant regions, known defects and proposed priority. Add an individual wiki page and a scoped case before marking it covered. A recording can establish inventory. Lossless evidence with the right controls is required for a scored replay.

For Sky, keep the observed default appearance separate from an exact replay under chosen controls. The remaining gap is acknowledgement of the applied seed, reset and logical time on Cage. A new process or a screen copy alone cannot supply it.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression)

Track a separate [native build and launch gate](Native-v2-Stack): staged C/C++ install, full session without Python/PyGObject, and portable app without labwc/layer shell. These checks are separate from pixel and behavior parity.
