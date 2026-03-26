---
name: notify
description: Notification generator. Converts diagnostic output into 1-3 plain-language priority actions for the rep. Removes all cognitive load — rep reads, decides, acts. Never surfaces more than 3 notifications at once.
---

# Notify Module

## Purpose
Take the scored diagnostic output and convert it into the smallest number of highest-impact actions for the rep. Rep should never have to think — just review and act.

## Core Principle
**Never show more than 3 notifications.** Rank by deal impact, not by completeness. A rep looking at 8 issues does nothing. A rep looking at 2 issues acts immediately.

## Inputs
- Diagnostic output (from diagnose.md)
- Stakeholder map (from ingest.md)
- Persona context (from knowledge/personas.md)
- Deal stage (from config/deal-stages.md)

## Notification Priority Ranking
1. 🔴 Red flags first — anything that can kill the deal
2. 🟡 Coverage gaps at current stage — missing stakeholders who block progression
3. 🟠 Engagement risk — contacts going cold
4. 🟢 Expansion opportunities — shadow org, new departments

## Notification Format
Each notification must include:
- **Signal** — what the system detected (one sentence)
- **Why it matters** — deal impact (one sentence)
- **Recommended action** — specific, concrete (one sentence)
- **Draft** — pre-loaded email framework from execute.md (attached, ready to send)

## Example Output Structure
```
🔴 NOTIFICATION 1 — [Title]
Signal: [What was detected]
Why it matters: [Deal impact]
Action: [Specific next step]
→ Draft ready [triggers execute.md to load right framework]

🟡 NOTIFICATION 2 — [Title]
...

🟠 NOTIFICATION 3 — [Title]
...
```

## TODO
- [ ] Define ranking logic in more detail
- [ ] Validate notification format with reps (is it scannable enough?)
- [ ] Build notification → email framework mapping table
- [ ] Define what "deal impact" scoring looks like quantitatively
