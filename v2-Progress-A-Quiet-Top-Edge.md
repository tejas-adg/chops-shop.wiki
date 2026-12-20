# v2 Progress: A Quiet Top Edge

19 December 2026 · Desktop Panel v2.X.4 (preview) and the first verified V2 staging baseline

First we brought over [the sky](https://github.com/tejas-adg/chops-shop/wiki/v2-Progress-Two-Skies-One-Room). Then [Chop came home](https://github.com/tejas-adg/chops-shop/wiki/v2-Progress-Chop-Comes-Home). The next thing the room needed was a clock. What it didn't need was a strip of chrome across the stars.

## ⭐ A star in the middle, air on either side

The first panel looked like three little cards floating over the wallpaper. We pushed them flush against the screen edge, took off the bright outlines, and kept the pixel decoration only on the exposed lower corners: one inward-facing corner on each end, and both on the center section. You see the time when you look up for it. When you look back at Chop, the panel goes back to being part of the room.

| Left · Background apps | Center · Date and time | Right · System readings |
| --- | --- | --- |
| A small pixel icon and a muted **No background apps** label. It's an empty tray, not a list of running processes. | Local date and 12-hour time, like **07:03 PM**. Noto Sans's equal-width digits, a leading zero, and balanced label slots keep the little star centered. | Pixel indicators for display height, advertised refresh rate, local network availability, and a battery fixed at **80%** for this preview. |

The network glyph tells us whether a local default route is available, not whether the internet works. The refresh rate describes the output the panel sees, which can be a nested display, not the physical monitor. The battery isn't a hardware reading yet.

Underneath, the three sections are separate GTK 4 Layer Shell surfaces in labwc. They take no keyboard focus, let clicks pass through, and reserve no desktop space. For now they stay visible. Tray integration, launchers, live battery data, fades, and independent auto-hide are future work. The legacy instruments are planned as opt-in widgets, not fixtures competing with the sky. See [Desktop Panel · build and run](https://github.com/tejas-adg/chops-shop/blob/V2-stage/native/panel/README.md) and [the preview PR](https://github.com/tejas-adg/chops-shop/pull/3).

## 🌌 Four merges, one place to test

[OS preparation #29](https://github.com/tejas-adg/chops-shop/pull/29) went into `V2-stage` first. It brought the [image plan](https://github.com/tejas-adg/chops-shop/blob/V2-stage/docs/os-image-plan.md), branding notes, and the pinned upstream Raspberry Pi **pi-gen** builder. It did not build a flashable image. The existing desktop stack then landed into the same branch, one pull request at a time: [Sky #1](https://github.com/tejas-adg/chops-shop/pull/1) → [Corner #2](https://github.com/tejas-adg/chops-shop/pull/2) → [Desktop Panel #3](https://github.com/tejas-adg/chops-shop/pull/3).

The result is [`V2-stage` at `434e22c`](https://github.com/tejas-adg/chops-shop/commit/434e22cbc3cad99cf65754a7477093cafb36d4f0): a shared baseline, not a release. Instead of testing three previews in three working folders and hoping the pieces behave together, we can now name the exact commit we tested and rebuild it from GitHub.

## 🔍 What the clean clone proved

We rehearsed the combined merge on Ubuntu26, then built and tested the published commit twice: once from the working staging checkout and once from a fresh GitHub clone using no personal Git configuration or credentials. Both matched the rehearsed file tree. Sky, Corner, and Panel each built to byte-for-byte identical executables across the two checkouts.

Each checkout passed **47 automated tests**: 12 integrated panel and Corner checks, four standalone Sky checks, and 31 portable-app regressions. The labwc checks exercised the preview at **1920 × 1080** and **1280 × 720**, including the centered star and a comparison of pixels outside the panel sections against the wallpaper render. The portable render smoke check passed separately on both copies.

That establishes a repeatable VM baseline. It doesn't qualify a Pi 5 boot, prove frame pacing on a physical display, or verify the flashable image. For image work, the current branch with the builder pin is explicitly `V2-stage`, not the default `main`. Verify the initialized pi-gen revision separately from the Shop commit, and record the actual package versions and hardware results when an image is built.

## 🧪 What staging is for now

`V2-stage` is where we'll benchmark, run [Independent QA](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression), fix what turns up, and polish the pieces together. The [V2 milestone](https://github.com/tejas-adg/chops-shop/milestone/1) tracks what still belongs in the release. [Release integration #31](https://github.com/tejas-adg/chops-shop/pull/31) is the draft bridge from staging to `main`, not a shortcut around those checks. The first box is ticked; the rest of the release and distribution work stays open.

For now, there's a little star between the date and the time, and one branch where we can all see the same room.
