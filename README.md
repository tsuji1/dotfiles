# dotfiles

`~/.config` は、既存の設定を保持しながら不足しているファイルだけを配置します。`gh` の既定設定は初回だけローカルにコピーします。旧インストールが `~/.config` 全体や Windows の `gh` フォルダーをこのリポジトリにリンクしていた場合は、現在の認証情報や設定をローカルのフォルダーに引き継ぎます。

Codex / Claude Code の設定も次のファイルで管理します。

- `.codex/defaults.toml` のモデル設定 → `~/.codex/config.toml`
- `.codex/keybindings.json` → `~/.codex/keybindings.json`
- `.claude/settings.json` → `~/.claude/settings.json`

インストーラーは設定ファイルだけを接続し、既存ファイルは退避します。
認証情報・会話履歴・キャッシュ・プラグインなどは管理対象外です。
これらのディレクトリは Git の許可リスト方式にしているため、追加で管理する設定は
`.gitignore` と両 OS のインストーラーにも明示的に追加してください。

### Codex の共通設定と PC 固有設定

共通の既定モデルは `.codex/defaults.toml` の `gpt-6.2-sol` です。
インストーラーは各マシンの `~/.codex/config.toml` に既定モデルを反映し、Codex の起動時更新チェックを無効にします。
信頼済みプロジェクト、許可パス、Windows アプリや MCP のパスは各 PC の設定ファイルに残ります。
新しい PC ではインストーラーを実行し、必要なプロジェクトをその PC の Codex で信頼してください。

旧インストーラーが作った設定ファイルへのリンクは、既存設定を引き継いだ実ファイルに切り替わります。
移行やモデル変更の前の設定は `~/.dotbackup/` に退避します。
共通設定を変更したら、各 PC でインストーラーを再実行してください。設定だけなら Windows は `-NoDeps`、Linux / macOS は `--no-deps` を使えます。

Codex CLI は mise が更新します。Bash などで `mise activate` が有効なら、前回の確認から24時間経過した後、プロンプトが表示されるタイミングでバックグラウンド更新が始まります。SSH 先も同じ設定が適用されます。ログイン前から定時に動く仕組みではないため、確認時刻はシェルの利用状況に応じます。

## Windows

通常の（管理者ではない）PowerShellで、リポジトリのルートから実行します。
Windows PowerShell 5.1 / PowerShell 7 に対応し、Git Bashは不要です。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\.bin\install.ps1
```

設定の配置だけ行う場合、または変更予定を確認する場合：

```powershell
.\.bin\install.ps1 -NoDeps
.\.bin\install.ps1 -WhatIf
```

- 置き換えるホーム直下の設定やプロファイルは `~/.dotbackup/<日時>/` に退避します。
- `.config` の通常のファイルはシンボリックリンクで接続します。権限がない場合はハードリンク、別ドライブなどでそれも作れない場合はコピーに切り替えます。
- PowerShell 5.1 / 7 のプロファイルと、Windows版Neovimの設定先も用意します。
- `skills/` は `~/.claude/skills` と `~/.agents/skills` に接続します。同名の旧 `~/.codex/skills` の実体は退避します。
- 依存ツールはScoop、Git、WezTerm、PowerShell 7、mise設定内のツール、agy、Neovimプラグインを導入します。tmux/TPMはWindowsでは導入しません。Scoopを新規導入するときはCurrentUserの実行ポリシーをRemoteSignedに設定します。
- 検証用に `-HomeDirectory <一時フォルダー>` を指定できます。設定配置の確認には `-NoDeps` も付けてください。

Git Bashからの `bash .bin/install.sh` も、このPowerShellスクリプトへ転送します。

## Linux / macOS

```bash
bash .bin/install.sh
# 設定の配置だけ
bash .bin/install.sh --no-deps
```
