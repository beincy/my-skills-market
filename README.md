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

[skuuhui](plugins/skuuhui/skills/skuuhui/SKILL.md) 根据请求和已有上下文选择阶段。已有设计或任务清单时可以直接从对应阶段开始。

| 阶段 | 请求示例 | 行为 |
| --- | --- | --- |
| 需求澄清 | 帮我梳理权限管理需求，比较几种方案 | 每轮问一个关键问题，给出方案和建议，等待确认 |
| 任务规划 | 把刚确认的方案拆成 task.md | 列出任务、依赖和验收标准，默认在回复中展示 |
| 执行与验收 | 按已确认的 task.md 执行 T01 并验证 | 按依赖实施，报告检查结果和剩余事项 |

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

## 本地开发测试

```bash
# 在项目根目录执行
claude plugin validate .

# 本地添加测试
/plugin marketplace add ./
```
