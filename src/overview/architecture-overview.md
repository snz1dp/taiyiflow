# 技术架构概览

> 这篇文档帮助技术决策者和集成开发者在 5 分钟内理解太乙智启的系统组成、模块职责和数据流向。

## 整体架构

太乙智启采用**前后端分离 + 分布式任务队列**的架构，核心设计原则：

- **模型无关**：通过统一模型供应层对接任意大模型，切换模型不改业务代码
- **存储无关**：向量存储、关系数据库均可替换，不绑定特定厂商
- **水平可扩展**：工作节点独立部署，按需增减

```mermaid
graph TB
    subgraph 用户接入层
        A["桌面客户端"]
        B["Web 对话界面"]
        C["CLI 终端 / 协同 Worker"]
        D["JS SDK 嵌入"]
        E["REST / SSE / WebSocket API"]
        U["Python / Java / Node SDK"]
    end

    subgraph 后端服务层
        F["API 网关"]
        G["会话与对话服务"]
        H["智能体运行时"]
        I["流程编排引擎"]
        J["技能与工具服务"]
        K["定时任务调度"]
    end

    subgraph AI 能力层
        L["统一模型供应"]
        M["RAG 检索管线"]
        N["MCP 工具协议"]
        O["语音识别 / 合成"]
    end

    subgraph 数据与存储层
        P["关系数据库"]
        Q["向量数据库"]
        R["对象存储"]
        S["Redis 缓存/队列"]
    end

    subgraph 异步任务层
        T["Celery Worker"]
    end

    A & B & C & D & E & U --> F
    F --> G
    G --> H
    H --> I
    H --> J
    F --> K
    H --> L
    H --> M
    J --> N
    G --> O
    I --> P
    M --> Q
    G --> R
    T --> S
    K --> T
```

## 产品组件

| 组件 | 技术栈 | 职责 | 部署形态 |
|------|--------|------|----------|
| **后端服务** | Python 3.12 / FastAPI | 核心引擎：对话、编排、检索、工具调用 | 单机或 K8s 集群 |
| **管理后台** | Vue 3 + Quasar 2 | 可视化流程设计器、用户/模型/知识库管理 | 静态资源，Nginx 托管 |
| **智能体前端** | Vue 3 + Quasar 2 | 员工日常对话入口（Web 版） | 静态资源，Nginx 托管 |
| **桌面客户端** | Electron + Vue 3 + Quasar 2 | 智能体应用与插件宿主、本地文件操作、浏览器自动化、语音交互 | 用户本机安装 |
| **CLI 工具** | Go + Bubble Tea | 终端任务、本地工具、技能/MCP、定时任务与协同 Worker | 用户本机或常驻开发机 |
| **工作节点** | Python / Celery | 长时间耗时任务（文档解析、批量处理） | 独立部署，可水平扩展 |
| **JS SDK** | TypeScript | 将对话能力嵌入第三方 Web 系统 | 由集成方引入 |
| **Python SDK** | Python 3.11+ / asyncio | 后台多会话、工具与 MCP、执行恢复、数字员工 | 集成方后台或 Worker 进程 |
| **Java SDK** | Java 21+ 运行时 / 虚拟线程 | 后台多会话、工具与 MCP、数字员工、Spring Boot 集成 | 集成方后台或 Worker 进程 |
| **Node SDK（预览）** | TypeScript / Node.js 22+ | 流式对话、多会话、工具与 MCP、数字员工；尚未在真实平台完成联调 | 集成方后台或 Worker 进程 |

## 后端核心模块

后端按职责划分为以下服务模块：

| 模块 | 职责说明 |
|------|----------|
| **API 层** | RESTful 接口 + SSE 流式推送 + WebSocket 实时通道 |
| **会话服务** | 会话生命周期管理、消息持久化、上下文窗口裁剪 |
| **智能体运行时** | 提示词组装、工具调度、多轮推理循环、子任务分发 |
| **流程编排引擎** | 图结构（Graph → Vertex → Edge → State）驱动的多步骤执行 |
| **统一模型供应** | 统一接口对接 OpenAI 兼容 / 国产大模型，支持多模型并行 |
| **RAG 管线** | 文档加载 → 分片 → 向量化 → 检索 → 重排序 → 注入上下文 |
| **MCP 工具服务** | 实现 Model Context Protocol，让智能体调用外部工具 |
| **技能系统** | SKILL.md 解析、技能注入、技能仓库管理 |
| **智能体应用服务** | 应用声明、版本与安装记录、访问授权，以及提示词、技能和 MCP 策略展开 |
| **定时任务** | Cron / 间隔 / 一次性任务调度，支持独立会话执行 |
| **语音服务** | ASR 语音识别 + TTS 语音合成，支持实时对话 |
| **认证与鉴权** | 用户认证、API Key 管理、多租户隔离 |
| **遥测与追踪** | 调用链追踪、Token 用量统计、性能监控 |

## 数据流：一次对话请求的完整链路

```mermaid
sequenceDiagram
    participant U as 用户客户端
    participant API as API 网关
    participant Sess as 会话服务
    participant Agent as 智能体运行时
    participant LLM as 大模型
    participant Tool as 工具/技能
    participant DB as 数据库

    U->>API: 发送消息（SSE/WebSocket）
    API->>Sess: 创建/恢复会话
    Sess->>DB: 加载历史上下文
    Sess->>Agent: 组装完整提示词
    Agent->>LLM: 流式推理请求
    LLM-->>Agent: 流式返回（含工具调用意图）
    Agent->>Tool: 执行工具调用
    Tool-->>Agent: 返回工具结果
    Agent->>LLM: 携带工具结果继续推理
    LLM-->>Agent: 最终回答（流式）
    Agent-->>API: 逐块推送
    API-->>U: SSE 流式输出
    Agent->>DB: 持久化消息与工具记录
```

## 流程编排引擎

流程编排是太乙智启的核心能力之一，采用**有向图**模型：

| 概念 | 说明 |
|------|------|
| **Graph** | 一个完整的 AI 流程，包含多个节点和连线 |
| **Vertex（节点）** | 一个执行单元：模型调用、知识检索、条件判断、代码执行、工具调用等 |
| **Edge（边）** | 节点间的连接关系，支持条件分支 |
| **State（状态）** | 流程执行过程中的共享数据上下文 |

支持的节点类型：

| 类别 | 示例节点 |
|------|----------|
| 输入/输出 | 文本输入、文件上传、API 触发、文本输出、文件导出 |
| 模型 | 大模型调用（支持任意 Provider）、提示词模板 |
| 检索 | 向量检索、关键词检索、混合检索、重排序 |
| 逻辑 | 条件分支、循环、并行、人工审核 |
| 工具 | MCP 工具、HTTP 请求、代码执行、数据库查询 |
| 数据处理 | 文档解析、文本分片、格式转换 |

## 统一模型供应

太乙智启不绑定任何特定大模型厂商。所有模型调用通过统一的供应接口：

```mermaid
graph TB
    A["统一模型供应接口"] --> B["chat / stream / embed"]
    B --> C["OpenAI 兼容协议"]
    B --> D["国产模型"]
    B --> E["本地模型"]
    C --> F["通义 / 文心 / GLM"]
    D --> G["私有部署"]
    E --> H["LlamaCPP"]
```

- 同一流程中不同节点可使用不同模型
- 切换模型只需修改配置，业务代码零改动
- 支持 Embedding 模型独立配置（检索与生成可用不同厂商）

## RAG 检索管线

```mermaid
graph LR
    A["文档上传"] --> B["文档解析"]
    B --> C["文本分片"]
    C --> D["向量化"]
    D --> E["写入向量库"]
    F["用户提问"] --> G["Query 向量化"]
    G --> H["相似度检索"]
    H --> I["重排序"]
    I --> J["注入上下文"]
    J --> K["大模型生成回答"]
```

| 环节 | 可替换组件 |
|------|-----------|
| 文档解析 | 内置解析器、Pandoc、自定义 Loader |
| 向量数据库 | Milvus（默认）、Chroma、PGVector 等 |
| Embedding 模型 | 任意支持向量化的模型 |
| 检索策略 | 纯向量、纯关键词、混合检索 |

## 部署架构

### 最小部署（单机）

适用于 POC 验证和小团队使用（≤ 20 人）：

| 组件 | 最低配置 |
|------|----------|
| 后端服务 + 管理后台 + 智能体前端 | 4C 8G |
| 关系数据库（PostgreSQL） | 同上或独立 2C 4G |
| 向量数据库（Milvus Lite） | 同上 |
| Redis | 同上 |

### 生产部署（集群）

适用于正式生产环境：

| 组件 | 建议配置 |
|------|----------|
| 后端服务 | 2+ 实例，K8s Deployment |
| 工作节点 | 按任务量独立扩缩 |
| PostgreSQL | 主从或云数据库 |
| Milvus | 独立集群 |
| Redis | 哨兵或集群模式 |
| Nginx / 网关 | 负载均衡 + SSL 终止 |

### 离线部署

太乙智启支持完全离线环境：

- 所有组件容器化，镜像离线导入
- 大模型使用本地部署（如 LlamaCPP、vLLM）
- 无需外网连接，满足等保和信创要求

## 技术栈总览

| 层级 | 技术选型 |
|------|----------|
| 后端框架 | Python 3.12 + FastAPI + Uvicorn |
| 任务队列 | Celery + Redis |
| 数据库迁移 | Alembic + SQLAlchemy |
| 管理前端 | Vue 3 + Quasar 2 |
| 智能体前端 | Vue 3 + Quasar 2 |
| 桌面客户端 | Electron + Vue 3 + Quasar 2 |
| CLI | Go + Bubble Tea |
| 服务端 SDK | Python 3.11+ / Java 21+ 运行时 |
| 向量数据库 | Milvus（默认） |
| 关系数据库 | PostgreSQL |
| 缓存/消息 | Redis |
| 容器化 | Docker + Docker Compose / K8s |

## 下一步

| 你的角色 | 推荐阅读 |
|----------|----------|
| 想快速体验 | [10 分钟体验](/quick-start/for-business-user) |
| 想集成到自己的系统 | [集成方式选型](/integration/overview) |
| 想开发技能扩展能力 | [技能是什么](/skill-development/skill-basics) |
| 想了解 API 细节 | [流式对话接口](/reference/api/stream) |
