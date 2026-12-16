## 0.2.0

- The package no longer imports `package:flutter/material.dart`, which is deprecated as of Flutter 3.47. It now depends only on the widgets layer.
- When `edgeZoneColor` is null, the edge zone overlays now use `DefaultSelectionStyle.of(context).cursorColor` instead of `Theme.of(context).colorScheme.primary`. In a `MaterialApp` this is still the theme's primary color, unless `textSelectionTheme.cursorColor` is overridden or the scroller sits under a nested `Theme`. Without an ambient cursor color, `DragAutoScroller.defaultEdgeZoneColor` (`Color(0xFF6750A4)`) is used.
- Added `DragAutoScroller.defaultEdgeZoneColor`.

## 0.1.0

- Initial release.
- `DragAutoScroller` -- wraps scrollable content with edge-zone auto-scrolling.
- `AutoScrollDraggable<T>` -- drop-in `Draggable` replacement that signals drag state.
- `DragAutoScrollController` -- shared controller for cross-tree scenarios.
- `DragAutoScrollScope` -- `InheritedWidget` for same-tree lookup.
- Edge zone overlays with configurable color and threshold.
