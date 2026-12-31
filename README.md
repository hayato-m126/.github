# 共通 CI

[`ci.yaml`](.github/workflows/ci.yaml) で pre-commit と PR タイトルのチェックを実行します。

## 使い方

呼び出し元のリポジトリに `.github/workflows/ci.yaml` を作成します。
`@main` を指定すると、共通 CI の変更が次回の実行から反映されます。

```yaml
name: CI

on:
  pull_request:
    types: [opened, reopened, edited, synchronize]
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read

jobs:
  ci:
    uses: hayato-m126/.github/.github/workflows/ci.yaml@main
```

| イベント                           | pre-commit | PR タイトル |
| ---------------------------------- | ---------- | ----------- |
| PR の作成・再オープン・追加の push | 実行       | 実行        |
| PR のタイトルや説明の編集          | スキップ   | 実行        |
| 手動実行                           | 実行       | スキップ    |

## pre-commit の設定

[dotfiles の `setup-lint`](https://github.com/hayato-m126/dotfiles/blob/main/HOME/.local/bin/setup-lint) が、呼び出し元のリポジトリ直下に共通設定へのシンボリックリンクを作成します。
同じ場所に `.gitignore` がなければ新規作成し、すでにあれば、まだ除外されていないリンクのパスだけを追記します。

CI での変更は実行環境にだけ残ります。除外設定をリポジトリで共有するには、ローカルで `setup-lint` を実行し、`.gitignore` の変更をコミットしてください。
リンクを作成する場所に通常ファイルやディレクトリがある場合は、上書きせずに処理を中止します。

### dotfiles 自身での使い方

dotfiles では、呼び出し元のジョブに `use-local-dotfiles: true` を指定します。
追加のチェックアウトと `setup-lint` を省き、PR 内の `.pre-commit-config.yaml`、`.markdownlint.yaml`、`HOME/.config/cspell/`、`HOME/.config/ruff/` を使って検査します。
ほかのリポジトリではこの入力を省略できます（既定値は `false`）。

```yaml
jobs:
  ci:
    uses: hayato-m126/.github/.github/workflows/ci.yaml@main
    with:
      use-local-dotfiles: true
```
