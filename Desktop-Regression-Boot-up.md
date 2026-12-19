# Boot-up

**Status · Neutral animation and live-data checks exercised with synthetic cards. No Cage reveal, v2 reveal or physical image boot has been measured.**

## 1. Match the observable animation

Use a neutral scene with the same visible content in both sessions. Start at the normal isolated entry. Capture the last fully covered presentation, all partial presentations, the first full desktop and a settled interval. Record the physical output profile, startup input time, first presentation, completion and a full animation region with two separated corner probes.

The reveal must start at bottom-left and reach top-right later. Compare the measured order, diagonal edge, style and each aligned frame with an approved Cage sequence. Zero mismatched pixels are permitted in the assigned regions. The timing budget is one rounded-up display period per observed interval, latency and cumulative presentation offset. Require consecutive presentation IDs. A simultaneous or unreadable pair of probes needs more evidence.

## 2. Verify the intentional live-data change

The desktop behind the animation should already have current panel and Workbench data. Use an independently approved synthetic board, old decoy labels and distinct new notes, row identities and progress levels. The old decoys must never require keeping private logs on disk. Test empty, in-flight, completed, late and unavailable inputs. During the in-flight case change progress before the first exposure, while a portion is visible, and again after full reveal.

Check the first visible and first distinguishing pixel of the note, row and bar. Match every exposed region to the independently assigned current plate at each presentation. Verify already-visible areas through the seam, then keep observing after the full view for a normal update. Reject any old-value flash, delayed catch-up, second wipe or missed later change. An unknown edge mask or skipped presentation leaves the affected check unmeasured. Never learn an expected board from v2.

**Proposed readiness rule, pending agreement.** Start the clock at the first fully covered presentation. Reveal by the next refresh after both sources respond or 2000 ms elapse, whichever comes first. Empty and explicitly unavailable responses count as states. Show an unavailable placeholder for pending data at the deadline. Apply late data on its next presentation without another wipe. This proposal measures readiness after the first covered output. It sets no power-on target.

## 3. Reproduce and retain evidence

```sh
python3 -B -m parity selftest --suite boot-up --out runs/up-style
python3 -B -m parity selftest --suite live --out runs/up-data
python3 -B -m parity selftest --suite live --fault first-pixel --out runs/up-flash
python3 -B -m parity selftest --suite live --fault hang --out runs/up-hang
```

The negative runs returned 1. The one-pixel decoy was detected at synthetic coordinate (0, 64). The stuck cover produced no observed opening. Follow-up trials caught one stale pixel each at the first distinguishing note, row and bar. They also detected an 18 ms slip and blocked a missing presentation. Read the first-exposure map and timing fields in `live/results/report.json`. Use overview audit and comparison for neutral style. For live data, run the independent kit’s `live` command with an approved board digest and a labwc-only pack as documented in `docs/LIVE-BOARD.md`.

## 4. Physical boot

A normal desktop capture does not verify an image boot. Require an identified image, isolated target hardware, operator-observed startup, display and input evidence under separate authorization. No live Pi action is part of this procedure.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
