# Globe illumination

**Status · Full 2024 input sweep executed on artificial time cards only. No real globe image or ray-traced effect has been evaluated.**

## Calendar and checkpoints

Lock the viewpoint, physical capture profile and offline data. Disable or control unrelated motion through supported boundary controls. Set each UTC instant on the disposable session without modifying a host clock. Capture the presented disk, northern and southern polar regions and an independently selected day/night boundary region. Use the full disk to retain moving edges that leave the fixed strip. Add approved per-view edges where needed.

| Input set | Coverage |
| --- | --- |
| Daily sweep | Every UTC date at 12:00 including February 29 in 2024 |
| Detailed windows | March 18–23, June 18–23, September 20–25 and December 19–24 inclusive |
| Detailed times | Every three hours from 00:00 through 21:00 plus 05:30, 06:30, 17:30 and 18:30 UTC |
| Deduplicated 2024 schedule | 366 dates, 630 instants including 288 detailed checkpoints |

Use [the USNO season table](https://aa.usno.navy.mil/api/seasons?year=2024) to contextualize the windows. The schedule does not claim to hit event minutes exactly. A matched external reading belongs in [external correctness](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-External-Correctness).

## Acceptance and replay

Require complete ordered UTC receipts and exact native RGB on each named region. Inspect the day/night boundary, limb, shadow transitions and polar changes at the detailed times. Preserve frame-level differences and the first failing coordinate. Mark unsupported simulated dates, uncertain readiness and profile changes as gaps. Visual agreement cannot prove how a renderer produced the image.

```sh
python3 -B -m parity calendar --year 2024 --out runs/calendar.csv
python3 -B -m parity selftest --suite illumination --out runs/illumination
python3 -B -m parity selftest --suite illumination --fault pole --out runs/illumination-pole
python3 -B -m parity prepare --suite illumination --year 2024 --layout incoming/layout.json --out runs/year-plan.json
```

The deliberate one-pixel change at June 21, 06:30 UTC was detected in both the northern patch and the disk in one artificial frame. See `calendar-2024.csv`, `paired/results/frames.csv` and `faults/illumination-pole.png`. The final preparation command requires observed geometry. UTC control, a fixed view, reviewed edge patches and two real capture sets remain outstanding.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
