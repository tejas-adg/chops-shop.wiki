# Motion and timing

**Status · Synthetic cadence and paused-frame checks exercised. Screen cadence remains unmeasured.**

Record the display refresh rate, presentation clock, consecutive presentation IDs, input time and visible time on an isolated route. Capture all presentations from a settled start through a change and the settled endpoint. For loops, retain the wrap and at least one repeated section when the controls support a reset. Keep real-time playback separate from simulated logical animation steps.

Compare aligned RGB regions exactly, including the first affected frame. Require documented changes within a moving segment while allowing adjacent repeated samples. Require consecutive presentation IDs. Record each latency, interval and cumulative displacement from the first presentation. The v1 budget is one display period rounded up in milliseconds. A dropped observation invalidates continuity evidence. A matched frame with a late presentation can still fail timing.

```sh
python3 -B -m parity selftest --suite motion --out runs/motion
python3 -B -m parity selftest --suite motion --fault cadence --out runs/motion-gap
python3 -B -m parity selftest --suite motion --fault motion --out runs/motion-still
```

The artificial ten-sample run included intentional holds. A 32 ms interval delay and a frozen section were both detected. Inspect `paired/results/frames.csv` for timing and `verification.json` for the injected faults. Actual presentation acknowledgements, stable clock basis and repeated action traces remain outstanding. A screen recording is useful context only.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
