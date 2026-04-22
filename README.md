# gaic - AI-powered Git Commit Message Generator

`claude -p` を使って staged な変更から自動でコミットメッセージを生成するツール。

## インストール

```bash
# PATH に追加（例: ~/.zshrc に記載）
export PATH="/path/to/gaic:$PATH"
```

## 使い方

```bash
git add <files>

git-ai-commit          # 生成 → 確認後コミット（デフォルト）
git-ai-commit --dry-run  # 生成 → 表示のみ
git-ai-commit --yes      # 生成 → 即コミット（確認なし）
```

## エイリアス（推奨）

```zsh
# ~/.zshrc
alias gaic='git-ai-commit'
alias gaicn='git-ai-commit --dry-run'
alias gaicy='git-ai-commit --yes'
```

```gitconfig
# ~/.gitconfig
[alias]
  aic  = "!git-ai-commit"
  aicn = "!git-ai-commit --dry-run"
  aicy = "!git-ai-commit --yes"
```

## オプション

| オプション | 説明 |
|---|---|
| `-n`, `--dry-run` | メッセージを表示するだけ（コミットしない） |
| `-y`, `--yes` | 確認なしで即コミット |
| `-h`, `--help` | ヘルプを表示 |

## 仕組み

1. `git diff --cached` でステージ済みの差分を取得
2. 直近5件の `git log` をスタイル参考として含める
3. `claude -p` に投げてコミットメッセージを生成
4. `feat / fix / refactor / docs / test / chore / style / perf` から type を選択し日本語で出力

## 依存

- [Claude Code CLI](https://claude.ai/code) (`claude` コマンドが使える状態であること)
- Git
