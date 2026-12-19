# Workbench

**Status · Artificial row and progress witnesses exercised. Real Workbench controls and history behavior remain unmeasured.**

Use an empty disposable profile and a synthetic event stream. Inventory the visible row labels, progress presentation, completion behavior, ordering and any supported user actions from a clean tour. Do not inspect real entries. Never save or restore private logs to generate a case.

The artificial decoy reads “OLD JOB K” at 91%. The live task reads “NEW JOB R” with distinct progress changes before, during and after reveal and just before cover. Include empty, running, complete, delayed and unavailable data. Check row and fill regions separately, including the first exposed area, already exposed pixels and the last live sample before shutdown. Cold entry must not display a prior synthetic row unless it was explicitly supplied as live data.

Require zero changed pixels against the current approved plate in exposed regions. Record input and presentation times. Ordinary post-reveal updates must remain visible. Preserve RAM-only private history. Black-box observations can detect an unexpected old row but cannot certify storage internals.

```sh
python3 -B -m parity selftest --suite live --out runs/workbench
python3 -B -m parity selftest --suite live --fault drop-bar --out runs/workbench-bar
```

The lost bar was flagged. Inspect `workbench-row` and `progress-bar` in `live/results/frames.csv`. The supported boundary for synthetic row updates, actual interaction routes and clean visual witnesses are missing. Use independent live-data assertions at the seams and an ordinary Cage plan for unchanged interactions.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
