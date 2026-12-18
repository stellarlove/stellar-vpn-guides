# pip, conda and uv timing out in China

**Short version: PyPI itself is only slow, and a mirror fixes that. What really fails is everything a mirror does not carry — CUDA builds of PyTorch, files fetched from GitHub at install time, data downloaded at run time.**

## Where things stand

Measured on a mainland broadband line in December 2026:

| Host | Direct |
| --- | --- |
| `pypi.org` | works, about 5 s per request |
| `files.pythonhosted.org` | works, about 3 s |
| `download.pytorch.org` | connection reset |
| `raw.githubusercontent.com` | times out |
| `repo.anaconda.com`, `conda.anaconda.org` | work |

## Typical errors

```
ReadTimeoutError: HTTPSConnectionPool(host='files.pythonhosted.org', port=443): Read timed out.

WARNING: Retrying (Retry(total=4, ...)) after connection broken by 'ConnectTimeoutError'

ERROR: Could not find a version that satisfies the requirement torch
```

## Option 1 — a mirror

For ordinary PyPI packages this is the least work:

```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## Option 2 — a proxy

Once:

```bash
pip install --proxy http://127.0.0.1:8668 requests
```

Permanently:

```bash
pip config set global.proxy http://127.0.0.1:8668
```

Or environment variables, which pip, uv, poetry and pdm all read:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
```

**Use the HTTP proxy, not SOCKS.** pip needs `pysocks` for SOCKS, and installing it needs the network.

### conda

```bash
conda config --set proxy_servers.http http://127.0.0.1:8668
conda config --set proxy_servers.https http://127.0.0.1:8668
```

Undo with `conda config --remove-key proxy_servers`.

### uv

uv reads `HTTPS_PROXY`. To add a mirror as well:

```bash
export UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple
```

## What a mirror does not cover

These fail with a mirror configured and need a proxy:

- **CUDA builds of PyTorch.** `pip install torch --index-url https://download.pytorch.org/whl/cu124` names the official index, so the mirror is bypassed.
- **Installing from Git.** `pip install git+https://github.com/...` goes through git; see [GitHub slow or unreachable](https://stellar.dog/en/docs/github-slow-in-china).
- **Downloads at install or run time.** `nltk.download()`, `playwright install`, `spacy download` and libraries that fetch weights on first use pull from GitHub or their own CDN.
- **Hugging Face models.** See [downloading Hugging Face models from China](https://stellar.dog/en/docs/huggingface-in-china).

## Common problems

**SSL error after setting the proxy.** Usually the address was written as `https://127.0.0.1:8668`. The local proxy speaks HTTP, so the value of `HTTPS_PROXY` also starts with `http://`.

**A private company index stopped working.** Add it to `NO_PROXY`: `export NO_PROXY=localhost,127.0.0.1,pypi.internal.example`.

**pip inside a Docker build.** The build runs in a container and cannot see your shell variables; pass `--build-arg HTTPS_PROXY=...`. See [docker pull times out](https://stellar.dog/en/docs/docker-pull-in-china).

## With Stellar

With the client running, use `http://127.0.0.1:8668`. In PC mode nothing needs configuring: pip and anything it downloads in the background go through the line.

Related: [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy) · [Hugging Face models from China](https://stellar.dog/en/docs/huggingface-in-china) · [npm / yarn / pnpm timeouts](https://stellar.dog/en/docs/npm-proxy-in-china)
