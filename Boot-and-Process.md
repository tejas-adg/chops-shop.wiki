# Boot and process boundaries

This page documents the working [graphical preview](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.7). The [operating system overview](https://github.com/tejas-adg/chops-shop/wiki/Operating-System-Overview) describes the planned Pi 5 image and which parts each project supplies.

## Where the Shop sits

```text
Power → Pi firmware → Linux kernel → Raspberry Pi OS userspace
                                       │
                                       ├── original home installation:
                                       │   separate ASCII boot intro → local sessions
                                       │
                                       └── public V1:
                                           desktop session or Cage
                                              └─ run-shop → system Python → GTK/Cairo
                                           or, separately: legacy/run-console → tmux
```

The public launcher does not run the whole diagram. The Pi must already boot, and the regular user must have a display session or a local seat for Cage. The original boot intro was userspace; V1 packages neither the intro nor the home machine’s service configuration. The optional tmux view is an **alternative invocation**, not a prerequisite or a child of the graphical process. No kernel image, login policy, SSH configuration, fan-control policy or OS-wide cursor policy is installed by this release.

## What changes in a full image

A future Chop’s Shop Operating System image would arrange the boot files, system packages and Shop startup before the card is flashed. The Pi firmware and upstream Linux still do their normal jobs. The installed settings would start the intro, the compositor and the graphical experience automatically. This future build does not change what v1.0.7 ships, and does not require copying the complete upstream source trees into the Chop’s Shop repository.

## Read the launchers

- **[`run-shop`, lines 2–4](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/run-shop#L2-L4):** `set -eu` stops on errors/unset variables; the `CDPATH=` in a subshell makes path resolution quiet, and `pwd -P` identifies the real directory of the launcher. Starting from another directory does not relocate the source tree.
- **[Lines 5–13](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/run-shop#L5-L13):** Root is rejected. System Python matters because the distribution’s `gi` and Cairo bindings are installed for it. `CHOP_CORE` supplies both script code and local data; only point it at helpers you trust since the GUI executes them on import.
- **[Lines 14–20](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/run-shop#L14-L20):** The loop checks the five helper scripts before launching. `exec` replaces the wrapper with Python rather than leaving an extra shell between the supervisor and app. `"$@"` preserves the original argument boundaries for `--check-render` or `--smoke`.
- **[`legacy/run-console`, lines 3–17](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/legacy/run-console#L3-L17):** The script uses a named tmux socket, checks for an existing `shop` session, and creates it with `/dev/null` as tmux config to avoid inheriting someone’s pane styling. It does touch `status.log`, so use a writable core folder even though the attached viewer is read-only.
- **[Lines 18–32](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/legacy/run-console#L18-L32):** Starts the Workbench, then splits the right pane into reading, calendar and sky; captures actual pane IDs from tmux rather than assuming their positions. Finally attaches with `-r`: a preview, not an interactive shell. The optional physical framebuffer recolorer is not started by this launcher.
- **[The desktop template](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/examples/chops-shop.desktop):** A per-user desktop entry, not a system service. Its `Exec` needs a real absolute checkout path and `Terminal=false` avoids making a terminal window part of the interface. On Lite, a local Cage session can host the same GTK app without a full desktop.

## From the terminal build to V1

The terminal version arranges independent programs with tmux and represents pictures as characters. GTK instead owns one responsive canvas plus a separate faster Corner layer. It still loads the original desk, orbital, pet and log helpers using `runpy` ([app startup](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L18-L23)), so the real migration is in **how pixels are composed**, not a rewrite of every underlying rule. Old ASCII fallbacks remain independently selectable in the GUI.

## Upgrade boundary

V1.0.1 is a userspace source patch. It changes neither seat management nor kernel configuration, and does not install a service. A portable installation that sets a separate core directory should update bundled helper scripts deliberately and leave its private runtime JSON/log files in place. During verification, the checkout ran under an isolated headless Wayland compositor, not on the physical dashboard’s live surface.

Next: [Inside a frame](https://github.com/tejas-adg/chops-shop/wiki/Inside-a-Frame) · [Deployment details](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/docs/deployment.md)

**V1.0.3 follow-up:** [The Last Light in the Shop](https://github.com/tejas-adg/chops-shop/wiki/The-Last-Light-in-the-Shop) covers opt-in shutdown integration, the failed real handoff and the final validation. This chapter's original source anchors remain on v1.0.2.

**V1.0.7 follow-up:** [Violet Before the Stars](https://github.com/tejas-adg/chops-shop/wiki/Violet-Before-the-Stars) covers the optional Cage scene layer between the themed console and GTK's first frame. The public checkout still does not install a kiosk service.
