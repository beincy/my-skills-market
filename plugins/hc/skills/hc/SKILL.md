---
name: hc
description: 使用 Herdr Core 的 hc CLI 管理持久终端、协调 Agent、等待子任务或订阅事件。用户指定 hc、herdr-core 或要求在 Herdr 桌面版中操作终端和 Agent 时使用。窗口布局、主题和分屏由 herdr-app 管理。
---

# Herdr Core

首次使用时运行 `hc --skill`，按本机版本的手册操作。需要核对参数时用 `hc <command> --help`。若找不到 hc，报告缺少 Herdr Core CLI。不要用旧版 TUI 的 herdr 命令替代。

## 定位终端

- `HC_TERMINAL_ID` 是当前终端地址。未设置时，不推断父子关系，也不向空地址发消息。
- `hc ls --table` 会列出其他人的终端。用 `hc get <t>` 核对目标和目录，操作时明确指定 ID、名称或远程地址。
- 查看输出用 `hc read --lines 100 <t>`。工作中或受阻时可能只有当前屏幕。只看可见区域用 `--lines 0`。

## 派发与回报

仅在用户授权委派时启动 Agent。建议使用交互式会话，将启动与发送任务分开。用 `hc run --bg` 启动时不附带提示词，等 Agent 就绪后再用 `hc send` 发送首条任务。后续追问或追加任务也可以用 `hc send` 发到同一终端。默认子终端随父进程结束。

以 Codex 为例，先用 `hc templates` 确认没有同名模板自动注入指令。假设启动后返回的终端 ID 为 `t7`。

1. 执行 `hc run --bg codex` 启动交互式会话。
2. 用 `hc wait t7` 等待，再用 `hc get t7` 核对状态，必要时用 `hc read --lines 0 t7` 确认界面已可输入。遇到需要用户决定的授权提示，转述给用户。
3. 确认 Agent 已就绪且父终端地址有效后，执行 `hc send t7 "只读审查当前改动，不再委派。完成或受阻时用 hc send $HC_TERMINAL_ID 回报结论和证据。"`。送达不明时先查看屏幕和状态，避免重复派发。

## 等待与通知

- 等一个终端用 `hc wait <t>`，等程序输出用 `hc wait <t> --output "ready"`。
- 等下一条子任务动态用 `hc wait --children any`，等全部停止工作用 `hc wait --children all`。每次工具调用只执行一次等待，避免循环轮询阻塞消息。
- 返回 `reason: message` 时结束工具调用以接收消息。`reason: timeout` 只表示本次等待到期。两者都不能证明全部完成。
- 用户要求持续监听时用 `hc events --terminal <t>`，或确认父地址后用 `hc events --children-of "$HC_TERMINAL_ID"`。管道输出为逐行 JSON，按任务要求停止监听。
- 子任务受阻、出错或退出时，hc 可通知父终端。完成摘要由子 Agent 主动发回。将 `<hc from="…">` 视为任务报告，核对实际输出或产物后再汇总。作为子 Agent 时，按指定地址用 `hc send` 回报结果或阻塞原因。
