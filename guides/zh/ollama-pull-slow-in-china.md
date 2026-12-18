# Ollama 国内拉模型慢、卡住

**一句话：下载模型的是 Ollama 的后台服务，不是你敲命令的那个终端——在终端里 `export HTTPS_PROXY` 没有用，代理要设给服务。**

## 为什么终端里设了代理没用

`ollama pull` 这条命令只是通知本机 `127.0.0.1:11434` 上的服务去下载。真正连外网的是那个服务进程，它启动时没有你的代理变量。

模型清单在 `registry.ollama.ai`，国内能连上；模型文件本体放在海外的对象存储上，几个 GB 的文件跨境长连接很容易越下越慢，最后断开。

## 常见现象

```
pulling manifest
pulling 6a0746a1ec1a...  37% ▕████      ▏ 1.7 GB/4.7 GB  56 KB/s  14h22m

Error: max retries exceeded: unexpected EOF

Error: pull model manifest: Get "https://registry.ollama.ai/v2/...": dial tcp: i/o timeout
```

## 只设 HTTPS_PROXY，不要设 HTTP_PROXY

Ollama 拉模型只用 HTTPS。如果给服务设了 `HTTP_PROXY`，客户端连本机服务的请求也可能被送进代理，结果是 `ollama run` 连不上自己。

## macOS

```bash
launchctl setenv HTTPS_PROXY http://127.0.0.1:8668
```

然后**从菜单栏退出 Ollama 再重新打开**，新变量才会生效。

取消：`launchctl unsetenv HTTPS_PROXY`。重启电脑后这个设置会失效，需要重新执行。

## Linux（systemd）

```bash
sudo systemctl edit ollama
```

在打开的编辑器里写：

```ini
[Service]
Environment="HTTPS_PROXY=http://127.0.0.1:8668"
```

保存后：

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

## Windows

在「系统属性 → 环境变量」里给当前用户添加 `HTTPS_PROXY`，值为 `http://127.0.0.1:8668`，然后从托盘退出 Ollama 再打开。

## Docker

```bash
docker run -d -e HTTPS_PROXY=http://host.docker.internal:8668 \
  -v ollama:/root/.ollama -p 11434:11434 ollama/ollama
```

容器里的 `127.0.0.1` 是容器自己，要用 `host.docker.internal` 指向宿主机，并且宿主机上的代理要允许局域网连接（Stellar 里打开「分享 HTTP 代理」）。

## 断了不用重来

`ollama pull` 支持续传。中断后重新运行同一条命令，已下载的部分会保留。

## 另一条路：从 Hugging Face 拉

Ollama 可以直接运行 Hugging Face 上的 GGUF 模型：

```bash
ollama run hf.co/bartowski/Llama-3.2-3B-Instruct-GGUF
```

这同样是后台服务在下载，代理设置方法不变。Hugging Face 的细节见 [国内下载 Hugging Face 模型](https://stellar.dog/docs/huggingface-in-china)。

## 用 Stellar 的话

`registry.ollama.ai` 在 Stellar 的路由列表里。客户端开着时把服务的 `HTTPS_PROXY` 指向 `http://127.0.0.1:8668` 即可；开了电脑模式的话后台服务的流量也会自动走线路，不用改任何设置。

相关：[国内下载 Hugging Face 模型](https://stellar.dog/docs/huggingface-in-china) · [docker pull 超时](https://stellar.dog/docs/docker-pull-in-china) · [终端代理配置](https://stellar.dog/docs/terminal-proxy)
