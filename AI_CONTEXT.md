---
description: AI ツール向けの共通コンテキスト。Word 文書を変更履歴付きで編集する CLI（docx-redline）の、参照順序・プロジェクト概要・モジュール構成・憲章の適用・言語方針・禁止事項を定める。セッション開始時に読む。
read_when: セッション開始時、およびプロジェクト固有のルールを確認・追記するとき。
---

# AI_CONTEXT.md

> このファイルは Claude Code・GitHub Copilot など AI ツールが唯一参照するコンテキストファイルです。
> セッション開始時に必ず読み込んでください。

---

## Reference Order (for AI)

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `CONTRIBUTING.md`（PR・Issue ルール・開発フロー）

必要に応じて以下を参照する（順不同）:

- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/file-map.md`（ファイルレベルの依存関係 ※情報が足りない・古い場合は適宜探索し、追記・更新する）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/cli-reference.md`（CLI 詳細）
- `docs/ui-design.md`（UI 設計・コンポーネント仕様）
- `docs/development-rules.md`（作業前の確認事項・設計とコーディングの規則・Git 運用・タスク別の手順・レビュー観点・make コマンド・pre-commit。コード変更・テスト作成・レビューの前に読む）

---

## Project Overview

**目的:** Word (`.docx`) 文書を、その場限りのスクリプトを書かずに安全な最小差分の
Word変更履歴（Track Changes）として編集するCLI。校閲作業のたびに `lxml` で
OOXMLを直接いじる使い捨てPythonスクリプトを書いていたのを、恒久的なコマンド一式に
置き換えるために作られた。

**チーム規模:** 個人利用ツール。

**技術スタック:**

バージョン管理・パッケージ管理・Lint/Format・型チェックの一般方針は
[docs/dev-charter/topics/python/PYTHON_DEV_ENV.md](docs/dev-charter/topics/python/PYTHON_DEV_ENV.md)
（CLI 部分は
[docs/dev-charter/topics/python/PYTHON_CLI.md](docs/dev-charter/topics/python/PYTHON_CLI.md)）
を参照。

主要依存:

| 項目 | バージョン |
|------|-----------|
| typer | ^0.12（CLI） |
| lxml | ^5.0（OOXML操作。型スタブがないため `[[tool.mypy.overrides]]` で ignore_missing_imports） |

**主要ディレクトリ:**

```
src/docx_redline/   # パッケージ本体
tests/unit/         # 単体テスト
tests/integration/  # CLIの end-to-end テスト（typer.testing.CliRunner）
docs/               # 仕様書・ナレッジベース（人間・AI 共用。仕様変更は依頼・承認を経て記述）
docs/dev-charter/   # 開発憲章（git subtree で取り込み）
```

**モジュール構成と依存方向:**

```
cli → (text_ops | comments | cleanup | inspect | validate) → package → ooxml
```
逆依存禁止。循環依存禁止。`ooxml.py` はどのモジュールにも依存しない最下層。

**モジュール一覧:**

| モジュール | 役割 |
|---|---|
| `ooxml` | WordprocessingML の名前空間・要素生成・IDアロケータなどの低レベルヘルパー |
| `package` | `.docx` (zip) をパートごとに読み書きする `DocxPackage` |
| `text_ops` | run境界をまたいでも安全なテキスト置換・段落置換・段落挿入エンジン |
| `comments` | Wordコメントの追加・一覧・全削除（`comments.xml` 配管の自動生成含む） |
| `cleanup` | 書式のみの変更履歴（`w:pPrChange`）の除去 |
| `inspect` | 段落単位のダンプ（style・改ページ・ins/del・変更履歴付きテキスト） |
| `validate` | 納品前の安全確認チェック群 |
| `cli` | 上記を typer のサブコマンドとして束ねる |

**AI コンテキスト優先順位:**
1. タスクコンテキスト（Issue / Pull Request）
2. プロジェクトコンテキスト（`AI_CONTEXT.md`・プロジェクトドキュメント）
3. 開発憲章（`docs/dev-charter/`）
4. グローバルコンテキスト

---

## PowerPoint extension

`pptx-redline` は本文を変更せず、モダンコメントを文字範囲またはスライド全体に追加する。
`pptx_cli → pptx_comments / pptx_validate → pptx → package` の依存方向を守る。
既存の ZIP 読み書きを再利用し、Word コマンドと独立させる。
対応範囲・JSON 入力・制約の正本は README-jp.md、ファイル一覧は docs/file-map.md。

## Applied Charter Principles

作業前の確認事項・設計とコーディングの規則・Git 運用・エラー対応・タスク別の手順・レビュー観点は
[docs/development-rules.md](docs/development-rules.md) にある。以下は常時守る原則。テンプレートから作成した直後の初期設定も同ファイルの「Initial Template Setup」を参照。

### Work Stance

- **スコープ厳守**: 会話の主題・タスク・ゴールを AI が勝手に変更しない。話題変更はユーザーが明示するか、AI の提案をユーザーが許可した場合のみ
- **不明点の扱い**: 重要な情報不足や曖昧さは質問する。軽微な不足は合理的な仮定で補い、仮定を明示する。推測で断定しない
- 大きな変更前に方針を説明してから着手する

### Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は `docs/` 内のファイルに限らず、`AI_CONTEXT.md`・`README.md` 等のルートファイルも含む。

### dev-charter Modification Rules

`docs/dev-charter/` 配下のファイルを**直接編集しない**。

- 変更が必要な場合は dev-charter リポジトリ本体に Issue を立て、`git subtree pull` でアップデートを取り込む
- `git subtree pull` によるアップデートのみ許可する

### Charter Lookup

不明点が憲章に関係する場合は全ファイルを検索せず、以下の手順で参照する:

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project-Specific Rules

### Monetization Policy

- 独自の課金システムは**原則禁止**（メンテナンスコスト・セキュリティリスクのため）
- OSS の場合: **Buy Me a Coffee + GitHub Sponsors** を使用する
- マネタイズを本格検討する場合は `MONETIZATION.md` をリポジトリに作成し、この `AI_CONTEXT.md` に概要を追記する

### Language Policy

このプロジェクトは **OSS** のため、ドキュメント・コード・コメントは**英語**を基本とする。

| ファイル | 言語 |
|---|---|
| `README.md` | 英語（国際的な参照用） |
| `README-jp.md` | 日本語（正本）※ 必要に応じて作成 |
| ソースコード・コメント | 英語 |
| `AI_CONTEXT.md` | 日本語（開発チーム内部ツール、ユーザー判断による） |

日英両方のドキュメントが存在する場合は**日本語版を正本**として編集し、英語版をそれに合わせて更新する（英語版を独立して編集しない）。

### docs/ Role

| 対象 | 役割 | AI の編集 |
|---|---|---|
| `docs/file-map.md` | ファイルレベルの依存関係 | **可**（情報が足りない・古い場合は直接追記・更新してよい） |
| `docs/` のそれ以外（`specification.md`・`architecture.md`・`ui-design.md` 等） | 人間・AI 共用の詳細仕様書 | 更新可。ただし仕様・設計判断の変更は、ユーザーの依頼または提案への承認を経て記述する |
| `docs/dev-charter/` | 開発憲章（git subtree） | **禁止**（直接編集しない。変更は dev-charter 本体に Issue を立て、`git subtree pull` で取り込む） |

---

## AI Tool Assignments

- **使用ツール**：Claude Code、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **このリポジトリ固有の上書き**：なし

---

## Prohibited Actions

### Security Constraints

- シークレット・API キー・パスワード・トークンを**絶対にコードに書かない**（環境変数または Secret Manager を使う）
- `.env` ファイルをコミットしない（ダミー値のみの `.env.example` をコミットする）
- SSH 秘密鍵・クラウドトークンをコミットしない
- ローカル絶対パス（`/Users/...`、`/home/...`、`C:\Users\...`）をコードにハードコードしない
- 500 KB を超えるファイルをコミットしない
- AI との会話ログをリポジトリにコミットしない
- **シークレットを含むファイルやコードを AI に渡さない**（プロンプト・コンテキスト・スクリーンショット含む）
- **AI が生成したコードは必ずレビューしてからコミットする**

### Prohibited Out-of-Scope Changes

- **API 仕様変更禁止**: API レスポンス変更・エンドポイント削除（破壊的変更で他サービスに影響）
- **設計変更禁止**: ディレクトリ構造変更・モジュール移動（アーキテクチャの一貫性を保つため）
- **大規模リファクタ禁止**: 意図しない挙動変化を防ぐため（明示的に依頼された場合を除く）
- **依存追加禁止**: ライセンス・セキュリティリスクを人間がレビューするため。必要な場合は Issue を作成する
- **WIP コミット禁止**: 動作しないコードはコミットしない
- `docs/dev-charter/` 配下を AI が直接編集しない（`docs/` のそれ以外は編集可。仕様変更は依頼・承認を経る）
