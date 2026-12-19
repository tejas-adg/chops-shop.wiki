# Session startup

**Status · Synthetic timing comparison exercised. No actual startup or hardware boot measured.**

Record the normal user entry into an isolated, sanitized Cage session. Repeat in the labwc candidate when supplied. Begin timing at the actual entry action. Mark the first output, first fully covered frame, first live content and first usable desktop with a documented user action. Keep startup to first paint, live-data readiness, animation duration and end-to-end input readiness separate. Use repeated cold and warm sessions only where the environment can genuinely provide them.

Capture the screen state at each milestone and preserve actual monotonic timestamps. Match the displayed regions exactly and compare the same milestone latency, intervals and elapsed time within one rounded-up display period. Publish every measured latency and any missing milestones. A timed session trace alone does not demonstrate physical boot or statistical performance.

```sh
python3 -B -m parity selftest --suite startup --out runs/start
python3 -B -m parity selftest --suite startup --fault latency --out runs/start-delay
```

An injected 30 ms first-presentation delay exceeded the artificial 60 Hz budget of 17 ms and returned 1. The pixels matched. Inspect the timing entry in `verification.json` and `startup` in `paired/results/report.json`. Actual entry names, ready-state action, transient surfaces, repeat runs and capture clocks remain outstanding. See [Boot-up](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Boot-up) for the separate reveal requirements.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)

For the [native session](Native-v2-Stack), verify that the installed entry starts the compiled shell without Python/PyGObject and leaves application windows alive when Shop restarts. Test the distinct portable app on a desktop without layer-shell support.
