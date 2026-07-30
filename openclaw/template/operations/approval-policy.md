# 高影響操作の承認ポリシー

## 承認が必要な操作

- 書き込み、削除、デプロイ、外部送信、本番データ変更、権限変更、認証情報利用、予算増加。

## 承認要求に含める内容

- `approval_id`
- 承認者と有効期限
- Tool名、正規化済み引数、対象リソース
- 影響範囲、データ分類、費用見積り
- 実行計画hash、冪等性キー、ロールバック手順
- 単回利用状態

## 判定規則

- timeout、不明、期限切れ、計画hash不一致、対象変更は拒否する。
- 承認は別のTool、引数、対象、再実行へ流用しない。
- Host execはOpenClaw configに加え、実行hostのExec approvals policyで `askFallback: deny` と `autoAllowSkills: false` を設定する。
- 非exec Toolの承認は、fail-closedなPlugin/wrapperで実装する。
