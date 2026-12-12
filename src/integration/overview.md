# 集成方式总览

> 太乙智启的集成开发文档按 **业务层 → 应用层 → 协议层** 三个维度组织，由浅入深。本篇是总导读，帮助你选择合适的集成路径与阅读顺序。

## 五个核心代码仓库

太乙智启的客户端与集成能力由五个开放仓库提供：

| 仓库 | 角色 | 面向的集成者 |
|------|------|-------------|
| **taiyiflow-jssdk** | 前端 JS SDK：在任意 Web 页面嵌入智能体对话窗口（iframe + postMessage） | Web 前端开发者 |
| **taiyiflow-cli** | Go 终端客户端：TUI、单次任务、本地工具、技能/MCP、定时任务、跨会话记忆与协同 Worker | 终端用户、开发者、运维与自动化工程师 |
| **taiyiflow-pythonsdk** | Python 服务端 SDK：`asyncio` 多会话、Hook、本地工具、MCP、执行恢复与 `DigitalWorker` | Python 后台、CLI、微服务与常驻 Worker 开发者 |
| **taiyiflow-javasdk** | Java 服务端 SDK：虚拟线程多会话、Hook、本地工具、MCP、`DigitalWorker` 与 Spring Boot Starter | Java 后台、微服务与数字员工开发者 |
| **taiyiflow-nodesdk** | Node.js 服务端 SDK（预览）：流式对话、多会话、本地工具、执行恢复、协同连接与 `DigitalWorker` | Node.js 后台服务与数字员工开发者 |

集成架构：

```mermaid
graph LR
    HOST["宿主 Web 页面"] -->|"引入 SDK"| JSSDK["taiyiflow-jssdk"]
    JSSDK -->|"iframe 加载"| CHATUI["智能体前端对话页"]
    CHATUI -->|"SSE / WebSocket / REST"| BACKEND["taiyiflow 后端平台"]
    JSSDK <-->|"postMessage 双向通信"| CHATUI
    TERMINAL["终端用户 / 自动化任务"] --> CLI["taiyiflow-cli"]
    CLI -->|"SSE / WebSocket / REST"| BACKEND
    PYAPP["Python 后台 / CLI / Worker"] --> PYSDK["taiyiflow-pythonsdk"]
    JAVAAPP["Java 后台 / 微服务 / Worker"] --> JAVASDK["taiyiflow-javasdk"]
    NODEAPP["Node.js 后台服务"] --> NODESDK["taiyiflow-nodesdk"]
    PYSDK -->|"WebSocket / SSE / REST"| BACKEND
    JAVASDK -->|"WebSocket / SSE / REST"| BACKEND
    NODESDK -->|"WebSocket / SSE / REST"| BACKEND
    BACKEND -.->|"可选协同任务"| CLI
    BACKEND -.->|"可选协同任务"| PYSDK
    BACKEND -.->|"可选协同任务"| JAVASDK
    BACKEND -.->|"可选协同任务"| NODESDK
```

- **JS SDK 不直接访问后端**：它把智能体前端对话页装进 iframe，与后端的所有流式通信由智能体前端承担；SDK 与智能体前端之间通过 `postMessage` 协作（工具调用、技能注入等）。
- **智能体前端是完整的智能体客户端**：对话、客户端工具执行、技能管理、MCP、语音通话、子任务协作，Web 与 Electron 桌面端双形态。
- **CLI 是独立终端客户端**：直接连接后端，把智能体工具调用落到当前工作目录、本地命令和本机环境；支持交互式 TUI、单次任务、技能/MCP、定时任务及常驻协同，不是 Python / Java SDK 的封装。
- **Python / Java / Node SDK 直接连接后端**：不经过智能体前端或 iframe；既可用 `TaiyiAgent` 主动发起多会话，也可用 `DigitalWorker` 接收平台任务。三者均提供 Hook、本地工具与 MCP、权限审批、执行控制和结果回报能力。
- **Node SDK 处于预览阶段**：功能已覆盖对话、本地工具、暂停与恢复、协同与数字员工，但尚未在真实平台完成联调，详见 [Node SDK（预览）](/integration/nodesdk)。
- **后端平台是唯一的能力中枢**：智能体推理、流程编排、会话与技能管理在服务端完成；SDK 不替代平台侧 LLM 编排，也不负责前端 UI。

## 三层文档地图

### 第一层 · 业务层（了解概念与选型）

| 文档 | 内容 |
|------|------|
| [集成核心概念](/integration/concepts) | 应用/智能服务/会话/运行/技能/工具等核心概念与租户模型 |
| 本篇 | 集成方式选型与文档地图 |

### 第二层 · 应用层（快速接入产品能力）

| 文档 | 内容 |
|------|------|
| [智能体应用](/user-guide/agent-apps) | 插件、应用提示词、技能与 MCP 策略的场景化组合，以及安装、切换与退出 |
| [CLI 使用指南](/user-guide/cli-guide) / [完整手册](https://snz1dp.github.io/taiyiflow-cli/) | 终端任务、TUI、本地工具、技能/MCP、安全审批、定时与协同执行 |
| [JS SDK 集成](/integration/jssdk) | 在 Web 页面嵌入对话助手：安装、初始化、工具注册、技能供应 |
| [Python SDK 外部文档](https://snz1dp.github.io/taiyiflow-pythonsdk/) | Python 3.11+ 异步多会话、Hook、工具/MCP、恢复、数字员工与 Worker CLI |
| [Java SDK 外部文档](https://snz1dp.github.io/taiyiflow-javasdk/) | Java 21+ 多会话、Hook、工具/MCP、数字员工、Spring Boot 与容器部署 |
| [Node SDK 外部文档](https://snz1dp.github.io/taiyiflow-nodesdk/)（预览） | Node.js 22+ 流式对话、多会话、本地工具、恢复、数字员工与部署；尚未在真实平台完成联调 |
| [智能体前端集成与二次开发](/integration/chatui) | 部署智能体前端、Electron 桌面端、白标定制扩展点 |
| [集成代码示例](/integration/examples) | cURL / Python / JavaScript / Java 示例及 SDK 快速开始 |

### 第三层 · 协议层（接口契约与协议细节）

| 文档 | 内容 |
|------|------|
| [认证与鉴权](/integration/authentication) | 凭据头、JWT、持久令牌 |
| [流式对话 API（SSE）](/integration/stream-api) | `POST /api/v1/run/{flow}/stream` 完整契约 |
| [WebSocket 接口](/integration/websocket-api) | 流式运行 WS、客户端协同 WS、语音对话 WS |
| [客户端工具协议](/integration/client-tool-protocol) | 工具下发事件与结果回调的完整闭环 |
| [技能注入机制](/integration/skill-injection) | 客户端技能包上送与服务端技能解析 |
| [REST API 参考](/integration/rest-api) | 全部服务端路由分类索引 |

## 按角色选择阅读路径

### 场景一：轻量调用或任意语言接入

只需要单次对话，或当前语言没有官方 SDK 时，推荐直接使用 **REST API（SSE 流式）**：

1. [集成核心概念](/integration/concepts) → 2. [认证与鉴权](/integration/authentication) → 3. [流式对话 API](/integration/stream-api) → 4. [集成代码示例](/integration/examples)

如需自行实现本地工具回调，追加阅读 [客户端工具协议](/integration/client-tool-protocol)。

### 场景二：使用服务端 SDK 主动调用或构建数字员工

推荐对应语言的**服务端 SDK**，避免重复实现流事件解析、多会话管理、工具回报、权限审批和断线恢复：

| 需求 | 选择 | 阅读路径 |
|------|------|----------|
| Python 3.11+、异步任务、CLI、微服务 | [Python SDK 外部文档](https://snz1dp.github.io/taiyiflow-pythonsdk/) | 快速开始 → Hook 与工具 → DigitalWorker / Worker CLI |
| Java 21+ 运行时、Spring Boot、企业后台 | [Java SDK 外部文档](https://snz1dp.github.io/taiyiflow-javasdk/) | 快速开始 → Agent 与会话 → DigitalWorker / Spring Boot |
| Node.js 22+ 后台服务 | [Node SDK 外部文档](https://snz1dp.github.io/taiyiflow-nodesdk/)（预览，先读[导览](/integration/nodesdk)） | 快速开始 → 智能体与会话 → 数字员工 |

只需要主动对话时使用 `TaiyiAgent`；需要平台反向下发任务时，再启用协同连接或使用 `DigitalWorker`。本地工具、Shell、浏览器等高权限能力默认应按最小权限显式开启。

:::tip 协同主体与 SDK 的关系
Python SDK、Java SDK 和 Node SDK 的 `DigitalWorker` 可以以**后台数字助理**（`assistant`）或**智能体机器人**（`agentbot`）的协同主体身份上线，接收平台派发的待办任务、发送通知、读写通知策略。主体身份由接入凭证决定：API Key / JWT 默认以 `agentbot` 上线，叠加 tyac- 主体凭证可以 `assistant` 或 `agentbot` 身份上线。详见[协同主体的定义](/user-guide/collaboration/principles)与[协同主体的管理与使用](/user-guide/collaboration/manage-principals)。
:::

### 场景三：终端任务、研发排障与本地自动化

推荐 **taiyiflow-cli**。它适合直接在当前项目中读写文件、搜索代码、执行受控命令，也可通过浏览器扩展、MCP、定时任务和协同 Worker 扩展自动化能力：

1. [安装与部署](/getting-started/installation) → 2. [CLI 使用指南](/user-guide/cli-guide) → 3. [CLI 完整手册](https://snz1dp.github.io/taiyiflow-cli/)

只需要终端对话时无需配置 Worker；需要接收其他设备或平台下发的任务时，再启用协同与 `daemon` 常驻托管。

### 场景四：Web 页面嵌入对话窗口

推荐 **JS SDK**，阅读路径：

1. [JS SDK 集成](/integration/jssdk) → 2. [技能注入机制](/integration/skill-injection) → 3. [客户端工具协议](/integration/client-tool-protocol)

### 场景五：私有化部署完整智能体前端 / Electron 桌面端

推荐 **智能体前端**，阅读路径：

1. [智能体前端集成与二次开发](/integration/chatui) → 2. [认证与鉴权](/integration/authentication) → 3. [客户端工具协议](/integration/client-tool-protocol)

### 场景六：深度二次开发 / 贡献代码

阅读 [智能体前端集成与二次开发](/integration/chatui)、对应 SDK 外部文档与协议层各篇，获取源码授权后配合仓库内文档深入。

## 集成流程概览

```mermaid
graph LR
    A["获取访问凭据"] --> B["选择集成方式"]
    B --> C["发起对话请求"]
    C --> D["消费流式响应"]
    D --> E["处理工具回调"]
    E --> F["注入技能扩展行为"]
```

## 下一步

- 初次接触：先读[集成核心概念](/integration/concepts)
- 直接动手：跳到[集成代码示例](/integration/examples)
