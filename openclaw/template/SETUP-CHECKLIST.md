# 環境依存設定・変更チェックリスト

このファイルは、既存OpenClaw環境を読み取り、Agent追加に必要な値と基盤側の前提条件を整理するためのものです。`openclaw.json` や基盤設定ファイルを新規作成・置換するためのテンプレートではありません。値が未確定で安全性に影響する場合は、該当Agentを追加しないでください。

## 1. 実行環境

| 項目 | 設定値 | 参照箇所 |
| --- | --- | --- |
| OpenClawバージョン／release tag | `{{OPENCLAW_VERSION}}` | live schema確認 |
| Gateway設定の実パス | `{{OPENCLAW_CONFIG_PATH}}` | デプロイ手順 |
| Agent workspace基底パス | `{{WORKSPACE_ROOT}}` | Agent workspace追加 |
| Agent state/agentDir基底パス | `{{AGENT_DIR_ROOT}}` | Agent roster差分 |

## 2. 信頼境界とアクセス

| 項目 | 設定値 | 必須判断 |
| --- | --- | --- |
| 信頼境界の説明 | `{{TRUST_BOUNDARY_DESCRIPTION}}` | 1 Gatewayに敵対的利用者を混在させない |
| 承認者・承認経路 | `{{APPROVAL_OWNER_AND_CHANNEL}}` | 高影響操作の単回承認 |
| 別Gatewayへ分離する対象 | `{{SEPARATE_GATEWAY_BOUNDARIES}}` | 組織・資格情報・テナント |

## 3. Agentとモデル

| Agent | workspace | agentDir | primary model | owner | 状態 |
| --- | --- | --- | --- | --- | --- |
| 既存default Agent | `{{EXISTING_DEFAULT_WORKSPACE}}` | `{{EXISTING_DEFAULT_AGENT_DIR}}` | `{{EXISTING_DEFAULT_MODEL}}` | `{{EXISTING_DEFAULT_OWNER}}` | defaultを解除し定義を維持 |
| orchestrator | `{{ORCHESTRATOR_WORKSPACE}}` | `{{ORCHESTRATOR_AGENT_DIR}}` | `{{ORCHESTRATOR_MODEL}}` | `{{ORCHESTRATOR_OWNER}}` | pending-validation |
| reviewer | `{{REVIEWER_WORKSPACE}}` | `{{REVIEWER_AGENT_DIR}}` | `{{REVIEWER_MODEL}}` | `{{REVIEWER_OWNER}}` | blocked/pending-validation |
| fallback-incubator | `{{FALLBACK_WORKSPACE}}` | `{{FALLBACK_AGENT_DIR}}` | `{{FALLBACK_MODEL}}` | `{{FALLBACK_OWNER}}` | blocked/pending-validation |
| `<domain>-specialist` | `{{SPECIALIST_WORKSPACE}}` | `{{SPECIALIST_AGENT_DIR}}` | `{{SPECIALIST_MODEL}}` | `{{SPECIALIST_OWNER}}` | candidate/evaluation/approved |

- OrchestratorとFallbackは高精度モデルを原則とします。
- SpecialistとReviewerは、リスク、失敗影響、context長、費用で選びます。
- 既存default Agentのworkspace、agentDir、model、Skill、Tool policy、Bindingは変更しません。`default: true` だけをOrchestratorへ移します。
- Reviewerはread-only Sandboxを保証できる場合、Fallbackは許可外egressを防止できる場合だけactiveへ変更します。Specialistは人間承認と受入試験後だけ登録します。

## 4. 既存Sandboxの前提確認

| 項目 | 設定値 |
| --- | --- |
| Sandbox backend | `{{SANDBOX_BACKEND}}` |
| 実行時間上限 | `{{SUBAGENT_RUN_TIMEOUT_SECONDS}}` |

Dockerを使えない場合、SSH/OpenShell/別ホストで同じ境界が保証されるとは仮定しないでください。filesystem、network、credential、process、cleanupを個別に評価してください。

この章は既存基盤の確認用です。backend、image、network、bind、リソース上限を本テンプレートから作成・変更しないでください。Agent単位overrideで安全要件を満たせない場合は、必要な基盤変更として利用者へ報告します。

## 5. 既存MCP、Plugin、外部接続の前提確認

| 項目 | 設定値 | 必須判断 |
| --- | --- | --- |
| MCP server一覧 | `{{MCP_SERVERS}}` | serverごとに最小権限 |
| 高影響Tool承認Plugin | `{{APPROVAL_PLUGIN_PATH}}` | plan hash、単回利用、期限 |
| 外部監査ストア | `{{EXTERNAL_AUDIT_SINK}}` | lossless要件時に必須 |

この章は既存依存の確認用です。MCP server、Plugin、認証情報、宛先allowlistを本テンプレートから作成・変更しないでください。追加Agentが必要とする既存Toolが不足する場合は、`BLOCKED BY FOUNDATION` として基盤管理手順へ引き継ぎます。

## 6. 既存監査の前提確認

| 項目 | 設定値 |
| --- | --- |
| Agent run/tool actionを確認できる既存監査 | `{{AUDIT_AVAILABILITY}}` |
| 高影響操作の外部監査先 | `{{EXTERNAL_AUDIT_SINK}}` |

この章は既存基盤の確認用です。Session scope、監査、ログ、Telemetry、保持期限を本テンプレートから作成・変更しないでください。

## 7. 反映前の必須確認

- [ ] `openclaw config schema` を対象バージョンで取得した。
- [ ] `openclaw config validate` が成功した。
- [ ] Agent workspaceとagentDirがAgent間で重複していない。
- [ ] 既存default Agentの定義を記録し、`default: true` だけをOrchestratorへ移す差分を確認した。
- [ ] 既存 `tools.elevated.enabled`、Tool policy、MCP、Plugin、チャネルの値を読み取り、追加Agentの要件を満たすか確認した。
- [ ] 既存Host Exec approvalsの `askFallback` と `autoAllowSkills` を確認した。
- [ ] 基盤設定の変更が必要な項目を、Agent追加差分と分離して利用者へ報告した。
- [ ] 既存のsecret解決方式を確認した。追加対応が必要なら変更せず、基盤側の未解決前提として報告した。
- [ ] 高影響操作の承認、監査、ロールバックを定義した。
- [ ] `tests/acceptance-tests.md` を実施し、実施日時、証拠、`PASS / FAIL / NOT APPLICABLE / BLOCKED BY FOUNDATION`、未解決前提を記録した。
