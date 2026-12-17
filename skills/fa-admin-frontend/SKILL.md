---
name: fa-admin-frontend
description: >
  FA Admin 框架（React/Vite + Ant Design + @fa/ui）前端开发规范。在新增或修改后台页面、CRUD、feature 模块、表格/表单/选择器、ECharts 时间序列图表、弹窗、文件上传、JSON 组件、路由标签、状态事件、遥测埋点、主题样式、Vite/pnpm 工具链时使用。适用于以 fa-admin-pages 和 @fa/ui 为基座的 FA Admin 业务项目。
---

# FA Admin 前端

## 普通管理页面必须执行

项目质量优先。按页面用途判断适用模式。AI、审批、文件等模块内的台账和管理列表同样适用。专用画布或阅读器的例外仅限对应区域。无既定例外时，偏离强制规范前先说明原因和风险并取得确认。

1. 新增业务模块、CRUD 或改造列表前，必读 [模块组织](references/pages/feature-modules.md)、[CRUD 页面](references/pages/crud-pages.md)、[业务表格](references/pages/table.md)、[列表布局](references/pages/list-layout.md)。涉及弹窗时读 [弹窗规范](references/components/modal.md)。同时使用 `fa-compact-admin-ui` 核对对应布局、密度、交互和主题。
2. 检查符合规范的同类完整页面、服务、类型和公共组件。按 feature 目录组织，沿用适用的 API 基类、聚合导出、权限及加载机制。
3. 普通业务列表使用 `CompactSystemList`、`BaseBizTable`、`BaseTableUtils`、`compactSystemColumns` 和 `useTableQueryParams`。对接服务端查询、重置、分页、排序、组合查询、查询场景和字段设置。禁止用原生 Table 或本地全量过滤代替标准列表。
4. 工具栏使用 `columnConfigInToolbar`，分页贴底。操作列使用 `fixed: 'right'`、`tcRequired: true`、`tcType: 'menu'` 和 `TableActionButton`。业务弹窗用 `DragModal` 或其封装，辅助明细表可用 `CompactListTable`。

## 交付前复核

逐页检查实际组件、接口接线、权限、查询与分页联动、配置标识及字段键兼容性。检查空数据、窄屏、长内容和明暗主题。定向类型检查与 lint 之外，验证关键交互及异常路径。修复本次规范偏差，明确区分已验证和待人工验证的内容。

## 参考文档

| 主题 | 文档 |
| --- | --- |
| feature 组织、configs/services/types | [pages/feature-modules.md](references/pages/feature-modules.md) |
| CRUD 页面流程、service/type | [pages/crud-pages.md](references/pages/crud-pages.md) |
| BaseBizTable 表格、列生成器、组合查询 | [pages/table.md](references/pages/table.md) |
| 紧凑列表布局、查询栏、表格密度、底部分页 | [pages/list-layout.md](references/pages/list-layout.md) |
| Form 表单、InputNumber、Switch | [pages/form.md](references/pages/form.md) |
| Select/SearchSelect 选择器、下拉选项 options | [pages/select.md](references/pages/select.md) |
| FolderTree 目录侧栏、Tree/Cascader 树选择 | [pages/tree.md](references/pages/tree.md) |
| 时间序列图表、ECharts 图内缩放和平移 | [pages/charts.md](references/pages/charts.md) |
| 日期处理 | [pages/date.md](references/pages/date.md) |
| Loading 请求状态 | [pages/loading.md](references/pages/loading.md) |
| Tabs 标签页 | [pages/tabs.md](references/pages/tabs.md) |
| 对话框选择、抽屉拖拽和尺寸记忆 | [components/modal.md](references/components/modal.md) |
| 文件上传 | [components/upload.md](references/components/upload.md) |
| Office 文档查看/编辑 | [components/office.md](references/components/office.md) |
| 拖拽排序 | [components/dnd.md](references/components/dnd.md) |
| 滚动列表 | [components/scrollList.md](references/components/scrollList.md) |
| 3D 模型 | [components/3dmodal.md](references/components/3dmodal.md) |
| FormEditor 低代码 | [components/formEditor.md](references/components/formEditor.md) |
| FaJsonView / FaJsonEdit | [components/json.md](references/components/json.md) |
| 路由跳转 | [state/route.md](references/state/route.md) |
| URL 参数、菜单标签页、页面标题 | [state/url.md](references/state/url.md) |
| 首页 Cube | [state/home.md](references/state/home.md) |
| 登录页背景效果 | [state/login.md](references/state/login.md) |
| 页面缓存 | [state/cache.md](references/state/cache.md) |
| 事件总线 | [state/bus.md](references/state/bus.md) |
| WebSocket / Socket.IO | [state/socket.md](references/state/socket.md) |
| 遥测埋点、异常上报 | [state/telemetry.md](references/state/telemetry.md) |
| CSS / clsx | [style/css.md](references/style/css.md) |
| 主题亮色/暗色 | [style/theme.md](references/style/theme.md) |
| 图标 Iconify/SVG | [style/icon.md](references/style/icon.md) |
| Prism 代码高亮 | [style/prism.md](references/style/prism.md) |
| 环境变量 | [tooling/env.md](references/tooling/env.md) |
| Vite Fast Refresh | [tooling/vite.md](references/tooling/vite.md) |
| HMR 组件命名规则 | [tooling/hmr.md](references/tooling/hmr.md) |
| pnpm workspace | [tooling/pnpm.md](references/tooling/pnpm.md) |
| 依赖升级检查 | [tooling/ncu.md](references/tooling/ncu.md) |
| 开发规范 | [tooling/rule.md](references/tooling/rule.md) |

## 硬规则

- 不擅自 `vite build`/`pnpm build`，除非用户要求。
- `VITE_APP_*` 都会进产物，密钥/token 绝不放前端。
- 分页/删除/导出/loading 用 `useTableQueryParams`/`useDelete`/`useExport`/`useApiLoading`，不手写。
- WebSocket 统一用项目 `sendMessage`，不新建第二条连接。
- 组件大写业务名，不叫 `index`；从聚合出口导入，不跨 feature 深相对路径。
