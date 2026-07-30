# ロールバック手順

1. 高影響操作または異常を検知したら、該当Agentの委譲と外部送信を停止する。
2. Gatewayの公開範囲を最小化し、必要に応じて停止する。
3. 影響した資格情報、Gateway認証、MCP認証の対応が必要な場合は、基盤運用者へエスカレーションする。
4. Agent registryのrollback targetへ、変更対象Agentのworkspace、Skill、Agent定義だけを戻す。基盤設定はこの手順で変更しない。
5. Sandboxの再作成、credentials、session、temporary fileの対応が必要な場合は、基盤運用者へ依頼する。
6. `openclaw config validate`、`openclaw security audit --deep`、受入試験を再実行する。
7. 監査記録、実行結果、承認ID、影響範囲、復旧結果を外部監査へ記録する。

環境固有のバックアップ位置、復旧責任者、RTO/RPOは `SETUP-CHECKLIST.md` に記入してください。
