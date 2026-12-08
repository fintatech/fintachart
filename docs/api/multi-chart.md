# Multi-Chart API Reference

## ChartContainer

`ChartContainer` (alias `ChartsContainer`) is a multi-chart workspace. It arranges up to eight `Chart` instances in one of the predefined layouts, shares a single toolbar between them, tracks the active chart, resizes charts with draggable dividers, maximizes one chart over the whole workspace, synchronizes selected chart properties and saves / restores the complete workspace.

See also: [Chart API](chart.md) | [Toolbar items](events-enums.md) | [Integration guide](../quick-start/integration.md)

### Constructor

```typescript
new ChartContainer(parent: HTMLElement, config?: IChartContainerConfig)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `parent` | `HTMLElement` | The element that holds the chart cells. It becomes a CSS grid. The shared toolbar is placed into its parent element, which gets the `tcdRootContainer` and `tcdMultiChartHost` classes. |
| `config` | `IChartContainerConfig` *(optional)* | Workspace configuration. When `chartConfig` or `state` is given, the charts of the initial layout are created right away; otherwise call `addChart()` / `createMultipleCharts()`. |

```html
<div id="workspace" style="width: 100%; height: 600px;">
  <div id="charts"></div>
</div>
```

```javascript
const workspace = new FintaChart.ChartContainer(document.querySelector('#charts'), {
  layout: FintaChart.MultiChartLayoutType.FOUR,
  sync: { crosshair: true, timeFrame: true },
  chartConfig: {
    datafeed,
    theme: fintatechDarkTheme,
    instrument: { symbol: 'EUR/USD', exchange: 'FOREX' },
    timeFrame: { interval: 5, periodicity: 'm' },
  },
});
```

### Config

`IChartContainerConfig`

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `chartConfig` | `IChartConfig` | — | Base configuration applied to every chart (datafeed, theme, instrument, hidden toolbar items...). `container`, `showToolbar` and `enableToolPanes` are set by the container. |
| `layout` | `MultiChartLayoutType \| string` | `'single'` | Initial layout. |
| `sync` | `Partial<IMultiChartSyncOptions>` | all `false` | Initial synchronization options. |
| `minChartWidth` | `number` | `160` | Minimum width of a chart cell in pixels when dividers are dragged. |
| `minChartHeight` | `number` | `120` | Minimum height of a chart cell in pixels when dividers are dragged. |
| `showToolbar` | `boolean` | `true` | Whether the shared toolbar is created. |
| `toolbarHiddenItems` | `ToolbarHiddenItems` | — | Toolbar items hidden on the shared toolbar. |
| `autoSendBarsRequest` | `boolean` | `true` | Whether the container asks the datafeed for bars after it changes a chart's instrument or time frame (synchronization, restore, new charts). Set to `false` when the host application sends the requests itself on `ChartEvent.INSTRUMENT_CHANGED` / `TIME_FRAME_CHANGED`. |
| `state` | `IChartContainerState \| string` | — | Saved workspace restored right after construction. |

### Accessors

| Accessor | Type | Access | Description |
|----------|------|--------|-------------|
| `charts` | `Chart[]` | get | Charts placed in the current layout, in cell order. |
| `allCharts` | `Chart[]` | get | Every chart of the workspace, including the ones hidden by the current layout. |
| `activeChart` | `Chart \| null` | get | The chart the shared toolbar acts on. |
| `layout` | `IMultiChartLayout` | get | The current layout descriptor. |
| `layoutType` | `MultiChartLayoutType` | get | The current layout type. |
| `sync` | `MultiChartSync` | get | The synchronization manager. |
| `maximizedChart` | `Chart \| null` | get | The maximized chart, `null` while the layout is shown. |
| `isMaximized` | `boolean` | get | Whether a chart is maximized. |
| `columnFractions` | `number[]` | get | Relative widths of the layout columns, summing to 1. |
| `rowFractions` | `number[]` | get | Relative heights of the layout rows, summing to 1. |
| `autoSendBarsRequest` | `boolean` | get / set | See the config option. |
| `isRestoring` | `boolean` | get | Whether `restoreState()` is running. |
| `toolbar` | `Toolbar` | get | The shared toolbar. |
| `undoRedo` | `UndoRedoController` | get | Undo / redo controller shared by the charts. |
| `shapeSettingsDragPane` | `ShapeSettingsDragPane` | get | Shape settings pane shared by the charts. |
| `parent` | `HTMLElement` | get | The element holding the chart cells. |
| `host` | `HTMLElement` | get | The element holding the toolbar and the chart cells. |
| `scrollbar` | `Scrollbar` | get | Shared scrollbar, when one is attached. |
| `containerDislocation` | `IContainerDislocation` | get / set | Width and height offsets used when a chart is shown in full-window mode. |
| `isDisposed` | `boolean` | get | Whether `dispose()` has been called. |

### Methods

#### setLayout

```typescript
setLayout(type: MultiChartLayoutType | string): void
```

Applies a layout without reloading anything. New cells are filled with charts configured like the active chart (instrument, time frame, chart type, theme, crosshair); charts that no longer have a cell are hidden and keep their configuration for the session. The active chart stays active when it is still visible, otherwise the first visible chart becomes active. Enabled synchronization options are applied to the new charts.

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | `MultiChartLayoutType \| string` | One of the predefined layouts. |

---

#### setActiveChart

```typescript
setActiveChart(chart: Chart): void
```

Makes a chart the active one: it gets the accent outline, the shared toolbar and the shape settings pane are bound to it and hotkeys are routed to it. Clicking or touching a chart does the same.

Trading levels follow the active chart: only it expands stop-loss / take-profit orders (`Chart.isActiveInContainer`). The unrealized P/L of positions is shown on every chart. The previous active chart loses its selected order, position or alert, and its expanded stop-loss / take-profit orders collapse.

---

#### isChartVisible

```typescript
isChartVisible(chart: Chart): boolean
```

Whether the chart has a cell in the current layout and is not hidden behind a maximized chart.

**Returns:** `boolean`

---

#### maximize

```typescript
maximize(chart?: Chart): void
```

Shows one chart over the whole workspace and hides the others until `restore()` is called. The layout, the other charts and the synchronization options are kept.

| Parameter | Type | Description |
|-----------|------|-------------|
| `chart` | `Chart` *(optional)* | The chart to maximize, the active chart by default. |

---

#### restore

```typescript
restore(): void
```

Returns to the layout after `maximize()`.

---

#### toggleMaximize

```typescript
toggleMaximize(chart?: Chart): void
```

Maximizes the chart, or restores the layout when a chart is already maximized.

---

#### setSizes

```typescript
setSizes(columnFractions?: number[], rowFractions?: number[]): void
```

Sets the relative sizes of the layout columns and rows. Values are normalized to sum to 1 and ignored when their count does not match the layout.

---

#### resetSizes

```typescript
resetSizes(): void
```

Gives every column and row the same size. Double-clicking a divider resets its axis.

---

#### addChart

```typescript
addChart(config?: IChartConfig): Chart
```

Adds a chart to the workspace. When the current layout has no free cell, the next bigger layout is used.

| Parameter | Type | Description |
|-----------|------|-------------|
| `config` | `IChartConfig` *(optional)* | Chart configuration merged over the container's `chartConfig`. |

**Returns:** `Chart` — the created chart.

---

#### createMultipleCharts

```typescript
createMultipleCharts(configs: IChartConfig[]): void
```

Calls `addChart()` for every configuration.

---

#### saveState

```typescript
saveState(): IChartContainerState
```

**Returns:** `IChartContainerState` — the layout, divider positions, active and maximized chart, synchronization options and, for every visible chart, its instrument, time frame and `Chart.saveState()`.

---

#### restoreState

```typescript
restoreState(state: IChartContainerState | string): void
```

Restores a saved workspace: applies the layout and sizes, creates the missing charts, restores every chart, the active and maximized chart and the synchronization options. Bars are requested for charts whose instrument or time frame changed when `autoSendBarsRequest` is `true`.

---

#### dispose

```typescript
dispose(): void
```

Disposes the charts, the shared toolbar and the synchronization manager.

---

### Events

`ChartContainer` extends `EventEmitter`. Handlers receive an `IValueChangedEvent`.

| Event | `value` | `oldValue` | Description |
|-------|---------|------------|-------------|
| `ChartContainerEvent.LAYOUT_CHANGED` | `MultiChartLayoutType` | previous type | The layout changed. |
| `ChartContainerEvent.ACTIVE_CHART_CHANGED` | `Chart` | previous chart | Another chart became active. |
| `ChartContainerEvent.CHART_ADDED` | `Chart` | — | A chart was created. |
| `ChartContainerEvent.CHART_SHOWN` | `Chart` | — | A hidden chart got a cell again. |
| `ChartContainerEvent.CHART_HIDDEN` | `Chart` | — | A chart lost its cell. |
| `ChartContainerEvent.MAXIMIZED_CHANGED` | `Chart \| null` | previous maximized chart | A chart was maximized or the layout was restored. |
| `ChartContainerEvent.SIZES_CHANGED` | `{columnFractions, rowFractions}` | — | Divider positions changed. |
| `ChartContainerEvent.SYNC_CHANGED` | `IMultiChartSyncOptions` | — | Synchronization options changed. |
| `ChartContainerEvent.STATE_CHANGED` | — | — | Debounced notification that `saveState()` would return something new. |
| `ChartContainerEvent.TOOLBAR_LOADED` | `Toolbar` | — | The shared toolbar finished loading. |

### State

`IChartContainerState`

| Property | Type | Description |
|----------|------|-------------|
| `layout` | `MultiChartLayoutType` | Layout type. |
| `activeIndex` | `number` | Index of the active chart in `charts`. |
| `maximizedIndex` | `number \| null` | Index of the maximized chart in `charts`. |
| `columnFractions` | `number[]` | Relative column widths. |
| `rowFractions` | `number[]` | Relative row heights. |
| `sync` | `IMultiChartSyncOptions` | Synchronization options. |
| `charts` | `IChartContainerChartState[]` | `{instrument, timeFrame, state: IChartState}` for every visible chart, in cell order. |

### CSS classes

| Class | Element |
|-------|---------|
| `tcdMultiChartHost` | The parent of the grid element; holds the shared toolbar. `tcdMultiChartHost--fullWindow` while a chart is in full window mode: the whole workspace then fills the window below its top edge. |
| `tcdMultiChart` | The grid element. `tcdMultiChart--maximized` while a chart is maximized, `tcdMultiChart--resizing` while a divider is dragged. |
| `tcdMultiChart-cell` | A chart container. `tcdMultiChart-cell--active` on the active chart, `tcdMultiChart-cell--hidden` on charts without a cell, `tcdMultiChart-cell--maximized` on the maximized chart. |
| `tcdMultiChart-divider` | A draggable divider, `--vertical` between columns, `--horizontal` between rows. |
| `tcdScrollToLastBar` | The "Scroll to the last bar" button in every chart cell (`Chart.scrollToLastBarButton`). Hidden while the last bar is in view, when `hideScrollToLastBar` is set or when `ToolbarItem.ScrollToLastBar` is hidden. |

---

## Layouts

### MultiChartLayoutType enum

| Value | Charts | Arrangement |
|-------|--------|-------------|
| `SINGLE` (`'single'`) | 1 | One chart. |
| `TWO_VERTICAL` (`'twoVertical'`) | 2 | Two charts side by side. |
| `TWO_HORIZONTAL` (`'twoHorizontal'`) | 2 | Two charts stacked. |
| `THREE` (`'three'`) | 3 | One large chart on the left, two small charts on the right. |
| `FOUR` (`'four'`) | 4 | 2×2 grid. |
| `SIX` (`'six'`) | 6 | 3×2 grid. |
| `EIGHT` (`'eight'`) | 8 | 4×2 grid. |

### IMultiChartLayout

| Property | Type | Description |
|----------|------|-------------|
| `type` | `MultiChartLayoutType` | Layout type. |
| `titleKey` | `string` | Localization key of the layout name. |
| `columns` | `number` | Number of grid columns. |
| `rows` | `number` | Number of grid rows. |
| `cells` | `IMultiChartLayoutCell[]` | `{row, column, rowSpan, columnSpan}` per chart, zero based. |

### MultiChartLayouts

| Member | Description |
|--------|-------------|
| `MultiChartLayouts.all` | Every predefined layout. |
| `MultiChartLayouts.maxCharts` | `8`. |
| `MultiChartLayouts.get(type)` | Layout by type, `null` when unknown. |
| `MultiChartLayouts.forChartsCount(count)` | The smallest layout holding `count` charts. |
| `MultiChartLayouts.chartsCount(layout)` | Number of cells of a layout. |

---

## MultiChartSync

`MultiChartSync` propagates user changes made on one chart of a workspace to the other visible charts. It is created by the container and available as `ChartContainer.sync`. A change applied by the synchronization never triggers synchronization again.

### IMultiChartSyncOptions

| Option | Effect when enabled |
|--------|---------------------|
| `symbol` | Changing the instrument of a chart changes it on every visible chart. |
| `chartType` | Changing the chart type changes it on every visible chart. |
| `timeFrame` | Changing the time frame changes it on every visible chart. |
| `visibleRange` | Scrolling or zooming a chart shows the same date range on every visible chart. Works across different time frames and independently of `timeFrame`. |
| `appearance` | Theme, user theme, grid visibility and smoothed lines are copied to every visible chart. |
| `indicators` | Adding, removing or re-parameterizing an indicator does the same on every visible chart. Counterparts share the indicator `id` and are calculated on each chart's own data. Script (custom) indicators and child indicators are not synchronized. |
| `crosshair` | Hovering a chart shows a crosshair at the same timestamp on every visible chart whose crosshair type is not `none`, at that chart's own close price. It is hidden when the pointer leaves the source chart or the timestamp is out of the target's visible range. |
| `drawings` | Creating, moving, restyling or deleting a drawing does the same on the visible charts that show the same instrument. Counterparts share the shape `id`. |

### Accessors

| Accessor | Type | Access | Description |
|----------|------|--------|-------------|
| `options` | `IMultiChartSyncOptions` | get | A copy of the current options. |
| `isApplying` | `boolean` | get | Whether a synchronized change is being applied right now. |

### Methods

#### isEnabled

```typescript
isEnabled(option: MultiChartSyncOption): boolean
```

**Returns:** `boolean`

---

#### setOption

```typescript
setOption(option: MultiChartSyncOption, enabled: boolean): void
```

Enables or disables one option. Enabling aligns the other visible charts to the active chart right away and fires `ChartContainerEvent.SYNC_CHANGED`.

---

#### setOptions

```typescript
setOptions(options: Partial<IMultiChartSyncOptions>): void
```

Calls `setOption()` for every given option.

---

#### align

```typescript
align(option: MultiChartSyncOption, source: Chart, targets?: Chart[]): void
```

Aligns the given property on the target charts (all other visible charts by default) to the source chart, regardless of whether the option is enabled.

---

#### applyDateRange

```typescript
applyDateRange(source: Chart, startDate: Date | null, endDate: Date | null, timeFrame: ITimeFrame, applySource: () => void): void
```

Applies a date range picked in the toolbar. Calls `applySource` to change the source chart and, when the visible range option is enabled, sets the same range on every other visible chart (`Chart.setVisibleDateRange()`). With the option off it only calls `applySource`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | `Chart` | The chart the range was picked on |
| `startDate` | `Date \| null` | Start of the range |
| `endDate` | `Date \| null` | End of the range |
| `timeFrame` | `ITimeFrame` | Time frame of the range |
| `applySource` | `() => void` | Applies the range to the source chart |

---

#### alignAll

```typescript
alignAll(source: Chart, targets?: Chart[]): void
```

Applies every enabled option from the source chart to the targets.

---

#### attach

```typescript
attach(chart: Chart): void
```

Starts listening to the chart's events. Called by the container for every chart it creates.

---

#### detach

```typescript
detach(chart: Chart): void
```

Stops listening to the chart's events.

---

#### restoreOptions

```typescript
restoreOptions(options?: Partial<IMultiChartSyncOptions>): void
```

Replaces the options without aligning the charts and fires `ChartContainerEvent.SYNC_CHANGED`. Used while a saved workspace is being restored.

---

#### normalize

```typescript
normalize(options?: Partial<IMultiChartSyncOptions>): IMultiChartSyncOptions
```

Static. Fills every missing option with `false`.

**Returns:** `IMultiChartSyncOptions`

---

#### sameInstrument

```typescript
sameInstrument(left: IInstrument, right: IInstrument): boolean
```

Static. Whether two instruments denote the same symbol: by `id` when both have one, by `symbol`, `exchange` and `datafeed` otherwise.

**Returns:** `boolean`

---

## Workspace toolbar

The shared toolbar shows two extra items when its chart belongs to a `ChartContainer`:

| Item | `ToolbarItem` | Description |
|------|---------------|-------------|
| Layout | `Layout` (`'layout'`) | Dropdown with a preview of every layout, the synchronization switches and a "Reset sizes" action. |
| Maximize | `Maximize` (`'maximize'`) | Maximizes the active chart; shows "restore" while a chart is maximized. |

Both can be hidden through `toolbarHiddenItems` like any other item.

## Example

```javascript
const workspace = new FintaChart.ChartContainer(document.querySelector('#charts'), {
  layout: 'three',
  chartConfig: { datafeed, theme: fintatechDarkTheme, instrument: eurUsd },
});

workspace.on(FintaChart.ChartContainerEvent.ACTIVE_CHART_CHANGED, event => {
  console.log('active symbol', event.value.instrument.symbol);
});

workspace.on(FintaChart.ChartContainerEvent.STATE_CHANGED, () => {
  localStorage.setItem('workspace', JSON.stringify(workspace.saveState()));
});

workspace.sync.setOptions({ symbol: true, crosshair: true });
workspace.charts[1].timeFrame = { interval: 1, periodicity: 'h' };
workspace.charts[1].sendBarsRequest();
```
