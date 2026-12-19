# Desktop interactions

**Status · Artificial action and return states exercised. The actual action inventory and normal user route remain unmeasured.**

Start at a stable, sanitized desktop. For every visible surface, record its entry gesture or key, focus feedback, selection, response, cancellation, dismissal and return where supported. Include interruption, switching, repeat inputs, disabled states and empty content if observed. Request a behavior inventory for ambiguous controls. Do not infer a binding or UI label from an implementation.

Use one named observation before each action and one after the confirmed presentation. Capture multiple frames for transitions. Compare exact visible results in the affected surface and stable surrounding regions, including retained or restored focus. Specify a hold or change for each known outcome. Use the [motion procedure](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Motion) when the timing is part of the behavior.

```sh
python3 -B -m parity selftest --suite interactions --out runs/actions
python3 -B -m parity selftest --suite interactions --fault interaction --out runs/actions-return
```

The five-state synthetic route detected a single altered pixel on return and the negative command returned 1. Inspect `interactions` in `paired/results/report.json` and `faults/interactions-interaction.png`. Use the overview audit and comparison for each actual route once supplied. The fake route cannot establish application launch or window-management parity.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
