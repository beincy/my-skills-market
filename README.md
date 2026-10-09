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

### skuuhui — 规范驱动开发 (Storm & Plan)

> 在动手写代码之前，先观察设计 (Storm)，再执行蓝图 (Plan)。

**安装：**
```bash
/plugin install skuuhui@my-skills-market
```

**使用：**
- `/skuuhui:require <任务描述>`：进入需求澄清助手模式，理清模糊想法，多方案对比。
- `/skuuhui:plan <需求内容>`：根据确认的设计，生成规范的 `task.md` 任务清单。

**包含模块：**
- 需求澄清与方案对比 (Require)
- 严格结构化的任务流水线 (Plan)
- 自动熔断机制：信息不足时拒绝生成并提示澄清
- 验收检查清单 (Checklist)

---

### ai-native-coder — AI 原生编程范式

> 强制执行面向 LLM 优化的编码规则，摒弃人类中心的编码习惯。

**安装：**
```bash
/plugin install ai-native-coder@my-skills-market
```

**核心规则：**
- 单文件特性绝对隔离，禁止共享依赖（反 DRY）
- 禁止 OOP，采用扁平过程式流
- Schema 驱动，Token 优化的数据结构
- 无状态逻辑，基础设施由外部注入
- 重写而非补丁的迭代工作流

---

### cross-cli-collab — 跨命令行智能体协作

> tell 技能的超集：不只解决"怎么发"，还解决"要不要发、发给谁、发什么"。

**安装：**
```bash
/plugin install cross-cli-collab@my-skills-market
```

**使用：**
交代任务时带上协作意图（如"协作完成"、"分给 codex 分析"、"交给 grok 实现"、"多 agent 并行"），自动按任务类型路由分发：

| 智能体 | 擅长 |
|---|---|
| Codex | 分析类、复杂类、深度思考、难题、bug、方案探索 |
| Grok | 中高级开发、功能实现、架构/方案分析、粗目标自主研发 |
| Antigravity | 中低级任务、文档、大批量修改、实际执行 |
| Claude Code | 短小精准、快速完成的杂活 |

**核心规则：**
- 无协作意图默认自己完成；点名智能体优先于路由表
- 分发前检查目标 `agent_state`，繁忙不打扰
- 排除当前会话自身；路由可降级，全部不可用则自己做

---

## 本地开发测试

```bash
# 在项目根目录执行
claude plugin validate .

# 本地添加测试
/plugin marketplace add ./
```

## 安装插件命令
```bash
npx skills add https://github.com/beincy/my-skills-market --skill ai-native-coder-zh
npx skills add https://github.com/beincy/my-skills-market --skill cross-cli-collab
```
