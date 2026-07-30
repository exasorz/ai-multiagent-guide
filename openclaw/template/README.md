# OpenClaw マルチエージェント・テンプレート

[`../docs/implementation-instructions.md`](../docs/implementation-instructions.md) を実装するための、環境非依存のテンプレートです。

## 使い方

1. [`SETUP-CHECKLIST.md`](./SETUP-CHECKLIST.md) で、既存OpenClaw環境から読み取る値と、Agent追加に必要な値を決定する。
2. 既存 `openclaw.json` を読み取り、Agent rosterの形式、既存Agent、Tool policy、Skill、Sandbox、MCP依存を確認する。
3. `workspaces/` をAgentごとの実workspaceへコピーする。
4. 既存Agent rosterに、承認済みのAgent定義だけを最小差分で追加または更新する。
5. `example-specialist` を複製してドメイン固有のSpecialistを作成する。テンプレートのままAgent rosterへ登録しない。
6. `schemas/` を検証Pluginまたはwrapperへ組み込む。Pluginが未導入なら、高影響処理を有効化しない。
7. `operations/` と `tests/` を運用手順・受入試験の起点として利用する。

## 重要な制約

- `{{...}}` はOpenClawの構文ではなく、利用者が置換するプレースホルダーです。
- シークレット、認証情報、実行時SQLite、会話履歴、実ログはこのディレクトリへ保存しないでください。
- `openclaw.json`、Gateway、Channel、MCP server、Plugin、Sandbox、Logging、credentialsなど、OpenClawインストール側で管理する基盤設定は作成・置換しません。
- Agent定義は設定テンプレートをコピーせず、対象環境の既存Agent rosterに対する最小差分としてAIが適用します。
- OpenClawの設定は対象バージョンの `openclaw config schema` を正とします。

## 構成

```text
template/
├── README.md
├── SETUP-CHECKLIST.md
├── .gitignore
├── workspaces/
├── schemas/
├── operations/
└── tests/
```
