# Homebrew 国内安装慢、超时

**一句话：卡住的不是 `brew.sh`，而是 `*.githubusercontent.com`——安装脚本和预编译包（bottle）都从那里下。**

## 真正卡住的是哪里

2026 年 12 月在国内宽带上实测：

| 用途 | 域名 | 直连 |
| --- | --- | --- |
| 安装脚本 | `raw.githubusercontent.com` | 超时 |
| 软件信息 | `formulae.brew.sh` | 通，约 2 秒 |
| bottle 清单 | `ghcr.io` | 通 |
| bottle 文件本体 | `pkg-containers.githubusercontent.com` | 超时 |

所以现象是：`brew install` 能查到软件、能显示版本，然后停在 `Fetching` 不动。实测直连 `brew fetch jq` 90 秒没有完成，走代理几秒就下完。

## 设置代理

Homebrew 用 `curl` 下载，读标准变量：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
brew install jq
```

只想对这一次生效：

```bash
env https_proxy=http://127.0.0.1:8668 http_proxy=http://127.0.0.1:8668 brew install jq
```

也可以用 SOCKS5：`export ALL_PROXY=socks5://127.0.0.1:1080`。

## 第一次安装 Homebrew

安装脚本本身就在 `raw.githubusercontent.com` 上，所以要先设代理再装：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 换镜像够不够

国内镜像能解决 formula 和 bottle：

```bash
export HOMEBREW_API_DOMAIN=https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles/api
export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles
```

但镜像管不到这几种情况：

- **cask（图形应用）。** `brew install --cask` 下载的是各厂商自己的安装包，很多放在 GitHub Releases 上，镜像站不代理。
- **第三方 tap。** `brew tap 某人/某仓库` 是直接 `git clone` GitHub。
- **从源码编译的软件。** 源码包来自上游各自的服务器。

这三种只能走代理。

## 常见问题

**`brew update` 卡住。** 它在用 git 拉取 tap。git 同样读 `HTTPS_PROXY`，设了上面的变量就行。

**`sudo` 之后代理没了。** `sudo` 默认会清掉环境变量。Homebrew 本身不需要 sudo，不要加。

**不想每次自动更新。** `export HOMEBREW_NO_AUTO_UPDATE=1`，需要时手动 `brew update`。

## 用 Stellar 的话

客户端开着时本地 HTTP 代理在 `127.0.0.1:8668`，SOCKS5 在 `127.0.0.1:1080`，直接用上面的命令。开了电脑模式的话终端流量已经自动走线路，不用设变量。

相关：[终端代理配置](https://stellar.dog/docs/terminal-proxy) · [GitHub 克隆慢、连不上](https://stellar.dog/docs/github-slow-in-china) · [pip / conda 下载超时](https://stellar.dog/docs/pip-conda-proxy-in-china)
