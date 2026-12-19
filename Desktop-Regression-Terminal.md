# Terminal handoff

**Status · Proposed user route only. No desktop Terminal was launched.**

Request the actual user entry, focus, keyboard and dismissal behavior. Use an isolated disposable profile with a generic prompt, no saved history, private paths, machine names or credentials. Keep all evidence synthetic. Where supported, type a harmless unique text marker into the prompt and clear it without executing it. Observe focus, visible response, cancellation and return to the desktop.

Record before activation, first usable input, text feedback, return and restored desktop. Use a deterministic caret state if supported, or preassign a clean region that omits the caret and identify that coverage limit. Compare the named regions exactly. For timed actions use the same one-display-period budget as the overview. A different font or prompt environment requires a matched rerun.

```sh
python3 -B -m parity selftest --suite interactions --out runs/terminal-route-mechanics
```

Only the generic action comparator is exercised. For actual replay, obtain the documented boundary controls, a safe profile, user route and matched captures. Apply the overview commands to a reviewed Terminal plan. Do not mistake command-line harness execution for a desktop Terminal handoff.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
