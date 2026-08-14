---
summary: "Fork-only background for a first-party Grok SuperGrok account switcher. Not a plugin."
read_when:
  - Implementing Grok multi-account switching on this fork
  - Deciding plugin vs first-party Grok work
  - Comparing Grok homes with Codex profile homes
---

# Grok 账号切换：改动背景

Status: fork design note. 这份文档只记录为什么要改、为什么插件做不到、第一版准备抄哪条现成路径。它不是实现授权，也不代表上游会收这个功能。

Fork: [10166/CodexBar](https://github.com/10166/CodexBar)
Upstream: [steipete/CodexBar](https://github.com/steipete/CodexBar)
Related: [docs/grok.md](./grok.md), [docs/plugins.md](./plugins.md), [docs/provider.md](./provider.md), [docs/codex.md](./codex.md#advanced-profile-home-accounts), [#1843](https://github.com/steipete/CodexBar/issues/1843)

## 目标

在菜单里切换 SuperGrok / Grok Build CLI 账号，并按当前选中账号拉用量。

要的是 Codex / Claude / Copilot 那种一等公民切换器，不是再装一个本地 JS 插件。

第一版只切换 **CodexBar 看哪个号**。不覆盖默认的 `~/.grok/auth.json`，也不替终端里的 `grok` 改登录态。

## 为什么要 fork 自己打包

官方 Homebrew cask 装的是 `steipete/CodexBar` 的发行包。本地 JS/TS 插件写不出账号切换器。上游也没有 Grok 多账号：

- Grok provider 只读一份 `GROK_HOME` / `~/.grok/auth.json`
- Grok 不在 `TokenAccountSupportCatalog` 里
- 通用「同一 provider 多实例」[#1843](https://github.com/steipete/CodexBar/issues/1843) 仍是 P3，要产品决策

所以本机要用这个功能，只能改 Swift 一等公民 Grok provider，再自己编一版 app。官方 Sparkle 更新会盖掉 fork 包，装自己编的版本后必须关掉自动更新，也不要再装官方 cask。

Grok（consumer SuperGrok 订阅额度）和 `xai`（console.x.ai Management API 预付费）是两套凭证、两个 provider。这份文档只谈 Grok。

## 插件为什么不够

[docs/plugins.md](./plugins.md) 把本地插件收成：一个 `.js` / `.ts` 文件，沙箱里打已批准 origin，返回通用 `UsageSnapshot`。

账号切换缺的能力，插件都没有：

| 需要 | 插件实际 |
| --- | --- |
| 菜单里点账号切换 | 只有通用卡片，没有自定义按钮或列表回调 |
| 多套账号模型 | settings 只有 `plain` / `secure` 文本框 |
| 读 / 写多个 `auth.json` | 不能碰本地文件 |
| 跑 `grok login` 或刷新 OIDC | 不能起进程、PTY、OAuth |
| 接管内置 Grok | 插件是另一个 instance，碰不到 `.grok` |
| 进 token accounts / widget | 官方明确排除 |

插件最多做到：把 token 贴进 secret，或装两个插件文件并排看用量。那不是切换。

## 现在 Grok 怎么认账号

权威说明在 [docs/grok.md](./grok.md)。实现入口：

- `Sources/CodexBarCore/Providers/Grok/GrokAuth.swift`
- `Sources/CodexBarCore/Providers/Grok/GrokCreditsProxyFetcher.swift`
- `Sources/CodexBarCore/Providers/Grok/GrokProviderDescriptor.swift`
- `Sources/CodexBar/Providers/Grok/GrokProviderImplementation.swift`

当前是单账号管道：

1. 身份来自 `~/.grok/auth.json`。`GROK_HOME` 可以换目录，但一次仍然只有一份。
2. `grok login` 写入 OIDC / 旧 session 条目。CodexBar 只读，不刷新。token 大约 7 天过期，刷新归 Grok CLI。
3. 用量优先走 CLI-proxy：`GET https://cli-chat-proxy.grok.com/v1/billing?format=credits`，带本地 login token 和 `x-xai-token-auth: xai-grok-cli`。
4. `grok agent stdio` 的 `x.ai/billing` 在 grok 0.1.210 上不可用。
5. grok.com gRPC-web 需要浏览器里的 WKE 密钥，只靠 Chrome cookie 经常失败。
6. `~/.grok/sessions/**/signals.json` 只是本地会话汇总，不是账号切换面。

结论：能稳定按账号拉额度的，是「这个 home 里的 `auth.json` + CLI-proxy」。不要把第一版押在 cookie / WKE / agent-stdio 上。

## 应该抄哪条现成路

不要给 Grok 硬塞 `tokenAccounts`。Grok 的凭证是 home 目录里的 OIDC 文件，不是一串 API key。

更近的模板是 Codex 的 **profile home**：

- 配置 `providers[].codexProfileHomePaths`
- 每个目录必须是绝对路径或 `~/...`，且里面有 `auth.json`
- CodexBar 读身份，放进账号切换器，请求时用 `CODEX_HOME` 限定这次 fetch
- 不拷贝、不重新登录、不删除这些 home

Grok 已经有 `GROK_HOME`。第一版按同样形状加 `grokProfileHomePaths`（名字以实现时为准）：

```json
{
  "id": "grok",
  "grokProfileHomePaths": [
    "~/.grok",
    "~/.grok-work"
  ]
}
```

新号先在隔离目录登录，例如：

```bash
GROK_HOME=~/.grok-work grok login
```

菜单用已经通用化的 compact multi-account 布局。点某一行只改变 CodexBar 的 active Grok home，以及后续 fetch 的 `GROK_HOME`。

## 第一版范围

做：

- 配置里列出多个已有 Grok home
- 从每个 home 的 `auth.json` 读 email / team / 过期时间
- 菜单里列出这些账号，点选后按该 token 打 CLI-proxy
- 过期 token 显示清楚错误，提示用对应 `GROK_HOME` 再跑 `grok login`
- Settings 里能看到当前 home，而不是只有一个模糊的 Grok 开关

不做：

- 静默覆盖 `~/.grok/auth.json`
- 点菜单就让终端 `grok` 换号
- 插件版切换器
- 给 Grok 开 token-account 粘贴框（那是另一类凭证）
- 依赖 grok.com cookie / WKE 当主路径
- 改 bundle id / widget 合同（除非官方包和 fork 包必须共存）

如果以后还要终端 `grok` 跟着切，单独做一层显式「设为当前 CLI 账号」，包 `GROK_HOME` 或让用户确认后再写文件。不要和显示层切换绑死。

## 预计会动到的位置

只读列举，落地时再收窄：

| 区域 | 为什么 |
| --- | --- |
| `GrokAuth.swift` / `GrokCredentialsStore` | 今天只读环境里的一个 `GROK_HOME` |
| `GrokCreditsProxyFetcher.swift` | 已经能按一份 credentials 拉额度，适合按账号复用 |
| `GrokProviderDescriptor.swift` 和 fetch pipeline | 要把 fetch 收成「这次用哪个 home」 |
| Grok settings / app implementation | 列出 home、显示当前账号 |
| provider config schema | 增加 home 路径列表，类似 `codexProfileHomePaths` |
| 通用 multi-account 菜单 | 尽量复用，不要为 Grok 再做一套卡片 |

## 本机约定

- 源码：`/Users/weijie.lai/Projects/CodexBar`
- 远程：`origin` = `10166/CodexBar`，`upstream` = `steipete/CodexBar`
- 官方 cask 已卸，避免和 fork 包抢菜单栏
- `~/.config/codexbar/` 配置保留，卸载时没有 zap
- 自己打包用 `./Scripts/package_app.sh`，编出来后关掉 Sparkle
