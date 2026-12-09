# Function index

All **269 explicit Python function, method, nested-helper or class definitions** in 19 tagged Python modules with definitions. Each link points to the exact **v1.0.1** commit. Dataclass-generated methods and anonymous lambdas are not named definitions. The palette module contains constants only. For the shell entry points, see [Boot and process boundaries](https://github.com/tejas-adg/chops-shop/wiki/Boot-and-Process).

Internal helpers are indexed for source navigation, not presented as a stable public API.

## core/desk-panels.py

| Definition | Responsibility |
| --- | --- |
| [`clean()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L9) | Convert incoming values to printable text. |
| [`read_json()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L11) | Read a list from local JSON or return an empty list on ordinary read/parse failure. |
| [`events()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L17) | Parse event dates, titles and kinds and return a sorted list. |
| [`month_screen()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L25) | Lay out the month grid and optional agenda; use different marker roles for GTK. |
| [`month_screen.put()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L27) | Append a clipped month drawing command. |
| [`reading()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L69) | Wrap and lay out a limited number of reading notes. |
| [`reading.put()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L71) | Append a clipped reading-panel drawing command. |
| [`show()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/desk-panels.py#L89) | Run the curses view, redrawing only when size or layout changes. |

## core/log-gradient.py

| Definition | Responsibility |
| --- | --- |
| [`palette()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L25) | Emit console palette commands for the custom slots, or reconstruct their defaults. |
| [`wrapped()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L36) | Strip CSI escapes and measure wrapped rows in character cells, including wide/combining text. |
| [`rows_for()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L49) | Flatten wrapped entries and pad the visible window above the newest lines. |
| [`phase()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L55) | Map the original physical sequence to its repeating 65-step phase. |
| [`frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L59) | Reuse terminal cells when text scrolls, or paint changed rows with fallback ANSI colors. |
| [`main()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/log-gradient.py#L85) | Watch log and terminal size, then update the terminal, optional color plan and pet. |

## core/orbits.py

| Definition | Responsibility |
| --- | --- |
| [`orbit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L40) | Advance Keplerian elements, solve eccentric anomaly, and return position plus orbit samples. |
| [`orbit.point()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L47) | Project an orbital-plane ellipse point to complex ecliptic AU. |
| [`moon_vector()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L63) | Estimate the Moon’s Earth-relative xy, distance and z from a short periodic series. |
| [`moon_vector.trig()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L65) | Sum periodic trigonometric terms in the lunar longitude/latitude/parallax model. |
| [`moon_phase()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L80) | Compute the projected illuminated fraction, elongation phase label and waxing flag. |
| [`phase_disk()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L95) | Supersample the Moon’s illuminated disk into shaded ASCII cells. |
| [`whole_system()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L127) | Draw the compressed outer-system inset, resolving limited terminal glyph collisions. |
| [`whole_system.label()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L129) | Write a centered label bounded by the inset’s vertical edges. |
| [`whole_system.dot()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L137) | Map one complex position to a compressed overview cell. |
| [`make_stars()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L166) | Generate the deterministic star-property catalog used by the terminal and GTK. |
| [`starfield()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L176) | Drift and twinkle a stratified subset behind the inner ASCII orbits. |
| [`frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L207) | Return a complete colored ASCII view, adapting to pane size and UTC model time. |
| [`frame.put()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L209) | Write text/color into bounded grid cells, without terminal side effects. |
| [`frame.fit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L232) | Score a trial camera angle and return its uniform scale. |
| [`frame.project()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L238) | Rotate, aspect-correct and round a complex coordinate to a terminal cell. |
| [`live()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/orbits.py#L315) | Render the ASCII sky in curses and exit on q or Q. |

## core/shop-pet.py

| Definition | Responsibility |
| --- | --- |
| [`pose()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L18) | Provide the simple sit–walk–look loop for narrow panes. |
| [`mirror()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L55) | Mirror an ASCII pose, reversing directional punctuation as well as row order. |
| [`intentions()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L60) | Choose repeatable ball-game parameters and occasional wet landings by lap. |
| [`flight()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L69) | Return ASCII ball position along a toss, decreasing rebounds and roll. |
| [`play()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L90) | Make a scheduled wind-up, toss, splash or retrieval sequence for one lap. |
| [`play.walk()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L100) | Select an ASCII gait frame, position and optional flip. |
| [`play.between()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L103) | Ease between two positions during one part of the game. |
| [`sleep_clock()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L174) | Map elapsed wall-independent age into awake time plus optional nap progress. |
| [`schedule()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L181) | Partition awake time into patrol blocks and ball-game time. |
| [`ease()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L185) | Clamp and smooth a normalized progress value. |
| [`sweep()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L189) | Move between two terminal coordinates over a time interval. |
| [`furniture()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L192) | Interpolate bowl, lamp and plant positions across successive patrol blocks. |
| [`leg()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L201) | Return a walking terminal sprite facing along its direction of travel. |
| [`neighborhood()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L206) | Select pose and semantic action within the scripted wide-room patrol. |
| [`nap_pose()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L231) | Animate walking to bed, breathing and walking back out at nap boundaries. |
| [`window()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L238) | Build the ASCII window with weatherlike drifting cloud and intermittent star. |
| [`flies()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L246) | Generate three fly positions and flutter glyphs around the plant. |
| [`scene()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L256) | Build stage cells from width-dependent room, current props, ball and dog. |
| [`scene.paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L285) | Clip and compose character rows; remove backdrop cells under an opaque sprite interior. |
| [`draw()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/shop-pet.py#L328) | Diff sparse cell maps into cursor and color escapes for changed cells only. |

## core/workbench-smooth.py

| Definition | Responsibility |
| --- | --- |
| [`rgb565()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/workbench-smooth.py#L17) | Quantize an RGB triple into a packed 5/6/5-bit pixel. |
| [`gradient()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/workbench-smooth.py#L22) | Build the interpolated gold/violet ramp and resolve identical neighboring packed values. |
| [`tmux()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/workbench-smooth.py#L43) | Run the historical fixed-socket tmux read query and return output lines. |
| [`permitted()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/workbench-smooth.py#L48) | Verify the active VT and exact old Workbench client/pane geometry before recoloring. |
| [`main()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/core/workbench-smooth.py#L60) | Run the standalone historical framebuffer recolorer, guarded by device and plan checks. |

## gui/app.py

| Definition | Responsibility |
| --- | --- |
| [`rgb()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L41) | Parse a hex color to normalized Cairo RGB. |
| [`rgb565()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L45) | Decode packed console palette color into normalized channels. |
| [`notebook_ink()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L48) | Convert the anchored RGB565 ramp entry to Cairo RGB; preserve Dot ink or choose a contrasting author family. |
| [`fill()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L63) | Fill a rectangle in canvas pixels with a hex color. |
| [`text()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L67) | Draw at a text-cell column and row, with its 12-pixel baseline. |
| [`sky_runs()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L71) | Turn contiguous matching-color, nonblank ASCII cells into Cairo text runs. |
| [`Shop`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L83) | Own the dashboard model, timers’ inputs, and reusable surfaces. |
| [`Shop.__init__()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L84) | Set up helpers, fallbacks, workers and empty initial layers. |
| [`Shop.feed_loop()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L135) | Refresh one provider on its cadence and suppress repeated error classes. |
| [`Shop.layer()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L148) | Allocate a transparent image layer with a mono font. |
| [`Shop.update_log_layer()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L155) | Resolve annotation and preceding-author anchors over logical history, then render the bottom-aligned viewport. |
| [`Shop.read()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L171) | Refresh the log, desk, hardware and sky layers when their stamps change. |
| [`Shop.read.add()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L192) | Wrap the supplied log entry while preserving its logical sequence and author. |
| [`Shop.band()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L265) | Draw a horizontal rule interrupted by a title on the violet canvas. |
| [`Shop.rows()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L270) | Format a legacy text feed; sanitize, bound, and show waiting state. |
| [`Shop.weather_panel()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L282) | Compose weather text and transparent sprites in the clipped panel. |
| [`Shop.market_panel()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L313) | Delegate to native charts, falling back to the market text view on failure. |
| [`Shop.metar_panel()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L323) | Lay out ten airport reports in two columns with age and source state. |
| [`Shop.top_instruments()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L351) | Center CPU, temperature and fan gauges inside the Workbench header. |
| [`Shop.top_instruments.meter()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L353) | Convert the reading to a clamped text bar with the requested number of cells. |
| [`Shop.paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L373) | Scale, letterbox and compose the main dashboard layers. |
| [`Shop.paint_corner()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L423) | Render and nearest-neighbor enlarge the independent pixel pet, with ASCII fallback. |
| [`Shop.event_day()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L469) | Translate a clicked calendar cell into a real date or return no date. |
| [`Shop.details()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L479) | Return the title and kind for each event on the requested date. |
| [`App`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L482) | Own GTK application lifecycle, overlay and input handlers. |
| [`App.__init__()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L483) | Create the GTK application ID and its Shop instance. |
| [`App.do_activate()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L488) | Set up fullscreen drawing areas, input controllers and GLib timers. |
| [`App.update()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L522) | Sample the model and request a main redraw while mapped or in smoke mode. |
| [`App.update_corner()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L529) | Size and redraw only the Corner overlay at its own animation cadence. |
| [`App.point()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L545) | Invert the letterbox transform from pointer coordinates to text cells. |
| [`App.scrolled()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L551) | Constrain mouse-wheel scrolling to the Workbench and clamp the history offset. |
| [`App.key()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L565) | Return to the newest log entry on Home or End. |
| [`App.pop()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L571) | Construct and anchor a wrapped GTK popover. |
| [`App.pop.close()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L582) | Release the active reference and detach a closed popover. |
| [`App.clicked()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L588) | Dispatch clicks to log reset, calendar lookup or panel explanations. |
| [`App.verify()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/app.py#L600) | Assert the graphical layers and popover work, then exit the smoke run. |

## gui/feed_time.py

| Definition | Responsibility |
| --- | --- |
| [`updated()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/feed_time.py#L7) | Format a positive source epoch in Pacific time, or show that it is unavailable. |

## gui/maps_core.py

| Definition | Responsibility |
| --- | --- |
| [`_in_bounds()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L55) | Check that a longitude/latitude pair is in the corridor’s fixed bounds. |
| [`_parse_traffic()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L60) | Validate Caltrans records; keep active selected closures and newest source timestamp. |
| [`refresh()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L95) | Serialize refreshes, cap the response, and publish/persist a usable snapshot. |
| [`_t()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L122) | Draw a label at a pixel baseline with optional bold weight. |
| [`_line()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L131) | Stroke a polyline in the requested RGB and width. |
| [`_rect()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L140) | Fill an opaque rectangle at the supplied coordinates. |
| [`_project()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L170) | Express a geographic position in camera-space x, y and depth. |
| [`_marker_position()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L180) | Apply the disk roll and quantize a geographic location onto the globe. |
| [`_subsolar()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L187) | Estimate the geographic point with the Sun directly overhead at the UTC epoch. |
| [`_bengaluru_pair()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L204) | Fork two distinct glyphs from the Bengaluru anchor when they fit on the disk. |
| [`_globe_tex()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L230) | Render and cache the lit land/water sphere plus city markers. |
| [`_marker_spin()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L268) | Map marker depth to a smoothly changing camera speed in degrees per second. |
| [`_spin_angle()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L285) | Find the camera turn for elapsed time by inverting the time-per-angle table. |
| [`_draw_globe()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L294) | Select bucketed Sun epoch and camera angle and blit the globe. |
| [`_traffic_tex()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L309) | Paint low-resolution corridor geometry and markers over an optional translucent ground. |
| [`_traffic_tex.px()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L319) | Project corridor longitude/latitude into the road raster. |
| [`_draw_traffic()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L340) | Remove ended closures, compute staleness, draw the cached road texture and return label coordinates. |
| [`paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/maps_core.py#L356) | Compose the globe and closure map with whitespace rather than internal rules, regular-weight subheadings, and report timestamp. |

## gui/market_core.py

| Definition | Responsibility |
| --- | --- |
| [`_as_utc()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L48) | Normalize an epoch, date or datetime to UTC for market calculations. |
| [`_ranges()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L58) | Return the starts of trailing 30 days, YTD and six calendar months. |
| [`_price()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L65) | Convert and reject nonpositive or nonfinite prices. |
| [`display_name()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L72) | Bound optional provider name metadata, normalize whitespace and strip nonprinting characters. |
| [`_stamp()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L80) | Parse an ISO timestamp and normalize its offset to UTC. |
| [`_request()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L84) | Request bounded JSON from an allowlisted Coinbase product endpoint. |
| [`CoinbaseExchange`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L98) | Adapt Coinbase Exchange ticker and daily candles to the core schema. |
| [`CoinbaseExchange.ticker()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L103) | Read the latest Coinbase transaction-price timestamp and price. |
| [`CoinbaseExchange.history()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L108) | Query daily candles in bounded windows and retain only days in the requested range. |
| [`YahooCharts`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L130) | Adapt Yahoo chart results to the same ticker/history contract. |
| [`YahooCharts.chart()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L138) | Fetch or reuse a symbol’s chart packet, validating identity and honoring backoff. |
| [`YahooCharts.ticker()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L171) | Extract quote price, exchange timestamp, receipt time, and optional short/long provider display name. |
| [`YahooCharts.history()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L182) | Map daily samples to New York session dates and extract nonmissing closes. |
| [`_registry()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L199) | Pair public crypto and opt-in symbols with their approved provider adapters. |
| [`_load()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L206) | Validate cached version, providers, prices and horizon before exposing entries. |
| [`_save()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L239) | Snapshot state, serialize to a temporary file, flush and atomically replace the cache. |
| [`_entry()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L259) | Copy one symbol’s entry so a worker can change it outside the state lock. |
| [`_put()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L269) | Publish the replacement entry under the state lock. |
| [`_needed_start()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L274) | Find the first missing crypto date or refresh the recent tail; equity gets the full window. |
| [`refresh()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L287) | Schedule quote/history updates separately, retain valid data and report per-symbol status. |
| [`_chart()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L343) | Build a compact ASCII plot with time buckets and no invented closes. |
| [`rows()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_core.py#L373) | Format the current three-card page, these ranges, warnings and quote labels as terminal rows. |

## gui/market_pixel.py

| Definition | Responsibility |
| --- | --- |
| [`_rgb()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L24) | Normalize a chart hex color for Cairo. |
| [`_fill()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L28) | Fill a rectangle using the supplied opacity. |
| [`_txt()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L34) | Draw an isolated text label, optionally right aligned by text advance. |
| [`_ticker_name()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L48) | Measure symbol and quote extents, ellipsize the optional name into the remaining interval, then draw in muted gold. |
| [`_ticker_name.fits()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L63) | Test name advance and trailing ink extent against the reserved quote boundary. |
| [`_buckets()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L81) | Keep the last close in each horizontal calendar-time bucket with original offset. |
| [`_axis()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L94) | Format a compact numeric axis tick, with k where appropriate. |
| [`_lift_chart_ink()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L99) | Lift only chart colors five percent toward white. |
| [`_chart()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L104) | Clear the plot window when composited, then paint stair trace, tints and last point. |
| [`_chart.point_level()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L123) | Map high and low to quantized vertical levels; center a flat series. |
| [`_live_snapshot()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L163) | Select active range/page and gather symbol, quote, bounded display name and frozen chart inputs for the Cairo cache. |
| [`_surface()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L201) | Build/cache the panel surface keyed by dimensions, data and sky mode. |
| [`paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/market_pixel.py#L254) | Clip and blit the cached native chart panel; no disk or network reads here. |

## gui/metar_core.py

| Definition | Responsibility |
| --- | --- |
| [`normalize()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/metar_core.py#L19) | Validate observations, keep the newest valid station record and sanitize fields. |
| [`_load()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/metar_core.py#L39) | Revalidate a bounded local cache with the same normalizer used on responses. |
| [`refresh()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/metar_core.py#L52) | Poll NOAA, preserve known observations on error and replace cache on success. |
| [`format_station()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/metar_core.py#L80) | Format one station’s category, wind, visibility and age, including OLD or absent. |
| [`frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/metar_core.py#L93) | Convert the current observation snapshot to rows in predefined station order. |

## gui/pixel_corner_art.py

| Definition | Responsibility |
| --- | --- |
| [`_ink()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L17) | Cache conversion from a palette hex string to Cairo channels. |
| [`_r()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L21) | Rasterize a positive-size, integer-rounded rectangle. |
| [`_p()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L28) | Fill a closed polygon as pixel art. |
| [`_blit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L36) | Composite a cached surface at the tile origin. |
| [`_ctx()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L41) | Construct a no-antialias Cairo context on the tile. |
| [`_get()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L47) | Read a field from either a mapping or object-shaped frame. |
| [`_shadow()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L52) | Draw a small grounding/contact shadow. |
| [`_room()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L58) | Build the cached static wall, floor, rug, shelving, radio and mirror backdrop. |
| [`_window()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L126) | Paint the window frame, little skyline, Moon and shifting palm frond. |
| [`_bed()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L157) | Draw the dog bed in its fixed room position. |
| [`_couch()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L170) | Draw the sofa and fixed cushions/blanket from opaque shapes. |
| [`_lamp_glow()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L202) | Draw translucent lamp wash before the furniture if the lamp is on. |
| [`_lamp()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L218) | Draw lamp geometry, position and switched palette. |
| [`_bowl()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L235) | Draw the bowl and its age-stepped water highlight at the current position. |
| [`_plant()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L246) | Draw the flowerpot, petal sway and three independently moving flies. |
| [`_ball()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L271) | Draw the ball’s solid outline and small highlight. |
| [`_splash()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L277) | Paint short ballistic droplets and expanding bowl ripples. |
| [`_dog()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L303) | Build Chop’s mirrored jointed silhouette, pose offsets, face and mouth-held ball. |
| [`_play_window()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L470) | Reflect durable curtain state and animate pulling or window details. |
| [`_duck()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L497) | Draw the duck toy and action-dependent squash and squeak marks. |
| [`_radio()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L522) | Draw the radio state, glow and animated notes during radio activity. |
| [`_rolled_rug()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L543) | Draw the animated raised rug edge only during the rug sequence. |
| [`_paper()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L553) | Draw the paper’s flutter or captured position while corresponding beats play. |
| [`_cookie()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L571) | Draw the jar and the treat or crumbs during the relevant beats. |
| [`_play_fx()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L590) | Add foreground particles and accents for plant, treat, mote and cushion actions. |
| [`_mirror()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L624) | Show a reversed miniature reflection tied to the mirror activity. |
| [`render()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_art.py#L644) | Composite the static room, active props, dog and foreground effects into one tile. |

## gui/pixel_corner_motion.py

| Definition | Responsibility |
| --- | --- |
| [`clamp()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L51) | Clamp a value to an inclusive range. |
| [`smooth()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L54) | Apply cubic smoothstep to bounded normalized progress. |
| [`lerp()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L58) | Linearly interpolate endpoints by a supplied fraction. |
| [`sign()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L61) | Return a direction of −1 or +1, with +1 at zero. |
| [`Frame`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L65) | Carry the sampled motion, prop and effect state consumed by the renderer. |
| [`Beat`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L80) | Describe one timed, connected movement or hold with optional durable transitions. |
| [`Beat.frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L101) | Sample the beat’s position, phase, props, switches, possession and splash. |
| [`RouteBuilder`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L123) | Plan a route while propagating copy-on-beat room and character state. |
| [`RouteBuilder.__init__()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L125) | Initialize builder and durable room state at the starting pose. |
| [`RouteBuilder.beat()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L131) | Append a speed-bounded beat and advance planning state to its endpoint. |
| [`RouteBuilder.move()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L159) | Append a translation beat to the requested destination. |
| [`RouteBuilder.hold()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L162) | Append a beat at the current position with optional facing and detail. |
| [`RouteBuilder.pick_up()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L165) | Lift the free ball to its mouth anchor and transfer possession. |
| [`RouteBuilder.drop()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L176) | Set the carried ball back down along a short path. |
| [`aim()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L184) | Find the target anchor and facing given an activity and current props. |
| [`approach()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L204) | Build the chosen direct, detour, caution or other approach poses. |
| [`relocate()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L233) | Nudge a prop within its permitted span while moving the dog with it. |
| [`arc()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L244) | Choose flight duration and return a sampleable dry, wet or banked path. |
| [`arc.route()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L250) | Evaluate the continuous flight/rebound/roll path at elapsed seconds. |
| [`ball_game()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L275) | Sequence pickup, toss, watch, dry retrieval or splash reaction and rescue. |
| [`interaction()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L323) | Append the action-specific poses, state changes and effect tags. |
| [`leave()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L415) | Compose the selected departure, including the longer dash/lounge variants. |
| [`build_route()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L437) | Join approach, activity, exit and an interlude. |
| [`build_nap()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L446) | Plan walk-to-bed, a real 310-second sleeping beat and waking. |
| [`Scene`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L453) | Maintain one deterministic, elapsed-time-only state machine and route queue. |
| [`Scene.__init__()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L461) | Seed the route RNG, room and optional forced demo opening. |
| [`Scene._new_route()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L485) | Select/build a legal route; handle the nap schedule and splash cooldown. |
| [`Scene.at()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/pixel_corner_motion.py#L514) | Advance through every expired beat and return a Frame at the requested age. |

## gui/platform_core.py

| Definition | Responsibility |
| --- | --- |
| [`string()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L5) | Read and strip a local sensor file, returning None if unavailable. |
| [`number()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L9) | Parse a sensor file as an integer or return None. |
| [`find()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L13) | Find a child sysfs directory whose type/name matches the accepted driver names. |
| [`Sensors`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L19) | Collect read-only CPU, temperature and fan sensor values. |
| [`Sensors.__init__()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L20) | Discover thermal and cooling paths and initialize CPU counter history. |
| [`Sensors.sample()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/platform_core.py#L27) | Compute CPU usage between samples, convert temperature units and return fan RPM/level. |

## gui/shared_stars.py

| Definition | Responsibility |
| --- | --- |
| [`original_count()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/shared_stars.py#L12) | Compute the original population from sparse and dense references at the 30% setting. |
| [`_layout()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/shared_stars.py#L19) | Scale population by area and 1.10, then assign deterministic strata and independent phases. |
| [`_frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/shared_stars.py#L39) | Build/cache one low-resolution temporal bucket with drift, twinkles and occasional halos. |
| [`paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/shared_stars.py#L66) | Clip out the Corner and blit the low-resolution star layer at nearest-neighbor scale. |

## gui/solar_pixel.py

| Definition | Responsibility |
| --- | --- |
| [`_ink()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L40) | Convert palette strings to normalized ink values and cache them. |
| [`_fill()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L43) | Fill a nonempty raster rectangle. |
| [`_line()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L49) | Stroke a pixel-aligned polyline. |
| [`_font()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L56) | Select the local monospace font and requested weight. |
| [`_txt()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L61) | Paint a baseline-aligned caption, optionally centered/right-aligned. |
| [`_fit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L69) | Find the highest-scale rotation for the current inner-body projected positions. |
| [`_fit.fit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L73) | Evaluate edge demand and fit for one 2° search candidate. |
| [`_pixel_starfield()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L83) | Paint only the standalone panel’s own decorative starfield. |
| [`_body_pixels()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L115) | Build/cache the raster planet disk and its distinct art palette and surface patterns. |
| [`_planet()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L141) | Draw a planet disk plus the Sun’s corona or Saturn’s layered rings where relevant. |
| [`_phase()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L166) | Calculate lit Moon pixels from surface normal and Sun direction, adding painted surface cues. |
| [`_card()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L194) | Draw the inset card treatment used by standalone plates. |
| [`_label_planets()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L204) | Choose nonintersecting nearby inner-planet labels without moving body positions. |
| [`_angle_orbit()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L225) | Draw a round orbit from discrete samples. |
| [`_bounded_trails()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L230) | Project supplied AU trajectory samples and draw the line/last-point cross within the active clip. |
| [`_segment_distance()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L239) | Compute Euclidean distance to a clamped segment. |
| [`_crosses()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L245) | Detect strict crossing of two segments. |
| [`_crosses.turn()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L246) | Compute the signed orientation of three points using a 2D cross product. |
| [`_callouts()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L252) | Find candidate outer-body labels and their body-anchored leader endpoints. |
| [`_callouts.penalty()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L279) | Add overlap, crossing and text obstruction penalties to a leader candidate. |
| [`_paint_callouts()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L297) | Draw cached outer-body leaders first, then their text. |
| [`paint_header_join()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L307) | Draw short inset-to-header rails for callers using that helper; live layout omits them. |
| [`paint()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L316) | Render the complete native solar panel with theme, positions, phase, callouts, clocks and standalone options. |
| [`paint.inner_project()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L368) | Rotate, scale and snap a continuous inner-orbit position onto the art grid. |
| [`paint.full_project()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/solar_pixel.py#L402) | Compress radius and project a position onto the overview art grid. |

## gui/test_pixel_corner_motion.py

| Definition | Responsibility |
| --- | --- |
| [`builder()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L9) | Construct a reproducible starting route builder. |
| [`StageTest`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L12) | Group the six isolated stage unit tests. |
| [`StageTest.test_semantic_route_catalog()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L13) | Assert all 900 routes have distinct pose signatures and meet the coded count floors. |
| [`StageTest.test_default_reaches_every_route()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L25) | Seed runs and collect sampled routes until every catalog tuple appears. |
| [`StageTest.test_connected_and_bounded()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L44) | Sample beats to check movement and prop bounds, continuity and speed limits. |
| [`StageTest.test_sleep_splash_and_ball_continuity()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L68) | Verify the nap duration plus wet catch, dropped-ball and retrieval behavior. |
| [`StageTest.test_room_has_new_actions_and_durable_effects()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L92) | Verify the new room actions and that radio/curtain state persists across idle beats. |
| [`StageTest.test_sparse_time_and_live_defaults_deterministic()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_pixel_corner_motion.py#L113) | Compare dense and sparse time sampling and reject invalid age. |

## gui/test_presentation.py

| Definition | Responsibility |
| --- | --- |
| [`PresentationTest`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L23) | GTK/Cairo presentation regression suite; skipped only when those system bindings are unavailable. |
| [`PresentationTest.test_author_palette_separates_all_phases()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L24) | Assert the original ink and verify opposing color families for every RGB565 ramp phase. |
| [`PresentationTest.test_annotation_keeps_anchor_at_scroll_boundary()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L34) | Assert that an out-of-viewport paired line remains the annotation color anchor. |
| [`PresentationTest.test_annotation_keeps_anchor_at_scroll_boundary.seen()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L39) | Record the annotation foreground selected by the viewport renderer. |
| [`PresentationTest.test_ticker_label_fits_or_yields_quote_space()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L48) | Exercise full label, ellipsis and omission against the same quote at three widths. |
| [`PresentationTest.test_provider_names_are_optional_and_cache_compatible()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L65) | Use mocked metadata and disk fixtures to verify optional names and unchanged cache schema. |
| [`PresentationTest.test_provider_names_are_optional_and_cache_compatible.packet()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/test_presentation.py#L67) | Construct a fixed synthetic price packet with optional metadata. |

## gui/weather_core.py

| Definition | Responsibility |
| --- | --- |
| [`_number()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L38) | Accept finite numeric fields, excluding Python booleans. |
| [`_compact()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L41) | Validate remote units, current age and forecast fields and compact the payload. |
| [`_load()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L66) | Load/validate the cache, including old-format rows, or return no data. |
| [`_save()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L90) | Write complete JSON to a temporary file, flush and atomically replace the cache. |
| [`refresh()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L106) | Fetch and validate outside paint, preserving data on error and preventing overlap. |
| [`_condition()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L139) | Map a WMO condition code to a label and an icon category. |
| [`_wind()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L161) | Round wind to one of sixteen compass points and display mph, or Calm. |
| [`_stamp()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L166) | Format an instant as a short local clock label. |
| [`_countdown()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L169) | Format minutes rounded up until the next solar event. |
| [`_as_epoch()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L244) | Normalize a datetime/numeric clock input to Unix seconds for the panel. |
| [`_icon_key()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L249) | Choose the nighttime variant of the partly-cloudy art when needed. |
| [`_old_cache_day()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L253) | Infer day/night from neighboring solar events for old cache formats. |
| [`frame()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L261) | Build current/forecast text and icon placements from one snapshot. |
| [`rows()`](https://github.com/tejas-adg/chops-shop/blob/e1d11c3d5d7aec71d6ba1e66f274036f3958d421/gui/weather_core.py#L322) | Return only the text commands for callers that cannot paint native sprites. |

[Wiki home](https://github.com/tejas-adg/chops-shop/wiki) · [File map](https://github.com/tejas-adg/chops-shop/wiki/File-Map)
