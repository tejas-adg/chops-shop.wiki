# Motion and timing

**19 December 2026 · [A stepped scene and a live screen](v2-Progress-Two-Skies-One-Room#how-we-checked-a-particular-twinkle).** Sky now has real presentation feedback and repeatable logical samples. Independent QA saw changes in custom twinkle and recorded a miss on one variation timing check. Continuous desktop cadence and physical scan-out remain separate questions.

Record the display refresh rate, presentation clock, consecutive presentation IDs, input time and visible time on an isolated route. Capture all presentations from a settled start through a change and the settled endpoint. For loops, retain the wrap and at least one repeated section when the controls support a reset. Keep real-time playback separate from simulated logical animation steps.

Compare aligned RGB regions exactly, including the first affected frame. Require documented changes within a moving segment while allowing adjacent repeated samples. Require consecutive presentation IDs. Record each latency, interval and cumulative displacement from the first presentation. The v1 budget is one display period rounded up in milliseconds. A dropped observation invalidates continuity evidence. A matched frame with a late presentation can still fail timing.

```sh
python3 -B -m parity selftest --suite motion --out runs/motion
python3 -B -m parity selftest --suite motion --fault cadence --out runs/motion-gap
python3 -B -m parity selftest --suite motion --fault motion --out runs/motion-still
```

The artificial ten-sample run included intentional holds. A 32 ms interval delay and a frozen section were both detected. Inspect `paired/results/frames.csv` for timing and `verification.json` for the injected faults. Those artificial runs had no actual screen presentation acknowledgements or desktop action traces. A screen recording is useful context only.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
