# npm, yarn and pnpm timing out in China

**Short version: `registry.npmjs.org` is reachable from China. When `npm install` hangs, it is usually a package's postinstall script downloading a binary from GitHub.**

## Where things stand

Measured on a mainland broadband line in December 2026:

| Host | Used for | Direct |
| --- | --- | --- |
| `registry.npmjs.org` | the packages | works, about 1 s |
| `nodejs.org` | node-gyp headers | works |
| `objects.githubusercontent.com` | binaries on GitHub Releases | times out |
| `raw.githubusercontent.com` | scripts, config files | times out |

So the dependency tree resolves quickly, then one package's `postinstall` sits for minutes and fails. Electron, packages with native modules and CLI tools shipped as binaries are the usual suspects.

## Typical errors

```
npm error code ETIMEDOUT
npm error network request to https://registry.npmjs.org/... failed

RequestError: connect ETIMEDOUT 20.205.243.166:443

Error: read ECONNRESET   (inside the postinstall log)
```

## Set the proxy

Environment variables are the most widely honoured — npm, pnpm, yarn and most postinstall scripts read them:

```bash
export HTTPS_PROXY=http://127.0.0.1:8668
export HTTP_PROXY=http://127.0.0.1:8668
export NO_PROXY=localhost,127.0.0.1,::1
```

Or in npm's own config:

```bash
npm config set proxy http://127.0.0.1:8668
npm config set https-proxy http://127.0.0.1:8668
# undo
npm config delete proxy
npm config delete https-proxy
```

Yarn 2+ (Berry), in `.yarnrc.yml`:

```yaml
httpProxy: "http://127.0.0.1:8668"
httpsProxy: "http://127.0.0.1:8668"
```

## The trap: Node's built-in fetch ignores proxy variables

Some postinstall scripts and CLI tools download with Node's built-in `fetch`, which **ignores `HTTPS_PROXY` by default**. Measured on Node 24: with only `HTTPS_PROXY` set the request times out; with this variable added it returns normally:

```bash
export NODE_USE_ENV_PROXY=1
```

It needs a recent Node (late 22.x releases and 24). Older versions have no such switch; the traffic has to be captured at the system level instead, for example with Stellar's PC mode.

## Is a mirror enough?

```bash
npm config set registry https://registry.npmmirror.com
```

A mirror replaces the registry only. It does nothing for files a postinstall fetches from GitHub, unless that package happens to support a mirror variable, such as:

```bash
export ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
```

Every package names its variable differently, and you have to switch the registry back to publish. For a project with many dependencies a proxy is less work.

## Common problems

**A stale proxy in `.npmrc`.** If you once configured another tool whose port is now dead, npm keeps dialling it. Check `npm config get proxy` and delete it if wrong.

**CI or Docker builds.** The container cannot see your shell variables; pass `--build-arg HTTPS_PROXY=...`. See [docker pull times out](https://stellar.dog/en/docs/docker-pull-in-china).

**A private company registry stopped working.** Add its host to `NO_PROXY`.

## With Stellar

With the client running, use `http://127.0.0.1:8668`. In PC mode npm, postinstall scripts and Node's fetch all go through the line with no variables at all.

Related: [terminal proxy setup](https://stellar.dog/en/docs/terminal-proxy) · [GitHub slow or unreachable](https://stellar.dog/en/docs/github-slow-in-china) · [pip / conda timeouts](https://stellar.dog/en/docs/pip-conda-proxy-in-china)
