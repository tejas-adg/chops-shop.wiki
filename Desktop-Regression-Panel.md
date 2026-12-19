# Live panel

**Status · Artificial notes and delayed-data witnesses exercised. Real panel regions, fields and interactions await a sanitized inventory.**

Request the visible section labels, supported actions and a synthetic live-value control. Use a distinctive old decoy note and a different current note. The self-test uses “OLD PLUM 91” and “LIVE SKY 17”. Keep the old value exclusively in the test fixture. Check first visible text and background, current status, later refresh and any documented empty, stale, unavailable or recovery behavior.

Use independent live-data witnesses for the intended change. Require the current note at the first distinguishable pixel and exact native RGB in every already-visible area. Test a ready panel with a pending Workbench source, a late update after reveal, a normal later update, and the final live note under the cover. The two-second bound described in [Boot-up](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-up) remains a proposal.

```sh
python3 -B -m parity selftest --suite live --out runs/panel
python3 -B -m parity selftest --suite live --fault ignore-late --out runs/panel-late
```

The missed late update was detected. Inspect `panel-note` in `live/results/report.json` and `faults/live-ignore-late.png`. For real testing, supply approved non-personal state plates and a presentation-synchronized input trace. Use ordinary paired observations only for unchanged panel interactions.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
