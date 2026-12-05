# AI 分流规则（按产品拆分）

国外 AI 服务分流规则，按**产品/厂商**拆分为 13 份，可整组引用，也可只引其中几份。

## 一、文件清单

| 文件 | 条数 | 覆盖产品 |
|---|---:|---|
| `openai.list` | 22 | OpenAI / ChatGPT / Sora |
| `anthropic.list` | 13 | Anthropic / Claude |
| `google.list` | 69 | Gemini / DeepMind / NotebookLM / AI Studio / Labs / Antigravity |
| `xai.list` | 6 | xAI / Grok |
| `meta.list` | 14 | Meta AI / Llama |
| `microsoft.list` | 9 | Microsoft Copilot / Bing AI |
| `github-copilot.list` | 6 | GitHub Copilot |
| `perplexity.list` | 5 | Perplexity |
| `ai-coding.list` | 42 | AI 编程工具（Cursor / Cline / Replit / Bolt / v0 / Amazon Q / Zed 等） |
| `ai-creative.list` | 23 | 生成式创作（Runway / Suno / Midjourney 系 / Firefly / HeyGen 等） |
| `ai-platform.list` | 28 | 模型托管与推理平台（HuggingFace / Together / Replicate / Mistral / Poe 等） |
| `ai-app.list` | 11 | 消费级 AI 应用（Character.AI / Pi / Grammarly / Otter 等） |
| `ai-common.list` | 13 | 跨厂商共用基础设施（Arkose 反爬 / LiveKit 实时通信 / MCP / Apple 中转） |
| `ai-all.list` | 261 | **上述 13 份的合并结果**，给只想引一行的场景用 |

- 合计 261 条（分文件合计 = `ai-all.list` 条数）。
- 格式：`DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD`，**不带策略名**，策略在客户端引用处指定，因此同一份文件可被 Loon / Surge / QuantumultX 共用。
- `ai-all.list` 由脚本自动生成，请改分文件，不要手改聚合文件。

## 二、分发地址

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/<文件名>
```

`fastly` 节点实测最快（0.6s）。备选 `gcore.jsdelivr.net`、`cdn.jsdelivr.net`。
jsDelivr 对 `@main` 有约 12 小时缓存，改完需即时生效就把 `@main` 换成具体的 commit 短 SHA。

## 三、三端引用方法

### 方案 A：整组引用（13 行）

Loon `[Remote Rule]`：

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/openai.list,policy=美国手动策略,tag=AI-OpenAI,enabled=true
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/anthropic.list,policy=美国手动策略,tag=AI-Claude,enabled=true
...（按需增减）
```

Surge `[Rule]`：

```
RULE-SET,https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/openai.list,🍟 OpenAI
RULE-SET,https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/anthropic.list,🍲美国
...（按需增减）
```

QuantumultX `[filter_remote]`：

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/openai.list, tag=AI-OpenAI, force-policy=人工智能, opt-parser=true, enabled=true
...（按需增减）
```

### 方案 B：整包引用（1 行）

把上面的文件名换成 `ai-all.list`，策略组填一个即可。改动最小，但失去分组控制能力。

## 四、分组的实际用途

按产品拆开的唯一意义是**让不同产品走不同节点**。常见组合：

| 需求 | 做法 |
|---|---|
| Claude 频繁封号，需要固定原生 IP | `anthropic.list` 单独指向某个低倍率美国节点组 |
| Gemini 要求日本/新加坡地区 | `google.list` 指向日本组 |
| AI 编程工具流量大，走便宜节点 | `ai-coding.list` 指向低倍率组 |
| 只在意主流对话产品，其余走默认代理 | 只引 `openai` / `anthropic` / `google` 三份 |

## 五、维护

规则由 `_split_vendor.py` 从源清单按域名归属生成，归属表写在脚本里的 `BUCKETS`（顺序即优先级，域名匹配为「等于 / 子域 / 父域」三向匹配，避免 `pplx.ai` 被 `x.ai` 误吃）。新增产品时在对应桶里加 token 后重跑即可，脚本会校验「每条规则有且只有一个归属」。

## 六、口径

- 只收**国外 AI**。国内团队产品（字节系 Coze / Cici / Trae、Manus 等）与国内可直连服务（Cursor 部分、Groq、OpenRouter、Midjourney）不在其中。
- 已剔除非 AI 通用服务（Stripe / Sentry / Datadog / Intercom / Auth0 等）。
- Apple 系统域名（`siri.apple.com`、`guzzoni.apple.com`）不并入，避免影响中文 Siri 与来电筛选；仅保留 Apple 智能的 ChatGPT 中转域名，放在 `ai-common.list`。
