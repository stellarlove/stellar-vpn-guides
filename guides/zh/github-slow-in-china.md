# GitHub 国内克隆慢、push 超时、连不上

**一句话：`github.com` 网页能打开不代表能用——克隆很慢，而 Releases 下载和 raw 文件所在的 `*.githubusercontent.com` 直接不通。**

## 现状

2026 年 12 月在国内宽带上实测：

| 操作 | 直连 | 走代理 |
| --- | --- | --- |
| 打开 `github.com` | 通 | 通 |
| `git ls-remote`（只问一下版本） | 17 秒 | 1 秒内 |
| 浅克隆一个 75MB 的仓库 | 60 秒没下完 | 5.9 秒 |
| `raw.githubusercontent.com` | 超时 | 通 |
| `objects.githubusercontent.com`（Releases 下载） | 超时 | 通 |

## 常见报错

```
fatal: unable to access 'https://github.com/...': Failed to connect to github.com port 443 after 75000 ms

error: RPC failed; curl 92 HTTP/2 stream 5 was not closed cleanly
fatal: early EOF

ssh: connect to host github.com port 22: Connection timed out
kex_exchange_identification: Connection closed by remote host
```

## HTTPS 方式：只给 GitHub 设代理

```bash
git config --global http.https://github.com.proxy http://127.0.0.1:8668
```

这样写只影响 GitHub，公司内网的 Git 服务和国内的代码托管仍然直连。

取消：

```bash
git config --global --unset http.https://github.com.proxy
```

只想对一条命令生效：

```bash
git -c http.proxy=http://127.0.0.1:8668 clone https://github.com/owner/repo
```

## SSH 方式

`git@github.com:owner/repo.git` 这种地址走的是 SSH，**不读上面的 `http.proxy`**。在 `~/.ssh/config` 里加：

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
  ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
```

两点说明：

- **走 `ssh.github.com` 的 443 端口。** 这是 GitHub 官方提供的入口，比 22 端口更不容易被中间设备掐断。
- **macOS 上用 SOCKS5（`-X 5`），不要用 `-X connect`。** 实测 macOS 自带的 `nc` 通过 HTTP 代理建立隧道会报 `nc: Proxy error`，换成 SOCKS5 端口就正常。

Windows 用 Git 自带的 `connect.exe`：

```
ProxyCommand connect -S 127.0.0.1:1080 %h %p
```

验证：

```bash
ssh -T git@github.com
# Hi <用户名>! You've successfully authenticated...
```

## 大仓库克隆到一半断掉

```bash
git clone --depth 1 https://github.com/owner/repo    # 先只拉最新一层
cd repo
git fetch --unshallow                                 # 需要历史时再补
```

不要用网上流传的 `git config http.sslVerify false`，它关掉的是证书校验，解决不了网络问题，还会让你失去防篡改保护。

## Releases、raw 文件、gh 命令

- `curl`、`wget` 下载 Releases 或 raw 文件：设 `HTTPS_PROXY=http://127.0.0.1:8668`。
- GitHub CLI（`gh`）同样读 `HTTPS_PROXY`。
- Git LFS 的大文件走单独的连接，建议直接用环境变量而不是只设 `http.proxy`。

## 用 Stellar 的话

`github.com` 和 `*.githubusercontent.com` 都在 Stellar 的路由列表里。客户端开着时本地 HTTP 代理是 `127.0.0.1:8668`，SOCKS5 是 `127.0.0.1:1080`；开了电脑模式的话 HTTPS 和 SSH 都自动走线路，上面的配置都不需要。

相关：[终端代理配置](https://stellar.dog/docs/terminal-proxy) · [Homebrew 安装慢](https://stellar.dog/docs/homebrew-proxy-in-china) · [npm / yarn / pnpm 安装超时](https://stellar.dog/docs/npm-proxy-in-china)
