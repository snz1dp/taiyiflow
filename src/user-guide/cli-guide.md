# CLI 命令行工具使用指南

> 本篇介绍太乙智启 CLI 的安装、登录、任务执行和常用扩展能力。完整参数与高级配置请查阅 [CLI 官方手册](https://snz1dp.github.io/taiyiflow-cli/)。

## 简介

太乙智启 CLI 是使用 Go 编写的本地智能体客户端，直连太乙智启后端流式接口，把工具调用落到当前工作目录、本地命令和本机环境。

核心能力：

- 单入口任务：交互式 TUI 与 `task` 单次任务，支持 `agent` / `ask` / `plan` 三种模式
- 本地工具链：文件读写、搜索、Shell、后台任务与子智能体
- 技能与 MCP：本地技能发现、远程技能安装、MCP 服务器管理
- 执行控制：会话续接、检查点恢复和远程执行只读观察
- 自动化：定时任务、跨会话记忆、浏览器与桌面自动化
- 常驻协同：Worker 接收协同任务，macOS / Linux 守护进程托管

## 安装

CLI 支持 macOS、Linux 和 Windows；守护进程托管仅支持 macOS / Linux。

### 使用桌面客户端内置 CLI

桌面客户端已包含 CLI：

- macOS：`TaiyiAgent.app/Contents/bin/taiyiflow-cli`
- Windows / Linux：安装目录下 `bin/taiyiflow-cli`

### 独立安装

从发布渠道获取对应平台的二进制，放入 `PATH` 目录并赋予可执行权限。本文示例假设 `taiyiflow-cli` 已加入 `PATH`；使用桌面端内置二进制时，请替换为完整路径。

```bash
taiyiflow-cli version
taiyiflow-cli about
```

也可以从源码构建：

```bash
git clone https://github.com/snz1dp/taiyiflow-cli.git
cd taiyiflow-cli
go build -o taiyiflow-cli .
./taiyiflow-cli version
```

安装、发布构建与升级详见[构建、升级与自检](https://snz1dp.github.io/taiyiflow-cli/build-upgrade)。

## 登录

```bash
# 打开登录表单
taiyiflow-cli login

# 终端显示二维码并等待扫码
taiyiflow-cli login qr

# 查看登录状态
taiyiflow-cli login status

# 退出并清除本地登录态
taiyiflow-cli login logout
```

CLI 与桌面端共用认证体系。访问令牌和持久令牌加密保存在本地配置中；长时间闲置后的首次请求会优先使用持久令牌自动续期，续期失败时才需要重新登录。

## 选择智能体

```bash
# 列出当前账号可用的智能体
taiyiflow-cli agents

# 查看或设置默认智能体
taiyiflow-cli agents current
taiyiflow-cli agents use 太乙智启
```

未显式设置时，首次启动会自动选择默认智能体。

## 发起任务

### 交互式 TUI

```bash
taiyiflow-cli
```

直接输入文字即可对话。常用斜杠命令：

| 命令 | 说明 |
|------|------|
| `/ask`、`/plan`、`/agent` | 切换问答、规划或执行模式 |
| `/skills` | 管理本地与远程技能 |
| `/config` | 打开配置弹窗 |
| `/permissions` | 管理审批模式与权限规则 |
| `/tasks` | 管理后台任务 |
| `/memory` | 查看或整合跨会话记忆 |
| `/help` | 查看全部斜杠命令 |
| `/exit` | 退出交互模式 |

完整交互说明见[交互模式（TUI）](https://snz1dp.github.io/taiyiflow-cli/tui)。

### 单次任务

```bash
# 在当前目录执行任务
taiyiflow-cli task "统计当前目录下的 Go 文件，并列出最大的 5 个文件"

# 指定智能体与规划模式
taiyiflow-cli task --agent 太乙智启 --mode plan "设计日志模块"

# 上传本地文件作为输入
taiyiflow-cli task --file ./error.log "分析这份日志的报错原因"

# 新建会话或继续当前会话
taiyiflow-cli task --new "开始一个新话题"
taiyiflow-cli task --continue "继续刚才的分析"
```

### 恢复与观察执行

```bash
# 从当前会话的可恢复检查点继续，不重复发送用户输入
taiyiflow-cli task --resume

# 只读观察当前会话的远程执行，不执行本地工具
taiyiflow-cli task --attach
```

`--resume` 与 `--attach` 不接受新的任务输入或文件，也不能与 `--new` 组合。完整参数约束见[命令参考](https://snz1dp.github.io/taiyiflow-cli/commands)。

## 本地工具与安全审批

CLI 默认在变更类工具执行前请求确认。安全控制由审批模式、权限规则、Shell 沙盒和外部资源访问策略叠加组成。

### 审批模式

| 取值 | 行为 |
|------|------|
| `confirm`（默认） | 变更类工具执行前确认 |
| `readonly` | 拒绝变更类工具，仅允许只读操作 |
| `auto` | 自动执行变更类工具，不弹出确认 |

```bash
taiyiflow-cli config set approval_mode confirm
```

### 工作目录外资源

```bash
# 默认：访问工作目录外资源前确认
taiyiflow-cli config set external_resource_access_policy confirm

# 拒绝访问工作目录外资源
taiyiflow-cli config set external_resource_access_policy deny

# 仅对当前任务临时覆盖
taiyiflow-cli task --external-resource-access-policy confirm "读取参考文件并整理差异"
```

### Shell 沙盒

macOS 使用 `sandbox-exec`，Linux 使用 `bubblewrap`。安全要求较高的环境建议强制启用：

```bash
taiyiflow-cli config set shell_sandbox_mode enforce
```

`auto` 在沙盒工具不可用时会回退为无沙盒执行；`enforce` 则宁可报错也不直接执行。Windows 没有操作系统级 Shell 沙盒，仍受审批和危险命令守卫约束。

:::warning 高权限配置
`approval_mode=auto`、`write_confirmation_policy=direct` 和 `external_resource_access_policy=allow` 会降低人工确认或访问限制。只应在明确可信、已隔离的任务环境中使用。
:::

完整权限规则与判定顺序见[安全与权限](https://snz1dp.github.io/taiyiflow-cli/security)。

## 技能与 MCP

### 技能管理

```bash
taiyiflow-cli skills list
taiyiflow-cli skills view <名称>
taiyiflow-cli skills search <关键词>
taiyiflow-cli skills install <名称或ID>
taiyiflow-cli skills update <名称或ID>
taiyiflow-cli skills remove <名称或ID>
taiyiflow-cli skills enable <名称>
taiyiflow-cli skills disable <名称>
```

工作区技能位于 `.snz1dp/skills/`，用户级技能位于 `~/.snz1dp/skills/`。更多目录优先级与后端技能同步命令见[技能手册](https://snz1dp.github.io/taiyiflow-cli/skills)。

### MCP 管理

```bash
# 查看当前智能体的 MCP 服务器
taiyiflow-cli mcp list

# 添加 Streamable HTTP 服务
taiyiflow-cli mcp add --name order-service --url https://mcp.example.com/mcp --type streamable_http

# 添加本地 stdio 服务
taiyiflow-cli mcp add --name local-tool --url "stdio://npx -y @some/mcp-server" --type stdio

# 本地启用或禁用
taiyiflow-cli mcp enable <服务器ID>
taiyiflow-cli mcp disable <服务器ID>
```

本地启停配置与桌面端共享。传输类型、工具级开关和身份传递见 [MCP 手册](https://snz1dp.github.io/taiyiflow-cli/mcp)。

## 定时任务与跨会话记忆

```bash
# 每天 09:00 执行的任务示例（Cron 表达式按 5 段格式）
taiyiflow-cli schedule create --name "每日构建" --cron "0 9 * * *" \
  --prompt "执行项目构建并报告结果"

taiyiflow-cli schedule list
taiyiflow-cli schedule runs <任务ID>

# 查看跨会话记忆
taiyiflow-cli memory status
taiyiflow-cli memory list limit=20

# 预览记忆整合，不实际执行
taiyiflow-cli memory trigger hours=6 sessions=3 execute=off
```

定时任务由服务端调度，到点后向关联客户端发起执行。客户端在线时立即执行；客户端离线时，本次执行进入排队，客户端在 1 小时内上线就会补投执行，超过 1 小时仍未上线，或同一任务已经触发了新一轮，这一条执行记录标记为失败并注明原因。长时间离线时可由 Worker 常驻接收。

## 协同 Worker 与守护进程

只需要主动对话或单次任务时，无需启动 Worker。需要让其他设备或平台向本机派发任务时，再启用常驻协同：

```bash
# 前台运行 Worker
taiyiflow-cli worker

# macOS / Linux：安装并启动守护进程
taiyiflow-cli daemon install
taiyiflow-cli daemon status

# 停止、启动或卸载
taiyiflow-cli daemon stop
taiyiflow-cli daemon start
taiyiflow-cli daemon uninstall

# 查询协同任务与在线客户端
taiyiflow-cli collaboration list
taiyiflow-cli collaboration online
```

macOS 使用 launchd，Linux 使用 systemd；Windows 暂不支持 `daemon` 安装。详见[协同与常驻执行](https://snz1dp.github.io/taiyiflow-cli/collaboration)。

## 浏览器扩展

```bash
taiyiflow-cli browser install
```

该命令安装 Native Messaging host；如果工作区没有扩展源码，会自动抽取 CLI 内置的可加载扩展。随后在浏览器中加载扩展即可使用 `chrome_session` 模式。浏览器与桌面自动化有独立权限设置，详见[浏览器与桌面自动化](https://snz1dp.github.io/taiyiflow-cli/browser-computer)。

## 常用配置

```bash
taiyiflow-cli config show
taiyiflow-cli config path
taiyiflow-cli config set <配置项> <值>
taiyiflow-cli config unset <配置项>
```

| 配置项 | 说明 |
|--------|------|
| `backend_base_url` | 后端服务地址 |
| `approval_mode` | 全局工具审批模式 |
| `external_resource_access_policy` | 工作目录外资源访问策略 |
| `shell_sandbox_mode` | Shell 沙盒模式 |
| `write_confirmation_policy` | 文件写入审查策略 |
| `agent_auto_loop_max_rounds` | 单次请求内智能体自动续跑上限，`0` 为禁用 |
| `cross_session_memory_enabled` | 跨会话记忆总开关 |
| `audit_enabled` | 工具调用审计日志开关 |

完整配置项与默认值见[配置参考](https://snz1dp.github.io/taiyiflow-cli/configuration)。

## 自检、升级与版本

```bash
# 检查配置、后端连接、本地工具链、浏览器与技能目录
taiyiflow-cli doctor

# 检查并更新 CLI
taiyiflow-cli upgrade

# 查看版本与构建信息
taiyiflow-cli version
taiyiflow-cli about
```

遇到连接、权限或工具链问题时，先保存 `doctor` 输出，再按[常见问题](/user-guide/faq)或外部手册排查。
