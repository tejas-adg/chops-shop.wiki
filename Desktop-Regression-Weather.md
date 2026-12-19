# Weather

**Status · Eight offline synthetic states exercised. The real feed boundary and desktop displays are unmeasured.**

## Inputs and actions

Use a fixed UTC and synthetic GPS IDs. Inject an unavailable start, a fresh observation, an update at the same fix, a changed location, stale data, a malformed record, an offline interval and recovery to the original input. Use a deterministic, sanitized recording or locally authored offline payload in the supported boundary format. Never contact a personal feed.

Record which visible fields, units, icons, ages, errors and recovery actions exist. Capture the complete weather area plus named content and status regions at the agreed presentation after each input. Keep the same locale, font and time zone. An unsupported state stays outside the scored plan until its visible contract is established.

## Acceptance and replay

Require exact native RGB in every region and the documented change or hold at each step. Compare recovery with the original state only when the visible input and displayed clock are identical. A known Cage display defect goes in the issue ledger. Test public input semantics separately using the [external correctness page](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-External-Correctness).

```sh
python3 -B -m parity selftest --suite weather --out runs/weather
python3 -B -m parity selftest --suite weather --fault weather --out runs/weather-stale
```

The second run held an old weather card through an update and returned 1. Check `paired/results/frames.csv` under `offline-weather` and `faults/weather-weather.png`. For product replay, replace the artificial state tokens with documented boundary inputs in a reviewed weather plan, then audit and compare as in the overview. Still needed are the actual feed contract, field inventory, refresh/expiry behavior and sanitized reference evidence.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
