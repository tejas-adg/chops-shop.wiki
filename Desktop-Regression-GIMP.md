# GIMP handoff

**19 December 2026 · Window survival observed.** In the [Sky developer check](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows), GIMP and a terminal ran as independent windows on nested labwc. Both stayed open when the background client stopped and restarted. The actual user launch route and the timed handoff below still need independent evidence.

Obtain a sanitized observation of the user’s actual launch route, window treatment, focus feedback, supported return action and desktop recovery. Use a disposable profile with private recents and documents absent. Use only a non-personal test image if opening a document is an observed part of the route.

Enter the isolated desktop normally. Capture before activation, the first visible response, the focused usable window, any supported switching action, dismissal and the restored desktop. Record the action and presentation times. Check the desktop-owned and application-owned regions separately so a version, font or theme difference can be identified.

Require exact matched-region pixels and the same observed focus and return outcomes. For timed steps use the one-period budget described in the overview. Missing application or display prerequisites must be reported separately.

```sh
python3 -B -m parity selftest --suite interactions --out runs/gimp-route-mechanics
```

This command tests only the route comparator on cards. For GIMP evidence, follow the overview using an independently reviewed GIMP action plan and matched capture packs. That synthetic check did not include a real launch route, application version, interaction or screenshots.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
