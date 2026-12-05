# AI 分流规则（QuantumultX 专用）

国外 AI 服务分流规则，按**产品/厂商**拆分 14 份，另有 1 份聚合。全部用 QX 原生 `HOST` 语法，不依赖资源解析器。

## 一、文件清单

| 文件 | 条数 | 覆盖 |
|---|---:|---|
| `openai.list` | 19 | OpenAI / ChatGPT / Sora |
| `anthropic.list` | 13 | Anthropic / Claude |
| `google.list` | 51 | Gemini / DeepMind / NotebookLM / AI Studio / Labs / Antigravity |
| `xai.list` | 6 | xAI / Grok |
| `meta.list` | 17 | Meta AI / Muse / Vibes / Llama |
| `microsoft.list` | 8 | Microsoft Copilot / Bing AI |
| `github-copilot.list` | 6 | GitHub Copilot |
| `perplexity.list` | 5 | Perplexity |
| `manus.list` | 3 | Manus（通用 Agent） / Cue（个人生活 Agent） |
| `ai-coding.list` | 41 | Cursor / Cline / Replit / Bolt / v0 / Amazon Q / Zed 等 |
| `ai-creative.list` | 23 | Runway / Suno / Firefly / HeyGen / Pika 等 |
| `ai-platform.list` | 28 | HuggingFace / Together / Replicate / Mistral / Poe 等 |
| `ai-app.list` | 11 | Hark / Wabi / Character.AI / Pi / Grammarly 等 |
| `ai-common.list` | 10 | Arkose 反爬 / LiveKit / MCP / Apple 智能中转 |
| `ai-all.list` | 241 | 以上合并，给只想引一处的场景 |

文件头为 `# NAME` / `# TARGET` / `# UPDATED` / `# COUNT`，正文按产品线用 `# >` 分区。聚合版一个产品只出一个标题，内部不再细分。

## 二、格式

QX 原生分流类型，不带策略：

```
HOST,api.x.ai
HOST-SUFFIX,claude.ai
HOST-KEYWORD,chatgpt-async-webps-prod-
```

QX 支持的九种类型是 `HOST` / `HOST-SUFFIX` / `HOST-WILDCARD` / `HOST-KEYWORD` / `USER-AGENT` / `IP-CIDR` / `IP6-CIDR` / `GEOIP` / `IP-ASN`，**没有 `DOMAIN` 系**——那套写法要靠资源解析器转译才能跑。

QX 里 `HOST` 与同名 `HOST-SUFFIX` 并存时前者完全冗余，已自动剔除，所以 267 条源规则落成 241 条。

## 三、引用写法

`[filter_remote]` 一行一个文件：

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/qx/anthropic.list, tag=AI-Anthropic, force-policy=<你的策略组>, update-interval=86400, opt-parser=false, enabled=true
```

**`force-policy` 不能省。** QX 要求每条规则都有对应策略，本规则集内不带策略，全靠引用处的 `force-policy` 指定；漏写会直接报错。

**每份文件各自设策略。** 文件内不写策略是刻意的：14 份可以分别指向不同节点组（Claude 走美国原生 IP、Gemini 走日本、编程工具走低倍率），换策略只在 QX 里改策略偏好，不用回头改文件。

其余参数：

| 参数 | 建议 | 原因 |
|---|---|---|
| `opt-parser` | `false` | 解析器会改写规则内的策略偏好，且本规则集已是原生语法，不需要 |
| `inserted-resource` | 不写（默认 `false`） | 开启会把 AI 规则插到本地规则之前，抢掉本地修正规则 |
| `update-interval` | `86400` | 秒为单位；`-1` 表示不自动更新 |

## 四、QX 的匹配顺序

开「分流匹配优化」后按**类型全局排序**，不看文件内行序：

```
host > host-suffix > host-keyword / host-wildcard > geoip = ip-cidr > user-agent
```

所以想让某个产品优先命中，靠的是 QX 里**拖动规则集条目的顺序**，不是文件排版。不开优化时才退回「本地 > 远程 > final」加行序。

## 五、分发地址

```
https://fastly.jsdelivr.net/gh/Boughtlike/config@main/config/rules/ai/qx/<文件名>
```

`fastly` 节点实测最快（0.6–1.0s），备选 `gcore.jsdelivr.net`。jsDelivr 对 `@main` 有约 12 小时缓存，需即时生效就把 `@main` 换成 commit 短 SHA。

## 六、分组的实际用途

按产品拆开的唯一意义是**让不同产品走不同节点**：

| 需求 | 做法 |
|---|---|
| Claude 频繁封号，需固定原生 IP | `anthropic` 单独指向低倍率美国节点组 |
| Gemini 要求日本/新加坡地区 | `google` 指向日本组 |
| AI 编程工具流量大，走便宜节点 | `ai-coding` 指向低倍率组 |
| 只在意主流对话产品 | 只引 `openai` / `anthropic` / `google` |

`ai-common` 是 Arkose 反爬、LiveKit、MCP 这类共用基础设施，**建议和对应主产品指向同一个策略组**，否则主站走美国、反爬走日本，登录验证更容易被拦。

## 七、维护

唯一源清单 `data/ai-core.list`（267 条），脚本 `data/_split_vendor.py` 生成全部 15 个文件。归属表 `BUCKETS`、分区表 `SECTIONS` 都在脚本内，域名匹配为「等于 / 子域 / 父域」三向匹配（避免 `pplx.ai` 被 `x.ai` 吃掉）。脚本强制校验：每条规则有且只有一个产品归属、每个产品内每条规则有且只有一个分区，否则拒绝写出。

改规则只改源清单或归属表，然后重跑脚本；`rules/ai/qx/` 下的文件是产物，不要手改。

## 八、口径

- 只收**国内直连不通**的 AI 服务。判据是**实测直连可达性**，不看团队国籍或 DNS 托管商——例如 `qoder.com` 直连 200 故不收，`lovart.ai` 虽用阿里云 DNS 但直连被重置故收。
- 已剔除非 AI 通用服务（Stripe / Sentry / Datadog / Intercom / Auth0 / Cloudflare 等整站规则）。
- Apple 系统域名（`siri.apple.com`、`guzzoni.apple.com`）不并入，避免影响中文 Siri 与来电筛选；仅保留 Apple 智能的 ChatGPT 中转域名，归在 `ai-common`。
