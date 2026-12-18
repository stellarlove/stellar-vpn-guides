# Gemini CLI in China: region errors and stuck login

**Short version: Gemini CLI needs `googleapis.com`, which is unreachable directly from China. It reads `HTTPS_PROXY`; there is no separate proxy flag.**

## Which hosts it talks to

| Sign-in method | Requests go to |
| --- | --- |
| Google account (default) | `oauth2.googleapis.com`, `cloudcode-pa.googleapis.com` |
| API key (`GEMINI_API_KEY`) | `generativelanguage.googleapis.com` |

Measured on a mainland broadband line in December 2026, `oauth2.googleapis.com` and `generativelanguage.googleapis.com` both time out after 8 seconds.

## Typical errors

```
[API Error: fetch failed]

User location is not supported for the API use.

Waiting for auth... (never finishes)
```

- `fetch failed`: no connection to Google.
- `User location is not supported`: connected, but the exit region is outside what the Gemini API serves.
- Waiting forever: the browser finished authorising, but the CLI itself cannot reach Google to exchange the token.

## Set the proxy

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 gemini
```

To keep it:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

Windows PowerShell:

```powershell
$env:HTTPS_PROXY="http://127.0.0.1:8668"; $env:HTTP_PROXY="http://127.0.0.1:8668"; gemini
```

## Login hangs

Google sign-in has two network legs: the browser opens the consent page, and the CLI exchanges the token in the background. **Both must reach Google, ideally from the same exit region**, or the CLI keeps waiting after the browser says you are done.

On a server with no browser:

```bash
NO_BROWSER=true gemini
```

It prints a link. Open it in the browser on your own machine, authorise, and paste the code back into the terminal.

An API key avoids the browser altogether:

```bash
export GEMINI_API_KEY=your-key
gemini
```

## Your own scripts fail too

If you call Gemini from a Node.js script, note that **Node's built-in `fetch` ignores `HTTPS_PROXY` by default**. Measured on Node 24: with only `HTTPS_PROXY` set the request times out; with one more variable it goes through:

```bash
export NODE_USE_ENV_PROXY=1
```

Python's `google-genai` uses `httpx`, which reads `HTTPS_PROXY` on its own.

## Proxy is set, region still refused

Switch line. US, Japan and Singapore exits are the most reliable. To check where you exit:

```bash
curl -x http://127.0.0.1:8668 https://ipinfo.io/country
```

## With Stellar

Open **AI tools** in the client, press **Start the AI line**, copy the Gemini CLI launch command and run it in a terminal. It applies to that one launch and leaves the system proxy alone.

Related: [Claude Code / Codex / Gemini CLI not connecting from China](https://stellar.dog/en/docs/claude-code-in-china) · [Codex CLI in China](https://stellar.dog/en/docs/codex-cli-in-china) · [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy)
