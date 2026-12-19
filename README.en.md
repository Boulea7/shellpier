<p align="center">
  <img src="assets/banner.png" alt="ShellPier: a pier connecting two terminals" width="960">
</p>

<p align="center"><strong>Give your AI agent temporary access to another computer.</strong></p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · English · <a href="README.ja.md">日本語</a> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/Boulea7/shellpier/releases"><img src="https://img.shields.io/github/v/release/Boulea7/shellpier?include_prereleases&amp;label=preview" alt="Preview release"></a>
  <a href="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml"><img src="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white" alt="Go 1.26+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Boulea7/shellpier" alt="MIT license"></a>
</p>

ShellPier supports commands, interactive terminals and SFTP transfers without a system SSH service. It does not provide remote desktop control.

**Choose permissions first.** By default, ticket holders can run commands, access files and forward TCP traffic as the user who starts sharing. To share only a folder, add `--root DIR` to `share`, replacing `DIR` with its path. Add `--access-mode sftp-readonly` to prevent writes. Folder mode blocks the `whoami` check below.

## Test a connection between two computers you own

On each computer, download the preview ZIP for its OS and CPU from [Releases](https://github.com/Boulea7/shellpier/releases). Extract it and open a terminal in that directory. ShellPier supports Windows 10/11, Linux and macOS 13+. See [installation and launchers](docs/install.md) or the [Windows 7/8 guide](docs/legacy-windows.md).

This example uses default permissions and requires direct connectivity. In each step run the first line in Windows PowerShell or the second on macOS or Linux.

**1. Target** — Start sharing and leave this terminal open.

```powershell
.\shellpier.exe share --output access.json
```

```sh
./shellpier share --output access.json
```

**2. Controller** — Transfer the generated `access.json` privately to the extracted folder on the controller. Treat it as a credential.

```powershell
.\shellpier.exe connect '@access.json' -- whoami
```

```sh
./shellpier connect '@access.json' -- whoami
```

**3. Verify and stop** — Expect the account that started sharing on the target. Press Ctrl+C on the target to stop before the default three hours are up. Deleting the ticket file does not revoke access.

## Next steps

- Open a terminal with `shellpier shell '@access.json'`. Agents can use `shellpier --json exec '@access.json' --command whoami` or `shellpier mcp serve`. Inspect interfaces with `shellpier --json schema`. Use the executable path shown above.
- The [command reference](docs/commands.md) covers batch and stream transfers, jobs, multiple port forwards, SOCKS5 and user services. [Version 0.8](CHANGELOG.md) adds host-managed `terminals`, reverse SOCKS5 and remote file copying.
- If NAT prevents a direct connection, see [personal or team relays](docs/relay.md) and [workflows](docs/workflows.md).

Detailed guides are in Chinese.

[Documentation](docs/README.md) · [Troubleshooting](docs/troubleshooting.md) · [Security](SECURITY.en.md) · [Development](docs/development.md) · [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

MIT © [Boulea7](https://github.com/Boulea7)
