# Chart Types API Reference

## ChartTypeBase (abstract)

All chart types extend `ChartTypeBase`. This abstract class provides the shared interface for applying, configuring, and serializing chart visualizations.

See also: [Panes API](panes.md) | [Scales API](scales.md)

### Static Members

| Member | Type | Description |
|---|---|---|
| `type` | `string` | Unique identifier for the chart type. |
| `defaults` | `IChartTypeDefaults` | Default configuration values for the chart type. |

### Accessors

| Accessor | Type | Access | Description |
|---|---|---|---|
| `type` | `string` | readonly | Returns the chart type identifier. |
| `pane` | `Pane` | readonly | The [Pane](panes.md#pane) this chart type is applied to. |
| `isTimeBased` | `boolean` | readonly | Whether this chart type uses a time-based horizontal axis. |
| `stretchPricingLines` | `boolean` | get / set | When `true`, pricing lines stretch across the full pane width. |
| `showPricingLines` | `boolean` | get / set | Toggles visibility of pricing lines. |

### Methods

| Method | Returns | Description |
|---|---|---|
| `apply(autoScale?)` | `void` | Applies the chart type to the pane. When `autoScale` is `true`, the vertical scale adjusts automatically. |
| `refresh()` | `void` | Redraws the chart type visualization. |
| `primaryDataRowMarker()` | `DataRowMarker` | Returns the marker used for the primary data row. |
| `dispose()` | `void` | Cleans up resources held by the chart type instance. |
| `saveState()` | `object` | Serializes the chart type state. |
| `restoreState()` | `void` | Restores a previously saved chart type state. |
| `resetToDefaults()` | `void` | Resets all settings to `IChartTypeDefaults`. |

---

## ChartTypeNames Constants

Use these constants with `chart.applyChartType()` to switch between chart types.

| Constant | Value | Category |
|---|---|---|
| `ChartTypeNames.OHLC` | `'ohlc'` | Bar |
| `ChartTypeNames.COLORED_OHLC` | `'coloredOhlc'` | Bar |
| `ChartTypeNames.HLC` | `'hlc'` | Bar |
| `ChartTypeNames.COLORED_HLC` | `'coloredHlc'` | Bar |
| `ChartTypeNames.HL` | `'hl'` | Bar |
| `ChartTypeNames.COLORED_HL` | `'coloredHl'` | Bar |
| `ChartTypeNames.CANDLE` | `'candle'` | Candle |
| `ChartTypeNames.HOLLOW_CANDLE` | `'hollowCandle'` | Candle |
| `ChartTypeNames.HEIKIN_ASHI` | `'heikinAshi'` | Candle |
| `ChartTypeNames.RENKO` | `'renko'` | Special |
| `ChartTypeNames.RANGE_BAR` | `'rangeBar'` | Special |
| `ChartTypeNames.LINE_BREAK` | `'lineBreak'` | Special |
| `ChartTypeNames.POINT_AND_FIGURE` | `'pointAndFigure'` | Special |
| `ChartTypeNames.KAGI` | `'kagi'` | Special |
| `ChartTypeNames.CANDLE_VOLUME` | `'candleVolume'` | Volume |
| `ChartTypeNames.EQUI_VOLUME` | `'equiVolume'` | Volume |
| `ChartTypeNames.EQUI_VOLUME_SHADOW` | `'equiVolumeShadow'` | Volume |
| `ChartTypeNames.LINE` | `'line'` | Line |
| `ChartTypeNames.AREA` | `'area'` | Line |

The Volume Footprint chart type has no `ChartTypeNames` constant; apply it by its type name `'volumeFootprint'` (`VolumeFootprintChartType.type`).

### Usage

```js
// Apply a candle chart type
chart.applyChartType(FintaChart.ChartTypeNames.CANDLE);

// Apply Heikin Ashi with auto-scaling
chart.applyChartType(FintaChart.ChartTypeNames.HEIKIN_ASHI, true);
```

---

## Special Chart Types

### KagiChartType

Kagi charts track price direction changes based on a configurable reversal amount.

| Accessor | Type | Access | Description |
|---|---|---|---|
| `reversal` | `object` | get / set | Reversal configuration containing `type` and `value`. |

#### KagiReversalType Enum

| Value | Description |
|---|---|
| `ATR` | Reversal amount is derived from the Average True Range indicator. |
| `FIXED` | A fixed absolute price value is used as the reversal threshold. |
| `POINTS` | Reversal is measured in price points. |
| `TRADITIONAL` | Uses the traditional Kagi reversal calculation. |
| `PERCENTAGE` | Reversal is expressed as a percentage of the current price. |

```js
chart.applyChartType(FintaChart.ChartTypeNames.KAGI);

const kagiType = chart.primaryPane.chartType;
kagiType.reversal = { type: FintaChart.KagiReversalType.PERCENTAGE, value: 4 };
```

---

### RenkoChartType

Renko charts use fixed-size bricks to represent price movement, filtering out minor fluctuations.

| Accessor | Type | Access | Description |
|---|---|---|---|
| `boxSize` | `object` | get / set | Box size configuration containing `type` and `value`. |

#### RenkoBoxSizeType Enum

| Value | Description |
|---|---|
| `FIXED` | A fixed absolute price value defines each brick's size. |
| `ATR` | Brick size is derived from the Average True Range indicator. |
| `POINTS` | Brick size is measured in price points. |
| `TRADITIONAL` | Uses the traditional Renko brick calculation. |
| `PERCENTAGE` | Brick size is expressed as a percentage of the current price. |

```js
chart.applyChartType(FintaChart.ChartTypeNames.RENKO);

const renkoType = chart.primaryPane.chartType;
renkoType.boxSize = { type: FintaChart.RenkoBoxSizeType.ATR, value: 14 };
```

---

### VolumeFootprintChartType

Volume Footprint splits every candle into price rows and shows the volume traded at each level. The data is an estimate built from lower time frame bars, so the chart datafeed must implement [`IFootprintDatafeed`](data-adapters.md#volume-footprint-data).

```js
chart.applyChartType('volumeFootprint');

const footprint = chart.primaryPane.chartType;
footprint.view = FintaChart.FootprintView.DELTA;
footprint.showPoc = true;
footprint.showValueArea = true;
footprint.refresh();
```

The options can also be passed in `IVolumeFootprintChartTypeConfig.options` (`IVolumeFootprintChartTypeOptions`) and are saved with the chart state. Users change them in the chart type settings dialog and in the quick panel shown in the pane title. Hovering a cell shows its buy, sell, total and delta volumes in a tooltip.

#### Accessors

| Accessor | Type | Access | Description |
|---|---|---|---|
| `view` | `FootprintView` | get / set | What a cell shows. Default `BUY_SELL`. |
| `layout` | `FootprintLayout` | get / set | How rows are drawn. Default `CLUSTER`. |
| `rowSize` | `FootprintRowSize` | get / set | Automatic (from the ATR) or manual row height. Default `AUTO`. |
| `atrPeriod` | `number` | get / set | ATR period for automatic row size. Default `14`. Throws a `TypeError` unless it is a positive integer. |
| `ticksPerRow` | `number` | get / set | Ticks per row for manual row size. Default `1`. Throws a `TypeError` unless it is a positive integer. The value used is capped by `maxTicksPerRow()`. |
| `showPoc` | `boolean` | get / set | Outlines the Point of Control, the row with the largest total volume. Default `false`. |
| `showValueArea` | `boolean` | get / set | Marks the Value Area, the rows around the POC that hold `valueAreaPercentage` of the candle volume. Default `false`. |
| `valueAreaPercentage` | `number` | get / set | Share of candle volume in the Value Area, in percent. Default `70`. Throws a `TypeError` unless it is greater than `0` and no greater than `100`. |
| `showImbalances` | `boolean` | get / set | Highlights diagonal imbalances: buy volume of a row against sell volume of the row below, sell volume of a row against buy volume of the row above. Default `false`. |
| `imbalanceThreshold` | `number` | get / set | How many times larger, in percent, one side must be to count as an imbalance. Default `300`. Throws a `TypeError` unless it is greater than `100`. |
| `showGradient` | `boolean` | get / set | Colours cells by volume intensity within the candle. Default `true`. |
| `showSummary` | `boolean` | get / set | Shows the summary under each candle. Default `true`. |
| `summary` | `IFootprintSummarySettings` | get / set | Which summary lines are shown: `buySell`, `total`, `delta`. All `true` by default. |
| `style` | `IFootprintStyle` | get / set | Colours and borders. Empty values fall back to the chart theme. |

#### Methods

#### maxTicksPerRow

```typescript
maxTicksPerRow(): number
```

The largest manual row size that still fits an average candle, based on the current ATR.

**Returns:** `number` — the maximum ticks per row, or the field limit (`100000`) while the ATR is not available yet.

---

#### FootprintView Enum

| Value | Description |
|---|---|
| `BUY_SELL` (`'buySell'`) | Sell volume on the left and buy volume on the right of each row. |
| `DELTA` (`'delta'`) | Buy volume minus sell volume. |
| `TOTAL` (`'total'`) | Buy plus sell volume. |

#### FootprintLayout Enum

| Value | Description |
|---|---|
| `CLUSTER` (`'cluster'`) | Every cell fills its column; an imbalance outlines the whole cell. |
| `PROFILE` (`'profile'`) | Cells become bars whose length follows the row volume relative to the largest row of the candle; an imbalance is marked by a solid tip at the outer end. |

#### FootprintRowSize Enum

| Value | Description |
|---|---|
| `AUTO` (`'auto'`) | Row height derived from the ATR over `atrPeriod` candles. Falls back to `ticksPerRow`, with a warning, until there are enough completed candles. |
| `MANUAL` (`'manual'`) | Row height of `ticksPerRow` ticks. |

#### IFootprintStyle

| Property | Type | Description |
|---|---|---|
| `buyColor` | `string` | Buy cells. Defaults to the up candle colour. |
| `sellColor` | `string` | Sell cells. Defaults to the down candle colour. |
| `totalColor` | `string` | Cells of the total view. |
| `textColor` | `string` | Cell text. |
| `pocBorder` | `IStrokeTheme` | POC outline. |
| `imbalanceBorder` | `boolean` | Draws a border around imbalance cells. |
| `imbalanceBorderWidth` | `number` | Width of the imbalance border, px. |
| `valueAreaColor` | `string` | Value Area marker. |
| `buyGradient` | `string[]` | Buy colours from low to high intensity, used when `showGradient` is on. |
| `sellGradient` | `string[]` | Sell colours from low to high intensity. |

#### Theme

Defaults come from `theme.plot.bar.volumeFootprint` (see [Theme](theme.md)):

| Key | Type | Description |
|---|---|---|
| `cellText` | `ITextTheme` | Cell text. |
| `summaryText` | `ITextTheme` | Candle summary text. |
| `totalCell` | `IFillTheme` | Cells of the total view. |
| `pocBorder` | `IStrokeTheme` | POC outline. |
| `valueAreaBar` | `IFillTheme` | Value Area marker. |

#### Warnings

The chart shows a notification, once per case, when:

- the time frame is shorter than 2 minutes, so no lower time frame can be used;
- the instrument has no volume;
- the instrument has no `tickSize`, so rows cannot be built;
- there are not enough completed candles for the automatic row size.
