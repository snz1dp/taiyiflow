# 客户端工具协议

> 本篇是协议层文档：详细说明太乙智启的客户端工具回调机制——AI 在服务端推理，但通过「工具下发 → 客户端本地执行 → 结果回调」的闭环操作客户端环境。这是实现本地文件读写、Shell 执行、浏览器自动化、页面操作等能力的核心协议。

## 工作原理

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    participant A as Agent 推理

    C->>S: POST /run/{flow}/stream<br/>携带 client_mcp_servers 工具清单
    S->>A: 构建上下文，启动推理
    A->>S: 决定调用客户端工具
    S->>S: 创建 ToolCallRecord（状态 pending）<br/>注册 Future 等待回调
    S-->>C: 下发工具调用负载（event_type=client_tool）
    C->>C: 匹配 handler，本地执行
    C->>S: POST /api/v1/agents/client/call/result
    S->>S: 校验记录状态 → resolve Future
    S->>A: 把结果交回 Agent
    A->>S: 继续推理或输出回答
    S-->>C: SSE event: message
```

关键点：服务端在下发工具调用后**阻塞等待**（`asyncio.wait_for(future, timeout)`），直到客户端回调结果或超时。工具若需要等待人工审批或外部系统、无法在超时内给出结果，应回调 **SUSPEND** 让智能体循环冻结，而不是等到超时——见[五、挂起与回填](#五、挂起与回填-长耗时-人工审批)。

## 工具类型与命名前缀

| event_type | 含义 | 工具名前缀 |
|------------|------|-----------|
| `client_tool` | 客户端本地工具调用 | `c_` |
| `mcp_tool` | 远程 MCP 服务器工具调用 | `s_` |
| `built_in` | 服务端内置工具调用 | — |

前缀用于在同一工具命名空间中区分执行位置，避免客户端工具与远程 MCP 工具重名冲突。

## 一、声明可用工具

客户端在发起对话请求时，通过以下字段声明本地能力：

| 字段 | 说明 |
|------|------|
| `client_mcp_servers` | 客户端 MCP 服务器与工具清单（含 JSON Schema 定义），**推荐** |
| `available_tools` | 本次请求允许调用的工具白名单 |
| `command_execution_target` | `server` / `client`，命令类工具的执行位置 |

`client_mcp_servers` 结构示例：

```json
{
  "client_mcp_servers": {
    "order-server": {
      "tools": [
        {
          "name": "query_order",
          "description": "根据订单号查询订单状态。当用户询问订单进度时使用。",
          "input_schema": {
            "type": "object",
            "properties": {
              "order_id": { "type": "string", "description": "订单号" }
            },
            "required": ["order_id"]
          }
        }
      ]
    }
  },
  "available_tools": ["c_order-server_query_order"]
}
```

:::tip description 决定调用准确率
模型只能看到 `name` / `description` / `input_schema`。description 要写清楚「做什么 + 什么时候用 + 参数含义」，这是提升工具被正确调用的最有效手段。
:::

## 二、接收工具调用负载

服务端通过流式通道下发（SSE 的 `message` 事件 data 中，或 WebSocket 的 `custom` 事件）：

```json
{
  "flow_id": "flow-1",
  "context": {
    "session_id": "session-1",
    "run_id": "run-1",
    "message_id": "message-1",
    "user_id": "user-1"
  },
  "server": { "name": "order-server" },
  "function": {
    "id": "call-1",
    "name": "query_order",
    "arguments": { "order_id": "DD20260901001" }
  },
  "event_type": "client_tool"
}
```

### 字段说明

| 字段 | 说明 | 回调时是否需带回 |
|------|------|-----------------|
| `flow_id` | 智能服务 ID | ✅ 必填 |
| `context.session_id` | 会话 ID | ✅ 建议带回 |
| `context.run_id` | 本次执行链路 ID | ✅ 必填 |
| `context.message_id` | 当前消息 ID | ✅ 建议带回 |
| `context.user_id` | 发起用户 | ❌ |
| `server.name` | 工具所属服务器名 | ❌（用于本地匹配 handler） |
| `function.id` | 调用 ID（call_id） | ✅ 必填 |
| `function.name` | 工具函数名 | ❌ |
| `function.arguments` | 工具参数（已由模型按 schema 生成） | ❌ |
| `event_type` | 冗余字段，兼容不解析 SSE `event:` 行的客户端 | ❌ |
| `timeout_seconds` | 服务端对本次执行的等待超时（秒），目前随 `run_code` 调用下发，客户端据此收窄脚本执行预算 | ❌ |

:::warning 工具名匹配建议
下发时 `function.name` 可能带有 `c_` 前缀或服务器名拼接。健壮的实现应：先按「server.name + function.name」精确匹配，失败时按工具名后缀回退匹配。JS SDK 的 `ClientMCPServers` 即采用此策略。
:::

## 三、回调执行结果

### 端点

```
POST /api/v1/agents/client/call/result
Content-Type: application/json
```

:::tip 注意
回调端点是 **`/api/v1/agents/client/call/result`**，不是 `/run/{flow}/stream/callback`。所有客户端工具（无论来自哪个 flow、哪种流式协议）统一回调到这一个端点。
:::

### 请求体（MCPClientCallResult）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `flow_id` | string | ✅ | 服务 ID，服务端据此校验 Flow 与 App 访问权限 |
| `run_id` | string | ✅ | 执行 ID |
| `call_id` | string | ✅ | 调用 ID（来自 `function.id`） |
| `success` | boolean | 二选一 | 调用是否成功；回调 `suspend` 时可省略 |
| `suspend` | object | 二选一 | 挂起声明，非空即挂起（见[五、挂起与回填](#五、挂起与回填-长耗时-人工审批)） |
| `session_id` | string | ❌ | 会话 ID |
| `message_id` | string | ❌ | 消息 ID |
| `result` | any | ❌ | 成功时的返回数据（对象/数组/字符串均可） |
| `error_message` | string | ❌ | 失败时的错误信息 |

### 成功示例

```bash
curl -X POST 'https://your-platform/api/v1/agents/client/call/result' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer your-token' \
  -d '{
    "flow_id": "flow-1",
    "session_id": "session-1",
    "message_id": "message-1",
    "run_id": "run-1",
    "call_id": "call-1",
    "success": true,
    "result": { "order_id": "DD20260901001", "status": "已发货", "eta": "2026-09-08" }
  }'
```

### 失败示例

```json
{
  "flow_id": "flow-1",
  "run_id": "run-1",
  "call_id": "call-1",
  "success": false,
  "error_message": "订单号不存在"
}
```

:::tip 失败也要回调
工具执行失败时**必须回调** `success: false` + `error_message`，而不是静默丢弃。服务端会把错误信息交给模型，模型可据此重试、换参数或向用户解释；若不回调，服务端只能等到超时，浪费一整轮迭代。
:::

### 服务端校验

回调时服务端依次校验：

1. `flow_id` 对应的 Flow 存在
2. 当前用户对 Flow 所属 App 有访问权（否则 403）
3. `call_id` 对应的调用记录存在且状态为 **pending**（已完成/已超时的记录不可重复回调）
4. 回调 `suspend` 时记录须处于 `dispatching` / `waiting_result`；记录已是 `waiting` 时表示挂起后的最终结果回调，交给[同态回填](#五、挂起与回填-长耗时-人工审批)处理

校验通过后完成 Future，推理链路继续。

## 四、状态机与超时

```mermaid
stateDiagram-v2
    [*] --> pending: 服务端下发工具调用
    pending --> success: 客户端回调 success=true
    pending --> failed: 客户端回调 success=false
    pending --> timeout: 等待超时
    pending --> waiting: 客户端回调 suspend（智能体循环冻结）
    waiting --> success: 回填最终结果 success=true
    waiting --> failed: 回填最终结果 success=false
    waiting --> failed: 截止时间到期自动回填超时错误
    success --> [*]: 结果交回模型
    failed --> [*]: 错误信息交回模型
    timeout --> [*]: 超时提示交回模型
```

- 每次调用生成一条 `ToolCallRecord`（持久化，可通过 `GET /api/v1/sessions/{session_id}/callrecords` 查询）
- `callback_id` 形如 `{run_id}.{call_id}`
- 超时后记录状态置为 `timeout`，模型收到超时提示；此时客户端再回调会因状态非 pending 而被拒绝
- `waiting` 状态不占工具超时：智能体循环以「等待工具结果」冻结，结果回填后才继续

## 五、挂起与回填（长耗时 / 人工审批）

典型场景：工具调用需要**人工审核**或**等待外部系统**，耗时远超工具超时。此时客户端不应阻塞等待，而是立即回调 `suspend`，智能体循环冻结；审核完成后由任一入口回填最终结果，原终端恢复续写。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    participant R as 审批人 / 外部系统

    C->>S: POST /agents/client/call/result（suspend）
    S->>S: 记录置 waiting，生成 correlation_id，冻结检查点
    S-->>C: 200 { suspend: { correlation_id } }
    S-->>R: 通知「待处理的工具审批」（会话所有者 + 审批人）
    R->>S: 回填最终结果（三入口任一）
    S->>S: waiting → ready，通知原终端恢复
    S-->>C: 原终端以 resume 续写，结果交回模型
```

### 5.1 回调挂起

```json
{
  "flow_id": "flow-1",
  "run_id": "run-1",
  "call_id": "call-1",
  "session_id": "session-1",
  "suspend": {
    "result": {
      "ticket": "T-1001",
      "approvers": ["u-alice", "u-bob"],
      "approval": "all",
      "result_token": "随机密钥"
    },
    "response": "工单已提交，等待审批",
    "deadline": "2026-12-01T08:00:00+08:00"
  }
}
```

| 字段 | 必填 | 说明 |
|------|------|------|
| `suspend.result` | ❌ | 挂起摘要，原样进入审批页与 `tool_call_status` 事件；以下四个键为协议保留键 |
| `suspend.result.correlation_id` | ❌ | 挂起关联键，外部系统凭此回填；缺省由服务端生成并在响应中返回 |
| `suspend.result.result_token` | ❌ | 回填密钥，由工具提供方自行生成；平台只保存 sha256，**落库与事件前剥离明文**，外部系统凭 `correlation_id + token` 回填 |
| `suspend.result.approvers` | ❌ | 审批人用户 ID 数组，可多人；缺省仅会话所有者可处理。声明了多人会签（`approval` 为 `all` / `quorum`）时**只有**声明的审批人可投票 |
| `suspend.result.approval` | ❌ | 会签规则：`"any"`（缺省，任一审批人处理即生效）、`"all"`（全部通过）、`{"mode":"quorum","min":2,"reject_min":1}`（至少 `min` 人通过；`reject_min` 人驳回即驳回，缺省 1）。`min` 不得超过审批人数；不合法时客户端回调返回 400 `invalid_approval_rule`，内置插件 / 远程 MCP 降级为 `any` 并记告警 |
| `suspend.result.notify` | ❌ | 布尔，缺省 `true`。传 `false` 为**完全静默**：平台不发挂起通知、会签待投提醒与结案通知，由工具提供方用自己的渠道提醒；调用仍出现在「待我审批」列表，回填能力不变。只有布尔 `false` 生效，其他取值按 `true` 处理 |
| `suspend.result.deadline` | ❌ | 等同 `suspend.deadline`，显式 `suspend.deadline` 优先 |
| `suspend.response` | ❌ | 给人看的挂起说明，作为审批通知摘要 |
| `suspend.deadline` | ❌ | 截止时间；到期由服务端自动回填失败「审批超时，工具调用已按失败结束」 |

服务端响应：

```json
{ "code": 0, "message": "回调处理成功", "suspend": { "correlation_id": "9f1c…", "deadline": "2026-12-01T00:00:00+00:00", "notify": true } }
```

`notify: false` 时应答额外带 `todo_url`（平台审批页深链，调用方可放进自己的通知）；后端未配置 `tool_approval_page_url` 时为 `null`：

```json
{ "code": 0, "message": "回调处理成功", "suspend": { "correlation_id": "9f1c…", "deadline": null, "notify": false, "todo_url": "https://host/electron/#/tool-approval/run-1/call-1" } }
```

约束：

- 仅接受状态为 `dispatching` / `waiting_result` 的记录；已成功、失败、超时、取消的记录回调 `suspend` 返回 400
- 同一记录重复回调 `suspend` 幂等返回 200；携带不同的 `correlation_id` 返回 400
- 挂起不要求流式请求之外的任何协商；**非流式请求不支持挂起**，服务端会将其转为错误结果
- 冻结时向**会话所有者 ∪ 声明审批人**各推送一条 `tool_approval` 通知，桌面端可据此弹出审批窗；`notify: false` 时静默，应答回显 `notify` 供调用方核对
- 多人会签（`all` / `quorum`）的调用须经 5.5 的投票端点逐人投票；三入口直接回填返回 409 `approval_vote_required`，超时对账除外

### 5.2 回填最终结果（三入口同态）

三个入口共用同一请求形状，只有鉴权与定位方式不同：

| 入口 | 端点 | 鉴权 | 定位键 |
|------|------|------|--------|
| 客户端回调 | `POST /api/v1/agents/client/call/result` | 既有客户端回调校验 | `run_id + call_id`（不传 `suspend`） |
| 审批页面 | `POST /api/v1/run/sessions/{session_id}/tool-results` | 登录态；须为会话所有者或声明审批人 | `run_id + call_id` |
| 外部系统 | `POST /api/v1/external/agent-loop/tool-results` | 服务账号 `x-app-id`（限本应用所属流程）**或** 请求头 `X-Taiyi-Result-Token` | `correlation_id` |

客户端回答回填示例（记录为 `waiting` 时不再传 `suspend`）：

```json
{
  "flow_id": "flow-1",
  "run_id": "run-1",
  "call_id": "call-1",
  "session_id": "session-1",
  "success": true,
  "result": { "approved": true, "approver": "u-alice" }
}
```

审批页面 / 外部系统请求体：

```json
{
  "submission_id": "erp-approval-20261129-001",
  "correlation_id": "9f1c…",
  "tool_results": [
    { "success": true, "result": { "approved": true } }
  ]
}
```

| 字段 | 必填 | 说明 |
|------|------|------|
| `submission_id` | ✅ | 幂等提交标识，最多 64 字符；同标识同内容返回 `changed=false`，同标识不同内容返回 409 |
| `run_id` / `correlation_id` | 二选一 | 请求级定位键，条目未声明时沿用 |
| `tool_results[].call_id` | 与 `correlation_id` 二选一 | 调用 ID；配合 `run_id` 定位 |
| `tool_results[].correlation_id` | 与 `call_id` 二选一 | 挂起关联键定位；优先命中等待中的调用，多个等待中调用共用同一键时返回 409 `suspend_correlation_ambiguous` |
| `tool_results[].success` | ❌ | 缺省时提供了 `error` 即视为 `false`，否则为 `true`；审核驳回传 `false` |
| `tool_results[].result` | ❌ | 最终结果，`success=false` 时忽略 |
| `tool_results[].error` | `success=false` 时必填 | 失败原因，交回模型 |

响应（三入口一致）：

```json
{
  "checkpoint_id": "…",
  "run_id": "run-1",
  "session_id": "session-1",
  "status": "ready",
  "changed": true,
  "ready": true,
  "waiting_call_ids": [],
  "uncertain_call_ids": []
}
```

`ready=true` 表示该运行的所有挂起调用均已回填，服务端通知原终端以 `execution_mode=resume` 续写；同一运行还有其他调用在等待时 `waiting_call_ids` 列出剩余项。

回填生效后服务端做两件事：

1. 向仍连着该会话事件流的终端推送 `tool_call_status`，卡片即时从「等待中」翻转为成功/失败；
2. 向**会话所有者 ∪ 发起人**各推送一条 `tool_approval_resolved` 结案通知（离线可达，7 天有效），`payload` 含 `success`、`error`、`resolved_by`（审批人用户 ID；超时对账或客户端回填为 `null`）、`checkpoint_status`、`requires_user_resume`。`requires_user_resume=true` 表示审批已回填但运行需用户手动恢复，桌面端应引导点击「继续」。

### 5.3 待审批查询（审批页面用）

| 方法 | 路径 | 说明 |
|------|------|------|------|
| GET | `/api/v1/run/tool-calls/waiting?limit=50&offset=0` | 当前用户可处理的挂起调用（发起人 ∪ 会话所有者 ∪ 审批人），按最近挂起排序，`limit ≤ 200` |
| GET | `/api/v1/run/tool-calls/{run_id}/{call_id}` | 挂起详情：工具名、挂起摘要、截止时间、审批人；无权返回 403 `tool_call_forbidden` |

列表与详情都带会签规则与计票：

```json
{
  "approver_user_ids": ["u-alice", "u-bob", "u-carol"],
  "approval": { "mode": "quorum", "min": 2, "reject_min": 1 },
  "tally": {
    "approved_by": ["u-alice"],
    "rejected_by": [],
    "pending": ["u-bob", "u-carol"],
    "approve_threshold": 2,
    "reject_min": 1,
    "outcome": "pending",
    "reason": null
  }
}
```

`tally.outcome` 取 `pending` / `approved` / `rejected`；`reason` 仅在「通过票数已不足」提前驳回时有值。

### 5.4 回填错误码

回填失败时响应 `detail` 为 `{ "code": …, "message": … }`：

| HTTP | code | 含义 |
|------|------|------|
| 400 | `run_id_required` / `call_id_required` | 定位键缺失 |
| 400 | `invalid_approval_rule` | 客户端回调 `suspend` 时 `result.approval` 不合法（见 5.1） |
| 401 | `result_token_invalid` | 结果令牌缺失或与挂起时不匹配 |
| 403 | `tool_call_forbidden` | 非会话所有者/审批人，或服务账号应用与流程所属应用不一致 |
| 404 | `tool_call_not_found` | 调用记录不存在，或不在指定会话内 |
| 409 | `tool_call_not_suspended` | 目标调用并非挂起状态 |
| 409 | `suspend_correlation_ambiguous` | 同一 `correlation_id` 对应多个等待中的调用，请改用 `call_id` 回填 |
| 409 | `approval_vote_required` | 多人会签调用被直接回填，须经 5.5 投票端点计票终结 |
| 409 | `agent_loop_not_waiting` | 智能体循环已不在等待（已结束或被取消） |
| 409 | `agent_loop_submit_rejected` | 幂等冲突：同一 `submission_id` 提交了不同内容，或其他结果已被接受 |

`submission_id` 超过 64 字符时请求体校验失败，返回 422。

### 5.5 多人会签投票

声明了 `approval: "all"` 或 `quorum` 的调用，审批人逐人通过投票端点表态，服务端按规则计票，达阈值才合成最终结果走 5.2 的回填链路。

```http
POST /api/v1/run/tool-calls/{run_id}/{call_id}/decisions
```

```json
{ "decision": "approve", "comment": "金额在权限内", "result": { "approved": true } }
```

| 字段 | 必填 | 说明 |
|------|------|------|
| `decision` | ✅ | `approve` 或 `reject` |
| `comment` | `reject` 时必填 | 理由，最多 2000 字符；驳回原因会写入交回模型的错误文案 |
| `result` | ❌ | 仅 `any` 模式生效，作为最终结果原样回填；多人模式下最终结果由服务端合成 |

响应：

```json
{
  "decision": "approve",
  "outcome": "pending",
  "tally": { "approved_by": ["u-alice"], "rejected_by": [], "pending": ["u-bob"], "approve_threshold": 2, "reject_min": 1, "outcome": "pending", "reason": null },
  "changed": false,
  "ready": false
}
```

`outcome=pending` 表示仍在等其他人投票；`changed=true` 表示这一票让调用终结并已回填（`ready` 含义同 5.2）。

终结规则：

| 模式 | 通过 | 驳回 |
|------|------|------|
| `any` | 任一人 `approve` | 任一人 `reject` |
| `all` | 全部 `approve` | `reject_min`（缺省 1）人 `reject`，或已不可能全部通过（一票驳回即「通过票数已不足」） |
| `quorum` | ≥ `min` 人 `approve` | ≥ `reject_min` 人 `reject`，或剩余未投人数已凑不够 `min` |

通过优先于驳回：同一票让两边同时达阈值时按通过处理。多人模式下最终结果由服务端合成——通过时 `result` 为 `{ approved, mode, approved_by, rejected_by, decisions[] }`，驳回时 `error` 为「审批未通过：N 人驳回（用户: 原因；…）」或「审批未通过：通过票数已不足」。

约束：

- 仅**声明的审批人**可投票；会话所有者未在 `approvers` 中时返回 403 `approval_not_approver`，要终止只能走「暂停」
- 每人一票，重复投同一决定幂等返回当前计票，改投另一决定返回 409 `approval_already_voted`
- 调用已终结后再投返回 409 `tool_call_not_suspended`
- 每有人投票，向仍未投的审批人各推送一条 `tool_approval` 通知（`payload.tally` 为最新计票），并向事件流推送带 `approval_tally` 的 `tool_call_status`
- 到达 `deadline` 仍未终结时由服务端按超时失败回填，与单人模式一致

:::tip 多人审批先写先得
`any` 模式下多个审批人（或外部系统与审批人）同时回填时，第一笔生效，后续提交返回 `changed=false` 或 409，其余人刷新后看到「已处理」。
:::

## 六、特殊返回：动态扩展工具

工具结果中若返回 `switch_to_agent` 结构且携带 `additional_tools`，服务端会把这些新工具定义**动态合并**进当前连接的可用工具列表，实现「运行中按需解锁能力」。

典型用法：一个入口工具根据用户意图判断需要哪类专用工具，返回后模型即可在后续迭代中调用它们，无需客户端预先声明全部工具。

## 七、JS SDK 场景的差异

当客户端是 JS SDK（Web 嵌入）时，工具调用不走 HTTP 回调，而是通过 postMessage 在 SDK 与 iframe 内智能体前端之间传递：

| 环节 | 消息 |
|------|------|
| 智能体前端 → SDK | `client_tool`（负载结构同上） |
| SDK → 智能体前端 | `finish:client_tool`（携带回填了 `flow_id`/`session_id`/`message_id`/`run_id`/`call_id` 的结果） |
| 智能体前端 → 后端 | `POST /api/v1/agents/client/call/result` |

即智能体前端充当了「postMessage 协议」与「HTTP 回调协议」之间的适配层。SDK 侧只需实现 handler，无需关心 HTTP 回调。

## 八、权限与安全

客户端工具直接操作本地环境，务必实现权限管控：

| 措施 | 说明 |
|------|------|
| 审批模式 | 高风险操作（写文件、Shell、桌面输入）执行前弹窗确认；需服务端介入的审批改用 [SUSPEND 挂起](#五、挂起与回填-长耗时-人工审批) |
| 沙箱根目录 | 限制文件工具可访问的目录范围，阻止越界 |
| 工具白名单 | 通过 `available_tools` 精确控制本次请求可用的工具 |
| 权限声明 | 工具 `meta.permissions` 声明所需权限，执行前逐项申请 |
| 审计日志 | 记录每次工具调用的参数与结果 |
| 结果令牌 | `result_token` 只在挂起回调中出现一次，平台仅存哈希；客户端应自行保存原值交给外部系统，勿写入日志 |

智能体前端桌面端内置了完整的审批与沙箱体系；JS SDK 提供浏览器侧的权限控制（`enableSecurity: true` 开启），涵盖权限申请、安全策略与审计日志。

## 九、代码模式（run_code）

代码模式把「多次工具调用」收敛成一次 `run_code` 调用：模型提交一段 JavaScript 函数体，客户端在本地执行脚本，脚本里每次工具调用由客户端派发到本机工具，或反向调用服务端工具。桌面客户端、Node SDK、Python SDK 与 Java SDK 使用同一套协议。

### 工具定义

客户端在开启代码模式的请求里，把 `run_code` 放进 `client_mcp_servers.local`，并移除其余执行类工具，只保留对话控制工具（`ask_user`、`run_subtask`、`switch_to_agent`、`request_user_action`、`schedule_*`）：

```json
{
  "name": "run_code",
  "description": "执行一段 JavaScript 脚本编排客户端与服务端工具……",
  "input_schema": {
    "type": "object",
    "properties": {
      "code": { "type": "string", "description": "脚本函数体，使用 return 返回必要结果。" },
      "timeout": { "type": "integer", "minimum": 1, "maximum": 600, "description": "可选超时秒数，默认 600。" }
    },
    "required": ["code"],
    "additionalProperties": false
  },
  "waiting_for_response": true
}
```

同一请求里：

- `available_tools` 列出**脚本可调**的工具名：本机工具 `c_local_<工具名>`，其他客户端工具组 `c_<组名>_<工具名>`；对话控制工具不在其中。
- `client_instructions` 多出一层 `scope: "code_mode"`、`file_path: "code-mode"`、`priority: 14` 的说明，包含脚本 API、脚本可调的客户端工具目录与服务端工具清单。客户端在合并文本里用 `[Instructions from code-mode (code_mode, priority 14)]` 标出这一层。

### 发现服务端工具

发送对话请求之前，客户端先查询当前会话里脚本可调的服务端工具：

```
GET /api/v1/agents/client/tool/list?flow_id=…&session_id=…&client_type=…
    &client_tools=c_local_read_file&client_tools=c_docs_search
    &knowledge_scopes=…&knowledge_docs=…
```

| 参数 | 说明 |
|------|------|
| `flow_id`、`session_id` | 智能服务与会话 |
| `client_type` | 客户端类型，与对话请求里的同名字段一致 |
| `client_tools` | 客户端登记的工具名，按同名参数重复传入 |
| `knowledge_scopes`、`knowledge_docs` | 知识范围与知识文档，按同名参数重复传入，没有时不传 |

响应：

```json
{
  "code": 0,
  "tools": [
    { "name": "p_search", "description": "……", "parameters": { "type": "object", "properties": {} } }
  ]
}
```

`tools` 里是服务端内置工具（`p_` 前缀）与服务端 MCP 工具（`s_` 前缀）。查询失败不应阻断对话请求，客户端只在说明里写明当前没有可调的服务端工具。

### 脚本反向调用服务端工具

脚本里 `await call("p_search", { ... })` 时，客户端发起：

```
POST /api/v1/agents/client/tool/call
Content-Type: application/json

{
  "flow_id": "flow-1",
  "session_id": "session-1",
  "run_id": "run-1",
  "call_id": "call-1",
  "sub_call_id": "8f2c…",
  "name": "p_search",
  "arguments": { "query": "……" }
}
```

| 字段 | 说明 |
|------|------|
| `call_id` | 触发脚本的那次 `run_code` 调用 ID |
| `sub_call_id` | 本次子调用 ID，由客户端生成（UUID）；超时后重发必须沿用同一个 |
| `name`、`arguments` | 服务端工具名与参数 |

响应的 `code` 为 `0` 且 `success` 不为 `false` 时，`result` 是工具结果，交给脚本；否则把 `error`（或 `message`、`detail`）作为脚本里的异常。

### 上报本机子调用

脚本结束后、回调 `run_code` 结果之前，客户端把脚本里在本机执行的工具子调用一次性上报，供历史记录还原「代码编排」块的子调用清单：

```
POST /api/v1/agents/client/tool/sub-calls
Content-Type: application/json

{
  "flow_id": "flow-1",
  "session_id": "session-1",
  "run_id": "run-1",
  "call_id": "call-1",
  "sub_calls": [
    {
      "sub_call_id": "…",
      "name": "c_local_read_file",
      "arguments": { "path": "a.txt" },
      "status": "success",
      "duration_ms": 12
    },
    {
      "sub_call_id": "…",
      "name": "c_local_write_file",
      "arguments": { "path": "b.txt" },
      "status": "error",
      "error": "disk full",
      "duration_ms": 3
    }
  ]
}
```

- 只能在 `run_code` 结果回调之前上报，之后服务端不再接受补挂。
- 服务端工具调用由服务端自己记录，不在 `sub_calls` 里；被客户端拒绝的本机调用（超出次数上限、对话控制工具、未知工具）按 `error` 上报。
- 重复上报的子调用服务端会跳过；上报失败不影响 `run_code` 的结果。
- `arguments` 过长时客户端会截断并标记，`error` 最长 2000 字符。

### 结果与超时

`run_code` 的结果按[第三节](#三、回调执行结果)回调，`result` 是脚本 `return` 值的 JSON 序列化结果；超过 64 KB 时改为 `{ "text": "…", "truncated": true, "max_bytes": 65536 }`。

服务端下发 `run_code` 调用时在负载里附带 `timeout_seconds`，客户端的脚本执行预算取 `min(脚本申请的 timeout, timeout_seconds − 30 秒)`，下限 1 秒。脚本超时、被取消或抛出异常时，客户端回调失败结果，错误信息面向模型。

:::tip 与挂起回填的配合
`run_code` 带 `waiting_for_response: true`，客户端在等待审批或脚本执行期间可按[五、挂起与回填](#五、挂起与回填-长耗时-人工审批)先回调 SUSPEND，避免等到服务端超时。
:::

## 错误处理清单

| 现象 | 可能原因 | 处理 |
|------|----------|------|
| 模型不调用工具 | description 不清晰 / 未列入 `available_tools` | 优化 description，检查白名单 |
| 回调返回 400「错误的请求」 | `flow_id` 不存在或拼写错误 | 核对 flow_id |
| 回调返回 403 | 当前用户无权访问该 Flow 所属 App | 检查认证身份与 App 授权 |
| 回调被忽略 | 记录状态已非 pending（超时或重复回调） | 检查执行耗时，避免重复回调 |
| 服务端提示调用超时 | 客户端未回调或执行过久 | 确保失败也回调；长任务改为 [SUSPEND 挂起](#五、挂起与回填-长耗时-人工审批) |
| `suspend` 回调返回 400 | 记录已成功/失败/超时/取消，或重复挂起时 `correlation_id` 不一致 | 核对 `callrecords` 状态；重放挂起须沿用首次的 `correlation_id` |
| 回填返回 409 `agent_loop_not_waiting` | 智能体循环已取消/过期，结果只归档不恢复 | 检查会话运行状态，无需重复提交 |
| 回填返回 409 `agent_loop_submit_rejected` | 同一 `submission_id` 提交了不同内容 | 为每次审批结论生成新的 `submission_id` |
| 回填返回 409 `approval_vote_required` | 调用声明了多人会签，不能由单一入口直接回填 | 审批人改用投票端点（5.5） |
| 投票返回 409 `approval_already_voted` | 同一审批人改投了另一决定 | 刷新计票；已投不可更改 |
| 外部回填返回 401 | 未携带 `X-Taiyi-Result-Token`，或 `x-app-id` 非服务账号 | 二选一凭据必须通过 |
| WebSocket 关闭码 4009 | 同会话并发执行冲突 | 等待上一轮结束或更换 session_id |

## 相关文档

- [流式对话 API](/integration/stream-api) — 工具声明字段所在的请求契约
- [WebSocket 接口](/integration/websocket-api) — 协同通道上的任务分发
- [REST API 参考](/integration/rest-api) — 挂起回填与待审批查询端点索引
- [JS SDK 集成](/integration/jssdk) — `registerTool` 使用方式
- [MCP 工具开发](/skill-development/mcp-tools) — 开发标准 MCP 工具
- [客户端工具开发](/skill-development/client-tools) — 客户端工具开发指南
