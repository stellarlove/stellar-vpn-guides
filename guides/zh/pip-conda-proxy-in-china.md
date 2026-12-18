# pip、conda、uv 国内下载超时

**一句话：PyPI 本身只是慢，换镜像就够；真正下不动的是镜像不收录的东西——PyTorch 的 CUDA 版本、安装时从 GitHub 拉的文件、运行时下载的数据。**

## 现状

2026 年 12 月在国内宽带上实测：

| 域名 | 直连 |
| --- | --- |
| `pypi.org` | 通，但一次请求约 5 秒 |
| `files.pythonhosted.org` | 通，约 3 秒 |
| `download.pytorch.org` | 连接被断开 |
| `raw.githubusercontent.com` | 超时 |
| `repo.anaconda.com`、`conda.anaconda.org` | 通 |

## 常见报错

```
ReadTimeoutError: HTTPSConnectionPool(host='files.pythonhosted.org', port=443): Read timed out.

WARNING: Retrying (Retry(total=4, ...)) after connection broken by 'ConnectTimeoutError'

ERROR: Could not find a version that satisfies the requirement torch
```

## 方案一：镜像

只装 PyPI 上的普通包，这个最省事：

```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## 方案二：代理

单次：

```bash
pip install --proxy http://127.0.0.1:8668 requests
```

长期：

```bash
pip config set global.proxy http://127.0.0.1:8668
```

或者用环境变量，pip、uv、poetry、pdm 都读：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
```

**用 HTTP 代理，不要用 SOCKS。** pip 走 SOCKS 需要先装 `pysocks`，而装它本身就要联网。

### conda

```bash
conda config --set proxy_servers.http http://127.0.0.1:8668
conda config --set proxy_servers.https http://127.0.0.1:8668
```

取消：`conda config --remove-key proxy_servers`。

### uv

uv 读 `HTTPS_PROXY`。想同时用镜像：

```bash
export UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple
```

## 镜像管不到的地方

这几种情况换了镜像照样失败，只能走代理：

- **PyTorch 的 CUDA 版本。** `pip install torch --index-url https://download.pytorch.org/whl/cu124` 指定了官方源，镜像不生效。
- **从 Git 安装。** `pip install git+https://github.com/...` 走的是 git，见 [GitHub 克隆慢](https://stellar.dog/docs/github-slow-in-china)。
- **安装或运行时再下载的东西。** `nltk.download()`、`playwright install`、`spacy download`、各种自动下载权重的库，它们从 GitHub 或自己的 CDN 拉文件。
- **Hugging Face 模型。** 见 [国内下载 Hugging Face 模型](https://stellar.dog/docs/huggingface-in-china)。

## 常见问题

**设了代理报 SSL 错误。** 多半是代理地址写成了 `https://127.0.0.1:8668`。本地代理是 HTTP 协议，`HTTPS_PROXY` 的值也要以 `http://` 开头。

**公司内网的私有源连不上了。** 把它加进 `NO_PROXY`：`export NO_PROXY=localhost,127.0.0.1,pypi.内网域名`。

**Docker 构建里的 pip。** 构建过程在容器里，读不到你 shell 的变量，要用 `--build-arg HTTPS_PROXY=...`，见 [docker pull 超时](https://stellar.dog/docs/docker-pull-in-china)。

## 用 Stellar 的话

客户端开着时用 `http://127.0.0.1:8668` 即可。开了电脑模式则不需要任何设置，pip 和它在后台触发的下载都会自动走线路。

相关：[终端代理配置](https://stellar.dog/docs/terminal-proxy) · [国内下载 Hugging Face 模型](https://stellar.dog/docs/huggingface-in-china) · [npm / yarn / pnpm 安装超时](https://stellar.dog/docs/npm-proxy-in-china)
