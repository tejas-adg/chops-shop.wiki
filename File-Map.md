# File map

This is the complete 36-path tree at [V1.0.2](https://github.com/tejas-adg/chops-shop/tree/e0477231df9093b7123d62eec136f93c0646a3e3). Runtime inputs, system services, and private device state intentionally aren’t in the release. Assets serve either the renderer (land/roads) or the documentation (the two PNGs); the launchers don’t fetch the images to display the app.

| Tagged path | What it does |
| --- | --- |
| [`.gitattributes`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/.gitattributes) | Controls text normalization; shell launcher, Python and desktop entry have LF endings; binary land asset stays binary. |
| [`.gitignore`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/.gitignore) | Excludes runtime notebooks, logs, caches, key files, archives, render products and Python build debris. This is not a substitute for reviewing a staged commit. |
| [`README.md`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/README.md) | Public introduction, dependencies and pointers to deployment/data notes. |
| [`core/desk-panels.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/desk-panels.py) | Local note/event parsing plus terminal-cell draw commands for month and reading views. |
| [`core/log-gradient.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/log-gradient.py) | ANSI log rendering, stable line phases, scroll diff and optional console palette/plan output. |
| [`core/orbits.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/orbits.py) | Planet and Moon math shared by both renderers; ASCII sprites, panel and snapshot CLI. |
| [`core/shop-pet.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/shop-pet.py) | Original ASCII dog, patrol, game, room and sparse terminal cell diff; legacy fallback. |
| [`core/workbench-smooth.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/workbench-smooth.py) | RGB565 gradient reused by GTK; historical standalone machine-specific framebuffer recolorer is not launched. |
| [`docs/architecture.md`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/architecture.md) | Concise component overview and release validation recipe. |
| [`docs/changelog.md`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/changelog.md) | Versioned release deltas for the portable distribution. |
| [`docs/data-sources.md`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/data-sources.md) | Provider and static asset attribution, interpretation and limitations. |
| [`docs/deployment.md`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/deployment.md) | Try the desktop or Cage, validate a render, use private input data, configure optional sources. |
| [`docs/media/shared-sky-solar.png`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/media/shared-sky-solar.png) | Solar Instrument image for the release, not a runtime texture. |
| [`docs/media/shared-sky-v1.png`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/media/shared-sky-v1.png) | Dashboard image rendered using fictional private-panel inputs; used by the README. |
| [`examples/calendar-events.example.json`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/examples/calendar-events.example.json) | Fictional event schema: ISO date and title, optional kind. Rename a private copy to calendar-events.json to try it. |
| [`examples/chops-shop.desktop`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/examples/chops-shop.desktop) | Optional per-user desktop-launch template. Replace the checkout path; never execute via an assumed install location. |
| [`examples/reading-notes.example.json`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/examples/reading-notes.example.json) | Fictional note schema: label, title and body. Rename a private copy to reading-notes.json to try it. |
| [`gui/app.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py) | GTK entry point, Cairo composition, timers, hit-testing, local state reading, worker dispatch and smoke checks. |
| [`gui/feed_time.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/feed_time.py) | Common conversion to Pacific update labels, with a missing/invalid timestamp fallback. |
| [`gui/maps_core.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/maps_core.py) | Cairo Earth and local closure maps; projects sunlight and markers, refreshes Caltrans and caches closure reports. |
| [`gui/maps_land.bin`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/maps_land.bin) | Zlib-compressed rasterized Natural Earth land mask; one-degree indexing, not an executable. |
| [`gui/market_core.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/market_core.py) | Market provider adapters, sample validation, date-range policies, cache and ASCII formatting. |
| [`gui/market_pixel.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/market_pixel.py) | Pixel stairs, price buckets, alpha layering and cycling three-card pages. |
| [`gui/metar_core.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/metar_core.py) | NOAA aviation observations, validation, cache fallback and fixed-column display formatting. |
| [`gui/pixel_corner_art.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/pixel_corner_art.py) | Pure drawing of the 408×53 pixel room, props, opaque dog and action effects. |
| [`gui/pixel_corner_motion.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/pixel_corner_motion.py) | Pure elapsed-time choreography and carried/free-ball state, independent of Cairo. |
| [`gui/platform_core.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/platform_core.py) | Read-only Linux CPU, thermal and fan sampling; no cooling policy. |
| [`gui/shared_stars.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shared_stars.py) | Dashboard-scale procedural star layer with the Corner cut out. |
| [`gui/shop_theme.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shop_theme.py) | Shared violet canvas constant and normalized RGB; no functions. |
| [`gui/solar_pixel.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/solar_pixel.py) | Native orbit panel: adaptive fit, art sprites, phase shading, leader routing, dual-times footer and optional trails. |
| [`gui/test_pixel_corner_motion.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/test_pixel_corner_motion.py) | Six deterministic motion tests; can run without GTK or live services. |
| [`gui/test_presentation.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/test_presentation.py) | GTK/Cairo regression tests for anchor stability, contrast, name fitting, and provider/cache metadata. |
| [`gui/traffic_roads.json`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/traffic_roads.json) | Simplified Caltrans highway polylines, keyed by route; lon/lat pairs, not live closures. |
| [`gui/weather_core.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/weather_core.py) | Open-Meteo normalization/cache, forecast columns and literal pixel sprites. |
| [`legacy/run-console`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/legacy/run-console) | Read-only tmux attachment for the historical four-pane terminal preview; can create an empty status.log. |
| [`run-shop`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/run-shop) | Ordinary-user POSIX shell entry point; resolves checkout root, validates all core helpers, execs system Python. |

## Follow a dependency

- **Run a frame:** `run-shop → gui/app.py → gui/shared_stars.py` plus the panel adapters and cached layers.
- **Track a planet:** `core/orbits.py → gui/solar_pixel.py → gui/app.py`; the same model feeds the ASCII preview separately.
- **Make Chop move:** `gui/pixel_corner_motion.py → gui/pixel_corner_art.py → GTK overlay`; the tests exercise motion before graphics enter.
- **Add calendar data:** local JSON → `core/desk-panels.py → gui/app.py`. Keep local notes and original logs out of the public checkout.
- **Change a network input:** start with the matching `*_core.py`, then check its renderer; review what gets labeled stale before changing cadence.

[Browse by function](https://github.com/tejas-adg/chops-shop/wiki/Function-Index) · [Back to wiki home](https://github.com/tejas-adg/chops-shop/wiki)
