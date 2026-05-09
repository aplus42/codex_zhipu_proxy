# codex_zhipu_proxy

OpenAI Responses API <-> 智谱 (Zhipu) Chat API 流式转发代理。让 Codex IDE / Codex CLI 通过 cc-switch 接入智谱 GLM 系列模型，支持完整的工具调用（Function Calling）。

> **参考项目**: 本项目基于 [codex_deepseek_proxy](https://github.com/Nigel211/codex_deepseek_proxy) 修改而来，将后端从 DeepSeek 替换为智谱 AI (Zhipu/GLM)。

## 功能

- 将 Codex 发出的 OpenAI Responses API 请求翻译为智谱 Chat Completions API
- **完整支持 Function Calling**：工具定义透传、并行工具调用合并、tool 消息排序
- 将智谱的 SSE 流式响应翻译回 Responses API 语义事件（含 function_call 事件）
- 自动修复消息顺序：Codex 注入的系统消息（如审批通知）会被重排，确保 tool 消息紧跟 assistant 消息
- 支持 `reasoning_content`（智谱深度思考模型的思考过程回传）
- 支持 cc-switch 模型选择（请求中的 model 字段优先）
- JWT Token 自动生成与缓存：智谱 API Key（`{id}.{secret}` 格式）自动转换为 JWT，带 1 小时缓存和提前刷新
- API Key 优先级：系统环境变量 > `.env` 文件 > 首次交互输入
- 已测试模型：`glm-5.1`（深度思考）、`glm-4-plus`、`glm-4-flash` 等

## 环境要求

- Python >= 3.9
- 智谱 API Key（[获取地址](https://open.bigmodel.cn/usercenter/apikeys)）

## 快速开始

### 1. 安装依赖

```bash
git clone https://github.com/<your-username>/codex_zhipu_proxy.git
cd codex_zhipu_proxy
pip install -r requirements.txt
```

### 2. 配置 API Key

复制 `.env.example` 为 `.env`，填入你的 API Key：

```bash
cp .env.example .env
```

编辑 `.env`：

```
ZHIPU_API_KEY=your-id.your-secret
```

也可以通过系统环境变量设置：

```bash
export ZHIPU_API_KEY=your-id.your-secret
```

### 3. 启动代理

```bash
python codex_proxy.py
```

首次运行如果没有配置 API Key，会在命令行引导你输入（输入时内容被遮蔽），自动保存到同目录 `.env` 文件。

启动后输出：

```
codex_zhipu_proxy starting ...
   Endpoint: http://127.0.0.1:5000
   Model:    glm-4-plus
   Key:      .env
   Debug:    OFF
   Routes:   /responses, /v1/responses, /v1/chat/completions
```

### 4. 配置 cc-switch

在 cc-switch 中将模型路由地址设为：

```
http://127.0.0.1:5000
```

代理注册了三个路由，cc-switch 会自动适配：

- `/responses`
- `/v1/responses`
- `/v1/chat/completions`

## 配置说明

所有配置通过环境变量或 `.env` 文件设置（环境变量优先级更高）。

| 变量 | 必填 | 默认值 | 说明 |
|------|------|--------|------|
| `ZHIPU_API_KEY` | **是** | - | 智谱 API 密钥（格式: `{id}.{secret}`） |
| `ZHIPU_MODEL` | 否 | `glm-4-plus` | 默认模型名称，cc-switch 中指定的模型会覆盖此值 |
| `ZHIPU_URL` | 否 | `https://open.bigmodel.cn/api/coding/paas/v4/chat/completions` | 智谱 API 地址 |
| `ZHIPU_DEBUG` | 否 | `0` | 设为 `1` 开启请求日志，输出到 `proxy_debug.log` |

### API Key 设置方式（按优先级）

1. **系统环境变量**（推荐）：`export ZHIPU_API_KEY=your-id.your-secret`
2. **`.env` 文件**：在脚本同目录创建 `.env`，写入 `ZHIPU_API_KEY=your-id.your-secret`
3. **交互输入**：首次启动时提示输入，自动保存到 `.env`

### 支持的模型

| 模型 | 说明 |
|------|------|
| `glm-5.1` | 最新深度思考模型，支持 reasoning_content |
| `glm-4-plus` | 高质量模型（默认） |
| `glm-4-flash` | 快速响应 |
| `glm-4` | 标准模型 |
| `glm-4-long` | 长上下文 |
| `glm-4-air` | 性价比模型 |

## 架构

```
Codex IDE/CLI          cc-switch            codex_zhipu_proxy          智谱 API
─────────────          ─────────            ────────────────           ────────
Responses API ────→  路由转发  ────→  格式转换 (Responses→Chat)  ────→  /v4/chat/completions
SSE Stream    ←────   透传     ←────  格式转换 (Chat→Responses)   ←────  SSE Stream
                                       JWT Token 生成与缓存
```

本代理完整实现了 OpenAI Responses API 的 SSE 语义事件流，支持文本和函数调用两种输出：

**纯文本响应：**
```
response.created → response.in_progress → response.output_item.added
 → response.content_part.added → response.output_text.delta (×N)
 → response.output_text.done → response.content_part.done
 → response.output_item.done → response.completed
```

**函数调用响应：**
```
response.created → response.in_progress
 → response.output_item.added (type: function_call)
 → response.function_call_arguments.delta (×N)
 → response.function_call_arguments.done
 → response.output_item.done → response.completed
```

## 工具调用兼容性

代理处理了智谱 Chat Completions API 与 OpenAI Responses API 之间的以下差异：

| 问题 | 处理方式 |
|------|----------|
| 工具定义格式不同 | 将 Responses API 扁平格式转为 Chat API 嵌套 `function` 格式，清除 `strict` 和 `additionalProperties` 字段 |
| 并行工具调用 | 将 Codex 的多个连续 `function_call` 项合并为单个 assistant 消息（含多个 `tool_calls`） |
| 消息顺序 | 智谱要求 tool 消息紧跟对应的 assistant 消息；代理自动将 Codex 插入的 system 消息移到 assistant 之前 |
| 认证方式 | 智谱 API Key（`{id}.{secret}`）自动转换为 JWT Token，带缓存和自动刷新 |
| 深度思考 | `glm-5.1` 等模型的 `reasoning_content` 自动透传，无需额外配置 |

## 与 codex_deepseek_proxy 的主要差异

| 特性 | codex_deepseek_proxy | codex_zhipu_proxy |
|------|---------------------|-------------------|
| 后端 API | DeepSeek | 智谱 (Zhipu/GLM) |
| API 地址 | `api.deepseek.com` | `open.bigmodel.cn` |
| 默认模型 | `deepseek-v4-pro` | `glm-4-plus` |
| 认证方式 | Bearer Token 直接使用 | API Key → JWT Token（自动生成） |
| 思考模式 | 禁用 `thinking` 参数 | 不传 `thinking` 参数，深度思考自动兼容 |

## 常见问题

**Q: 启动后 Codex 无响应？**

检查 `ZHIPU_API_KEY` 是否正确设置。开启 `ZHIPU_DEBUG=1` 后查看 `proxy_debug.log`。

**Q: 如何更换模型？**

在 cc-switch 中更改模型名，代理会自动透传。或设置 `ZHIPU_MODEL=glm-4-flash` 作为默认。

**Q: 工具调用报 400 错误？**

检查 `proxy_debug.log` 中的错误详情。常见原因：智谱账户余额不足、模型不支持工具调用、或请求体过大。

**Q: JWT Token 如何工作？**

智谱 API Key 格式为 `{id}.{secret}`，代理会自动将其转换为 JWT Token（有效期 1 小时），并在过期前 60 秒自动刷新，无需手动处理。

**Q: 是否需要安装 Python？**

是，需要 Python 3.9 及以上。依赖安装后启动代理即可。

## 项目结构

```
codex_zhipu_proxy/
├── codex_proxy.py      # 主代理文件
├── requirements.txt    # Python 依赖
├── .env.example        # 配置示例
├── .gitignore
├── LICENSE             # MIT 许可证
└── README.md           # 本文件
```

## 致谢

- [codex_deepseek_proxy](https://github.com/Nigel211/codex_deepseek_proxy) - 本项目的原始参考实现

## License

MIT
