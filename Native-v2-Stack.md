# Native v2 stack and source builds

**Direction, not a release:** The full Chop’s Shop labwc desktop session will be a native C/C++ build, not a wrapper around the Python desktop.

**First working example · 19 December 2026.** The [Sky developer preview](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) uses C++17, CMake/CTest, GTK 4, GIO, Cairo and GTK4 Layer Shell. We ran it on a single nested Wayland output with upstream labwc as a separate process. The installed Sky client has no Python runtime dependency. Login, other outputs and packaging remain separate work.

| Layer | v2 target |
| --- | --- |
| Compositor | Upstream [labwc](https://labwc.github.io/) (C, Wayland/wlroots) runs as a separate process. Use its configuration and public protocols, not a fork or private compositor internals. |
| Shop logic | C++ for scene state, stars, Corner, calculations, data feeds, Workbench and lifecycle. C++17 is the proposed starting baseline. Port each observable behavior and validate it against Cage; no Python or PyGObject required by the installed session. |
| Native UI | [GTK 4 C API](https://docs.gtk.org/gtk4/) and [GIO](https://docs.gtk.org/gio/) for windows, input and desktop integration; [Cairo](https://www.cairographics.org/manual/) and PangoCairo for the room and text. Call the [GTK4 Layer Shell C API](https://github.com/wmww/gtk4-layer-shell) from C++ to place Shop behind app windows. Calling the native APIs directly does not in itself change the drawing or improve accuracy. |
| Build and tests | Proposed CMake/CTest and pkg-config, clean build environments, staged installs, dependency manifests and pinned test setups. The offline Python screenshot comparator is a separate test tool, not shipped with the desktop. |
| Integration | Freedesktop entries, XML, themes and package metadata remain configuration. Keep seat, display-manager and power/service integration behind distro-specific adapters. |

## Separate installation paths

- **Portable app:** keep the current Python/GTK/Cairo app separately packaged. It opens as a normal window inside an existing desktop, never launches labwc and does not require a layer-shell protocol. We can add a native app host later; the native session must not depend on this Python package.
- **Native session:** install a native entry point and its own assets, then select Chop’s Shop at login. Installing it must not change the default session.
- **tmux dashboard:** remains a separate terminal experience.
- **Pi image:** uses the native session plus Pi-specific boot, shutdown and recovery policy. Source-building a session does not require the Pi image.

## Port and verify in small slices

1. Preserve Cage as the independent reference. Pin build, display, clock and feed inputs; keep the held-back output examples separate.
2. Stage a native layer under ordinary windows. Open Terminal and GIMP, then restart only Shop and verify the windows survive. Port color and seeded twinkle first.
3. Port one feature at a time, retaining approved artwork and validating timing, units and offline behavior. Cover Corner, Workbench, weather, maps, globe lighting, Solar and power scenes. The boot reveal shows live data from the first exposed frame; shutdown covers the live desktop including the progress bars.
4. Start with Debian-family amd64 and arm64, then verify another GNU/Linux distribution with its own dependency manifest. Test GCC and Clang where available. Distro support requires evidence from a clean build, staged install, login and recovery, not just a successful compile. Verify physical Pi boot separately.

Source portability is the goal, not a claim of universal distro support. Labwc and the graphics, seat and integration dependencies need compatible versions. Use distro packages or pinned upstream source builds and document that combination.

[Roadmap to v2](Roadmap-to-v2) · [Independent desktop regression testing](Desktop-Regression)

See [upstream test integration](Upstream-Test-Integration) for version-matched dependency controls and the first VirtualBox run.

The [native session acceptance kit](Desktop-Regression-Native-Session) now documents the runnable package and public-entry checks, including the [portable app isolation cases](Desktop-Regression-Portable-Isolation). The product port itself is still separate.
