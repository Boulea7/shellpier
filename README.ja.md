<p align="center">
  <img src="assets/banner.png" alt="ShellPier: a pier connecting two terminals" width="960">
</p>

<p align="center"><strong>自分の AI エージェントに、別のパソコンへのアクセスを一時的に許可する。</strong></p>

<p align="center">
  <a href="README.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.en.md">English</a> · 日本語 · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <a href="https://github.com/Boulea7/shellpier/releases"><img src="https://img.shields.io/github/v/release/Boulea7/shellpier?include_prereleases&amp;label=preview" alt="Preview release"></a>
  <a href="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml"><img src="https://github.com/Boulea7/shellpier/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white" alt="Go 1.26+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Boulea7/shellpier" alt="MIT license"></a>
</p>

ShellPier ではコマンドの実行、対話型ターミナルの利用、SFTP によるファイル転送ができます。システムに SSH サービスをインストールする必要はありません。デスクトップの遠隔操作には対応していません。

**共有する範囲を先に決めてください。** 既定では、チケットを持つ人が共有を開始したユーザーの権限でコマンドを実行し、ファイルを操作したり TCP 通信を転送したりできます。フォルダーだけを共有するには `share` に `--root DIR` を追加し、`DIR` をフォルダーのパスに置き換えます。さらに `--access-mode sftp-readonly` を付けると読み取り専用になります。フォルダー共有では以下の `whoami` は実行できません。

## 手元のパソコン 2 台で接続を確認する

それぞれの OS と CPU に合うプレビュー版の ZIP を[リリース一覧](https://github.com/Boulea7/shellpier/releases)からダウンロードし、展開先でターミナルを開きます。対応 OS は Windows 10/11、Linux、macOS 13 以降です。[インストールと起動方法](docs/install.md)や [Windows 7/8 向けの手順](docs/legacy-windows.md)も参照してください。

ここでは直接通信できる 2 台で既定の権限を使います。各手順で Windows PowerShell なら 1 行目、macOS または Linux なら 2 行目だけを実行します。

**1. 操作される側**　共有を開始し、ターミナルを開いたままにします。

```powershell
.\shellpier.exe share --output access.json
```

```sh
./shellpier share --output access.json
```

**2. 操作する側**　相手のパソコンで生成された `access.json` を安全な経路でこちらの展開先に転送します。このファイルは認証情報なので公開しないでください。

```powershell
.\shellpier.exe connect '@access.json' -- whoami
```

```sh
./shellpier connect '@access.json' -- whoami
```

**3. 確認と終了**　共有を開始したアカウント名が表示されれば成功です。共有は既定で 3 時間続きます。早めに終了するには、共有を開始したターミナルで Ctrl+C を押します。チケットファイルを削除してもアクセス権は失効しません。

## そのほかの使い方

- 対話型ターミナルは `shellpier shell '@access.json'` で開きます。エージェントからは `shellpier --json exec '@access.json' --command whoami` または `shellpier mcp serve` を使えます。インターフェースの確認には `shellpier --json schema` を使います。実行ファイルのパスは上の例に合わせてください。
- [コマンド一覧](docs/commands.md)では一括転送、ストリーム転送、バックグラウンドジョブ、複数ポートの転送、SOCKS5、ユーザー単位のサービスを解説しています。[v0.8](CHANGELOG.md) ではホスト側で管理する `terminals`、リバース SOCKS5、リモートファイルのコピーが加わりました。
- NAT で直接接続できない場合は、[個人やチームで運用するリレー](docs/relay.md)と[利用例](docs/workflows.md)をご覧ください。

詳細なガイドは中国語です。

[ドキュメント](docs/README.md) · [トラブルシューティング](docs/troubleshooting.md) · [セキュリティ](SECURITY.en.md) · [開発](docs/development.md) · [貢献方法](CONTRIBUTING.md) · [サポート](SUPPORT.md) · [MIT ライセンス](LICENSE) · [第三者の権利表記](THIRD_PARTY_NOTICES.md)

MIT © [Boulea7](https://github.com/Boulea7)
