# GitHub slow or unreachable in China

**Short version: the `github.com` page loading does not mean GitHub works. Clones crawl, and `*.githubusercontent.com` — where release downloads and raw files live — does not connect at all.**

## Where things stand

Measured on a mainland broadband line in December 2026:

| Operation | Direct | Through a proxy |
| --- | --- | --- |
| Open `github.com` | works | works |
| `git ls-remote` (ask for one ref) | 17 s | under 1 s |
| Shallow clone of a 75 MB repository | not finished after 60 s | 5.9 s |
| `raw.githubusercontent.com` | times out | works |
| `objects.githubusercontent.com` (release downloads) | times out | works |

## Typical errors

```
fatal: unable to access 'https://github.com/...': Failed to connect to github.com port 443 after 75000 ms

error: RPC failed; curl 92 HTTP/2 stream 5 was not closed cleanly
fatal: early EOF

ssh: connect to host github.com port 22: Connection timed out
kex_exchange_identification: Connection closed by remote host
```

## HTTPS remotes: proxy GitHub only

```bash
git config --global http.https://github.com.proxy http://127.0.0.1:8668
```

Written this way it affects GitHub alone; an internal Git server or a domestic host still connects directly.

Undo:

```bash
git config --global --unset http.https://github.com.proxy
```

For a single command:

```bash
git -c http.proxy=http://127.0.0.1:8668 clone https://github.com/owner/repo
```

## SSH remotes

A `git@github.com:owner/repo.git` remote uses SSH and **ignores `http.proxy`**. Add this to `~/.ssh/config`:

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
  ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
```

Two notes:

- **Port 443 on `ssh.github.com`.** It is GitHub's own alternative endpoint and is cut off by middleboxes far less often than port 22.
- **On macOS use SOCKS5 (`-X 5`), not `-X connect`.** The `nc` that ships with macOS failed with `nc: Proxy error` when tunnelling through the HTTP proxy in our test; the SOCKS5 port works.

On Windows use the `connect.exe` bundled with Git:

```
ProxyCommand connect -S 127.0.0.1:1080 %h %p
```

Verify:

```bash
ssh -T git@github.com
# Hi <username>! You've successfully authenticated...
```

## A large clone dies halfway

```bash
git clone --depth 1 https://github.com/owner/repo    # latest commit only
cd repo
git fetch --unshallow                                 # history, when you need it
```

Do not use the widely copied `git config http.sslVerify false`. It turns off certificate checking, fixes no network problem and removes your protection against tampering.

## Releases, raw files and gh

- `curl` or `wget` for release assets and raw files: set `HTTPS_PROXY=http://127.0.0.1:8668`.
- The GitHub CLI (`gh`) reads `HTTPS_PROXY` too.
- Git LFS objects travel on their own connections; prefer the environment variables over `http.proxy` alone.

## With Stellar

`github.com` and `*.githubusercontent.com` are in Stellar's routed list. With the client running the local HTTP proxy is `127.0.0.1:8668` and SOCKS5 is `127.0.0.1:1080`. In PC mode both HTTPS and SSH go through the line and none of the settings above are needed.

Related: [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy) · [Homebrew slow](https://stellar.dog/en/docs/homebrew-proxy-in-china) · [npm / yarn / pnpm timeouts](https://stellar.dog/en/docs/npm-proxy-in-china)
