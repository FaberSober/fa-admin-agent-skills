---
name: fa-compact-admin-ui
description: 为高信息密度的后台、运营控制台和桌面管理工具设计、实现或审查紧凑界面。适用于 Web 和原生桌面端的明暗主题、设计 Token、数据表格、时间序列图表、表单、导航和浮层，兼容宿主项目现有组件体系。
---

# FA 紧凑界面设计规范

采用冷灰中性色、蓝色主操作、清晰的层级和紧凑密度。保持同一界面中控件尺寸一致，留出足够空间显示文字、交互状态和键盘焦点。使用明暗主题共用的语义 Token，区分实心主按钮底色、按钮前景、链接文字、选中背景和焦点。

## 使用方式

1. 确认目标平台、页面范围和宿主项目已有的组件、主题与布局。将设计语义映射到已有变量或平台主题资源。发现与全局规则有冲突时，说明影响，按当前任务授权范围调整。
2. 按下表读取所需参考。优先复用能够表达所需视觉和交互状态的宿主组件。表格、导航和浮层按任务需要采用对应模式。
3. 对照相关验收项检查代表性页面及交互。可运行时验证实际状态，记录已验证的平台与主题，以及无法验证的场景。仅审查时报告发现。

## 业务列表与台账

- 开发或审查列表前，必读 [表格](references/table.md)、[布局](references/layout.md)、[组件](references/components.md)、[主题](references/design-tokens.md) 和 [暗色主题](references/dark-mode.md)。以宿主项目标准页面和共享组件为基准。
- FA Admin 管理端同时执行 `fa-admin-frontend` 的业务表格和列表布局规范。普通台账用 `CompactSystemList` 与 `BaseBizTable`，保留查询、工具栏、字段设置和分页行为。弹窗辅助明细按使用场景复用紧凑表格。
- 交付前检查查询与重置成组、工具栏和总数、表体滚动、短列表分页贴底、固定操作列、长文本及窄屏换行。遵循宿主的视觉验证授权，未实际查看的效果标记待验证。

## 按需读取

| 任务 | 参考 |
|---|---|
| 主题与色彩 | [语义 Token](references/design-tokens.md)、[暗色主题](references/dark-mode.md) |
| 密度、文字与图标 | [排版](references/typography.md)、[尺寸与间距](references/spacing.md) |
| 表单、导航、浮层、反馈 | [组件](references/components.md) |
| 时间序列图表、趋势对比与缩放 | [图表](references/charts.md) |
| 数据台账和分页 | [表格](references/table.md) |
| 页面结构和滚动区域 | [布局](references/layout.md) |
| Web 实现，包括基于浏览器渲染的桌面应用 | [Web CSS 映射](references/implementations/web-css.md) |
| 原生桌面控件与系统主题 | [桌面端映射](references/implementations/native-desktop.md) |
| 验收或核对原型差异 | [视觉检查](references/review-checklist.md)、[设计决策](references/token-decisions.md) |

[截图](assets/design-system.webp)和[原始 Stitch HTML](assets/design-system.html)用于视觉对照。具体语义与设计值以参考文档为准。
