# Output Template: 7-Column Failed-Only QA Test Draft

## 1. Exact Header Specification

ALWAYS use these exact 7 column names (in order):

1. `序号` — Sequential number (`1, 2, 3...` or preserved case ID)
2. `应用形态` — Actual surface or verification layer tested, adapted to the project (e.g., `web管理端` / `移动端H5` / `客户端H5` / `微信小程序` / `原生App` / `后端接口/单元测试` / `数据库迁移` / `定时任务`)
3. `测试模块` — Page or sub-module name, optionally tagged with upstream trace IDs when consuming `{topic}测试矩阵.md` (e.g., `订单列表（S07/T14）`, `任务中心`)
4. `底稿类型` — Defect category (`bug` / `优化建议` / `阻塞`)
5. `测试内容(步骤+预期结果+实际结果，一句话解释清楚在哪里的出现了什么问题，预期应该是怎么样，实际是什么样子）` — Single clear sentence covering location, action, expected behavior, and actual defect
6. `测试截图` — Verified screenshot path for `[UI]` defects, or verbatim execution log / scratch test report path for `[Unit/API]` / DB migration defects; clickable `file:///` link in Markdown, relative or artifact path in TSV
7. `测试状态(通过/不通过)` — `不通过` (default output filters exclusively to `不通过` rows)

---

## 2. One-Sentence `测试内容` Writing Guide

Write `测试内容` as one fluent, information-dense sentence rather than multi-line fragments.

**Good examples:**
- `在「订单列表」高级筛选抽屉中勾选状态「待结算」并点击应用筛选时，预期应筛出对应待结算订单（与顶部统计卡片口径一致），实际前端传参 status=待结算 与后端枚举 PENDING_SETTLE 不匹配导致列表返回 0 条。`
- `在「批量结算接口」通过单元测试对明细标签为空的记录执行批量计算（T22）时，预期应跳过空字段或正常计算，实际 SettlementServiceImpl 第 382 行调用 Set.of(...).contains(null) 抛出 NullPointerException 导致整批任务 500 失败。`
- `在「会员续费」对未到期有效记录执行提前续费后，预期原记录状态应展示为「已覆盖/到期」并与到期下钻口径一致，实际原记录操作按钮虽已隐藏但列表状态标签仍错误显示为绿色「有效」。`

**Avoid:**
- Splitting into fragmented bullet lists or omitting where it happened / what was expected / what actually occurred.
- Citing unverified guesses instead of actual observed behavior.

---

## 3. Deliverable Template

### Summary Block (Placed Above Table)

Save each module's QA draft file by default to `{project-root}/business-docs/测试底稿/{module}-测试底稿.md` (creating `business-docs/测试底稿/` if needed, honoring any user-specified destination). Keep upstream links relative (e.g., `../业务梳理/{topic}业务梳理.md`).

```markdown
## 测试摘要
- **测试范围**：<应用形态列表> — <模块名称>（测试环境：<URL> | 环境模式：`local-qa` / `staging-canary` / `prod-readonly` | 测试库：<DB 或 N/A>）
- **上游依据**：[业务梳理](<path-or-无>) · [测试矩阵](<path-or-无>)
- **矩阵覆盖率**：P0 `<a/A>` · P1 `<b/B>` · P2 `<c/C>`（验证分布：UI `<u_cnt>` 项 · Unit/API `<unit_cnt>` 项 · 线上只读跳过 `<skip_cnt>` 项；新坑反哺矩阵 `<new_cnt>` 条）
- **复测统计**（仅复测模式填写）：本轮复测 `<r_cnt>` 项，关闭修复 `<fixed_cnt>` 项，仍未通过 `<remain_cnt>` 项
- **执行统计**：共实操检查 X 项，通过 Y 项，**不通过 Z 项**（另有阻塞 W 项，若无则省略）。下表仅筛选列出「不通过」问题。
```

### Markdown Table (In Artifact & Chat)

```markdown
| 序号 | 应用形态 | 测试模块 | 底稿类型 | 测试内容(步骤+预期结果+实际结果，一句话解释清楚在哪里的出现了什么问题，预期应该是怎么样，实际是什么样子） | 测试截图 | 测试状态(通过/不通过) |
|---|---|---|---|---|---|---|
| 1 | web管理端 | <模块（S01/T01）> | bug | 在「<页面/弹窗>」执行<操作>时出现<问题>，预期<应该怎样>，实际<实际表现与接口/数据结果>。 | [final_step_N.png](./screenshots/final_step_N.png) | 不通过 |
```

### Excel-Ready TSV Block (In Artifact & Chat)

````markdown
```tsv
序号	应用形态	测试模块	底稿类型	测试内容(步骤+预期结果+实际结果，一句话解释清楚在哪里的出现了什么问题，预期应该是怎么样，实际是什么样子）	测试截图	测试状态(通过/不通过)
1	web管理端	<模块（S01/T01）>	bug	在「<页面/弹窗>」执行<操作>时出现<问题>，预期<应该怎样>，实际<实际表现与接口/数据结果>。	./screenshots/final_step_N.png	不通过
```
````

### Next-Step Prompt (At End of Chat Reply)

Briefly highlight the top 1–3 high-severity defects, confirm whether upstream `{topic}测试矩阵.md` and `{topic}业务梳理.md` were updated (if present), and ask which module or surface the user wants to test next.
