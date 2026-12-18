# Ollama pull slow or stuck in China

**Short version: the Ollama background service downloads the model, not the terminal you typed in. `export HTTPS_PROXY` in the shell does nothing; the proxy has to be set on the service.**

## Why the shell variable has no effect

`ollama pull` only tells the service on `127.0.0.1:11434` to fetch something. The process that talks to the internet is that service, and it started without your proxy variables.

The manifest comes from `registry.ollama.ai`, which is reachable from China. The model files sit in object storage overseas, and a multi-gigabyte transfer over a long cross-border connection tends to slow down and then drop.

## What it looks like

```
pulling manifest
pulling 6a0746a1ec1a...  37% ▕████      ▏ 1.7 GB/4.7 GB  56 KB/s  14h22m

Error: max retries exceeded: unexpected EOF

Error: pull model manifest: Get "https://registry.ollama.ai/v2/...": dial tcp: i/o timeout
```

## Set HTTPS_PROXY only, never HTTP_PROXY

Ollama pulls over HTTPS only. If the service also gets `HTTP_PROXY`, requests from the client to the local service can be sent into the proxy, and `ollama run` stops reaching its own server.

## macOS

```bash
launchctl setenv HTTPS_PROXY http://127.0.0.1:8668
```

Then **quit Ollama from the menu bar and open it again** so it picks the variable up.

Undo with `launchctl unsetenv HTTPS_PROXY`. The setting does not survive a reboot; run it again afterwards.

## Linux (systemd)

```bash
sudo systemctl edit ollama
```

In the editor that opens:

```ini
[Service]
Environment="HTTPS_PROXY=http://127.0.0.1:8668"
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

## Windows

Under System Properties → Environment Variables, add a user variable `HTTPS_PROXY` with the value `http://127.0.0.1:8668`, then quit Ollama from the tray and start it again.

## Docker

```bash
docker run -d -e HTTPS_PROXY=http://host.docker.internal:8668 \
  -v ollama:/root/.ollama -p 11434:11434 ollama/ollama
```

Inside a container `127.0.0.1` is the container itself, so point at the host with `host.docker.internal`, and let the proxy on the host accept LAN connections (in Stellar, turn on HTTP proxy sharing).

## An interrupted pull resumes

`ollama pull` resumes. Run the same command again and the part already downloaded is kept.

## Another route: pull from Hugging Face

Ollama can run GGUF models straight from Hugging Face:

```bash
ollama run hf.co/bartowski/Llama-3.2-3B-Instruct-GGUF
```

The service still does the download, so the proxy is set the same way. For Hugging Face itself see [downloading Hugging Face models from China](https://stellar.dog/en/docs/huggingface-in-china).

## With Stellar

`registry.ollama.ai` is in Stellar's routed list. With the client running, point the service's `HTTPS_PROXY` at `http://127.0.0.1:8668`. In PC mode the service's traffic goes through the line without any change.

Related: [Hugging Face models from China](https://stellar.dog/en/docs/huggingface-in-china) · [docker pull times out](https://stellar.dog/en/docs/docker-pull-in-china) · [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy)
