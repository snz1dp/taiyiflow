# 厂商 / 集成商快速上手

> 目标：2 小时内搭建一个最小集成 Demo，验证太乙智启可以嵌入你的产品。
> 前提：你已获取太乙智启的部署环境或开发授权。

## 厂商集成全景

```mermaid
graph LR
    A["你的产品前端"] -->|"JS SDK / API"| B["太乙智启后端"]
    B -->|"调用"| C["大模型"]
    B -->|"检索"| D["知识库"]
    B -->|"执行"| E["工具/技能"]
    A -->|"展示"| F["终端用户"]
```

作为厂商，你的核心工作是：**把太乙智启的 AI 能力，包装成你产品的一部分**。

## 第 1 步：明确集成模式（10 分钟）

| 集成模式 | 适合场景 | 复杂度 |
|----------|----------|--------|
| **嵌入式对话** | 在你的产品里加一个 AI 对话窗口 | ⭐ 低 |
| **API 后端集成** | 你的后端调用太乙智启，前端自己渲染 | ⭐⭐ 中 |
| **流程编排集成** | 在你的业务流程中嵌入 AI 节点 | ⭐⭐⭐ 高 |
| **OEM 整体交付** | 把太乙智启作为你方案的一部分交付给客户 | ⭐⭐⭐ 高 |

:::tip 建议
第一次集成，从「嵌入式对话」开始，最快看到效果。
:::

## 第 2 步：搭建开发环境（20 分钟）

### 方式 A：使用已有部署环境

向太乙智启团队或你的客户获取：
- API 地址
- 开发者 Token
- 可用的智能体（Flow）列表

### 方式 B：本地搭建开发环境

```bash
# 克隆并启动（参考管理员部署指南）
git clone https://github.com/snz1/taiyiflow.git
cd taiyiflow
cp .env.example .env
# 编辑 .env 配置模型 API Key
docker compose up -d
```

## 第 3 步：跑通核心 API（30 分钟）

### 3.1 准备认证凭据

从部署环境的登录流程或 XEAI 用户中心获取 access token，通过 `Authorization: Bearer YOUR_TOKEN` 传递。私有化独立部署也可能使用网关注入的用户凭据头，具体以环境配置为准。完整规则见[认证与鉴权](/integration/authentication)。

### 3.2 流式对话

```bash
curl -N -X POST "http://localhost:7860/api/v1/run/my-flow/stream" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "input_value": "你好",
    "request_type": "ask",
    "session_id": "vendor-demo-001"
  }'
```

将 `my-flow` 替换为智能服务 ID 或名称。响应中 `message` 事件的 `data.chunk` 是文本分片，`close` 表示本次输出结束。

### 3.3 保持会话上下文

后续请求继续携带相同的 `session_id`，即可在同一上下文中多轮对话。需要按项目或设备归类会话时，使用[会话分组接口](/reference/api/session)。

## 第 4 步：嵌入前端页面（30 分钟）

### 使用 JS SDK（最快）

```html
<!DOCTYPE html>
<html>
<head>
  <title>我的产品 - AI 助手</title>
</head>
<body>
  <div id="taiyi-chat" style="width: 400px; height: 600px;"></div>

  <script src="https://snz1.cn/taiyi/jssdk/umd/taiyiflow.js"></script>
  <script>
    const sdk = new TaiyiSDK({
      agentUrl: 'https://your-platform/taiyi/chat/my-flow',
      containerMode: true,
      containerSelector: '#taiyi-chat',
      origin: 'https://your-platform'
    });
  </script>
</body>
</html>
```

将 `agentUrl` 和 `origin` 替换为实际对话页地址与站点源。JS SDK 通过 iframe 嵌入智能体前端，登录态由对话页的 Cookie 或平台 SSO 建立，不在 SDK 初始化参数中传递后端 token。

### 使用 API 自定义 UI

如果你需要完全自定义界面，参考 [流式对话 API](/integration/stream-api) 自行实现前端渲染。

## 第 5 步：验证 Demo（20 分钟）

验收清单：

- [ ] 对话窗口正常显示在你的页面中
- [ ] 发送消息后收到流式回复
- [ ] 品牌色 / Logo 已替换为你的
- [ ] 会话可以保持上下文（多轮对话）
- [ ] 错误场景有友好提示（网络断开、Token 过期）

## 厂商关注的关键问题

| 问题 | 答案 | 详细文档 |
|------|------|----------|
| 能否贴牌？ | 支持白标定制，替换品牌元素 | [白标定制](/vendor-guide/white-label) |
| 多租户怎么隔离？ | 支持数据/配额/品牌三层隔离 | [多租户架构](/vendor-guide/multi-tenancy) |
| 如何计费？ | 支持按调用量/席位/时间多种模型 | [计费与配额](/vendor-guide/billing-and-quota) |
| 客户数据在哪？ | 私有化部署，数据在客户环境 | [数据安全设计](/vendor-guide/product-building#数据安全设计) |
| 能否离线交付？ | 支持完全离线部署 | [离线部署要点](/vendor-guide/oem-distribution#离线部署要点) |

## ✅ 里程碑达成

- [x] 明确了集成模式
- [x] 跑通了核心 API（认证 + 流式对话 + 会话管理）
- [x] 成功在页面中嵌入对话组件
- [x] 完成 Demo 验收清单

## 下一步

- 🏢 深入了解厂商集成 → [厂商指南](/vendor-guide/)
- 🔌 完整集成文档 → [集成方式总览](/integration/overview)
- 📐 多租户设计 → [多租户架构](/vendor-guide/multi-tenancy)
- 💰 商业模式设计 → [计费与配额](/vendor-guide/billing-and-quota)
