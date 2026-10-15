# 工程工具与测试

分类：开发规范。适用于 `scripts/` 工程工具与 `tests/` 验证脚本，源码路径相对移动端工程根目录。

## 目录与路径

- 生成、构建、发布、开发操作分别放入 `scripts/generate/`、`build/`、`release/`、`dev/`；复用工程函数放 `scripts/lib/`，测试执行器放 `scripts/test/`。不向 `scripts/` 根目录新增脚本。
- 检查放 `tests/checks/<模块>/`，Node 单测放 `tests/unit/<模块>/`，VM 上下文、mock 与 fixture 辅助放 `tests/support/`；临时产物使用系统临时目录。跨模块检查按主要被测对象只归类一次，不预建空分组。
- Node 脚本从 `scripts/lib/project-paths.mjs` 导入 `mobileXRoot`、`repoRoot` 或 `mobileXRootUrl`，基于工程根目录定位源码；子进程显式设置 `cwd`。支持注入工程 `root` 的工具继续尊重注入值，不能改成固定真实工程。业务源码的 `@/` 引用约定不变。
- Shell 发布入口继续从仓库根目录执行并复用已有共享库；移动工具时同步导入、fixture、子进程命令、Jenkins 和 HBuilderV 配置，不能只修改 package.json。

## 执行与验证

```bash
pnpm check --group voca --name check-typing-engine.mjs
pnpm test:unit --group tooling --name build-android.test.mjs
pnpm generate:pages
```

文档优先使用稳定 pnpm 入口；`pnpm check:<模块>` 按组检查，`pnpm check` 和 `pnpm test:unit` 分别执行全部现有检查、单测。执行器只枚举选中测试目录，检查按文件独立进程执行，单测显式枚举后运行 `node --test`，统一 `cwd` 为工程根目录；无匹配、依赖缺失及任一失败均返回非零码。不能通过静默跳过缺失依赖来报告成功。

卡片检查依赖 `rg`，模拟器 Shell 检查依赖 Bash，原生基座报告单测依赖 Git；Node 还需提供现有用例使用的类型擦除及 CRC32/Zstandard API。具体环境、分组和边界见工程 `tests/README.md`。保留现有检查与单测的命名、行为；目录整理不同时更换框架或放宽断言。

优先验证受影响范围。目录迁移需对比前后基线、核对文件唯一归属与有效调用路径，并检查生成内容、Node/Shell 语法及配置路径。Node 检查不替代原生构建、设备交互、Jenkins 与发布验收，未执行的环境验证如实记录。

## 来源与验证

来源：工程 `AGENTS.md`、`scripts/README.md`、`tests/README.md` 及测试执行器。2026-10-15 已在 macOS、Node 26.5.0 下对比迁移前后现有检查与单测；实际原生构建、HBuilderV 任务与 Jenkins 发布仍按关联计划验收，不据此声明其他平台已验证。
