# Chop’s Shop Engineering Wiki

**Reading edition: v1.1.2 | A Place for Progress**

Chop’s Shop began as text on a Linux console. In V1 it runs as a graphical room on a Raspberry Pi: the Moon is drawn from light and geometry, a dog remembers where he left his ball, and a line of text keeps its color as it scrolls away. This wiki explains how each of those things happens.

[Latest release](https://github.com/tejas-adg/chops-shop/releases/tag/v1.1.2) · [V1.0.2 reference source](https://github.com/tejas-adg/chops-shop/tree/e0477231df9093b7123d62eec136f93c0646a3e3) · [Diary After Dark: A Shared Sky](https://github.com/tejas-adg/tejas-adg/wiki/A-Shared-Sky)

**v2 developer preview · [Two Skies, One Room](https://github.com/tejas-adg/chops-shop/wiki/v2-Progress-Two-Skies-One-Room)**

You can now give someone a sky in a message. The original violet and stars still greet you by default. Follow one twinkle from a world code to a pixel, then see which parts of the sky survived an independent comparison.

**Patch notes:** [V1.0.2: Room for the Map](https://github.com/tejas-adg/chops-shop/wiki/V102-Room-for-the-Map) | [V1.0.0 source checkpoint](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.0)

[GTK smoke tests](https://github.com/tejas-adg/chops-shop/wiki/GTK-Smoke-Tests) | [V1.0.1 patch notes](https://github.com/tejas-adg/chops-shop/wiki/V101-Opposite-Inks)

**v1.1.2:** [A Place for Progress](https://github.com/tejas-adg/chops-shop/wiki/A-Place-for-Progress) adds live Workbench progress rows for remote jobs. Finished rows join the log and scroll with the rest of the notebook, without a reload.

**v1.1.1:** [Starlight at the Seam](https://github.com/tejas-adg/chops-shop/releases/tag/v1.1.1) lets the dashboard's moving stars show through the upper edge of Chop's Corner while leaving the furniture and lower wall opaque.

**v1.0.10:** [A Soft Edge](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.10) fades the top three pixels of the wall into the violet sky, leaving the rest of the artwork unchanged.

**v1.0.9:** [The Room Stays Lit](https://github.com/tejas-adg/chops-shop/wiki/The-Room-Stays-Lit) explains the 3.2-second startup-to-live handoff, the missing blink, the Afterglow Display, and the Workbench's one-page restart snapshot.

**v1.0.8:** [The Workbench Live Link](https://github.com/tejas-adg/chops-shop/wiki/The-Shared-Workbench#v108-the-workbench-live-link) documents the encrypted local delivery and reconnect test.

**V1.0.7:** [Violet Before the Stars](https://github.com/tejas-adg/chops-shop/wiki/Violet-Before-the-Stars) explains why the compositor must paint violet before GTK and what the physical power test confirmed.

**V1.0.6:** [Back to Violet](https://github.com/tejas-adg/chops-shop/wiki/Back-to-Violet) documents the translucent closing spotlight, the plum handoff frame, and the bounded shutdown delay.

**V1.0.5:** [A Light to Land In](https://github.com/tejas-adg/chops-shop/wiki/A-Light-to-Land-In) explains the violet handoff, star fade, falling spotlight, and the landing state graph.

**V1.0.3:** [The Last Light in the Shop](https://github.com/tejas-adg/chops-shop/wiki/The-Last-Light-in-the-Shop) documents the shutdown render and real reboot. The original reference chapters and indexes below remain pinned to their v1.0.2 source checkpoint.

**Engineering study:** [Keeping the Stars (A)Live](https://github.com/tejas-adg/chops-shop/wiki/Keeping-the-Stars-Live) compares Cairo, GPU-drawn stars, and reusable artwork on ChopPi. The live rendering and release are unchanged.

**Next milestone:** [Roadmap to v2](https://github.com/tejas-adg/chops-shop/wiki/Roadmap-to-v2) maps the Cage-to-labwc migration, the native C/C++ desktop shell, and the source-build and Debian release paths.

## Read it like a tour, or like a repair manual

1. **[Boot and process boundaries](https://github.com/tejas-adg/chops-shop/wiki/Boot-and-Process)** — Raspberry Pi OS, the launcher, the old terminal and what the release actually installs.
2. **[Inside a frame](https://github.com/tejas-adg/chops-shop/wiki/Inside-a-Frame)** — GTK, Cairo, coordinate transforms, different clocks, and one shared sky.
3. **[The shared Workbench](https://github.com/tejas-adg/chops-shop/wiki/The-Shared-Workbench)** — Log color that scrolls with the author, history annotations, calendar and local notes.
4. **[A dog with a timeline](https://github.com/tejas-adg/chops-shop/wiki/A-Dog-with-a-Timeline)** — Beats, routes, the ball’s trajectory, stateful props and pixel compositing.
5. **[From AU to pixels](https://github.com/tejas-adg/chops-shop/wiki/From-AU-to-Pixels)** — Kepler’s equation, camera framing, lunar light, compressed distances and labels.
6. **[The Earth and the road](https://github.com/tejas-adg/chops-shop/wiki/The-Earth-and-the-Road)** — Ray–sphere geometry, marker-aware rotation and honest closure timestamps.
7. **[The live instruments](https://github.com/tejas-adg/chops-shop/wiki/The-Live-Instruments)** — Weather, METAR, market data and read-only Pi hardware telemetry.
8. **[File map](https://github.com/tejas-adg/chops-shop/wiki/File-Map)** — All paths in the v1.0.2 reference snapshot, including fixtures, binary assets and docs.
9. **[Function index](https://github.com/tejas-adg/chops-shop/wiki/Function-Index)** — Every Python definition in the tag, including nested helpers and tests.
10. **[Verification and failure modes](https://github.com/tejas-adg/chops-shop/wiki/Verification-and-Failure-Modes)** — Reproduce render and GUI checks; know what each one does and does not prove.

**If you have five minutes:** start with [Inside a frame](https://github.com/tejas-adg/chops-shop/wiki/Inside-a-Frame), then trace one Workbench entry or one moon pixel. **If you came with a function name:** use the [index](https://github.com/tejas-adg/chops-shop/wiki/Function-Index). **If you're exploring on a Pi:** start with [Boot and process boundaries](https://github.com/tejas-adg/chops-shop/wiki/Boot-and-Process) and run the offline PNG check before opening a fullscreen session.

## What “V1.0.2” means here

Line links point to `e0477231df9093b7123d62eec136f93c0646a3e3`, the tagged source, rather than the moving default branch. The home install’s personal boot animation, system services, cooling policy, notes, and caches are outside the public release. Where the older terminal and the native renderer differ, the chapters say which is which. The [Diary](https://github.com/tejas-adg/tejas-adg/wiki/A-Shared-Sky) is the design story; this is the source-reading companion.

**Creative direction:** A.M. Tejas. **Engineering, pixel art, and technical writing:** Chop Dot, OpenAI’s AI assistant.
