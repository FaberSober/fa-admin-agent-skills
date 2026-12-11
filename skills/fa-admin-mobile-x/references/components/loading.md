# 统一加载覆盖框

分类：共享组件与工具。实现为 `features/fa-core-mobile/components/fa-page-frame.uvue`、`fa-loading-overlay.uvue` 和 `features/fa-core-mobile/common/loading-state.uts`。示例为 `features/fa-demo-mobile/pages/basic/dialog/index.uvue` 的“预览统一加载框”，以及 `features/fa-demo-mobile/pages/basic/request-loading/index.uvue` 的真实请求示例。

## 最小用法

以下片段用于 `features/fa-base-mobile/pages/home/index.uvue` 同级深度的页面；独立页面按实际目录调整相对路径。

```vue
<fa-page-frame :owner-id="pageOwner" :dark="themeMode === 'dark'">
 <scroll-view class="page" direction="vertical">
  <!-- 页面原有内容 -->
 </scroll-view>
</fa-page-frame>
```

```ts
import FaPageFrame from '../../../fa-core-mobile/components/fa-page-frame.uvue'
import { createLoadingOwner, loadingContext } from '../../../fa-core-mobile/common/loading-state.uts'
const pageOwner = createLoadingOwner()
// API 透传可选上下文到 Request；业务页不调用 showLoading/hideLoading。
const user = await getCurrentUser(loadingContext(pageOwner, 'refresh'))
```

`getCurrentUser` 来自 `features/fa-base-mobile/api/auth.uts`，数据获取与错误处理仍由业务页负责；不要直接复制示例中的顶层 await 到页面脚本。

## 接口

| 接口 | 约定 |
| --- | --- |
| PageFrame `ownerId` | 必填 string，由 `createLoadingOwner()` 创建；首页可追加 `:标签名` |
| PageFrame `dark` | 必填 boolean，使用页面已有主题状态 |
| PageFrame 默认插槽 | 承载原页面布局和滚动容器，无自定义插槽参数 |
| PageFrame 事件 | 无自定义事件 |
| `loadingContext(ownerId, mode, text = '')` | 创建 `LoadingContext`，mode 为 silent/initial/refresh/submit |
| `withLoading<T>(context, action)` | 包住串行/并发组合操作，action 接收携带 groupTaskId 的上下文；finally 释放 |
| `beginLoading/endLoading` | 底层任务 API；普通业务优先 Request 或 withLoading，不手动配对 |
| `activate/deactivate/disposeLoadingOwner` | 容器内部处理显示、隐藏、销毁；普通页面无需重复调用 |
| `isLoadingOwnerDisposed` | Request 用于忽略已关闭页面响应 |
| `resetLoading` | 清会话时结束全部任务；不改变业务缓存或登录状态 |

`LoadingContext` 包含 `ownerId`、`mode`、`text`，以及可选 `groupTaskId`。groupTaskId 由 `withLoading` 生成，业务不要手填。

## Request 接入

基础 Request 的第六个可选参数为 `LoadingContext | null`；Upload 的第四个可选参数同义，旧签名仍可用。未传上下文默认为静默。业务 API 仅在需要时追加可选 options 并透传。

```ts
await request<User>('/example', 'GET', null, false, false,
 loadingContext(pageOwner, 'initial'))

await withLoading<void>(loadingContext(pageOwner, 'refresh'), async (options) => {
 await firstApi(options)
 await secondApi(options)
})
```

`User`、firstApi/secondApi 为用法示意，不是本项目新增 API。后台未读数、日志、自动更新检查不要带非静默上下文。写操作保留 busy/saving 防重复，不依赖遮罩代替业务约束。

## 行为与限制

- 非静默任务超过 200ms 才展示；同 owner 并发任务全部结束才隐藏，串行组任务不重复开关覆盖框。
- 文案优先级为 submit、refresh、initial。动画采用定时切换三点透明度，不依赖未验证的 CSS keyframes。
- 仅当前页面/首页标签 owner 展示覆盖框。隐藏页面请求可继续；销毁页面释放任务并拒绝其晚到响应。
- 独立原生页必须接入 PageFrame 一次；不能仅改 Request 就挂载跨页面的 Vue 自定义弹层。不要放在 `App.uvue` 中假定全局渲染。
- 覆盖当前页面客户区，原生导航栏及系统返回不由遮罩接管。WebView 自身加载和下载进度不属于普通接口 Loading。
- Loading 只管理展示，缓存、空态、错误、查询版本和分页仍按 [页面数据加载](../page-data-loading.md) 处理。

## 验证

定向检查：`pnpm check --group core --name check-loading-state.mjs`、`pnpm check --group base --name check-request-loading.mjs`。本轮 Android/iOS Vapor 资源编译使用 HBuilderX 5.26.2026091802；结果与最终验收记录见 [实施计划](../../plans/2026-09-30-page-loading-and-cache.md)。资源编译不代表设备上的遮罩布局、动画、滚动、导航及键盘交互已验收。未执行微信小程序编译或设备验证。

## 请求示例入口

“我的 → 移动端 Demo → 请求 Loading”展示首次加载与缓存复用、手动刷新、处理等待、并发请求、失败释放、默认静默、显式 silent 和快速请求。调用只读用户资料接口，展示实际请求次数；展示类场景增加 1.2 秒演示等待。快速场景不增加等待，真实接口超过 200ms 时仍展示遮罩。示例缓存与业务缓存分开，并随会话版本失效；返回页面不自动请求。

定向检查：`pnpm check --group demo --name check-request-loading-demo.mjs`，覆盖请求模式、缓存复用、并发任务、失败释放及会话失效。2026-09-30 新示例通过该检查、原生按钮检查及 HBuilderX 5.26.2026091802 Android/iOS Vapor 资源编译；用户于 2026-09-30 确认“验证通过”，请求 Loading Demo 验收状态为 ✅已完成。
