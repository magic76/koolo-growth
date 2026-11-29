---
name: analytics
description: "Audit instrumentation, event semantics and growth metrics."
metadata:
  version: "0.1.0"
---

# analytics

Read root AGENTS.md, .agents/product-marketing.md and strategy/measurement.md before starting. Use only authorized evidence and follow operations/agent-workflows.md. Source inspiration and license: NOTICE.md and LICENSE.

## Workflow

Read measurement contract. Inventory existing client, server, GA4, reports and exports. Map entry/start/meaningful completion/return, specify denominators and linkage. Use matched closed windows; dedupe in backend rather than sum distinct counts; reconcile aggregates independently. Inspect opt-out, QA exclusions, consent and allowlists. Missing evidence is N/A, not zero. Add only necessary events in a separate tested PR.

## Output

Event coverage matrix, measurement gap, validation plan and private baseline. Use backlog/TEMPLATE.md for actionable changes; never publish private evidence or auto-merge.
