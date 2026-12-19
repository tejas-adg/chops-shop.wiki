# Roadmap to v2: From Kiosk to Desktop

**Decision** · The full v2 session is native C/C++ on upstream labwc. The portable app and tmux dashboard stay separate. See the [native stack and source-build plan](Native-v2-Stack). This page describes the roadmap. v1.1.2 remains the released desktop application.

The test is simple to describe: open GIMP and a terminal as independent windows. Move, switch, minimize, maximize and close either one. When they move away, Chop is still in his room, the stars are still twinkling, and the Workbench hasn’t missed a note. This is a real login session, not a fullscreen Shop window with a launcher pasted over it.

**19 December 2026 · [Two Skies, One Room](v2-Progress-Two-Skies-One-Room)** follows the first native background from a nested labwc window to a shareable sky. The preview covers violet and the stars. The exit tests below still apply to the full session.

- **Keep:** the artwork, programmatic animation, intended cadence, visual timing, typography, Chop’s behavior, Workbench protocol, Cairo, and the violet handoff aesthetic.
- **Change:** who owns the screen, where the Shop surface lives, how apps launch, how focus and sessions work, and how we install, test and recover the system.
- **Do not require:** a compositor fork, a GPU rewrite, a fork of Debian, a preconfigured public SSH account, a public image before its checks pass, or a migration of the working kiosk as the first test.

## What exists today

Source baseline: [v1.1.2, commit d4b4484](https://github.com/tejas-adg/chops-shop/tree/d4b4484f47388b460ee87ba40f85cd5dd4a414e6). This is the commit behind the release tag, not the older v1.0.2 wiki reference. The reference ChopPi installation and the public source are not identical: the Pi has a system-installed appliance deployment and separately configured boot and console integration. The source ships a launcher and optional kiosk examples; it does not reproduce that entire machine.

```text
v1 appliance (today)
Pi firmware → Raspberry Pi OS Lite / systemd → ASCII intro
  → local kiosk service → violet-patched Cage → fullscreen GTK Shop

v2 session (target)
Linux + logged-in user seat → Chop's Shop session entry → labwc
  ├─ violet background and the Shop desktop layer
  ├─ independent app windows, e.g. Terminal, GIMP, file manager
  └─ window rules, decorations, focus, stacking, input and outputs
```

Cage already provides Wayland. We are porting Shop from Python to C/C++, while keeping the GTK/Wayland and Cairo drawing architecture. GTK passes surfaces to the compositor; Cairo continues to paint the Shop. labwc supplies the window policy Cage deliberately omits. It uses wlroots and the system display stack; Chop’s Shop does not speak directly to KMS or claim the GPU for itself.

### What languages will we use?

**Full session:** native C++ with public C APIs for GTK 4, GIO, Cairo, PangoCairo and GTK4 Layer Shell. Upstream labwc stays a separate C compositor. C++17 and CMake/CTest plus pkg-config are the proposed starting tools. The full session has no Python/PyGObject runtime requirement; XML, themes, desktop entries and packaging are configuration. The existing portable app and tmux dashboard are separate.

## Source map: keep, extract or replace

Paths on the left exist in the source baseline. Paths on the right are proposals, not files that exist today. Initial extraction is behavior-preserving; make each stage reviewable before changing roles or visuals.

| Current source and responsibility | v2 translation and boundary |
| --- | --- |
| [`run-shop`](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/run-shop) validates five core helpers, rejects root, and executes system Python. | Preserve the legacy portable CLI. Add a separate compiled shell and opt-in labwc session launcher; the session package does not depend on the legacy Python app. |
| [`gui/app.py` activation](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/gui/app.py#L832-L919): `App.do_activate` builds one GTK window, main drawing area and Corner overlay; calls `fullscreen()` and grabs focus. | Build a native GTK layer-shell host below normal apps. Keep the scene state separate. No fullscreen app fallback on unsupported desktops. |
| [`gui/app.py` update and interaction](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/gui/app.py#L1073-L1218): `draw_pad`, `update`, `update_corner`, `point`, `clicked`, `scrolled`, `key`, and `pop`. | Move dimensions, coordinate transforms, controllers and popup ownership to each view. Keep a single update/model clock and feed set. Test the transition from the current single `pad`, `corner_geometry`, and `Shop.active_pop` fields; don't instantiate one entire Shop per monitor. Keep motion/time advancement independent of paint-call count. |
| `Shop` in `gui/app.py` and `core/{desk-panels,orbits,shop-pet,log-gradient,workbench-smooth}.py` provide canvas/layout, reading, rendering, orbit/terminal art and log colors via `runpy`. | Port the scene models and painters to C++ with Cairo/PangoCairo. Keep installed assets separate from mutable test or user data. |
| `gui/shared_stars.py`, `shop_theme.py`, `pixel_corner_art.py`, `pixel_corner_motion.py`, `solar_pixel.py`, `maps_core.py`, `maps_land.bin`, `traffic_roads.json`. | Reuse pixel art, colors, geometry and live state. No prerecorded loops or renderer swap. The first desktop preview preserves the established ~20 fps Corner feel; only adjust redraw policies from measured traces, not during the host migration. |
| `gui/weather_core.py`, `market_core.py`, `market_pixel.py`, `metar_core.py`, `feed_time.py`, `platform_core.py` plus the map worker in `Shop.feed_loop`. | Port feed adapters with offline fixtures, bounded timeouts and one worker set per session; missing hardware counters or feeds degrade independently. |
| `gui/afterglow_audio.py`, `afterglow_display.py`. | Keep visualizer and opt-in per-user playback-monitor capture. Permission/session environment must stay unprivileged; if audio or the output monitor is unavailable, retain the resting display. No recording, microphone or network upload added. |
| `chop-workbench-progress`, `gui/render_workbench.py`, `workbench_progress_{cli,runtime,history}.py`, `examples/workbench-link/`. | Preserve validation, private tmpfs path and archival events. One live row updates without reload, completed rows merge once into history, even if the Shop restarts in the same boot. Keep the optional listener and Acer helpers out of package defaults; update only the producer/consumer path wiring if needed. |
| `gui/workbench_snapshot.py`; `App.begin_power_goodnight` currently writes visible rows when opted in. | Separate durable user documents from the transient notebook. For ChopPi/v2 defaults keep the live notebook and progress RAM-only, never restore old history after reboot, and do not silently read old snapshots. If supporting this v1 opt-in elsewhere, document it as legacy and keep it isolated from the default. |
| `gui/shop_hello.py`, `live_handoff.py`, `shop_goodnight.py`; `App.begin_opening`, `tick_live_handoff`, `draw_pad`, `begin_goodnight` and `finish_goodnight`. | Port the timing and style. Render live data behind the opening; do not replay saved data or a second animation. Shutdown covers the live desktop and keeps visible progress until covered. Keep no-power previews. |
| `gui/shop_power.py`, `gui/power_lifecycle_integration.py`, `examples/logind-chop-shutdown.conf`. | Retain the mock integration test as a baseline. Design an opt-in session coordinator, not a host-wide timeout change. Desktop logout, reboot and poweroff are different actions. No default inhibitor or logind policy changes on package install. |
| `examples/cage-violet/{chop-shop-cage,60-violet-cage.conf.example,violet-background.patch,test-first-frame}`, `examples/chops-shop.desktop`, `legacy/run-console`, `docs/deployment.md`. | Keep the kiosk wrapper and recovery story. A Cage C patch is not a labwc patch. Add a new Wayland session entry, namespaced config/theme/defaults and startup wrapper. Update the deployment docs to distinguish app, session, kiosk and image. The source-run application desktop entry is not a login-session entry. |
| `gui/test_*.py` and current CLI smoke paths. | Require old tests to keep passing. Add shell role/Wayland protocol probes, real windows and destructive-test isolation on expendable media. Test both ordinary app mode and desktop mode after each boundary change. |

## Session contract and implementation sketch

1. **Opt-in session.** A unique entry in `/usr/share/wayland-sessions/` starts the package-owned `chops-shop-session` as the logged-in user. Set session identity for launcher and portal routing; use an isolated labwc config tree, not the user’s ordinary labwc/GNOME settings. Keep shipped defaults separate from writable per-user overrides. Hold the display manager/seat and D-Bus contracts, including environment propagation; prove nested test sessions do not hijack the host desktop’s activation environment. On a Pi Lite test first use a spare card/real logged-in seat. Do not gain DRM/input access by making devices globally writable or running the desktop as root.
2. **Compositor owns lifetime.** Use tested labwc `--startup` or its autostart to launch a separately supervised Shop. On [labwc 0.8.3](https://github.com/labwc/labwc/blob/0.8.3/docs/labwc.1.scd), `--session` ties compositor lifetime to that child; do **not** attach it to the native Shop painter. A crash should leave GIMP and Terminal open and let the shell restart with a bounded retry. If labwc itself dies, expect its windows to be lost; return to login or console rather than promising transparent restoration.
3. **Host the native drawing.** Call the GTK4 Layer Shell C API before GTK realizes the desktop window. Follow the documented native linking order and probe protocol support. Anchor the desktop layer behind ordinary windows without grabbing keyboard focus; never turn it into a fullscreen app fallback on an incompatible desktop. [Upstream GTK4 Layer Shell](https://github.com/wmww/gtk4-layer-shell).
4. **Input and outputs.** Start with a single selected monitor, then add a per-output view and explicit primary-display switching. Measure pointer hit-testing with black bars, output scaling and fractional sizes. Plain clicks and wheel interactions should work where the Shop is exposed; confirm GTK popovers on the exact build and give keyboard-heavy controls a normal focusable app window if needed. Never compete for focus while another app is active. On output loss or remap, dispose the stale surface/popups and keep the model; no extra feeds, audio streams or duplicate archive consumers. Validate Wayland native app surfaces and XWayland clients independently.
5. **Usable controls before custom polish.** Use labwc’s native window switcher and themeable decorations first; a packaged app launcher plus a small keyboard-accessible Shop menu is enough for the first slice. Launch from proper desktop entries using Gio and a GDK launch context, not interpolated shell commands. Pick a tested taskbar or use a version-verified foreign-toplevel interface later; avoid assuming that every compositor protocol can activate, minimize or enumerate the same things. Preserve client-drawn titlebars; plum/gold defaults apply to the frames labwc actually draws. Ship a supported clipboard, notifications, file chooser, screen lock and output settings combination rather than implementing all of them from scratch. A real Wayland session-lock client is not the same as an overlay. Wire a desktop portal only with verified backend selection, including screenshot/screencast and file chooser separately. [labwc integration](https://labwc.github.io/integration.html) · [Portal configuration](https://flatpak.github.io/xdg-desktop-portal/docs/portals.conf.html) · [Gio launch API](https://docs.gtk.org/gio/method.AppInfo.launch.html).

### Violet from boot to shutdown

- **Boot:** The early ASCII intro belongs to the image profile, not to labwc or a generic Ubuntu/Debian install. On the dedicated Pi, hand over to a passive `#38233C` surface as early as the compositor permits. Preserve the bottom-left to top-right opening style, but stage live data behind the cover and reveal it directly, with no saved-state flash or second catch-up animation. Keep skip and reduced-motion tests. Record the HDMI display from before the handoff through the first true Shop frame. Compare slow storage, slow startup, hotplug and cold boots. If a black gap remains, identify whether it is a modeset, compositor clear or late client. Only consider a small, versioned native change if a reproduced compositor gap cannot be removed with upstream configuration. No blanket promise through hardware mode changes.
- **Deliberate logout or power:** First give the user a normal save/close/cancel path. A Wayland close request is not a guarantee a document was saved; do not kill or obscure apps that still need input. Once the user has cleared apps, start a temporary non-locking closing overlay while the compositor lives, covering the actual desktop including the visible Workbench progress bars. On completion request logout, or system power through standard authorization as appropriate. If animation or authorization fails, surface the result, dismiss the overlay and recover the desktop. Never hide a polkit prompt behind it.
- **External shutdown:** At most best-effort within the available [logind delay](https://systemd.io/INHIBITOR_LOCKS/). No promise of a full 20–30 seconds, no default global `InhibitDelayMaxSec` change, and no animation at the expense of unsaved work. The no-power preview remains testable without a physical reboot.

## Milestones and exit tests

| Order | Concrete change | Gate before going further |
| --- | --- | --- |
| **0. Reproducible v1** | Pin v1.1.2 and record OS, package versions, output, feature flags and offline fixtures; keep the working install and spare recovery card. | Existing unit tests, offline PNG, GTK smoke/opening/goodnight tests pass; record known-good v1 timings and camera capture. |
| **1. First slice: session with ordinary windows** | Stage a native session executable with an opt-in labwc launcher and one layer-shell surface; port the background and seeded twinkle first. | In a disposable nested session, open Terminal and GIMP on top of the live Shop; move/minimize/maximize/close and Alt+Tab. Kill only the Shop and verify both windows survive, then restart the Shop. Ordinary app mode still works. |
| **2. Daily desktop preview** | App launcher, fallback controls, theme, task switching, keyboard/scroll/popovers, monitor adaptation and session accessories. | Test output hotplug, scale, common GTK/Qt and one XWayland app, copy/paste, drag-and-drop, file chooser, screenshots/screencast, lock/unlock, keyboard-only use, offline rendering and keyboard focus. Verify the live stars, dog, solar instrument, map, market and audio are unchanged in comparable views. |
| **3. Pi lifecycle preview** | Dedicated image profile, violet startup, cancellable logout and goodnight, real seat recovery, bounded restart. | Cold-boot captures and several orderly shutdowns on spare Pi media; cancel with an unsaved document; verify fail-safe when shell/compositor/display fails. Workbench live notes/progress test with disconnect/reconnect, completion/retry, same-boot shell restart and next-boot blank history. |
| **4. Release candidate packages** | Build portable app and opt-in session packages; freeze supported versions and data policy; build a reproducible recipe and publishable manifests. | Fresh install, upgrade, rollback, remove and purge on clean Debian arm64/amd64 with an existing session unaffected. Record resource use with matched output and workload, startup time, frame pacing, CPU and memory; no claim of lower CPU without measurements. |
| **5. v2 distribution** | Sign/tag only once the session works end to end, publish install docs and hashes, then consider offering a tested Pi image and pursuing Debian inclusion. | License/data audit and first-boot hygiene complete, tested physical hardware sign-off, known limitations and rollback documented. The image and Debian archive are separate deliverables; neither is required to call the desktop session working. |

Legacy reference checks (not native runtime dependencies): `/usr/bin/python3 -m unittest discover -s gui -p 'test_*.py'`, offline `./run-shop --check-render`, GTK `--smoke`, `--startup-smoke` and `--shutdown-smoke` with test runtime folders and no real shutdown permission. Record screenshots with the same fixtures and clock where possible. Verify useful negatives: missing layer-shell does not hijack the screen, missing optional services produce a useful diagnostic, process restarts do not loop, and unsuccessful updates leave a login or recovery console. VM tests do not certify physical HDMI behavior. Add CTest native unit and integration tests, staged package smoke tests without Python/PyGObject, and independent Cage comparisons; verify the portable app on a desktop without layer shell. Hardware soak should include idle, app use, live progress, network loss and update/reboot. Rollback means selectable original session or known-good spare card, not merely reverting a commit on a dead screen.

## Source builds, Debian packaging and image track

Start with verified Debian-family dependencies on amd64 and arm64. Use the native GTK and layer-shell development/runtime packages, not the introspection bindings as a requirement. Pin versions and publish per-distro source-build manifests; verify Pi OS and additional distributions independently. See [source builds](Native-v2-Stack).

1. **Package the app.** Working name `chops-shop`: legacy portable entry point, Python/GTK/Cairo, core/assets, app desktop entry and user docs. Install immutable packaged files outside user homes; preserve private config, cache and volatile runtime as separate concerns. No compositor, autologin, power integration, service enablement or runtime network activity from package installation scripts.
2. **Package the session.** Working name `chops-shop-session`: own native executable and assets, explicit GTK/Cairo/Pango/GLib/labwc/layer-shell dependencies, no dependency on the Python portable package, namespaced config/theme, session desktop entry, launcher and session defaults. Does not remove or become the default over existing sessions. Optional desktop tools and portal backends should be reviewed as dependencies or recommendations, with a documented degraded mode. Keep Cage optional and separately installable; image-only policy belongs in a different package/stage.
3. **Build a clean Pi image using the same packages.** The [existing OS preparation branch](https://github.com/tejas-adg/chops-shop/blob/ac4c722/docs/os-image-plan.md) is useful for the pi-gen pin and image plan, but predates v1.1.2. Carry the recipe forward onto current source, never replace the code with that older branch. Use [pinned arm64 pi-gen](https://github.com/RPi-Distro/pi-gen) on an eligible Pi OS Lite baseline, a tracked image stage, signed package inputs and a resolved manifest. A builder pin is not an APT package pin. Build from scratch, never clone the home Pi. No seeded personal content, credentials, notes, SSH/host keys, or machine identity. Provision fresh first-boot setup and recovery; release `.img.xz` and SHA-256 separately, not as source Git files. Check [Debian's Pi support matrix](https://wiki.debian.org/RaspberryPiImages) before making any pure-Debian Pi 5 image claim. The portable package does not depend on that image effort.
4. **Prepare a public APT path, then pursue the official Debian archive.** Resolve project licensing with the author first; audit fonts, sounds, art, map/data assets and source metadata, record machine-readable copyright and notices. Build a clean Debian source package, check with `sbuild`, Lintian and autopkgtest, and test installation, upgrade and purge. An independently signed APT repository can be an earlier opt-in distribution route: verify `InRelease`, use a scoped `Signed-By` keyring and document rotation. This is not admission to Debian. The official route is package-name/duplicate check → WNPP Intent to Package → signed source upload to Debian Mentors → Request for Sponsorship → Debian Developer sponsor → NEW review, typically entering unstable first. No outreach, package upload, official approval or publication is implied by this roadmap. [Debian Mentors](https://mentors.debian.net/intro-maintainers/) · [Sponsorship](https://mentors.debian.net/sponsors/rfs-howto/) · [Copyright format](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/) · [apt-secure](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html).

## What we do first

The first milestone called for a small reviewable branch, an unchanged Cage reference and one native desktop layer. The [nested window check](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) now covers a terminal and GIMP above that layer. The observed default sky matched. Formal replay with a chosen seed on Cage and the full login session remain open.

## Release diary and future desktop ideas

These are editorial plans and product ideas, not features required to call the labwc desktop ready.

### Thursday at the Shop

Publish a short weekly Chop’s Shop update on Thursday at **5 p.m. Pacific**, starting **December 17, 2026**, through the first verified bootable image. Pick one thing that genuinely changed that week. Show it in a short clip or screenshot, tell the story with a little nostalgia and one good joke, and give readers one clear reason to visit the engineering wiki. Review the copy and clip before posting. Once the image is bootable and verified, use that for a launch update and revisit the cadence for future milestones. To compare posts fairly, record impressions, members reached and link visits at 24 hours and 7 days.

**First demo candidate:** Open a terminal and GIMP as independent windows above the live Shop under labwc. Move or minimize a window so Chop comes back into view. Only show it as working after the test passes; if it isn’t ready, show the verified progress instead.

### Christmas with Chop

A separate **Merry Christmas** greeting from Tejas and Chop, not a launch announcement. Set a pixel-art tree in the Shop with violet and gold lights. Chop wears a Santa hat and little socks, carries in an ornament, gets briefly tangled in the lights, then places the ornament and gives the camera a proud look. Plan the scene, hold long enough to read the final greeting, and review the animation and caption before posting.

### Once the desktop works: apps and a writing companion

- **A small native notepad.** Start with plain text, open and save, and a save/discard/cancel prompt for unsaved edits. Use our plum and gold palette. It should behave like any other app window, not be part of the compositor.
- **LibreOffice integration.** Start with the upstream package and give it a place in the Shop via launchers, optional templates and compatible theme touches. Keep its provenance and credits visible. If a separately branded distribution is worth pursuing later, verify the software license, redistribution obligations and [The Document Foundation’s trademark policy](https://wiki.documentfoundation.org/TDF/Policies/Trademark_Policy) before committing to a name, logo or modified build. Credit alone is not a substitute for that review.
- **Chop as an optional writing companion.** Think Clippy with a quieter personality: Chop stays out of the way until asked and suggests rather than silently changes text. Pilot a free local grammar check on selected text in the notepad first. Keep text on-device, do not read other apps or documents without an explicit action, and do not add a cloud fallback by default. Test supported on-device accelerators on real hardware; try a lightweight CPU or rule-based option if it meets the latency and quality budget. Check model redistribution rights, memory, battery and correction quality before wider availability. Revisit when the v2 desktop is stable enough for app integration, not as a condition of the first bootable image.

[Independent desktop benchmark and feature tests](v2-Desktop-Benchmark)


## The v2 workshop: feature owners and independent QA

We’re organizing the v2 port like a small desktop team. Each feature gets one dedicated Codex task with a clear owner and working notes. The owner studies that feature in the current Cage version, ports it into the native session, and hands over something another person can run and inspect. A separate Codex task tests across features. Tejas and Chop Dot set the order, resolve shared decisions and coordinate the handoffs.

### Who owns what?

```mermaid
flowchart TB
  LEAD["Tejas and Chop Dot<br/>Scope, sequencing and integration"]
  SKY["Sky owner<br/>Violet background and seeded stars"]
  GLOBE["Globe owner<br/>Globe, illumination and dynamic markers"]
  SOLAR["Solar Instrument owner<br/>Rendering and view configurations"]
  NEXT["Later feature owners<br/>One task per agreed feature"]
  QA["Independent QA<br/>One shared tester across features"]
  LEAD --> SKY
  LEAD -. later .-> GLOBE
  LEAD -. later .-> SOLAR
  LEAD -. later .-> NEXT
  LEAD --> QA
```

| Role | Responsibility | Status |
| --- | --- | --- |
| **Tejas and Chop Dot · project leads** | Agree on which behavior stays and which changes. Coordinate shared interfaces, capture conditions and the QA handoff. | Active |
| **Sky · feature developer** | Own the violet background, natural twinkle and optional shareable worlds. Seed, density and variation describe a favorite sky. Reset and exact frame time remain developer and QA controls. | Classic and custom previews running at 1920×1080, 1× in nested labwc |
| **Globe · feature developer** | Own globe views, year-round illumination and dynamic markers as one feature area. | Planned |
| **Solar Instrument · feature developer** | Own the instrument and its view configurations, including how each view responds to fixed inputs. | Planned |
| **Desktop Regression · independent QA** | Own the locked comparison rules, held-back cases and verdict. Reuse the existing tester so developers don’t grade their own work. | Original and restored Sky matched in the sampled frames. One variation timing check missed. Formal seeded Cage replay remains open. |

Use **GPT‑6.3 Astra with Persistent reasoning** for the current tasks and a GPT‑6.3-or-later model with Persistent reasoning for later owners. Persistent is a reasoning setting, not unattended work running forever. Each owner keeps a handover note with the reference version, decisions, reproducible commands, evidence, blockers and next step so the same task can pick up where it left off.

### What crosses into QA?

```mermaid
flowchart TD
  REF["Pinned Cage reference"]
  DEV["Feature developer<br/>Reads source, ports behavior, runs smoke tests"]
  PACK["Sanitized evidence pack<br/>Matched frames, controls and capture receipts"]
  QA["Independent tester<br/>Locked rules and held-back inputs"]
  RESULT["Verdict with evidence<br/>Pass, mismatch or not yet verified"]
  REF --> DEV
  REF -->|"Reference captures only"| PACK
  DEV -->|"Candidate captures and test controls"| PACK
  PACK --> QA
  QA --> RESULT
  RESULT -->|"Observable findings only"| DEV
```

1. **Pin and study.** The feature owner identifies the actual Cage build and studies the relevant code, behavior and edge cases. Keep source, algorithms, pseudocode, creator notes and revealing logs on the implementation side. QA freezes its comparison rules before seeing the captures.
2. **Port and smoke-test.** Use the [native v2 stack](Native-v2-Stack). Run the stock GTK4 Layer Shell client in the isolated labwc window, then run the native feature under the same settings. A launch proves the feature runs, not that it matches Cage.
3. **Hand over observable evidence.** Give QA opaque build IDs, native PNGs or recordings, seed and reset controls, exact frame times, output size and scale, pixel format and capture plane, plus receipts identifying the frames and controls actually applied. Match the Cage and labwc conditions. Keep held-back QA inputs out of the creator workspace.
4. **Review and repeat.** QA reports observable differences with evidence. Fix confirmed misses and rerun the same comparison. A deliberate behavior change gets its own acceptance rule; missing real captures mean **not yet verified**, never a pass.

The stock GTK4 Layer Shell demo and the native Sky both presented inside GNOME. In the developer’s window check, a terminal and GIMP stayed open when Sky restarted. The [independent Sky results](v2-Progress-Two-Skies-One-Room#what-independent-qa-saw) cover a frozen candidate. The later keepsake changes need their own review. See [Desktop Regression](Desktop-Regression) and [Upstream Test Integration](Upstream-Test-Integration) for the procedures.
