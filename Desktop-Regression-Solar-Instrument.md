# Solar instrument

**Status · An artificial four-configuration, ten-step route exercised switching and restart assertions. The available Solar views and controls are unknown.**

## Inventory before testing

Obtain a clean tour and list each user-visible view, configuration, supported switch, active selection indicator, timeline mode, initial time, restart behavior and end condition. Include the viewpoint and displayed quantity if a public ephemeris is relevant. Preserve the observed names in the blank `fixtures/solar-catalog-template.csv` inventory. The synthetic catalog is deliberately arbitrary and cannot establish coverage of the real instrument.

For every reachable combination, supply a named state and a frozen offline data set. Visit each state, switch away and back, capture any persistent selection and observe the timeline. Where available, exercise play, pause, hold, seek, endpoint, restart and a fresh session. Explicitly distinguish restart of a timeline from a session relaunch. Request unavailable or stale feed examples if supported.

## Acceptance and replay

Require each declared catalog state to be visited. Compare the instrument and timeline regions in every aligned presentation with zero pixel drift. Check the observed changes or stable pairs when pausing, switching and restarting. Do not impose a reset position or playback behavior before it is documented. Measure continuous playback cadence separately. A JPL comparison requires a matched target, observer, frame, instant and displayed units.

```sh
python3 -B -m parity selftest --suite solar --out runs/solar
python3 -B -m parity selftest --suite solar --fault switch --out runs/solar-switch
python3 -B -m parity selftest --suite solar --fault restart --out runs/solar-restart
```

The wrong synthetic selection and retained end sample each returned 1. See `solar-route` in `paired/results/report.json` and `faults/solar-restart.png`. The reviewed catalog, switching routes, timeline contract and actual reference observations are required for product replay. Follow the overview commands with the resulting plan.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
