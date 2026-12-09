# 目录侧栏和树选择

## FolderTree

页面左侧需要目录导航、固定入口、目录计数或目录维护时，优先复用 `@features/fa-admin-pages/components` 导出的 `FolderTree` 和 `useTreeData`。将目录树放在有可用高度的侧栏内，目录区域会独立纵向滚动。

### 数据与列表联动

- 目录 API 使用 `BaseTreeApi<目录实体, number>`。把模块导出的 API 实例传给 `useTreeData(api)`，Hook 会调用 `allTree()`。返回的 `nodes` 是含 `sourceData` 的树，`list` 是按深度优先顺序展开的实体列表，另有 `loading` 和 `reload()`。
- `value` 和 `onChange` 由页面控制。技能库用 `undefined` 表示全部、`0` 表示未分类、正整数表示实际目录。前两项通过 `pinned` 提供，右侧列表收到选中值后按对应语义查询。
- `countOf` 接收原始目录实体，返回需展示的计数。省略此属性时不显示计数。

以技能库为例，页面可以用同一个状态驱动目录选中和右侧列表筛选。

```tsx
import { FolderTree, useTreeData } from '@features/fa-admin-pages/components';
import { aiSkillFolderApi } from '@/services';

interface SkillFolderSidebarProps {
  selectedFolderId: number | undefined;
  onSelectFolder: (id: number | undefined) => void;
}

export function SkillFolderSidebar({ selectedFolderId, onSelectFolder }: SkillFolderSidebarProps) {
  const folderTree = useTreeData(aiSkillFolderApi);

  return (
    <FolderTree
      title="技能分类目录"
      tree={folderTree}
      value={selectedFolderId}
      onChange={onSelectFolder}
      pinned={[
        { value: undefined, label: '全部技能' },
        { value: 0, label: '未分类' },
      ]}
      countOf={(folder) => folder.skillCount}
      onRemoved={(id) => {
        if (id === selectedFolderId) onSelectFolder(undefined);
      }}
    />
  );
}
```

### 目录维护

- 传入 `onCreate(parentId)` 和 `onEdit(folder)` 接入页面自己的目录表单。顶层新建的 `parentId` 为 `0`，子目录新建传父目录 ID，编辑回调收到原始目录实体。保存成功后调用 `tree.reload()`，列表或统计受影响时一起刷新。
- 组件自带删除确认，删除成功后刷新目录树，再触发 `onRemoved(id)`。若删除了当前目录，由页面切回有效筛选并联动右侧列表。
- `draggable` 默认开启。拖拽排序或移到其他父目录时，组件会把父级或位置发生变化的节点提交给 `changePos()` 并刷新树。只需禁用拖拽时传 `draggable={false}`。

完整示例见 `frontend/apps/admin/features/fa-ai-pages/pages/admin/ai/skill/index.tsx`。

## BaseCascader

```tsx
export default function TreeCascade(props: Omit<BaseCascaderProps<Demo.Tree>, 'serviceApi'>) {
  return <BaseCascader showRoot={false} serviceApi={treeApi} {...props} />;
}
```

配置 `showRoot`、root ID、Key 类型、multiple、disabled IDs 时核对当前组件类型。

## 刷新树

业务变更后刷新树用项目现有事件，不发明新事件名：

```ts
dispatch({ type: Fa.Constant.TREE_REFRESH_BUS_KEY });
```

事件总线见 [../state/bus.md](../state/bus.md)。
