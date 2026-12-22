# mac-provisioning

macOS の設定を、管理対象を明確に分けて再現するためのリポジトリです。

- chezmoi: dotfiles と安定したアプリ設定
- Homebrew Bundle: パッケージとアプリケーション
- mise: JavaScript ランタイムとグローバル JavaScript CLI
- uv: Python の開発環境とツール
- rustup: Rust ツールチェーン
- 手動設定: セキュリティ権限、秘密情報、アカウントへのログイン

詳しい管理境界は `docs/ownership.md` を参照してください。

## 新しい Mac のセットアップ

必要に応じて Xcode Command Line Tools をインストールします。

```sh
xcode-select --install
```

公式インストーラーで Homebrew を導入し、chezmoi をインストールします。

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
brew install chezmoi
```

Mac App Store にサインインした後、このリポジトリを初期化して適用します。

```sh
chezmoi init --apply suttang/mac-provisioning
```

最後に `docs/manual-steps.md` の手動作業を完了してください。age秘密鍵は`age-key-inventory.json`を台帳として、対応するBitwarden Secure Noteから復元します。

## 日常的な使い方

Terraform の共有キャッシュの使い方は [docs/terraform-plugin-cache.md](docs/terraform-plugin-cache.md) を参照してください。

適用前に変更内容を確認します。

```sh
chezmoi diff
chezmoi apply --dry-run --verbose
```

chezmoi 経由で管理ファイルを編集し、適用します。

```sh
chezmoi edit ~/.zshrc
chezmoi diff
chezmoi apply
```

リポジトリの変更を取得して、適用内容を確認します。

```sh
chezmoi git pull -- --autostash --rebase
chezmoi diff
```

ソースリポジトリから全体監査を実行します。

```sh
./scripts/audit.sh
```

## パッケージ管理方針

`~/.Brewfile` には、直接利用するパッケージだけを記載します。Homebrew が自動的に導入する依存パッケージは記載しません。リポジトリを適用すると不足項目だけがインストールされ、全パッケージの一括更新や未記載ソフトウェアの自動削除は行いません。

構成との差分候補は次のコマンドで確認できます。

```sh
brew bundle check --global --verbose
brew bundle cleanup --global
```

`brew bundle cleanup` は確認専用です。削除候補を一つずつ確認するまで `--force` を付けないでください。

## 秘密情報

このリポジトリは公開されています。SSH 秘密鍵、AWS 認証情報、SOPS/age 秘密鍵、トークン、アプリケーションのデータベース、ブラウザープロファイル、ログインセッションのエクスポートは絶対に追加しないでください。

chezmoiの`private_`接頭辞は適用先のファイル権限を制限するものであり、Git上の内容を暗号化するものではありません。秘密情報はBitwarden、macOSキーチェーン、または暗号化バックアップから手動で復元します。

SOPS/age秘密鍵は、用途別に1鍵1アイテムとしてBitwardenのSecure Noteで管理します。公開情報だけの`age-key-inventory.json`を台帳とし、`scripts/audit-age-keys.sh`が標準保存場所を自動探索して、今後追加された未登録鍵を検出します。追加・復元・再検証の手順は`docs/age-key-backup.md`を参照してください。

Codexからの操作にはローカル専用のBitwarden公式MCP Serverを使います。MCPの版と`bw` CLIの場所だけをchezmoiで設定し、`BW_SESSION`、マスターパスワード、APIキーは設定ファイルやシェル初期化ファイルへ保存しません。Vaultは必要な操作の直前に解除し、終了後に再度ロックします。

誤コミットを防ぐため、秘密情報でよく使われるファイル名を`.gitignore`で除外し、`./scripts/audit.sh`とGitHub ActionsのGitleaksで作業ツリーとGit全履歴を検査します。ローカル監査ではSSH、AWS、SOPS/ageの秘密情報が他ユーザーから読めないことも確認します。検出を無視する前に、該当する秘密情報を失効・再発行してください。
