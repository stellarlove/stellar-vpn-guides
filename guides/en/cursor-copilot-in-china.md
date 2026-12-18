# Cursor and VS Code Copilot in China

**Short version: Cursor's own servers are reachable from China. The refusal comes from the model providers behind it, which judge by your exit region — so the thing to fix is where you exit, not only whether you connect.**

## Two kinds of problem

| Symptom | Cause |
| --- | --- |
| `Model not available` / `This model provider doesn't serve your region` | exit region not served by the model provider |
| Endless spinner, answers cut off halfway, `Connection failed` | slow network, or a long-lived connection dropped |
| Copilot sign-in fails, no completions | cannot reach GitHub's authorisation and Copilot endpoints |

Measured on a mainland broadband line in December 2026: `api2.cursor.sh` connects directly but one request takes 5 seconds; `api.githubcopilot.com` about 2 seconds. They connect, but streamed answers ride on long-lived connections that break easily.

## Set the proxy in the editor

Cursor and VS Code share the setting. Open the settings JSON (Command Palette → `Open User Settings (JSON)`) and add:

```json
{
  "http.proxy": "http://127.0.0.1:8668",
  "http.proxySupport": "override"
}
```

Restart the editor afterwards.

## Cursor: turn on HTTP/1.1 compatibility mode

Cursor streams answers over HTTP/2 by default, which often stalls behind a proxy. Under **Cursor Settings → Network**, set **HTTP Compatibility Mode** to **HTTP/1.1**. **Run Diagnostics** on the same page shows which step fails.

## Start it from a terminal

An app launched from the dock does not see your shell variables. To hand it the proxy, start it from a terminal:

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 cursor .
# or
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 code .
```

## Copilot

Copilot follows the editor's `http.proxy` setting. Sign-in uses GitHub's device authorisation; completions and chat go to `*.githubcopilot.com`. If sign-in fails, first check that your browser can open `github.com/login/device`.

## Proxy is set, still "Model not available"

The request arrived and the exit region was refused. Hong Kong exits are refused by Anthropic and OpenAI models; switch to a line in the US, Japan or Singapore and restart the editor.

## Remote-SSH

With Remote-SSH, part of the extension and AI work **runs on the remote server**. A perfect proxy on your laptop does not help if the server itself cannot get out. Give the server an overseas route: [Stellar on a Linux server](https://stellar.dog/en/docs/linux-vpn).

## Extensions will not install

Extensions download from `marketplace.visualstudio.com` and its CDN, and follow the same `http.proxy` setting.

## With Stellar

The least work is no proxy setting at all: tick Cursor or VS Code under **App Proxy** in the client, and all traffic from that app goes through Stellar while other apps are untouched. Or turn on PC mode. Neither needs any change in the editor.

Related: [Claude Code / Codex / Gemini CLI not connecting from China](https://stellar.dog/en/docs/claude-code-in-china) · [Stellar on a Linux server](https://stellar.dog/en/docs/linux-vpn) · [GitHub slow or unreachable](https://stellar.dog/en/docs/github-slow-in-china)
