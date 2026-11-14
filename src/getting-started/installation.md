# 安装与部署

> 这篇文档介绍太乙智启各组件的安装方式，帮你选择最适合自己的使用路径。

## 选择你的使用方式

| 方式 | 适合人群 | 难度 |
|------|----------|------|
| 桌面客户端 | 普通用户、开发者 | ⭐ 简单 |
| CLI 命令行 | 终端爱好者、开发者 | ⭐⭐ 中等 |

---

## 方式一：桌面客户端（推荐新手）

桌面客户端内置了 CLI 工具、Python 3.12 和 Node 22 运行时，开箱即用。

### 下载

从[软件下载](https://snz1.cn/taiyi/bundles/)下载对应平台的安装包：

| 平台 | 格式 | 说明 |
|------|------|------|
| macOS | `.dmg` / `.zip` | 支持 Intel（x64）和 Apple Silicon（arm64） |
| Windows | `.exe`（NSIS） | 支持 x64 和 arm64 |
| Linux | `.deb` / `.rpm` | 支持 x64 和 arm64 |

### 安装后

1. 打开太乙智启应用
2. 使用账号登录（或扫码登录）
3. 开始对话

:::tip
桌面客户端安装后，CLI 工具位于：
- macOS：`TaiyiAgent.app/Contents/bin/taiyiflow-cli`
- Windows / Linux：安装目录下 `bin/taiyiflow-cli`
:::

---

## 方式二：CLI 命令行工具

CLI 是面向终端的智能体客户端，使用 Go 编写，提供 TUI（终端用户界面）交互，支持本地工具、技能/MCP、定时任务和协同 Worker。完整安装说明见 [CLI 官方手册](https://snz1dp.github.io/taiyiflow-cli/getting-started)。

### 获取 CLI

**方式 A：从桌面客户端获取**

桌面客户端已内置 CLI，直接使用即可。

**方式 B：独立下载**

从[软件下载](https://snz1.cn/taiyi/bundles/)下载对应平台的 `taiyiflow-cli` 可执行文件。

### 登录

```bash
# 账号密码登录（进入 TUI 登录表单）
./taiyiflow-cli login

# 扫码登录（终端显示二维码）
./taiyiflow-cli login qr

# 查看登录状态
./taiyiflow-cli login status
```

### 开始使用

```bash
# 查看并选择默认智能体
./taiyiflow-cli agents
./taiyiflow-cli agents use 太乙智启

# 进入交互式 TUI
./taiyiflow-cli

# 单次任务模式
./taiyiflow-cli task "帮我整理当前目录下的 README"

# 检查后端连接与本地工具链
./taiyiflow-cli doctor
```

更多任务参数、安全审批与常驻协同见 [CLI 使用指南](/user-guide/cli-guide)。

---

## 下一步

安装完成后，进入 [第一次对话](/getting-started/first-conversation) 体验完整流程。
