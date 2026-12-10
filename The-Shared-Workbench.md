# The shared Workbench

Read this page with an imagined three-line log. Append a fourth line. The newest line enters at the bottom; existing authors keep their shades as they rise. The crucial decision was to color the **entry’s original sequence**, not its current row on the screen.

## From disk to ink

- [`read` watches a stamp](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L171-L185) of inode, modification time and size plus the annotation timestamp. If unchanged it skips reading and rebuilding the log. It retains at most 2,000 nonblank physical lines, but crucially `enumerate(f)` comes **before** blank filtering. This preserves the physical index even when the deque drops its oldest entries. Appending normally preserves that identity; rewriting or truncating the file can reset the sequence.
- [`add` and the merge](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L192-L207) word-wrap, then apply cell-aware wrapping to each resulting row. The output is `(original_index, text_chunk, user_entry)`. For a history note, both the zero-based index and SHA-256 of the original line without its trailing newline must match; a stale position alone would attach the wrong note after a log replacement. The annotation appears before its matching entry. Public data should never contain the original notebook. `[TEJAS] ` is recognized for older entries and displayed with the current speaker label.
- [`update_log_layer`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L155-L169) takes the right slice for the scroll distance, anchors short history at the bottom, and uses `phase = seq % 65` for the Dot ramp. User entries resolve an **anchor** before color selection: a matched annotation uses its paired physical index even if the annotated row falls outside the current viewport; an appended note uses the most recent preceding non-user sequence, or its own sequence if none is available. Wrapped continuations retain the same source index. The color is derived from logical history, not screen row.
- [`gradient`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/workbench-smooth.py#L22-L40) interpolates gold → peach → rose → bright violet, turns at sample 39, then comes back. After 5/6/5-bit color quantization some neighboring floats would become the same integer; nearby packed colors are checked to avoid same-color neighbors **within the generated palette**. The palette contains 66 entries; the modulo used by the log is 65. Do not assume visually uniform spacing or that a phase wrap is another ordinary interpolation step. GTK expands those packed values back to normalized RGB for Cairo; it does not require a framebuffer hack.
- [Scroll handling](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L203-L210) adjusts offset when more rows arrive and a reader is already scrolled; [manual scroll](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L551-L564) clamps the offset to the loaded history. Clicking the Workbench header or pressing Home/End returns to the live tail.

## Calendar and reading notes

[`desk-panels.py`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/desk-panels.py#L9-L88) reads optional JSON beside the helper file. The render functions return **draw commands** `(row, column, text, color_role)`, not widgets. Invalid event rows are skipped; valid events are sorted by date/title/kind. Notes render up to eight items and are additionally constrained by height. Being able to test a month as a list of commands is why the core could be reused from curses.

[`month_screen`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/desk-panels.py#L25-L68) chooses a Sunday-start month grid, uses two rows per week when there is room, and switches the agenda on at width 60. Graphical roles are **3** = gold today, **5** = violet event outline, **6** = both, with a slightly inset gold fill in the last case. The graphical branch makes room for a fifth upcoming event by deleting the explanatory legend. [Cairo interprets those roles](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L221-L241); [`event_day`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/app.py#L469-L480) inverts the same calendar geometry to retrieve details. The text preview keeps its old marker/legend convention.

## What the console did differently

[`log-gradient.frame`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/log-gradient.py#L59-L82) detects an exact surviving suffix/prefix overlap; if there is one, it uses an ANSI scroll-region command so older terminal cells retain their attributes, then emits just the new rows. [`main`](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/core/log-gradient.py#L85-L124) runs at terminal cadence and diffs the pet separately. The optional historical framebuffer path is tightly tied to one machine geometry; the portable launchers leave it alone. [Verification and failure modes](https://github.com/tejas-adg/chops-shop/wiki/Verification-and-Failure-Modes) explains which parts are safe to try on a normal desktop.

## After V1: Opposite inks

V1.0.0 used **index reflection**: with a 66-entry ramp and 65-step phase, Tejas’s ink selected `65 - phase`. The gold→violet→gold ramp is not a one-way monotonic hue gradient. Reflecting the index can therefore map a pink sample to nearby pink.

The patch decodes the anchor’s RGB565 value and takes **green minus blue** as a palette-specific discriminator. At `G - B ≤ 0.06`, the anchor is on the pink/violet side and Tejas gets an interpolation between peach-gold and pale gold. Otherwise the anchor is on the gold side and Tejas gets a lavender-to-periwinkle interpolation. Both branches clamp their scalar to [0, 1]. This is a **piecewise RGB mapping** tuned to the authored ramp, not a perceptually uniform hue model or an accessibility-contrast calculation. The author tag remains visible for people who distinguish the voices by text. The original Dot RGB565 samples are unchanged.

## Incident note: Literal `\n` between entries

**Symptom.** On December 9, 2026, two separators in the live Workbench showed as `\n` on screen. Entries that should have started on separate lines were stored on the same physical line.

**Cause.** The command that appended the entries escaped the newline twice while passing it through a shell. It wrote the literal bytes `5C 6E` (backslash and lowercase `n`) instead of `0A` (line feed). The Workbench reads physical lines before wrapping and assigning author colors. It correctly treated the two characters as text. This was an error in the writer, not in the message, font, or renderer.

**Repair.** I replaced only the two confirmed separators in the running, RAM-backed notebook. I left the other text intact and did not change the app or ship a new build. The write then appended real newline bytes directly, without asking a shell format string to interpret them:

```python
payload = ("\n".join(entries) + "\n").encode("utf-8")
with log_path.open("ab") as log:
    log.write(payload)
```

Here `entries` contains one string per notebook entry, without embedded line breaks. I read the log back as bytes and verified that each new author-tagged entry started on a separate physical line. Fix the writer rather than globally decoding `\n` in the renderer: a note about code may legitimately contain those characters.

## v1.0.8: The Workbench Live Link

The symptom that prompted this release was a missed note: the Acer could not resolve the Pi's local name even though the dashboard was up. The fix keeps a local WebSocket open over the existing encrypted, host-verified SSH connection and retries after a disconnect. There is no new network-facing listener. An Acer helper gets an acknowledgement after the Pi appends the note to the same RAM-only Workbench; the screen still uses the existing renderer.

The client has a bounded in-memory queue and uses the same request ID when retrying. The Pi suppresses duplicate IDs while the listener is running. A deliberate cut of the Acer tunnel produced a new connection and an acknowledged test entry in about 1.3 seconds, with one copy of the line and no dashboard restart. No chat history, private address, or secret is included in the release.

[Protocol, installation, and failure modes](https://github.com/tejas-adg/chops-shop/blob/v1.0.8/docs/workbench-live-link.md) · [Source](https://github.com/tejas-adg/chops-shop/tree/v1.0.8/examples/workbench-link)

## v1.0.9: One page through a clean restart

The normal Workbench feed remains RAM-backed. On installs with the opt-in power integration enabled, a clean shutdown preserves only the visible viewport (up to 56 rendered rows) in one replaceable, private local snapshot. A dashboard-only rehearsal neither writes the snapshot nor reloads a copy from the current boot. [The Room Stays Lit](https://github.com/tejas-adg/chops-shop/wiki/The-Room-Stays-Lit#a-notebook-that-keeps-one-page-not-an-archive) documents that narrow exception to the v1.0.8 behavior, as well as the two rendering fixes that keep notebook lettering steady at handoff.

Next: [A dog with a timeline](https://github.com/tejas-adg/chops-shop/wiki/A-Dog-with-a-Timeline)

## v1.1.2: A Place for Progress

[Read the new chapter](https://github.com/tejas-adg/chops-shop/wiki/A-Place-for-Progress) for remote progress bars, the SSH and WebSocket interfaces, and how completed jobs become part of the notebook without a desktop reload.
