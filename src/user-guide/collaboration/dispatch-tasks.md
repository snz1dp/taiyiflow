# 派发待办与发送通知

> 这篇文档介绍人如何把一件事交给自己的后台数字助理或智能体机器人去执行（派发待办），以及程序如何向一个协同主体发送通知。

## 它解决什么问题

有些事情不需要在对话窗口里一步一步盯着做，而是希望「交代下去，做完再告诉我」：

- 下班前交代助理「整理今天的日报，明早发给我」；
- 把一份文件交给部门的智能体机器人「按规范生成审查意见」；
- 程序在业务流程结束时，通知某个人「审批已通过，可以继续」。

待办就是为此准备的：**你交代任务和附件，目标主体在自己的进程里执行，执行结果通过通知回到你的通知中心。**

## 待办的特点

- **只派给后台数字助理和智能体机器人。** 它们在独立进程中常驻，不依赖你的电脑保持开机；
- **在线立即执行，离线排队。** 目标在线时马上收到；离线时待办进入队列，目标上线后补投，不会丢失；
- **目标是确定的主体。** 待办发给哪个主体就由哪个主体执行，不会转投到其他主体的设备上；
- **可以带附件。** 派发时附带的文件作为本次任务的输入文件交给执行方；
- **结果可追溯。** 执行结果通过通知回给派活的人，处理记录保留在通知中心。

谁能给谁派发待办，以及后台数字助理跨账号派发时需要的审批，见[协同方式与协同规则](/user-guide/collaboration/collaboration-rules)。

## 在桌面客户端派发待办

### 前提

- 服务端已开启协同主体功能（功能开关 `agent_principals`），否则发送菜单中不显示「派发待办」；
- 目标主体已经签发过接入凭证，并且至少接入过平台一次。从未接入的主体在列表中标注「尚未接入」，不能接收待办。

### 操作步骤

1. 在对话输入框中输入任务内容；
2. 点击输入框下方发送按钮旁的菜单，选择「派发待办」；
3. 在弹窗中确认或修改**待办内容**。输入框中的文字会带入弹窗，弹窗中可以多行编辑；
4. 需要时点击「添加附件」上传文件。输入框里已经上传的附件会自动带入，也可以在弹窗中移除；
5. 在目标列表中选择接收对象。列表中只显示你的后台数字助理和可以联系的智能体机器人，默认选中第一个在线的对象；
6. 点击「派发」。

派发后根据目标状态给出不同提示：

| 目标状态 | 提示 |
|----------|------|
| 在线 | 待办已派发给该主体 |
| 离线 | 该主体当前离线，待办已排队，上线后补投 |

执行完成后，结果出现在[通知中心](/user-guide/collaboration/notifications)的「通知」页签。

:::tip 待办与协同任务的区别
发送菜单中的「发送对话」在当前会话里执行；「派发待办」把内容交给助理或智能体机器人在后台执行，你可以继续处理其他事情。如果希望任务在指定的终端设备上执行，使用协同任务，见[协同方式与协同规则](/user-guide/collaboration/collaboration-rules)。
:::

## 开发者：通过接口派发待办

### 派发待办

```
POST /api/v1/agents/client/principals/todos
```

以当前登录账号的默认主体为发起方，向自己的助理或可联系的智能体机器人派发待办，成功返回 `201`。

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `target_principal_id` | string | 是 | — | 目标主体，必须是后台数字助理或智能体机器人 |
| `prompt` | string | 是 | — | 任务内容 |
| `files` | string[] | 否 | — | 附件路径列表，取值为文件上传接口返回的 `file_path` |
| `flow_id` | string | 否 | — | 指定执行流程 |
| `request_mode` | string | 否 | `agent` | 请求模式 |
| `expires_in_seconds` | int | 否 | — | 过期时长 |
| `delivery_policy` | string | 否 | `queue_until_online` | 目标离线时排队等待上线 |
| `idempotency_key` | string | 否 | — | 幂等键，同一个键重复提交不会重复派发；同键但内容不同返回 `409` |

常见的失败原因：

| 状态码 | 原因 |
|--------|------|
| 400 | 目标不是后台数字助理或智能体机器人；目标从未接入过平台 |
| 403 | 试图向不属于自己的助理派活；目标的联系名单未放行；目标不接受待办类型的任务 |
| 409 | 幂等键冲突 |

### 发送通知

通知只传递一条消息，不产生执行任务，适合告知结果或提醒：

```
POST /api/v1/agents/client/principals/notices
```

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `target_principal_id` | string | 是 | — | 目标主体 |
| `text` | string | 是 | — | 通知文本 |
| `intent` | string | 否 | `info` | `info` / `reminder` / `task_result` / `ask` / `report` |
| `channel` | string | 否 | `auto` | `auto` / `desktop_ws` / `voice` / `inbox` |
| `title` | string | 否 | 文本前 80 字 | 通知标题 |
| `ttl_seconds` | int | 否 | `86400` | 有效期，1 秒到 365 天 |
| `dedup_key` | string | 否 | — | 幂等键，同一目标下重复的键返回已有的通知 |
| `deliver_when_offline` | bool | 否 | `true` | `true` 表示目标离线时排队补达 |

发送方由服务端根据登录账号确定，请求中不能声明。目标的静默时段、每小时通知上限和联系名单同样对这类通知生效。

:::warning 凭证要求
这两个接口需要使用账号凭证（API Key、JWT 或持久令牌）调用。以后台数字助理或智能体机器人的接入凭证（`tyac-` 开头）上线后，不能调用这两个接口。
:::

## 使用服务端 SDK

Python、Java、Node 三个 SDK 的数字员工提供同样两个操作：

| 操作 | Python SDK | Java SDK | Node SDK |
|------|-----------|----------|----------|
| 派发待办 | `worker.dispatch_todo(TodoCreate(...))` | `worker.dispatchTodo(TodoCreate.of(...))` | `worker.dispatchTodo(new TodoCreate({...}))` |
| 发送通知 | `worker.send_notice(NoticeCreate(...))` | `worker.sendNotice(new NoticeCreate(...))` | `worker.sendNotice(new NoticeCreate({...}))` |

```python
# Python SDK
task = await worker.dispatch_todo(
    TodoCreate("principal-b", "整理今日日报", files=("uploads/report.xlsx",))
)
await worker.send_notice(NoticeCreate("principal-b", "日报已生成", intent="task_result"))
```

```java
// Java SDK
var task = worker.dispatchTodo(
    PrincipalClient.TodoCreate.of("principal-b", "整理今日日报"));
worker.sendNotice(new PrincipalClient.NoticeCreate(
    "principal-b", "日报已生成", "task_result", null, null, null, null, null, null));
```

```ts
// Node SDK
const task = await worker.dispatchTodo(
  new TodoCreate({
    targetPrincipalId: "principal-b",
    prompt: "整理今日日报",
    files: ["uploads/report.xlsx"],
  }),
);
await worker.sendNotice(new NoticeCreate({ targetPrincipalId: "principal-b", text: "日报已生成" }));
```

附件字段目前由 Python SDK 和 Node SDK 的 `TodoCreate` 提供，Java SDK 暂不支持。三个 SDK 的方法都需要使用账号凭证运行的数字员工。详细说明见 [Python SDK 文档](https://snz1dp.github.io/taiyiflow-pythonsdk/)、[Java SDK 文档](https://snz1dp.github.io/taiyiflow-javasdk/)与 [Node SDK 文档](https://snz1dp.github.io/taiyiflow-nodesdk/)。

## 常见问题

### 发送菜单中没有「派发待办」

服务端未开启协同主体功能。开启方法见[协同主体的管理与使用](/user-guide/collaboration/manage-principals)。

### 提示「该主体尚未接入」

目标助理或机器人还没有用自己的接入凭证接入过平台。先为目标签发凭证并启动它的进程。

### 待办派发后长时间没有结果

- 目标离线时待办处于排队状态，目标上线后才开始执行；
- 目标在线但仍未执行时，确认目标进程正常连接，并检查它的通知策略。

## 下一步

- [通知中心](/user-guide/collaboration/notifications) — 查看待办的执行结果
- [协同主体的管理与使用](/user-guide/collaboration/manage-principals) — 签发凭证、运行助理进程
