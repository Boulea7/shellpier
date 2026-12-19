<p align="center">
  <img src="assets/banner.png" alt="ShellPier: a pier connecting two terminals" width="960">
</p>

<p align="center"><strong>讓自己的 AI 助理暫時連上另一台電腦。</strong></p>

<p align="center">
  <a href="README.md">简体中文</a> · 繁體中文 · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/Boulea7/shellpier/releases"><img src="https://img.shields.io/github/v/release/Boulea7/shellpier?include_prereleases&amp;label=preview" alt="Preview release"></a>
  <a href="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml"><img src="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white" alt="Go 1.26+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Boulea7/shellpier" alt="MIT license"></a>
</p>

ShellPier 支援執行指令、使用互動式終端機及透過 SFTP 傳輸檔案，不提供遠端桌面控制。無須安裝系統 SSH 服務。

**先決定要開放哪些權限。** 預設情況下，持有存取憑證的人可以用啟動共享的帳號執行指令、存取檔案及轉送 TCP 流量。若只想分享資料夾，請在 `share` 後加上 `--root DIR`，將 `DIR` 換成資料夾路徑。再加上 `--access-mode sftp-readonly` 即可設為唯讀。資料夾模式無法執行下方的 `whoami`。

## 用自己的兩台電腦測試連線

兩台電腦都要從[發行頁面](https://github.com/Boulea7/shellpier/releases)下載符合各自作業系統與處理器架構的預覽版 ZIP，解壓縮後在該資料夾開啟終端機。支援 Windows 10/11、Linux 和 macOS 13 以上版本。另見[安裝與啟動方式](docs/install.md)及 [Windows 7/8 指南](docs/legacy-windows.md)。

下例採用預設權限，兩台電腦必須能直接連線。每一步只需執行一行指令。Windows PowerShell 用第一行，macOS 或 Linux 用第二行。

**1. 目標端**　啟動共享，讓終端機保持開啟。

```powershell
.\shellpier.exe share --output access.json
```

```sh
./shellpier share --output access.json
```

**2. 控制端**　透過私密管道將目標端產生的 `access.json` 傳到控制端解壓縮後的資料夾。這是存取憑證，請勿公開。

```powershell
.\shellpier.exe connect '@access.json' -- whoami
```

```sh
./shellpier connect '@access.json' -- whoami
```

**3. 確認帳號並結束共享**　輸出應為目標端啟動共享的帳號。共享預設持續 3 小時。要提前結束，請在目標端按 Ctrl+C。刪除憑證檔案無法撤銷存取權。

## 進階用法

- 用 `shellpier shell '@access.json'` 開啟互動式終端機。AI 助理可使用 `shellpier --json exec '@access.json' --command whoami` 或 `shellpier mcp serve`。用 `shellpier --json schema` 查詢介面。請依上例補上執行檔路徑。
- [指令手冊](docs/commands.md)涵蓋批次與串流傳輸、背景工作、多個連接埠轉送、SOCKS5 及使用者層級的服務。[v0.8](CHANGELOG.md) 新增由目標端管理的 `terminals`、反向 SOCKS5 及遠端檔案複製。
- 若因 NAT 無法直接連線，請參閱[個人或團隊中繼伺服器](docs/relay.md)及[使用情境](docs/workflows.md)。

詳細指南以簡體中文撰寫。

[文件首頁](docs/README.md) · [疑難排解](docs/troubleshooting.md) · [安全說明](SECURITY.md) · [開發指南](docs/development.md) · [參與貢獻](CONTRIBUTING.md) · [取得協助](SUPPORT.md) · [MIT 授權](LICENSE) · [第三方聲明](THIRD_PARTY_NOTICES.md)

MIT © [Boulea7](https://github.com/Boulea7)
