# Stellar VPN guides · 使用指南

Practical, copy-pasteable guides for people who need Google, Instagram, YouTube, ChatGPT and Claude to keep working from China, and for developers running Claude Code / Codex / Gemini CLI there. Bilingual (中文 / English). Product site: **https://stellar.dog**.

给准备回国的留学生、海外华人，以及需要在国内使用 Claude Code / Codex / Gemini 的开发者的实用指南，中英双语。

## Guides · 指南

| 中文 | English |
| --- | --- |
| [回国前的网络准备清单](guides/zh/returning-to-china.md) | [Keep Google, Instagram and ChatGPT working after moving back to China](guides/en/returning-to-china.md) |
| [Claude Code、Codex、Gemini CLI 在国内连不上怎么办](guides/zh/claude-code-in-china.md) | [Claude Code, Codex and Gemini CLI from China](guides/en/claude-code-in-china.md) |
| [Linux 上安装 VPN（Ubuntu / Debian / Fedora / 服务器）](guides/zh/linux-vpn.md) | [VPN on Linux: Ubuntu, Debian, Fedora and headless servers](guides/en/linux-vpn.md) |
| [终端代理配置：git、npm、pip、brew、curl](guides/zh/terminal-proxy.md) | [Terminal proxy setup: git, npm, pip, brew, curl](guides/en/terminal-proxy.md) |
| [回国后哪些网站和 App 需要 VPN](guides/zh/what-needs-vpn-in-china.md) | [Which sites and apps need a VPN in China](guides/en/what-needs-vpn-in-china.md) |
| [docker pull 超时怎么办](guides/zh/docker-pull-in-china.md) | [docker pull times out in China](guides/en/docker-pull-in-china.md) |
| [国内下载 Hugging Face 模型](guides/zh/huggingface-in-china.md) | [Downloading Hugging Face models from China](guides/en/huggingface-in-china.md) |
| [Codex CLI 国内使用：代理环境变量、登录卡住和 403 的解决办法](guides/zh/codex-cli-in-china.md) | [Codex CLI in China: proxy environment variables, stuck login and the 403 region error](guides/en/codex-cli-in-china.md) |
| [Gemini CLI 国内使用：User location is not supported 和登录卡住的解决办法](guides/zh/gemini-cli-in-china.md) | [Gemini CLI in China: 'User location is not supported' and stuck login](guides/en/gemini-cli-in-china.md) |
| [Cursor、VS Code Copilot 国内连不上：代理设置和 Model not available 的原因](guides/zh/cursor-copilot-in-china.md) | [Cursor and VS Code Copilot in China: proxy settings and the 'Model not available' error](guides/en/cursor-copilot-in-china.md) |
| [GitHub 国内克隆慢、push 超时、连不上：git 代理和 SSH 走 443 的写法](guides/zh/github-slow-in-china.md) | [GitHub slow or unreachable in China: git proxy settings and SSH over port 443](guides/en/github-slow-in-china.md) |
| [Homebrew 国内安装慢、超时：代理设置和镜像的边界](guides/zh/homebrew-proxy-in-china.md) | [Homebrew slow or timing out in China: proxy settings and what mirrors cannot fix](guides/en/homebrew-proxy-in-china.md) |
| [pip、conda、uv 国内下载超时：代理设置和镜像管不到的地方](guides/zh/pip-conda-proxy-in-china.md) | [pip, conda and uv timing out in China: proxy settings and what mirrors miss](guides/en/pip-conda-proxy-in-china.md) |
| [npm、yarn、pnpm 国内安装超时：代理设置和 postinstall 下载失败](guides/zh/npm-proxy-in-china.md) | [npm, yarn and pnpm timing out in China: proxy settings and failing postinstall downloads](guides/en/npm-proxy-in-china.md) |
| [Ollama 国内拉模型慢、卡住：给后台服务设代理的正确方法](guides/zh/ollama-pull-slow-in-china.md) | [Ollama pull slow or stuck in China: setting the proxy on the background service](guides/en/ollama-pull-slow-in-china.md) |

## Scripts · 脚本

- `scripts/install-stellar-helper.sh` — install the standalone CLI helper on Linux (amd64 / arm64) or macOS:

  ```bash
  curl -fsSL https://raw.githubusercontent.com/stellarlove/stellar-vpn-guides/main/scripts/install-stellar-helper.sh | bash
  stellar-helper login
  stellar-helper lines
  sudo stellar-helper connect --lineIndex 0 -c allowlist
  ```

- `snippets/shell-proxy.sh`, `snippets/git-proxy.sh`, `snippets/ssh-config-github` — proxy snippets for the terminal (HTTP `8668`, SOCKS5 `1080` by default).

## Platforms · 平台

Windows · macOS · iOS · Android · Linux (deb / AppImage / CLI). One account, every platform. Downloads: https://stellar.dog/downloads · Docs: https://stellar.dog/manual · FAQ: https://stellar.dog/faq

Issues and PRs welcome — corrections to any command are especially appreciated.
