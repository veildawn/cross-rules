# Cross Rules

规则集合仓库，用于存放和管理各类规则配置。

## Conflux 商店目录

从 `v0.0.15` 起，Conflux 自动收录 `main` 分支 [mihomo 目录](mihomo/)及其子目录内的 `.list` 文件。添加文件后，商店在目录缓存到期后的下一次访问时刷新，正常缓存 5 分钟。

在 [catalog.json](catalog.json) 中按规则文件的仓库相对路径维护 `title_zh`、`title_en`、`description_zh` 和 `description_en`。可以另填 `category` 和 `tags` 供商店筛选与搜索。中英文名称都未填写时，商店显示文件名。只填写一种语言时，两种界面语言都显示已填写的内容。

可用分类为 `ai`、`streaming`、`social`、`dev`、`cn_direct`、`privacy`、`gaming` 和 `other`。省略分类时，`mihomo/streaming/` 下的规则归入 `streaming`，其余规则归入 `other`。

## 目录示例

```
cross-rules/
├── README.md
└── mihomo/
    ├── ai.list
    ├── apple.list
    ├── claude.list
    ├── developer.list
    ├── google.list
    ├── intl-dns.list
    ├── lan.list
    ├── media.list           # 媒体与资源站点
    ├── microsoft365.list
    ├── entertainment.list   # 娱乐与内容平台
    ├── social.list          # 社交媒体规则
    ├── web3.list            # Web3 与加密货币平台
    ├── wikimedia.list
    └── streaming/           # 流媒体规则 (分服务配置)
        ├── netflix.list
        ├── disney.list
        ├── youtube.list
        ├── spotify.list
        ├── tiktok.list
        ├── hbomax.list
        ├── primevideo.list
        ├── appletv.list
        ├── twitch.list
        └── bilibili-intl.list
```

## 常用规则

### 通用规则

| 文件 | 说明 |
|------|------|
| `mihomo/ai.list` | OpenAI、Meta Muse 等 AI 平台（Google AI 见 `google.list`，Claude 见 `claude.list`） |
| `mihomo/apple.list` | Apple 账户、iCloud 与 App Store |
| `mihomo/claude.list` | Claude / Anthropic 独立规则 |
| `mihomo/developer.list` | 程序员常用网站 |
| [`mihomo/google.list`](mihomo/google.list) | Google 搜索、Gmail、Drive、Gemini、AI Studio、Antigravity（反重力）、Firebase、Go 模块及 Google Fonts |
| `mihomo/intl-dns.list` | 国际 DNS 服务 |
| `mihomo/lan.list` | 局域网 IPv4/IPv6 |
| `mihomo/media.list` | 媒体与资源站点 |
| `mihomo/microsoft365.list` | Microsoft 365、Outlook、OneDrive、SharePoint 与 Teams |
| `mihomo/entertainment.list` | 娱乐与内容平台 |
| `mihomo/social.list` | 社交媒体 |
| `mihomo/web3.list` | Web3 与加密货币平台 |
| `mihomo/wikimedia.list` | 维基百科、维基共享资源与维基数据 |

### 流媒体规则

| 文件 | 说明 | 解锁难度 |
|------|------|----------|
| `streaming/netflix.list` | Netflix | ⭐⭐⭐⭐ 较难 |
| `streaming/disney.list` | Disney+ / Hulu / ESPN+ | ⭐⭐⭐⭐ 较难 |
| `streaming/hbomax.list` | HBO Max / Max | ⭐⭐⭐⭐⭐ 很难 |
| `streaming/primevideo.list` | Amazon Prime Video | ⭐⭐⭐ 中等 |
| `streaming/youtube.list` | YouTube / YouTube Music | ⭐ 简单 |
| `streaming/spotify.list` | Spotify | ⭐⭐ 简单 |
| `streaming/appletv.list` | Apple TV+ | ⭐ 简单 |
| `streaming/twitch.list` | Twitch | ⭐ 简单 |
| `streaming/tiktok.list` | TikTok 国际版 | ⭐⭐ 简单 |
| `streaming/bilibili-intl.list` | Bilibili 国际版 | ⭐⭐ 简单 |

## 分流边界约定

- `ai.list` 仅收录 AI 平台专属域名与 GitHub Copilot 接口域名，不收录整个 `github.com`、`azureedge.net` 或 `cloudflare.net`；常规 GitHub 与 Cloudflare 主站由 `developer.list` 处理。
- `claude.list` 仅收录 Anthropic/Claude 专属域名、精确 IP/ASN、人机验证 `challenges.cloudflare.com` 及精确遥测主机，不收录整个 `cloudflare.com`、`sentry.io`、`datadog` 关键词或 `accounts.google.com`（Google 登录统一由 `google.list` 处理）。
- `intl-dns.list`、`lan.list`、`google.list` 等网段规则统一带 `no-resolve`，避免 IP 规则触发本地 DNS 预解析。

## 使用方式

`.list` 文件使用 `behavior: classical` 和 `format: text`。Mihomo 按顺序匹配规则，同时启用以下规则集时请注意顺序。

- Apple TV+ 放在 Apple iCloud 与 App Store 之前，让播放流优先匹配 Apple TV+ 规则。
- Microsoft 365 放在 Steam 之前，让 OneDrive 和 SharePoint 的 Akamai 域名优先匹配 Microsoft 365 规则。
- YouTube 和国际 DNS 放在 Google 之前，让 `youtubei.googleapis.com` 和 `dns.google.com` 等域名走各自的专用策略。Antigravity 的 IDE 安装包从 `edgedl.me.gvt1.com` 下载，走 Google 策略。[官方下载页](https://antigravity.google/download)

原先通过 `ai.list` 或 `developer.list` 分流 Google 服务的配置，需要启用 `google.list`。示例中的 `Google` 填你为这些服务单独设置的策略组名。

```yaml
rule-providers:
  claude:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/veildawn/cross-rules/main/mihomo/claude.list"
    path: ./ruleset/claude.list
    interval: 86400
  netflix:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/veildawn/cross-rules/main/mihomo/streaming/netflix.list"
    path: ./ruleset/netflix.list
    interval: 86400
  youtube:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/veildawn/cross-rules/main/mihomo/streaming/youtube.list"
    path: ./ruleset/youtube.list
    interval: 86400
  intl-dns:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/veildawn/cross-rules/main/mihomo/intl-dns.list"
    path: ./ruleset/intl-dns.list
    interval: 86400
  google:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/veildawn/cross-rules/main/mihomo/google.list"
    path: ./ruleset/google.list
    interval: 86400

rules:
  - RULE-SET,claude,🤖 Claude
  - RULE-SET,netflix,🎬 Netflix
  - RULE-SET,youtube,📺 YouTube
  - RULE-SET,intl-dns,🌐 DNS
  - RULE-SET,google,Google
```

## 许可证

MIT License
