# 懒人配置

个人自用的网络客户端配置合集，覆盖 **Loon / Surge / QuantumultX** 三个客户端。
每一份都是完整的主配置（含订阅、策略组、规则、脚本、证书段落），导入后把订阅链接换成自己的即可使用。

## 一、文件结构

| 路径 | 大小 | 说明 |
|---|---|---|
| `config/loon/loon.conf` | 13 KB / 134 行 | Loon 主配置 |
| `config/surge.conf` | 13.5 KB / 156 行 | Surge 配置 A —— 轻量版 |
| `config/surge/surge.conf` | 15.4 KB / 173 行 | Surge 配置 B —— 全功能版 |
| `config/quantumultx/quantumultx.conf` | 52 KB / 429 行 | QuantumultX 主配置 |
| `config/iocn/talkatone.png` | 219 KB | Talkatone 策略组图标（被配置内链引用，路径勿改） |

> 两份 Surge 配置是**两套互相独立的方案**，不是新旧版本，不能互相替换、也不建议合并：订阅不同、规则源不同、脚本不同、CA 证书不同。

## 二、各配置说明

### 1. Loon

段落齐全：`General` / `Proxy` / `Remote Proxy` / `Remote Filter` / `Proxy Group` / `Rule` / `Remote Rule` / `Host` / `Rewrite` / `Script` / `Remote Script` / `Plugin` / `Mitm`。

- **节点**：两个远程订阅（其中一个默认关闭），节点名由 `Remote Filter` 的 `NameRegex` 按地区筛出香港、台湾、日本、韩国、新加坡、美国、游戏、全球八类。
- **策略组**：八组「手动选择」+ 六组「时延优选（url-test，60s）」+ 一组「兜底后备（fallback）」，图标取自 Orz-3 / WHATSINStash。
- **规则**：本地仅一条 `FINAL,兜底后备策略`，其余全部走 18 条 `Remote Rule`（Talkatone、Telegram、TikTok、GitHub、Netflix、YouTube、Disney+、Twitter、Facebook、Instagram、Spotify、Google、OneDrive、AI、AppleID、App Store、LAN、CN REGION）。
- **AI 分流**：引用 `kelee.one/Tool/Loon/Rule/AI.list`，指向「美国手动策略」。
- **脚本**：4 条本地 cron（天气、黄历、Gist 备份/恢复）+ 7 个远程脚本（节点解锁查询、签到、阿里云社区、汇率、贴吧、TestFlight、阿里云盘）。
- **插件**：11 个，含 Sub-Store、BoxJs、Script-Hub、广告拦截、HTTPDNS 拦截、DNS 泄漏防护、TestFlight 解锁等。
- 首次导入后唯一必须改的就是 `[Remote Proxy]` 里的订阅地址。

### 2. Surge 配置 A —— `config/surge.conf`（轻量版）

- **定位**：去广告优先，配置项最少。
- **订阅**：单条，走 `sub.store` 集合（`policy-path`）。
- **规则源**：`blackmatrix7/ios_rule_script`（7 条）、`Centralmatrix3/Matrix-io`（3 条）、`VirgilClyne/GetSomeFries`、`NobyDa`、`ConnersHua/RuleGo`，GitHub 走直连 raw。
- **策略组**：`♥️网速超快` / `🟡延迟优选` 上游，下挂苹果服务、港台番剧、国内媒体、国际媒体、全球加速、法外狂徒，以及港/台/日/新/韩/美/智利七个地区分流组。
- **AI 分流**：`blackmatrix7` 的 `OpenAI_Resolve.list` → `🍟 OpenAI` → `🍲美国`。**只覆盖 OpenAI 系**，Claude、Gemini、Grok 等不在其中，会落到后续通用规则或兜底组。
- **脚本**：8 条，全部是单 App 去广告（小红书开屏、微信 110、酷安、京东开屏、嘀嗒、动画疯、飞客茶馆）。

### 3. Surge 配置 B —— `config/surge/surge.conf`（全功能版）

- **定位**：自主管理优先，带订阅管理与状态面板。
- **订阅**：单条自有订阅（带独立 token）。
- **规则源**：`blackmatrix7`（7 条）、`fuziyun/My-Rules`、`Rabbit-Spec/Surge`、`VirgilClyne`、`NobyDa`、`ConnersHua`，另外广告规则经 `ghfast.top` 加速拉取。
- **策略组**：与 A 相同的骨架（苹果服务、港台番剧、国内媒体、国际媒体、全球加速、法外狂徒 + 七地区分流 + OpenAI 组）。
- **AI 分流**：同 A，`OpenAI_Resolve.list` → `🍟 OpenAI` → `🍲美国`。
- **脚本**：15 条，含 Sub-Store Core/Simple、机场信息、节假提醒、网络延迟、配置重载、故障排查与规则统计（访问 `http://trouble.shoot` 或 `http://surge.tool` 查看）、微博去广告、微信链接解锁、百度云倍速、美图秀秀。
- `[General]` 与 A 的实质差异只有两处：B 缺少 `use-default-policy-if-wifi-not-primary = false`；`force-http-engine-hosts` 的写法由 A 的非标准双空格改为标准格式。

**怎么选**：只想去广告、越简单越好 → 用 A；要 Sub-Store 管订阅、要看网络延迟与规则统计 → 用 B。两者可同时保存在仓库，但客户端里**一次只能启用一份**。

### 4. QuantumultX

段落：`general` / `task_local` / `rewrite_local` / `rewrite_remote` / `server_local` / `server_remote` / `dns` / `policy` / `filter_remote` / `filter_local` / `http_backend` / `mitm`。

- **节点**：19 条远程订阅，其中 4 条默认启用（其余备用，按需打开）。
- **策略组**：`自动选择`（url-latency-benchmark，900s 测速）+ 香港/台湾/日本/狮城/美国五个地区组；静态组有苹果服务、谷歌服务、全球加速、哔哩哔哩、声田音乐、国际媒体、人工智能、Talkatone、兜底分流。
- **AI 分流**：引用 `fmz200/wool_scripts` 的 `AI.list` → 「人工智能」组。
- **规则**：`filter_remote` 覆盖国际应用（Twitter、Telegram、TikTok、Spotify、YouTube、Google、Microsoft、WhatsApp、Truth Social、Google Voice）、规则修正、广告终结者、微信直连、国际媒体、哔哩哔哩、苹果服务、全球加速、国内网站；另有 `filter_local` 兜底。
- **证书**：`[mitm]` 内含 CA，主机名清单在同一段。

## 三、AI 分流现状（三端不一致）

| 客户端 | 规则来源 | 命中策略组 | 覆盖范围 |
|---|---|---|---|
| Loon | `kelee.one/.../AI.list` | 美国手动策略 | 由该源决定 |
| Surge A / B | `blackmatrix7/.../OpenAI_Resolve.list` | 🍟 OpenAI → 🍲美国 | 仅 OpenAI 系 |
| QuantumultX | `fmz200/.../AI.list` | 人工智能 | 该源全集 |

同一个 AI 服务在三端可能走不同节点：Claude、Gemini、Grok 在 Loon 与 QX 命中 AI 规则，在 Surge 会落到通用代理或兜底组。另需注意 `kelee.one` 的 `AI.list` 目前直接请求返回 403，若 Loon 端 AI 分流突然失效，先查这个源。

## 四、使用方式

| 客户端 | 导入文件 | 导入后需改 |
|---|---|---|
| Loon | `config/loon/loon.conf` | `[Remote Proxy]` 订阅地址 |
| Surge | `config/surge.conf`（A）或 `config/surge/surge.conf`（B） | 策略组 `♥️网速超快` 的 `policy-path` 订阅地址 |
| QuantumultX | `config/quantumultx/quantumultx.conf` | `[server_remote]` 中启用的订阅地址 |

## 五、注意事项

1. **一次只启用一份 Surge 配置**。A、B 的 CA 与订阅互相独立，混用会证书校验失败、节点列表错乱。
2. **配置里含 CA 证书与订阅 token**。这些是个人环境的值，口令与 p12 均以明文写在 `[Mitm]` / `[MITM]` 段。为自己账号安全，复制使用时请替换为自己的证书，不要把真实 CA 私钥与有效订阅 token 提交到公开仓库。
3. **外部规则源会变**。AI 服务与流媒体的接入域名经常调整，规则失效时优先检查对应 `Remote Rule` / `RULE-SET` / `filter_remote` 链接是否仍可访问。
4. **`config/iocn/talkatone.png` 目录名拼写是 `iocn`**（非 `icon`），且被 QX 配置以完整 URL 引用，重命名目录会导致图标 404。

## 六、更新日志

| 日期 | 内容 |
|---|---|
| 2025-01-04 | Loon 配置更新（`loon.conf` 头部署名日期） |
| 2025-11 | QuantumultX 配置增补订阅与规则（`Tag-1763429075` 等条目时间戳） |

## 七、免责声明

本仓库仅存放个人使用的客户端配置模板，不提供任何可用订阅或节点。配置中的订阅地址、证书、token 均为个人环境值，请自行替换。使用本配置产生的任何后果由使用者自行承担。
