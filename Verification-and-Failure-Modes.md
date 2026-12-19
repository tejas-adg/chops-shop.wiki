# Verification and failure modes

Run tests from the source checkout using its documented system interpreter. You can inspect the animation engine without talking to outside services or changing the Pi’s boot settings.

```sh
/usr/bin/python3 -m unittest discover -s gui -p 'test_*.py'
CHOP_OFFLINE=1 sh ./run-shop --check-render /tmp/chops-shop-v1.png
CHOP_OFFLINE=1 CHOP_EXPECT_PIXEL_SKY=1 CHOP_EXPECT_PIXEL_CORNER=1 sh ./run-shop --smoke
```

**Unit tests** validate rendering-independent motion invariants: unique route signatures; observed catalog reachability across multiple seeded runs; center, props and ball bounds; connected beats and max speeds; sleep and wet-retrieval continuity; durable room switches; and equal results at the same age when frames are skipped. [Read the six tests](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/test_pixel_corner_motion.py#L12-L123). The stage bounds constrain nominal dog center and coordinates specified by the assertions; they are not automatic pixel-perfect checks of every silhouette. Note also that the historical test has both an older one-axis threshold and a fixed 450 floor, in addition to explicitly expecting 900. Those checks alone don’t define the reported two-axis design comparison.

**Headless PNG** runs the same `Shop` paint methods onto a 1920×1080 Cairo surface, without opening a window. [Check the CLI branches](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L612-L630). Look for `RENDER_OK` and both `PIXEL_*_HEADLESS_OK` lines to distinguish the intended pixel paths from fallback art. A single snapshot can check layering, clipping and layout, not frame cadence or interaction. Offline stops network threads, not cache reads. Use an empty, private XDG cache and copied core with only fictional input fixtures for shareable captures.

**GTK smoke** requires a working graphical session or headless compositor setup. [`verify`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L600-L611) checks actual paints, the main layers, non-targetable overlay hit-testing and a popover. The expectation flags require the native paths rather than letting a fallback pass unnoticed. It does not test cold boot, repeated hours of operation, every external feed, accessibility or physical input devices. V1 release validation used motion tests, a clean-state PNG and an isolated graphical smoke; this wiki does not imply a new production deployment.

**V1.0.2 release matrix:** Six timeline tests and four presentation tests passed on Raspberry Pi OS with the system GTK/Cairo bindings. Color tests sweep 65 phases and exercise the annotation viewport boundary. Layout tests cover a full name, ellipsized name and omission at decreasing widths; provider fixtures exercise optional names and cache compatibility without contacting quote providers. Without GTK/Cairo, the four presentation tests report skips rather than pretending to validate fonts. Offline PNG and isolated Cage/Wayland smoke checks passed. See [GTK smoke tests](https://github.com/tejas-adg/chops-shop/wiki/GTK-Smoke-Tests) for the isolated command and assertion-by-assertion walkthrough. The smoke uses the native Wayland backend; headless Xwayland/DRM warnings do not indicate that the tested native GTK path failed.

| Symptom | First thing to inspect |
| --- | --- |
| System Python cannot import GTK/Cairo | Install the tagged README packages; do not run as root or widen device permissions. |
| No display, or no Wayland seat | Check session/seat, not app color or layout. Use headless PNG without a session, or Cage from a local logged-in text console. |
| Blank Workbench | It starts empty without `status.log`; add temporary fictional entries to a private test core. |
| Some art looks like a terminal | Inspect `CHOP_ASCII_*` and stdout for a fallback message; run the smoke with both native expectation flags. |
| Weather reports cached or old; market footer seems current but quote looks old | Check the clock semantics per panel; cache age, fetch timestamp, and upstream quote/report age are different. |
| A planet name goes missing near another | The inner label placement can omit labels if none of its non-overlapping placements fit; the coordinate is unchanged. |
| Want to investigate the old console gradient | Start the portable tmux preview. It uses ANSI; the old `workbench-smooth.py` direct framebuffer mode is a historical implementation, not needed by either launcher. |

When testing visual changes, compare the same time and seeded state first, then let the instrument run at several times. A screenshot can make a camera look excellent just because Mars happened to fit that evening.

[Back to the wiki home](https://github.com/tejas-adg/chops-shop/wiki)

**V1.0.3 follow-up:** [The Last Light in the Shop](https://github.com/tejas-adg/chops-shop/wiki/The-Last-Light-in-the-Shop) covers opt-in shutdown integration, the failed real handoff and the final validation. This chapter's original source anchors remain on v1.0.2.

**v2 example.** [How we checked a particular twinkle](v2-Progress-Two-Skies-One-Room#how-we-checked-a-particular-twinkle) follows one requested time through a native presentation receipt and a separate output copy. It explains why even an exact PNG cannot establish a reset on the reference application.
