# MobileX 编码与验证约定

分类：开发规范。适用于本框架的 uni-app X 页面和逻辑；普通 uni-app 的 `mobile/`、React 管理端规范不能直接套用。

## 工程与复用

- 页面和组件使用 `.uvue`，逻辑模块使用 `.uts`；页面脚本沿用 `<script setup lang="uts">`。
- 业务放入 `features/<模块>/`，按需建立 `pages/`、`api/`、`common/`、`components/`。共享配置与主题复用 `fa-core-mobile`，通用按钮、图标和卡片复用 `fa-ui-mobile`，基础业务沿用 `fa-base-mobile`。
- 先查相邻实现和 demo，确认能力是共享组件还是页面代码；不要创建已有能力的第二份封装。
- 沿用相邻代码的相对导入方式，并按实际目录深度调整；不要照搬 React 的包导入或普通 uni-app 的类型假设。
- 页面登记与模块依赖见 [Feature 模块](feature-modules.md)，主题见 [主题约定](theme.md)。

## 模板与样式

- 面向用户触摸的可点击元素使用 `@tap`；输入、手势事件遵循其对应语义。
- 原生 `<button>` 统一包含 `fa-button` 公共类；自定义高度同时设置匹配行高，上下内边距保持 0，且只能直接包含文字。用法和验证命令见 [按钮约定](components/button.md)。
- 只使用当前 uni-app X 编译器支持的属性和 CSS，不照搬浏览器 DOM。当前工程已记录 `<view aria-hidden>` 不支持，`word-break` 会产生不支持属性警告；不要新增这两种写法。
- 文本和布局参考相邻 `.uvue`，主题颜色沿用已有亮暗模式类。demo 中的 CSS 类是页面局部样式，不能当成全局可用类。

## 滚动回弹

- 应用默认关闭滚动边界回弹/拉伸。`pages.config.json.globalStyle` 设置 `bounces: false` 和 `androidOverscroll: false`，通过页面生成器同步到 `pages.json`。
- 页面内的 `scroll-view` / `list-view` 不继承页面回弹配置；新增容器默认显式设置 `:bounces="false"`。聊天历史、搜索列表、横向列表及 Demo 均遵守此约定，正常滚动、惯性及下拉刷新入口仍保留。
- 仅确有交互需求的页面单独开启：在相应 Feature `feature.json` 页面 `style` 覆盖 `bounces: true` / `androidOverscroll: true`；内嵌滚动容器单独设置 `:bounces="true"`。不要为关闭拉伸设置 `disableScroll: true`，避免同时禁用正常页面滚动。
- 配置来源：[页面样式](https://doc.dcloud.net.cn/uni-app-x/collocation/pagesjson)、[scroll-view 回弹属性](https://doc.dcloud.net.cn/uni-app-x/component/scroll-view)。本次变更需人工检查 Android/iOS 顶部与底部边界及下拉刷新，不将编译通过等同交互验收。

## 配置与生成文件

- 设备 API 地址使用可访问的完整 URL；本机 `.env.local`、真实凭据、签名文件和 `unpackage/` 资源不提交。
- 不手改 `pages.json` 和 `features/generated/feature-registry.json`；路由源是 `feature.json` 和 `pages.config.json`。
- Android 原生宿主修改遵守 `app-shell/fa-admin-mobile-android/AGENTS.md`。

## Debug 开关与日志

- `features/fa-core-mobile/common/config.uts` 的 `isDebugEnabled(): boolean` 读取关于页七连点保存的 `fa-debug-overlay-enabled`；未保存时 Release 默认关闭、开发模式默认开启本地诊断。显式关闭覆盖开发默认值。
- 应用日志使用 `features/fa-core-mobile/common/remote-client.uts` 的 `logConsole(level, args, mirrorToDebugConsole = false)`，不要直接调用 `console.*`。本地打印、诊断列表和 HTTP 日志跟随 Debug 开关；管理端远程采集和启动健康遥测独立运行。
- 远程日志开启后通过现有 WebSocket 发送 `RemoteLog { action: 'ack', sessionId }` 回执；管理端收到回执才显示采集中。断线时清除本次采集，由管理端按用户和 `clientInstanceId` 跟踪重连后的连接并重新申请；主动停止或采集超时不自动恢复，不补采离线日志。
- 我的页面按开关过滤 `fa-demo-mobile` 入口，在 `onPageShow` 刷新并重算最后一行样式；不要修改路由生成结果来隐藏 Demo。Android 关于页七连点同时切换悬浮面板、本地日志及 Demo，开关跨重启保存。
- iOS 关于页七连点使用同一持久化开关，同时控制原生 DEBUG 悬浮按钮、诊断和 Demo 入口。`common/ios-debug-overlay.uts` 在隐私同意后初始化插件；按钮可拖动并在安全区内贴边，点击打开独立原生诊断面板，支持六类信息、展开/收起、标题栏拖动、刷新及清空日志。面板外触摸透传，业务路由变化不销毁面板；关闭面板恢复按钮。关于页仍保留普通诊断页 `/features/fa-core-mobile/pages/diagnostics/index`，进入后关闭面板并隐藏按钮，返回恢复。
- 按钮的 × 仅隐藏本次运行的按钮，不关闭日志，重启或关闭再开启调试可恢复；关闭调试会关闭面板。原生窗口不获取键盘焦点，不复用 Android dialogPage 面板。`common/ios-debug-panel.uts` 只格式化已有脱敏日志、设备与连接状态；Storage 只读取键名与总占用，不读取任何存储值，不提供删除业务存储操作。远程采集仍由管理端独立控制。
- iOS 悬浮按钮使用 `fa-debug-overlay/utssdk/app-ios` 的 Swift 混编实现；原生插件变化后必须导出最新 iOS 资源、重建基座并同步程序文件，不能只热更新页面。定向入口检查：`pnpm check --group core --name check-ios-debug-overlay.mjs`；端侧触摸与布局需另外验收。
- iOS 按钮/面板事件通过初始化时一次注册的 `@UTSJS.keepAlive` 长期回调传递，不在每次打开面板时注册长期回调。面板事件和文本更新带版本标识，旧面板的迟到回调/更新不能修改新面板。遵守 [UTS 回调生命周期](https://doc.dcloud.net.cn/uni-app-x/plugin/uts-plugin.html) 约定。
- 2026-10-03：IOS11-01 的模拟器 XCUITest 验证按钮拖动贴边、普通诊断页打开/返回、临时隐藏及重启恢复。IOS11-02 将按钮默认入口改为独立原生面板，面板单独记录编译及交互验收；七连点原生启停、输入焦点和拖动手感已于 2026-10-03 获用户验收确认。真机及 Android 本批未重新验证。
- IOS11-02：iOS 资源导出、arm64/x86_64 基座构建及逻辑回归通过；模拟器 XCUITest 验证面板打开/拖动、分类切换/清空、展开/收起、底层输入与协议页路由穿透、关闭/重复打开、临时隐藏及重启恢复。窗口明确覆盖 `canBecomeKey` 返回 false，不取得键盘焦点；主窗口选择允许保留已有可见主窗口，避免控件焦点变化时面板无法挂载。七连点原生启停、业务页滚动及拖动手感已于 2026-10-03 获用户验收确认，IOS11-01/02 已完成。
- 验证命令：`pnpm check --group core --name check-debug-mode.mjs`。本轮定向检查及 HBuilderX 5.26 Android Vapor 编译通过；用户于 2026-09-30 确认 Release 调试开关联动验证通过。

## 验证与交付

优先核对受影响文件和路由。涉及 UTS、原生能力或页面交互时，使用项目 `README.md` 中匹配版本的 HBuilderX 编译，并在目标端验证；普通 TypeScript 检查不能替代 UTS 编译。不支持属性的编译警告也需要处理。

仅文档变更核对真实接口、路径和链接即可，不启动服务器或完整构建。编译工具或设备不可用时，记录未验证项，不声明验证成功。新增公共用法同步文档与相关 demo，遵守 [文档编写规范](documentation.md)。

## 来源与本次验证

来源：`AGENTS.md`、`README.md`、`features/fa-demo-mobile/pages/basic/`。已核对源码及工程约束；本文未执行 HBuilderX 编译或端侧验证。

## 文件上传、预览与系统打开

共享 API 位于 `features/fa-base-mobile/api/file.uts`：`uploadBaseFile(filePath)` 返回文件 ID；`createFilePreviewTicket(fileId)` 申请短期一次性票据；`buildH5PreviewUrl(ticket, hideHeader = false)` 构建在线预览地址，传入 true 时追加 `hideHeader=1` 以隐藏 H5 标题栏；`openBaseFile(fileId)` 在下载授权允许时下载临时文件并调用 `uni.openDocument`，失败返回错误。`getBaseFileDownloadResource(fileId, options, canOpen)` 复用取票、交换、下载权限及作用域校验，返回已校验的下载资源；不缓存票据或下载地址。完整 Demo 为 `features/fa-demo-mobile/pages/basic/upload/index.uvue`。

`uploadBaseFile(filePath, options, onProgress)` 可传可选进度回调，接收 0–100 整数；底层 `uploadFile(path, filePath, name, options, onProgress)` 沿用同一接口。登录/租户版本变化或加载 owner 销毁后不再分发进度；页面还应校验自身请求版本。进度 100 仅表示传输完成，附件保存及后续业务提交仍应等待 Promise 成功。

在线预览路由为 `/features/fa-base-mobile/pages/file-preview/index?fileId=<编码后的ID>`，可附加编码后的 `fileName` 用作原生标题。页面通过 WebView 复用现有 H5 文件预览服务，并使用 `hideHeader=1` 隐藏 H5 标题栏；浏览器和分享链接默认保留 H5 标题栏。App 优先读取 `VITE_APP_APP_H5_PREVIEW_BASE_URL`，微信优先读取 `VITE_APP_MP_H5_PREVIEW_BASE_URL`；回退至 `VITE_APP_H5_PREVIEW_BASE_URL` 或 API 域名下 `/h5/preview`。使用完整 HTTP(S) 地址，不含锚点。微信需配置业务域名和下载合法域名。

网页预览与系统打开各自申请票据；URL 不携带登录 Token，HTTP 日志隐藏票据及临时文件链接。系统打开检查下载权限，并在取票、交换与下载完成后检查登录/租户上下文；页面调用可通过第三个参数 `openBaseFile(fileId, loadingContext, canOpen)` 提供页面存活/上下文检查函数，阻止离开页面后的迟到结果唤起系统预览。App 需可处理该格式的系统应用，微信文档格式受平台限制。图片选择沿用 `uni.chooseImage`，未新增通用文件选择器。Android 离线宿主需包含 `uni-openDocument` SDK 库。

预览页使用自定义标题栏，右侧「···」打开底部文件操作面板，支持浏览器打开、分享链接、复制链接和重新加载；遮罩、取消和系统返回键均可关闭面板。页面就绪后读取可用窗口尺寸，显式设置 WebView 高度，窗口变化时重新计算。每次外部打开、分享或复制均申请独立票据，链接 180 秒内仅可兑换一次；Android 的 `fa-external-browser` 插件提供 `shareExternalLink(url): boolean`。iOS 使用 `uni.shareWithSystem` 文本分享链接，不额外提供 `href`；分享面板关闭前锁定重复提交，取消不复制，失败且页面/会话仍有效时回退复制。iOS 原生宿主需包含 `uni-shareWithSystem` 模块并重建基座；iOS 的 `fa-external-browser` 插件提供 `openExternalBrowserWithResult(url, completion): void`，只接受有主机名的 HTTP(S) 地址，通过系统打开完成回调返回布尔值；页面等待回调并在失败时校验存活/会话再复制，其他未对接平台继续回退复制。iOS 宿主必须导出最新插件资源、构建并嵌入 `unimoduleFaExternalBrowser` 后重新同步程序文件；仅页面热更新不能补齐原生插件。该插件已通过 iOS 资源及模拟器基座编译；用户已确认模拟器 Safari 打开真实文件及返回验证成功，Android/真机本批未重新运行。

验证：定向脚本、HBuilderX 5.26 Android/iOS Vapor 资源编译及完整 JDK 21 下的 Android Debug APK 构建通过；端侧验收及微信小程序构建仍待验证，见迁移计划 X07。
