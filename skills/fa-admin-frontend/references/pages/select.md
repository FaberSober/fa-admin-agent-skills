# Select 选择器

## 通用下拉选项 options

只展示名称并提交主键时，确认当前项目的 `BaseApi` 已提供 `options()`，且后端实体配置了 `@FaOptionLabel`。若页面已有可复用的完整列表，直接使用已有数据，避免重复加载。

```tsx
const res = await meetingRoomApi.options({
  query: { status: 1 },
  sorter: 'name asc,id asc',
});
if (res.status !== 200) throw new Error(res.message || '加载会议室失败');
setRoomOptions(res.data);
```

```tsx
<Form.Item name="roomId" label="会议室">
  <Select options={roomOptions} placeholder="请选择会议室" />
</Form.Item>
```

- 状态类型用 `Fa.Option<number>[]` 或 `Fa.Option<string>[]`，与 API 主键类型一致。直接使用 `label/value`，无需再次转换。编辑时验证已有 ID 能回显名称，保留历史停用项的显示信息。
- `options({ search: keyword })` 由后端 `@SqlSearch` 字段决定搜索范围。单次最多返回 1000 条，不支持翻页。大数据量用下方 `BaseSearchSelect` 分页搜索并按 ID 回显。
- 需要容量、状态等额外字段、组合标签或以非主键为值时，沿用完整实体列表或业务选择器。

## BaseSelect（小数据量）

数据量小可一次加载，封装 `BaseSelect`：

```tsx
export default function RoleSelect(props: Omit<BaseSelectProps<Rbac.Role>, 'serviceApi'>) {
  return <BaseSelect serviceApi={roleApi} placeholder="请选择角色" {...props} />;
}
```

外部条件变化时用 `extraParams` 触发重新获取：

```tsx
<BaseSelect
  serviceApi={{ ...api, list: () => api.list({ query: { departmentId } }) }}
  extraParams={[departmentId]}
  {...props}
/>
```

## BaseSearchSelect（大数据量搜索）

```tsx
<BaseSearchSelect<Admin.User, string>
  valueKey="id"
  labelKey="name"
  serviceApi={{
    search: (name) => api.page({ current: 1, pageSize: 20, query: { name } }),
    getById: (value) => api.getById(value),
    findList: (ids) => api.list({ 'id#$in': [...ids] }),
  }}
  placeholder="请输入搜索"
  {...props}
/>
```

Key 泛型、单选/多选 value、`findList` 参数必须一致。
