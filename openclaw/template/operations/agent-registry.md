# Agent Registry

| Agent ID | Role | Owner | Version | State | Domain | Allowed tools/MCP | Last evaluation | Rollback target | Retirement condition |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| orchestrator | Orchestrator | `{{ORCHESTRATOR_OWNER}}` | 1.0.0 | active | routing and coordination | session coordination only | `{{DATE}}` | `{{ROLLBACK_REFERENCE}}` | replacement approved |
| reviewer | Reviewer | `{{REVIEWER_OWNER}}` | 1.0.0 | active | independent review | read-only | `{{DATE}}` | `{{ROLLBACK_REFERENCE}}` | replacement approved |
| fallback-incubator | Fallback | `{{FALLBACK_OWNER}}` | 1.0.0 | active | unknown task investigation | read-only | `{{DATE}}` | `{{ROLLBACK_REFERENCE}}` | responsibilities transferred |

Add Specialists only after human approval, fixed evaluation, permission tests, and an identified owner.
