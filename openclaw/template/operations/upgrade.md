# アップグレード手順

1. 対象releaseと変更履歴を確認する。
2. 基盤運用者が管理するGateway設定とstate DBには変更を加えず、変更対象Agent workspaceとAgent定義差分をバックアップする。
3. `openclaw config schema` の新旧差分を保存する。
4. Agent定義、Skill、handoff schemaを再評価し、Plugin、MCP、Sandbox imageなど基盤側に必要となる変更は `BLOCKED BY FOUNDATION` として基盤管理手順へ引き継ぐ。
5. 検証環境で `openclaw config validate`、`openclaw doctor`、`openclaw security audit --deep`、受入試験を実施する。
6. 本番反映は承認後に行い、失敗時は `rollback.md` に従う。

`openclaw doctor --fix` は変更内容を確認してから実行してください。
