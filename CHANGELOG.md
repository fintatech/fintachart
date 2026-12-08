# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.17] - 2026-12-08

### Added

- Volume Footprint chart type (`VolumeFootprintChartType`, type `volumeFootprint`). Every candle is split into price rows that show the volume traded at each level. Three views (`FootprintView`): buy / sell, delta and total. Two layouts (`FootprintLayout`): cluster and profile. Rows are sized automatically from the ATR (`rowSize: FootprintRowSize.AUTO`, `atrPeriod`, default `14`) or manually (`FootprintRowSize.MANUAL`, `ticksPerRow`, capped so a row never exceeds an average candle). Optional overlays: Point of Control outline (`showPoc`), Value Area (`showValueArea`, `valueAreaPercentage`, default `70`), diagonal imbalances (`showImbalances`, `imbalanceThreshold`, default `300`%), cell colours that follow volume intensity (`showGradient`) and per-candle summaries (`showSummary`, `summary`: buy / sell, volume, delta). Colours and borders come from `style` (`IFootprintStyle`) and fall back to the chart theme. Setters throw a `TypeError` for out-of-range values. The options are available in the chart type settings dialog and in a quick panel in the pane title, and hovering a cell shows its volumes in a tooltip.
- Volume Footprint data (`IFootprintDatafeed`). A chart datafeed that implements `requestLowerBars(request)` (`IFootprintLowerBarsRequest`) feeds the footprint with an estimate built from lower time frame bars. The lower time frame is the largest one that still gives at least 30 bars per candle, so the chart time frame must be at least 2 minutes. Each bar counts as buying or selling by its close against its open, then against the previous close, then by the previous bar's side. The optional `subscribeTrades(instrument, onTrade)` adds live trades (`ITrade`) to the last candle. Visible candles load nearest to the right edge first, up to 200 per pass. The chart shows a warning when the time frame is too short, the instrument has no volume or no tick size, or there are not enough candles for the automatic row size.
- New drawings: arrow (`TrendArrowShape`, `trendArrow`), a trend line with an arrow head, in the trend lines menu; arrow marker (`ArrowMarkerShape`, `arrowMarker`), a filled arrow with a tapered shaft, in the marks menu; highlighter (`HighlighterShape`, `highlighter`), a wide translucent freehand stroke. The scribble button is now a "Brushes" dropdown with Scribble and Highlighter.
- Line ends for open line drawings: trend line, extended line, ray, horizontal ray, polyline and trend angle. Each end is either normal or an arrow (`LineEnding.Normal` / `LineEnding.Arrow`). Ends are stored in the shape theme as `lineEnds: { start, end }` (`ILineEnds`) and edited in the new "Line ends" section of the drawing settings dialog. A shape type opts in through `Shape.features` (`ShapeFeature.LineEnds`) and sets its defaults with `Shape.defaultLineEnds`.
- "Scroll to the last bar" button on every chart of a `ChartContainer` (`Chart.scrollToLastBarButton`) (#753).
- `Chart.isActiveInContainer` — `true` for a standalone chart or the active chart of a `ChartContainer`.
- `Chart.refreshHoverCursor()`, `Shape.templateFromTheme(chartTheme, shapeType)`, `Toolbar.getTradePanelAmount()`, `Color.withOpacity(color, opacity)`, `Cartesian.distanceToSegment()` and `Cartesian.isPointWithinPolyline()`.

- Multi-chart workspaces (`ChartContainer`, alias `ChartsContainer`). A container arranges up to eight charts in one of seven predefined layouts (`MultiChartLayoutType`: single, two side by side, two stacked, one large with two small, 2×2, 3×2, 4×2), shares one toolbar between them and keeps track of the active chart, which gets an accent outline and receives the toolbar actions. Switching layouts keeps the existing charts, fills new cells with charts configured like the active one and hides charts that no longer fit without losing their configuration for the session. Adjacent charts are resized by dragging the divider between them (`minChartWidth` / `minChartHeight`), `resetSizes()` restores equal sizes, `maximize()` / `restore()` show one chart over the whole workspace. `saveState()` / `restoreState()` persist the layout, divider positions, active and maximized chart, synchronization options and every chart's instrument, time frame and state (`IChartContainerState`). Events: `ChartContainerEvent.LAYOUT_CHANGED`, `ACTIVE_CHART_CHANGED`, `CHART_ADDED`, `CHART_SHOWN`, `CHART_HIDDEN`, `MAXIMIZED_CHANGED`, `SIZES_CHANGED`, `SYNC_CHANGED`, `STATE_CHANGED`, `TOOLBAR_LOADED`.
- Chart synchronization in a workspace (`MultiChartSync`, `ChartContainer.sync`). Eight independent options (`IMultiChartSyncOptions`): symbol, chart type, time frame, visible range (mapped through dates, so charts with different time frames stay aligned), appearance (theme, grid), indicators (added, removed and re-parameterized together, calculated on each chart's own data), crosshair (same timestamp on every chart with each chart's own price, hidden when the pointer leaves the source chart or the timestamp is out of view) and drawings (created, moved, restyled and deleted together, only between charts of the same instrument). Enabling an option aligns the other charts to the active chart right away.
- Layout picker in the top toolbar (`ToolbarItem.Layout`) with a preview of every layout, the synchronization switches and a "Reset sizes" action, plus a maximize / restore button (`ToolbarItem.Maximize`). Both appear only when the chart belongs to a `ChartContainer`.
- `Chart.multiChart` — the `ChartContainer` the chart belongs to, `null` for a standalone chart. `Chart.isDisposed` is now public and `Chart.toolbar` is writable, so a container can hand the shared toolbar to every chart.
- `IndicatorEvent.PARAMETERS_CHANGED` — fired on the chart when an indicator's parameters or properties are changed through the settings dialog (and on undo / redo), with the applied changes (`IIndicatorParametersChange`).
- `Shape.id` is now writable so an integration can give counterpart drawings on several charts a shared identifier.

### Changed

- The close button of a position no longer removes the position from the chart by itself. It fires `PositionBarEvents.CLOSE_POSITION_CLICKED`, and the position goes away when the integration removes it, so a cancelled or partial close keeps it on the chart (#751).
- The trading context menu takes the order quantity from the trade panel amount when the panel is shown, and from the default quantity in the order settings otherwise (#751).
- Order and position labels on a pane now share one left edge and one quantity column. The labels are as wide as the widest of them and end before the price axis instead of taking a fixed 180 px slot, and the stop-loss / take-profit buttons follow them (#757) (`TradingLabelLayout`, `OrderBar`, `OrderLabel`, `PositionBar`, `PositionTPSL`, `TradingTool`).
- In a `ChartContainer`, only the active chart expands stop-loss / take-profit orders. The unrealized P/L of positions is shown on every chart. Making another chart active clears the trading selection on the previous one (`OrderBar.collapseChildOrders()`) (#708).
- The cursor turns into a pointer over a drawing that can be moved, and updates when drawings are locked or unlocked (`Chart`, `Shape`).
- Indicator panes get 20 px of padding at the top and a small padding at the bottom, so plots no longer touch the pane edges (`VerticalAxis`).
- On a tick, indicators recalculate only the last bar and continue from their running state instead of recalculating the whole history. On a tick or a new bar, the last bars are copied into the existing input rows and plot data rows, nested indicators included, instead of copying all the data. When the rows cannot be synced, the indicator falls back to a full recalculation (`Indicator`, `IndicatorDataRowsInput`, `IndicatorCache`).

### Fixed

- Indicators and scripts removed and re-added their plots and line levels on every refresh. Plots and levels that are already on the pane are now kept, and a pane keeps its plots ordered by `zIndex` when new ones are added (#668) (`Indicator`, `Pane`).
- At the start or end of the data, scrolling shrank the visible range. Both edges now move together, so the range keeps its width. Zooming out past the visible-bar limit no longer scrolls the chart (`HorizontalScale`).
- Dropdowns of the left toolbar were covered by the left side of the bottom toolbar (#662), and in narrow or multi-chart layouts they could stick out past the left or right edge of the chart. They are now kept inside the chart horizontally as well (#755) (`ToolbarDropDownButton`).
- Full window mode in a `ChartContainer` moved a single chart over the page. It now expands the whole workspace. Full screen and full window events of other containers are ignored, and the window mode menu is updated only in its own chart (`ChartContainer`, `WindowModeHandler`).
- A drawing whose type was missing from a custom theme had no theme and failed to paint. The entry of the default theme is used instead. A position drawing with a partial theme lost its buy / sell fills (`Shape`, `PositionShape`).
- The drawing settings dialogs threw when their modal container or optional labels were not on the page (`ShapeSettingsDialog`, `PositionShapeSettings`).
- A removed drawing could stay the chart's hovered object (`Pane`).
- The "Scroll to the last bar" button was shown even when `ToolbarItem.ScrollToLastBar` was hidden (#753) (`HorizontalScale`).
- Form fields in dialogs were styled incorrectly in Safari (#705).
- The time frame dropdown closed when the window was resized or scrolled while a field in it was being edited, for example when the on-screen keyboard opened on mobile. It now stays open, fits its height to the visible part of the window and keeps the field in view (#760) (`TimeFramePicker`).
- Script titles and other pixel-anchored script shapes drifted further down on every re-display: the pane-legend offset was added to the shape's own points, and a shape keeps a reference to the `options` of the state it was restored from, so the shifted coordinates leaked back into that state and were offset again whenever it was shown another time (hovering back to a bar, a realtime title update, a re-run of the script). The offset is now applied when the shape is painted (`Shape.layoutOffsetY`, formerly on `TextShape` only) and the points stay as the script defined them (`Indicator`, `Shape`, `TextShape`).

## [3.1.16] - 2026-10-06

### Added

- `Chart.touchScrollSpeed` — one-finger pan speed on touch devices, where `1` tracks the finger exactly. Default `0.6`; throws for values that are not finite or not greater than zero.
- `Chart.isPinchActive` / `Chart.setPinchActive()` — whether a two-finger pinch owns the current touch sequence. While it does, panning, shape dragging and the long-tap context menu stand down. A watchdog releases it if the final `touchend` is lost.
- `PinchMotionEvent` — two-finger pinch handler used by panes and the time axis. It reports `scale` (relative to gesture start), `scaleDelta` and `center`, and can be tuned with `minDistance` / `minScaleStep` (`IMotionEventPinchConfig`).
- `Chart.refreshIndicatorsFrom(startIndex)` and `Indicator.refreshFrom(startIndex)` — recalculate indicators from a bar index and keep the values before it.
- `HorizontalScale.isTouchZooming` — whether a pinch zoom is in progress.

### Changed

- `HorizontalScale.handlePinchZoom()` now takes `(scale, anchorRatio)` — the scale relative to gesture start and the pinch midpoint across the plot from `0` to `1` — instead of two `Touch` objects.
- `MouseWheelMotionEvent` now handles the mouse wheel only. Touch pinch moved to `PinchMotionEvent`.
- Faster indicator updates. When bars are appended, only the new tail is recalculated (going back by the indicator's period) instead of the whole series. Hidden indicators, and indicators on a pane hidden behind a maximized one, put off recalculation until they are shown again (`Indicator`).
- Smoother one-finger panning on mobile. Touch moves are processed at about 30 fps instead of 20, and movement below a pixel carries over to the next frame instead of being dropped (`Chart`).

### Removed

- `HorizontalScale.initialTouchDistance` — use `HorizontalScale.isTouchZooming` instead.

### Fixed

- Script indicators flickering on every realtime tick. A realtime update re-declares the fill area with `removePlotArea()` + `addPlotArea()` and refreshes the indicator in a later frame, so the frame painted in between had no area; a refresh also re-inserted the line plots after the area, so the area alternated between being drawn under and over the lines. `removePlotArea()` now takes effect on the next `refresh()` (adding the same pair again before that keeps the plot), and the area is always painted under the lines (`Indicator`).
- A `values` access inside `onInitializeIndicator()` advanced the current bar on every refresh but the first, leaving the first bars of every plot at zero (`Indicator.refresh`).
- Script titles and other pixel-anchored script shapes were drawn from the top of the pane, underneath the pane legend (instrument title and indicator rows). They are now laid out below the legend and follow it when its height changes (`Indicator`).
- The indicator settings dialog did not open for indicators with more than three plots, script indicators in the first place: the default style factory had captions for one to three plots only and threw for the rest, and it counted the fill area as a line plot. Plots beyond three are now captioned with their series name and fill areas are skipped (`PlotStyleControlFactory`).
- Text labels emitted by a script (Buy@ / Sell@ and the like) overlapped each other when the signals were close. The visible labels of an indicator are now laid out before painting and stacked downwards where they would intersect (`Indicator`, `TextShape`, `Pane`).
- Pinch-to-zoom on mobile devices was erratic (#50). It zoomed around the centre of the visible range instead of the fingers, drifted as the fingers moved, panned the chart at the same time and could open the long-tap context menu. The bar under the fingers now stays pinned for the whole gesture, and zoom stays within the scale's visible-bar limits. The chart container now sets `touch-action: none`, so the browser (iOS Safari included) no longer page-zooms or scrolls the page over the chart. A cancelled touch (`touchcancel`) no longer leaves the chart unable to pan (`Chart`, `HorizontalScale`, `HorizontalAxis`, `Pane`, `MoveMotionEvent`, `ContextMenuMotionEvent`).
- The chart jumped back to the last bar while it was dragged into history that could not be loaded yet. A declined history request re-applied the session filter and scrolled the view to the last bar (`Chart.requestMoreBars`, `ChartTypeBase.TradingSessionHoursCheck`).
- On HiDPI screens canvas content could be drawn at the wrong scale after a resize that kept the canvas size. The device-pixel-ratio transform is now re-applied on every resize (`HtmlHelper`).
- Order, position, stop-loss and take-profit tags were misplaced when the left price scale was shown, and so were their quantity click areas (`OrderBar`, `OrderLabel`, `PositionBar`, `PositionTPSL`, `STTP`, `TradingTool`).
- The logo watermark was drawn under the left price scale. It now starts at the plot area (`Pane`).
- `FintaChart.Themes.<name>`, `FintaChart.Theme.<Name>` and `Themes.byName()` threw a `ReferenceError` when the page had not loaded that theme's script. They now return `null` (`Theme`).
- Toolbar dropdowns (the time frame picker and other toolbar menus) overflowed past the bottom of the chart and under the bottom toolbar (#662). They are now kept inside the chart area: a dropdown shrinks to the room below the button, or opens upwards when there is not enough room below (`ToolbarDropDownButton`, `TimeFramePicker`).

## [3.1.15] - 2026-09-17

### Added

- **Plot areas for any indicator.** `Indicator.addPlotArea(name1, name2, aboveColor, belowColor)` now remembers the two plots it fills between instead of resolving Ichimoku's `Senkou Span A` / `Senkou Span B` by name, so a custom or script-driven indicator can declare a cloud of its own. `aboveColor` paints the segments where the first series is above the second one. New `Indicator.removePlotArea()` detaches it again — the pair is replaceable at runtime, which is what a script result needs. A fill whose plots no longer exist hides itself instead of throwing.
- **Per-plot displacement.** `Indicator.setPlotDisplacement(name, bars)` shifts a single plot along the time axis — positive into the future (as Senkou spans do), negative into the past (as Chikou Span does) — for both the line and any area drawn between displaced plots. Ichimoku keeps its built-in behaviour unchanged when nothing is set.
- **Script bar repaint.** `Indicator.setBarStyles()` / `upsertBarStyles()` / `clearBarStyles()` recolor individual bars by timestamp (`IScriptBarStyle`). Overrides are removed with the indicator and are not saved into the chart state.
- **Script panel background.** `Indicator.setPanelStyle()` / `clearPanelStyle()` paint a flat or gradient background on the indicator's pane, the price pane or the whole chart without changing the theme (`IScriptPanelStyle`).
- `ITradingSessionRange.timezone` — exchange timezone for the session filter; the chart timezone is used as a fallback.

### Changed

- Built-in indicators (SMA, EMA, WMA, MACD, RSI, CCI, ATR and others) skip `NaN` input values instead of producing `NaN` for the rest of the series.
- Faster shape rendering and hover handling: cached geometry and theme, off-screen culling, throttled free-hand drawing (`Shape`, `Pane`).

### Fixed

- Script shifted after the end of trading hours: the RTH filter is now re-applied to appended bars and loaded history (`Chart`, `ChartTypeBase`).
- Session filter: the chart scrolls to the last bar after switching sessions; chart checkbox styles no longer affect the host page.
- Picture-in-Picture mode: dialogs, context menus, dropdowns and tooltips now open in the chart's window instead of the main page.
- Wrong pane position after dragging a pane splitter; the splitter could not be dragged on touch devices while panning was active (`PanesContainer`).
- Event listener leaks when adding and removing indicators and shapes (`HotkeysHandler`, `Indicator`, `Shape`).

## [3.1.14] - 2026-08-27

### Added

- **Bar Marker** customization (`BarMarkerShape`): six additional glyphs on top of dot / arrow-up / arrow-down — `square`, `diamond`, `star`, `cross`, `line`, and `arrowAuto` (points down above a bar, up below it) — selected through the new `BarMarkerKind` enum.
- Bar marker colouring: `markerColor` (new `BarMarkerColor` enum — `auto` follows the candle direction, seven presets, or `custom` paired with `customMarkerColor`) plus an optional `gradientFrom` / `gradientTo` gradient fill.
- Bar marker badge styling: `badgeBorderRadius`, `badgeBorderColor`, `badgeBorderWidth`, `backgroundColor`, and `textColor`.
- `connectLines` and `neighborSearchRange` on `BarMarkerShape` — `line` markers within the search range are joined by a connecting line, so a series of markers reads as a single path.
- `anchorSource` (new `BarMarkerAnchor` enum — `high`, `low`, `open`, `close`, `point`) and `offsetY` on `BarMarkerShape`, controlling which value the marker attaches to and its distance from the bar. `position` also gains `auto`, placing the marker above or below by candle direction.
- Text macros in the bar marker label — `{price}`, `{open}`, `{high}`, `{low}`, `{close}`, `{volume}`, `{time}` (`HH:mm`) and `{date}` (`YYYY-MM-DD`) are resolved against the bar the marker sits on (`BarMarkerShape.resolvedText`).
- A **Bar Marker** section in the Shape Settings dialog exposing all of the above — marker type, colour (with a custom colour picker), gradient, badge radius / border / background / text colour and the connect-lines switch — with en and uk localization (`ShapeSettingsDialog`).

### Changed

- `BarMarkerPosition` and `BarMarkerKind` are now TypeScript enums instead of plain string-constant objects, and `position` / `marker` are typed with them. The string values are unchanged; TypeScript consumers assigning raw string literals should switch to the enum members.
- Bar markers adapt to the chart type: line and area charts default to the `line` glyph with connecting lines enabled, and Point & Figure charts anchor markers to the P&F columns instead of the raw OHLC rows (`BarMarkerShape`).

## [3.1.13] - 2026-08-26

### Added

- `toolbarHiddenItems` chart option — hides individual toolbar buttons and groups, addressed through the new `ToolbarItem` enum (array or `{ item: true }` map) and changeable at runtime via `Chart.setToolbarHiddenItems()` (`ToolbarItem`, `Toolbar`, `Chart`).
- `ChartEvent.CLICKED` / `PaneEvent.CLICKED`, carrying an `IChartClickInfo` payload — pane, date, bar index, price, coordinates and the native event (`Chart`, `Pane`).
- **Bar Marker** drawing shape: a dot or arrow with a text label pinned above or below a bar, with its own toolbar button and en/uk localization (`BarMarkerShape`).
- `showIndicatorLegend` and `showCrossHairBarOffset` chart options — pin the indicator legend on/off regardless of chart width, and append the offset from the last bar to the crosshair's date label (`Chart`, `CrossHair`).
- Line-plot projection: `projectionBarsCount` and `projectionType` (`trend`, `flat`, `damped`, `regression`, `sma`, `polynomial`) draw a dashed continuation of the line past the last bar (`LinePlot`, `Plot`).
- **Properties** tab in the Indicator Settings dialog listing an indicator's boolean script properties; hidden when it has none (`IndicatorSettingsDialog`).
- `Indicator.setTitleItems()` for script-supplied legend entries, `Plot.excludeFromAutoScale`, and `Chart.setMobileInputMode()` to switch between touch and mouse input at runtime.

### Changed

- Mobile performance pass: repaints capped to ~30 fps during gestures, throttled and batched `touchmove`, sub-pixel bar conflation, bounding-box pre-checks before geometry hit tests, and lighter event snapshots (`Chart`, `Pane`, `Shape`, `BarPlot`, `RefreshOptimizer`).
- Indicator legend now renders the BBCode markup emitted by the script engine's `SetTitle` (`Indicator`).
- Session filtering compares bars in exchange-local time instead of browser time; the unused "Hide Trading Hours" entry was removed from the Sessions menu (`BarCalculator`, `ChartTypeBase`, `Pane`) — [#640].
- Custom script overlays on the price pane no longer take part in its auto-scale — a script plotting zeros used to drag the scale minimum to zero and lock the vertical axis (`Indicator`, `Plot`, `VerticalAxis`).
- **Price Options** tab restored in the Main Settings dialog (`MainSettings`).

### Fixed

- Duplicate indicator shapes when a shape arrived with an id already on the chart (`Indicator`).
- Crash on state restore for calculated series (`Plot`, `ChartTypeBase`).
- Wrong scale ratio after restore — `VerticalAxis.restoreState()` read `minAllowedValueRatio` from `minAllowedValue`.
- Context-menu submenus overflowing narrow (mobile) viewports (`ContextMenu`).
- Axis labels left squashed after a HiDPI → 1x transition (`HtmlHelper`).

## [3.1.12] - 2026-08-11

### Added

- Added **date-range presets bar** in the bottom toolbar (`1D 5D 1M 3M 6M YTD 1Y 5Y All` + a calendar button opening a **custom date range** popup with From/To inputs). Presets switch to a suitable timeframe (resolved against `supportedTimeFrames`) and show the requested period; the custom range auto-picks a timeframe targeting ~200 bars. New public API `Chart.setVisibleDateRange(startDate, endDate?, timeFrame?)` — loads missing history (batched `moreBars` requests) before applying the range; `startDate: null` shows all available history. New `calendar` SVG icon and `dateRange.*` localization keys (en, uk).
- Custom in-house **date picker** for the date-range popup (`ToolbarCalendar`). The native `<input type="date">` fields are replaced with read-only text fields carrying a `calendar` icon and a themed calendar panel with month/year navigation, "Today" and "Clear" actions. New `dateRange.clear`, `dateRange.today`, `dateRange.months` and `dateRange.weekdaysShort` localization keys (en, uk).
- Compact **drop-up menu** for the date range, shown whenever the inline preset chips no longer fit the bottom bar. Lists every preset with a descriptive hint (e.g. "5 days in 15 minutes intervals") plus a "Go to…" item that opens the custom-range popup. New `dateRange.label`, `dateRange.goto` and `dateRange.menu.*` localization keys (en, uk).
- Mobile layout for the bottom toolbar: phones always get the drop-up menu (inline chips are too small as touch targets and never fit), and the bar gains responsive `tcdBarNarrow` (< 480 px) / `tcdBarTiny` (< 330 px) modes so the timezone selector shrinks instead of breaking the layout. A new `onDocumentTap` helper de-duplicates `touchend` / `click` (700 ms window) so a single tap doesn't both open and close the menu (`Toolbar`).
- **Render Quality** setting (Low / Medium / High) in the Main Settings dialog (`tcdMainSettings_renderQuality`). Exposed as `Chart.renderQuality`, it caps device-pixel-ratio (`HtmlHelper.dprCap` → 1 / 2 / unlimited), scales `horizontalScale.maxVisibleBars` (base 750 mobile / 2000 desktop, ×0.5 / ×1 / ×1.5) and clamps `RefreshOptimizer.interval` (30 fps / 60 fps / native), trading sharpness for speed on weak devices. New `theme.dialog.renderQuality.*` localization keys (en, uk).
- Indicator values in the **OHLC card**. New public `Indicator.hoverValues(record?)` returning one `IIndicatorHoverValue { name, color, value }` per plot (falling back to the last record when the hovered one is out of range). The primary pane's card lists every indicator on the chart, including those living on their own sub-panes; sub-pane cards list only their own. New `tcdOHLCCard_indicators*` style hooks (`Indicator`, `Pane`, `Toolbar`, `OHLCCard.scss`).
- Shape rendering driven by indicator data: an indicator can now emit drawing shapes together with its values, including shapes arriving with real-time stream updates (`Indicator`).
- **BBCode** parsing and rendering in text shapes — new `Utils/BBCode.ts` module wired into `TextShape`, so indicator-supplied and user text can carry inline markup.

### Changed

- Chart rendering optimization pass (`Chart`, `Pane`, `CanvasRenderer`, `CanvasLayer`, `RefreshOptimizer`, `DomUtils`): `window.resize` handling is now `requestAnimationFrame`-throttled behind a pending guard with `isDisposed` / `_rootDiv` checks; new throttled `Chart.refreshOnTickAsync()` (25 ms floor, called from `DatafeedCore`) keeps an active feed from forcing a full repaint every tick, and its timer is cleared in `dispose()`; bounding rects are cached via `DomUtils.cachedBoundingRect` (used by `CrossHairComponent` instead of `offsetWidth`, removing layout thrash); gradients are cached; wheel and move events accumulate before dispatch (`MouseWheelMotionEvent`, `MoveMotionEvent`); horizontal-scale ticks are built only for the visible window (`FloatingHorizontalAxisAdapter`).
- `BarPlot.drawBars` accepts an optional `yCache: Float64Array[]`, so open/close/high/low pixel coordinates are computed once per repaint instead of calling `coordinateMapper.yByValue` per bar.
- `TradingSessionHoursCheck()` re-enabled (`ChartTypeBase`) — the whole body had been commented out. RTH/ETH bar recalculation, the `TRADING_SESSION_UPDATE` event, indicator refresh and scale refresh work again.
- Dev-only on-screen FPS / frame-time meter added to `Chart` (localhost and private IPs only) for rendering diagnostics.

### Fixed

- Flickering and initialization errors for charts in inactive (hidden) tabs (`Chart`, `HorizontalScale`). The `hasRenderSize()` guards were removed from `paint()`, `refresh()` and `InitializeVisualDimensions()` so a hidden chart still initializes and paints at 0 px — canvases, axes and renderers exist by the time positions or orders arrive in a background tab. `HorizontalScale` keeps the last valid column width instead of poisoning pixel→record conversions (and ignores pixel scrolls with an invalid width), and the hidden→visible transition refreshes synchronously so the first painted frame is already correct.
- Trade label overlapping when several positions are on the chart (`PositionBar`, `PositionTPSL`, `STTP`, `OrderBar`, `OrderLabel`, `StopLoss`, `TakeProfit`, `HorizontalAxis`). The `kind` / `quantity` text widths were module-level globals shared by every position bar and are now per-instance fields.
- OHLC cards could be dragged outside the chart and break; they are now clamped to the chart bounds (`Chart`, `Pane`, `Draggable`, `OHLCCard.scss`).
- Volume bar normalization in the OHLC card (`Pane`).
- Duplicate indicator "frames" appearing on save, caused by an unmanaged restore-indicators timer (`Chart`).
- Incorrect rendering of shapes arriving with real-time indicator updates (`Indicator`, `TextShape`).
- Incorrect parsing of numbers written with a thousand separator in the shape settings "Points" tab (`ShapeCoordinatePane`).
- Horizontal-scale glitches when applying a custom date range (`Chart`, `FloatingHorizontalAxisAdapter`).
- Assorted mobile fixes: compare-instrument settings, chart snapshot handling, pane interaction, shape templates, instrument search, toolbar drop-downs and drag panes (`CompareInstrumentSettings`, `ChartSnapshotHandler`, `Pane`, `ShapeTemplateSettings`, `InstrumentSearch`, `Toolbar`, `ToolbarDropDownButton`, `DragPane`, `Draggable`).

## [3.1.11] - 2026-07-06

### Added

- Position drawing shape: leverage-based position sizing. New `leverage` option on `PositionDrawingShape` (defaults to `1`) drives `Qty = (accountSize × leverage) / entryPrice` — stop distance no longer affects sizing. New calc outputs `accountTooSmall` / `minLotSize` (derived from `instrument.mappings[provider].minOrderSize / contractSize`), new `ShapeEvent.ACCOUNT_TOO_SMALL_CHANGED` event, and an in-canvas "Account size is too small for this instrument" warning. Settings dialog gains a Leverage input. Aligns with TradingView's position-tool sizing model.
- **"Default"** button in the Indicator Settings dialog (`tcdIndicatorDialog_btn_default`) resets the indicator's parameters via a confirmation prompt: builds a fresh indicator of the same type, applies `resetDefaults()`, dispatches an `UpdateIndicatorCommand` (so the change is undoable), and rebuilds all tab controls without closing the dialog. Visibility tab is now also revealed when applicable.
- `TradingTool.getDisplayedBidAsk(fallbackPrice?)` protected helper returning current `{ bid, ask }` from `chart.lastBid` / `chart.lastAsk`, falling back to the last close or supplied price when the live quote is missing or non-positive. Used by SL/TP validation for open positions.
- New chart-level toast localization keys for the copy-image flow: `toolbar.snapshot.copyImageSuccess`, `toolbar.snapshot.copyImageDownloaded`, `toolbar.snapshot.copyImageFailed` (en, uk).
- Draggable **OHLC card** overlay showing O/H/L/C plus **Volume** and **Change**, toggled from a new toolbar **"OHLC Cards"** menu. Ships five display variants — Compact, Outline, Compact Row, Bluetab, and Progress Bars — with an `open-OHLC-card` toolbar icon and en/uk localization (`OHLCCard`, `Pane`, `Toolbar`, `Draggable`).
- Two new indicator parameters — **Multiplier** and **Box Ratio Smoothing** — exposed across the volume/flow indicators (AD Index, Chaikin Money Flow, Chaikin Oscillator, Ease of Movement, OBV, TRIX, Volume Oscillator), wired through `IndicatorParam` and the parameter-control factory with en/uk labels.
- Pending-confirmation state for chart trading via `TradingTool.setDimmed(value)`: an order or position dims (its theme colors multiplied) while a placement or modification awaits backend confirmation, preventing duplicate actions. Take-profit and stop-loss lines are now also supported on open-position bars (`OrderBar`, `PositionBar`, `StopLoss`, `TakeProfit`, `TradingTool`).

### Changed

- Order-entry panel ("trade from the chart"): the quantity calculator gains preset value buttons populated from the instrument's static quantities plus a toggleable "set" action, and limit/stop inputs now seed through `NumericField.setValue` for correct tick formatting (`Toolbar`).
- Stop-limit order rendering improved (`OrderBar`, `STTP`, `Chart`), with dedicated stop-limit color tokens added to all bundled themes (default, dark, fintatech dark, gray, olive, orange, purple, sky, teal).
- Position drawing tool: Open P&L formula corrected, and its color rendering and context menu updated (`PositionDrawingShape`, `OrderBar`, `PositionShapeContextMenu`, en/uk).
- Fibonacci drawing settings and drawing-template behavior reworked (`FibonacciShapeSettings`, `ShapeCoordinatePane`, `ShapeSettingsDragPane`, `ShapeTemplateSettings`, `ColorPicker`), including the templates drop-down styling.
- Shape settings dialog restyled with updated drop-down handling and a refreshed "Points" modal (`ShapeSettingsDialog`, `ToolbarDropDownButton`).
- Alert editing from the chart's trading context menu improved (`TradingContextMenu`).
- `ChartSnapshotHandler.saveToClipboard()` rewritten: now uses the async `navigator.clipboard.write([new ClipboardItem({ 'image/png': blobPromise })])` pattern that satisfies Safari/Firefox's "user activation must be the same task as the write" rule. Adds a one-shot `window.focus` retry on `NotAllowedError: document is not focused`, a `clipboardUnavailableReason()` pre-check, and a graceful fallback that downloads the image and surfaces a `copyImageDownloaded` / `copyImageFailed` chart toast when the clipboard write cannot succeed. Fixes "Impossible to copy chart image" in the embedded widget.
- SL/TP validation for an open position now clamps against the live bid/ask instead of the position's entry price (`PositionBar`, `StopLoss`, `TakeProfit`, `TradingTool`): longs require `SL < bid` and `TP > ask`; shorts require `SL > ask` and `TP < bid`. Shift-key bypass remains available only for pending orders — for positions, validation always runs. Out-of-range values now snap via `formatValue(...)` to honor tick precision.
- Crosshair behavior on touch devices (`Chart.bindTouchPan`, `Pane`): when `crossHairType` is `CROSS` or `CROSS_BARS`, touch-pan is now disabled on `Chart` and pane drag short-circuits on mobile, so the crosshair stays put under the finger instead of scrolling the chart. Desktop crosshair drag is unaffected; the non-crosshair drag path no longer requires `PointerKind.MOUSE`, restoring touch-scroll parity when the crosshair is off.
- Scroll-to-latest-bar, zoom hotkeys, and arrow-key panning now refresh with `primaryPane.isPreservingAutoScaling` instead of forcing auto-scale on every refresh (`Chart`, `HotkeysHandler`, `Pane`). The user's current vertical zoom is preserved across these actions when auto-scale has been opted out of.
- Currency conversion in `TradingTool` simplified to `profitUSD = profitInQuote * rate`. Removed the prior USD-base branch that inverted the rate based on `conversionRate.symbol` (caused incorrect P/L when the conversion symbol parser misclassified the pair).
- Instrument watermark now reads the exchange from `instrument.mappings[provider].exchange` and only appends the " - exchange" suffix when that mapping exists; missing `provider` / `mappings` no longer throws (`InstrumentWatermark`).
- Mobile shape selection: tapping a selectable drawing now opens its settings pane — the previous `!UserAgent.isMobile` gate on `Shape.showSettingsPane()` blocked this on phones/tablets. Now gated on `selected && _shapeState !== MOVING` instead.
- Mobile shape interaction: pane click now hides all shape tooltips first (so a stale tooltip can't intercept the next tap); long-press context menu uses `clickHitTest(point)` so the press only fires on the shape's hit region; touch-pan is suppressed only when the touch starts outside the panes frame or hits a shape. Toolbar drop-down buttons with children on mobile always toggle the dropdown on tap, regardless of which sub-target was hit.
- Toolbar "remove all" interactions on mobile: lock-shapes button now calls `e.preventDefault()` so the click doesn't bubble to the dropdown and dismiss it before the action runs.
- `Dialog.close()` preserves the prior `hotkeysEnabled` state when `_keyboardEnabledState` is null (`?? this.config.chart.hotkeysEnabled`), so closing a freshly-opened "reset to defaults" dialog no longer leaves hotkeys disabled.
- `ChartSnapshotHandler` now reads `this.chart.rootDiv` directly (previously `this.chart.rootDiv.get(0)`, a leftover jQuery-style access) and removed the unused `MimeType.PNG` enum export.
- Event-handler typing: `event.evt` is explicitly narrowed to `globalThis.MouseEvent` for the `shiftKey` check in `StopLoss` / `TakeProfit` to avoid a Konva ambient-type collision.

### Fixed

- Chart logo/asset now re-renders correctly when a chart is restored from saved state (`InstrumentWatermark`).
- `Chart.restoreVisibleRange` now handles edge cases where the chart has few visible records.
- Chart navigation: the timeframe picker and toolbar drop-down toggle no longer misbehave (`TimeFramePicker`, `ToolbarDropDownButton`).
- Incorrect take-profit / stop-loss label behavior on the chart (`PositionTPSL`, `STTP`).
- Chart-type selector failing to open on Chrome (`Toolbar`, `ToolbarDropDownButton`).
- Incorrect chart behavior while the chart is inactive or backgrounded (`Chart`).
- Mobile chart lag during history scrolling (`Chart`, `Pane`, `HorizontalAxis`, `RefreshOptimizer`).
- Duplicated indicator title "frames" on the chart (`Chart`).
- Assorted mobile chart-behavior fixes across dialogs, context menu, instrument search, and toolbar (`Chart`, `Dialog`, `ContextMenu`, `InstrumentSearch`, `Toolbar`).

## [3.1.10] - 2026-05-18

### Fixed

- Minor bug fixes and improvements.

## [3.1.9] - 2026-05-15

### Fixed

- Bar replay now preserves trailing future-projection placeholder bars instead of cutting them when replay engages, so forward-projecting indicators (e.g. composite cycle forecasts) keep their future slots and continue plotting ahead of the replay cursor (`ReplayModeManager`).

## [3.1.8] - 2026-05-15

### Fixed

- Minor bug fixes and improvements.

## [3.1.7] - 2026-05-14

### Added

- Right-click context-menu item **"Move to price pane"** for indicators (`moveToPrice`). One-click promotion of a custom-pane indicator onto the primary pane as an overlay — creates a dedicated `VerticalScale` with `leftAxisVisible = true` so the indicator's axis labels are drawn, migrates plots, rebuilds the title bar, and removes the source pane when it becomes empty. Reverse direction reuses the existing **"Separate pane bottom"** (`unmergeDown`), which already detaches a primary-pane overlay back into its own pane and disposes the custom scale. Closes the long-standing gap that forced consumers to ship their own "own pane ↔ price overlay" UI toggle (`Indicator`, `IndicatorContextMenu`, `IndicatorContextMenu.html`, en/uk localizations).
- `docs/api/data-adapters.md`: new "Search modal: install hooks before chart construction" section documenting the `InstrumentSearch` constructor-timing race — installing `Instrument.filter`/`filterById` after `new FintaChart.Chart(...)` may produce a no-op modal.

### Changed

- `docs/api/instrument.md`: `Instrument.filter` first parameter renamed `symbol` → `query`; description now states the toolbar modal matches against both `instrument.symbol` and `instrument.company`.
- `examples/html/15-instrument-search/`: restructured so `Instrument.filter` and `Instrument.filterById` are installed before chart construction (matching the documented safe pattern). `chart.exchanges` stays after the constructor (per-instance).

### Fixed

- Toolbar search modal now matches the query against both `instrument.symbol` and `instrument.company`. Previously only `symbol` was checked, so backends returning instruments by company name (e.g. typing "Apple" → `AAPL`, `0R2V`, `603020`) silently rendered zero results (`InstrumentSearch`).
- Text overlap in the instrument search modal; the search window has been widened to prevent clipping.
- `TypeError: Cannot read properties of null (reading 'appendChild')` when adding an indicator to a freshly-created pane via `Chart.addIndicatorInNewPane(...)` or `Pane.addIndicator(...)`. `Indicator.placeOnPane` now drives `chart.InitializeVisualDimensions()` and `pane.refreshScaleAsync()` on the new pane, mirroring the standard `Indicator.addPane()` bring-up, so the pane's title container is materialized before `initPaneTitle()` runs.

## [3.1.6] - 2026-05-13

### Fixed

- Minor bug fixes and improvements.

## [3.1.5] - 2026-05-12

### Added

- `Indicator.bindToVerticalScale(verticalScale)` — public helper for overlay indicators to render on the price pane against their own y-axis (cycle composites, oscillators, ML signals).
- New example `examples/html/17-overlay-indicator-with-own-axis/` showing the integration recipe on a normalized cycle composite overlaid on price.

### Changed

- `Indicator.dispose()` now removes a custom `verticalScale` and triggers a chart relayout when `_isCustomScale` is set, not just for built-in Volume.
- `Indicator.unmerge()` now strips a custom `verticalScale` when moving an overlay indicator into its own pane via the context menu, and reassigns plots to the default scale.
- Resolved `TypeError: Cannot read properties of null (reading 'appendChild')` when opening settings dialog for custom indicators by ensuring dialog panes are initialized before appending controls.
- Improved `ColorPicker` initialization to wait for DOM attachment using `MutationObserver`, preventing crashes in delayed rendering scenarios.
- Scoped bundled CSS selectors for `[type="checkbox"]` to prevent aggressive styling of elements outside the chart container.
- Fullscreen mode support via the toolbar.
- `Indicator.isOverlay` property is now immutable after construction to ensure pane/scale stability.

### Fixed

- `VerticalAxis.layoutContentFrames()` left-side branch is now symmetric with the right side, so two or more left axes render side-by-side instead of stacking at canvas-x=0.

## [3.1.4] - 2026-05-08

### Added

- New example `examples/html/15-instrument-search/` demonstrating the toolbar search-modal integration — `FintaChart.Instrument.filter` (1-based pagination contract), `Instrument.filterById`, and `chart.exchanges()` for the filter tabs.
- Bar Replay mode now shows a "Click a bar to set the replay start point" hint when entering replay. New `ReplayModeText` UI component with localized strings (en, uk).

### Changed

- Internal axis-adapter cleanup: canvas size retrieval and per-axis height handling unified across `FloatingVerticalAxisAdapter`, `PercentageVerticalAxisAdapter`, `StaticVerticalAxisAdapter`, `HorizontalScale`, `VerticalAxis`, and `CanvasLayer`.

### Fixed

- Built-in context-menu pane-move items now work for custom indicators (`ContextMenu`, `Indicator`).
- Chart visible range is now reset on symbol switch.

## [3.1.3] - 2026-05-06

### Fixed

- Minor bug fixes and improvements.

## [3.1.2] - 2026-05-04

### Added

- `FintaChart.Themes` — public namespace exposing the 10 built-in themes (`defaultTheme`, `darkTheme`, `fintatechDarkTheme`, `beetTheme`, `grayTheme`, `oliveTheme`, `orangeTheme`, `purpleTheme`, `skyTheme`, `tealTheme`).
- `FintaChart.ThemeUtils.deepMerge(target, source)` for deriving custom themes from a base theme.
- `ChartTypeNames.LINE` (`'line'`) and `ChartTypeNames.AREA` (`'area'`) — the two chart types that were registered with `ChartTypeFactory` but missing from the public `ChartTypeNames` constant.
- New example `examples/html/14-instrument-switching/` demonstrating the programmatic instrument-change pattern with `INSTRUMENT_CHANGED` event handling.
- New custom-indicators guide at `docs/api/custom-indicators.md` covering lifecycle hooks, plot setup, parameters, the two registration patterns (direct add vs `IndicatorFactory.add` for state save/restore), and reserved-field pitfalls.
- New "Identity & equality" section in `docs/api/instrument.md` documenting the `id`-based equality contract and the silent no-op trap when instruments lack `id`.
- New "Switching instruments at runtime" section in `docs/api/data-adapters.md` documenting the unique-`id` + explicit `sendBarsRequest()` contract.
- `id` field populated on the bundled `FileDatafeed` instrument configs (`shared/file-data-adapter.js`, `src/scripts/jsdataadapters/fileDataAdapter.js`).

### Changed

- `chart.appendBars(bars)` now auto-establishes the visible range and calls `refreshAsync(true)` when called on a chart with no visible range set.
- Renamed example `examples/html/14-custom-datafeed/` to `examples/html/15-custom-datafeed/` to make room for the new instrument-switching example.

### Fixed

- Toolbar / instrument watermark duplication on chart re-create, and scrollbar theme sync when the active theme changes.
- README quick-start now lists `detectizr.min.js` and `dom-to-image-more.min.js` in the framework script block — both have always been runtime-required and were previously missing from the documented script list, causing `FintaChart.Chart is not a constructor` for anyone copy-pasting the README quick-start.
- `docs/quick-start/chart-concepts.md` quickstart switched from `chart.chartType = 'candle'` (assignment to the chart-type-instance accessor; throws on string) to `chart.applyChartType('candle')` (the public method that takes a string).
- Documentation counts unified at **19 chart types** and **114 indicators** across README, introduction, chart-concepts, chart-types, indicators, and custom-indicators (was variously 16+/17 and 95/100+ depending on the doc).
- `docs/api/events-enums.md` `ChartTypeNames` table rebuilt against the source constant — previously listed fabricated entries (`BAR`, `MOUNTAIN`, `STEP_LINE`, `DOT`, `DASH`, `VOLUME_CANDLE`, etc.) that don't exist; now lists all 19 real entries.
- `docs/api/indicators.md` "Available Indicator Types" section: removed the unregistered `Encapsulation`, added the missing `EaseOfMovement` and `WWS`. Listed types now match the 114 registered with `IndicatorFactory`.

## [3.1.1] - 2026-04-22

### Changed

- Removed the jQuery dependency. All DOM, drag, and resize behavior is now implemented with native browser APIs (`DomUtils`, `Draggable`, `Resizable`).
- Improved scrollbar styling and zoom animation smoothness in the chart container.
- Refreshed documentation and HTML/React examples.

### Removed

- `jquery`, `jquery-ui`, `jquery.ui.touch-punch`, `jquery-i18next`, and `bootstrap-select` runtime dependencies.

## [3.1.0] - 2026-04-18

### Added

- Initial public release of `@fintatech/fintachart`

[3.1.17]: https://github.com/fintatech/fintachart/releases/tag/v3.1.17
[3.1.16]: https://github.com/fintatech/fintachart/releases/tag/v3.1.16
[3.1.15]: https://github.com/fintatech/fintachart/releases/tag/v3.1.15
[3.1.14]: https://github.com/fintatech/fintachart/releases/tag/v3.1.14
[3.1.13]: https://github.com/fintatech/fintachart/releases/tag/v3.1.13
[3.1.12]: https://github.com/fintatech/fintachart/releases/tag/v3.1.12
[3.1.11]: https://github.com/fintatech/fintachart/releases/tag/v3.1.11
[3.1.10]: https://github.com/fintatech/fintachart/releases/tag/v3.1.10
[3.1.9]: https://github.com/fintatech/fintachart/releases/tag/v3.1.9
[3.1.8]: https://github.com/fintatech/fintachart/releases/tag/v3.1.8
[3.1.7]: https://github.com/fintatech/fintachart/releases/tag/v3.1.7
[3.1.6]: https://github.com/fintatech/fintachart/releases/tag/v3.1.6
[3.1.5]: https://github.com/fintatech/fintachart/releases/tag/v3.1.5
[3.1.4]: https://github.com/fintatech/fintachart/releases/tag/v3.1.4
[3.1.3]: https://github.com/fintatech/fintachart/releases/tag/v3.1.3
[3.1.2]: https://github.com/fintatech/fintachart/releases/tag/v3.1.2
[3.1.1]: https://github.com/fintatech/fintachart/releases/tag/v3.1.1
[3.1.0]: https://github.com/fintatech/fintachart/releases/tag/v3.1.0
