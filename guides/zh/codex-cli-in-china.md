# Codex CLI 国内使用：代理、登录和 403

**一句话：Codex CLI 读标准的 `HTTPS_PROXY` 变量，设对了就能用；设了还报 403，是出口地区不被 OpenAI 接受，不是代理没生效。**

## 它连的是哪个域名

| 登录方式 | 请求发往 |
| --- | --- |
| ChatGPT 账号登录（默认） | `chatgpt.com`、`auth.openai.com` |
| API Key | `api.openai.com` |

2026 年 12 月在国内宽带上实测，这三个域名直连都不通：`chatgpt.com` 立即被断开，`api.openai.com` 8 秒超时。

## 常见报错

```
stream disconnected before completion: error sending request for url
(https://chatgpt.com/backend-api/codex/responses)

unexpected status 403 Forbidden: unsupported_country_region_territory
```

第一种是没连上，第二种是连上了但出口地区不对。

## 设置代理

只对这一次启动生效，不改任何配置文件：

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 codex
```

用 `env` 而不是直接写 `https_proxy=... codex`，是因为如果你的 shell 里给 `codex` 定义了别名或函数，变量可能在里面被覆盖。

想长期生效就写进 `~/.zshrc` 或 `~/.bashrc`：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

Windows PowerShell：

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:8668"; $env:HTTP_PROXY="http://127.0.0.1:8668"; codex
```

`NO_PROXY` 里一定要有 `localhost` 和 `127.0.0.1`——登录回调和本地 MCP 服务都走本机地址。

## 登录卡住

`codex login` 会打开浏览器，授权后回调到本机的 `localhost:1455`。卡住通常是这两种情况：

- **浏览器没走代理。** 终端设了变量，浏览器却是直连，授权页打不开。让浏览器也走同一条线路。
- **在远程服务器上。** 服务器没有浏览器，回调也到不了你的电脑。改用设备码登录：

```bash
codex login --device-auth
```

用 API Key 的话不需要浏览器：

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

查看当前登录状态：`codex login status`。

## 设了代理还是 403

`unsupported_country_region_territory` 说明请求已经到了 OpenAI，被拒绝的是出口 IP 所在的地区。香港出口会被拒，换成美国、日本、新加坡、英国等地区的线路即可。

验证出口在哪：

```bash
curl -x http://127.0.0.1:8668 https://ipinfo.io/country
```

输出的两个字母就是出口所在的国家或地区代码。

## 用 Stellar 的话

客户端的「AI 工具」页有「一键开启 AI 线路」：它单独开一条不经过香港的线路，并给出一条可以直接复制的启动命令，不改系统代理，也不改你的终端配置。把命令粘进终端运行就行。

没装客户端的 Linux 服务器用命令行版，见 [安装 CLI](https://stellar.dog/docs/install-cli)。

相关：[Claude Code / Codex / Gemini CLI 在国内连不上](https://stellar.dog/docs/claude-code-in-china) · [Gemini CLI 国内使用](https://stellar.dog/docs/gemini-cli-in-china) · [终端代理配置](https://stellar.dog/docs/terminal-proxy)
