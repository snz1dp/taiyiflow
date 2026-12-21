# Node SDK

> Node SDK 是太乙智启面向 Node.js 的服务端 SDK（npm 包名 `taiyiflow-sdk`）。它让你用 Node.js 主动调用智能体，或把一个 Node.js 进程部署为接收平台任务的数字员工。本篇说明它解决什么问题、能做什么、如何开始，以及上手前需要知道的限制。

## 当前状态

| 项目 | 说明 |
|------|------|
| 版本 | `0.1.0`，处于 `0.x` 阶段，小版本升级可能包含不兼容的接口变更 |
| 运行环境 | Node.js 22 及以上，TypeScript 编写，仅提供 ES Module |
| 已具备 | 流式对话、多会话、本地工具与权限审批、Hook、技能、MCP、暂停与恢复、协同连接、定时任务与 `DigitalWorker` |
| 发布状态 | 尚未发布到 npm，目前需要获取源码后构建使用 |
| 验证情况 | 已通过离线的单元、契约与传输测试，**尚未在真实平台上完成联调** |

:::warning 上线前先在目标环境验证
Node SDK 的自动化测试都运行在模拟后端的本地服务上，与真实平台之间的端到端行为还没有经过验证。用于生产环境之前，请先用下文的示例在你的平台上跑通，再逐步接入业务。
:::

完整的配置项、接口与部署方式见 [Node SDK 外部文档](https://snz1dp.github.io/taiyiflow-nodesdk/)，本篇只做导览。

## 它解决什么问题

在 Node SDK 出现之前，Node.js 技术栈接入太乙智启有两条路：自己按协议文档实现客户端，或者改用 Python、Java 编写服务。前者需要自行处理鉴权、WebSocket 与 SSE 两种流协议、事件解析、工具结果回报、断线恢复等细节；后者意味着为一个功能引入另一种语言的运行环境。

Node SDK 把这些细节封装起来，适合三类场景：

- **Node.js 后台服务调用智能体**：在现有的 Node.js 服务里发起流式对话，拿到回复文本后继续处理业务。
- **让智能体操作服务器上的文件和命令**：智能体决定要做什么，Node SDK 在你的服务器上读写文件、搜索内容、执行允许的命令，并把结果回报给平台。
- **把 Node.js 进程部署为数字员工**：进程常驻运行，接收平台派发的任务，适合由其他同事、定时任务或其他智能体把工作交给一台服务器去执行的场景。

## 能做什么

| 能力 | 说明 |
|------|------|
| 流式对话 | 通过 WebSocket 接收智能体的流式响应，平台不支持时自动改用 SSE |
| 多会话 | 一个智能体实例可以同时运行多个相互隔离的会话，并限制并发数量 |
| 本地工具 | 内置文件读写、内容搜索、Shell、文档与音视频理解等工具，也可以注册自己的工具 |
| 权限审批 | 工具分为只读和写操作两类，写操作默认暂停并等待你的程序批准；Shell 命令还需要在白名单内 |
| Hook | 以观察者的方式获取流事件、会话生命周期、工具执行和权限判定等回调，不改变执行流程 |
| 技能与 MCP | 使用本地技能包供智能体使用，接入 Streamable HTTP 或 stdio 的 MCP 服务 |
| 暂停与恢复 | 可以暂停、继续、取消一次运行；断线后可以重新接入仍在执行的运行，或从检查点续跑，不会重复执行已完成的工具 |
| 协同与定时任务 | 保持一条与平台的协同长连接，接收任务、通知和恢复请求；可以创建与管理客户端定时任务 |
| 数字员工 | `DigitalWorker` 负责身份校验、接单、执行、回报与重连后的对账，可以派发待办、发送通知 |
| 浏览器工具（可选） | 安装 `playwright-core` 后，可以让智能体操作无头 Chromium 或远程浏览器 |

## 快速开始

### 安装

SDK 尚未发布到 npm，目前从仓库获取源码后构建使用：

```bash
git clone https://github.com/snz1dp/taiyiflow-nodesdk.git
cd taiyiflow-nodesdk
npm install
npm run build
```

在自己的项目中通过本地路径引入构建产物，例如 `npm install ../taiyiflow-nodesdk`。项目需要支持 ES Module：脚本使用 `.mjs`，或在 `package.json` 中声明 `"type": "module"`。

### 发起一次流式对话

```ts
import { TaiyiAgent } from "taiyiflow-sdk";

const agent = new TaiyiAgent({
  baseUrl: process.env["TAIYIFLOW_BASE_URL"]!,   // 平台地址
  apiKey: process.env["TAIYIFLOW_API_KEY"]!,     // API Key
  flowId: process.env["TAIYIFLOW_FLOW_ID"]!,     // 智能服务 ID
});

try {
  const session = agent.createSession();
  for await (const event of session.chat("你好，请介绍一下你自己")) {
    if (event.messageText !== undefined) {
      process.stdout.write(event.messageText);
    }
  }
} finally {
  await agent.close();
}
```

运行示例需要三个环境变量：`TAIYIFLOW_BASE_URL`、`TAIYIFLOW_API_KEY`、`TAIYIFLOW_FLOW_ID`。SDK 不会自己读取环境变量，这三个变量由你的代码取出后传给构造参数。获取 API Key 的方法见[认证与鉴权](/integration/authentication)。

### 让智能体操作本地文件

在构造参数中指定工作目录后，智能体就可以使用文件、搜索和 Shell 工具：

```ts
const agent = new TaiyiAgent({
  baseUrl: process.env["TAIYIFLOW_BASE_URL"]!,
  apiKey: process.env["TAIYIFLOW_API_KEY"]!,
  flowId: process.env["TAIYIFLOW_FLOW_ID"]!,
  workspace: "./workspace",
  allowedShellCommands: ["ls", "cat"],
  permissionPolicy: "confirm",
});
```

三项设置的含义：

- **`workspace`**：文件、搜索和 Shell 工具的工作目录，工具不能访问它之外的路径。
- **`allowedShellCommands`**：允许执行的命令，默认为空，即拒绝所有命令。
- **`permissionPolicy`**：`confirm`（默认）表示写文件、执行命令等写操作会暂停，等待你的程序批准；`readonly` 表示只允许只读操作；`auto` 表示写操作自动放行，但命令白名单仍然生效。

使用 `confirm` 时，需要在读取事件的循环里处理审批请求，否则写操作会在 5 分钟后超时失败：

```ts
for await (const event of session.chat("在 notes.txt 里写一段会议纪要")) {
  if (event.messageText !== undefined) {
    process.stdout.write(event.messageText);
    continue;
  }
  const callId = callIdOf(event);
  if (callId !== undefined) {
    // 按业务规则决定批准还是拒绝。
    session.approve(callId);
  }
}

function callIdOf(event: { data: unknown }): string | undefined {
  const fn = (event.data as { function?: { id?: unknown } }).function;
  return typeof fn?.id === "string" ? fn.id : undefined;
}
```

`approve(callId)` 与 `deny(callId, reason)` 都是同步方法。拒绝及原因会作为失败结果回报给智能体。

### 让模型用脚本编排工具调用（代码模式）

开启代码模式后，模型会把多次工具调用写成一段 JavaScript 脚本，通过 `run_code` 交给 SDK 在本进程内执行；脚本里每次工具调用仍经过工作目录、命令白名单与权限策略的检查：

```ts
const agent = new TaiyiAgent({
  baseUrl: process.env["TAIYIFLOW_BASE_URL"]!,
  apiKey: process.env["TAIYIFLOW_API_KEY"]!,
  flowId: process.env["TAIYIFLOW_FLOW_ID"]!,
  workspace: "./workspace",
  codeModeEnabled: true,
});
```

代码模式默认关闭，只在执行模式的请求里生效；`agent.createSession({ codeModeOverride: "off" })` 可以单独关闭某个会话。`run_code` 本身按变更类工具审批，脚本里的工具调用不再逐个审批，但被权限策略拒绝的工具在脚本里同样不可用。协议细节见[客户端工具协议 · 代码模式](/integration/client-tool-protocol#九、代码模式-run-code)。

### 运行数字员工

数字员工通过一份 YAML 文件配置，凭证只写环境变量的名称，不写入密钥：

```yaml
base-url: https://your-platform.example.com
workspace: ./worker-workspace
state-dir: ./worker-state
auth:
  type: api_key
  token-secret: TAIYIFLOW_API_KEY
identity:
  worker-id: worker-1
  display-name: Node Worker
```

启动：

```bash
taiyiflow-worker --config worker.yml
```

启动后进程会连接平台并等待任务。其他同事可以从桌面客户端把待办派发给它，定时任务也可以把执行记录下发给它。数字员工的内置工具默认全部关闭，需要在配置中逐项打开，例如 `tools.builtin-tools: true`。

### 使用 Hook 观察事件

```ts
agent.onStream({
  onChunk: (_sessionId, text) => process.stdout.write(text),
});
```

智能体级的 Hook 对所有会话生效，先于会话级的 Hook 执行。Hook 抛出的异常不会中断事件流。

## 使用要点

- **一个会话同一时刻只能有一个执行。** 每个会话有独立的连接、事件队列和状态；同时执行的会话数量有上限，超出时会报错，不会排队等待。
- **提前退出循环不会停止执行。** 跳出 `for await` 只是不再读取事件，后台仍在继续。需要停止时传入 `AbortSignal`、调用 `session.interrupt()` 或 `session.close()`；需要平台也停止时调用 `session.cancel()`。
- **等待执行结束。** `session.wait({ timeoutMs: 5000 })` 在执行结束时返回 `true`，超时返回 `false`。
- **工作目录不是沙箱。** `workspace` 是 SDK 自身做的路径检查，不是操作系统级的隔离。部署时仍需限制运行账号的系统权限。
- **同一数字员工只运行一个实例。** 相同的 `worker-id` 启动多个进程会互相踢下线。
- **不要把密钥写进源码和日志。** 凭证只从环境变量或密钥管理服务读取。

## 与其他集成方式的对比

| | Node SDK | Python SDK | Java SDK | CLI | JS SDK |
|---|---|---|---|---|---|
| 运行环境 | Node.js 22+ | Python 3.11+ | Java 21+ | macOS / Linux / Windows 二进制 | 浏览器 |
| 主动发起流式对话 | 支持 | 支持 | 支持 | 支持 | 不直接访问后端 |
| 执行本地工具（文件、Shell、浏览器） | 支持 | 支持 | 支持 | 支持 | 页面内工具 |
| 暂停、恢复与断线恢复 | 支持 | 支持 | 支持 | 支持 | — |
| 数字员工（接收平台任务） | 支持 | 支持 | 支持 | 支持 Worker | — |
| 典型用途 | Node.js 服务的对话接入与数字员工 | Python 后台、数据与自动化 | Spring Boot 与企业后台 | 终端任务与本机自动化 | 网页嵌入对话窗口 |

各方式的详细说明见[集成方式总览](/integration/overview)。

## 常见问题

### 平台使用 SSE，需要改动代码吗

不需要。SDK 默认自动选择流协议：优先 WebSocket，平台配置为 SSE 或 WebSocket 连接失败时自动改用 SSE。

### 凭证过期后需要重新创建智能体吗

不需要。构造参数 `accessToken` 传入一个返回令牌的函数，SDK 在每次请求时调用它获取新令牌。也可以配置 `onUnauthorized` 回调，在请求遇到认证失败时刷新凭证并重试一次。

### 对话有回复，但文件没有被修改

默认的权限策略是 `confirm`，写操作需要你的程序批准。如果读取事件的循环里没有调用 `approve`，操作会在 5 分钟后超时失败，智能体会在回复里提到等待确认超时。

### 现在可以用 Node SDK 构建数字员工吗

可以。`DigitalWorker` 已经支持接收平台任务、审批、回报和断线后的对账。由于还没有在真实平台上完成联调，建议先在不重要的任务上试运行，确认稳定后再承接正式工作。

## 下一步

- [Node SDK 外部文档](https://snz1dp.github.io/taiyiflow-nodesdk/) — 完整的配置项、接口与部署说明
- [集成方式总览](/integration/overview) — 选择适合你的集成方式
- [认证与鉴权](/integration/authentication) — 获取与使用访问凭据
- [数字员工与协同](/user-guide/collaboration/manage-principals) — 后台数字助理与智能体机器人的运行方式
