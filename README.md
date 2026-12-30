# my-skills-market

个人 Claude Code 插件市场，基于官方 `/plugin` 命令体系。

## 添加市场

```bash
/plugin marketplace add beincy/my-skills-market
```

## 查看可用插件

```bash
/plugin list
```

## 安装插件

```bash
/plugin install <plugin-name>@my-skills-market
/plugin install <plugin-name>@my-skills-market --scope project
```

## 更新市场

```bash
/plugin marketplace update
```

---

## 插件列表

### skuuhui — 规范驱动开发

[skuuhui](plugins/skuuhui/skills/skuuhui/SKILL.md) 支持 `require` 精简问答。明确指定后，本次对话的回答和提问都沿用该方式，直到取消或切换。重要补充只列简表，追问后再展开。代码、交付物和工作流程不受影响。

独立安装后可用 `/skuuhui require 这个接口需要鉴权吗？`，通过插件安装后可用 `/skuuhui:skuuhui require 这个接口需要鉴权吗？`。

开发任务可直接从已有设计或任务清单开始。

| 阶段 | 请求示例 | 行为 |
| --- | --- | --- |
| 需求澄清 | 帮我梳理权限管理需求，比较几种方案 | 按需比较方案，只澄清影响结论的问题 |
| 任务规划 | 为订单批量导出生成计划 | 明确目标与建议验收标准，给出建议工作范围和分步计划，按来源记录边界与规则 |
| 执行与验收 | 按已确认的计划文件执行并验证 | 对照项目核实计划，自主执行和解决阻塞，简报执行结果与计划验收结果 |

生成计划时优先使用用户指定的路径，其次沿用项目默认计划目录。没有目录约定时保存到 `docs/plan/<任务需求>.md`，例如 `docs/plan/订单批量导出.md`。

#### 独立安装

在本仓库根目录运行以下命令。

```bash
npx skills add . --skill skuuhui
```

在 Claude Code 中使用 `/skuuhui 帮我梳理权限管理需求`。

#### 通过 Claude Code 插件安装

```text
/plugin install skuuhui@my-skills-market
/skuuhui:skuuhui 帮我梳理权限管理需求
```

从 1.x 升级到 2.0 后，原来的 `/skuuhui:require` 和 `/skuuhui:plan` 已移除。使用同一个技能入口，在请求中说明要澄清需求、生成计划或执行任务。

---

### hc — Herdr Core 终端与 Agent 管理

[hc](plugins/hc/skills/hc/SKILL.md) 使用本机 `hc --skill` 手册，支持管理持久终端、派发任务、接收回报和订阅事件。需要已安装 Herdr Core 且能在命令行运行 `hc`。

在仓库根目录运行以下命令，为 Codex 全局安装。

```bash
npx skills add . --skill hc -a codex -g
```

---

### orchestrate — hc Agent 终端调度

[orchestrate](plugins/orchestrate/skills/orchestrate/SKILL.md) 配合 [hc](plugins/hc/skills/hc/SKILL.md) 在同一 Herdr Core 会话中按负载调度 hc Agent 终端。遇到专业问题或需求不清时，调度者可先咨询，再向用户确认关键取舍。执行方准确理解需求且明确无异议后才正式开工。调度者通过主动回报和追问验收，不直接查看代码或改动。默认每个模型最多并发 2 个任务，总并发超过 5 个需用户确认。

在仓库根目录安装两个技能，并在 hc 管理的终端内使用。

```bash
npx skills add . --skill hc orchestrate -a codex -g
```

示例请求：`$orchestrate 按计划实现订单导出，将可独立执行的测试交给其他 hc Agent 终端，完成后汇总验收结果。`

---

### call-advisor — 顾问咨询

[call-advisor](plugins/call-advisor/skills/call-advisor/SKILL.md) 配合 [hc](plugins/hc/skills/hc/SKILL.md) 异步征求专业建议。主任务默认继续推进，也可由子 Agent 代询。尽量在 5 轮内解决，10 轮后仍未解决则记录到当前目录的 `advisor-back.md` 并告知用户。

在仓库根目录安装，并在 hc 管理的终端内使用。

```bash
npx skills add . --skill hc call-advisor -a codex -g
```

示例请求：`$call-advisor 登录超时修复后又复现了，请咨询顾问分析原因，同时继续排查日志。`

---

## 本地开发测试

```bash
# 在项目根目录执行
claude plugin validate .

# 本地添加测试
/plugin marketplace add ./
```
