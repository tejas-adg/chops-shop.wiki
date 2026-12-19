# Keeping the Stars (A)Live

*An engineering study on ChopPi · December 10, 2026*

Chop’s Shop has a lot of little clocks. The stars twinkle, Chop goes about his business, the solar instrument follows its model, and the Earth, traffic, and market views work from their own inputs. The question wasn’t whether we could make any of that look smoother in a recording. It was whether the Pi could draw the same live room with less work on the CPU.

The short answer: **moving the stars to the GPU worked, but GPU drawing alone didn’t save CPU. Reusing already-drawn artwork helped in a controlled preview. We kept the live desktop and its original rhythm.**

## Three jobs between the art and HDMI

- **GTK** owns the windows, widgets, input, and scene. Chop’s Shop’s custom artwork uses **Cairo** to paint on the CPU in the current build.
- **GSK**, GTK’s rendering layer, turns the scene into frames. Its OpenGL backend can draw supported primitives on the GPU, or combine textures that came from a CPU painter. Uploading a finished Cairo surface doesn’t move the original painting to the GPU.
- **Cage** presents the fullscreen app and handles input. It uses Linux **DRM/KMS** to configure and drive the display. KMS can put an existing image on the monitor; it doesn’t know where to draw a star, how to calculate an orbit, or what Chop is doing. The violet-patched Cage and the boot handoff stayed the same throughout this study.

On the live 1080p desktop, one 30-second baseline put the **whole Pi at 10.5% CPU**, averaged across all cores. The app contributed **7.7 percentage points**; Cage contributed **1.1**. V3D’s render engine was busy **5.5%** of the time, with the driver listing Cage as the owner of those graphics connections. That counter measures engine busy time, not HDMI scanout.

## Experiment 1: Give GTK the stars, not a painting of the stars

The star generator already knew the positions, brightness levels, palette, clip boundaries, and timing of every twinkle. We reused that logic. In the trial, GTK received little colored rectangles instead of a freshly painted Cairo star bitmap. The Pi’s V3D GPU rasterized those rectangles. The CPU still computed where they went.

GTK’s first attempt silently fell back to Cairo: on this particular GTK/Mesa combination, its default Wayland EGL query returned no usable configuration. A compatibility adjustment scoped to the test app let the driver offer its supported configurations. We confirmed GTK’s OpenGL renderer, the V3D hardware, and real render work attributed to the app. There was no kernel change, and no system graphics library was replaced.

The result was a useful surprise. The trial ran on the physical display, but **whole-Pi CPU was 12.1%** in its 30-second sample, compared with **10.5%** in the earlier baseline. Most of the room was still being painted with Cairo. Adding a GPU path for one layer didn’t guarantee that the rest of each frame would become cheaper. Those were separate real-world spot checks, so they showed the direction we saw, not a controlled estimate of the penalty.

## Experiment 2: Reuse an unchanged texture

The next test handed GTK separate textures for the notebook, desk, and solar drawing. An unchanged surface kept the same texture instead of being painted into the main drawing area again on every refresh. In the smoke test, the notebook and desk each uploaded once. When the solar drawing changed, its texture updated. The stars still twinkled from the same program, and Chop still ran on his own animation clock.

This cache held **current pixels in memory**, not extra files on the SD card, prerecorded frames, or an animation loop. There is still a cost to retaining textures in memory, and the animated content still has to be drawn when it changes.

We ran each configuration twice on the same Pi in a separate **1280 × 720** graphical session. Each measurement lasted about **15 seconds** after a short warm-up, with the same local test inputs and live network feeds disabled. The CPU column is **app CPU as a share of all cores**. It is not the whole-Pi reading shown above.

| Rendering path | App CPU | App V3D render-engine busy time | Chop’s Corner paints/sec |
| --- | ---: | ---: | ---: |
| Original Cairo | 10.8% | 0.0% | 20.1 |
| OpenGL with GPU-drawn stars | 22.1% | 3.9% | 19.0 |
| OpenGL with GPU-drawn stars and reusable artwork | 6.1% | 6.9% | 24.9 |

The sampled notebook pixels matched between the OpenGL variants. The top-right sample had small pixel differences, so this wasn’t a claim of pixel-perfect rendering across the entire room. The isolated result is evidence that reusing artwork can help. It isn’t a measured saving at 1080p on HDMI, and we didn’t measure power.

## What we chose to keep

Around 20 paints per second in the test gave Chop a rhythm Tejas liked. It felt right for the pixel art. There was no reason to ship a new rendering path just to make that number bigger, especially when it hadn’t been verified at the live resolution.

ChopPi stayed on the original renderer. The stars, Chop’s Corner, solar instrument, Earth, local traffic, and market board remain programmatic and update from their own state or inputs. We didn’t replace them with recorded loops or freeze any live instruments. The GPU prototype and rollback build are saved for reference, and there’s no new release from this study.

If a future distribution offers a higher frame rate on capable hardware, the useful promise is the **same live room with a different cadence**. It should be an option earned by testing on that hardware, not a requirement for running the Shop.

**19 December 2026 · [Two Skies, One Room](v2-Progress-Two-Skies-One-Room)** picks up a different thread. Could we keep the original Cairo sky when ordinary windows move above it, and could someone else replay a favorite twinkle from a short code? The Pi measurements here belong to the earlier rendering study.

**Related:** [Inside a frame](https://github.com/tejas-adg/chops-shop/wiki/Inside-a-Frame) · [Violet Before the Stars](https://github.com/tejas-adg/chops-shop/wiki/Violet-Before-the-Stars) · [GTK drawing model](https://docs.gtk.org/gtk4/drawing-model.html) · [Linux DRM usage counters](https://docs.kernel.org/next/gpu/drm-usage-stats.html)
