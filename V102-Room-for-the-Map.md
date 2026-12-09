# V1.0.2: Room for the Map

[GitHub release](https://github.com/tejas-adg/chops-shop/releases/tag/v1.0.2) · [Compare v1.0.1 to v1.0.2](https://github.com/tejas-adg/chops-shop/compare/v1.0.1...v1.0.2)

This patch promotes the live Earth / Local Traffic layout to a tagged release. V1.0.1 removed two internal rules and made the inner captions regular weight. V1.0.2 removes the captions themselves and gives those pixels back to the two illustrations. The main section heading and road-map place labels remain.

- **Globe:** Its square blit target grows from 161 to 175 pixels and moves up 15 pixels at the reference 424-by-208 pane. The orthographic model and square aspect ratio are unchanged.
- **Corridor map:** Same horizontal extent in the pane, but the raster starts 14 pixels higher and ends 10 pixels lower than in V1.0.1. Resizing the viewport is independent of the fixed longitude/latitude bounds: the corridor still spans Milpitas to San Martin and the same highway geometry is drawn.
- **Caltrans timestamp:** The report timestamp is now above the map, under the outer section heading. The time source and age-based coloring are unchanged; moving it does not change freshness policy.

[`maps_core.paint` at the release commit](https://github.com/tejas-adg/chops-shop/blob/e0477231df9093b7123d62eec136f93c0646a3e3/gui/maps_core.py#L356-L398) owns the geometry. It uses one `map_y` for the image and its place-label coordinates, and places the timestamp baseline two pixels above that raster. The update does not add a new data source or alter the route/closure filter, globe daylight calculation, chart or notebook.

**Verified on Raspberry Pi:** 10 regression tests; 1920×1080 offline Cairo render; isolated Cage/GTK smoke with both native renderers required. The [GTK smoke page](https://github.com/tejas-adg/chops-shop/wiki/GTK-Smoke-Tests) explains that last check and how to reproduce it. See [Earth and the road](https://github.com/tejas-adg/chops-shop/wiki/The-Earth-and-the-Road) for the projection, timestamp and layout mechanics.
