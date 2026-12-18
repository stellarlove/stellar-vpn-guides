# Codex CLI in China: proxy, login and the 403 error

**Short version: Codex CLI honours the standard `HTTPS_PROXY` variable. If you still get a 403 after setting it, the proxy is working — OpenAI is refusing the region your traffic exits from.**

## Which hosts it talks to

| Sign-in method | Requests go to |
| --- | --- |
| ChatGPT account (default) | `chatgpt.com`, `auth.openai.com` |
| API key | `api.openai.com` |

Measured on a mainland broadband line in December 2026, none of them is reachable directly: `chatgpt.com` is reset at once and `api.openai.com` times out after 8 seconds.

## Typical errors

```
stream disconnected before completion: error sending request for url
(https://chatgpt.com/backend-api/codex/responses)

unexpected status 403 Forbidden: unsupported_country_region_territory
```

The first means no connection. The second means the connection worked and the exit region was refused.

## Set the proxy

For one launch only, changing no config file:

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 codex
```

`env` is deliberate: if your shell defines an alias or function called `codex`, variables written in front of it can be overridden inside.

To keep it, add to `~/.zshrc` or `~/.bashrc`:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

Windows PowerShell:

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:8668"; $env:HTTP_PROXY="http://127.0.0.1:8668"; codex
```

Keep `localhost` and `127.0.0.1` in `NO_PROXY` — the login callback and local MCP servers use loopback addresses.

## Login hangs

`codex login` opens a browser and waits for a callback on `localhost:1455`. It hangs in two cases:

- **The browser is not on the proxy.** The terminal has the variables, the browser connects directly, and the authorisation page never loads. Put the browser on the same line.
- **You are on a remote server.** There is no browser, and the callback cannot reach your laptop. Use the device code flow:

```bash
codex login --device-auth
```

With an API key no browser is involved:

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

Check the current state with `codex login status`.

## Proxy is set, still 403

`unsupported_country_region_territory` means the request reached OpenAI and the exit IP's region was refused. Hong Kong exits are refused; switch to a line in the US, Japan, Singapore or the UK.

To see where you exit:

```bash
curl -x http://127.0.0.1:8668 https://ipinfo.io/country
```

The two letters are the country or region code you exit from.

## With Stellar

The client's **AI tools** page has **Start the AI line**: a dedicated line that avoids Hong Kong, plus a launch command you can copy. It leaves your system proxy and shell config untouched — paste the command into a terminal and run it.

On a Linux server without the desktop client, use the command-line helper: [install the CLI](https://stellar.dog/en/docs/install-cli).

Related: [Claude Code / Codex / Gemini CLI not connecting from China](https://stellar.dog/en/docs/claude-code-in-china) · [Gemini CLI in China](https://stellar.dog/en/docs/gemini-cli-in-china) · [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy)
