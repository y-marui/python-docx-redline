---
description: docx-redline の開発で AI が従う、作業前の確認事項、設計・コーディング規則、Git 運用、エラー対応、タスク別の手順（バグ修正・機能実装・テスト作成）、レビューチェックリスト、ローカルコマンドと CI の順序、pre-commit フック、コードレビュー要件、テンプレートから作成した直後の初期設定。
read_when: コード変更・バグ修正・テスト作成・レビューの前、または make コマンド・CI・pre-commit の構成を確認するとき。
---

# Development Rules

`AI_CONTEXT.md` から分離した、作業の進め方に関する規則。タスク開始時に読む。

## Pre-Coding Checklist

不明・未定の項目があれば**作業前に1回でまとめて**質問する。推測で進めない。

**確認必須:**
- ゴール（完了条件）
- 言語・FW・バージョン制約
- 新規 or 既存コード修正
- テストの要否
- 影響範囲

**確認不要（既存コードに合わせて進める）:**
- コードスタイル / ファイル配置 / 軽微な実装詳細

## Development Philosophy

- まず小さなツールを構築する（段階的に拡張する）
- ローカルファーストのデザインを優先する（外部サービス依存を避ける）
- インフラストラクチャを最小限に保つ
- **最小限の依存関係**: 新規依存追加前に既存の依存で解決できないか必ず検討する
- オフライン機能を優先する（外部サービスなしで動作することを基本とする）

## Code Design Principles

- **変更範囲は必要最小限**（Over-engineering しない）
- **YAGNI**: 今必要ない機能は実装しない
- **DRY の判断**: 2回の重複では抽象化しない、3回目で検討
- **既存コードの再利用**: 新規実装前に類似機能がないか確認
- **TODO/FIXME を残さない**: 実装するか、issue として記録する
- **既存コードのパターンに従う**: 命名規則・アーキテクチャ・ディレクトリ構造

## Coding Rules

- 可読性優先
- 関数は **50行以内**
- 単一責務
- コメントは「なぜそうするか」のみ。コードから自明な処理には書かない

## Git Workflow

- **Conventional Commits** 形式（`feat` / `fix` / `refactor` / `docs` / `chore`）
- **WIP 禁止**: 動作しないコードはコミットしない
- ブランチ戦略・PR フローなど開発者向け詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照

## Error & Debug Handling

- エラー発生時は **原因分析 → 修正方針説明 → 実装** の順で進める
- エラーログ・スタックトレースは必ず**全文確認**してから対応（推測で修正しない）
- デバッグ用の `print` 文は本番コードに残さない

## Task Workflows

**バグ修正:**
1. 再現確認
2. 原因特定
3. 最小修正
4. テスト追加

**機能実装:**
1. `docs/specification.md` で仕様確認
2. `docs/architecture.md` でアーキテクチャ確認
3. 最小変更で実装
4. テスト追加

**テスト作成:**
1. テスト対象の仕様を `docs/specification.md` で確認
2. 正常系・異常系・境界値を洗い出す
3. fixture は `tests/conftest.py` に定義
4. モックは Protocol ベースで注入する
5. テスト名は `test_<対象>_<条件>_<期待結果>` の形式

## Review Checklist

- 仕様準拠
- テスト存在
- 可読性
- 依存関係問題なし

## CI / Local Development Commands

```sh
make install        # uv sync
make lint           # ruff check .
make format         # ruff format .
make type           # mypy src
make test           # pytest
make all            # lint + type + test
make update-charter # git subtree pull で dev-charter を最新化
```

CI（GitHub Actions）は push / PR のたびに `security` → `lint`（ruff check / format / mypy）→ `test`（pytest）→ `build` の順で実行。

## Pre-commit Hooks (.pre-commit-config.yaml)

セキュリティ・品質チェックが自動で走る。セットアップ手順は [CONTRIBUTING.md](CONTRIBUTING.md) を参照。以下が有効:

| フック | 内容 |
|---|---|
| gitleaks | シークレット検出（`.gitleaks.toml` 設定） |
| detect-private-key | SSH 秘密鍵検出 |
| detect-dotenv | `.env` ファイルのコミットをブロック |
| no-hardcoded-local-paths | ローカル絶対パスのハードコードをブロック |
| check-added-large-files | 500 KB 超ファイルをブロック |
| trailing-whitespace / end-of-file-fixer | 空白・改行の正規化 |
| check-yaml / check-json / check-merge-conflict | 構文・競合チェック |
| shellcheck | シェルスクリプト静的解析 |

**コードレビュー要件:**
- `main` に到達するコミットは必ず他の開発者がレビューする
- 認証・認可・暗号化・データアクセスに関わる変更はセキュリティレビューを必須とする

## Initial Template Setup

テンプレートから新規プロジェクトを作成した直後は、以下を優先して実施する。

1. `docs/dev-charter/topics/GITHUB_SETTINGS.md` に従い GitHub リポジトリ設定を適用する
2. `README_TEMPLATE-jp.md` → `README-jp.md`、`README_TEMPLATE.md` → `README.md` にリネームしてテンプレート README を置き換える
3. `LICENSE` の `[YEAR]` / `[AUTHOR]`、README / FUNDING の `{user}` / `{repo}` / `{workflow}` / `[USERNAME]` / `[BMC_USERNAME]` を実値に置き換える
