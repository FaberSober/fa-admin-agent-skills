# 对话框和抽屉组件选择

| 场景 | 组件 |
| --- | --- |
| 普通对话框 | Ant Design `Modal` |
| 可拖动、可切换全屏 | `DragModal` |
| 带触发器的通用新增/编辑 | `BaseModal` |
| 覆盖 `.fa-main`、承载复杂表单 | `FaFullContentModal` |
| 侧边抽屉支持拖拽并记住宽度 | Ant Design `Drawer` + `@fa/ui` 的 `usePersistedDrawerSize` |

## DragModal

CRUD 弹窗首选。

```tsx
<DragModal title="编辑" open={open} width={800} onOk={() => form.submit()} onCancel={() => setOpen(false)}>
  表单内容
</DragModal>
```

## BaseModal

用 `triggerDom` 提供打开按钮，适合简单新增。

```tsx
<BaseModal triggerDom={<Button type="primary">新增</Button>} title="新增">
  <Form>表单内容</Form>
</BaseModal>
```

## Drawer

需要记住拖拽后的抽屉宽度时，先确认项目的 `@fa/ui` 已导出 `usePersistedDrawerSize`。展开 Hook 返回的属性即可启用拖拽和宽度记忆。

```tsx
import { usePersistedDrawerSize } from '@fa/ui';
import { Drawer, type DrawerProps } from 'antd';

function RunDetailDrawer({ open, onClose, children }: Pick<DrawerProps, 'open' | 'onClose' | 'children'>) {
  const drawerSizeProps = usePersistedDrawerSize('fa-ai:run-audit-drawer-width', 840);

  return (
    <Drawer title="运行轨迹详情" open={open} onClose={onClose} {...drawerSizeProps}>
      {children}
    </Drawer>
  );
}
```

- 为每种抽屉选用带业务前缀且稳定的存储键，例如 `fa-ai:run-audit-drawer-width`。同一抽屉查看不同记录时共用该键。
- 第二个参数是首次打开时的默认宽度，单位为像素。拖拽结束后，Hook 将宽度保存到浏览器本地存储，重新打开或刷新后沿用。
- 让 Hook 提供 `defaultSize` 和 `resizable`，避免额外传入受控的 `size` 或覆盖 Hook 的拖拽回调。

## FaFullContentModal

通过 Portal 挂到当前 Tab 面板，覆盖主体区域，自带滚动。适合复杂表单。

```tsx
<FaFullContentModal
  title="复杂表单"
  triggerDom={<Button>新增</Button>}
  open={open}
  onOpenChange={setOpen}
  onOk={() => form.submit()}
  onCancel={() => form.resetFields()}
>
  <Form form={form} onFinish={() => setOpen(false)}>
    {/* 复杂表单 */}
  </Form>
</FaFullContentModal>
```

- 自动挂到调用位置所属 Tab；切走再回来保留表单状态。
- `showOk`/`showCancel` 可隐藏按钮；未配 `onOk` 时点确定直接关闭。
- 受控模式在 `onFinish` 成功后关弹。
