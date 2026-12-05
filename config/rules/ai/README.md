# AI 分流规则（按产品拆分）

国外 AI 服务分流规则，按**产品/厂商**拆分为 13 份，文件内按产品线用 `# >` 小标题分区。

分两套：根目录是 `DOMAIN` 语法三端通用版，`qx/` 是 QuantumultX 专用版（`HOST` 原生语法）。

## 一、文件清单

| 文件 | 通用版 | QX 版 | 覆盖 |
|---|---:|---:|---|
| `openai.list` | 22 | 18 | OpenAI / ChatGPT / Sora |
| `anthropic.list` | 13 | 13 | Anthropic / Claude |
| `google.list` | 69 | 51 | Gemini / DeepMind / NotebookLM / AI Studio / Labs / Antigravity |
| `xai.list` | 6 | 6 | xAI / Grok |
| `meta.list` | 14 | 14 | Meta AI / Llama |
| `microsoft.list` | 9 | 8 | Microsoft Copilot / Bing AI |
| `github-copilot.list` | 6 | 6 | GitHub Copilot |
| `perplexity.list` | 5 | 5 | Perplexity |
| `ai-coding.list` | 42 | 42 | Cursor / Cline / Replit / Bolt / v0 / Amazon Q / Zed 等 |
| `ai-creative.list` | 23 | 23 | Runway / Suno / Firefly / HeyGen / Pika 等 |
| `ai-platform.list` | 28 | 28 | HuggingFace / Together / Replicate / Mistral / Poe 等 |
| `ai-app.list` | 11 | 11 | Character.AI / Pi / Grammarly / Otter 等 |
| `ai-common.list` | 13 | 10 | Arkose 反爬 / LiveKit / MCP / Apple 智能中转 |
| `ai-all.list` | 261 | 235 | 以上合并，给只想引一处的场景 |

QX 版条数更少，是因为 QX 里 `HOST` 与同名 `HOST-SUFFIX` 并存时前者完全冗余，直接删掉了。

## 二、QuantumultX 专用版

`qx/` 目录用 QX 原生 `HOST` 语法，**不需要资源解析器**（`opt-parser` 保持关闭即可）。

| 通用版 | QX 版 |
|---|---|
| `DOMAIN` | `HOST` |
| `DOMAIN-SUFFIX` | `HOST-SUFFIX` |
| `DOMAIN-KEYWORD` | `HOST-KEYWORD` |

`[filter_remote]` 引用写法：

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/qx/anthropic.list, tag=AI-Anthropic, force-policy=人工智能, update-interval=86400, opt-parser=false, enabled=true
```

策略名在引用处用 `force-policy` 指定，规则文件本身不带策略，所以同一份文件可以给不同策略组反复引用。

## 三、通用版引用

规则行为 `DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD`，不带策略名，三端共用一份文件。

| 客户端 | 引用写法 |
|---|---|
| Loon | `URL,policy=策略组,tag=AI-xxx,enabled=true` |
| Surge | `RULE-SET,URL,策略组` |
| QuantumultX | 建议直接用 `qx/` 版；通用版需开 `opt-parser=true` |

## 四、分发地址

```
QX： https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/qx/<文件名>
通用：https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/<文件名>
```

`fastly` 节点实测最快（0.6–1.0s），备选 `gcore.jsdelivr.net`。jsDelivr 对 `@main` 有约 12 小时缓存，需即时生效就把 `@main` 换成 commit 短 SHA。

## 五、分组的实际用途

按产品拆开的唯一意义是**让不同产品走不同节点**：

| 需求 | 做法 |
|---|---|
| Claude 频繁封号，需固定原生 IP | `anthropic` 单独指向低倍率美国节点组 |
| Gemini 要求日本/新加坡地区 | `google` 指向日本组 |
| AI 编程工具流量大，走便宜节点 | `ai-coding` 指向低倍率组 |
| 只在意主流对话产品 | 只引 `openai` / `anthropic` / `google` |

## 六、维护

由 `_split_vendor.py` 从源清单按域名归属生成通用版，`_to_qx.py` 再转 QX 版。归属表 `BUCKETS`、分区表 `SECTIONS` 均在脚本内，域名匹配为「等于 / 子域 / 父域」三向匹配（避免 `pplx.ai` 被 `x.ai` 吃掉）。脚本强制校验：每条规则有且只有一个产品归属、每个产品内每条规则有且只有一个分区，否则拒绝写出。

改通用版后重跑 `_to_qx.py`，QX 版自动同步；不要手改 `qx/` 下的文件。

## 七、口径

- 只收**国外 AI**。国内团队产品（字节系 Coze / Cici / Trae、Manus 等）与国内可直连服务（Groq、OpenRouter、Midjourney）不在其中。
- 已剔除非 AI 通用服务（Stripe / Sentry / Datadog / Intercom / Auth0 / Cloudflare 等整站规则）。
- Apple 系统域名（`siri.apple.com`、`guzzoni.apple.com`）不并入，避免影响中文 Siri 与来电筛选；仅保留 Apple 智能的 ChatGPT 中转域名，归在 `ai-common`。
