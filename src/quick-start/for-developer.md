# 开发者快速上手

> 目标：20 分钟内跑通第一个流式 API 调用，并选择合适的客户端或 SDK。
> 前提：平台已部署，管理员已提供 API 地址、访问凭证和可用智能体。

## 第 1 步：获取接入信息（2 分钟）

向管理员获取以下信息：

| 信息 | 示例 | 说明 |
|------|------|------|
| API 地址 | `http://localhost:7860` | 后端服务地址，不包含 `/api/v1` |
| 访问凭证 | API Key 或访问令牌 | 通过 `Authorization: Bearer ...` 传递 |
| 智能体 ID 或名称 | `my-flow` | 用于 `/run/{flow_id_or_name}` 路径 |

如果只想在终端完成本地任务，无需手动调用 API，可直接使用 [CLI 命令行工具](/user-guide/cli-guide)。

## 第 2 步：cURL 快速验证（3 分钟）

```bash
curl -N -X POST \
  'http://localhost:7860/api/v1/run/my-flow/stream' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -d '{
    "input_value": "你好，请用一句话介绍你自己",
    "request_type": "ask",
    "session_id": "test-session-001"
  }'
```

响应使用标准 SSE 格式。文本内容位于 `message` 事件的 `data.chunk` 字段：

```text
event: message
data: {"chunk":"你好","session":"test-session-001"}

event: close
data: {"message":"over"}
```

:::tip 收到 401？
检查 `Authorization` 头、令牌有效期和 API 地址。收到 404 时，确认智能体 ID 或名称是否正确。
:::

## 第 3 步：理解核心概念（5 分钟）

| 概念 | 说明 | 类比 |
|------|------|------|
| **Flow** | 一个智能体的流程定义 | 流水线的设计图纸 |
| **Session** | 多轮对话的上下文容器 | 一个聊天窗口 |
| **Run** | 会话中的一次具体执行 | 一次任务运行 |
| **Stream** | 通过 SSE 或 WebSocket 持续返回执行事件 | 打字机效果 |
| **Skill** | 提供给智能体的领域知识与操作说明 | 给员工一本操作手册 |
| **Client Tool** | 在客户端执行并回传结果的工具 | 让本地程序帮忙执行操作 |

`request_type=ask` 适合纯问答；`plan` 只制定计划；`agent` 允许工具调用和多轮执行。

## 第 4 步：Python 流式调用（5 分钟）

下面示例只依赖 `requests`，用于理解协议；生产项目建议使用官方 Python SDK。

```python
import json
import requests

response = requests.post(
    "http://localhost:7860/api/v1/run/my-flow/stream",
    headers={"Authorization": "Bearer YOUR_TOKEN"},
    json={
        "input_value": "你好，请介绍一下你自己",
        "request_type": "ask",
        "session_id": "test-session-001",
    },
    stream=True,
)
response.raise_for_status()

event = None
for line in response.iter_lines(decode_unicode=True):
    if not line:
        event = None
        continue
    if line.startswith("event: "):
        event = line[7:]
    elif line.startswith("data: "):
        data = json.loads(line[6:])
        if event == "message":
            print(data.get("chunk", ""), end="", flush=True)
        elif event == "close":
            print("\n--- 输出完成 ---")
            break
        elif event == "error":
            print("\n错误:", data.get("error"))
            break
```

## 第 5 步：选择客户端或 SDK（3 分钟）

| 方式 | 适用场景 | 文档 |
|------|----------|------|
| **CLI 客户端** | 终端对话、本地研发任务、浏览器自动化、定时与协同执行 | [CLI 使用指南](/user-guide/cli-guide) · [完整手册](https://snz1dp.github.io/taiyiflow-cli/) |
| **JS SDK** | 在 Web 页面嵌入完整对话组件 | [JS SDK 集成](/integration/jssdk) |
| **Python SDK** | Python 后台异步多会话、工具/MCP、数字员工 | [Python SDK 外部文档](https://snz1dp.github.io/taiyiflow-pythonsdk/) |
| **Java SDK** | Java 后台多会话、Spring Boot、数字员工 | [Java SDK 外部文档](https://snz1dp.github.io/taiyiflow-javasdk/) |
| **Node SDK**（预览） | Node.js 后台多会话、本地工具、数字员工 | [Node SDK 外部文档](https://snz1dp.github.io/taiyiflow-nodesdk/) · [导览](/integration/nodesdk) |
| **SSE / WebSocket API** | 其他语言、轻量调用或自行实现协议 | [流式对话 API](/integration/stream-api) · [WebSocket 接口](/integration/websocket-api) |
| **REST API** | 会话、技能、文件等管理与查询操作 | [REST API 索引](/integration/rest-api) |

Python / Java / Node SDK 负责后台多会话、工具执行、权限审批和恢复；JS SDK 负责 Web 页面嵌入；CLI 是可直接使用的独立终端客户端，按团队技术栈和是否需要本地工具分别选型，不要混用。

## 第 6 步：继续集成验证（2 分钟）

根据目标继续阅读：

1. 主动后台调用：查看对应 SDK 的 `TaiyiAgent` 与会话示例。
2. 平台反向下发任务：查看 SDK 的 `DigitalWorker`，或 CLI 的协同 Worker。
3. 本地工具回调：阅读[客户端工具协议](/integration/client-tool-protocol)。
4. 技能注入：阅读[技能注入机制](/integration/skill-injection)。

完整代码见[集成示例](/integration/examples)，整体选型见[集成方式总览](/integration/overview)。

## 里程碑达成

- [x] 使用真实 Flow 路径调用流式对话 API
- [x] 能识别 `message`、`error`、`close` 事件和 `data.chunk` 文本
- [x] 理解 Flow / Session / Run / request_type
- [x] 能区分 CLI、JS SDK、Python / Java SDK 与原生协议的使用场景
