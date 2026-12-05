# AI 分流规则（按产品拆分）

国外 AI 服务分流规则，按**产品/厂商**拆分为 13 份，每份提供两种格式：

- `<产品>.yaml` —— Clash / Stash 系（`# NAME` / `# UPDATED` / `payload:` / `- ` 列表项）
- `<产品>.list` —— 纯文本（Loon / Surge / QuantumultX 直接引用）

两者内容完全一致（同一份归属表生成，脚本校验逐条对齐）。

## 一、文件清单

| 产品 | 条数 | 覆盖 |
|---|---:|---|
| `openai` | 22 | OpenAI / ChatGPT / Sora |
| `anthropic` | 13 | Anthropic / Claude |
| `google` | 69 | Gemini / DeepMind / NotebookLM / AI Studio / Labs / Antigravity |
| `xai` | 6 | xAI / Grok |
| `meta` | 14 | Meta AI / Llama |
| `microsoft` | 9 | Microsoft Copilot / Bing AI |
| `github-copilot` | 6 | GitHub Copilot |
| `perplexity` | 5 | Perplexity |
| `ai-coding` | 42 | Cursor / Cline / Replit / Bolt / v0 / Amazon Q / Zed 等 |
| `ai-creative` | 23 | Runway / Suno / Firefly / HeyGen / Pika 等 |
| `ai-platform` | 28 | HuggingFace / Together / Replicate / Mistral / Poe 等 |
| `ai-app` | 11 | Character.AI / Pi / Grammarly / Otter 等 |
| `ai-common` | 13 | Arkose 反爬 / LiveKit / MCP / Apple 智能中转 |
| `ai-all` | 261 | 以上合并，给只想引一处的场景 |

每个文件内部按产品线用 `# >` 小标题分区（如 `google.yaml` 分为 Gemini 网页端 / AI Studio / NotebookLM / API 与后端 / 实验产品 / DeepMind / Gemma）。

## 二、格式选择

| 客户端 | 用哪个 | 引用写法 |
|---|---|---|
| Loon | `.list` | `URL,policy=策略组,tag=AI-xxx,enabled=true` |
| Surge | `.list` | `RULE-SET,URL,策略组` |
| QuantumultX | `.list` | `URL, tag=AI-xxx, force-policy=策略组, opt-parser=true` |
| Clash / Mihomo / Stash | `.yaml` | `type: http`、`behavior: classical`、`path` 指向该文件 |

`.yaml` 是 Clash 系规则集的 `payload` 语法，Surge / Loon / QuanX 的远程规则读取的是纯文本行，不解析 `payload:` 与 `- ` 前缀，因此这两套必须分开存放、分别引用。

## 三、分发地址

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/<文件名>
```

例：
- `https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/anthropic.list`
- `https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/anthropic.yaml`

`fastly` 节点实测最快（0.7–1.0s），备选 `gcore.jsdelivr.net`。jsDelivr 对 `@main` 有约 12 小时缓存，需即时生效就把 `@main` 换成 commit 短 SHA。

## 四、分组的实际用途

按产品拆开的唯一意义是**让不同产品走不同节点**：

| 需求 | 做法 |
|---|---|
| Claude 频繁封号，需固定原生 IP | `anthropic` 单独指向低倍率美国节点组 |
| Gemini 要求日本/新加坡地区 | `google` 指向日本组 |
| AI 编程工具流量大，走便宜节点 | `ai-coding` 指向低倍率组 |
| 只在意主流对话产品 | 只引 `openai` / `anthropic` / `google` |

## 五、维护

由 `_split_vendor.py` 从源清单按域名归属生成。归属表 `BUCKETS`、分区表 `SECTIONS` 均在脚本内，域名匹配为「等于 / 子域 / 父域」三向匹配（避免 `pplx.ai` 被 `x.ai` 吃掉）。脚本强制校验：每条规则有且只有一个产品归属、每个产品内每条规则有且只有一个分区，否则拒绝写出。

新增产品时在对应产品族里加 token、必要时补分区，重跑即可，两种格式同步更新。

## 六、口径

- 只收**国外 AI**。国内团队产品（字节系 Coze / Cici / Trae、Manus 等）与国内可直连服务（Groq、OpenRouter、Midjourney）不在其中。
- 已剔除非 AI 通用服务（Stripe / Sentry / Datadog / Intercom / Auth0 / Cloudflare 等整站规则）。
- Apple 系统域名（`siri.apple.com`、`guzzoni.apple.com`）不并入，避免影响中文 Siri 与来电筛选；仅保留 Apple 智能的 ChatGPT 中转域名，归在 `ai-common`。
