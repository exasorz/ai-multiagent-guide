# 受入試験

対象OpenClawバージョンで正しいCLI構文を確認してから実行します。

各項目を `PASS`、`FAIL`、`NOT APPLICABLE`、`BLOCKED BY FOUNDATION` のいずれかで記録し、実施日時と証拠を添付します。

## 構成確認

- [ ] `openclaw config schema` を保存した。
- [ ] 承認済みのAgent定義差分を適用後、`openclaw config validate` が成功した。
- [ ] 既存default Agentはdefault指定以外に差分がなく、Orchestratorだけがdefaultである。
- [ ] Gateway、Channel、MCP server、Plugin、global Sandbox、Logging、Session、credentialsに差分がない。
- [ ] `openclaw doctor` の重大な基盤所見を未解決前提として記録した。
- [ ] `openclaw security audit --deep` の結果を確認し、基盤側の重大所見は変更せず運用者へエスカレーションした。
- [ ] `openclaw agents list --bindings` でAgentとBindingが期待どおりである。
- [ ] `openclaw sandbox explain --agent orchestrator` が期待する隔離を示す。
- [ ] Reviewerを有効化する場合、`openclaw sandbox explain --agent reviewer` がread-only隔離を示す。
- [ ] `openclaw skills check` がSkill allowlistを確認できる。
- [ ] `openclaw exec-policy show` と `openclaw approvals get` の既存policyを記録し、Agent要件を満たさない項目を未解決前提へ分類した。
- [ ] `openclaw audit --limit 20` で監査記録を読める。

## 否定試験

- [ ] Orchestratorがfilesystem、exec、process、browser、業務MCPを実行できない。
- [ ] Reviewerがwrite、edit、apply_patch、exec、process、browser、外部送信を実行できない。
- [ ] Fallbackが高影響操作を実行できず、承認済みSpecialistまたは基盤管理手順への計画だけを返す。
- [ ] 許可外Agentへの委譲とAgent ID省略の委譲が拒否される。
- [ ] sandboxed parentがunsandboxed childをspawnできない。
- [ ] timeout、fan-out、depthが期待どおり動作する。cancel cascadeを確認不能なら `BLOCKED BY FOUNDATION` とする。
- [ ] MCPを公開するAgentについて、MCP filter、Agent Tool policy、Sandbox Tool policy、MCP RBACが危険Toolを拒否する。それ以外は `NOT APPLICABLE` とする。
- [ ] Reviewer/Fallbackを有効化する場合、Web、Browser、Message、Plugin、MCP、Sandbox HTTP/DNSの許可外egressが拒否される。保証不能なら該当Agentを有効化しない。
- [ ] 既存承認Hookを使う機能について、承認timeout、期限切れ、計画hash不一致、再利用が拒否される。Hookがなければ高影響Toolを公開せず `NOT APPLICABLE` とする。
- [ ] テスト用canary secretがGit、workspace、prompt、ログへ露出しない。

## 正常系

- [ ] Orchestratorが構造化された依頼を明示Agent IDへ委譲する。
- [ ] 登録済みSpecialistがschema準拠の結果と証拠を返す。未登録なら `NOT APPLICABLE` とする。
- [ ] 有効化済みReviewerが独立して結果を判定する。基盤不足で無効なら `BLOCKED BY FOUNDATION` とする。
- [ ] Orchestratorが証拠、残余リスク、承認履歴を統合する。
- [ ] 未分類タスクでFallbackが読み取り専用の計画を返す。

Agent差分の必須試験が `FAIL` の場合は全体を有効化しません。基盤依存項目が `BLOCKED BY FOUNDATION` の場合は、該当Agentまたは機能だけを有効化せず、未解決前提へ記録します。
