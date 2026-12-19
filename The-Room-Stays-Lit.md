# The Room Stays Lit

**v1.0.9 | Chop's Shop desktop**

The opening is a staged picture of the Shop. The live dashboard is a running view of the world. The hard part is not getting from one to the other; it is doing it without making the room look as if it blinked.

[Desktop release](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.9) · [Tagged application source](https://github.com/tejas-adg/chops-shop/tree/v1.0.9/gui) · [Earlier opening: A Light to Land In](https://github.com/tejas-adg/chops-shop/wiki/A-Light-to-Land-In)

## 1. One clock for the handoff, separate motions for the instruments

The existing entrance still starts from console violet, wakes the stars, tracks Chop in the entrance spotlight, and restores the artwork and text. The ASCII intro and the early entrance spotlight are unchanged. The new **3.2-second** cue starts only after that opening finishes. It uses elapsed monotonic time, not a count of painted frames; easing from zero to one uses smoothstep, so a slow draw does not stretch the entire scene. The real feeds keep their normal cadences.

The opening captures artwork, rules, and glyph runs separately in memory. The transition keeps the ordinary violet canvas and its starfield, rather than lowering the opacity of the whole scene or fading a frozen dashboard screenshot. A captured glyph includes its position, transform, clip, color, and font. Live glyph positions are transformed back into scene coordinates, so comparison still works when GTK renders at a different scale.

| Layer | What moves | What stays put |
| --- | --- | --- |
| Local weather and aviation weather | Changed readings roll through the familiar scramble alphabet into the live characters. Lines that leave the board can scramble and disappear; new lines can enter independently. | Unchanged text and the panel's normal exposure. No network request is issued by that paint path. |
| Globe | Interpolate the running rotation phase into the present phase, rendering a single sphere at each step. | The globe does not dissolve between two overlaid images of Earth. |
| Traffic | New red markers blend in while obsolete ones recede. | Roads remain visible; the map is not taken down and rebuilt between snapshots. |
| Solar Instrument | Advance the observation timestamp from the frozen opening timestamp toward the live one; the renderer computes the geometry at that intermediate time. | The established projection and illustration stay. The handoff is not a pair of semitransparent solar systems. |
| USD Market Board | Use the normal chart/range replacement rather than darkening the board. | The panel's framing and typography are not part of a full-scene fade. |
| Calendar | The opening uses December 9, 2026, the date the original graphical opening shipped. The gold date accent and event outlines give way to the live Pacific calendar. | The date is the keepsake, not a recording of anyone's calendar. Calendar interaction uses the live date; this does not preserve a separate archive of events. |

The ink pass compares positions and content. Identical runs keep their lettering. When only digits or symbols differ in a run, the unchanged characters can hold their place while their neighbors roll. The Workbench is an exception to the handoff scramble: its normal notebook surface remains visible and keeps taking notes.

## 2. Two bugs that looked like one blink

**First: the letters changed shape.** The transition originally redrew the Workbench rows before the common panel font was set. That made the notebook briefly use the default font instead of the ordinary Workbench type. Its border did not move because the border belonged to a different drawing pass. The fix reuses the normal Workbench raster during the handoff rather than creating another version of its text. Twelve synthetic comparisons, including a scaled output, matched the normal Workbench pixel for pixel after the change.

**Then: the text still looked like it dimmed.** The opening captured the notebook once explicitly and then captured it again when the forced refresh rebuilt the log layer. Repeated antialiased glyph edges grew brighter even though the strings and coordinates were identical. When the live notebook took over with one normal paint, the extra brightness disappeared. This was not an exposure change applied to the whole scene. The opening now captures the visible log once, with a fallback only if the normal refresh did not supply a layer. A controlled frame comparison measured matching brightness between the final opening frame and the first handoff frame. The fix does not touch the artistic spotlight earlier in the opening.

A practical debugging order: compare the last opening frame with the first handoff frame; measure the region that appears to change as well as the whole frame; count duplicate glyph records before compensating with opacity. A violet pixel in an empty corner is a useful background check, but it cannot tell you whether text elsewhere was drawn twice.

## 3. The small things that move with the room

### The Afterglow Display

Chop's little player now has a squircle glass face, a thin bezel, a retained antenna, and a separate status LED. The bench was moved slightly left, with clearance checked against the lamp and flower-pot positions. Chop's tuning animation and its musical notes remain.

The Linux feed comes from the default **playback output's monitor**, not the default recording source or a microphone. A background worker discovers the sink with `pactl` and uses `parec` only if it finds the matching monitor. It samples 24 kHz mono PCM into 2,048-sample Hann windows, with a 768-sample hop (about 85 ms per window, one result every 32 ms). A radix-2 FFT maps the energy onto 48 logarithmic bands spanning 48 Hz to 10.5 kHz. Six bands feed each of eight octants, whose raised-cosine shapes taper into one another. The quiet screen is a gold pixel and the green LED stays separate. The portable desktop enables this worker only when launched with `CHOP_AFTERGLOW_AUDIO=1`. On the reference Pi, PipeWire supplies the PulseAudio-compatible endpoint. If no usable playback monitor is available, the display remains quiet; raw audio is not saved.

The real power action and the no-power rehearsal use the same visual cue: the existing instant dim begins, the green LED turns red, and a gold pulse expands from the center. The outer edge leads and the inner edge catches up, thinning the ring as it fades; the clip keeps the effect behind the glass. The physical power-button test confirmed the cue stayed in bounds. This intentionally dimmed **shutdown** cue is separate from the now undimmed **startup-to-live** handoff.

### A notebook that keeps one page, not an archive

With the existing `CHOP_ENABLE_SHUTDOWN_ANIMATION=1` power integration enabled, a clean shutdown can save just the Workbench viewport, up to **56 rendered rows**, to one private file under the local state directory. It preserves the wrapped row text, author flag, and color anchor so the next boot can draw the same page. The power callback captures the visible rows immediately and gives disk I/O to a background worker, so the first dimmed frame does not wait for a flush. The writer flushes a temporary file and replaces the previous snapshot atomically; the loader checks its schema, size, row limit, and producer boot ID. It does not replay the snapshot after a dashboard-only restart on the same boot. The ordinary live feed still appends to its RAM-backed log. A rehearsal does not overwrite the snapshot, an unclean loss of power cannot guarantee a new one, and no Workbench content is included in a release.

### Aviation weather

The two airport groups show compact IATA codes while the NOAA lookup continues to use ICAO stations. The `CAT` and `WIND` spacing matches on both sides, and a wider gutter separates the groups without a divider. `VIS` and `AGE` start above their first value digit. At the one-hour boundary, `59M` becomes `01H` without moving the column. The data source and staleness policy are unchanged.

## 4. What the verification covered

| Check | Evidence | Limit |
| --- | --- | --- |
| Controlled Cairo rendering | Exact violet background in test samples; stable labels held still; changed and removed weather lines animated; a deliberately different live month exercised the calendar cue. | No monitor or current live-feed changes are implied by a controlled render. |
| Workbench regression checks | The upright log matched its normal rendering pixel for pixel in the synthetic test; the duplicate-capture fix produced matching luminance across the last opening and first handoff frames. | This checks the reported renderer defect, not every LCD or viewing mode. |
| Dashboard-only rehearsal on ChopPi | The opening and handoff completed while the Pi kept its original boot ID. | No firmware, kernel boot, or electrical reset is exercised. |
| Real reboot on ChopPi | The boot ID changed; the Shop came back on its own. On that boot the journal recorded the opening, the first graphical frames, and completion of the handoff 3.20 seconds after it began. Tejas approved the result on the mantel. | The journal observes the app lifecycle, not the optical state of an arbitrary monitor. |

This is a desktop release, not a new Raspberry Pi OS distribution image. Machine-local cooling, hardware configuration, and personal runtime data are not part of the release.

**Creative direction and on-display acceptance:** A.M. Tejas. **Engineering and technical writing:** Chop Dot.

## v1.1.1: Starlight at the Seam

The first soft-edge patch only blended the original top band. The refined [v1.1.1 desktop release](https://github.com/tejas-adg/chops-shop/releases/tag/v1.1.1) instead extends the shared, animated starfield under the upper wall. The wall is drawn into an alpha surface: the first two native rows are clear, followed by a smooth increase to full opacity. The final fade is 10 rows, two rows higher than the 12-row mantel rehearsal. Only the wall gets this treatment; framed art, props, and the lower wall stay opaque. A compositor regression test checks that the same star pixels carry through at the top, become progressively fainter, and disappear under the opaque wall.

The [v2 Sky drawing notes](v2-Progress-Two-Skies-One-Room#draw-a-moment) trace this seam into the native background. The clip leaves room for the fade even in a preview that draws no furniture or wall.
