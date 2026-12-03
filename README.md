# Business Logic Test

面向 Codex / Agent 的架构自适应业务逻辑测试与 QA 底稿生成技能。支持消费上游 `business-logic-review` 产出的 `{topic}测试矩阵.md`、`{topic}业务梳理.md` 与 `business-docs/启动部署/{topic}启动与部署.md`，也支持在没有上游文档时独立扫描代码、路由与单测套件，在安全环境护栏下执行 **UI + Unit/API 双轨验证**，默认将 7 列「不通过」缺陷底稿保存到目标项目的 `business-docs/测试底稿/`，并将真实核验结果精准回写上游文档。

同系列闭环技能：
- [`business-logic-review`](https://github.com/VipMason/business-logic-review)：业务梳理 + 离线流程图 + 启动部署说明 + `{topic}测试矩阵.md`
- [`business-logic-test`](https://github.com/VipMason/business-logic-qa)：双轨 QA 验证、环境护栏（`local-qa` / `staging-canary` / `prod-readonly`）、7 列底稿、复测模式与精准回写
- [`business-logic-fix`](https://github.com/VipMason/business-logic-fix)：根因定位、多端同源横扫、规则歧义门禁、回归测试与构建验证

## 核心能力

- **架构自适应**：自动识别单体/微服务、Web/H5/小程序/API/定时任务以及项目已有单测框架，不套用固定假设。
- **双轨验证（UI + Unit/API）**：不仅点击页面，还核验数据库持久化、`F5` 刷新、跨端双向同步、非标准边界、状态机守卫与空值/公式单测。
- **三档环境护栏**：
  - `local-qa`：本地隔离测试库全量验证 + `scratch/` 无侵入单测脚本 + 测试后清理；
  - `staging-canary`：非本地地址经用户确认账号/前缀后限定范围写入并清理；
  - `prod-readonly`：线上严格只读，零写入，自动跳过带写操作的用例。
- **跨会话断点续测与定向复测**：自动识别 `{topic}测试矩阵.md` 中未测模块；修 Bug 后可触发复测模式只重测 `不通过`/`阻塞` 项并闭环更新状态。

## 安装与使用

需要支持本地技能的 Codex（或兼容 Agent 工具）与 Git；实际待测项目需能按其自身架构启动或运行测试（本技能自身无需配置环境变量、数据库或 API 密钥）。

```powershell
# 方式 A：通过 skills CLI 安装
npx skills add VipMason/business-logic-qa --skill business-logic-test

# 方式 B：克隆到 Codex 本地技能目录
git clone https://github.com/VipMason/business-logic-qa.git "$env:USERPROFILE/.codex/skills/business-logic-test"
```

在目标项目聊天里直接调用 `$business-logic-test`：

> 使用 $business-logic-test 按 business-docs/业务梳理/ 中的测试矩阵在本地测试数据库逐模块验证业务逻辑，并把测试底稿保存到 business-docs/测试底稿/。

已有 Git 克隆可使用 `git pull --ff-only` 更新。

## 证据与隐私

技能按任务在本地读取页面截图与测试日志；导出的 7 列底稿默认保存至 `{project-root}/business-docs/测试底稿/`，正文与 TSV 可直接粘贴到 Excel。对外分享或提交测试底稿前，请检查截图、URL、样本记录和本地路径是否含敏感或可识别信息。

从 [SKILL.md](SKILL.md) 查看执行流程，从 [output-template.md](references/output-template.md) 查看 7 列底稿规范，从 [bug-checklist.md](references/bug-checklist.md) 查看高频缺陷核查清单。

## 版本记录

- **v0.1.2** · 技能更名为 business-logic-test，沿用原 GitHub 仓库。

- **v0.1.1** · 默认产物输出路径统一调整为 `{project-root}/business-docs/测试底稿/`，并与上游 `business-docs/业务梳理/` 及 `business-docs/启动部署/` 对齐（兼容旧项目 `docs/` 目录回退读取）。
- **v0.1.0** · 首个公开发布版本：支持架构自适应测试、消费 `business-logic-review` 测试矩阵、UI + Unit/API 双轨测试、三档环境护栏、跨会话续测与复测模式、7 列底稿导出与上游精准回写。
