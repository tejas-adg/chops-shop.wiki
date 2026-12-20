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
