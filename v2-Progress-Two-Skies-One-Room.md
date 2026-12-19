# v2 Progress: Two Skies, One Room

*19 December 2026 · A developer preview from the [v2 workshop](Roadmap-to-v2#the-v2-workshop-feature-owners-and-independent-qa)*

You can give someone a sky in a message.

```text
sky1-1729-160-145
```

Tejas had seen both previews and wanted to keep them just as they were. Then another thought caught up with him. Two people, in different places or on different nights, could open the same little sky and **see the same twinkle**. He said that realization brought him tears of joy.

Think of sharing a Minecraft world seed. Here you can tell a friend exactly where to look.

> Try the code above at 1920×1080, scale 1. Look about a quarter of the way across from the left and a fifth of the way down. At time zero there’s a little patch of plain violet. Half a second in, a faint dot appears at `(508, 209)`. At two seconds it’s three pixels to the left and has grown a tiny cross of light.

We saw that sequence on export and again after importing the code in a fresh process. Those coordinates count pixels from the top left, starting at zero.

The code carries the recipe for the sky and its motion. Each live preview reads its own clock. To point out *this exact twinkle*, send the animation time as well. With the same supported revision, settings, logical time and equivalent rendering conditions, both people can replay that moment. Opening the code doesn’t synchronize clocks or resume the sender’s last frame. The exact pixel comparisons here apply to the tested setup.

And if you never enter a code? **The Shop opens on the original sky.** We reproduced it pixel for pixel in the comparisons below. We also tried to find it again by searching the new generator. Those two experiments gave very different answers.

[Try a world](#a-sky-to-keep) · [Read the recipe](#how-the-stars-are-drawn) · [Follow the search](#could-a-custom-seed-find-the-original) · [See the independent results](#what-independent-qa-saw) · [A film thought](#a-thought-from-tejas)

## A sky to keep

These examples use the **newer local developer preview**. [v1.1.2](https://github.com/tejas-adg/chops-shop/releases/tag/v1.1.2) remains the released Shop. The preview paints Sky alone. It opens behind ordinary windows on a Wayland compositor that supports Layer Shell.

| What to keep | World code |
| --- | --- |
| The sky you get by doing nothing | `sky1-classic-514929` |
| A new field with the usual density and variation | `sky1-1729-100-100` |
| A quieter version of that field | `sky1-1729-60-40` |
| The livelier one at the top of this page | `sky1-1729-160-145` |

You can make a code without opening a window. The first command prints the classic code. The second prints the one at the top. The third picks a new seed once.

```sh
chops-shop-sky --print-world
chops-shop-sky --seed 1729 --density 160 --variation 145 --print-world
chops-shop-sky --seed random --print-world
```

With the preview installed on a labwc output, try one live view at a time. Press Ctrl+C between runs. A custom launch also prints its code.

```sh
chops-shop-sky
chops-shop-sky --world sky1-1729-160-145
```

For a keepsake at exactly two seconds on the animation clock, use a fresh filename. This writes a 1920×1080 PNG without opening a window.

```sh
chops-shop-sky --world sky1-1729-160-145 --dev-time-us 2000000 --dev-png two-seconds.png
```

Keep the whole code as text when you copy it. Some tools silently round large numbers. `sky1` identifies the recipe revision. A classic code ends in a 32-bit unsigned seed. A custom code ends in a 64-bit unsigned seed, density and variation, in that order. Use decimal digits without signs or leading zeroes, except for zero itself. Both percentages are integers from 0 through 200 and default to 100.

## What moved under the windows

The [released application](https://github.com/tejas-adg/chops-shop/tree/d4b4484f47388b460ee87ba40f85cd5dd4a414e6) draws the room in a fullscreen GTK window under Cage. We took just the violet and stars into a C++17 client using the C APIs of GTK 4, GIO, Cairo and GTK4 Layer Shell. Upstream labwc runs separately. The client anchors its background surface to all four edges, reserves no work area, takes no keyboard focus and leaves the pointer region empty.

To see which part owned the windows, we made the stars disappear. We opened a terminal and GIMP, switched between them and stopped just the Sky client. Both windows stayed open. We could still type in the terminal. When Sky came back, the stars moved beside it again.

We ran the stock GTK4 Layer Shell demo first, then Sky, with the same private labwc 0.9.3 configuration. The 1920×1080 output at 1× sat inside a 4K GNOME desktop in an Ubuntu 26.04 virtual machine. GTK used Cairo and the compositor used GLES2. We captured the nested Wayland output before GNOME composited it, with no cursor or overlays. The PNGs were opaque, unconverted RGB8 with no embedded color profile. We assumed sRGB.

This leaves the portable application, tmux dashboard and working kiosk alone. The rest of the room, login session and physical Pi boot still have their own [milestones](Roadmap-to-v2#milestones-and-exit-tests).

## How the stars are drawn

Codex Sky was the implementation role. It traced the release from [the original star catalog](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/core/orbits.py#L166-L174) through [the shared painter](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/gui/shared_stars.py) to [the room boundary and clock](https://github.com/tejas-adg/chops-shop/blob/d4b4484f47388b460ee87ba40f85cd5dd4a414e6/gui/app.py#L491-L496). The following pseudocode describes the preview. The independent testers worked from observations.

### Choose the family first

One subtlety matters even before the first random draw. `--seed 514929` selects a **custom** world. An ordinary launch selects **classic**. The same number can start both, and only one takes the extra variation step.

```text
reject duplicate options or a mixture of world, classic seed and custom inputs
if a complete --world code was supplied
    parse the supported revision, family, seed S and bounded settings
    require that export(parsed sky) gives the identical code
    use the parsed sky
else if any of --seed, --density, --variation was supplied
    S = supplied seed, or 514929 if omitted
    if S is "random" then choose an unsigned 64-bit value once
    use custom(S, density if supplied else 100, variation if supplied else 100)
else
    S = --dev-seed if supplied, otherwise 514929
    use classic(S)
    keep density and variation at 100

export(sky)
    if classic, return "sky1-classic-" + decimal(S)
    return join("-", ["sky1", decimal(S), decimal(density), decimal(variation)])
```

Here “default” means the option was omitted. Explicit zeroes survive. The classic developer seed is still available for layout checks.

### Make 224 kinds of star

The release uses two separate random streams. The catalog stream always starts at 73140. The layout stream starts from the selected seed. For classic compatibility the native adapter follows the release’s integer-seeded MT19937 initialization, its 53-bit fractions and its shuffle draws. Each fraction joins the high 27 bits of one word and the high 26 of the next, then divides by `2^53`. Even changing how many draws a shuffle takes can move the stars that follow.

```text
draw from releaseRandom(73140)
repeat 224 times, drawing in this order
    fx, fy = two independent uniform offsets in [0.2, 0.8]
    dx = uniform(16, 48)           # horizontal drift period in seconds
    dy = uniform(19, 65)           # vertical drift period in seconds
    period = uniform(1.25, 18)     # brightness cycle in seconds
    phase = uniform fraction of a turn
    size = weighted choice of 1, 2, 3, 4, 5 with weights 27, 24, 24, 17, 8
    shape = uniform(0.5, 2.5)
    save these eight values together
```

The room is 240 by 67 cells of 8×16 pixels. That gives a **1920×1072** drawing centered inside 1080p, with four violet rows above and below. The star layer uses one sample per three logical pixels, rounding its dimensions up to **640×358**.

A little bit of the old terminal survives in the density. On its 52×28 reference area the sparse and dense counts are 23 and 208. Thirty percent of the way between them is 78.5. Nearest-even rounding gives **78**. Scaling that reference to this sky gives **976 placements** in a 42×24 grid of cells.

```text
N = roundEven(1.10 × 78 × 640 × 358 / (138 × 146))
columns = ceil(sqrt(N × 640 / 358))
rows = ceil(N / columns)
```

A placement can be dim, clipped or sharing pixels with another star. You won’t count 976 lights in every frame.

### Place them without reshuffling the survivors

The low 32 bits of the seed choose the base shuffle and phase sequence. For custom worlds, all 64 bits also contribute to separate values for each placement and each trait. Density has its own value. Changing it can reveal a star without giving its neighbor a new pulse.

```text
wanted = floor((N × density + 50) / 100)
first = slots 0 through N−1
second = slots N through 2N−1, used only when wanted exceeds N
keep the lowest min(wanted, N) density ranks from first
if wanted > N, also keep the lowest (wanted − N) ranks from second
break equal ranks by slot index

layoutRng = releaseRandom(low32(S))
choices = copy of the catalog
for i in slot order, including the slots we will hide
    if i mod 224 is zero, shuffle choices in place with layoutRng
    star = copy of choices[i mod 224]
    star.phase = fraction(star.phase + layoutRng.unit())
    if i is hidden, continue

    start with horizontal and vertical sway of 0.19 cells
    if custom, vary the star using S, i and variation
    zone = floor(((i mod N) + 0.5) × columns × rows / N)
    star.x = (zone mod columns) + star.fx
    star.y = floor(zone / columns) + star.fy
    keep this star for painting
```

At 0% the field is clear violet. At 50% we keep 488 placements. At 100% all first-pass slots survive and no ranking is needed. At 200% there are 1,952 placements. The second pass revisits the same grid while the shuffle and phase stream continue. For the in-place shuffle, work backward from 224 choices to two. With `n` choices left, draw the high `bit_length(n)` bits of a fresh word until the value is below `n`, then swap that entry with entry `n−1`.

### Give each star its own wiggle

The custom generator addresses a trait by its slot and a small integer called a lane. The eight lanes, in order from 0, are density, phase, horizontal sway, vertical sway, horizontal period, vertical period, pulse period and shape. The density rank uses the full unsigned result. Other traits use a signed fraction.

```text
bits(i, lane) = mix(mix(S) + 0x9E3779B97F4A7C15 × (1 + 16 × i + lane))
u(lane) = (bits(i, lane) shifted right 11) / 2^52 − 1
```

Here `mix` is the non-cryptographic SplitMix64 finalizer. Arithmetic wraps to 64 bits. The finalizer takes the input XOR its right shift by 30 and multiplies by `0xBF58476D1CE4E5B9`, repeats with shift 27 and multiplier `0x94D049BB133111EB`, then XORs the result with its right shift by 31. This gives each trait a repeatable value without advancing the layout stream.

```text
v = variation / 100
spread = v if v ≤ 1, otherwise 1 + 0.35 × (v − 1)
around(center, value) = center + spread × (value − center)

sway = 0.19 × min(v, 1)
swayX = min(fx, 1 − fx, sway × (1 + 0.12 × u(2)))
swayY = min(fy, 1 − fy, sway × (1 + 0.12 × u(3)))
phase = fraction(phase + 0.025 × u(1))
dx = around(32, dx × (1 + 0.04 × u(4)))
dy = around(42, dy × (1 + 0.04 × u(5)))
period = max(1, around(9.625, period × (1 + 0.03 × u(6))))
shape = max(0.35, around(1.5, shape + 0.08 × u(7)))
size = clamp(roundEven(3 + v × (size − 3)), 1, 5)
```

`fraction` keeps the fractional part of a turn. Try **zero variation**. The stars stay put, all at size 3, with the same 9.625-second pulse period. They still twinkle at different moments because each keeps its phase. At 100 the usual spread returns with small seed-dependent differences. Above 100 the sizes and periods diverge further, but sway amplitude stops growing. The bounds keep the drifting center within its cell before rounding. The base shuffle stays put through the variation sweep.

### Draw a moment

A live window reads UTC. The logical origin is noon UTC on 1 January 2000, independent of when the program started. In a test set in 2100, the first port drew the wrong tick just a third of a second past noon. Our integer clock and the release’s floating-point clock disagreed at the boundary. We restored the release’s order of operations and all 44 time-boundary comparisons matched.

```text
T = elapsed microseconds from the origin
unixSeconds = float64(946728000 + T div 1000000) + (T mod 1000000) / 1000000
tick = truncate((unixSeconds − 946728000) × 6)
t = tick / 6                         # real seconds
angle(p) = 2π × fraction(t / p + phase)

for each placed star
    wave = 0.5 + 0.5 × cos(angle(period))
    if wave ≤ 0.24, skip this star
    pulse = ((wave − 0.24) / 0.76)^shape
    level = min(size − 1, floor(pulse × size))
    px = roundEven((x + swayX × sin(angle(dx))) × 640 / columns)
    py = roundEven((y + swayY × cos(angle(dy))) × 358 / rows)
    add (px, py) to the dots for ink level
    if level ≥ 3
        halo = 5 if level = 4, otherwise 6
        add (px ± 1, py) and (px, py ± 1) to ink halo
    if level = 4 and pulse > 0.92, also add (px, py ± 2) to ink 7
```

A star’s size sets the brightness levels it can reach. The biggest stars gain their two outermost pixels only near the crest of a pulse. The eight inks, indexed from 0, are `#452D49`, `#523756`, `#624768`, `#83668C`, `#BCA1BA`, `#573E60`, `#462D49` and `#493452`. Cairo fills each group once at 70% opacity on a transparent surface, without antialiasing, in order **7, 6, 5, 0, 1, 2, 3, 4**. This puts the halos underneath their centers.

Remember the dot near `(508, 209)`? It’s slot 1149, counting from zero, in the second pass. At time zero its wave is about 0.138, well below the cutoff. Half a second later it reaches ink 0, one 3×3 square. At two seconds its pulse is about 0.988. Now ink 4 lights the center at `(505, 209)` and both outer tips appear. Seven squares, 63 lit pixels, all from the same placement.

Fill the output with opaque `#38233C`. Fit and center the drawing uniformly. Before enlarging the star grid 3× with nearest-neighbor sampling, clip out the lower left where `x < 1224` and `y ≥ 943` in the logical drawing. At 1080p that boundary lands at output row 947. The space above it lets stars show behind the [ten-row wall fade](The-Room-Stays-Lit#v111-starlight-at-the-seam) when the room is present.

A 120 ms timer asks GTK to draw again. The star image changes at **six logical ticks per second**. Asking twice in one tick can give the same picture. Skipping ahead or stepping back goes straight to that moment. You don’t have to play the preceding frames. In one live custom run we measured 41 presentation intervals after warm-up, with a median of 121.8 ms. That’s a short observation on the virtual desktop.

### How we checked a particular twinkle

On a suitable output, start `chops-shop-sky --world sky1-1729-160-145 --dev-control`. Wait for `ready`, then send one line at a time and wait for the reply.

| Input | Result in the newer preview |
| --- | --- |
| `frame 2000000` | Present the two-second scene at tick 12. |
| `share` | Read the current code and logical time without a repaint. |
| `reset` | Rebuild the same sky and present time zero. |
| `reset 1729` | Replace the seed within the active family, preserving the percentages. |
| `reset sky1-1729-60-40` | Apply the whole code and return to zero. |
| `reset classic` | Restore the original default at zero. |
| `quit` | Close the client. |

You can request a time in whole microseconds from 0 through `9223372036854775807`. The client reports the tick it used. The native client waits for Wayland presentation feedback for `ready`, `reset` and `frame`. We kept the requested logical time, acknowledged tick, monotonic presentation time and subsequent screen copy separate. A PNG file receipt confirms a write. It can’t tell you when a monitor showed the frame.

For the reference we ran the unmodified release with its violet Cage compositor in an isolated x86-64 guest. We held the application’s wall clock externally and let monotonic time run. Our first check followed an exposed rectangle through 41 requests over two seconds. It changed 12 times. We also matched 13 full-screen stills from separate starts. Separately, 73 offscreen images across nine output sizes matched the original painter byte for byte.

There’s a brief interval in the opening when the sky is fully lit and the artwork has yet to cover it. For the later independent study, we took the first eligible unobstructed output at each requested time. Two attempts missed that window and stayed in the record. Fresh starts supplied the missing observations. Across the two sampling schedules we obtained two clean observations at each of 56 distinct times.

The application running under Cage offered no acknowledgement of an applied seed, reset or logical time. Presentation feedback tells us when a surface appeared. It cannot tell us which logical tick that program used. A fresh launch can’t supply the missing reset receipt. That distinction matters even when every compared pixel agrees.

## Could a custom seed find the original?

Once the original was working, we tried a mischievous question. Suppose we took away the classic switch. Could one seed in the *new* family give us the old arrangement **and** keep it moving the same way?

Codex Sky ran the search offline. The live painter never searches, measures a reference or chooses a winner.

We divided each flat 1920×1080 output into four columns and two rows of **480×540** pixels. Number them 1–4 across the top and 5–8 across the bottom. Every proposal painted one complete sky at every time. We never assembled a picture from eight different winners.

- **2,048 guided worlds** kept the known layout word 514929 in the low half of the seed. We varied the high half. That preserved the base arrangement and let the new traits vary.
- **2,048 blind worlds** paired each of those high halves with a fresh low half. “Blind” describes how those seeds were drawn. The creator had already studied the reference.
- Both groups used 100% density and 100% variation. We scored the fit at **0, 0.5, 1 and 2 seconds**. We recorded the best world and tile in each group, plus a separate best whole-field choice, before capturing the eight later times. The search used offscreen candidate renders. We checked the selected worlds on labwc and reproduced their fit counts from the actual output.

A violet sky can be mostly empty. Giving credit for blank violet matching blank violet would make a dreadful star map look excellent. We used **exact foreground F1**. Pool the samples for the region. Count a match only where both images have the same non-violet RGB value at the same pixel and time. Divide twice that count by the sum of the two lit-pixel counts. Score an empty pair as zero. A star one pixel away, or one shade off, gets no credit there.

Each group had 16,384 world-and-tile pairs to choose from. That gives the winner plenty of chances to get lucky. Whole-field F1 broke tile-score ties, followed by the lower seed and then the lower tile number.

**The guided choice was `sky1-3856205626158340977-100-100`, tile 6**, the second tile from the left on the bottom row. Here is that *same world* in every row, scored from real output captures. The scale runs from 0 to 1. These scores describe the overlap of the stars, with no credit for the rest of the picture.

| Tile | Four fit times | Eight later times |
| --- | ---: | ---: |
| 1 | 0.6220 | 0.4035 |
| 2 | 0.6809 | 0.4446 |
| 3 | 0.6604 | 0.4253 |
| 4 | 0.5872 | 0.4177 |
| 5 | 0.5965 | 0.4288 |
| **6** | **0.7564** | **0.4406** |
| 7 | 0.5969 | 0.3981 |
| 8 | 0.6317 | 0.4252 |
| Whole field, pooled | 0.6439 | 0.4225 |

The later times were **3.25, 5.75, 8.125, 13.75, 21.25, 36.5, 55 and 89.625 seconds**. Tile 2 edged ahead on those observations. We kept the choice at tile 6. The best blind pair, on tile 4, went from 0.0531 to 0.0082. Even the guided world selected specifically for the whole field went from 0.6512 to 0.4351.

Across the eight later **full frames**, the world chosen on tile 6 lit 63,906 pixels against the original’s 65,979, counting each frame separately. Only 27,438 agreed exactly in location, time and color. That’s how two skies with similar amounts of light can score just 0.4225. A small difference in period has time to accumulate. A dot can wander to the next square, or go dark just as its counterpart lights up.

**No tested custom world matched a whole tile exactly across the fit times.** We tried 4,096 worlds at one pair of settings. That leaves almost all of a 64-bit seed space unexplored. Another custom seed might come closer or even match. The original itself is generated by code, and we already knew how to draw it exactly by keeping its recipe.

## What independent QA saw

Independent Codex QA had a different job. It fixed the checks before seeing the new outputs. Its inputs were public controls, lossless images and observation receipts. The implementation, this pseudocode and the exploratory winners stayed out of that handoff.

We registered a fresh list of **32 proposals plus the default** before capturing those proposals. All went through both passes. The creator had seen the original and had already done the separate search above. We recorded that exposure and excluded all 4,096 exploratory seeds from the new list. The independent results below belong to the **earlier frozen candidate**. Each full-screen comparison covers the sky-only view at 1920×1080.

| Question | Independent observation |
| --- | --- |
| Can we leave the default alone? | **164/164** full-screen comparisons with the original were exact. Returning from a custom sky to the default also gave **164/164** exact comparisons. These were repeated comparisons across 41 times, with the whole unobstructed Sky in view. |
| Can two people replay a custom sky? | For each of the public seeds `514929` and `1729`, fresh same-seed runs agreed at **41/41** times, every 50 ms from 0 to 2 seconds inclusive. The two seeds produced different images at every one of those times. |
| Do the settings matter? | Density worked across nine tested levels. The settings study covered **1,722 paired observations**, including variation and crossed extremes. Variation visibly changed the arrangement, size and twinkle. **One predeclared timing check was missed.** |
| Can you pass a code back and forth? | Both public example codes round-tripped. Independent round trips with non-default percentages remain unverified. |
| Could a custom proposal stand in for classic? | Eight tiles at 24 times, 250 ms apart from 0 through 5.75 seconds, gave **192/192 exact tile-time cells** for classic. The 32 custom proposals produced **0/6,144 exact cells**. |

There was a cost to choosing a favorite patch. Compared with the first registered proposal, QA reported about a **24% relative improvement** on the selected tile at held-out times and about a **4% relative loss** on the excluded tiles. Those changes are relative to that first proposal on QA’s comparison. They don’t measure how much of a picture matched.

So we have exact evidence for the observed default appearance, and repeatability evidence for custom skies. Formal same-seed replay against Cage is still unmeasured. The timing miss stays on the record. [Desktop Regression](Desktop-Regression) explains how those conclusions stay separate.

### What changed after the freeze

The later keepsake preview can export the original as `sky1-classic-514929`. In a running control session, pasting an unsupported revision such as `reset sky2-1729-100-100` gives a rejection and leaves the active sky and time alone. The frozen candidate exited on invalid control input.

Codex Sky verified that behavior on both families, including fresh imports. Six original 1080p comparison images now cover classic and `sky1-1729-160-145` at 0, 0.5 and 2 seconds. A clean build and a sanitizer build each passed all four native tests. Those checks give future revisions something concrete to preserve. They don’t extend the earlier independent verdict or promise identical pixels on every device.

## A thought from Tejas

<details>
<summary><strong>Interstellar spoilers</strong> · Why this reminded me of Amelia Brand</summary>

*Tejas’s reflection, paraphrased.*

I kept thinking about Cooper (Matthew McConaughey) wanting to go to Dr. Mann’s planet first. Dr. Amelia Brand (Anne Hathaway), daughter of Professor Brand (Michael Caine), makes the case for Edmunds’s planet. She has reasons a scientist can argue for, and a very personal one. She loves Edmunds. She wonders if that feeling, over such an impossible distance, might be worth listening to. By the end she’s standing on Edmunds’s habitable world, able to take off her helmet and breathe.

That’s what this little sky made me think of. We can do the math all the way down to the pixel. But how long should a star stay dark? How far should it wander? When should it get those two extra points of light? Those are the little choices Chop Dot made that gave the original its character. We tried thousands of other skies and I still wanted to keep that one. And now I can give someone a sky of their own.

[Cast at Paramount Movies](https://www.paramountmovies.com/movies/interstellar) · [Screenplay by Jonathan Nolan and Christopher Nolan](https://screenplayed.com/scriptlibrary/2018/3/14/interstellar)

</details>

The measurements told us which choices survived the move. We kept the original as the sky you come home to. And now, when you find a favorite, you can give it away and still keep it.

[Back to the workshop](Roadmap-to-v2) · [The earlier rendering study](Keeping-the-Stars-Live) · [Engineering wiki](https://github.com/tejas-adg/chops-shop/wiki)
