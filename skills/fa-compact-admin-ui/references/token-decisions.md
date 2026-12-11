# 来源与统一记录

来源：原始 Stitch HTML 的 scoped CSS 与 JS 色板数组，以及原始截图。以实际 scoped CSS 优先；不将 Tailwind 生成的 Material 色板当作 FaAdmin 主题。原始 HTML 保持不变。

| Token | 主题 | 原展示 | 统一值 |
|---|---|---|---|
| text-sub | Light | #64748B | #475569 |
| text-placeholder | Light | #737B89 | #5B6472 |
| text-placeholder | Dark | #858995 | #8C919E |
| success | Light | #15803D | #166534 |
| warning | Light | #B45309 | #92400E |
| danger | Light | #DC2626 | #B91C1C |

六处冲突统一到实际组件值；亮色文字与语义色更深，暗色占位文字更亮。补齐组件 CSS 中存在但未列入 17 色展示面板的交互及状态 Token。字体层级采用设计面板展示的 20/16/14/13/12，而非原型 Tailwind title-md 15px；这是规范化决定。生产项目尚未验证，不保证全部颜色组合满足对比度要求。
