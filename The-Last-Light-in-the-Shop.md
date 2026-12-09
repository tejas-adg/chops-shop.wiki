# The Last Light in the Shop

**V1.0.3 engineering chapter** · [Full implementation and incident report](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/docs/shutdown-animation.md) · [Deployment](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/docs/deployment.md#optional-opt-in-to-the-shutdown-animation)

The screen dims immediately, then a diagonal wave clears dividers, ink, and art. Each letter scrambles without moving its cell. The violet field and live stars survive the wipe, and the last thing the viewer sees is whatever Chop was already doing. Tejas widened the final opening, not the dog's pose or the camera's target. That version is the one we kept.

## The moment the button answers

On the first physical-button test, one quick tap made the dashboard dim before the diagonal curtain was visibly underway. That instant-looking dip is a receipt: the Shop let Tejas know the press registered before the longer goodbye started.

The tap arrives as Linux `KEY_POWER`; logind asks for an orderly power-off and sends `PrepareForShutdown(true)`. On the first shutdown draw, Cairo darkens the dashboard by 15%, holds that level for 120 ms on the animation clock, then eases it out over 480 ms. Chop's room is drawn after that overlay and stays lit. It's not a monitor brightness change, and it's intentionally absent from the opening. The timings describe the rendering effect, not a measurement from the switch to the screen. [Implementation note](https://github.com/tejas-adg/chops-shop/blob/877f0730319474d07e1b260cd4de65900bfabc15/docs/shutdown-animation.md#the-first-frame-is-the-receipt).

## Read the source in runtime order

| Stage | Tagged source | What to look for |
| --- | --- | --- |
| GTK starts the transition | [GUI orchestration](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/gui/app.py) | The begin/release/cancel callbacks, feed quiescence, monotonic timing and the difference between preview and real power preparation. |
| The shop is separated into layers | [GUI renderer](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/gui/app.py) and [market renderer](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/gui/market_pixel.py) | The rule and art surfaces, intercepted Cairo glyph runs, preserved clip/transform, and the need to get cached labels out of the chart art. The normal GTK dashboard is restored on preview/cancel. |
| The diagonal wave and iris are drawn | [Closing renderer](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/gui/shop_goodnight.py) | `phase` makes the same diagonal fit any aspect ratio. `reveal` converts local age into an alpha ramp. `draw_ink` scrambles visible fixed-width cells only as the front passes. `vignette` uses the live pet focus and a feathered radial mask. |
| The black frame hands control back | [Optional logind bridge](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/gui/shop_power.py) | Asynchronous D-Bus, the Unix FD that represents the bounded delay lock, the readiness deadline, and closing the descriptor after the last frame. The app never calls reboot. |

The visual budget is **about 25 seconds**. The final iris reaches its held size at 22.35 s, pauses for one second, and takes one second to close. Its outer radius at the hold is 96 logical pixels at the reference resolution. The projected dog focus travels with the live scene. The curtain was verified on the actual display, and the return of a new boot was checked separately.

## What went wrong on the first take

The early, 4.63-second rehearsal established that Cairo could get to black and the program could release a simulated logind lock. The slower design initially let the OS enter shutdown early, relying on a later systemd stop hook to keep the graphics session alive. That design passed a simulation but not the real display test. One invocation refused to reboot because the kiosk session was signed in. A subsequent invocation rebooted but cut the picture to black before the viewer saw the animation. These were two failures, not two readings of the same failure.

The correction was to keep the bounded delay descriptor until black, give the 25-second animation a 28-second logind budget on the test Pi, and explicitly use an inhibitor-respecting reboot path. The Shop's own feeds wind down while the animation runs. Linux's final teardown happens afterward. The fix did not involve a kernel change or a broad permission grant.

## Try it without rebooting

```sh
CHOP_OFFLINE=1 sh ./run-shop --preview-shutdown
```

The preview never invokes a reboot or acquires a shutdown lock. It's the safest first test. A compositor smoke test adds evidence for real GTK painting; a real reboot adds evidence for the lifecycle and physical display. Neither a colored screenshot nor a changed boot ID alone proves the farewell rendered in order. See the [full verification matrix](https://github.com/tejas-adg/chops-shop/blob/v1.0.3/docs/shutdown-animation.md#how-we-verified-the-locked-cut) and the older [GTK smoke-test chapter](https://github.com/tejas-adg/chops-shop/wiki/GTK-Smoke-Tests).

## v1.0.4: The Shop Wakes Up

[v1.0.4](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.4) is a graphical startup upgrade, not a new shutdown sequence. After the unchanged ASCII intro, the iris opens on live Chop, then his room and the stars. The dashboard returns from bottom left to top right: artwork, letters, then dividers. Chop starts at a varied, valid point in his animation state graph and keeps moving on his own clock.

The opening was checked on a full Pi reboot. To test just the GUI without restarting the machine, run `sh ./run-shop --startup-smoke`. See the [tagged startup notes](https://github.com/tejas-adg/chops-shop/blob/v1.0.4/docs/startup-animation.md) for details.

**Creative direction:** A.M. Tejas. **Engineering and documentation:** Chop Dot.
