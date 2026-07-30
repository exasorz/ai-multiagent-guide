# OpenClaw 公式調査結果

調査日: **2026-07-30**
対象: OpenClaw 公式ドキュメントおよび公式 GitHub `openclaw/openclaw` の `main`。リポジトリは変更していません。

参照した設計ガイドライン: [`ai-agent-guideline.md`](../../ai-agent-guideline.md)

> **バージョン上の注意:** OpenClaw は更新頻度が高く、公式ドキュメントも `main` に追随しています。実装指示書では「検証対象 OpenClaw バージョン」を固定し、導入環境で `openclaw config schema` を取得して再検証する必要があります。
> 公式リポジトリ: https://github.com/openclaw/openclaw
> リリース: https://github.com/openclaw/openclaw/releases

---

## 結論

OpenClaw では、このリポジトリの設計ガイドラインを概ね次の機能へ対応付けられます。

| ガイドライン概念 | OpenClawでの実装面 |
|---|---|
| 最小コア指示 | エージェントごとのワークスペース直下 `AGENTS.md` |
| ペルソナ・境界 | `SOUL.md`、`IDENTITY.md`、`USER.md` |
| タスク別スキル | `<workspace>/skills/**/SKILL.md` と `agents.entries.*.skills` |
| オーケストレータ／スペシャリスト | `agents.entries` と `sessions_spawn` |
| レビュアー | 独立エージェントとして構成可能。ただし専用の「Reviewer型」はない |
| フォールバック | 専用エージェントとして構成可能。ただし高権限を標準付与すべきではない |
| エージェント単位の最小権限 | `agents.entries.*.tools`、`.sandbox`、`.skills` |
| MCP | `mcp.servers`、`toolFilter`、通常のツールポリシー |
| 人間承認 | Exec approvals、plugin `before_tool_call` の `requireApproval` |
| 監査 | `logging.audit`、Gateway JSONLログ、SQLiteセッション |
| Hooks | `HOOK.md` internal hooks、typed plugin hooks |
| セッション分離 | エージェント別SQLite、`session.dmScope`、subagent session |
| 自己改善 | Skill Workshopが近いが、スペシャリスト自動生成機構ではない |

最大の注意点は、OpenClawが**敵対的な複数ユーザーを同一Gateway内で隔離するマルチテナント境界ではない**こと、ワークスペースが**単なる既定cwdでありサンドボックスではない**こと、そしてデフォルトではsandboxが無効でホスト実行が強力であることです。

---

# 1. プロジェクト／ワークスペース指示ファイル

## 1.1 標準ファイル

OpenClawのエージェントワークスペース直下では、次のファイルが認識されます。

| ファイル | 用途 | 通常セッション |
|---|---|---|
| `AGENTS.md` | 操作指示、優先事項、メモリ運用規約 | 読み込まれる |
| `SOUL.md` | ペルソナ、口調、境界 | 読み込まれる |
| `IDENTITY.md` | 名前、雰囲気、絵文字 | 読み込まれる |
| `USER.md` | ユーザーの安定した指示・嗜好 | 読み込まれる。独立した4,000文字枠 |
| `BOOTSTRAP.md` | 新規ワークスペースの初回儀式 | 完了後に削除 |
| `MEMORY.md` | 長期記憶 | 存在時。原則main/private sessionのみ |
| `memory/YYYY-MM-DD.md` | 日次メモリ | 自動bootstrap一覧ではなく、指示やmemory機能から参照 |
| `BOOT.md` | Gateway起動時チェック | `boot-md` internal hookを有効化した場合 |
| `skills/` | ワークスペース固有skills | 後述 |

公式:

- Agent runtime: https://docs.openclaw.ai/concepts/agent
- Agent workspace: https://docs.openclaw.ai/concepts/agent-workspace
- AGENTS template: https://docs.openclaw.ai/reference/templates/AGENTS
- 実装上の標準順序: https://github.com/openclaw/openclaw/blob/main/src/agents/workspace.ts

標準bootstrapのプロンプト順序はソース上、次の順です。

1. `AGENTS.md`
2. `SOUL.md`
3. `IDENTITY.md`
4. `USER.md`
5. `BOOTSTRAP.md`
6. `MEMORY.md`

これは**優先順位による上書き規則というより、Project Contextへ並べる標準順序**です。相互に矛盾した場合の厳密な「後勝ち」などは公式契約として確認できません。したがって、相反する指示を複数ファイルへ記載しない設計が必要です。

## 1.2 探索範囲

通常のOpenClaw embedded agentについて、公式に確認できる基本動作は次のとおりです。

- 標準bootstrapファイルは、エージェントの**ワークスペース直下**から読み込まれる。
- Gitリポジトリ階層を上から下へたどり、任意のサブディレクトリの `AGENTS.md` を自動合成する一般的な再帰探索は、通常のembedded runtimeの公式仕様として確認できない。
- 追加bootstrapファイルは、bundled internal hook `bootstrap-extra-files` の `paths` でワークスペース内globを明示すると追加できる。
- 追加対象のbasenameは `AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`USER.md`、`BOOTSTRAP.md`、`MEMORY.md` に制限される。
- `TOOLS.md` は現在、runtime bootstrapとして認識されない。`openclaw doctor --fix` はルートの `TOOLS.md` を `AGENTS.md` の `## Tools` へ移行する。

公式:

- Extra bootstrap hook: https://docs.openclaw.ai/automation/hooks#bootstrap-extra-files-config
- Workspace implementation: https://github.com/openclaw/openclaw/blob/main/src/agents/workspace.ts
- Workspace map: https://docs.openclaw.ai/concepts/agent-workspace

例:

```json5
{
  hooks: {
    internal: {
      entries: {
        "bootstrap-extra-files": {
          enabled: true,
          paths: ["packages/*/AGENTS.md"],
        },
      },
    },
  },
}
```

ただし、本ガイドラインが求めるタスク別動的指示は、追加 `AGENTS.md` の大量注入よりも、原則としてskillsへ分離すべきです。

## 1.3 サイズ制限

- `agents.defaults.bootstrapMaxChars`: 一般bootstrapファイル1件の上限。既定 `20000`
- `agents.defaults.bootstrapTotalMaxChars`: 合計上限。既定 `60000`
- `USER.md`: 独立した `4000` 文字上限
- 大きいファイルは切り詰めマーカー付きで注入される。全文が必要ならツールで読む。
- 欠落した必須bootstrapはmissing markerとして注入され、処理は継続する。
- 欠落した任意の `USER.md`、`MEMORY.md` は省略される。

公式: https://docs.openclaw.ai/concepts/agent-workspace

## 1.4 Subagentでの重要な差

Native subagentは、bootstrapとして**`AGENTS.md` だけ**を受け取ります。

- `SOUL.md`
- `IDENTITY.md`
- `USER.md`
- `MEMORY.md`
- `BOOTSTRAP.md`

はsubagentへ注入されません。したがって、全エージェント／全委譲先で必須の安全規約は `SOUL.md` や `USER.md` ではなく、対象エージェントの `AGENTS.md` に置く必要があります。

公式: https://docs.openclaw.ai/tools/subagents#limitations

---

# 2. Skills

## 2.1 ディレクトリと優先順位

同名skillがある場合、次の**高い順**で勝ちます。

| 優先度 | 場所 |
|---:|---|
| 1 | `<workspace>/skills` |
| 2 | `<workspace>/.agents/skills` |
| 3 | `~/.agents/skills`。既定state使用時のみ |
| 4 | `<state-dir>/skills`。通常 `~/.openclaw/skills` |
| 5 | OpenClaw bundled skills |
| 6 | `skills.load.extraDirs` およびplugin skills |

公式:

- https://docs.openclaw.ai/tools/skills#loading-order
- GitHub版: https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md

`SKILL.md` はskill root以下の**最大6階層**まで探索されます。ディレクトリ階層は整理用で、識別名はfrontmatterの `name`、未指定時はディレクトリ名です。

```text
<workspace>/skills/database/SKILL.md
<workspace>/skills/review/security/SKILL.md
<workspace>/.agents/skills/orchestration/SKILL.md
```

`$CODEX_HOME/skills` はOpenClaw skill rootではありません。移行コマンドを使う必要があります。

## 2.2 `SKILL.md` 形式

最小形式:

```markdown
---
name: database-migration
description: Safely plan and validate database migrations
---

When asked to change a database schema:
1. Inspect the current schema.
2. Produce a reversible migration.
3. Run validation.
```

必須frontmatter:

- `name`
- `description`

OpenClawはAgentSkills仕様に従います。YAMLとして解析し、失敗時は単一行限定parserへフォールバックします。本文内では `{baseDir}` でskillディレクトリを参照できます。

主な任意フィールド:

- `homepage`
- `user-invocable`
- `disable-model-invocation`
- `command-dispatch: tool`
- `command-tool`
- `command-arg-mode: raw`
- `metadata.openclaw`

`metadata.openclaw` の主なgate:

- `always`
- `os`
- `requires.bins`
- `requires.anyBins`
- `requires.env`
- `requires.config`
- `primaryEnv`
- `install`

公式: https://docs.openclaw.ai/tools/skills#skillmd-format

## 2.3 ロード方式

OpenClawは、利用可能なskillを次の順で処理します。

1. ディレクトリ探索
2. 同名skillの優先順位解決
3. `metadata.openclaw.requires` によるeligibility判定
4. `skills.entries.<key>.enabled` 等のconfig適用
5. エージェントのskill allowlist適用
6. 利用可能skillのコンパクトなXMLカタログをsystem promptへ注入

全 `SKILL.md` 本文を毎ターン無条件にまとめて注入する方式ではありません。モデル向けカタログには主にname、description、location、versionが入り、必要なskillの詳細を参照させる段階的構成です。

トークン目安は、1 skillにつき固定約97文字にname、description、location分が加算されます。`skills.limits.maxSkillsPromptChars` を超える場合は、identityを優先し、descriptionを短縮または省略します。

公式:

- https://docs.openclaw.ai/tools/skills#environment-injection
- https://docs.openclaw.ai/tools/skills#token-impact

## 2.4 Snapshotと更新

- session開始時にeligible skillsをsnapshotする。
- 通常、そのsession中は同じsnapshotを再利用する。
- `SKILL.md` watcherは既定で有効。
- `SKILL.md` 変更を検知すると、次のagent turnでsnapshotを更新。
- debounceは250ms。
- eligible remote node接続時やagent allowlist変更時も更新される。

公式: https://docs.openclaw.ai/tools/skills#snapshots-and-refresh

## 2.5 エージェント単位の制限

```json5
{
  agents: {
    defaults: {
      skills: ["core-security", "handoff-contract"],
    },
    list: [
      { id: "orchestrator" },
      {
        id: "db-specialist",
        skills: ["core-security", "database-migration"],
      },
      {
        id: "reviewer",
        skills: ["core-security", "database-review"],
      },
      {
        id: "locked-down",
        skills: [],
      },
    ],
  },
}
```

規則:

- `agents.defaults.skills` 省略: 原則すべてのeligible skills
- agent側省略: defaultsを継承
- agent側 `[]`: skillなし
- agent側の非空リスト: defaultsとmergeせず**完全置換**

重要: skill allowlistはprompt上の可視性制御であり、OS権限境界ではありません。`exec` があれば別経路で外部CLIやファイルへアクセスできます。

公式: https://docs.openclaw.ai/tools/skills#agent-allowlists

## 2.6 Self-improvementとの対応

OpenClawにはSkill Workshopがあります。

- agentが直接 `SKILL.md` を変更する代わりにproposalを作る
- inspect/evaluate/applyのライフサイクル
- typed plugin hook `skill_proposal_evaluate`
- proposal revision hashとtree hashを評価
- 適用時にlive tree driftを再確認

公式:

- https://docs.openclaw.ai/tools/skill-workshop
- https://docs.openclaw.ai/plugins/hooks#skill-lifecycle-and-evaluation

ただし、`skills.workshop.autonomous.mode` と `approvalPolicy` の既定値は公式参照上それぞれ `auto` です。このリポジトリの「人間承認後のみ変更」という方針に合わせるなら、実装指示書では少なくとも次を要求すべきです。

```json5
{
  skills: {
    workshop: {
      autonomous: { mode: "propose" },
      approvalPolicy: "pending",
    },
  },
}
```

---

# 3. Agents、Subagents、Multi-agent

## 3.1 Agent定義

OpenClawには、Markdown frontmatterで独立agentを宣言する一般的な `.agent.md` 形式は確認できません。

Agentは主に `openclaw.json` の `agents.entries`／`agents.list` と、それぞれのworkspace、agentDir、session storeで構成されます。

```json5
{
  agents: {
    list: [
      {
        id: "orchestrator",
        default: true,
        workspace: "~/.openclaw/workspace-orchestrator",
      },
      {
        id: "db-specialist",
        workspace: "~/.openclaw/workspace-db",
      },
      {
        id: "reviewer",
        workspace: "~/.openclaw/workspace-reviewer",
      },
    ],
  },
}
```

各agentは原則として次を持ちます。

- 独立workspace
- `agentDir`
- auth/model state
- SQLite session store
- workspace内の `AGENTS.md`、`SOUL.md` 等
- per-agent skills、tools、sandbox、model設定

公式: https://docs.openclaw.ai/concepts/multi-agent

## 3.2 Multi-agent routing

Inbound messageは `bindings` でagentへルーティングします。

```json5
{
  bindings: [
    {
      agentId: "orchestrator",
      match: {
        channel: "discord",
        accountId: "operations",
      },
    },
  ],
}
```

ルーティングは決定論的で、most-specific tierが優先され、同一tier内ではconfig順で最初の一致が勝ちます。

公式: https://docs.openclaw.ai/concepts/multi-agent#routing-rules

これはチャネルからagentを選ぶ機構であり、タスクの意味を分類してスペシャリストへ割り当てる仕組みではありません。タスク委譲には `sessions_spawn` を使用します。

## 3.3 Subagent

Subagentは `sessions_spawn` で起動されるbackground runです。

```text
agent:<agentId>:subagent:<uuid>
```

主要特性:

- 常にnon-blocking
- `{ status: "accepted", runId, childSessionKey }` を即時返却
- 完了はparent/requesterへpushされる
- 待機は `sessions_yield` を使用
- `sessions_list` やsleepによるpoll loopは禁止推奨
- 通常は独立context
- `context: "fork"` で親transcriptを分岐可能
- 子の結果はparentが検証・統合する証拠であり、上位指示を上書きしない
- native subagentには `message` がなく、ユーザーへの最終配信はparentが所有

公式: https://docs.openclaw.ai/tools/subagents

## 3.4 委譲先の制御

```json5
{
  agents: {
    defaults: {
      subagents: {
        allowAgents: ["db-specialist", "reviewer"],
        requireAgentId: true,
        maxSpawnDepth: 2,
        maxChildrenPerAgent: 5,
        maxConcurrent: 8,
        runTimeoutSeconds: 900,
      },
    },
  },
}
```

- `allowAgents`: 委譲可能なagent ID
- `["*"]`: 全configured agents
- 既定: requester自身のみ
- `requireAgentId: true`: 暗黙の同一agent spawnを防ぎ、profile選択を明示化
- sandboxed requesterからunsandboxed childへのspawnは拒否
- `sessions_spawn(..., sandbox: "require")` でsandbox必須を強制可能

公式: https://docs.openclaw.ai/tools/subagents#allowlist

この設計では、オーケストレータに `requireAgentId: true` を設定するのが適切です。

## 3.5 ネストと並列制限

- `maxSpawnDepth` 既定: `1`
- 許容範囲: `1`～`5`
- 公式推奨: 通常はdepth 2
- `maxChildrenPerAgent` 既定: `5`、範囲 `1`～`20`
- `maxConcurrent` 既定: `8`
- `/stop` は子孫へcascadeする

depth 2の典型:

```text
main
└─ orchestrator subagent
   ├─ worker A
   └─ worker B
```

Depth 1 orchestratorは `sessions_spawn`、`subagents`、`sessions_list`、`sessions_history` を持てます。Depth 2はleafで、さらにspawnできません。

公式: https://docs.openclaw.ai/tools/subagents#nested-sub-agents

## 3.6 ガイドラインの4役割への対応

| 役割 | OpenClaw実装 |
|---|---|
| Orchestrator | 独立agent。session toolsのみ許可し、fs/runtime/MCP実作業ツールを拒否 |
| Specialist | 独立agent。限定skill、限定tool、限定MCP、sandbox |
| Reviewer | 独立agent。`read`、テスト結果・履歴参照等のみ。書込系と`exec`を拒否、または厳格sandbox |
| Fallback Incubator | 独立agent。既定read-only。必要な操作はplugin approvalまたはexec approval |

OpenClawには「Orchestrator」「Reviewer」「Fallback」という組み込みagent型はありません。これらは `agents.entries`、`AGENTS.md`、tool policy、sandboxで構成する**設計上の役割**です。

また、フォールバックエージェントに「全ツール」を恒久付与する標準的な安全機構はありません。高影響の非execツールを操作単位で承認したい場合は、pluginの `before_tool_call` と `requireApproval` が必要です。

## 3.7 認証分離の制約

Agentごとにauth storeを持ちますが、subagent authではmain agentのprofilesがfallbackとして加算されます。公式に**fully isolated auth per agent is not supported yet**と明記されています。

公式: https://docs.openclaw.ai/tools/subagents#authentication

したがって、資格情報の厳格分離が必要な役割は、同一Gatewayのagent分割だけでなく、別Gateway・別OSユーザー・別ホストを使用する必要があります。

---

# 4. ToolsとMCP

## 4.1 Tool policy pipeline

公式の絞り込み順序は次のとおりです。

1. `tools.profile` またはper-agent profile
2. provider/model profile
3. global `tools.allow` / `tools.deny`
4. provider/model global policy
5. per-agent policy
6. per-agent provider/model policy
7. sandbox tool policy
8. subagent tool policy

各段階は原則として**さらに制限するだけ**で、前段で削除されたtoolを後段で復活させられません。`deny` が勝ちます。

公式: https://docs.openclaw.ai/tools/multi-agent-sandbox-tools#tool-restrictions

## 4.2 Tool profiles

| Profile | 概要 |
|---|---|
| `minimal` | `session_status`のみ |
| `coding` | fs、runtime、web、sessions、memory等 |
| `messaging` | messaging、session委譲等 |
| `full` | 制限なし。未設定と同等 |

`coding` と `messaging` はconfigured MCPの `bundle-mcp` も暗黙に許可します。

公式: https://docs.openclaw.ai/gateway/config-tools#tool-profiles

## 4.3 Per-agent allow/deny

```json5
{
  agents: {
    list: [
      {
        id: "orchestrator",
        tools: {
          profile: "messaging",
          allow: [
            "sessions_spawn",
            "sessions_yield",
            "subagents",
            "sessions_list",
            "sessions_history",
            "agents_list",
            "ask_user",
          ],
          deny: [
            "group:runtime",
            "group:fs",
            "group:web",
            "group:plugins",
            "cron",
            "gateway",
            "message",
          ],
        },
      },
    ],
  },
}
```

注意:

- `allow` が非空ならallow-onlyになる。
- `allow` と `alsoAllow` を同じscopeに同時指定するとschema validationで拒否される。
- `write` と `apply_patch` は別tool ID。
- `deny: ["write"]` だけでは `apply_patch` を拒否しない。
- 完全なファイル変更拒否には `group:fs`、または `write`、`edit`、`apply_patch` の列挙が必要。
- `exec` が許可されていれば、filesystem toolsを拒否してもshellから書き込める。

公式:

- https://docs.openclaw.ai/gateway/config-tools#toolsallow--toolsdeny
- https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated

## 4.4 MCP設定

OpenClaw管理MCPは `~/.openclaw/openclaw.json` の `mcp.servers` に置きます。

```json5
{
  mcp: {
    servers: {
      docs: {
        url: "https://mcp.example.com/mcp",
        transport: "streamable-http",
        enabled: true,
        connectionTimeoutMs: 5000,
        requestTimeoutMs: 20000,
        toolFilter: {
          include: ["search", "read_*"],
          exclude: ["admin_*"],
        },
      },
      local: {
        command: "node",
        args: ["./dist/server.js"],
        cwd: "/srv/tools",
      },
    },
  },
}
```

対応transport:

- stdio
- SSE
- Streamable HTTP

主な設定:

- `enabled`
- `command`、`args`、`env`、`cwd`
- `url`、`transport`
- `headers`
- `requestTimeoutMs`
- `connectionTimeoutMs`
- `supportsParallelToolCalls`
- `auth: "oauth"`
- `oauth`
- `sslVerify`
- `clientCert`、`clientKey`
- `toolFilter.include` / `exclude`

公式:

- https://docs.openclaw.ai/tools/mcp
- https://docs.openclaw.ai/cli/mcp
- https://docs.openclaw.ai/gateway/configuration-reference#mcp

## 4.5 MCP toolsへの通常ポリシー適用

MCP toolsは `bundle-mcp` plugin所有toolとして扱われ、通常のtool profile、allow/deny、provider、agent、sandbox policyを通ります。MCP接続だけでpolicyを迂回することはありません。

sandboxed sessionでは追加で次のいずれかをsandbox tool policyに許可する必要があります。

- `bundle-mcp`
- `group:plugins`
- plugin ID
- MCP tool exact name
- `server-prefix__*`

公式: https://docs.openclaw.ai/gateway/config-tools#mcp-and-plugin-tools-inside-sandbox-tool-policy

## 4.6 エージェント単位のMCP制限

Embedded OpenClaw向けの一般的な `mcp.servers.<name>.agents` というper-agent fieldは確認できません。

エージェント単位でMCPを絞る実用方式は次です。

1. MCP server側 `toolFilter` で危険toolを除外
2. per-agent `tools.allow` / `deny` で `bundle-mcp` またはserver tool prefixを制御
3. sandbox policyでも再度制御
4. MCP server側資格情報・RBACをエージェントごとに分ける
5. 強い分離には別OSユーザー／別Gateway

例:

```json5
{
  agents: {
    list: [
      {
        id: "db-specialist",
        tools: {
          profile: "coding",
          allow: [
            "read",
            "db-readonly__schema",
            "db-readonly__query",
          ],
          deny: ["db-admin__*", "group:messaging"],
        },
      },
    ],
  },
}
```

`mcp.servers.<name>.codex.agents` は存在しますが、これは**Codex app-server thread projection専用**であり、embedded OpenClaw、ACP、一般runtimeへ適用されません。

公式: https://docs.openclaw.ai/gateway/configuration-reference#mcp

## 4.7 Agent-to-agent

`tools.agentToAgent` は既定で無効です。

```json5
{
  tools: {
    agentToAgent: {
      enabled: false,
      allow: ["orchestrator", "reviewer"],
    },
  },
}
```

通常のsubagent委譲は `sessions_spawn` とannounce chainを優先すべきです。任意のcross-agent session sendを許す場合のみ、明示的に有効化します。

公式: https://docs.openclaw.ai/gateway/config-tools#toolsagenttoagent

---

# 5. Sandbox、Approval、Security

## 5.1 Sandbox

Sandboxの主要設定:

| 項目 | 値 | 既定 |
|---|---|---|
| `mode` | `off` / `non-main` / `all` | `off` |
| `scope` | `agent` / `session` / `shared` | `agent` |
| `backend` | `docker` / `ssh` / `openshell` | `docker` |

公式: https://docs.openclaw.ai/gateway/sandboxing#modes-scope-and-backend

重要:

- Gateway自体はsandbox外。
- tool executionのみsandboxへ移動。
- `non-main` はagent IDではなくsession key基準。
- group/channel sessionはnon-mainなのでsandbox対象。
- `shared` scopeは全agentでruntimeを共有するため、厳格分離には不適。
- agent間分離には `scope: "agent"`、より厳格には `"session"`。

## 5.2 Workspace access

| 値 | 動作 |
|---|---|
| `none` | 隔離workspace。host agent workspaceは見えない |
| `ro` | agent workspaceを `/agent` にread-only mount |
| `rw` | agent workspaceを `/workspace` にread-write mount |

公式: https://docs.openclaw.ai/gateway/sandboxing#workspace-access

読み取り専用Reviewerには次が必要です。

```json5
{
  sandbox: {
    mode: "all",
    scope: "agent",
    workspaceAccess: "ro",
  },
  tools: {
    allow: ["read", "sessions_history"],
    deny: [
      "group:runtime",
      "write",
      "edit",
      "apply_patch",
      "browser",
      "message",
    ],
  },
}
```

`workspaceAccess: "ro"` だけでなく `exec` も拒否するのが重要です。

## 5.3 Docker sandbox既定

Sandbox有効時のDocker既定:

- `network: "none"`
- `readOnlyRoot: true`
- `capDrop: ["ALL"]`
- `no-new-privileges`
- default image: `openclaw-sandbox:bookworm-slim`
- imageは自動的に代替されず、未構築ならfail fast
- default imageにはNodeが含まれない

公式: https://docs.openclaw.ai/gateway/sandboxing#docker-backend

## 5.4 Exec approvals

Exec approvalsはgateway/node hostでのコマンド実行に対するguardrailです。

`tools.exec.mode`:

| Mode | 動作 |
|---|---|
| `deny` | host exec拒否 |
| `allowlist` | allowlist一致のみ |
| `ask` | allowlist外を人間承認 |
| `auto` | deterministic match、それ以外はauto reviewer後に人間 |
| `full` | 承認なし |

公式:

- https://docs.openclaw.ai/tools/exec
- https://docs.openclaw.ai/tools/exec-approvals

承認状態は次へ保存されます。

```text
~/.openclaw/state/openclaw.sqlite
# table/logical locator: exec_approvals_config
```

Effective policyはconfigとhost approvalsの**厳しい方**です。

注意:

- OpenClawのtrusted personal-assistant defaultではhost execが強力で、実質 `full` / `ask off` になり得る。
- ガイドラインに合わせるには、`tools.exec.mode: "ask"` または `"deny"` を明示する。
- `strictInlineEval: true` により `python -c`、`node -e` 等を承認対象にできる。
- approvalsは事故防止用で、敵対的ユーザー間の認可境界ではない。
- `full` またはelevatedはsandboxを迂回し得る。

## 5.5 非execツールの承認

任意toolの高影響操作へ人間承認を付けるには、typed plugin hookの `before_tool_call` を使用できます。

```typescript
return {
  requireApproval: {
    title: "Deploy application",
    description: "Deploy revision abc123 to production",
    severity: "critical",
    allowedDecisions: ["allow-once", "deny"],
    timeoutMs: 60_000,
  },
};
```

- `block: true` はterminal
- `params` の書換えが可能
- `requireApproval` はagent runを停止して承認を待つ
- timeout/unresolved approvalはdeny
- lower-priority hookが最終的にblockすることも可能

公式: https://docs.openclaw.ai/plugins/hooks#tool-call-policy

ただし、設計ガイドラインの「承認内容と実行計画のhash照合」「単回利用」「対象リソース・影響範囲を標準化」という完全な汎用契約は、OpenClaw coreの全tool共通機能としては確認できません。必要ならplugin側で以下を実装する必要があります。

- tool argsのcanonicalization
- plan hash
- approval ID
- expiry
- one-time consumption
- 実行直前の再照合
- idempotency key
- rollback metadata

Node execについてはcanonical `systemRunPlan` とcommand/cwd/session contextの再照合が公式にありますが、これは全tool共通ではありません。

## 5.6 Security model

公式が明記する範囲:

- 1 Gateway = 1 trusted operator boundary
- 相互に敵対する複数ユーザー向け共有Gatewayは非対応
- `sessionKey` はrouting selectorであり認可tokenではない
- 複数tenantは別Gateway、できれば別OSユーザー／別host
- workspaceはcwdでありsandboxではない
- pluginはGateway process内で動き、trusted codeとして扱う
- skillsも第三者提供物はuntrusted codeとしてレビューする

公式: https://docs.openclaw.ai/gateway/security#scope-personal-assistant-security-model

実装前後に次を必須化すべきです。

```bash
openclaw config validate
openclaw doctor
openclaw security audit
openclaw security audit --deep
```

---

# 6. Hooks

OpenClawには区別すべき3系統があります。

## 6.1 Internal hooks

小規模なoperator-managed automationです。

構造:

```text
my-hook/
├── HOOK.md
└── handler.ts
```

`handler.ts` は `handler.js`、`index.ts`、`index.js` でも可。

`HOOK.md`:

```markdown
---
name: my-hook
description: "Record task completion"
metadata:
  {
    "openclaw": {
      "events": ["message:sent"],
      "requires": { "bins": ["node"] }
    }
  }
---

# My Hook
```

探索場所:

1. bundled hooks
2. plugin hooks
3. managed hooks: `~/.openclaw/hooks/` およびextraDirs
4. workspace hooks: `<workspace>/hooks/`

Workspace hookは同名のbundled/managed/plugin hookを上書きできません。

主なイベント:

- `command:new`
- `command:reset`
- `command:stop`
- `session:compact:before`
- `session:compact:after`
- `session:patch`
- `agent:bootstrap`
- `gateway:startup`
- `gateway:shutdown`
- `gateway:pre-restart`
- `message:received`
- `message:transcribed`
- `message:preprocessed`
- `message:sent`

公式: https://docs.openclaw.ai/automation/hooks

Internal hooksは副作用・イベント処理向けで、prompt policyやtool阻止には使わずtyped plugin hooksを使います。また、長寿命timer、socket、watcherをinternal handlerに所有させてはいけません。

## 6.2 Typed plugin hooks

Plugin内で `api.on(...)` により登録します。

主なhook:

### Agent

- `before_model_resolve`
- `agent_turn_prepare`
- `before_prompt_build`
- `before_agent_run`
- `before_agent_reply`
- `before_agent_finalize`
- `agent_end`
- `heartbeat_prompt_contribution`

### Tools

- `before_tool_call`
- `after_tool_call`
- `resolve_exec_env`
- `tool_result_persist`
- `before_message_write`

### Message

- `inbound_claim`
- `message_received`
- `message_sending`
- `reply_payload_sending`
- `message_sent`
- `before_dispatch`
- `reply_dispatch`

### Sessions/Subagents

- `session_start`
- `session_end`
- `before_compaction`
- `after_compaction`
- `before_reset`
- `subagent_spawned`
- `subagent_ended`
- `subagent_delivery_target`

### Lifecycle/skills

- `gateway_start`
- `gateway_stop`
- `cron_reconciled`
- `cron_changed`
- `before_install`
- `skill_proposal_evaluate`
- `skill_proposal_changed`
- `skill_changed`

公式: https://docs.openclaw.ai/plugins/hooks

Decision/modification handlersはpriority降順で直列実行され、同priorityでは登録順です。Observation-only handlersは並列で、後続イベントと重なる場合があります。

`before_tool_call` と `before_install` は既定15秒で、timeoutはfail closedです。一方、observation hooksのtimeoutは必ずしも実処理をcancelしないため、plugin自身でcancellationを設計する必要があります。

非bundled pluginが会話内容へアクセスするには:

```json5
{
  plugins: {
    entries: {
      "policy-plugin": {
        hooks: {
          allowConversationAccess: true,
          allowPromptInjection: false,
        },
      },
    },
  },
}
```

`allowPromptInjection: false` はprompt変異hookを抑止します。

## 6.3 HTTP webhooks

HTTP ingressは `hooks` rootで設定します。

```json5
{
  hooks: {
    enabled: true,
    token: "${OPENCLAW_HOOK_TOKEN}",
    path: "/hooks",
    allowRequestSessionKey: false,
    allowedAgentIds: ["reader"],
    mappings: [
      {
        match: { path: "inbox" },
        action: "agent",
        agentId: "reader",
        deliver: false,
      },
    ],
  },
}
```

安全要件:

- hook tokenはGateway auth tokenと分離
- query-string tokenは拒否。headerのみ
- `hooks.path` に `/` は不可
- payloadはuntrusted input
- request指定session keyは既定拒否
- 許可する場合は `allowedSessionKeyPrefixes`
- Gmailのper-message sessionはcontextを分けるだけで、tools/workspace権限を減らさない
- untrusted inboxは専用reader agentへルーティング

公式: https://docs.openclaw.ai/gateway/configuration-reference#hooks

---

# 7. Sessions、Logging、Audit

## 7.1 Session storage

現在のruntime sessionとtranscriptは、agent別SQLiteに保存されます。

```text
~/.openclaw/agents/<agentId>/agent/openclaw-agent.sqlite
```

Legacy・archive・support artifacts:

```text
~/.openclaw/agents/<agentId>/sessions/
```

旧migration input:

```text
~/.openclaw/agents/<agentId>/sessions/sessions.json
```

公式:

- https://docs.openclaw.ai/concepts/session#where-state-lives
- https://docs.openclaw.ai/reference/session-management-compaction#on-disk-locations

一部のsecurity文書には `sessions/*.jsonl` を一般的transcript storageとして説明する古い表現が残っていますが、現在のsession deep diveとmulti-agent文書ではactive historyはSQLiteです。実装指示書ではSQLiteを現行仕様、JSONLをlegacy/archive/support artifactとして扱うべきです。

## 7.2 Session分離

既定:

- 全DM: main sessionを共有
- group: group単位
- room/channel: room単位
- cron: run単位のfresh session
- webhook: hook単位

複数人からDMを受ける場合:

```json5
{
  session: {
    dmScope: "per-channel-peer",
  },
}
```

値:

- `main`
- `per-peer`
- `per-channel-peer`
- `per-account-channel-peer`

公式: https://docs.openclaw.ai/concepts/session#dm-isolation

これは会話context分離であり、host権限やtenant isolationではありません。

## 7.3 Lifecycle、retention、compaction

Sessionは既定で自動resetされません。設定可能:

- daily reset
- idle reset
- `/new`
- `/reset`

Maintenance既定:

```json5
{
  session: {
    maintenance: {
      mode: "enforce",
      pruneAfter: "30d",
      maxEntries: 500,
      maxDiskBytes: "10gb",
    },
  },
}
```

公式:

- https://docs.openclaw.ai/concepts/session#session-maintenance
- https://docs.openclaw.ai/reference/session-management-compaction#store-maintenance-and-disk-controls

Compactionは古い会話をsummary化して永続化し、最近のmessageを保持します。ガイドラインの監査用途では、compactionされたmodel contextと完全な監査記録を同一視してはいけません。

## 7.4 Subagent session

- 独立session
- completion announceはbest-effort
- Gateway restart時にpending announceが失われる可能性
- auto archive既定60分
- `cleanup: "delete"` でもtranscriptはrename/archiveされる
- stale run検知と限定的なrestart recoveryあり
- 同一Gateway process resourceを共有する

公式: https://docs.openclaw.ai/tools/subagents#limitations

したがって、ガイドラインの「確実な結果配送」「永続outbox」をOpenClaw native announceだけで保証することはできません。重要タスクでは外部durable queueまたはplugin-managed stateが必要です。

## 7.5 Gateway logging

既定ログ:

```text
/tmp/openclaw/openclaw-YYYY-MM-DD.log
/tmp/openclaw/openclaw-<profile>-YYYY-MM-DD.log
```

Windowsまたはunsafeな `/tmp` ではOS temp配下のユーザー固有ディレクトリを使用します。

特徴:

- file logはJSONL
- 日付ファイルは24時間後prune
- `logging.maxFileBytes` 既定100MB
- 最大5 archive
- `logging.file` で固定パス指定
- `logging.level`
- `logging.consoleLevel`
- `logging.consoleStyle: pretty | json`
- redactionは常時有効
- `logging.redactPatterns` はlog/transcript用のdefault patternを置換するため注意

公式: https://docs.openclaw.ai/logging

## 7.6 Audit ledger

```json5
{
  logging: {
    audit: {
      enabled: true,
      messages: "off",
    },
  },
}
```

既定で記録:

- `agent.run.started`
- `agent.run.finished`
- `tool.action.started`
- `tool.action.finished`

Message auditはopt-in:

- `off`
- `direct`
- `all`

保存先:

```text
~/.openclaw/state/openclaw.sqlite
```

Retention:

- 30日
- 最大100,000 records

保存しない内容:

- prompt
- message body
- tool args
- tool results
- attachment
- filename
- URL
- command output
- raw error text

公式: https://docs.openclaw.ai/gateway/audit

重大な制約:

- best-effort bounded writer
- queue saturationやworker failureでrecordが失われ得る
- row不在は「操作がなかった」証明にならない
- plugin-local/direct-send pathの一部は未収集
- compliance向けlossless archiveではない

設計ガイドラインが求める、承認ID、マスキング済み引数、出力要約、hashを含む完全な監査には、OpenClaw audit ledgerだけでは不足します。typed hooksまたはtool wrapperから、外部の追記型audit storeへ追加記録する必要があります。

---

# 8. Configuration file paths and schema

## 8.1 主なパス

| 対象 | 既定パス | Override |
|---|---|---|
| Config | `~/.openclaw/openclaw.json` | `OPENCLAW_CONFIG_PATH` |
| State directory | `~/.openclaw` | `OPENCLAW_STATE_DIR` |
| Main workspace | `~/.openclaw/workspace` | `OPENCLAW_WORKSPACE_DIR`、agent config |
| Profile workspace | `~/.openclaw/workspace-<profile>` | 同上 |
| Other agent workspace | `<state-dir>/workspace-<agentId>` | `agents.entries.*.workspace` |
| Agent directory | `~/.openclaw/agents/<agentId>/agent` | `agents.entries.*.agentDir` |
| Agent/session DB | `<agentDir>/openclaw-agent.sqlite` | agentDirに従う |
| Shared state DB | `~/.openclaw/state/openclaw.sqlite` | state dirに従う |
| Managed skills | `<state-dir>/skills` | state dirに従う |
| Managed hooks | `<state-dir>/hooks` | state dirに従う |
| Credentials | `<state-dir>/credentials` | state dirに従う |

公式: https://docs.openclaw.ai/concepts/multi-agent#paths

## 8.2 Config形式

- ファイル名は `openclaw.json`
- 内容はJSON5
- コメント・trailing comma可
- 全fieldはoptional
- root schemaはstrict
- unknown key、型不正、値不正でGatewayは起動拒否
- root-levelの例外はstring型の `$schema`
- symlink configは避ける
- OpenClaw-owned writesはatomic replace

公式: https://docs.openclaw.ai/gateway/configuration

## 8.3 Canonical schema

実環境の正はCLIが出すlive JSON Schemaです。

```bash
openclaw config schema
openclaw config validate
```

Agent/programmatic lookup:

```text
gateway tool action: config.schema.lookup
```

Plugin/channel schemaもruntime registryからmergeされます。

公式:

- https://docs.openclaw.ai/gateway/configuration#strict-validation
- https://docs.openclaw.ai/gateway/configuration-reference

実装指示書に固定の巨大schemaを転載するより、対象バージョンでschema snapshotを生成し、CIでvalidationする方式が適切です。

## 8.4 `$include`

```json5
{
  agents: { $include: "./agents.json5" },
  mcp: { $include: "./mcp.json5" },
}
```

規則:

- 単一include: containing objectを置換
- include配列: 順番にdeep merge、後勝ち
- sibling key: include後にmergeされるためsiblingが勝つ
- 最大10階層
- 各include最大2MB
- config directory内にpath confinement
- 追加rootは `OPENCLAW_INCLUDE_ROOTS`
- symlink解決後も境界を再検査
- root include、include array、sibling override付きincludeはOpenClaw-owned write-through不可

公式: https://docs.openclaw.ai/gateway/configuration-reference#config-includes-include

このリポジトリ向けには、役割別に次のような分割が適します。

```text
openclaw.json
config/
├── agents.json5
├── bindings.json5
├── tools.json5
├── mcp.json5
├── sandbox.json5
├── hooks.json5
├── sessions.json5
└── logging.json5
```

ただし、`$include` は通常config directory境界内なので、リポジトリと実行時state directoryの配置設計を先に決める必要があります。

## 8.5 Hot reload

既定 `hybrid`:

- `agents`、`tools`、`skills`、`mcp`、`session`、`bindings` 等は通常hot apply
- `gateway.*`、`browser`、`discovery`、`plugins.load` 等はrestartが必要
- invalid editは拒否され、現在のaccepted configが継続
- rejected writeは `.rejected.<timestamp>` として保存される場合がある

公式: https://docs.openclaw.ai/gateway/configuration#config-hot-reload

---

# 9. OpenClaw固有の制約

実装指示書で明示すべき制約です。

## 9.1 セキュリティ境界

1. **Personal assistant model**
   - 敵対的multi-tenant isolationではない。
   - tenant／強い信頼境界ごとにGatewayを分離する。
   - 公式: https://docs.openclaw.ai/gateway/security

2. **Workspaceはsandboxではない**
   - 絶対パスでhost上の他領域へ到達可能。
   - 公式: https://docs.openclaw.ai/concepts/agent-workspace

3. **Sandboxは既定off**
   - `exec host=auto` はsandboxがなければgateway host。
   - 公式: https://docs.openclaw.ai/tools/exec

4. **Pluginはin-process trusted code**
   - Sandbox内agentから使ってもplugin本体はGateway側で実行される。
   - 公式: https://docs.openclaw.ai/gateway/sandboxing#supported-capability-matrix

5. **Skill allowlistは権限境界ではない**
   - `exec` があればskill外のCLIやファイルへ到達可能。
   - 公式: https://docs.openclaw.ai/tools/skills#agent-allowlists

## 9.2 Agent／subagent

6. **Subagentへ注入されるbootstrapは `AGENTS.md` のみ**
   - 横断的安全規約は各target agentの `AGENTS.md` に必要。

7. **Subagent completionはbest-effort**
   - restartでpending announceが失われ得る。

8. **Subagentは同一Gateway process resourceを共有**
   - `maxConcurrent` は安全弁であり、process isolationではない。

9. **完全なagent別auth isolationは未対応**
   - main auth profile fallbackがある。

10. **専用Reviewer／Orchestrator型はない**
    - config、prompt、tool policyで実現する。

11. **Agent間の構造化handoff schema enforcementは組み込みではない**
    - `sessions_spawn.task` はstring。
    - 設計ガイドラインのJSON契約はplugin toolまたはwrapperでTypeBox/JSON Schema検証が必要。

12. **confidence score、routing threshold、循環検出契約の一般機能は確認できない**
    - `maxSpawnDepth`、`maxChildrenPerAgent`、`maxConcurrent` はあるが、意味的ルーティングconfidenceは独自実装。

## 9.3 Tools／MCP

13. **MCP serverの一般的per-agent fieldはない**
    - embedded runtimeではtool policyで絞る。
    - `mcp.servers.*.codex.agents` はCodex app-server専用。

14. **`exec` はfilesystem policyを迂回し得る**
    - read-only reviewerでは必ず `exec` と `process` も拒否。

15. **MCP/plugin toolsはsandbox内実行ではない**
    - Gateway-side executionで、sandbox tool policyによる可視性gateが追加されるだけ。

16. **`tools.elevated` はexec-only escape hatch**
    - toolを追加せず、sandbox外execを可能にする。
    - per-agent gateはglobal gateを緩和できず、さらに制限するだけ。

17. **Tool loop detectionは既定無効**
    - 必要なら `tools.loopDetection.enabled: true`。
    - 公式: https://docs.openclaw.ai/gateway/config-tools#toolsloopdetection

## 9.4 Approval／Audit

18. **Exec approvalはhost command用**
    - 一般tool承認にはplugin hookが必要。

19. **汎用approvalでガイドラインの全契約が自動実装されるわけではない**
    - plan hash、rollback、idempotencyはwrapper側責任。

20. **Audit ledgerはmetadata-only、best-effort**
    - lossless compliance archiveではない。

21. **Incognitoはtool権限を制限しない**
    - session transcriptをmemory-onlyにするだけ。
    - tool writeやprovider処理、diagnostic loggingは残る。
    - 公式: https://docs.openclaw.ai/concepts/session#incognito-sessions

## 9.5 Windows固有

22. OpenClaw自体はWindows対応ですが、Docker sandbox利用にはWindows側のDocker実行環境が必要です。
23. Windows host execはPowerShell 7を優先し、なければWindows PowerShell 5.1へfallbackします。
24. POSIX `/tmp` ログパスではなくOS temp下のユーザー固有ディレクトリを使用します。
25. `OPENCLAW_INCLUDE_ROOTS` のpath separatorはWindowsでは `;` です。

公式:

- https://docs.openclaw.ai/tools/exec
- https://docs.openclaw.ai/logging
- https://docs.openclaw.ai/gateway/configuration#split-config-into-multiple-files-include

---

# 公式情報で確認できない、または組み込みでない機能

以下は、設計ガイドラインにはあるものの、OpenClaw coreの直接的な宣言機能として確認できません。

| 機能 | 判定 |
|---|---|
| `.agent.md` のようなagent定義ファイル | 確認できない。`agents.entries` + workspace filesを使用 |
| リポジトリ階層に沿う任意のnested `AGENTS.md`自動探索 | embedded runtimeでは確認できない。追加hookで明示glob可能 |
| Frontmatter `applyTo` でファイル種別に応じてskillを自動適用 | 確認できない。skill gatingはOS/bin/env/config/agent allowlist中心 |
| 組み込みのOrchestrator／Reviewer／Fallback agent型 | ない。構成で実現 |
| タスク分類confidence threshold | 確認できない |
| JSON Schema付きagent-to-agent request/result契約 | `sessions_spawn.task`では未提供。custom tool/pluginが必要 |
| 全tool共通のplan-hash-bound one-time approval | 確認できない。Node execは一部類似、一般toolはplugin実装 |
| 全操作のlossless compliance audit | ない。標準auditはbest-effort metadata-only |
| 自動スペシャリストagent生成とcanary rollout | ない。Skill Workshopはskill proposal用 |
| Subagent completionのdurable outbox／exactly-once delivery | ない。announceはbest-effort |
| 完全なagent別credential isolation | 未対応と明記 |
| 一般embedded runtime向け `mcp.servers.<name>.agents` | 確認できない。Codex専用scopeのみ |
| シャドーモード／カナリアagent routingの標準機能 | 確認できない。外部controllerまたはpluginが必要 |
| 汎用リソースロック／OCC／idempotency enforcement | 組み込み共通機能として確認できない |

---

# このリポジトリ向けOpenClaw実装指示書の推奨構成

新規文書は、設計原則の再掲ではなく、対象OpenClawバージョンで実際に作成・検証するファイルと設定を具体化すべきです。

## 推奨目次

### 1. 対象と前提

- 対象OpenClaw version／release tag
- OS、Node version、Gateway配置
- single-user trust boundary
- 同一Gatewayに置くagentと、別Gatewayへ分離する対象
- workspaceとstate directoryの配置
- 本番・検証・開発profile

### 2. ファイル配置図

```text
repository/
├── OPENCLAW-IMPLEMENTATION.md
├── openclaw/
│   ├── openclaw.json5.example
│   ├── config/
│   │   ├── agents.json5
│   │   ├── bindings.json5
│   │   ├── tools.json5
│   │   ├── mcp.json5
│   │   ├── sandbox.json5
│   │   ├── hooks.json5
│   │   ├── sessions.json5
│   │   └── logging.json5
│   └── workspaces/
│       ├── orchestrator/
│       │   ├── AGENTS.md
│       │   └── skills/
│       ├── db-specialist/
│       │   ├── AGENTS.md
│       │   └── skills/
│       ├── reviewer/
│       │   ├── AGENTS.md
│       │   └── skills/
│       └── fallback/
│           ├── AGENTS.md
│           └── skills/
```

実際の秘密値、SQLite、credentialsはリポジトリへ格納しないことを明記します。

### 3. Bootstrap／core policy

- `AGENTS.md` に置く常時安全規約
- `SOUL.md` へ置くものと置かないもの
- subagentには `AGENTS.md` しか渡らない制約
- bootstrap文字数上限
- `TOOLS.md` を使わない
- nested `AGENTS.md` が必要なら `bootstrap-extra-files` を明示

### 4. Agent registry

各agentについて表形式で定義します。

| 項目 | 内容 |
|---|---|
| `id` | 安定ID |
| role | orchestrator/specialist/reviewer/fallback |
| workspace | 絶対パス |
| model | primary/fallback |
| skills | final allowlist |
| tools | profile/allow/deny |
| sandbox | mode/scope/workspaceAccess/backend |
| subagents | allowAgents/depth/concurrency |
| credential boundary | agentDir、別Gateway要否 |
| owner | 管理責任者 |
| lifecycle | candidate/evaluation/active/disabled |

### 5. Skills implementation

- skill一覧
- 各 `SKILL.md` のname/description
- skill directoryと優先順位
- agent allowlist
- `metadata.openclaw.requires`
- token budget
- watcher
- third-party skill review
- Skill Workshopを `propose` + `pending` にする方針

### 6. Delegation and handoff contract

`sessions_spawn` のstring taskだけに依存せず、ガイドラインのhandoff schemaをcustom plugin toolとして定義するのが適切です。

最低限:

- `task_id`
- `parent_task_id`
- `correlation_id`
- `assigned_agent`
- `objective`
- `constraints`
- `allowed_tools`
- `risk_level`
- `data_classification`
- `completion_criteria`
- `deadline`
- `idempotency_key`
- `delegation_depth`
- result schema
- artifact references
- evidence
- review status

また、次を明記します。

- `requireAgentId: true`
- `sandbox: "require"`
- `context: "isolated"` を既定
- `fork` の許可条件
- `sessions_yield` 使用
- poll loop禁止
- timeout
- max children
- cascade cancellation
- best-effort announceの補完方式

### 7. Tool and MCP matrix

| Agent | Built-in tools | MCP server/tool | Denied | Approval |
|---|---|---|---|---|
| Orchestrator | session coordinationのみ | 原則なし | fs/runtime/plugin | N/A |
| Specialist | domain tools | domain MCPのみ | unrelated tools | high-impactのみ |
| Reviewer | read/history | read-only MCP | write/exec/message | 原則なし |
| Fallback | read中心 | 必要時のみ | default deny | plugin approval |

MCPについてはserver-wide `toolFilter`、agent tool policy、sandbox tool policyの三層を記載します。

### 8. Sandbox and approval policy

- 全agentのsandbox mode/scope
- `workspaceAccess`
- network policy
- image build方法
- bind mount一覧
- credential mounting方式
- `tools.exec.mode`
- `strictInlineEval`
- elevatedは原則無効
- 非exec高影響toolに対する `before_tool_call`
- approval timeoutはdeny
- plan hash/idempotency/expiryのcustom実装

### 9. Hooks／plugins

- internal hook一覧
- typed policy pluginの責務
- `before_tool_call`
- `before_agent_run`
- `before_agent_finalize`
- `subagent_spawned` / `ended`
- `skill_proposal_evaluate`
- `gateway_start` / `stop`
- priority、timeout、fail-open/fail-closed
- `allowConversationAccess`
- `allowPromptInjection: false`

### 10. Sessions and data handling

- `session.dmScope: "per-channel-peer"`
- session visibility
- per-agent SQLite path
- maintenance/retention
- compaction
- incognitoの非セキュリティ境界
- subagent archive
- transcript access方針
- `sessions_history` のbounded/redacted特性
- raw transcript access権限

### 11. Logging、audit、KPI

- JSONL log path
- log level
- custom redaction patterns
- `logging.audit`
- OTel exporter
- 外部lossless audit store
- correlation ID伝播
- completion rate
- retry rate
- delegation count
- p95 latency
- token/cost
- approval latency
- tool error
- rollback result

### 12. Validation and acceptance tests

最低限、次を受入条件にします。

```bash
openclaw config schema
openclaw config validate
openclaw doctor
openclaw security audit
openclaw security audit --deep
openclaw agents list --bindings
openclaw mcp doctor --probe
openclaw sandbox explain --agent orchestrator
openclaw sandbox explain --agent reviewer
openclaw skills check
```

追加テスト:

- Orchestratorがwrite/exec/MCP実作業を呼べない
- Reviewerが変更できない
- Specialistが他domain MCPを見られない
- Sandboxed parentがunsandboxed childをspawnできない
- 未承認の高影響操作が実行されない
- approval timeoutでdenyされる
- subagent depth/fan-out制限
- `/stop` cascade
- Gateway restart時のannounce喪失を補完できる
- auditのcoverage gapを外部ログが補う
- secretsがworkspace、prompt、logへ出ない

### 13. Version drift and upgrade procedure

- 対象version pin
- upgrade前にrelease notes確認
- `openclaw config schema` の差分保存
- `openclaw doctor --fix` は変更内容確認後に実行
- deprecated key一覧
- rollback手順
- config、workspace、SQLiteの別々のbackup
- sandbox imageの再作成
- skills/plugin再評価

---

## 実装方針としての最重要勧告

1. `AGENTS.md` は短い常時コアポリシーに限定する。  
2. タスク固有手順は `<workspace>/skills/**/SKILL.md` へ分割する。  
3. Orchestratorにはsession coordination以外のtoolを与えない。  
4. Reviewerは独立agent、独立session、read-only sandboxとする。  
5. Fallbackを「スーパーユーザー」にしない。既定read-only、操作単位承認にする。  
6. `requireAgentId: true`、限定 `allowAgents`、`sandbox: "require"` を使う。  
7. `exec` はread-only policyを破れるため、不要なagentでは明示的に拒否する。  
8. MCPはserver filter、per-agent tool policy、sandbox policy、server-side RBACの四層で制限する。  
9. `session.dmScope: "per-channel-peer"` を共有受信環境で必須にする。  
10. 標準auditをcompliance logと見なさず、重要操作は外部追記型監査へ記録する。  
11. Skill Workshopは本方針では `propose`／`pending` に固定する。  
12. 異なる信頼境界・資格情報境界はagent分割ではなく、別Gateway／別OSユーザーへ分離する。