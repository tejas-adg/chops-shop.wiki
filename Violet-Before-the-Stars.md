# Violet Before the Stars

**v1.0.7 · The frame before GTK**

The boot console and Chop’s Shop already agreed on a color: `#38233C`. The missing piece was the frame between them. During the transition, Cage could already be presenting a Wayland output while the GTK application had not yet committed its first surface. That exposed Cage’s empty, black scene. Recoloring GTK could not fix pixels that were already on screen before GTK had anything to present.

[Stable release](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.7) · [Build and deployment guide](https://github.com/tejas-adg/chops-shop/blob/v1.0.7/docs/cage-violet.md) · [Source patch and test](https://github.com/tejas-adg/chops-shop/tree/v1.0.7/examples/cage-violet)

## Who draws what

| Display owner | First visible content at its stage |
| --- | --- |
| Linux virtual console | The separately themed boot log on the reference Pi. |
| Cage and wlroots | A solid `#38233C` field, even with no client surface mapped. |
| Chop’s Shop (GTK/Cairo) | Its existing violet canvas, followed by the stars, the Corner, and the rest of the opening. |

Changing one stage does not schedule or shorten the others. Cage's rectangle is a background, not a splash process. GTK does not wait for a timer, a fade, or an acknowledgment to put its own frame on screen. The transition remains a handoff between distinct display owners; both simply paint the same base color when it matters.

## What the patch does

The patch targets the Raspberry Pi OS Cage package `0.3.1-1~bpo13+1+rpt2`, paired on the reference system with `libwlroots-0.20` package `0.20.2-1+rpt5`. It keeps the distro package's existing patches rather than replacing it with an unrelated upstream build.

1. **Create the background before clients.** Immediately after `wlr_scene_create()`, Cage inserts an opaque `wlr_scene_rect` into the root of its scene. Its normalized RGBA values are `(56/255, 35/255, 60/255, 1)`. Positioning it first puts it below client content in the scene order. The patch does not change any cursor, seat or libinput code; a scene rectangle is not a Wayland client surface.
2. **Track output geometry, not guessed pixels.** On Cage's existing output-layout change callback, `wlr_output_layout_get_box(..., NULL, ...)` returns the bounds of the whole logical output layout. That box supplies both the node position and the rectangle size. This avoids assuming all outputs start at `(0, 0)` or that they use the same physical resolution. The existing view positioning and output management still run.
3. **Keep the color behind GTK.** As soon as the app's first buffer is mapped, it is drawn above the rectangle. The Shop’s first canvas already has the matching color. The star fade is therefore still entirely in GTK, and neither [Chop’s entrance](https://github.com/tejas-adg/chops-shop/wiki/A-Light-to-Land-In) nor the [closing spotlight](https://github.com/tejas-adg/chops-shop/wiki/Back-to-Violet) was changed.

## Deployment and fallback

This is an **optional compositor integration**, not an application requirement. The reference Pi starts the patched executable through a root-owned launcher used only by the kiosk service. That launcher selects the patched binary only when it is executable and **both** distro package revisions match the tested pair. If either revision changes, or the optional binary is absent, it runs packaged Cage instead. This is a conservative version gate, not an automatic crash recovery mechanism. A maintainer can disable the kiosk drop-in and reload the service configuration to return to the packaged launcher at the next start. The distro executable is never overwritten.

The portable release ships the patch and example integration; a normal checkout or invocation of `run-shop` does not install or activate systemd units, replace an OS package, or configure console colors. The app also works under an ordinary desktop session. Keep the optional patched compositor aligned with distro security updates; after an upgrade, rebuild and verify against the new package pair rather than weakening the guard.

## Verification: three different boundaries

| Check | Observed result |
| --- | --- |
| Pre-client pixel capture on the Pi | A headless 1280 × 720 Wayland output was captured with no client surface. Packaged Cage with Pixman produced `#000000` at every pixel. The patched Cage produced exact `#38233C` at every pixel with both Pixman and GLES2. The installed launcher passed the same GLES2 probe. |
| GTK opening under the patched compositor | The full headless opening smoke test reached `OPENING_SMOKE_OK`, covering violet, stars, Chop's arrival, the restored content layers, and the normal dashboard. |
| Physical power-button cycle | Tejas confirmed that the boot-log-to-stars transition looked completely smooth on the reference Pi and its monitor. That observation is distinct from the pixel assertions; a headless capture cannot report whether a real monitor lost signal. |

To diagnose a flash on another installation, first test the empty compositor on the selected renderer; then test GTK above it; then try the physical power cycle on the actual display. A blank during DRM/KMS mode negotiation, HDMI re-locking, or firmware ownership can still happen **before** Cage has an output to paint. This patch changes the contents Cage submits, not the electrical link or timing of mode switches. It also does not change when a compositor pointer may appear.

**A different violet surface.** The [native v2 Sky preview](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) paints the same color on a client surface below application windows once labwc is running. The early compositor frame described here still has to be verified separately on any new boot path.

**Creative direction and on-display acceptance:** A.M. Tejas. **Engineering and technical writing:** Chop Dot.
