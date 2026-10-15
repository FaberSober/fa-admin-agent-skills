# 弹窗实现示例

分类：页面实现示例。实现与示例：`features/fa-demo-mobile/pages/basic/dialog/index.uvue`。当前是页面内遮罩及卡片布局，没有可导入的 `FaDialog` 或共享 `openDialog` API；业务侧共享弹窗见下方"共享弹窗组件"。

## 用法与复用边界

以下为示例页面的模板和脚本片段，完整遮罩、按钮、主题类和样式需参考原页面：

```vue
<button @tap="openDialog('confirm')">打开确认弹窗</button>
<button @tap="openDialog('danger')">打开危险弹窗</button>
```

```ts
const dialogMode = ref('')
function openDialog(mode: string): void {
  dialogMode.value = mode
}
```

`ref` 从 `vue` 导入。`dialogMode.length > 0` 时显示遮罩；取消和确认分别调用 `finishDialog(false)`、`finishDialog(true)`。这些函数和状态仅属于示例页面，不提供组件 props、事件或插槽。

## 行为

- `confirm` 展示普通确认；`danger` 展示危险提示和红色确认按钮。
- `finishDialog` 更新页面的最近操作文本，然后将 `dialogMode` 设为空字符串关闭弹窗。
- 遮罩使用固定定位覆盖页面，卡片居中；亮暗模式来自页面状态，见 [主题约定](../theme.md)。

## 限制

示例只记录选择结果，不修改实际数据；业务接入时需要实现确认动作、请求状态和失败处理。当前没有遮罩点击关闭、系统返回键关闭、弹窗队列或异步等待结果的封装，不在文档中承诺这些能力。demo 的局部布局和样式可作为实现参考，不能直接调用一个不存在的共享弹窗接口。

## 共享弹窗组件：fa-app-dialog

业务侧弹窗统一走共享状态 + 共享组件，替代各页面重复的遮罩/卡片模板：

- `fa-core-mobile/common/app-dialog.uts` 提供全局状态与 Promise 化 API：
  - `showAppDialog(title, content, confirmText, cancelText, eyebrow='')` 返回 `Promise<boolean>`（cancelText 为空时仅展示"知道了"单按钮）；
  - `showAppProgress(versionName)` 展示无按钮的下载进度卡片；`updateAppProgress(percent, title, content)` 仅进度态生效并取整 0-100；`closeAppProgress()` 关闭进度卡片；
  - 页面按钮回调 `resolveAppDialog(confirmed)`。
- `fa-core-mobile/components/fa-app-dialog.uvue` 渲染确认/进度双模式卡片：进度模式含版本号胶囊、"完整安装包"、进度百分比与进度条；确认模式含 eyebrow/title/描述与取消/主按钮。亮暗主题由页面传入 `:dark="themeMode === 'dark'"`。
- 接入页面只需渲染 `<fa-app-dialog />` 并导入对应业务方法（如 `checkAndPromptUpdate`、`openRecoveryDownloadPage`、`openIOSReleaseChannel`），页面内不再持有弹窗状态。几何样式沿用 demo 弹窗页：遮罩 `rgba(15,23,42,0.62)`、卡片 max-width 640rpx、主按钮 `#1677ff`。
- 样式预览与场景验证：`fa-demo-mobile/pages/basic/update-demo` 提供"模拟更新（不调用接口，完整驱动确认/进度/校验/安装确认/强制/失败弹窗）"与"真实接口检查（`checkApkUpdate` 支持传入自定义当前版本号，便于测试各版本场景；确认后仅模拟下载）"两种模式，接入或改样式时可用它快速查看弹窗效果。

## 业务接入先例：更新、恢复下载与 iOS 发行渠道

离线宿主的 Android 包未注册原生 `uni-modal` 插件，业务不得依赖 `uni.showModal`；iOS 发行渠道与 Android 更新共用同一套弹窗：

- `fa-base-mobile/common/update.uts` 全流程由共享弹窗驱动：`showAppDialog('发现新版本 X', …)` 确认 → `showAppProgress(versionName)` 下载进度（`onProgressUpdate` 回调 `updateAppProgress`）→ 下载完成 `updateAppProgress(100, '正在校验安装包', …)` → 校验通过 `closeAppProgress()` → `showAppDialog('下载完成', …, '立即安装', '稍后安装')` 确认安装；失败时关闭进度并 `showAppDialog('更新失败', …)`。已无 `uni.showModal`/`uni.showLoading`。
- `fa-core-mobile/common/recovery-download.uts` 用 `showAppDialog('在浏览器打开修复下载页', …, '复制链接', '取消')` 确认后复制链接；未配置时单按钮提示。
- `fa-core-mobile/common/ios-release.uts` 两处 `uni.showModal` 改为 `showAppDialog`：未配置渠道单按钮提示"发行渠道暂不可用"；打开失败弹窗提供"复制链接"（确认后写剪贴板），取消不复制。
- 首页、登录页、关于页渲染 `<fa-app-dialog />`，不再各写一套弹窗模板与样式；等待用户确认期间保持 Promise 语义，跨页面状态由共享 `.uts` 模块持有。

## 验证

已核对示例的打开、确认、取消及关闭状态流。未执行 HBuilderX 编译或端侧遮罩布局、亮暗主题和交互验证；系统返回行为也未验证。共享弹窗的更新/恢复下载/iOS 发行流程由 `tests/checks/base/check-apk-update.mjs` 与 `tests/checks/base/check-ios-release.mjs` 覆盖（确认/取消/强制、进度更新、安装确认、失败反馈、复制链接与重试），更新弹窗 Demo 由 `tests/checks/demo/check-update-demo.mjs` 覆盖（模拟确认/进度/校验/安装确认/取消/强制/失败、真实接口自定义版本号、路由与入口登记），需真机验收卡片进度样式与 iOS 弹窗表现。
