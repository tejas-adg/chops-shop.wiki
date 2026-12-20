# v2 Progress: Chop Comes Home

19 December 2026 · A developer preview from the [v2 workshop](https://github.com/tejas-adg/chops-shop/wiki/Roadmap-to-v2#the-v2-workshop-feature-owners-and-independent-qa)

First we moved the sky. Then Chop walked back into the room.

In [Two Skies, One Room](https://github.com/tejas-adg/chops-shop/wiki/v2-Progress-Two-Skies-One-Room), we brought the violet background and twinkling stars to labwc. This time the question was whether Chop could come with them and still move like himself. It’s one thing to get the pose right at the end of a walk. It’s another to keep the little pause before he moves again, or the splash when he goes after the ball.

## 🐾 The animation state matrix

The released Cage desktop was our reference. The Corner task mapped the original animation state matrix: entrance and idle poses, activity routes, holds, reversals, interrupted motion, and objects that remember their state. The lamp should still look switched on after Chop has walked away. That persistence is part of the scene, not decoration we can reset between actions.

We started with tests and reference captures, then rebuilt the visual Corner in native C++ with GTK 4 and Cairo over the classic Sky. For parity testing, a harness could choose a known starting state and advance to exact scene times without relying on the mouse. **This was a visual port.** New clicks, focus rules, and changes to what the props do were deliberately left for a later step.

## 🔍 Two jobs, two sets of evidence

The Corner implementation task could read the original source. Independent QA froze its comparison rules before seeing the footage and received renders, timings and test controls, not implementation code. The two tasks answered different questions:

| Check | What we learned |
| --- | --- |
| Independent stepped-frame comparison | All **54 sampled sequences** matched pixel for pixel across **13,344 images**. The comparison included **13,128 motion deltas**, so matching only the final poses would not have been enough. |
| Strict presentation qualification | Still unqualified. Cage and labwc reported different renderer profiles, and the capture records could not establish the exact presentation timing required by the test. A matching PNG is not proof that the screen showed it on time. |
| Live Ubuntu26 run, no recording | The nested labwc preview measured **23.21 presentations per second** in a short run against a **25 fps** animation target. In earlier matched VM runs, neither Cage nor labwc consistently reached 25 fps with recording off. |
| ChopPi, original Cage desktop | A separate passive check saw about **32.3 whole-display updates per second**. The stars and other parts of the desktop can update too, so this does **not** measure Chop’s individual animation rate. |

Those 54 sequences establish how the sampled motion **looks**. They don’t establish coverage of every route or physical-display smoothness. See the [Desktop Regression index](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) for the test design.

## 📺 The almost-too-convincing VHS filter

The first live run had a surprise. Chop kept moving, but the entire preview occasionally flashed. Sometimes the flash took the shape of horizontal bars, and the Ubuntu wallpaper was clearly visible behind them. There was no particular pose that set it off. At a glance it looked like somebody had added a glitch filter on purpose.

This preview has two compositors. **Mutter** draws the outer GNOME desktop and the preview window. **labwc** runs the little desktop inside that window. The surface produced by GTK has to make it through both.

```text
Chop + Sky (GTK 4 / Cairo)
           ↓
    labwc desktop
           ↓
    Mutter window
           ↓
  Ubuntu26 VM display
```

The preview stayed running through the reports, with no restart and no matching error in the live logs. In an isolated copy of the stack, the default path sometimes forwarded the app’s shared buffer directly to Mutter. Diagnostic timing showed **six instances** where the app cleared that memory while Mutter still had it open for reading. If a clear happens partway through drawing a frame, it’s consistent with wallpaper showing through part of the window. The trace establishes the overlap, not which pixels reached the live display at the instant Tejas saw a flash. Seeing the same underlying behavior with Sky alone and with a solid-color client helped separate it from Chop’s animation.

## 💜 A solid window, the same little room

We tested a **preview-only** launcher that disables the nested compositor’s direct buffer forwarding. Labwc instead composites the preview into an opaque output buffer before passing it to Mutter. The app, the animation, and the VM graphics settings were unchanged.

| Isolated check | Original preview | Opaque preview |
| --- | ---: | ---: |
| App clears overlapping Mutter’s access | 6 | 0 |
| Buffer format changes during the resize test | 105 | 0 |
| Average stage paints per second in the separate launcher check | 19.48 | 19.60 |
| Controlled resize checks | 6/6 | 6/6 |

The average paint rates were close; that’s not a claim that every frame was equally smooth. We switched the live window on Ubuntu26 to the opaque preview at **1920×1080, scale 1**. Tejas saw no further glitches in his first look. The original launcher remained available for rollback. Nothing was deployed to ChopPi, and this local preview is not a release.

We can save the VHS filter for a day when we actually want one. For now the violet room has its sky, its little lamp, and Chop.

**What’s next:** keep physical-display cadence as its own check. The mouse and new interactions can be a separate milestone, now that we have a visual baseline.

## ⏱️ What the live preview cost

Before closing the real 1920×1080 opaque preview, we measured the same Acer and Ubuntu26 setup with it running. Then we closed only Chop’s Corner and its nested labwc compositor and measured again. GNOME and VirtualBox stayed up. No screen recording or graphics settings changes were involved.

| Measurement | Preview running | Preview closed |
| --- | ---: | ---: |
| Ubuntu26 · total CPU across 18 virtual CPUs | 11.00% | 10.40% |
| Ubuntu26 · RAM in use | 3,693 MiB | 3,483 MiB |
| Ubuntu26 · Corner plus nested labwc CPU, as a share of one logical core | 13.43% | Not running |
| Ubuntu26 · combined preview resident memory, which can count shared pages twice | 170 MiB | Not running |
| Ubuntu26 · GNOME Shell/Mutter CPU, as a share of one logical core | 5.63% | 3.13% |
| Windows · VirtualBox process CPU, as a share of all 24 logical cores | 13.60% | 11.54% |
| Windows · VirtualBox busiest 3D engine for each sample, average | 11.52% | 4.70% |
| Windows · total CPU | 16.31% | 16.40% |
| Windows · VirtualBox resident memory at the end of the sample | 20.48 GiB | 20.47 GiB |

On the guest, the preview itself averaged **about 0.75% of total CPU capacity**. On Windows, VirtualBox’s process used less CPU and showed less 3D activity after the window closed, but overall Windows CPU and the VM’s resident memory barely moved. The GPU number is a Windows engine counter for the VirtualBox process, not total GPU usage or a frame rate. The 210 MiB guest-wide RAM difference also includes other activity; it is not a claim that the preview alone used 210 MiB.

**Method.** December 20 UTC (December 19 Pacific). Guest windows: 00:57:04.896–00:57:34.909 and 00:58:00.897–00:58:30.903, using Linux CPU and memory counters sampled roughly once per second. Windows windows: 00:56:31.702–00:57:04.369 and 00:59:22.000–00:59:53.796, using cumulative VirtualBox process CPU time and 31 Windows CPU and GPU samples per window. The preview stopped at 00:57:50.873 UTC. These were nearby but not simultaneous windows, with no scripted background workload. The comparison is useful as a snapshot of this setup, not a precise isolation of costs. It does not remeasure presentation cadence, measure the guest GPU, or benchmark a standalone labwc session on real hardware.

### Follow-up: two SSH helpers, not a render

The Acer’s fans were still audible after the preview closed. A separate eight-second check of Linux per-process CPU counters (`/proc/<pid>/stat`) found two instances of OpenSSH’s `ssh-add`, the helper that loads keys into an SSH agent. They were using **99.5% and 98.6% of one logical CPU each**. Together that’s almost two full virtual CPUs, or **11.0% of Ubuntu26’s 18-vCPU capacity** during that follow-up sample. Both helpers predated the preview comparison. Their later readings explain part of the background load, not an exact amount to subtract from the earlier table.

We stopped only those two helpers. Ubuntu26 and the parent SSH agent stayed running, and the fans audibly settled. In separate short Windows samples, the VirtualBox process dropped from **11.6% to 7.4%** of the Acer’s total CPU capacity. The Chop Workbench link uses its own dedicated SSH key and does not rely on the agent; its status check still reached ChopPi afterward.

## Clean repeat: one minute off, one minute on

After stopping the two spinning SSH helpers, we repeated the comparison in the opposite order. The same Ubuntu26 VM stayed running: first with the preview **off**, then with the same opaque **1920×1080, scale 1** preview of classic Sky and Chop’s Corner running by itself. We let it settle before sampling. Each state was measured for at least 65 seconds on both Windows and Ubuntu; the host and guest samples overlapped almost completely. No `ssh-add` processes were seen at either end of either guest window.

| Measurement | Preview off | Preview on |
| --- | ---: | ---: |
| Ubuntu26 · total CPU across 18 virtual CPUs | 0.76% | 1.43% |
| Ubuntu26 · GNOME Shell/Mutter CPU, as a share of one logical core | 1.59% | 7.29% |
| Ubuntu26 · Sky and Corner app CPU, as a share of one logical core | Not running | 10.96% |
| Ubuntu26 · nested labwc CPU, as a share of one logical core | Not running | 4.43% |
| Ubuntu26 · combined preview resident memory | Not running | 169 MiB |
| Ubuntu26 · average total RAM in use | 3,613 MiB | 3,595 MiB |
| Windows · total CPU across 24 logical processors | 4.44% | 7.83% |
| Windows · VirtualBox process CPU, as a share of host capacity | 2.95% | 6.18% |
| Windows · VirtualBox busiest 3D engine for each sample, average | 4.45% | 14.09% |

The preview processes themselves averaged **0.86% of the VM’s total CPU capacity**. The Windows VirtualBox process rose by **3.23 percentage points** of host CPU capacity. The guest sees the app and its compositors; Windows also sees the work VirtualBox does to present the VM, so the two percentages are not interchangeable. The lower whole-guest RAM number with the preview on is background variation in this pair of snapshots, not a memory saving from opening the preview. The 169 MiB is summed resident memory and can count shared pages twice.

**Method.** December 20 UTC (December 19 Pacific). Ubuntu used Linux process and system counters at roughly one-second intervals: **01:14:39.916–01:15:45.231** off (65.32 s) and **01:18:23.594–01:19:28.627** on (65.03 s). Windows used cumulative system and VirtualBox process CPU time plus 65 samples of the VM process’s 3D-engine counters per phase: **01:14:39.945–01:15:46.020** off (66.07 s) and **01:18:23.651–01:19:29.753** on (66.10 s). The engine number is not whole-GPU utilization. These measurements are a single paired run of the nested VM preview, without screen recording. They do not measure frame rate or predict performance on the Pi.
