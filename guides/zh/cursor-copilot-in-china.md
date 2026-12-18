# Cursor、VS Code Copilot 国内连不上

**一句话：Cursor 自己的服务器在国内能连上，被拒绝的是它背后的模型提供商——它们按你的出口地区判断，所以要解决的是「出口在哪」，而不只是「能不能连上」。**

## 两类问题

| 现象 | 原因 |
| --- | --- |
| `Model not available` / `This model provider doesn't serve your region` | 出口地区不被模型提供商支持 |
| 一直转圈、回答到一半断掉、`Connection failed` | 网络慢或长连接被中断 |
| Copilot 登录失败、补全不出现 | 连不上 GitHub 的授权和 Copilot 接口 |

2026 年 12 月在国内宽带上实测：`api2.cursor.sh` 直连能通，但一次请求要 5 秒；`api.githubcopilot.com` 约 2 秒。能连上，但流式回答这种长连接很容易中途断开。

## 在编辑器里设代理

Cursor 和 VS Code 用同一套设置。打开设置的 JSON 文件（命令面板里搜 `Open User Settings (JSON)`），加上：

```json
{
  "http.proxy": "http://127.0.0.1:8668",
  "http.proxySupport": "override"
}
```

改完重启编辑器。

## Cursor：打开 HTTP/1.1 兼容模式

Cursor 默认用 HTTP/2 传输流式回答，经过代理时容易卡在半路。在 **Cursor Settings → Network** 里把 **HTTP Compatibility Mode** 改成 **HTTP/1.1**，同一页的 **Run Diagnostics** 可以逐项检查哪一步不通。

## 从终端启动

图形界面启动的应用不读你 shell 里的变量。想让它带上代理，就从终端启动：

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 cursor .
# 或
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 code .
```

## Copilot

Copilot 读编辑器的 `http.proxy` 设置。登录走的是 `github.com` 的设备授权，补全和对话走 `*.githubcopilot.com`。登录不上时，先确认浏览器能打开 `github.com/login/device`。

## 设了代理还是 Model not available

说明请求已经送达，被拒绝的是出口地区。香港出口会被 Anthropic 和 OpenAI 的模型拒绝，换成美国、日本、新加坡等地区的线路，然后重启编辑器。

## Remote-SSH 的情况

用 Remote-SSH 连服务器写代码时，扩展和 AI 功能有一部分**在远程服务器上运行**。本机代理设得再对，服务器自己出不去也没用。这时要让服务器有海外出口，见 [Linux 服务器使用 Stellar](https://stellar.dog/docs/linux-vpn)。

## 插件市场装不上

插件从 `marketplace.visualstudio.com` 和它的 CDN 下载，设了上面的 `http.proxy` 就会一起走代理。

## 用 Stellar 的话

最省事的是不设任何代理：在客户端的「应用代理」里勾选 Cursor 或 VS Code，这个应用的全部流量就走 Stellar，其他应用不受影响。或者直接开电脑模式。两种方式都不需要改编辑器设置。

相关：[Claude Code / Codex / Gemini CLI 在国内连不上](https://stellar.dog/docs/claude-code-in-china) · [Linux 服务器使用 Stellar](https://stellar.dog/docs/linux-vpn) · [GitHub 克隆慢、连不上](https://stellar.dog/docs/github-slow-in-china)
