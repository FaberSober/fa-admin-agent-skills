# 新建模块端到端步骤

新增持久化业务表时，先通读下列关联规范，再按序执行。对照同类完整业务和框架源码核查每一步。

1. **定库类型、找基线**：确认 `mysql` 与 `postgre` 两套脚本，打开 `fa-base/src/main/resources/sql/fa-base/{类型}/1.0.0_base_ddl.sql`，按相邻表定主键、审计列、索引。见 [data/ddl.md](../data/ddl.md)。
2. **写双份 DDL + 菜单**：在 `src/main/resources/sql/{模块编码}/{mysql|postgre}/{版本}*.sql` 各写一份；需要菜单时同文件写菜单 INSERT。见 [data/ddl.md](../data/ddl.md)。
3. **写 Entity**：普通逻辑删除业务表继承 `BaseDelEntity`，租户表使用对应租户基类，配 `@TableName`/`@TableId`，Java 类型与 DDL 逐字段对齐。见 [crud/entity.md](entity.md)。
4. **写 Mapper**：继承 `FaBaseMapper<Entity>`，不加方法；联表 SQL 写 XML。见 [data/mapper-biz.md](../data/mapper-biz.md)。
5. **写 Biz**：普通表 `BaseBiz<Mapper,Entity>`，树形 `BaseTreeBiz<Mapper,Entity>`；事务/批量/联表放这层。见 [data/mapper-biz.md](../data/mapper-biz.md)。
6. **写 Controller**：继承 `BaseController<Biz,Entity,Key>` 或 `BaseTreeController<...>`，类上 `@FaLogBiz`，尽量空类体。见 [crud/controller.md](controller.md)。
7. **验证**：对照 [交付前复核](../../SKILL.md#交付前复核) 检查架构、审计列、数据权限与端点，并执行定向测试。

> 单表标准 CRUD 可用 `fa-generator` 生成后逐文件合入；树形/复杂联表直接手写。
