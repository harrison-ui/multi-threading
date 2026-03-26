---
name: multithread-core
description: Master orchestration file for the multi-threading system. This is the single entry point — it loads the right skills, knowledge, and config based on deal context and trigger type. Always call this file first.
---

# Multi-Thread Core — Orchestration Layer

## Purpose
This file is the conductor. It never contains knowledge or config itself — it loads the right files at the right time based on what's happening in the deal.

## Always Load
- /knowledge/personas.md
- /knowledge/stakeholder-types.md
- /knowledge/shadow-org.md
- /config/icp.md
- /config/deal-stages.md
- /config/team-context.md

## Load Based on Trigger

### New Deal / Deal Initialization
- /skills/ingest.md
- /knowledge/coverage-by-stage.md (discovery section only)
- /config/target-verticals.md (relevant vertical only if known)

### Pre-Call Prep
- /skills/diagnose.md
- /skills/notify.md
- /knowledge/coverage-by-stage.md (current stage only)
- /config/target-verticals.md (relevant vertical only)

### Post-Call Debrief
- /skills/ingest.md
- /skills/diagnose.md
- /skills/notify.md
- /knowledge/coverage-by-stage.md (current stage only)

### Stuck Deal / Risk Review
- /skills/diagnose.md
- /skills/notify.md
- /knowledge/risk-rules.md
- /knowledge/coverage-by-stage.md (current stage only)

### Generating Outreach
- /skills/execute.md
- /knowledge/email-frameworks.md

## Load on Demand
- /knowledge/email-frameworks.md — only when generating outreach
- /knowledge/risk-rules.md — only for stuck deal or risk review
- /config/target-verticals.md — only when vertical is known, load relevant section only

## Never Load Together
- email-frameworks.md + ingest.md (diagnostic first, execution second)
- risk-rules.md at discovery stage (not relevant yet)

## Orchestration Rules
1. Read deal context input from rep
2. Identify trigger type (new deal / pre-call / post-call / stuck)
3. Identify deal stage
4. Identify vertical if known
5. Load files per rules above
6. Run the appropriate skill module
7. Output: stakeholder map + 1-3 prioritized notifications + pre-drafted emails

## Output Format
Always return:
1. **Stakeholder Map** — who's in, who's missing, coverage score
2. **Priority Notifications** — max 3, ranked by deal impact, plain language
3. **Next Actions** — one pre-drafted email per notification, ready to send

## TODO
- [ ] Validate loading logic against real deals
- [ ] Add token/context window guidance per model
- [ ] Map orchestration rules to Salesforce API call architecture
