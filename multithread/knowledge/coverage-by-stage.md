---
name: coverage-by-stage
description: Defines required stakeholder coverage at each deal stage. The diagnostic engine checks the stakeholder map against these requirements to identify gaps and generate notifications.
---

# Coverage Requirements by Deal Stage

## Overview
Multi-threading requirements change as the deal progresses. This file defines the minimum viable coverage at each stage — who needs to be in the deal, at what seniority, from which functions.

## Stage 1: Discovery
**Goal:** Validate that the problem is real and executive-aligned before investing further

### Required Coverage
- [ ] At least one manager-level contact (initial champion)
- [ ] Executive awareness (doesn't need to be in meetings — needs to know it's happening)
- [ ] Problem confirmed as aligned to an exec-level initiative

### Red Flags at This Stage
- Only end-user level contacts after 2+ meetings
- No executive outreach attempted
- Problem only matters to one department

### Shadow Org Requirement
- Champion has answered the three shadow org discovery questions
- At least one shadow org node identified

## Stage 2: Demo / Evaluation
**Goal:** Multiple stakeholders validating from their own perspective

### Required Coverage
- [ ] Champion confirmed (uses "we" language, makes intros)
- [ ] At least one end-user representative engaged
- [ ] Technical evaluator identified and engaged
- [ ] Executive receiving post-meeting update cadence
- [ ] Economic buyer identified (even if not yet engaged)

### Red Flags at This Stage
- Champion is only contact attending demos
- No technical evaluator engaged before POC
- Economic buyer unknown

### Shadow Org Requirement
- At least one shadow org node engaged directly

## Stage 3: POC / Technical Eval
**Goal:** No silent vetoes — all evaluators visible and engaged

### Required Coverage
- [ ] Technical evaluator actively engaged
- [ ] End user representatives involved in testing
- [ ] Champion maintaining exec communication
- [ ] Economic buyer aware of POC progress
- [ ] Blocker/skeptic identified and engaged (not avoided)

### Red Flags at This Stage
- IT/security evaluator appears for first time at end of POC
- Champion has stopped responding
- Skeptic is completely disengaged

## Stage 4: Close
**Goal:** Executive re-engaged, procurement/legal/IT unblocked

### Required Coverage
- [ ] Economic buyer re-engaged (executives often dip out during eval, must return at close)
- [ ] Procurement contact identified
- [ ] Legal contact identified
- [ ] Champion active and armed with internal selling tools
- [ ] All blockers addressed or routed around

### Red Flags at This Stage
- Economic buyer hasn't been in contact for 30+ days
- Procurement/legal are surprises
- Champion goes quiet

## TODO
- [ ] Validate stage definitions against Search Party's actual Attio stages
- [ ] Add timing thresholds (how long at each stage before escalation)
- [ ] Add vertical-specific coverage nuances
- [ ] Map to Salesforce opportunity stages for PRD
