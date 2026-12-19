# Boot-down

**Status · Synthetic direction, seam and progress checks exercised. Actual Cage order and duration, v2 shutdown and physical power-off remain unmeasured.**

## Observe the existing cover

Request a clean Cage trace beginning several presentations before the normal end-session action and continuing through the final covered frame. Use a matched neutral scene for style. Capture the entire animation and bottom-left and top-right probes. Record each input, presentation, duration and the order in which the probes change.

The expected behavior has been described as the reverse reveal. Establish the actual order from the observed Cage sequence before scoring. Compare labwc with that measured trace. Do not reverse a startup movie to create an expectation. Require exact assigned pixels, continuous presentation IDs and each timing difference within one rounded-up display period. If the observed order differs from the description, preserve the evidence and flag the discrepancy for review.

## Keep live progress at the seam

In the separate v2 scenario, use visibly distinct old and current note and Workbench labels. Change an in-flight bar immediately before the cover, and capture the last fully visible desktop. Start shutdown from that exact live state. Check the first partial frame, every still-exposed part of the row, progress fill and note through coverage, and the final covered endpoint. Use independently approved plates and exposure witnesses. Require zero wrong pixels and monotonically shrinking expected exposure. Reject an old log-image swap, a prematurely missing bar, a stale progress value or a reopened region.

Repeat for empty, in-flight, completed, late and unavailable states. An unavailable source must not be filled with an old value. Use RAM-only synthetic fixtures. Visible progress is not permission to persist history across a cold boot.

## Reproduce and inspect

```sh
python3 -B -m parity selftest --suite boot-down --out runs/down-style
python3 -B -m parity selftest --suite live --fault drop-bar --out runs/down-bar
python3 -B -m parity selftest --suite live --fault log-swap --out runs/down-swap
```

Both data faults returned 1. The artificial missing bar first differed at (4, 57). Inspect `faults/live-drop-bar.png` and `live/results/frames.csv`. Four additional tests caught a one-pixel stale row or bar at the last live and first partially covered presentations. A missing presentation blocked scoring, and an 18 ms slip exceeded the synthetic budget. A separate self-test demonstrated that the direction check follows whichever order the supplied reference exhibits. These results reveal nothing about actual Cage timing or direction.

Use the overview commands for the neutral capture. Use `docs/LIVE-BOARD.md` for v2-only evidence. Still needed are an approved Cage shutdown, timestamped last-live progress samples, a reviewed board and the isolated candidate session. A black display or terminated session cannot certify power-off. Physical power state needs separate operator evidence on authorized isolated hardware. Never cycle the live Pi.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
