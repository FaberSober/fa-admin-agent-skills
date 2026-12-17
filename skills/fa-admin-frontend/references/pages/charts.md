# ECharts 时间序列图表

新增或调整时间趋势图时，同时遵循 `fa-compact-admin-ui` 的 `references/charts.md`。优先复用宿主的 `EchartsBase`、`EchartsLine` 及已有时间图配置。同一模块共享缩放、坐标轴、网格、图例和提示框配置，各图保留业务序列与单位。

## 图内缩放

用以下配置替换原有的范围滑块。检查封装默认值和最终合并结果，删除显式 `slider` 及省略 `type` 的滑块项，避免底部仍出现缩略图。

```ts
const timeZoom = [{
  type: 'inside',
  xAxisIndex: 0,
  zoomOnMouseWheel: true,
  moveOnMouseWheel: false,
  moveOnMouseMove: true,
  filterMode: 'none',
}] satisfies EChartsOption['dataZoom'];
```

- 将 `dataZoom` 设为 `timeZoom`。滚轮缩放横轴，拖动平移。`filterMode: 'none'` 保留窗口外数据，适合需要稳定纵轴的对比图。按时间精度决定最小窗口，例如毫秒时间轴的分钟级趋势可用 `minValueSpan: 60_000`。
- 使用 `xAxis.type: 'time'`、`axisLine.onZero: false` 和 `axisLabel.hideOverlap: true`。按时间层级格式化刻度，保留业务时区。秒级缩放显示时分秒。
- 可从 `grid: { left: 10, right: 18, top: 48, bottom: 10, containLabel: true }` 起步。无图例时顶部可收至 30 px。纵轴用低对比度虚线网格，顶部图例用 `type: 'scroll'`，提示框用 `trigger: 'axis'` 和 `confine: true`。
- 单线渐变填充使用 `areaStyle.origin: 'start'`，负值曲线也渐淡至绘图区底部。多线对比保留系列配色、线型和散点层级。保留 `connectNulls: false`、多轴映射、原值 `encode` 与业务格式化逻辑。
- Canvas 文字优先沿用 ECharts 明暗主题。自定义颜色时传入已解析的颜色值，避免直接传入 CSS 变量导致图例文字不可见。

在实际页面核对滚轮缩放及拖动后的时间范围、图例文字、悬停原值和异常点位置。覆盖普通视图及已有的全屏、多图模式。
