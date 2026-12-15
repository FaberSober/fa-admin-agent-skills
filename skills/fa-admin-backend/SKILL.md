---
name: fa-admin-backend
description: >
  FA Admin 框架（Java/Spring Boot + MyBatis-Plus）后端开发规范。在新增或修改业务模块、CRUD、Entity、Mapper、Biz、Controller、DDL、枚举、字典、校验、Excel、缓存、Quartz 定时任务及执行日志、SSE/WebSocket、MQTT/Kafka、多数据源、测试部署时使用。适用于以 fa-core/fa-base 为基座的 FA Admin 业务项目。
---

# FA Admin 后端

## 普通业务开发必须执行

项目质量优先。先按业务资源分类，再确定实现方案。AI、审批、导入等专用动作不改变同模块普通业务表的开发要求。未明确允许的偏离必须先说明原因和风险并取得确认。

1. 新增业务表或 CRUD 前，依次核对 [端到端流程](references/crud/new-module.md)、[DDL](references/data/ddl.md)、[实体](references/crud/entity.md)、[Mapper 与 Biz](references/data/mapper-biz.md)、[Controller](references/crud/controller.md)。修改已有资源时必读涉及层的参考文件。对照完整同类实现及当前基类，确认可复用端点。
2. 按 entity、mapper、biz、rest、vo 分层。普通逻辑删除实体继承 `BaseDelEntity`，租户表采用对应租户基类。对齐双库 DDL、主键、审计、自动填充、逻辑删除和租户字段。业务审核信息另存。禁止只建查询投影替代业务实体。
3. 普通 CRUD 使用 `FaBaseMapper`、`BaseBiz`、`BaseController`，树形使用 `BaseTreeBiz`、`BaseTreeController`，按框架使用 `@FaModalName` 和 `@FaLogBiz`。SQL 放 Mapper/XML，禁止普通业务使用 JdbcTemplate 另建持久化链路。复用基类的查询、分页和写入机制。
4. 仅对专用功能扩展 Biz 或 Service。只读资源优先用框架只读基类。对审批、发布等受限业务，核查继承的单条、批量、导入、导出、删除等端点，统一落实权限、租户隔离和状态校验。

## 交付前复核

对照新增文件和实际差异逐层检查上述要求。验证业务字段与审计字段可同时保留，覆盖关键权限、状态及异常路径。数据库变更按 DDL 规范执行双库解析验证。功能测试和架构复核分别给出结果，修复本次偏差后再交付。

## 常用场景：定时任务执行日志

业务任务继承 `BaseJob`，在关键步骤调用 `JobRunLogger`。管理端的“记录详细日志”默认关闭，开启并保存后对新执行生效，历史记录不补生成日志。接入示例、操作步骤、线程池和排查见 [references/infra/job.md](references/infra/job.md)。

## 参考文档

| 主题 | 文档 |
| --- | --- |
| 新建模块端到端步骤 | [crud/new-module.md](references/crud/new-module.md) |
| Controller、基类端点、下拉选项 options、响应、日志 | [crud/controller.md](references/crud/controller.md) |
| Entity、字段注解、树形注解 | [crud/entity.md](references/crud/entity.md) |
| DDL、版本升级 SQL | [data/ddl.md](references/data/ddl.md) |
| 菜单段位表 | [data/menu.md](references/data/menu.md) |
| 数据库初始化机制 | [data/dbinit.md](references/data/dbinit.md) |
| 枚举写法 | [data/enum.md](references/data/enum.md) |
| 字典 | [data/dict.md](references/data/dict.md) |
| 字段校验 | [data/validator.md](references/data/validator.md) |
| Mapper/Biz、自定义分页 | [data/mapper-biz.md](references/data/mapper-biz.md) |
| MyBatis-Plus（批量/JSON/拦截器） | [data/mybatisplus.md](references/data/mybatisplus.md) |
| 动态表名、动态数据源、TDengine | [data/dynamic-data.md](references/data/dynamic-data.md) |
| Excel 导入导出 | [excel/excel.md](references/excel/excel.md) |
| 缓存、Redis 锁 | [infra/cache-redis.md](references/infra/cache-redis.md) |
| 线程池、异步上下文 | [infra/thread.md](references/infra/thread.md) |
| Quartz 定时任务、执行日志接入与操作 | [infra/job.md](references/infra/job.md) |
| Forest 外部 API | [infra/api-forest.md](references/infra/api-forest.md) |
| Jackson 序列化 | [infra/jackson.md](references/infra/jackson.md) |
| SSE 流式、AI 接口 | [infra/sse.md](references/infra/sse.md) |
| WebSocket、Socket.IO | [infra/websocket.md](references/infra/websocket.md) |
| MQTT 设备接入 | [infra/mqtt.md](references/infra/mqtt.md) |
| Kafka 消息队列 | [infra/kafka.md](references/infra/kafka.md) |
| 站内信、短信 | [infra/messaging.md](references/infra/messaging.md) |
| Spring/集合/反射/JWT 工具 | [infra/integrations.md](references/infra/integrations.md) |
| 测试 | [ops/test.md](references/ops/test.md) |
| 代码生成器 | [ops/generator.md](references/ops/generator.md) |
| Maven、Git、Docker、部署 | [ops/deploy.md](references/ops/deploy.md) |
| Nginx 配置 | [ops/nginx.md](references/ops/nginx.md) |

## 硬规则

- 双库脚本必须同时提供 `mysql` 和 `postgre`，不回退另一种方言。
- 新增或修改版本 SQL 前，必读 [DDL 文件头规则](references/data/ddl.md#sql-文件头与验证)；使用完整双分隔线文件头并验证解析，不能只写 `@@ver` / `@@info`。
- 不重写基类已有端点；自定义逻辑放 Biz。
- 不把密钥/密码/token 写进代码或仓库。
- `upd_time` 由 MyBatis-Plus 自动填充，DDL 不写 `ON UPDATE`、不建触发器。
