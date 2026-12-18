# Homebrew slow or timing out in China

**Short version: `brew.sh` is not the problem. `*.githubusercontent.com` is — both the install script and the prebuilt bottles are served from it.**

## What actually stalls

Measured on a mainland broadband line in December 2026:

| Purpose | Host | Direct |
| --- | --- | --- |
| Install script | `raw.githubusercontent.com` | times out |
| Formula metadata | `formulae.brew.sh` | works, about 2 s |
| Bottle manifest | `ghcr.io` | works |
| Bottle file itself | `pkg-containers.githubusercontent.com` | times out |

So `brew install` finds the formula, prints the version, then sits at `Fetching`. A direct `brew fetch jq` did not finish in 90 seconds; through a proxy it took a few seconds.

## Set the proxy

Homebrew downloads with `curl` and reads the standard variables:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
brew install jq
```

For one command only:

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 brew install jq
```

SOCKS5 works as well: `export ALL_PROXY=socks5://127.0.0.1:1080`.

## Installing Homebrew for the first time

The install script itself lives on `raw.githubusercontent.com`, so set the proxy first:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Is a mirror enough?

A mainland mirror covers formulae and bottles:

```bash
export HOMEBREW_API_DOMAIN=https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles/api
export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles
```

It does not cover:

- **Casks.** `brew install --cask` downloads each vendor's own installer, often from GitHub Releases. Mirrors do not proxy those.
- **Third-party taps.** `brew tap someone/repo` is a plain `git clone` from GitHub.
- **Formulae built from source.** The tarball comes from the upstream project's server.

Those three need a proxy.

## Common problems

**`brew update` hangs.** It is pulling taps with git. git reads `HTTPS_PROXY` too, so the variables above fix it.

**The proxy disappears under `sudo`.** `sudo` clears the environment by default. Homebrew does not need sudo — do not use it.

**Stop the automatic update on every install.** `export HOMEBREW_NO_AUTO_UPDATE=1`, then run `brew update` when you want it.

## With Stellar

With the client running, the local HTTP proxy is `127.0.0.1:8668` and SOCKS5 is `127.0.0.1:1080`; use the commands above as they are. In PC mode terminal traffic already goes through the line and no variable is needed.

Related: [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy) · [GitHub slow or unreachable](https://stellar.dog/en/docs/github-slow-in-china) · [pip / conda timeouts](https://stellar.dog/en/docs/pip-conda-proxy-in-china)
