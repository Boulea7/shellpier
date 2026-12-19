<p align="center">
  <img src="assets/banner.png" alt="ShellPier: a pier connecting two terminals" width="960">
</p>

<p align="center"><strong>让自己的 AI Agent 临时连上另一台电脑。</strong></p>

<p align="center">
  简体中文 · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/Boulea7/shellpier/releases"><img src="https://img.shields.io/github/v/release/Boulea7/shellpier?include_prereleases&amp;label=preview" alt="Preview release"></a>
  <a href="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml"><img src="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white" alt="Go 1.26+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Boulea7/shellpier" alt="MIT license"></a>
</p>

ShellPier 支持命令执行、交互终端和 SFTP 文件传输，不提供桌面控制。无需安装系统 SSH 服务。

**先选权限。** 默认共享允许持票人以目标端当前用户的权限执行命令、操作文件和转发 TCP 流量。只分享文件夹时，给 `share` 加上 `--root DIR`，将 `DIR` 换成实际目录。再加 `--access-mode sftp-readonly` 可限制为只读。目录模式下无法运行下面的 `whoami`。

## 用两台自己的电脑验证连接

在两端从 [Releases](https://github.com/Boulea7/shellpier/releases) 下载匹配系统和 CPU 的预览版 ZIP，解压后在该目录打开终端。支持 Windows 10/11、Linux 和 macOS 13+。另见[安装与双击启动](docs/install.md)和[旧版 Windows 7/8 指南](docs/legacy-windows.md)。

以下示例使用默认权限，要求两台电脑能直接互通。每步任选对应的一行，第一行用于 Windows PowerShell，第二行用于 macOS 或 Linux。

**1. 目标电脑**　启动共享，保持此终端运行。

```powershell
.\shellpier.exe share --output access.json
```

```sh
./shellpier share --output access.json
```

**2. 控制电脑**　通过私密渠道将目标电脑生成的 `access.json` 传到控制端的解压目录。它是访问凭据，切勿公开。

```powershell
.\shellpier.exe connect '@access.json' -- whoami
```

```sh
./shellpier connect '@access.json' -- whoami
```

**3. 核对并结束**　输出应为目标电脑上启动共享的账户。回到目标端按 Ctrl+C 即可提前结束共享。默认时长为 3 小时，删除票据文件不会撤销连接。

## 继续使用

- 交互终端用 `shellpier shell '@access.json'`。Agent 可用 `shellpier --json exec '@access.json' --command whoami` 或 `shellpier mcp serve`。用 `shellpier --json schema` 查询接口。请按上例补上可执行文件路径。
- [命令手册](docs/commands.md)涵盖清单和管道传输、后台任务、多端口转发、SOCKS5 和用户级服务。[v0.8 更新](CHANGELOG.md)包括目标端托管的 `terminals`、反向 SOCKS5 和远端文件复制。
- 两端因 NAT 无法直连时，参阅[自建或团队中继](docs/relay.md)和[使用场景](docs/workflows.md)。

[文档首页](docs/README.md) · [排障](docs/troubleshooting.md) · [安全说明](SECURITY.md) · [开发指南](docs/development.md) · [参与贡献](CONTRIBUTING.md) · [获取帮助](SUPPORT.md) · [MIT 许可](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)

MIT © [Boulea7](https://github.com/Boulea7)
