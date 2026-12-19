# Independent external correctness

**Status · Twelve public anchors cataloged. No matching product measurements.**

Cage agreement and scientific or feed correctness answer different questions. An independently sourced value is eligible only when the displayed quantity, time, context, units and precision match. Never use a candidate result to choose a reference value.

| Public evidence | Planned observation |
| --- | --- |
| [USNO 2024 season service](https://aa.usno.navy.mil/api/seasons?year=2024) | Four UTC minute values for the equinoxes and solstices. Use the same event and year. The noon sweep alone does not check an event minute. |
| [JPL Horizons example](https://ssd-api.jpl.nasa.gov/doc/horizons.html) | One geocentric Mars example with specified epoch, airless observer and ICRF quantities. A different Solar view requires a newly matched source. |
| [Aviation Weather Center definitions](https://aviationweather.gov/help/data/) | Seven synthetic METAR groups covering wind, visibility bounds, temperature, missing data and pressure. Preserve units and qualifiers. |

Use only offline input fixtures and reviewed transcriptions from source PNGs. Compare the exact published or independently annotated value at the listed precision. If the display exposes a different quantity, mark the comparison unmeasured. A visual position alone cannot establish a numerical measurement without an approved observation method.

```sh
python3 -B -m parity external --out runs/external-empty.json
python3 -B -m parity external --observations incoming/external --out runs/external-measured.json
```

The first command returns 2 because no matched desktop observations are supplied. The second requires a reviewed evidence folder as described in `docs/EXTERNAL.md`. See `external-status.json` in the self-test evidence. Synthetic checks exercised a mismatched viewpoint and an incomplete set of weather readings. No real external or hardware conclusion follows.

[Regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Coverage inventory](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Inventory)
