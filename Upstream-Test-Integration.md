# Upstream test integration

**19 December 2026 · The visible guest control has run. Upstream suite qualification is still open.** Reuse upstream tests as controls. Keep Chop’s independent capture tests separate; passing a dependency suite never certifies the violet room, twinkle or a Pi boot.

| Layer | Verified upstream coverage | What Chop adds |
| --- | --- | --- |
| Wayland | [Meson test definitions](https://github.com/wayland-mirror/wayland/blob/main/tests/meson.build) cover display/client connections, sockets, queues and event-loop behavior. The upstream test compositor is private to its own build. | Use a public Wayland client probe to check the isolated session socket, advertised globals and presentation evidence. Run the version-matched upstream tests separately during dependency qualification. |
| wlroots + labwc | [labwc 0.9.3 smoke script](https://github.com/labwc/labwc/blob/0.9.3/scripts/ci/smoke-test.sh) launches labwc on wlroots’ headless backend in a temporary runtime directory and checks its process result. [Upstream build workflow](https://github.com/labwc/labwc/blob/master/.github/workflows/build.yml) also runs selected unit and sanitized runtime checks. | Run the matching smoke setup as a control. Start a separate isolated labwc instance for our own client and capture checks. Keep the visible VM observation separate from headless results. |
| GTK 4 / GSK | [GTK test definitions](https://github.com/GNOME/gtk/blob/main/testsuite/meson.build) configure backend-specific runs with separate output, including rendering, widget, CSS and [visual reference tests](https://github.com/GNOME/gtk/blob/main/testsuite/reftests/README). | Adopt separately named renderer profiles and matched screenshots. Start with a pinned software-rendering profile for the comparison; exercise the VM’s normal graphics path separately. Never generate expected Cage pixels from the candidate. |
| GTK4 Layer Shell | The [upstream integration suite](https://github.com/wmww/gtk4-layer-shell/blob/main/test/README.md) runs GTK clients against a mock Wayland compositor and checks expected and unexpected protocol messages. It also supports direct client runs for debugging on a real compositor. | Run a harmless upstream layer-only client on the same isolated labwc configuration as Chop. Check for layer configure and a presented frame, no unexpected protocol errors, and clean teardown. Do not run any session-lock tests on a live desktop. |

## First local test sequence

The labwc 0.9.3 headless smoke script ran against the staged distribution executable. Both foot and labwc returned 0. The visible control caught a separate problem. The stock demo lost its DMA-BUF connection with automatic GL in the guest.

The [first Sky preview](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) exercised the stock demo and native client in that order on private labwc 0.9.3 outputs. GTK used Cairo and the compositor used GLES2 at 1920×1080, scale 1. A subsequent window check kept GIMP and a terminal alive through a Sky restart. The protocol below continues to apply to future builds.

Use a disposable snapshot of the Acer’s Ubuntu26 VirtualBox guest. Record the OS, actual installed library versions, compiler, compositor revision and distro patches, VM graphics settings, renderer, output size/scale and capture method. Running a source HEAD test suite alongside distro binaries is useful exploration, not evidence about the installed version. For exact package-stack qualification use the matching distro source and patches or a clearly labeled pinned source build. Do not replace system libraries just to run a test.

1. **Dependency control:** Start labwc with a private runtime directory, isolated user/config and no physical power permissions. Run the stock non-locking layer-shell client with a bounded timeout and keep protocol and compositor logs. Record skips explicitly.
2. **Native integration:** Use the same isolated configuration with the installed C++ Shop entry. Assert the desktop surface configures and presents, then exits cleanly without changing the guest login session. Later, put an independent app window above it and check that restarting Shop does not close the window.
3. **Behavior:** In the independent Cage/labwc comparator, sample the violet background and compare two reset runs at identical logical frame times, then check that the stars also change across the sequence. Use the same output and color settings and a previously approved Cage reference.
4. **Triage:** Record component checks, protocol/control checks and Shop visuals separately as passed, failed, skipped or not run. If the stock client fails, fix the test environment or dependency stack before blaming Shop. If the stock client passes and Shop cannot present, inspect the Shop/layer integration. If both present and only the pixels differ, inspect the render profile and Shop behavior. None of these results counts as physical Pi boot/shutdown evidence.

Run selected controls with the local build as needed. Run the bigger upstream suites when qualifying a dependency version or changing the distro/renderer, not on every starfield edit. Call their own runners and store logs; do not vendor their private test helpers into Shop.

[Regression testing](Desktop-Regression) · [Native v2 stack](Native-v2-Stack)

The [upstream evidence and paired-launch runner](Desktop-Regression-Upstream-Evidence) now has verified synthetic controls that distinguish unscored version mismatches and stop after a failed stock client. The synthetic runner exercise scored no actual upstream suite or paired GUI run.
