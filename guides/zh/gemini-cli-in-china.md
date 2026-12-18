# Gemini CLI 国内使用：地区报错和登录卡住

**一句话：Gemini CLI 要连 `googleapis.com`，国内直连不通；它读 `HTTPS_PROXY`，没有单独的代理参数。**

## 它连的是哪个域名

| 登录方式 | 请求发往 |
| --- | --- |
| Google 账号登录（默认） | `oauth2.googleapis.com`、`cloudcode-pa.googleapis.com` |
| API Key（`GEMINI_API_KEY`） | `generativelanguage.googleapis.com` |

2026 年 12 月在国内宽带上实测，`oauth2.googleapis.com` 和 `generativelanguage.googleapis.com` 直连都是 8 秒超时。

## 常见报错

```
[API Error: fetch failed]

User location is not supported for the API use.

Waiting for auth... (一直不动)
```

- `fetch failed`：没连上 Google。
- `User location is not supported`：连上了，但出口地区不在 Gemini API 的支持范围。
- 一直等待登录：浏览器授权完成了，CLI 自己却连不上 Google 去换 token。

## 设置代理

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 gemini
```

长期生效：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

Windows PowerShell：

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:8668"; $env:HTTP_PROXY="http://127.0.0.1:8668"; gemini
```

## 登录卡住

用 Google 账号登录时有两段网络：浏览器打开授权页，CLI 在后台换 token。**两段都要能连上 Google，而且最好是同一个出口地区**，否则授权成功后 CLI 仍然停在等待。

在没有浏览器的服务器上：

```bash
NO_BROWSER=true gemini
```

它会打印一个链接，在自己电脑的浏览器里打开授权，再把得到的验证码粘回终端。

最省事的是 API Key，不需要浏览器：

```bash
export GEMINI_API_KEY=你的key
gemini
```

## 自己写的脚本也连不上

如果你用 Node.js 写脚本调 Gemini，注意 **Node 自带的 `fetch` 默认不读 `HTTPS_PROXY`**。在 Node 24 上实测：只设 `HTTPS_PROXY` 请求超时，再加一个变量就通了：

```bash
export NODE_USE_ENV_PROXY=1
```

Python 的 `google-genai` 底层用 `httpx`，会自动读 `HTTPS_PROXY`，不需要额外设置。

## 设了代理还是报地区不支持

换一条线路。美国、日本、新加坡的出口最稳。验证出口：

```bash
curl -x http://127.0.0.1:8668 https://ipinfo.io/country
```

## 用 Stellar 的话

客户端的「AI 工具」页点「一键开启 AI 线路」，复制 Gemini CLI 那一行启动命令，粘进终端运行即可。它只对这一次启动生效，不改系统代理。

相关：[Claude Code / Codex / Gemini CLI 在国内连不上](https://stellar.dog/docs/claude-code-in-china) · [Codex CLI 国内使用](https://stellar.dog/docs/codex-cli-in-china) · [终端代理配置](https://stellar.dog/docs/terminal-proxy)
