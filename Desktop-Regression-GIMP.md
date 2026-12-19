# GIMP handoff

**Status · Proposed user route only. GIMP was not launched.**

Obtain a sanitized observation of the user’s actual launch route, window treatment, focus feedback, supported return action and desktop recovery. Use a disposable profile with private recents and documents absent. Use only a non-personal test image if opening a document is an observed part of the route.

Enter the isolated desktop normally. Capture before activation, the first visible response, the focused usable window, any supported switching action, dismissal and the restored desktop. Record the action and presentation times. Check the desktop-owned and application-owned regions separately so a version, font or theme difference can be identified.

Require exact matched-region pixels and the same observed focus and return outcomes. For timed steps use the one-period budget described in the overview. Missing application or display prerequisites must be reported separately.

```sh
python3 -B -m parity selftest --suite interactions --out runs/gimp-route-mechanics
```

This command tests only the route comparator on cards. For GIMP evidence, follow the overview using an independently reviewed GIMP action plan and matched capture packs. The actual launch route, application version, interaction and screenshots have not been supplied.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
