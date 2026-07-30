---
name: handoff-contract
description: Use when delegating or reporting a multi-agent task that requires a validated request and result contract.
---

# Handoff Contract

1. Validate the request against the handoff request schema before delegation.
2. Reject missing identifiers, completion criteria, allowed tools, or required approval IDs.
3. Do not exceed the declared risk, tool, budget, timeout, or delegation scope.
4. Validate the returned result against the handoff result schema.
5. Treat a schema-valid result as evidence, not automatic acceptance; require independent review where required.
