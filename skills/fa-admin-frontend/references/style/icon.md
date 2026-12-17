# 图标

## Admin 离线 MDI

使用前核对宿主 `frontend/apps/admin/package.json` 是否提供 `icons:generate`。已接入的项目按以下约定开发，旧项目沿用其现有脚本和 AGENTS.md。

1. 先查公共集合 `fa-admin-pages/components/icons/mdi-common.json`。框架通用图标由公共模块维护，业务专属图标仅在当前 feature 的 `components/icons/mdi-icons.json` 声明，如 `["mdi:account-star-outline"]`。不跨业务模块引用集合。
2. 开发服务启动和清单新增、修改时自动生成。也可在 `frontend/apps/admin` 运行 `pnpm icons:generate`，无需传模块名。随清单提交生成的 `mdi.json` 和 `mdi.generated.ts`，公共模块只生成 `mdi-common.json`。删除最后一个名称时保留空数组。移除整个功能时将清单、生成文件与引用一并移除。
3. 固定图标使用 `@iconify/react/offline` 的 `Icon` 和本模块或公共集合中的图标对象。动态业务图标从所属模块的生成入口导入，按文件位置调整相对路径。

```tsx
import { MdiIcon, getMdiIcon } from './components/icons/mdi.generated';

<MdiIcon icon={name} fontSize={16} />
// 在异步函数中获取 SVG 数据
const glyph = await getMdiIcon(name);
```

4. 动态菜单继续使用 `FaIconPro`。公共和当前模块都未命中时共享本地 `/file/icons/mdi.json`。读取 SVG 数据时，缺失名称返回 `undefined`，请求失败由调用方处理。升级 MDI 后执行 `pnpm icons:generate` 并核对静态文件和各集合的差异。
5. 框架脚本、命令和加载器不写具体业务模块名。不从业务运行时代码导入全量 MDI 包，不请求公网图标，不扫描源码提取名称。验收时检查默认图标无需全量请求、动态回退可用、移除业务模块后框架无残留引用。

## 其他 Iconify 集合

先搜索 `@fa/icons` 和已安装集合。需要新集合时只装具体包：

```bash
pnpm add -D @iconify-json/streamline-sharp
```

不要装通用全集。用法：

```tsx
<div className="i-streamline-sharp:input-box" />
```

## 自定义 SVG

放入 `frontend/fa-ui/packages/icons/src/components/custom`，从 `@fa/icons` 导出：

```tsx
<FaSendIcon size="1em" color="currentColor" />
```

保留正确 `viewBox`，用 `currentColor` 便于主题化。
