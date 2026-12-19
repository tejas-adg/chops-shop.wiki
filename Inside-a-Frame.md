# Inside a frame

Think of a pane as a transparent sheet. A `DrawingArea` receives a Cairo context for painting: a rendered starfield goes down first and translucent charts leave that same underlying sky visible. There isn’t a second set of stars painted over each card.

## Trace the lifecycle

1. **Startup.** [`Shop.__init__`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L84-L133) takes an elapsed-clock origin, tries the optional pixel renderers, samples hardware and starts one daemon thread per available feed unless offline. It initializes the log surface even with no log file; a new checkout starts blank rather than failing its first paint.
2. **Window.** [`App.do_activate`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L488-L520) makes a fullscreen window and a `Gtk.Overlay` with two drawing areas. The Corner can’t be an input target, so its art doesn’t swallow clicks intended for the main drawing area.
3. **Clocked work.** The main timer requests paint every **120 ms**, but [`read`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L211-L263) only samples hardware once per epoch second and rebuilds the orbital surface on a roughly 3 Hz timestamp key. The desk re-reads at most once per second and redraws its surface when the commands change. A separate 40 ms request timer for pixel Chop (~25 Hz target) paints only the overlay; the ASCII fallback uses 120 ms. These are scheduling cadences, not guaranteed monitor frame rates.
4. **Coordinate transform.** [`paint`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L373-L386) uses `min(width / design_width, height / design_height)` and centers the result. The design grid is 240 × 67 cells at 8 × 16, i.e. **1920 × 1072**, inside a nominal **1920 × 1080** render. It bails on zero geometry during startup. [`point`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L545-L550) inverts the transform and floors to cells; if you change one transform, update the other or the calendar’s clickable dates will drift.
5. **Composition.** Paint the base violet; layer the sky, cached Workbench, desk and Solar Instrument; finish with live instrument panels, separators, titles and gauges. `save()`/`restore()` limit the scope of clipping, color state and transforms. In [`paint_corner`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L423-L467), a 408 × 53 opaque surface is enlarged 3× with nearest-neighbor filtering and aligned to the floor; the 159-pixel artwork sits inside a 160-pixel region.
6. **Interaction.** [`clicked`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L588-L599) uses hitboxes for date details, the instrument header and the Corner. [`pop`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L571-L587) unparents a closed popover and clears the active reference. [Scroll and keys](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L551-L570) update the view of history, not its contents.

## Starfield: controlled variation

[`make_stars`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/orbits.py#L166-L174) seeds 224 reusable tuples: local offsets, two slow drift periods, twinkle period, phase, size and curve shape. The old TTY used some of them inside one pane. [`shared_stars.original_count`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shared_stars.py#L12-L17) reproduces its 30%-from-sparse-to-dense reference density. [`_layout`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shared_stars.py#L18-L36) computes the requested `1.10 × count × area ratio`, spreads it over aspect-adjusted strata, and gives each reused star a separate phase. This is a count of placed stars, not a promise about the number visibly lit at every moment.

[`_frame`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shared_stars.py#L38-L63) buckets time at 6 Hz, moves pixels with sine and cosine, and suppresses them when the brightness wave falls below .24. Raising the remaining brightness to each star’s shape controls the length of its glow. Bright stars can get a short cross of halo pixels; dots sharing a palette level are batched into one fill. [`paint`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/shared_stars.py#L66-L78) clips to the L-shaped room outside the Corner *before* scaling, so even halo edges cannot leak into it. Transparent Solar pixels, clear chart windows and the translucent map tint reveal that same backdrop.

**Later chapter · [Two Skies, One Room](v2-Progress-Two-Skies-One-Room#how-the-stars-are-drawn).** The v2 preview keeps this classic recipe and adds a shareable one. Follow a single placement through the shuffle and see why adding stars leaves its phase alone.

## Coordinate and compositing contract

The logical dashboard grid is the coordinate space for layout and hit testing; low-resolution art tiles are an intermediate **pixel lattice**. Cairo paints surfaces using source-over alpha compositing unless explicitly overridden, such as the plot cutout’s CLEAR operation. A dirty-layer timestamp can trigger a new surface without changing source data. Timer callbacks enqueue redraws; the compositor schedules presentation, so neither the 40 ms nor 120 ms interval is a vertical-sync contract. The V1.0.1 text changes occur in the notebook layer and market-card rendering, with no new paint timer or network dispatch.

## Three kinds of time

| Clock | What it controls | Why |
|---|---|---|
| UTC wall clock | Orbit calculation, solar direction, feed timestamps | Must correspond to the actual moment or explicitly selected snapshot. |
| Local timezone formatting | Pacific and India clocks, calendar date, weather schedule | Same instant, different human labels. |
| Monotonic elapsed time | Chop’s timeline, globe camera, fetch/backoff deadlines | A wall-clock adjustment shouldn’t shorten a nap, jump the camera, or extend a retry timer. |

Next: [The shared Workbench](https://github.com/tejas-adg/chops-shop/wiki/The-Shared-Workbench) · [The Earth and the road](https://github.com/tejas-adg/chops-shop/wiki/The-Earth-and-the-Road)
