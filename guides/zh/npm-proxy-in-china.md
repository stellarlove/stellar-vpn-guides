# npm、yarn、pnpm 国内安装超时

**一句话：`registry.npmjs.org` 在国内是通的；`npm install` 卡住，多半卡在某个包的 postinstall 脚本去 GitHub 下载二进制文件。**

## 现状

2026 年 12 月在国内宽带上实测：

| 域名 | 用途 | 直连 |
| --- | --- | --- |
| `registry.npmjs.org` | 包本体 | 通，约 1 秒 |
| `nodejs.org` | node-gyp 头文件 | 通 |
| `objects.githubusercontent.com` | GitHub Releases 上的二进制 | 超时 |
| `raw.githubusercontent.com` | 脚本、配置文件 | 超时 |

所以现象是：依赖树很快解析完，然后停在某个包的 `postinstall` 上很久，最后报超时。常见的有 Electron、各种带原生模块的包、命令行工具的二进制分发。

## 常见报错

```
npm error code ETIMEDOUT
npm error network request to https://registry.npmjs.org/... failed

RequestError: connect ETIMEDOUT 20.205.243.166:443

Error: read ECONNRESET   (出现在 postinstall 日志里)
```

## 设置代理

环境变量是最通用的，npm、pnpm、yarn 和大多数 postinstall 脚本都读：

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

也可以写进 npm 配置：

```bash
npm config set proxy http://127.0.0.1:8668
npm config set https-proxy http://127.0.0.1:8668
# 取消
npm config delete proxy
npm config delete https-proxy
```

Yarn 2 以上（Berry）在 `.yarnrc.yml` 里：

```yaml
httpProxy: "http://127.0.0.1:8668"
httpsProxy: "http://127.0.0.1:8668"
```

## 坑：Node 自带的 fetch 不读代理变量

有些 postinstall 脚本和命令行工具用 Node 内置的 `fetch` 下载文件，而它**默认忽略 `HTTPS_PROXY`**。在 Node 24 上实测：只设 `HTTPS_PROXY` 时请求超时，加上下面这个变量后正常返回：

```bash
export NODE_USE_ENV_PROXY=1
```

这个变量需要较新的 Node 版本（22 的后期版本和 24）。老版本没有这个开关，只能让流量在系统层面走代理，比如 Stellar 的电脑模式。

## 换镜像够不够

```bash
npm config set registry https://registry.npmmirror.com
```

镜像只替换 registry。postinstall 去 GitHub 下的文件它管不了，除非那个包恰好支持镜像变量，比如：

```bash
export ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
```

每个包的变量名都不一样，而且发布私有包时还得把 registry 换回来。项目里依赖多的话，直接走代理更省事。

## 常见问题

**`.npmrc` 里有旧的代理设置。** 以前配过别的工具、端口已经失效时，npm 会一直连那个死端口。`npm config get proxy` 看一眼，不对就删掉。

**CI 或 Docker 构建里。** 容器读不到你 shell 的变量，用 `--build-arg HTTPS_PROXY=...` 传进去，见 [docker pull 超时](https://stellar.dog/docs/docker-pull-in-china)。

**公司私有 registry 连不上了。** 把它的域名加进 `NO_PROXY`。

## 用 Stellar 的话

客户端开着时用 `http://127.0.0.1:8668`。开了电脑模式则 npm、postinstall 脚本和 Node 的 fetch 都会自动走线路，不需要任何变量。

相关：[终端代理配置](https://stellar.dog/docs/terminal-proxy) · [GitHub 克隆慢、连不上](https://stellar.dog/docs/github-slow-in-china) · [pip / conda 下载超时](https://stellar.dog/docs/pip-conda-proxy-in-china)
