# Does the window actually open? GTK smoke tests

A **smoke test** is a short integration check: start the real application, make it exercise its essential paths, then stop. An offscreen PNG can tell us Cairo drew something. It cannot tell us that GTK allocated and mapped the window, scheduled draw callbacks, layered the Corner correctly, or could construct a popover. This test crosses those boundaries without taking over the live ChopPi display.

**Scope:** [Chop's Shop v1.0.2](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.2). The smoke mechanism is unchanged from v1.0.1.

## What actually runs

1. [The CLI](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L616-L635) parses `--smoke` and runs the same `Gtk.Application` used by the normal GUI. `--check-render` is a separate branch: it draws straight into a Cairo image surface and writes a PNG without mapping a GTK window. Do not combine the two flags; the PNG branch takes precedence.
2. [`do_activate`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L488-L520) creates the fullscreen window and two `Gtk.DrawingArea` widgets inside a `Gtk.Overlay`. The base drawing area owns the input controllers; the Corner overlay has `can_target=False` so it does not intercept a click. The application schedules its usual model/read/paint work and registers the smoke verifier on a **1,500 ms** GLib timeout. That is a scheduling delay, not a benchmark or frame-rate guarantee. See [GTK's DrawingArea](https://docs.gtk.org/gtk4/class.DrawingArea.html) and [GLib timeout semantics](https://docs.gtk.org/glib/func.timeout_add.html).
3. [`verify`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L600-L614) runs on the event loop and asserts the conditions below. It pops down the test popover, logs `GUI_SMOKE_OK` and exits the application. The production path does not schedule this verifier.

| Probe | Exact condition |
| --- | --- |
| Main render | At least one draw, plus non-null sky, desk, and Workbench surfaces. An empty notebook must still supply a surface. |
| Calendar boundary | `event_day(0,0)` returns no date for a cell outside the day grid. This is a boundary assertion, not a test of all date cells. |
| Overlay hit testing | Corner cannot be an input target; a GTK widget pick near the bottom-left returns the base drawing area. No synthetic mouse event is sent. |
| Strict native sky | With `CHOP_EXPECT_PIXEL_SKY=1`, the native Solar Instrument still exists and has painted at least twice. |
| Strict native Corner | With `CHOP_EXPECT_PIXEL_CORNER=1`, the native Corner still exists, has painted at least three times, and is less than 20% of the base drawing area's height. |
| Popover | Call the real [popover constructor](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L571-L586) with a test title/body and fixed anchor; confirm the active reference, then dismiss it. This does not assert visual placement or simulate picking a date. |

## Run it in isolation on a Pi

From a **clean checkout**, as an ordinary user, with the [system dependencies](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/README.md#run-it) plus Cage and D-Bus tooling installed. Do not point this test at your everyday Shop runtime directory. This uses [Cage](https://github.com/cage-kiosk/cage) as a disposable Wayland compositor with a headless wlroots backend; GTK still gets a real Wayland window lifecycle. No monitor or physical input device is claimed.

```sh
probe=$(mktemp -d)
mkdir -m 700 "$probe/runtime" "$probe/cache"

env -u DISPLAY -u WAYLAND_DISPLAY -u WAYLAND_SOCKET \
  XDG_RUNTIME_DIR="$probe/runtime" XDG_CACHE_HOME="$probe/cache" \
  CHOP_CORE="$PWD/core" CHOP_OFFLINE=1 PYTHONOPTIMIZE=0 \
  GDK_BACKEND=wayland GTK_A11Y=none GSK_RENDERER=cairo \
  WLR_BACKENDS=headless WLR_LIBINPUT_NO_DEVICES=1 WLR_RENDERER=pixman \
  CHOP_EXPECT_PIXEL_SKY=1 CHOP_EXPECT_PIXEL_CORNER=1 \
  timeout 12s dbus-run-session -- cage -- \
  /usr/bin/python3 -B -u gui/app.py --smoke >"$probe/gtk-smoke.log" 2>&1
rc=$?
cat "$probe/gtk-smoke.log"
test "$rc" -eq 0 && grep -q '^GUI_SMOKE_OK:' "$probe/gtk-smoke.log"
```

The fresh cache matters: `CHOP_OFFLINE=1` suppresses background feed workers, **not reads of an existing cache**. `PYTHONOPTIMIZE=0` keeps Python assertions enabled. The temporary directory retains the diagnostic log for inspection.

**Success means both a zero exit and the final marker.** `CHOP_GUI_READY` and `PIXEL_CORNER_READY` are progress messages, not the verifier's verdict. If a callback fails, look for a traceback and use the outer timeout to bound the run; a missing marker is never a pass. A headless run may report absent Xwayland or a DRM file descriptor and still pass the native Wayland path. It does not verify X11 compatibility.

## Which check answers which question?

- **Unit and regression tests:** Do our timeline, palette rules and label-fit invariants hold at controlled inputs?
- **Offline Cairo render:** Does this composition produce a real image we can inspect?
- **GTK smoke:** Does the native window actually map, paint and create a popover with the expected layers?
- **Live acceptance:** Does the hardware display, keyboard/pointer, session startup, and longer-running dashboard behave as intended on the target installation?

Use the [verification guide](https://github.com/tejas-adg/chops-shop/wiki/Verification-and-Failure-Modes) for the broader matrix. This isn't a pixel-diff test, long-run soak, accessibility audit, feed check or cold-boot guarantee.
